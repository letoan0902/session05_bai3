# Bài 3: Đọc hiểu và cải tiến hàm chuyển tiền

## 1. Phân tích các lỗ hổng của mã nguồn ban đầu

### Transaction và tính nhất quán

- Phương thức không có `@Transactional`. Nếu lưu tài khoản nguồn thành công nhưng lưu tài khoản đích thất bại, tiền bị trừ mà không được cộng, vi phạm tính nguyên tử.
- Hai lệnh đọc rồi ghi tách rời gây lost update khi nhiều giao dịch đồng thời sử dụng cùng một tài khoản.
- Không có optimistic locking bằng `@Version` hoặc pessimistic locking. Chỉ thêm `@Transactional` chưa tự giải quyết được race condition.
- Gọi `save` riêng lẻ làm tăng khả năng trạng thái dở dang nếu không có giao dịch bao quanh.

### Validation dữ liệu đầu vào

- `fromAccountId` và `toAccountId` có thể là `null` hoặc trùng nhau.
- `findById(...).orElse(null)` khiến lần truy cập sau phát sinh `NullPointerException`, không cho biết tài khoản nào không tồn tại.
- `amount` có thể bằng 0, âm, `NaN` hoặc vô cực. Với số âm, phép trừ sẽ làm tăng số dư tài khoản nguồn.
- Không kiểm tra số dư nên có thể tạo số dư âm.
- Dùng `double` cho tiền gây sai số nhị phân; nên dùng `BigDecimal` và quy định scale/rounding theo loại tiền.

### Exception

- Không có custom exception cho tài khoản không tồn tại, số tiền không hợp lệ hoặc số dư không đủ.
- Không định nghĩa cách ánh xạ exception sang HTTP status hoặc mã lỗi nghiệp vụ.
- Không được bắt rồi bỏ qua exception. Với lỗi nghiệp vụ nên ném exception rõ nghĩa; với REST API nên xử lý tập trung bằng `@RestControllerAdvice`.
- Nếu bắt exception chỉ để log thì phải ném lại để Spring đánh dấu transaction rollback.

### Logging và kiểm toán

- Không có log bắt đầu, thành công hoặc thất bại, gây khó truy vết Production.
- Log không nên chứa dữ liệu nhạy cảm hoặc toàn bộ thông tin tài khoản. Nên log mã tài khoản, transaction id, số tiền và mã lỗi theo chính sách bảo mật.
- Log ứng dụng không thay thế audit ledger. Hệ thống ngân hàng thực tế cần bảng giao dịch bất biến để đối soát.

### Các vấn đề cấp dự án lớn khác

- Không trả về kết quả chuẩn nên caller không có transaction id, trạng thái hoặc thời gian xử lý.
- Không có idempotency key; client retry có thể chuyển tiền hai lần.
- Không có kiểm thử cho đường đi thất bại.
- Tải hai tài khoản theo thứ tự tùy ý có thể gây deadlock. Khi dùng khóa bi quan, nên khóa theo thứ tự id ổn định.

## 2. Chuỗi Prompt cải tiến ba vòng

### Vòng 1: Robustness

```text
Người dùng:
Đóng vai trò Senior Java Developer. Dựa trên AccountService hiện tại, hãy cải tiến độ bền vững nhưng chưa thay đổi kiến trúc tổng thể.

Yêu cầu:
1. Thay kiểu tiền từ double sang BigDecimal.
2. Kiểm tra fromAccountId và toAccountId không null, hai tài khoản không trùng nhau.
3. Kiểm tra amount không null và phải lớn hơn 0.
4. Nếu tài khoản không tồn tại, ném AccountNotFoundException và chỉ rõ id.
5. Nếu số dư không đủ, ném InsufficientBalanceException.
6. Tạo InvalidTransferException cho dữ liệu chuyển tiền không hợp lệ.
7. Không bắt và bỏ qua exception.

Hãy trả về phần phân tích ngắn, sau đó cung cấp AccountService và các custom exception bằng Java 17. Dùng thông báo lỗi rõ ràng bằng tiếng Việt.
```

### Vòng 2: Maintainability và Clean Code

```text
Người dùng:
Hãy tiếp tục cải tiến kết quả ở vòng 1 cho dự án Spring Boot lớn.

Yêu cầu:
1. Dùng constructor injection với Lombok @RequiredArgsConstructor.
2. Thêm @Transactional để thao tác trừ và cộng tiền có tính nguyên tử; exception nghiệp vụ là RuntimeException để transaction rollback.
3. Ngăn lost update bằng pessimistic write lock trong AccountRepository. Khi khóa hai tài khoản, phải đọc theo thứ tự id tăng dần để giảm nguy cơ deadlock.
4. Dùng Lombok @Slf4j để log lúc bắt đầu, thành công và thất bại. Không log dữ liệu bí mật.
5. Nếu bắt RuntimeException để log, phải ném lại nguyên exception.
6. Tách hàm validateRequest để phương thức chính dễ đọc.
7. Giải thích ngắn vì sao chỉ @Transactional mà không có locking vẫn chưa đủ khi xử lý đồng thời.

Hãy sinh mã Java 17 gồm entity Account tối thiểu, AccountRepository, AccountService và các exception.
```

### Vòng 3: Context-specific Tuning

```text
Người dùng:
Tiếp tục từ mã vòng 2 và hoàn thiện hợp đồng đầu ra cùng kiểm thử.

Yêu cầu:
1. transfer trả về TransactionResult gồm transactionId, fromAccountId, toAccountId, amount, status và completedAt.
2. Tạo transactionId bằng UUID và trạng thái SUCCESS khi cả hai số dư được lưu thành công.
3. Viết JUnit 5 + Mockito test cho trường hợp số dư không đủ.
4. Test phải kiểm tra InsufficientBalanceException được ném, thông điệp có ý nghĩa và repository không gọi saveAll.
5. Giữ BigDecimal, @Transactional, pessimistic lock, @RequiredArgsConstructor và @Slf4j.
6. Cung cấp toàn bộ import cần thiết; chia mã theo tên file để có thể đưa vào dự án Spring Boot.

Không che giấu lỗi bằng cách trả về FAILED trong cùng phương thức. Trường hợp thất bại phải ném exception để rollback; API exception handler sẽ chuyển exception thành phản hồi lỗi chuẩn.
```

## 3. Mã nguồn Java tối ưu do AI sinh ra

### `Account.java`

```java
package com.example.bank.account;

import jakarta.persistence.Column;
import jakarta.persistence.Entity;
import jakarta.persistence.Id;
import jakarta.persistence.Table;
import jakarta.persistence.Version;
import lombok.AccessLevel;
import lombok.Getter;
import lombok.NoArgsConstructor;
import lombok.Setter;

import java.math.BigDecimal;

@Entity
@Table(name = "accounts")
@Getter
@Setter
@NoArgsConstructor(access = AccessLevel.PROTECTED)
public class Account {
    @Id
    private Long id;

    @Column(nullable = false, precision = 19, scale = 2)
    private BigDecimal balance;

    @Version
    private Long version;

    public Account(Long id, BigDecimal balance) {
        this.id = id;
        this.balance = balance;
    }
}
```

### `AccountRepository.java`

```java
package com.example.bank.account;

import jakarta.persistence.LockModeType;
import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.data.jpa.repository.Lock;
import org.springframework.data.jpa.repository.Query;
import org.springframework.data.repository.query.Param;

import java.util.Optional;

public interface AccountRepository extends JpaRepository<Account, Long> {
    @Lock(LockModeType.PESSIMISTIC_WRITE)
    @Query("select a from Account a where a.id = :id")
    Optional<Account> findByIdForUpdate(@Param("id") Long id);
}
```

### Các custom exception

```java
package com.example.bank.transfer;

public class AccountNotFoundException extends RuntimeException {
    public AccountNotFoundException(Long accountId) {
        super("Không tìm thấy tài khoản có id: " + accountId);
    }
}
```

```java
package com.example.bank.transfer;

public class InvalidTransferException extends RuntimeException {
    public InvalidTransferException(String message) {
        super(message);
    }
}
```

```java
package com.example.bank.transfer;

import java.math.BigDecimal;

public class InsufficientBalanceException extends RuntimeException {
    public InsufficientBalanceException(Long accountId, BigDecimal balance, BigDecimal amount) {
        super("Tài khoản " + accountId
                + " không đủ số dư. Số dư hiện tại: " + balance
                + ", số tiền cần chuyển: " + amount);
    }
}
```

### `TransactionResult.java`

```java
package com.example.bank.transfer;

import java.math.BigDecimal;
import java.time.Instant;
import java.util.UUID;

public record TransactionResult(
        UUID transactionId,
        Long fromAccountId,
        Long toAccountId,
        BigDecimal amount,
        TransactionStatus status,
        Instant completedAt) {
}
```

```java
package com.example.bank.transfer;

public enum TransactionStatus {
    SUCCESS
}
```

### `AccountService.java`

```java
package com.example.bank.transfer;

import com.example.bank.account.Account;
import com.example.bank.account.AccountRepository;
import lombok.RequiredArgsConstructor;
import lombok.extern.slf4j.Slf4j;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

import java.math.BigDecimal;
import java.time.Instant;
import java.util.List;
import java.util.UUID;

@Service
@RequiredArgsConstructor
@Slf4j
public class AccountService {
    private final AccountRepository accountRepository;

    @Transactional
    public TransactionResult transfer(
            Long fromAccountId,
            Long toAccountId,
            BigDecimal amount) {
        validateRequest(fromAccountId, toAccountId, amount);
        UUID transactionId = UUID.randomUUID();

        log.info(
                "Bắt đầu chuyển tiền, transactionId={}, fromAccountId={}, toAccountId={}, amount={}",
                transactionId, fromAccountId, toAccountId, amount);

        try {
            // Khóa theo thứ tự id ổn định để giảm khả năng deadlock.
            Long firstId = Math.min(fromAccountId, toAccountId);
            Long secondId = Math.max(fromAccountId, toAccountId);
            Account first = findAndLock(firstId);
            Account second = findAndLock(secondId);

            Account from = fromAccountId.equals(firstId) ? first : second;
            Account to = toAccountId.equals(firstId) ? first : second;

            if (from.getBalance().compareTo(amount) < 0) {
                throw new InsufficientBalanceException(
                        fromAccountId, from.getBalance(), amount);
            }

            from.setBalance(from.getBalance().subtract(amount));
            to.setBalance(to.getBalance().add(amount));
            accountRepository.saveAll(List.of(from, to));

            Instant completedAt = Instant.now();
            log.info("Chuyển tiền thành công, transactionId={}", transactionId);
            return new TransactionResult(
                    transactionId,
                    fromAccountId,
                    toAccountId,
                    amount,
                    TransactionStatus.SUCCESS,
                    completedAt);
        } catch (RuntimeException exception) {
            log.warn(
                    "Chuyển tiền thất bại, transactionId={}, error={}",
                    transactionId,
                    exception.getMessage());
            throw exception;
        }
    }

    private Account findAndLock(Long accountId) {
        return accountRepository.findByIdForUpdate(accountId)
                .orElseThrow(() -> new AccountNotFoundException(accountId));
    }

    private void validateRequest(
            Long fromAccountId,
            Long toAccountId,
            BigDecimal amount) {
        if (fromAccountId == null || toAccountId == null) {
            throw new InvalidTransferException("Id tài khoản không được null");
        }
        if (fromAccountId.equals(toAccountId)) {
            throw new InvalidTransferException("Hai tài khoản phải khác nhau");
        }
        if (amount == null || amount.compareTo(BigDecimal.ZERO) <= 0) {
            throw new InvalidTransferException("Số tiền chuyển phải lớn hơn 0");
        }
        if (amount.scale() > 2) {
            throw new InvalidTransferException("Số tiền chỉ được có tối đa 2 chữ số thập phân");
        }
    }
}
```

`@Transactional` bảo đảm hai cập nhật cùng commit hoặc cùng rollback. Pessimistic write lock giải quyết tình huống hai transaction cùng đọc một số dư cũ rồi cùng ghi đè. Việc khóa theo id tăng dần giúp các transaction tranh chấp tài khoản theo cùng thứ tự và giảm nguy cơ deadlock.

## 4. JUnit Test cho trường hợp không đủ số dư

```java
package com.example.bank.transfer;

import com.example.bank.account.Account;
import com.example.bank.account.AccountRepository;
import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.extension.ExtendWith;
import org.mockito.Mock;
import org.mockito.junit.jupiter.MockitoExtension;

import java.math.BigDecimal;
import java.util.Optional;

import static org.junit.jupiter.api.Assertions.assertThrows;
import static org.junit.jupiter.api.Assertions.assertTrue;
import static org.mockito.ArgumentMatchers.anyList;
import static org.mockito.Mockito.never;
import static org.mockito.Mockito.verify;
import static org.mockito.Mockito.when;

@ExtendWith(MockitoExtension.class)
class AccountServiceTest {
    @Mock
    private AccountRepository accountRepository;

    private AccountService accountService;

    @BeforeEach
    void setUp() {
        accountService = new AccountService(accountRepository);
    }

    @Test
    void transfer_shouldThrowAndNotSave_whenBalanceIsInsufficient() {
        Account from = new Account(1L, new BigDecimal("500000.00"));
        Account to = new Account(2L, new BigDecimal("100000.00"));
        when(accountRepository.findByIdForUpdate(1L)).thenReturn(Optional.of(from));
        when(accountRepository.findByIdForUpdate(2L)).thenReturn(Optional.of(to));

        InsufficientBalanceException exception = assertThrows(
                InsufficientBalanceException.class,
                () -> accountService.transfer(
                        1L,
                        2L,
                        new BigDecimal("700000.00")));

        assertTrue(exception.getMessage().contains("không đủ số dư"));
        verify(accountRepository, never()).saveAll(anyList());
    }
}
```

Test đơn vị trên xác nhận đường đi nghiệp vụ và việc không lưu dữ liệu. Trong dự án thực tế cần thêm integration test với cơ sở dữ liệu thật hoặc Testcontainers để xác minh rollback, pessimistic lock và hành vi đồng thời vì Mockito không kiểm tra được transaction thực tế.
