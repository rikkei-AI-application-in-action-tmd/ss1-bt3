# Bài 3: Đọc hiểu & Dò lỗi qua Prompt (AI Verification)

**Prompt mới do bạn thiết kế:**
Hàm `calculateVAT` dưới đây tính thuế VAT 10% nhưng chưa xử lý rủi ro khi giá trị hóa đơn (`amount`) là số âm hoặc bằng 0. Hãy chỉnh sửa lại đoạn code Java này để ném ra một ngoại lệ nếu `amount <= 0`.
```java
public class TaxCalculator {
    public static double calculateVAT(double amount) {
        return amount * 0.1;
    }
}
```

**Đoạn code Java đã được AI sửa đổi:**
```java
public class TaxCalculator {
    public static double calculateVAT(double amount) {
        if (amount <= 0) {
            throw new IllegalArgumentException("Giá trị hóa đơn phải lớn hơn 0");
        }
        return amount * 0.1;
    }
}
```
