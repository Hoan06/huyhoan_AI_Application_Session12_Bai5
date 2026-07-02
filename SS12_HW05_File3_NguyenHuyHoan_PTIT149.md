FILE 03: MÃ NGUỒN SAU KHI REFACTOR (Markdown)

1. Custom Exception Classes & Error Response DTO
   ErrorResponse.java

Java
package com.abcbank.ekyc.exception;

import lombok.AllArgsConstructor;
import lombok.Data;
import java.time.LocalDateTime;

/\*\*

- Cấu trúc chuẩn hóa JSON phản hồi lỗi ra bên ngoài API.
  \*/
  @Data
  @AllArgsConstructor
  public class ErrorResponse {
  private int status;
  private String error;
  private String message;
  private LocalDateTime timestamp;
  }
  BusinessException.java

Java
package com.abcbank.ekyc.exception;

/\*\*

- Exception tùy chỉnh dành riêng cho các lỗi vi phạm quy tắc nghiệp vụ Ngân hàng.
  \*/
  public class BusinessException extends RuntimeException {
  public BusinessException(String message) {
  super(message);
  }
  }

2. Tách lớp Validator (Đảm bảo nguyên lý SRP trong SOLID)
   AccountValidator.java

Java
package com.abcbank.ekyc.validator;

import com.abcbank.ekyc.dto.AccountRequest;
import com.abcbank.ekyc.exception.BusinessException;
import com.abcbank.ekyc.repository.AccountRepository;
import lombok.extern.slf4j.Slf4j;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.stereotype.Component;

/\*\*

- Tách biệt hoàn toàn phần kiểm tra tính hợp lệ của dữ liệu ra khỏi Service chính.
  \*/
  @Component
  @Slf4j
  public class AccountValidator {

      @Autowired
      private AccountRepository accountRepository;

      public void validateRegistration(AccountRequest request) {
          log.info("[VALIDATION] Bắt đầu kiểm tra kiểm toán cho CCCD: {}", request.getCitizenId());

          if (accountRepository.existsByCitizenId(request.getCitizenId())) {
              log.warn("[VALIDATION TRÙNG] Số CCCD đã tồn tại: {}", request.getCitizenId());
              throw new BusinessException("Số CCCD này đã được sử dụng để mở tài khoản tại ABC Bank.");
          }

          if (accountRepository.existsByPhone(request.getPhone())) {
              log.warn("[VALIDATION TRÙNG] Số điện thoại đã tồn tại: {}", request.getPhone());
              throw new BusinessException("Số điện thoại này đã gắn liền với một tài khoản khác.");
          }
      }

  }

3. Refactor lớp Service chính tích hợp SLF4J Logging
   AccountServiceImpl.java (Sạch & Gọn)

Java
package com.abcbank.ekyc.service.impl;

import com.abcbank.ekyc.dto.AccountRequest;
import com.abcbank.ekyc.dto.AccountResponse;
import com.abcbank.ekyc.entity.AccountEntity;
import com.abcbank.ekyc.repository.AccountRepository;
import com.abcbank.ekyc.service.AccountService;
import com.abcbank.ekyc.validator.AccountValidator;
import lombok.extern.slf4j.Slf4j;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.stereotype.Service;
import java.time.LocalDateTime;
import java.util.Random;

@Service
@Slf4j // Sử dụng SLF4J thông qua Lombok để ghi nhật ký hệ thống
public class AccountServiceImpl implements AccountService {

    @Autowired
    private AccountRepository accountRepository;

    @Autowired
    private AccountValidator accountValidator; // Inject thành phần Validator đã tách lớp

    @Override
    public AccountResponse registerAccount(AccountRequest request) {
        log.info("[SERVICE START] Tiếp nhận yêu cầu mở tài khoản eKYC cho khách hàng: {}", request.getFullName());

        // 1. Gọi thành phần Validator thực thi (Clean Code / SOLID)
        accountValidator.validateRegistration(request);

        // 2. Xử lý nghiệp vụ chính sau khi dữ liệu đã sạch
        AccountEntity entity = new AccountEntity();
        entity.setFullName(request.getFullName());
        entity.setPhone(request.getPhone());
        entity.setEmail(request.getEmail());
        entity.setCitizenId(request.getCitizenId());

        String generatedAccountNumber = "999" + (100000000L + new Random().nextInt(900000000));
        entity.setAccountNumber(generatedAccountNumber);
        entity.setStatus("PENDING");
        entity.setCreatedAt(LocalDateTime.now());

        log.info("[CORE BANKING] Đang khởi tạo số tài khoản tự động: {}", generatedAccountNumber);
        AccountEntity savedEntity = accountRepository.save(entity);

        log.info("[SERVICE SUCCESS] Đăng ký eKYC thành công cho Account ID: {}", savedEntity.getAccountId());

        return AccountResponse.builder()
                .accountId(savedEntity.getAccountId())
                .accountNumber(savedEntity.getAccountNumber())
                .status(savedEntity.getStatus())
                .build();
    }

} 4. Lớp điều hướng lỗi tập trung (Global Exception Handler)
GlobalExceptionHandler.java

Java
package com.abcbank.ekyc.exception;

import lombok.extern.slf4j.Slf4j;
import org.springframework.http.HttpStatus;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.MethodArgumentNotValidException;
import org.springframework.web.bind.annotation.ExceptionHandler;
import org.springframework.web.bind.annotation.RestControllerAdvice;
import java.time.LocalDateTime;
import java.util.stream.Collectors;

/\*\*

- Đón bắt tập trung toàn bộ ngoại lệ phát sinh trong ứng dụng để định dạng cấu trúc JSON trả về.
  \*/
  @RestControllerAdvice
  @Slf4j
  public class GlobalExceptionHandler {

      // 1. Đón bắt lỗi vi phạm nghiệp vụ (Trùng dữ liệu, tuổi chưa đủ,...) -> Trả lời lỗi HTTP 400 Bad Request
      @ExceptionHandler(BusinessException.class)
      public ResponseEntity<ErrorResponse> handleBusinessException(BusinessException ex) {
          log.error("[EXCEPTION] Vi phạm nghiệp vụ eKYC: {}", ex.getMessage());
          ErrorResponse error = new ErrorResponse(
                  HttpStatus.BAD_REQUEST.value(),
                  "BUSINESS_RULE_VIOLATION",
                  ex.getMessage(),
                  LocalDateTime.now()
          );
          return new ResponseEntity<>(error, HttpStatus.BAD_REQUEST);
      }

      // 2. Đón bắt lỗi định dạng Validation từ DTO (@NotBlank, @Pattern, @Email) -> Trả về lỗi chi tiết các trường
      @ExceptionHandler(MethodArgumentNotValidException.class)
      public ResponseEntity<ErrorResponse> handleValidationException(MethodArgumentNotValidException ex) {
          String detailedMessage = ex.getBindingResult().getFieldErrors()
                  .stream()
                  .map(error -> error.getField() + ": " + error.getDefaultMessage())
                  .collect(Collectors.joining(" | "));

          log.error("[EXCEPTION] Dữ liệu đầu vào không hợp lệ: {}", detailedMessage);

          ErrorResponse error = new ErrorResponse(
                  HttpStatus.BAD_REQUEST.value(),
                  "INVALID_INPUT_DATA",
                  detailedMessage,
                  LocalDateTime.now()
          );
          return new ResponseEntity<>(error, HttpStatus.BAD_REQUEST);
      }

  }
