# BÀI 3: Đọc hiểu & Dò lỗi qua Prompt

## Quy trình Cải tiến đầu ra - Robustness & Maintainability

### 1. Phân tích lỗ hổng của mã nguồn ban đầu

Đoạn code có thể chạy trong trường hợp lý tưởng nhưng chưa đủ an toàn cho môi trường Production, đặc biệt với nghiệp vụ ngân hàng.

#### 1.1. Thiếu quản lý Transaction

Hai lệnh `save(from)` và `save(to)` là một đơn vị nghiệp vụ duy nhất nhưng không được đặt trong `@Transactional`. Nếu lưu tài khoản nguồn thành công còn lưu tài khoản đích thất bại, tiền đã bị trừ nhưng chưa được cộng, làm mất tính nguyên tử và gây sai lệch sổ sách.

`@Transactional` cũng chưa đủ để xử lý mọi tình huống đồng thời. Hai request có thể cùng đọc một số dư cũ rồi đều cho phép chuyển, dẫn đến chi tiêu vượt số dư hoặc lost update. Cần dùng optimistic locking với `@Version` hoặc pessimistic locking. Với chuyển tiền, khóa hai tài khoản theo thứ tự ID cố định giúp giảm nguy cơ deadlock.

#### 1.2. Thiếu Validation

- `fromAccountId`, `toAccountId` hoặc `amount` có thể là `null`.
- Hai ID có thể giống nhau, tạo giao dịch chuyển cho chính tài khoản đó.
- `amount` có thể bằng 0, âm, `NaN` hoặc vô cực do đang dùng `double`.
- Code không kiểm tra tài khoản nguồn có đủ số dư.
- `orElse(null)` làm `from` hoặc `to` có thể là `null`; lệnh kế tiếp sẽ phát sinh `NullPointerException` không có ý nghĩa nghiệp vụ.
- `double` biểu diễn tiền bằng số thực nhị phân và có thể tạo sai số làm tròn. Nghiệp vụ tài chính nên dùng `BigDecimal`.
- Chưa kiểm tra trạng thái tài khoản, loại tiền, hạn mức, quyền sở hữu hoặc quy tắc chống gian lận. Đây là các quy tắc cần bổ sung theo phạm vi dự án thực tế.

#### 1.3. Xử lý Exception chưa phù hợp

Code không cung cấp exception nghiệp vụ để phân biệt tài khoản không tồn tại, yêu cầu không hợp lệ và số dư không đủ. Nếu chỉ để `NullPointerException` hoặc exception từ database thoát ra, tầng API khó ánh xạ thành status code và thông báo phù hợp.

Không nên bắt `Exception` chung rồi bỏ qua lỗi. Custom exception nên kế thừa `RuntimeException` và được ném tiếp để Spring rollback transaction. Một `@RestControllerAdvice` ở tầng API có thể ánh xạ exception thành response chuẩn mà không làm service phụ thuộc HTTP.

#### 1.4. Thiếu Logging và khả năng kiểm toán

Không có mã tham chiếu giao dịch, log bắt đầu, thành công hoặc thất bại. Khi xảy ra sự cố, đội vận hành khó truy vết request và đối chiếu các bước xử lý. Log không nên chứa số dư, credential hoặc dữ liệu cá nhân nhạy cảm; nên ghi transaction ID, loại kết quả và ID tài khoản đã được cho phép theo chính sách bảo mật.

#### 1.5. Các vấn đề Maintainability khác

- Dependency không phải `final` và không dùng constructor injection.
- Phương thức trả về `void`, nên caller không nhận được mã giao dịch, trạng thái hoặc thời điểm hoàn tất.
- Logic thay đổi số dư nằm trực tiếp trong service thay vì hành vi của entity.
- Không có test cho các đường lỗi quan trọng.
- Hệ thống ngân hàng thực tế còn cần ledger/audit record bất biến; `TransactionResult` chỉ là response và không thay thế bản ghi giao dịch được lưu bền vững.

### 2. Chuỗi Prompt cải tiến ba vòng

#### Vòng 1 - Robustness

```text
Bạn là Java Senior Developer chuyên review nghiệp vụ tài chính. Dựa trên
AccountService hiện tại, hãy tạo phiên bản Robustness đầu tiên.

Yêu cầu:
1. Thay double bằng BigDecimal cho amount và balance.
2. Kiểm tra fromAccountId, toAccountId và amount không được null.
3. Không cho phép hai tài khoản giống nhau; amount phải lớn hơn 0.
4. Không dùng orElse(null). Nếu không tìm thấy tài khoản, ném
   AccountNotFoundException.
5. Nếu số dư nguồn nhỏ hơn amount, ném InsufficientBalanceException trước
   khi thay đổi bất kỳ số dư nào.
6. Dùng InvalidTransferException cho dữ liệu đầu vào không hợp lệ.
7. Các custom exception kế thừa RuntimeException và có thông báo rõ ràng.
8. Không catch Exception chung, không nuốt lỗi và không log dữ liệu nhạy cảm.

Trước khi viết code, hãy liệt kê các invariant của giao dịch. Sau đó cung
cấp AccountService và các custom exception Java hoàn chỉnh. Giải thích ngắn
vì sao thứ tự validate trước khi mutate giúp tránh trạng thái dở dang.
```

#### Vòng 2 - Maintainability và Clean Code

```text
Tiếp tục cải tiến kết quả Vòng 1 với vai trò Spring Boot Architect.

Yêu cầu:
1. Dùng @Service, constructor injection bằng Lombok @RequiredArgsConstructor
   và @Slf4j.
2. Đặt public transfer trong @Transactional để hai cập nhật số dư là một
   transaction nguyên tử. Custom exception phải tiếp tục được ném ra để
   Spring rollback.
3. Dùng Spring Data JPA và PESSIMISTIC_WRITE khi đọc tài khoản để ngăn hai
   giao dịch đồng thời cùng chi tiêu một số dư.
4. Luôn khóa hai tài khoản theo thứ tự ID tăng dần để giảm nguy cơ deadlock.
5. Chuyển debit/credit thành hành vi của entity Account.
6. Tách validateRequest, loadAccountForUpdate và các logic nhỏ thành private
   method có tên rõ nghĩa.
7. Log INFO khi bắt đầu/thành công, WARN cho lỗi nghiệp vụ và ERROR cho lỗi
   hệ thống. Log phải có transactionId nhưng không ghi số dư hoặc thông tin
   xác thực. Không được nuốt exception.
8. Chỉ dùng BigDecimal; không làm tròn ngầm trong service.

Xuất Account, AccountRepository, AccountService và custom exception hoàn
chỉnh. Giải thích ranh giới transaction, rollback và chiến lược khóa.
```

#### Vòng 3 - Context-specific Tuning và Test

```text
Tiếp tục từ phiên bản Vòng 2. Hãy hoàn thiện API nghiệp vụ chuyển tiền cho
Core Banking bằng Java 17, Spring Boot 3, Lombok, JUnit 5 và Mockito.

Yêu cầu:
1. transfer phải trả về TransactionResult bất biến gồm transactionId,
   status, fromAccountId, toAccountId, amount và completedAt.
2. Tạo enum TransactionStatus với giá trị SUCCESS.
3. Mỗi lần gọi tạo UUID transactionId và dùng cùng ID trong log/kết quả.
4. Viết JUnit test cho trường hợp số dư không đủ. Test phải xác nhận:
   - Ném đúng InsufficientBalanceException.
   - Số dư hai tài khoản không thay đổi.
   - Repository không thực hiện saveAll.
5. Giữ @Transactional, pessimistic lock, thứ tự khóa cố định, validation,
   custom exception và logging từ hai vòng trước.
6. Code phải chia theo đúng file, import đầy đủ và không dùng pseudo-code.

Cuối cùng, phân tích ngắn test này bảo vệ regression nào và nêu rõ unit test
không thay thế integration test kiểm chứng rollback với database thật.
```

### 3. Mã nguồn Java tối ưu cuối cùng

```java
// Account.java
package com.corehr.account;

import jakarta.persistence.Column;
import jakarta.persistence.Entity;
import jakarta.persistence.GeneratedValue;
import jakarta.persistence.GenerationType;
import jakarta.persistence.Id;
import java.math.BigDecimal;
import lombok.AccessLevel;
import lombok.Getter;
import lombok.NoArgsConstructor;

@Entity
@Getter
@NoArgsConstructor(access = AccessLevel.PROTECTED)
public class Account {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(nullable = false, precision = 19, scale = 2)
    private BigDecimal balance;

    Account(Long id, BigDecimal balance) {
        this.id = id;
        this.balance = balance;
    }

    public void debit(BigDecimal amount) {
        balance = balance.subtract(amount);
    }

    public void credit(BigDecimal amount) {
        balance = balance.add(amount);
    }
}

// AccountRepository.java
package com.corehr.account;

import jakarta.persistence.LockModeType;
import java.util.Optional;
import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.data.jpa.repository.Lock;
import org.springframework.data.jpa.repository.Query;
import org.springframework.data.repository.query.Param;

public interface AccountRepository extends JpaRepository<Account, Long> {

    @Lock(LockModeType.PESSIMISTIC_WRITE)
    @Query("select a from Account a where a.id = :id")
    Optional<Account> findByIdForUpdate(@Param("id") Long id);
}

// TransactionStatus.java
package com.corehr.account;

public enum TransactionStatus {
    SUCCESS
}

// TransactionResult.java
package com.corehr.account;

import java.math.BigDecimal;
import java.time.Instant;
import lombok.Builder;
import lombok.Value;

@Value
@Builder
public class TransactionResult {
    String transactionId;
    TransactionStatus status;
    Long fromAccountId;
    Long toAccountId;
    BigDecimal amount;
    Instant completedAt;
}

// TransferException.java
package com.corehr.account;

public abstract class TransferException extends RuntimeException {
    protected TransferException(String message) {
        super(message);
    }
}

// InvalidTransferException.java
package com.corehr.account;

public class InvalidTransferException extends TransferException {
    public InvalidTransferException(String message) {
        super(message);
    }
}

// AccountNotFoundException.java
package com.corehr.account;

public class AccountNotFoundException extends TransferException {
    public AccountNotFoundException(Long accountId) {
        super("Account not found: " + accountId);
    }
}

// InsufficientBalanceException.java
package com.corehr.account;

public class InsufficientBalanceException extends TransferException {
    public InsufficientBalanceException(Long accountId) {
        super("Insufficient balance for account: " + accountId);
    }
}

// AccountService.java
package com.corehr.account;

import java.math.BigDecimal;
import java.time.Instant;
import java.util.Arrays;
import java.util.UUID;
import lombok.RequiredArgsConstructor;
import lombok.extern.slf4j.Slf4j;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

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

        String transactionId = UUID.randomUUID().toString();
        log.info(
                "Transfer started: transactionId={}, fromAccountId={}, "
                        + "toAccountId={}",
                transactionId,
                fromAccountId,
                toAccountId);

        try {
            validateRequest(fromAccountId, toAccountId, amount);

            AccountPair accounts = loadAccountsInLockOrder(
                    fromAccountId, toAccountId);
            Account fromAccount = accounts.fromAccount;
            Account toAccount = accounts.toAccount;

            if (fromAccount.getBalance().compareTo(amount) < 0) {
                throw new InsufficientBalanceException(fromAccountId);
            }

            fromAccount.debit(amount);
            toAccount.credit(amount);
            accountRepository.saveAll(Arrays.asList(fromAccount, toAccount));

            TransactionResult result = TransactionResult.builder()
                    .transactionId(transactionId)
                    .status(TransactionStatus.SUCCESS)
                    .fromAccountId(fromAccountId)
                    .toAccountId(toAccountId)
                    .amount(amount)
                    .completedAt(Instant.now())
                    .build();

            log.info(
                    "Transfer completed: transactionId={}, status={}",
                    transactionId,
                    result.getStatus());
            return result;
        } catch (TransferException exception) {
            log.warn(
                    "Transfer rejected: transactionId={}, reason={}",
                    transactionId,
                    exception.getClass().getSimpleName());
            throw exception;
        } catch (RuntimeException exception) {
            log.error(
                    "Transfer failed unexpectedly: transactionId={}",
                    transactionId,
                    exception);
            throw exception;
        }
    }

    private void validateRequest(
            Long fromAccountId,
            Long toAccountId,
            BigDecimal amount) {

        if (fromAccountId == null || toAccountId == null) {
            throw new InvalidTransferException(
                    "Account IDs must not be null");
        }
        if (fromAccountId.equals(toAccountId)) {
            throw new InvalidTransferException(
                    "Source and destination accounts must be different");
        }
        if (amount == null || amount.signum() <= 0) {
            throw new InvalidTransferException(
                    "Transfer amount must be greater than zero");
        }
    }

    private AccountPair loadAccountsInLockOrder(
            Long fromAccountId,
            Long toAccountId) {

        Long firstId = fromAccountId.compareTo(toAccountId) < 0
                ? fromAccountId : toAccountId;
        Long secondId = fromAccountId.compareTo(toAccountId) < 0
                ? toAccountId : fromAccountId;

        Account first = loadAccountForUpdate(firstId);
        Account second = loadAccountForUpdate(secondId);

        return fromAccountId.equals(firstId)
                ? new AccountPair(first, second)
                : new AccountPair(second, first);
    }

    private Account loadAccountForUpdate(Long accountId) {
        return accountRepository.findByIdForUpdate(accountId)
                .orElseThrow(() -> new AccountNotFoundException(accountId));
    }

    private static class AccountPair {
        private final Account fromAccount;
        private final Account toAccount;

        private AccountPair(Account fromAccount, Account toAccount) {
            this.fromAccount = fromAccount;
            this.toAccount = toAccount;
        }
    }
}
```

### 4. JUnit Test cho trường hợp không đủ số dư

```java
package com.corehr.account;

import static org.junit.jupiter.api.Assertions.assertEquals;
import static org.junit.jupiter.api.Assertions.assertThrows;
import static org.mockito.ArgumentMatchers.any;
import static org.mockito.Mockito.never;
import static org.mockito.Mockito.verify;
import static org.mockito.Mockito.when;

import java.math.BigDecimal;
import java.util.Optional;
import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.extension.ExtendWith;
import org.mockito.Mock;
import org.mockito.junit.jupiter.MockitoExtension;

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
    void transferShouldFailWithoutChangingBalancesWhenFundsAreInsufficient() {
        Account fromAccount = new Account(
                1L, new BigDecimal("500.00"));
        Account toAccount = new Account(
                2L, new BigDecimal("200.00"));

        when(accountRepository.findByIdForUpdate(1L))
                .thenReturn(Optional.of(fromAccount));
        when(accountRepository.findByIdForUpdate(2L))
                .thenReturn(Optional.of(toAccount));

        assertThrows(
                InsufficientBalanceException.class,
                () -> accountService.transfer(
                        1L, 2L, new BigDecimal("600.00")));

        assertEquals(new BigDecimal("500.00"), fromAccount.getBalance());
        assertEquals(new BigDecimal("200.00"), toAccount.getBalance());
        verify(accountRepository, never()).saveAll(any());
    }
}
```

### 5. Ý nghĩa của Test và giới hạn kiểm chứng

Test bảo vệ ba hành vi quan trọng: service ném đúng exception nghiệp vụ, không thay đổi số dư trong bộ nhớ và không gọi lưu dữ liệu khi số dư không đủ. Điều này ngăn regression do một lần refactor vô tình debit trước khi validation hoàn tất.

Đây là unit test dùng Mockito nên không khởi tạo Spring proxy hoặc transaction database thật. Dự án vẫn cần integration test với database kiểm thử để chứng minh `@Transactional` thực sự rollback khi lần ghi thứ hai thất bại, đồng thời cần concurrency test để xác nhận chiến lược `PESSIMISTIC_WRITE` ngăn hai giao dịch đồng thời chi tiêu cùng số dư.

### 6. Kết luận

Ba vòng prompt tạo ra quá trình cải tiến có kiểm soát: Vòng 1 làm code chịu được dữ liệu lỗi, Vòng 2 bảo đảm nguyên tử, khả năng bảo trì và truy vết, Vòng 3 chuẩn hóa kết quả cùng test regression. Bản cuối vẫn cần được kiểm chứng bằng integration test và bổ sung ledger/audit record trước khi đáp ứng đầy đủ yêu cầu của một hệ thống ngân hàng Production.
