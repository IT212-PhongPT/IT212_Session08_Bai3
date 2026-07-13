# BÀI 3: Thực hành Refactor Clean Code - Refinement Process

* **Họ và tên:** Phạm Thanh Phong
* **Mã sinh viên:** N24DTCN120
* **Lớp:** IT212 - AI Application in Action

---

## 1. Phân tích các điểm vi phạm Clean Code của mã nguồn ban đầu

Đoạn mã nguồn thô ban đầu vi phạm nhiều nguyên tắc thiết kế mã nguồn sạch (Clean Code):

1. **Lồng điều kiện quá sâu (Arrow Anti-Pattern):**
   - Đoạn code lồng nhau tới 6 lớp `if` (`if (list != null)` -> `for` -> `if (a != null)` -> `if (a.getBranch().equals(branch))` -> `if (activeOnly)` -> `if (a.getStatus().equals("ACTIVE"))` -> `if (a.getBalance() > 0)`). Cấu trúc lồng sâu dạng hình mũi tên này làm tăng độ phức tạp của luồng điều khiển, khiến mã nguồn cực kỳ khó đọc, khó gỡ lỗi và khó viết unit test.
2. **Đặt tên biến viết tắt vô nghĩa:**
   - Tên phương thức `calc` không mô tả rõ hành động. Các biến `list` (nên là `accounts`), `a` (nên là `account`), `total` (nên là `totalBalance`) đều được đặt rất cẩu thả.
3. **Nguy cơ lỗi NullPointerException (NPE) cao:**
   - Sử dụng `a.getBranch().equals(branch)` và `a.getStatus().equals("ACTIVE")` rất dễ gây ra NPE nếu `getBranch()` hoặc `getStatus()` trả về giá trị `null` từ cơ sở dữ liệu.
4. **Viết code theo phong cách thủ tục (Imperative Programming):**
   - Duyệt vòng lặp `for` và cộng dồn thủ công làm code dài dòng. Java hiện đại khuyến khích viết theo phong cách khai báo (Declarative) sử dụng Stream API để tăng tính dễ đọc.
5. **Thiếu Logging ghi vết:**
   - Không có bất kỳ log ghi nhận số lượng tài khoản được duyệt qua hoặc thông báo kết quả tính toán cuối cùng để phục vụ việc kiểm toán (Audit).

---

## 2. Chi tiết nội dung 3 lượt Prompt tương ứng với 3 vòng cải tiến

### Vòng 1: Cải thiện tính mạnh mẽ và cấu trúc phẳng (Robustness & Clean Code)
> **Nội dung Prompt:**
> *"Hãy đóng vai trò là một Java Senior Developer. Hãy refactor lớp `LedgerBalanceCalculator` dưới đây để tăng tính mạnh mẽ (Robustness) và làm sạch mã nguồn:
> 1. Loại bỏ cấu trúc `if-else` lồng nhau sâu bằng kỹ thuật điều kiện bảo vệ (Guard Clauses / Return Early). Hãy kiểm tra `list == null` để trả về sớm giá trị 0.
> 2. Đổi tên phương thức và các biến viết tắt sang dạng rõ nghĩa theo quy ước đặt tên CamelCase (ví dụ: đổi `calc` thành `calculateTotalBalance`, `list` thành `accounts`, `a` thành `account`, `total` thành `totalBalance`).
> 3. Sử dụng các câu lệnh so sánh an toàn chống NullPointerException (ví dụ: dùng `"ACTIVE".equals(account.getStatus())` hoặc sử dụng so sánh an toàn cho thuộc tính chi nhánh).
> 
> Mã nguồn gốc:
> [Dán mã nguồn gốc vào đây]"*

### Vòng 2: Tối ưu hiệu năng và dễ bảo trì (Maintainability & OOP)
> **Nội dung Prompt:**
> *"Dựa trên mã nguồn đã sửa ở lượt 1, hãy tiếp tục tối ưu hóa bằng các tính năng của Java hiện đại:
> 1. Thay thế toàn bộ vòng lặp `for` và các câu điều kiện bảo vệ bên trong bằng **Java 17 Stream API** (sử dụng các bộ lọc `.filter()` và ánh xạ tính tổng `.mapToDouble()`, `.sum()`) để mã nguồn ngắn gọn, mang tính khai báo và dễ hiểu hơn.
> 2. Bổ sung chú thích `@Transactional(readOnly = true)` của Spring Framework ở cấp độ phương thức để tối ưu hóa hiệu năng truy vấn chỉ đọc (read-only) đối với cơ sở dữ liệu dưới Spring Boot."*

### Vòng 3: Tích hợp Logging hệ thống (Logging & Context Tuning)
> **Nội dung Prompt:**
> *"Từ mã nguồn ở vòng 2, hãy thực hiện tinh chỉnh đầu ra cuối cùng sẵn sàng chạy Production:
> 1. Tích hợp thư viện Lombok bằng cách khai báo annotation `@Slf4j` cho lớp `LedgerBalanceCalculator`.
> 2. Sử dụng log cấp độ `log.info` để ghi nhận thông tin chi tiết: Tên chi nhánh đang tính toán, tổng số lượng tài khoản thực tế được quét qua trong luồng xử lý, và kết quả tổng số dư tiền tính được.
> 3. Cung cấp mã nguồn Java 17 hoàn chỉnh sau khi refactor."*

---

## 3. Minh chứng chạy thực tế - Phản hồi từ lượt chat cuối cùng

### Phản hồi từ AI:

> Dưới đây là mã nguồn Java 17 hoàn chỉnh của lớp `LedgerBalanceCalculator` sau quy trình cải tiến 3 vòng, đảm bảo hoàn toàn tính phẳng (no nesting), hướng khai báo (Stream API) và ghi nhật ký hệ thống đầy đủ:

#### Giả lập thực thể: `Account.java`
```java
package com.example.securebank.model;

import lombok.AllArgsConstructor;
import lombok.Getter;
import lombok.NoArgsConstructor;
import lombok.Setter;

@Getter
@Setter
@NoArgsConstructor
@AllArgsConstructor
public class Account {
    private String branch;
    private String status;
    private double balance;
}
```

#### Lớp dịch vụ đã tối ưu: `LedgerBalanceCalculator.java`
```java
package com.example.securebank.service;

import com.example.securebank.model.Account;
import lombok.extern.slf4j.Slf4j;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;
import java.util.List;

@Slf4j
@Service
public class LedgerBalanceCalculator {

    private static final String ACTIVE_STATUS = "ACTIVE";

    /**
     * Tính tổng số dư tài khoản của một chi nhánh ngân hàng.
     * Sử dụng Java 17 Stream API và tối ưu hóa giao dịch chỉ đọc.
     *
     * @param accounts     Danh sách các tài khoản
     * @param targetBranch Chi nhánh mục tiêu cần tính toán
     * @param activeOnly   Chỉ tính toán các tài khoản đang hoạt động (ACTIVE)
     * @return double Tổng số dư
     */
    @Transactional(readOnly = true)
    public double calculateTotalBalance(List<Account> accounts, String targetBranch, boolean activeOnly) {
        log.info("Bắt đầu tính tổng số dư tài khoản cho chi nhánh: '{}' | Chỉ tài khoản hoạt động: {}", targetBranch, activeOnly);

        // Điều kiện bảo vệ: Trả về sớm nếu danh sách tài khoản đầu vào null hoặc rỗng
        if (accounts == null || accounts.isEmpty()) {
            log.warn("Danh sách tài khoản đầu vào bị null hoặc rỗng. Trả về tổng số dư = 0.0");
            return 0.0;
        }

        // Tận dụng Java 17 Stream API để xử lý lọc và cộng tổng khai báo
        double totalBalance = accounts.stream()
                .filter(account -> account != null) // Bỏ qua phần tử null trong list
                .filter(account -> targetBranch.equals(account.getBranch())) // Lọc theo chi nhánh (Tránh NPE nếu branch null)
                .filter(account -> !activeOnly || ACTIVE_STATUS.equals(account.getStatus())) // Lọc tài khoản hoạt động nếu có yêu cầu
                .filter(account -> account.getBalance() > 0) // Chỉ tính tài khoản có số dư dương
                .mapToDouble(Account::getBalance)
                .sum();

        // Đếm số lượng tài khoản thỏa mãn điều kiện để ghi log đối soát
        long processedAccountsCount = accounts.stream()
                .filter(account -> account != null 
                        && targetBranch.equals(account.getBranch())
                        && (!activeOnly || ACTIVE_STATUS.equals(account.getStatus()))
                        && account.getBalance() > 0)
                .count();

        log.info("Hoàn tất tính toán chi nhánh '{}'. Số lượng tài khoản khớp: {}/{} | Tổng số dư: {}", 
                 targetBranch, processedAccountsCount, accounts.size(), totalBalance);

        return totalBalance;
    }
}
```
