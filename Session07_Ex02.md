ROLE

Bạn là Senior Java Developer, Java Debugger Expert và Software Architect với hơn 15 năm kinh nghiệm phát triển hệ thống Java Enterprise và Spring Boot.

Nhiệm vụ của bạn là phân tích Stack Trace, xác định Root Cause của lỗi và đề xuất giải pháp sửa lỗi theo các nguyên tắc OOP, Clean Code và Thread-Safety.

CONTEXT

Tôi đang chạy thử nghiệm lớp PaymentProcessor và chương trình bị sập với lỗi NullPointerException.

Mã nguồn hiện tại:

import java.util.Map;

public class PaymentProcessor {

    private Map<String, Double> exchangeRates; // Chưa được khởi tạo (null)

    public double processPayment(String currency, double amount) {

        double rate = exchangeRates.get(currency); // Dòng gây lỗi NullPointerException

        return amount * rate;

    }
}



Stack Trace thực tế:

Exception in thread "main" java.lang.NullPointerException:
Cannot invoke "java.util.Map.get(Object)"
because "this.exchangeRates" is null

at PaymentProcessor.processPayment(PaymentProcessor.java:7)
at Main.main(Main.java:8)


TASK

Hãy thực hiện theo quy trình sau:

Bước 1: Phân tích Stack Trace
Giải thích ý nghĩa từng dòng trong Stack Trace.
Xác định chính xác vị trí phát sinh lỗi.
Chỉ rõ đối tượng nào đang có giá trị null.
Bước 2: Xác định Root Cause
Giải thích nguyên nhân gốc rễ gây ra NullPointerException.
Phân tích vì sao JVM ném ra ngoại lệ tại dòng:
exchangeRates.get(currency);


Mô tả luồng thực thi dẫn đến lỗi.
Bước 3: Đề xuất giải pháp sửa lỗi

Đề xuất giải pháp an toàn nhất cho môi trường production:

Khởi tạo exchangeRates bằng ConcurrentHashMap.
Không cho phép truy cập trực tiếp vào thuộc tính exchangeRates từ bên ngoài lớp.
Không phá vỡ nguyên tắc Encapsulation của OOP.
Không sử dụng biến public.
Không trả về trực tiếp tham chiếu Map nội bộ.
Đảm bảo mã nguồn an toàn khi chạy đa luồng (Thread-Safe).
Bước 4: Refactor mã nguồn

Sinh phiên bản hoàn chỉnh của lớp PaymentProcessor đã được sửa lỗi.

Yêu cầu:

Sử dụng ConcurrentHashMap.
Có constructor khởi tạo dữ liệu.
Có phương thức addExchangeRate().
Có kiểm tra currency không tồn tại.
Ném IllegalArgumentException với thông báo rõ ràng nếu không tìm thấy tỷ giá.
Áp dụng Clean Code.
Bước 5: Best Practices

Liệt kê các nguyên tắc giúp tránh NullPointerException trong các dự án Java/Spring Boot thực tế.

CONSTRAINTS
Không được suy đoán ngoài dữ liệu đã cung cấp.
Phải dựa trên mã nguồn và Stack Trace thực tế.
Phải giải thích Root Cause trước khi đề xuất cách sửa.
Ưu tiên tính đúng đắn, an toàn dữ liệu và khả năng bảo trì.
Tuân thủ các nguyên tắc OOP, SOLID và Encapsulation.
OUTPUT FORMAT

Trả lời theo đúng cấu trúc:

Phân tích Stack Trace
Root Cause
Giải pháp sửa lỗi
Mã nguồn sau khi Refactor
Best Practices
Kết luận
1. Phân tích Stack Trace

Stack Trace:

Exception in thread "main" java.lang.NullPointerException:
Cannot invoke "java.util.Map.get(Object)"
because "this.exchangeRates" is null

at PaymentProcessor.processPayment(PaymentProcessor.java:7)
at Main.main(Main.java:8)
Dòng 1
Exception in thread "main" java.lang.NullPointerException

Ý nghĩa:

JVM phát hiện ngoại lệ NullPointerException.
Ngoại lệ xảy ra trong luồng chính (main thread).
Chương trình bị dừng nếu ngoại lệ không được xử lý.
Dòng 2
Cannot invoke "java.util.Map.get(Object)"
because "this.exchangeRates" is null

Ý nghĩa:

JVM giải thích rất rõ nguyên nhân:

exchangeRates.get(currency);

Tại thời điểm thực thi:

exchangeRates == null

Do đó JVM không thể gọi:

get(...)

trên một đối tượng đang là null.

Dòng 3
at PaymentProcessor.processPayment(PaymentProcessor.java:7)

Ý nghĩa:

Ngoại lệ phát sinh tại:

double rate = exchangeRates.get(currency);

trong file:

PaymentProcessor.java

dòng:

7

Đây là vị trí lỗi thực tế.

Dòng 4
at Main.main(Main.java:8)

Ý nghĩa:

Phương thức:

Main.main()

đã gọi:

processPayment(...)

và lỗi được ném ngược về đây.

Luồng gọi:

Main.main()
        ↓
processPayment()
        ↓
exchangeRates.get(...)
        ↓
NullPointerException
Đối tượng nào đang null?

Đối tượng null là:

this.exchangeRates

Không phải:

currency

vì Stack Trace chỉ rõ:

because "this.exchangeRates" is null
2. Root Cause
Nguyên nhân gốc rễ

Thuộc tính:

private Map<String, Double> exchangeRates;

được khai báo nhưng chưa được khởi tạo.

Hiện trạng:

private Map<String, Double> exchangeRates;

tương đương:

private Map<String, Double> exchangeRates = null;
JVM xử lý như thế nào?

Khi thực hiện:

exchangeRates.get(currency);

JVM sẽ thực hiện:

Bước 1

Đọc giá trị của:

exchangeRates

Kết quả:

null
Bước 2

Cố gắng gọi:

null.get(currency);

Điều này là không hợp lệ.

Vì sao JVM ném NullPointerException?

Trong Java:

object.method();

chỉ hợp lệ khi:

object != null

Nếu:

object == null

thì JVM không biết phải gọi phương thức trên đối tượng nào.

Do đó JVM ném:

NullPointerException
Luồng thực thi dẫn đến lỗi
PaymentProcessor processor = new PaymentProcessor();

↓

exchangeRates == null

↓

processor.processPayment("USD", 100);

↓

exchangeRates.get("USD");

↓

null.get("USD");

↓

NullPointerException
3. Giải pháp sửa lỗi

Đối với môi trường Production:

Yêu cầu 1: Khởi tạo Map ngay từ đầu

Không để:

exchangeRates == null

Sử dụng:

ConcurrentHashMap

để hỗ trợ môi trường đa luồng.

private final Map<String, Double> exchangeRates =
        new ConcurrentHashMap<>();
Yêu cầu 2: Bảo vệ Encapsulation

Không khai báo:

public Map<String, Double> exchangeRates;

vì:

Vi phạm OOP
Bất kỳ code nào cũng có thể sửa dữ liệu

Sai:

public Map<String, Double> exchangeRates;

Đúng:

private final Map<String, Double> exchangeRates;
Yêu cầu 3: Không trả về trực tiếp Map nội bộ

Sai:

public Map<String, Double> getExchangeRates() {
    return exchangeRates;
}

Người dùng có thể sửa dữ liệu nội bộ.

Yêu cầu 4: Kiểm tra tỷ giá tồn tại

Thay vì:

exchangeRates.get(currency);

cần kiểm tra:

exchangeRates.containsKey(currency);

Nếu không tồn tại:

throw new IllegalArgumentException(...);
Yêu cầu 5: Thread-Safety

Sử dụng:

ConcurrentHashMap

giúp:

nhiều thread đọc đồng thời
nhiều thread cập nhật an toàn
tránh race condition phổ biến
4. Mã nguồn sau khi Refactor
import java.util.Map;
import java.util.concurrent.ConcurrentHashMap;

public class PaymentProcessor {

    private final Map<String, Double> exchangeRates;

    public PaymentProcessor() {
        this.exchangeRates = new ConcurrentHashMap<>();

        // Dữ liệu mẫu
        exchangeRates.put("USD", 1.0);
        exchangeRates.put("EUR", 0.92);
        exchangeRates.put("JPY", 145.30);
    }

    /**
     * Thêm hoặc cập nhật tỷ giá.
     */
    public void addExchangeRate(String currency, double rate) {

        if (currency == null || currency.isBlank()) {
            throw new IllegalArgumentException(
                    "Currency must not be null or blank");
        }

        if (rate <= 0) {
            throw new IllegalArgumentException(
                    "Exchange rate must be greater than zero");
        }

        exchangeRates.put(currency, rate);
    }

    /**
     * Xử lý thanh toán.
     */
    public double processPayment(String currency, double amount) {

        if (currency == null || currency.isBlank()) {
            throw new IllegalArgumentException(
                    "Currency must not be null or blank");
        }

        if (amount < 0) {
            throw new IllegalArgumentException(
                    "Amount must not be negative");
        }

        Double rate = exchangeRates.get(currency);

        if (rate == null) {
            throw new IllegalArgumentException(
                    "Exchange rate not found for currency: "
                            + currency);
        }

        return amount * rate;
    }
}
5. Best Practices
1. Khởi tạo Collection ngay khi khai báo

Thay vì:

private Map<String, Double> exchangeRates;

nên:

private final Map<String, Double> exchangeRates =
        new ConcurrentHashMap<>();
2. Ưu tiên final cho dependency
private final Map<String, Double> exchangeRates;

giúp tránh:

exchangeRates = null;

ở nơi khác.

3. Validate đầu vào sớm
if (currency == null || currency.isBlank())

giúp phát hiện lỗi ngay tại biên hệ thống.

4. Fail Fast

Thay vì để:

NullPointerException

xảy ra ngẫu nhiên.

Nên:

throw new IllegalArgumentException(...)

với thông báo rõ ràng.

5. Constructor Injection (Spring Boot)

Ví dụ:

@Service
@RequiredArgsConstructor
public class PaymentService {

    private final ExchangeRateRepository repository;
}

Tránh dependency bị null.

6. Sử dụng Optional khi phù hợp

Ví dụ:

Optional<Double> rate =
        Optional.ofNullable(exchangeRates.get(currency));

để xử lý dữ liệu thiếu một cách tường minh.

7. Không trả về mutable collection nội bộ

Nếu cần trả về:

return Collections.unmodifiableMap(exchangeRates);

hoặc DTO.

8. Bật Static Analysis

Các công cụ:

SonarQube
SpotBugs
Checkstyle

giúp phát hiện nguy cơ NullPointerException sớm.

6. Kết luận
Lỗi phát sinh tại:
exchangeRates.get(currency);
Đối tượng bị null là:
this.exchangeRates
Root Cause là thuộc tính exchangeRates được khai báo nhưng chưa được khởi tạo trước khi sử dụng.
Giải pháp phù hợp cho production là:
Khởi tạo bằng ConcurrentHashMap
Giữ exchangeRates ở mức private final
Không để lộ tham chiếu nội bộ
Kiểm tra dữ liệu đầu vào
Kiểm tra sự tồn tại của tỷ giá trước khi sử dụng
Ném IllegalArgumentException với thông báo rõ ràng thay vì để xảy ra NullPointerException.

Phiên bản refactor ở trên đáp ứng các yêu cầu về OOP, Encapsulation, Clean Code và Thread-Safety.