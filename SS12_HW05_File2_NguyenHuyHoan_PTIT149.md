FILE 02: MÃ NGUỒN TRƯỚC KHI REFACTOR (Markdown)
Đây là file code chính (AccountServiceImpl.java) từ Bài 3 được đưa vào diện rà soát:

Java
package com.abcbank.ekyc.service.impl;

import com.abcbank.ekyc.dto.AccountRequest;
import com.abcbank.ekyc.dto.AccountResponse;
import com.abcbank.ekyc.entity.AccountEntity;
import com.abcbank.ekyc.repository.AccountRepository;
import com.abcbank.ekyc.service.AccountService;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.stereotype.Service;
import java.time.LocalDateTime;
import java.util.Random;

@Service
public class AccountServiceImpl implements AccountService {

    @Autowired
    private AccountRepository accountRepository;

    @Override
    public AccountResponse registerAccount(AccountRequest request) {
        // CODE SMELL: Tầng nghiệp vụ đang ôm đồm cả việc kiểm tra dữ liệu trùng lặp trực tiếp
        if (accountRepository.existsByCitizenId(request.getCitizenId())) {
            throw new RuntimeException("Số CCCD này đã được sử dụng để mở tài khoản tại ABC Bank.");
        }
        if (accountRepository.existsByPhone(request.getPhone())) {
            throw new RuntimeException("Số điện thoại này đã gắn liền với một tài khoản khác.");
        }

        AccountEntity entity = new AccountEntity();
        entity.setFullName(request.getFullName());
        entity.setPhone(request.getPhone());
        entity.setEmail(request.getEmail());
        entity.setCitizenId(request.getCitizenId());

        String generatedAccountNumber = "999" + (100000000L + new Random().nextInt(900000000));
        entity.setAccountNumber(generatedAccountNumber);
        entity.setStatus("PENDING");
        entity.setCreatedAt(LocalDateTime.now());

        // Thiếu log để theo dõi tiến trình hệ thống, chỉ trả về kết quả thuần túy
        AccountEntity savedEntity = accountRepository.save(entity);

        return AccountResponse.builder()
                .accountId(savedEntity.getAccountId())
                .accountNumber(savedEntity.getAccountNumber())
                .status(savedEntity.getStatus())
                .build();
    }

}
