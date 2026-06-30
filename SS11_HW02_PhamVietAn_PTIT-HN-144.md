# BÀI 2: TỐI ƯU PROMPT SINH DOCSTRING & GIẢI THÍCH LOGIC

## 1. Phân tích lỗ hổng của Prompt thô sơ cũ
Prompt cũ của thực tập sinh:
> "Giải thích hàm này làm gì và thêm comment vào code giúp tôi: [Đoạn code]"

**Lỗ hổng của prompt thô sơ này bao gồm:**
*   **Thiếu vai trò (Role):** Không định hình AI dưới một vai trò chuyên gia (như Senior Developer hoặc Business Analyst). AI sẽ trả lời với tư cách là một chatbot chung chung, dẫn đến cách giải thích khô khan mang tính kỹ thuật thuần túy (ví dụ: "nếu b bằng 1 thì nhân 0.9") thay vì giải thích theo góc độ nghiệp vụ kinh doanh của dự án.
*   **Thiếu ngữ cảnh nghiệp vụ (Context):** Không cung cấp ngữ cảnh rằng đây là hệ thống thương mại điện tử TechShop và không cung cấp ý nghĩa thực sự của các biến viết tắt vô nghĩa (`a`, `b`, `c`). AI không thể tự đoán đúng 100% rằng `b=1` là hạng Silver, `b=2` là hạng Gold hay `c` là voucher freeship giảm 30.000 VNĐ.
*   **Thiếu ràng buộc (Constraints):** Không yêu cầu AI phải đổi tên biến vô nghĩa sang tên có nghĩa theo tiêu chuẩn Clean Code, cũng như không yêu cầu chuẩn viết comment cụ thể (như chuẩn Javadoc). AI có thể sinh ra comment quá sơ sài hoặc quá rườm rà (comment từng dòng không cần thiết).
*   **Thiếu định dạng đầu ra (Format):** Không yêu cầu cấu trúc kết quả trả về, dẫn đến việc AI trả về nội dung lộn xộn, trộn lẫn giải thích và code, gây khó khăn cho việc tích hợp vào tài liệu kỹ thuật của dự án.

---

## 2. Thiết kế Prompt tối ưu mới (Mega-Prompt)

Dưới đây là prompt tối ưu được thiết kế dựa trên cấu trúc 5 thành phần để gửi cho AI:

```markdown
Đóng vai trò là một Senior Java Developer kiêm Business Analyst chuyên nghiệp cho hệ thống E-commerce.

Nhiệm vụ: Hãy phân tích, giải thích nghiệp vụ, đổi tên biến có nghĩa (refactor) và sinh tài liệu Javadoc kèm comment inline cho đoạn code Java (hàm cD) dưới đây.

Ngữ cảnh: Đoạn code này nằm trong module tính toán chiết khấu (Discount) của hệ thống thương mại điện tử TechShop. Các biến vô nghĩa có ý nghĩa nghiệp vụ thực tế như sau:
- cD: Viết tắt của calculateDiscountedAmount (Tính số tiền sau chiết khấu).
- a: Tổng giá trị đơn hàng trước khi giảm giá (orderAmount).
- b: Phân hạng thành viên của khách hàng (membershipRank), trong đó b = 1 đại diện cho hạng Silver (giảm 10%), b = 2 đại diện cho hạng Gold (giảm 20%), các giá trị khác không được giảm giá thành viên.
- c: Trạng thái áp dụng voucher miễn phí vận chuyển (hasFreeshipVoucher), nếu đúng (true) thì giảm trừ trực tiếp 30.000 VNĐ tiền vận chuyển vào tổng tiền đơn hàng.

Ràng buộc kỹ thuật:
1. Đổi tên hàm cD và các biến a, b, c thành các tên có nghĩa, rõ ràng theo chuẩn Clean Code.
2. Sinh Javadoc chuẩn Java cho hàm mới sau khi refactor (mô tả hàm, giải thích chi tiết ý nghĩa các tham số @param, giá trị trả về @return).
3. Thêm inline comment giải thích rõ nghiệp vụ tại các dòng logic kiểm tra hạng thành viên và trừ tiền voucher freeship.
4. Giữ nguyên logic nghiệp vụ và phép tính toán gốc, đảm bảo không làm thay đổi kết quả đầu ra. Đảm bảo số tiền cuối cùng không bị âm (nếu nhỏ hơn 0 thì trả về 0).
5. Trả về mã nguồn Java sạch đẹp nhất.

Định dạng đầu ra:
- Đầu tiên, cung cấp bảng ánh xạ (Mapping Table) chỉ rõ sự thay đổi từ tên biến cũ sang tên biến mới và ý nghĩa của chúng.
- Tiếp theo, cung cấp đoạn code Java hoàn chỉnh sau khi refactor (chứa đầy đủ Javadoc và inline comments) đặt trong một code block Markdown duy nhất.
- Cuối cùng, tóm tắt ngắn gọn logic nghiệp vụ của hàm bằng tiếng Việt (2-3 câu).

Đoạn code gốc cần xử lý:
public double cD(double a, int b, boolean c) {
    double d = a;
    if (b == 1) {
        d = a * 0.9;
    } else if (b == 2) {
        d = a * 0.8;
    }
    if (c) {
        d -= 30000;
    }
    return d < 0 ? 0 : d;
}
```

---

## 3. Nhật ký thực nghiệm với AI (Prompt & Response)

Dưới đây là toàn bộ nội dung tương tác chạy thử nghiệm Prompt tối ưu trên hệ thống AI:

### **Nội dung Prompt gửi AI:**
*(Sử dụng nội dung Prompt tối ưu ở mục 2)*

### **Phản hồi của AI (Response):**

```markdown
Chào bạn, dưới đây là kết quả phân tích, refactor và tài liệu hóa đoạn code legacy theo yêu cầu nghiệp vụ của hệ thống TechShop.

### 1. Bảng ánh xạ tên biến và ý nghĩa nghiệp vụ
| Tên biến cũ | Tên biến mới sau Refactor | Kiểu dữ liệu | Ý nghĩa nghiệp vụ |
| :--- | :--- | :--- | :--- |
| `cD` | `calculateDiscountedAmount` | `double` | Phương thức tính tổng số tiền đơn hàng sau khi áp dụng chiết khấu thành viên và voucher. |
| `a` | `orderAmount` | `double` | Tổng giá trị đơn hàng ban đầu trước khi áp dụng giảm giá. |
| `b` | `membershipRank` | `int` | Phân hạng thành viên của khách hàng (`1` = Silver (giảm 10%), `2` = Gold (giảm 20%)). |
| `c` | `hasFreeshipVoucher` | `boolean` | Trạng thái áp dụng voucher freeship (`true` sẽ được giảm thêm 30.000 VNĐ). |
| `d` | `discountedAmount` | `double` | Biến trung gian lưu trữ số tiền sau khi đã trừ các khoản giảm giá. |

---

### 2. Mã nguồn Java sau khi Refactor (đầy đủ Javadoc và Inline Comments)

```java
/**
 * Tính toán tổng số tiền đơn hàng cuối cùng sau khi áp dụng các chương trình ưu đãi
 * bao gồm chiết khấu theo hạng thành viên (Silver/Gold) và voucher miễn phí vận chuyển.
 * 
 * Quy tắc nghiệp vụ:
 * - Hạng Silver (membershipRank = 1): Giảm giá 10% trên tổng giá trị đơn hàng.
 * - Hạng Gold (membershipRank = 2): Giảm giá 20% trên tổng giá trị đơn hàng.
 * - Voucher Freeship (hasFreeshipVoucher = true): Giảm trừ trực tiếp 30.000 VNĐ.
 * - Số tiền thanh toán cuối cùng đảm bảo không âm (luôn >= 0).
 *
 * @param orderAmount       Tổng giá trị đơn hàng gốc trước khi giảm giá (đơn vị: VNĐ)
 * @param membershipRank    Phân hạng thành viên của khách hàng (1: Silver, 2: Gold, khác: không giảm)
 * @param hasFreeshipVoucher Trạng thái áp dụng voucher freeship (true: giảm thêm 30.000 VNĐ, false: không)
 * @return                  Số tiền cuối cùng khách hàng cần thanh toán sau chiết khấu (đơn vị: VNĐ)
 */
public double calculateDiscountedAmount(double orderAmount, int membershipRank, boolean hasFreeshipVoucher) {
    double discountedAmount = orderAmount;

    // Bước 1: Áp dụng chiết khấu theo phân hạng thành viên (Silver giảm 10%, Gold giảm 20%)
    if (membershipRank == 1) {
        discountedAmount = orderAmount * 0.9; // Hạng Silver: Chiết khấu 10%
    } else if (membershipRank == 2) {
        discountedAmount = orderAmount * 0.8; // Hạng Gold: Chiết khấu 20%
    }

    // Bước 2: Áp dụng giảm trừ từ voucher freeship (trị giá cố định 30.000 VNĐ)
    if (hasFreeshipVoucher) {
        discountedAmount -= 30000; // Khấu trừ trực tiếp 30.000 VNĐ tiền vận chuyển vào đơn hàng
    }

    // Bước 3: Đảm bảo số tiền thanh toán cuối cùng không bị âm
    return discountedAmount < 0 ? 0 : discountedAmount;
}
```

---

### 3. Tóm tắt logic nghiệp vụ
Hàm này thực hiện tính số tiền thanh toán cuối cùng cho khách hàng mua sắm tại TechShop qua 3 bước: Đầu tiên, kiểm tra hạng thành viên của khách hàng để áp dụng giảm giá trực tiếp trên giá trị đơn hàng (10% cho Silver và 20% cho Gold). Tiếp theo, hệ thống kiểm tra nếu khách hàng có áp dụng voucher freeship thì sẽ giảm tiếp 30.000 VNĐ tiền vận chuyển. Cuối cùng, hàm trả về kết quả số tiền và đảm bảo nếu các khoản giảm giá vượt quá giá trị đơn hàng khiến tổng tiền bị âm thì số tiền thanh toán sẽ được đặt về mức tối thiểu là 0 VNĐ.
```
