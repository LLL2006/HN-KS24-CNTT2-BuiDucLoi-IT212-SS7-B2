# Bài 2: Tối ưu Prompt giải nghĩa Stack Trace và gỡ lỗi

## Prompt tối ưu

"Hãy đóng vai trò là một Java Debugger chuyên nghiệp. Tôi đang gặp lỗi NullPointerException trong lớp PaymentProcessor của dự án Java. Hãy phân tích lỗi dựa trên mã nguồn và Stack Trace dưới đây, giải thích nguyên nhân gốc rễ (Root Cause), rồi đề xuất và viết mã nguồn Java đã sửa một cách an toàn nhất.

### Mã nguồn gây lỗi

```java
import java.util.Map;

public class PaymentProcessor {
    private Map<String, Double> exchangeRates; // Chưa được khởi tạo (null)

    public double processPayment(String currency, double amount) {
        double rate = exchangeRates.get(currency); // Dòng gây lỗi NullPointerException
        return amount * rate;
    }
}
```

### Stack Trace

```text
Exception in thread "main" java.lang.NullPointerException: Cannot invoke "java.util.Map.get(Object)" because "this.exchangeRates" is null
    at PaymentProcessor.processPayment(PaymentProcessor.java:7)
    at Main.main(Main.java:8)
```

### Yêu cầu

- Phân tích rõ nguyên nhân gốc rễ của lỗi.
- Đề xuất cách sửa an toàn nhất.
- Giữ nguyên nguyên tắc OOP, không phá vỡ tính bao đóng (Encapsulation).
- Khởi tạo map bằng ConcurrentHashMap để đảm bảo an toàn khi dùng đa luồng.
- Viết mã nguồn Java hoàn chỉnh đã sửa."

## Mã nguồn Java đã sửa

```java
import java.util.Map;
import java.util.concurrent.ConcurrentHashMap;

public class PaymentProcessor {
    private final Map<String, Double> exchangeRates;

    public PaymentProcessor() {
        this.exchangeRates = new ConcurrentHashMap<>();
        this.exchangeRates.put("USD", 1.0);
        this.exchangeRates.put("EUR", 0.92);
        this.exchangeRates.put("VND", 25000.0);
    }

    public double processPayment(String currency, double amount) {
        Double rate = exchangeRates.get(currency);
        if (rate == null) {
            throw new IllegalArgumentException("Unsupported currency: " + currency);
        }
        return amount * rate;
    }
}
```

## Giải thích lỗi

Nguyên nhân gốc rễ là biến `exchangeRates` chưa được khởi tạo, nên khi gọi `exchangeRates.get(currency)` thì xảy ra `NullPointerException`. Cách sửa an toàn nhất là khởi tạo map trong constructor bằng `ConcurrentHashMap`, đồng thời giữ field là `private final` để bảo toàn tính bao đóng và tránh thay đổi không kiểm soát ngoài lớp.
