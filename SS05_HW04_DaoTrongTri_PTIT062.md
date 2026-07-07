# BÀI 4: Phân tích & Lựa chọn (Prompt học kiến thức kỹ thuật nâng cao)

### 1. Đáp án lựa chọn
**Phương án B**

### 2. Phân tích chi tiết sự tối ưu của Phương án B
Phương án B là một kịch bản prompt hoàn hảo ứng dụng xuất sắc các nguyên lý học kỹ thuật nâng cao nhờ cấu trúc định hướng tư duy sư phạm vô cùng rõ ràng:

* **Giải thích đa cấp độ (Level-based Explanation):** AOP là một khái niệm cực kỳ trừu tượng. Việc yêu cầu AI giải thích ở Cấp độ 1 bằng các phép ẩn dụ thực tế (như "bộ lọc camera" áp chung một hiệu ứng lên nhiều bức ảnh, hoặc "trạm kiểm soát" chặn mọi xe đi qua đường cao tốc) giúp người học bẻ gãy rào cản nhận thức ban đầu. Khi đã nắm được tư duy cốt lõi, Cấp độ 2 sẽ giúp kết nối trực tiếp với các thuật ngữ kỹ thuật chuyên sâu (`Aspect`, `Pointcut`, `Advice`) một cách tự nhiên mà không bị ngợp.
* **Phân tích so sánh (Comparative Analysis):** Việc bắt AI lập bảng so sánh với OOP giúp người học định vị rõ ràng vị trí của AOP trong kiến trúc phần mềm. OOP phát triển theo trục dọc (kế thừa, đóng gói các thực thể nghiệp vụ), còn AOP xử lý theo trục ngang (Cắt ngang - Cross-cutting Concerns như Logging, Security). Nhìn vào bảng so sánh này, lập trình viên sẽ hiểu ngay khi nào nên dùng OOP và khi nào cần bổ trợ bằng AOP.
* **Ví dụ thực tiễn (Practical Examples):** Lý thuyết sẽ vô nghĩa nếu không có mã nguồn minh họa. Yêu cầu cung cấp code Spring Boot ngắn gọn, tập trung đúng vào `@Aspect`, kèm theo chú thích bằng tiếng Việt giúp người học chuyển hóa ngay lập tức kiến thức hàn lâm thành mã lệnh thực chiến có thể chạy thử trên IDE.

---

### 3. Phân tích lý do loại trừ các phương án còn lại

* **Phương án A (Tiếp cận ngây thơ - Zero-shot):** Câu lệnh quá chung chung sẽ kích hoạt cơ chế trả lời mang tính "sách giáo khoa" của AI. Kết quả nhận được thường là các định nghĩa khô khan được copy-paste bừa bãi, thiếu các phép ẩn dụ để hiểu bản chất và thiếu tính hệ thống, khiến người học nhanh chóng bị nản và rối loạn thuật ngữ.
* **Phương án C (Thực dụng mù quáng):** Phương án này chỉ tập trung vào việc "mì ăn liền" lấy đoạn code chạy được và cấu hình `pom.xml` chứ hoàn toàn không giúp ích gì cho mục đích học tập. Người học có thể copy đoạn code đó vào dự án chạy được, nhưng hoàn toàn mù mịt về việc tại sao nó chạy, không hiểu bản chất các thành phần, dẫn đến việc khi hệ thống lỗi hoặc cần mở rộng Pointcut sẽ hoàn toàn bất lực.

---

### 4. Mã nguồn Java ví dụ Aspect ghi log (Kết quả từ Prompt B)

Dưới đây là đoạn mã nguồn Java sử dụng Spring AOP để tự động ghi log thời gian thực thi của các phương thức trong tầng Service mà không cần can thiệp vào mã nguồn cũ:

```java
import lombok.extern.slf4j.Slf4j;
import org.aspectj.lang.ProceedingJoinPoint;
import org.aspectj.lang.annotation.Around;
import org.aspectj.lang.annotation.Aspect;
import org.aspectj.lang.annotation.Pointcut;
import org.springframework.stereotype.Component;

@Aspect      // Khai báo đây là một Aspect (Khía cạnh hệ thống)
@Component   // Đăng ký Aspect này như một Spring Bean để framework quản lý
@Slf4j       // Tích hợp thư viện ghi log tự động từ Lombok
public class LoggingAspect {

    /**
     * Định nghĩa một Pointcut (Điểm cắt).
     * Biểu thức bên trong chỉ định rằng: Aspect này sẽ áp dụng cho TẤT CẢ các phương thức
     * nằm trong các class thuộc package 'com.example.service' (và các package con của nó).
     */
    @Pointcut("execution(* com.example.service..*.*(..))")
    public void serviceMethods() {
        // Phương thức này chỉ đóng vai trò làm cái nhãn định danh cho Pointcut, không chứa code logic.
    }

    /**
     * Sử dụng Advice @Around (Xung quanh phương thức).
     * Đây là loại Advice mạnh mẽ nhất, cho phép can thiệp vào cả TRƯỚC và SAU khi phương thức mục tiêu chạy,
     * cực kỳ phù hợp để đo đạc thời gian thực thi.
     */
    @Around("serviceMethods()")
    public Object logExecutionTime(ProceedingJoinPoint joinPoint) throws Throwable {
        // --- LOGIC TRƯỚC KHI HÀM CHẠY (Tương đương @Before) ---
        long startTime = System.currentTimeMillis();
        String className = joinPoint.getTarget().getClass().getSimpleName();
        String methodName = joinPoint.getSignature().getName();

        log.info(">>> [AOP START] Bắt đầu thực thi phương thức: {}.{}()", className, methodName);

        Object result;
        try {
            // Cho phép phương thức gốc thực thi và lấy kết quả trả về
            result = joinPoint.proceed(); 
        } catch (Throwable throwable) {
            log.error("!!! [AOP ERROR] Phương thức {}.{}() xảy ra lỗi: {}", className, methodName, throwable.getMessage());
            throw throwable; // Ném lại lỗi để không làm thay đổi luồng xử lý gốc của ứng dụng
        }

        // --- LOGIC SAU KHI HÀM CHẠY THÀNH CÔNG (Tương đương @After/@AfterReturning) ---
        long endTime = System.currentTimeMillis();
        long executionTime = endTime - startTime;

        log.info("<<< [AOP END] Kết thúc phương thức: {}.{}() - Thời gian xử lý: {} ms", className, methodName, executionTime);

        return result; // Trả lại kết quả cho luồng chạy gốc
    }
}
```
