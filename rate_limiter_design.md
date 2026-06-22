# BÀI 5: SÁNG TẠO (RATE LIMITER DESIGN PROCESS & CHAT LOG)
## THIẾT KẾ BỘ GIỚI HẠN TẦN SUẤT TRUY CẬP PHÂN TÁN CHO CỔNG API GATEWAY "SAFEPAY"

---

### I. MÔ TẢ Ý ĐỒ THIẾT KẾ QUY TRÌNH 3 BƯỚC

Ý đồ thiết kế quy trình 3 bước tương tác với AI nhằm giải quyết bài toán Rate Limiter cho cổng API Gateway "SafePay" được cấu trúc như sau:

*   **Bước 1: Tư vấn và lựa chọn thuật toán (Multiple Options & Trade-offs):**
    *   *Ý đồ:* Trước khi bắt tay vào viết code, ta cần hiểu rõ nền tảng thuật toán. Việc yêu cầu AI phân tích hai thuật toán phổ biến (Token Bucket và Fixed Window) giúp xác định thuật toán nào tối ưu hơn cho tài chính (tránh lỗi bùng nổ lưu lượng ở ranh giới thời gian - traffic burst).
*   **Bước 2: Phân tích kịch bản giả định (What-if Distributed Scenario):**
    *   *Ý đồ:* Đặt ra kịch bản giả định khi hệ thống scale-out lên cụm 3 máy chủ (Distributed). Điều này ép AI phải chỉ ra nhược điểm của việc lưu trữ cục bộ (Local Memory) và đề xuất kiến trúc sử dụng kho lưu trữ tập trung (Redis) kèm các cơ chế đồng bộ dữ liệu.
*   **Bước 3: Thiết kế Prompt sinh mã nguồn CoT (Code Generation with CoT):**
    *   *Ý đồ:* Chuyển đổi thiết kế kiến trúc thành mã nguồn thực tế. Bằng cách áp dụng CoT (suy nghĩ từng bước), AI sẽ xây dựng mã nguồn Spring Boot an toàn, xử lý triệt để bẫy ngoại lệ (nếu Redis đột ngột sập thì hệ thống sẽ chuyển sang cơ chế Fallback gì để API Gateway không bị dừng hoạt động) và tích hợp Logging chuyên nghiệp.

---

### II. NỘI DUNG 3 PROMPT TƯƠNG TÁC

1.  **Prompt Bước 1 (Tư vấn thuật toán):**
    > *"Hãy đóng vai trò là một Solution Architect. Tôi đang thiết kế bộ Rate Limiter cho API Gateway của ứng dụng tài chính 'SafePay'. Mỗi API Key chỉ được phép gửi tối đa 100 requests/phút. Hãy giới thiệu và so sánh chi tiết ưu/nhược điểm của 2 thuật toán phổ biến: Token Bucket và Fixed Window trong ngôn ngữ Java. Thuật toán nào phù hợp hơn để ngăn chặn hiện tượng bùng nổ lưu lượng (Bursting traffic) tại ranh giới các phút?"*
2.  **Prompt Bước 2 (Phân tích kịch bản phân tán):**
    > *"Giả sử hệ thống SafePay hiện tại được scale-out chạy trên cụm 3 máy chủ đằng sau một Load Balancer. Nếu chúng ta tiếp tục lưu trữ biến đếm (counter/token) trong bộ nhớ RAM cục bộ (Local Memory) của từng server thì sẽ phát sinh vấn đề gì? Hãy phân tích rủi ro này và đề xuất giải pháp kiến trúc sử dụng Redis làm kho lưu trữ tập trung để giải quyết bài toán giới hạn tần suất phân tán."*
3.  **Prompt Bước 3 (Sinh mã nguồn CoT kèm Fallback):**
    > *"Hãy đóng vai trò là một Senior Backend Developer. Nhiệm vụ của bạn là hiện thực hóa giải pháp Rate Limiter phân tán sử dụng Spring Boot và Spring Data Redis dựa trên thuật toán Token Bucket (hoặc Sliding Window Counter).
    > Hãy thực hiện suy luận từng bước (Chain-of-thought) và viết code theo quy trình sau:
    > 1. Thiết kế cấu trúc Key-Value lưu trữ trên Redis và giải thích cách dùng Lua Script để đảm bảo tính nguyên tử (Atomicity), tránh lỗi Race Condition khi nhiều máy chủ cùng ghi nhận request.
    > 2. Viết mã nguồn Java hoàn chỉnh triển khai Filter/Interceptor chặn API Key.
    > 3. Đặc biệt lưu ý: Thiết kế cơ chế Fallback an toàn (Fail-open hay Fail-close?) nếu kết nối tới Redis đột ngột bị sập (lỗi mạng, Redis crash). Giải thích lý do lựa chọn cơ chế Fallback này để bảo vệ hệ thống.
    > 4. Tích hợp Logging bằng @Slf4j để ghi nhận trạng thái giới hạn tần suất."*

---

### III. MINH CHỨNG THỰC TẾ: LOG CHAT 3 LƯỢT VỚI AI

Dưới đây là nội dung nhật ký tương tác 3 lượt chi tiết giữa Kỹ sư và AI:

#### 💬 LƯỢT CHAT 1: TƯ VẤN VÀ LỰA CHỌN THUẬT TOÁN

**[User]:**
> Hãy đóng vai trò là một Solution Architect. Tôi đang thiết kế bộ Rate Limiter cho API Gateway của ứng dụng tài chính 'SafePay'. Mỗi API Key chỉ được phép gửi tối đa 100 requests/phút. Hãy giới thiệu và so sánh chi tiết ưu/nhược điểm của 2 thuật toán phổ biến: Token Bucket và Fixed Window trong ngôn ngữ Java. Thuật toán nào phù hợp hơn để ngăn chặn hiện tượng bùng nổ lưu lượng (Bursting traffic) tại ranh giới các phút?

**[AI]:**
Chào bạn, dưới đây là phân tích và so sánh chi tiết giữa hai thuật toán **Fixed Window** và **Token Bucket** phục vụ cho cổng API Gateway "SafePay".

##### 1. Thuật toán Fixed Window (Cửa sổ cố định)
*   **Nguyên lý hoạt động:** Thời gian được chia thành các cửa sổ cố định (ví dụ: từ 12:00 đến 12:01). Mỗi API Key đi kèm một bộ đếm (Counter) bắt đầu từ 0. Mỗi request đến sẽ tăng counter lên 1. Nếu counter vượt quá 100 trong cửa sổ hiện tại, request bị chặn. Khi bước sang cửa sổ tiếp theo, counter reset về 0.
*   **Ưu điểm:** Cực kỳ đơn giản để cài đặt, tốn rất ít bộ nhớ (chỉ lưu 1 key và 1 biến đếm kiểu số nguyên).
*   **Nhược điểm (Lỗ hổng ranh giới - Boundary Bursting):** Đây là nhược điểm chí mạng của Fixed Window. Giả sử người dùng gửi 100 requests vào giây thứ 59 của phút thứ nhất, và tiếp tục gửi 100 requests vào giây thứ 01 của phút thứ hai. Về mặt lý thuyết, họ không vượt quá hạn mức của từng phút riêng biệt. Tuy nhiên, trong khoảng thời gian chỉ 2 giây ở ranh giới giữa hai phút, họ đã gửi thành công **200 requests**, gấp đôi khả năng chịu tải cho phép của hệ thống.

##### 2. Thuật toán Token Bucket (Thùng thẻ bài)
*   **Nguyên lý hoạt động:** Một chiếc thùng chứa tối đa $N$ token (ở đây $N = 100$). Token được nạp vào thùng với tốc độ đều đặn là $R$ token/giây (ở đây $100 \text{ tokens} / 60 \text{ giây} \approx 1.67 \text{ tokens/giây}$). Khi một request gửi đến, hệ thống kiểm tra xem trong thùng còn token không. Nếu còn, tiêu thụ 1 token và cho phép request đi qua. Nếu hết token, request bị từ chối.
*   **Ưu điểm:** 
    *   **Ngăn chặn hoàn toàn Boundary Bursting:** Do token được nạp vào theo tốc độ đều đặn theo thời gian thực (real-time refill), người dùng không thể lạm dụng việc reset theo block phút để gửi lượng request gấp đôi.
    *   Hỗ trợ tốt việc cho phép bùng nổ lưu lượng ngắn hạn (burst) ở mức tối đa bằng dung lượng thùng ($N=100$), nhưng sau đó lập tiếp giới hạn tốc độ trung bình đúng bằng tốc độ nạp $R$.
*   **Nhược điểm:** Phức tạp hơn trong cài đặt vì phải tính toán lượng token được nạp lại dựa trên khoảng thời gian trôi qua giữa các request (timestamp).

##### Bảng so sánh Trade-offs

| Tiêu chí | Thuật toán Fixed Window | Thuật toán Token Bucket |
| :--- | :--- | :--- |
| **Độ phức tạp** | Rất thấp (Dễ cài đặt) | Trung bình (Cần tính thời gian trôi qua) |
| **Sử dụng bộ nhớ** | Rất ít | Nhiều hơn một chút (Cần lưu thêm timestamp) |
| **Độ an toàn ranh giới** | Kém (Bị lỗi Boundary Bursting) | Tốt (Mượt mà, không bị lỗi ranh giới) |
| **Phù hợp cho tài chính** | Không khuyến khích | Khuyên dùng |

**Kết luận:** Đối với cổng API Gateway của "SafePay", **Token Bucket** (hoặc biến thể của nó là **Sliding Window Counter**) là sự lựa chọn phù hợp nhất để ngăn chặn triệt để hiện tượng bùng nổ lưu lượng tại ranh giới phút, bảo vệ hệ thống khỏi các cuộc tấn công DDoS tinh vi.

---

#### 💬 LƯỢT CHAT 2: PHÂN TÍCH KỊCH BẢN PHÂN TÁN (DISTRIBUTED SYSTEM)

**[User]:**
> Giả sử hệ thống SafePay hiện tại được scale-out chạy trên cụm 3 máy chủ đằng sau một Load Balancer. Nếu chúng ta tiếp tục lưu trữ biến đếm (counter/token) trong bộ nhớ RAM cục bộ (Local Memory) của từng server thì sẽ phát sinh vấn đề gì? Hãy phân tích rủi ro này và đề xuất giải pháp kiến trúc sử dụng Redis làm kho lưu trữ tập trung để giải quyết bài toán giới hạn tần suất phân tán.

**[AI]:**
Khi bạn scale-out hệ thống lên cụm 3 máy chủ (Server A, Server B, Server C) đằng sau Load Balancer (ví dụ Nginx hoặc AWS ALB), việc sử dụng bộ nhớ cục bộ (chẳng hạn như `ConcurrentHashMap` trong Java) để lưu trữ Rate Limit data sẽ dẫn đến các vấn đề nghiêm trọng sau:

##### 1. Rủi ro của giải pháp bộ nhớ cục bộ (Local Memory)
*   **Giới hạn tần suất bị sai lệch (Inaccurate Rate Limiting):**
    *   Load Balancer thường phân phối request theo cơ chế Round Robin hoặc Least Connections. Nếu một API Key gửi 150 requests trong 1 phút, Load Balancer có thể phân phối đều: 50 requests đến Server A, 50 đến Server B, và 50 đến Server C.
    *   Do mỗi Server chỉ quản lý bộ đếm cục bộ của riêng mình (chưa chạm ngưỡng 100), cả 3 server đều cho phép request đi qua. Kết quả là API Key đó đã thực hiện thành công **150 requests/phút** trên toàn hệ thống mà không bị chặn, vượt quá giới hạn 100 requests theo quy tắc nghiệp vụ.
*   **Lãng phí tài nguyên RAM trên từng Node:** Mỗi Server đều phải duy trì một danh sách hàng triệu API Key hoạt động, dẫn đến phình to bộ nhớ JVM và tăng tần suất chạy Garbarge Collection (GC) gây trễ hệ thống.

##### 2. Giải pháp kiến trúc sử dụng Redis tập trung (Centralized Redis)
Để giải quyết triệt để vấn đề này, chúng ta tách trạng thái (State) của Rate Limiter ra khỏi các máy chủ ứng dụng và lưu trữ tập trung tại một cụm **Redis Cluster**.

```mermaid
graph TD
    Client[Client Requests] --> LB[Load Balancer]
    LB --> App1[Spring Boot Server A]
    LB --> App2[Spring Boot Server B]
    LB --> App3[Spring Boot Server C]
    App1 --> Redis[(Centralized Redis)]
    App2 --> Redis
    App3 --> Redis
```

*   **Cơ chế hoạt động:** 
    *   Khi request đến bất kỳ Server nào, Server đó sẽ gửi một truy vấn nhanh tới Redis để kiểm tra và cập nhật số lượng token/counter của API Key tương ứng.
    *   Vì cả 3 máy chủ đều truy vấn vào cùng một nguồn dữ liệu tập trung (Single Source of Truth), dữ liệu giới hạn tần suất sẽ chính xác tuyệt đối bất kể thuật toán định tuyến của Load Balancer là gì.
*   **Tại sao chọn Redis?**
    *   **Tốc độ cực nhanh:** Redis hoạt động hoàn toàn trên RAM (In-memory), thời gian đọc/ghi chỉ mất dưới 1ms, đảm bảo API Gateway không bị tăng độ trễ (latency).
    *   **Hỗ trợ các phép toán nguyên tử (Atomic Operations):** Redis cung cấp các lệnh như `INCR`, `EXPIRE` và đặc biệt là khả năng thực thi **Lua Script**. Điều này giúp gộp nhiều câu lệnh kiểm tra và cập nhật thành một giao dịch duy nhất trên Redis, tránh được lỗi tranh chấp dữ liệu (Race Condition) khi nhiều luồng từ các server khác nhau cùng ghi nhận request tại một thời điểm.

---

#### 💬 LƯỢT CHAT 3: SINH MÃ NGUỒN COT KÈM FALLBACK AN TOÀN

**[User]:**
> Hãy đóng vai trò là một Senior Backend Developer. Nhiệm vụ của bạn là hiện thực hóa giải pháp Rate Limiter phân tán sử dụng Spring Boot và Spring Data Redis dựa trên thuật toán Token Bucket (hoặc Sliding Window Counter).
> Hãy thực hiện suy luận từng bước (Chain-of-thought) và viết code theo quy trình sau:
> 1. Thiết kế cấu trúc Key-Value lưu trữ trên Redis và giải thích cách dùng Lua Script để đảm bảo tính nguyên tử (Atomicity), tránh lỗi Race Condition khi nhiều máy chủ cùng ghi nhận request.
> 2. Viết mã nguồn Java hoàn chỉnh triển khai Filter/Interceptor chặn API Key.
> 3. Đặc biệt lưu ý: Thiết kế cơ chế Fallback an toàn (Fail-open hay Fail-close?) nếu kết nối tới Redis đột ngột bị sập (lỗi mạng, Redis crash). Giải thích lý do lựa chọn cơ chế Fallback này để bảo vệ hệ thống.
> 4. Tích hợp Logging bằng @Slf4j để ghi nhận trạng thái giới hạn tần suất.

**[AI]:**
Chào bạn, dưới đây là quy trình suy nghĩ từng bước (CoT) và mã nguồn Java Spring Boot hoàn chỉnh triển khai bộ Rate Limiter phân tán sử dụng Redis.

### BƯỚC 1: PHÂN TÍCH SUY LUẬN & THIẾT KẾ LUA SCRIPT (CoT)

Để đảm bảo tính chính xác và hiệu năng cao trong môi trường phân tán, tôi lựa chọn thuật toán **Sliding Window Counter (Cửa sổ trượt)** được triển khai bằng cấu trúc **Redis Sorted Set (ZSET)** kết hợp với **Lua Script**.

#### Cấu trúc Key trên Redis:
*   **Key:** `ratelimit:{apiKey}`
*   **Value (ZSET):**
    *   *Score:* Thời gian request đến dưới dạng Timestamp hệ thống (milliseconds).
    *   *Member:* Một chuỗi ngẫu nhiên dạng UUID (hoặc kết hợp timestamp) để đảm bảo tính duy nhất của từng request.

#### Thiết kế Lua Script:
Nếu chúng ta gửi nhiều lệnh kiểm tra và xóa phần tử cũ một cách tuần tự từ Java, sẽ xảy ra lỗi **Race Condition** khi hàng trăm máy chủ cùng lúc thao tác. Sử dụng Lua Script giúp Redis đóng gói toàn bộ chuỗi thao tác này và thực thi đơn luồng nguyên tử (atomic) trên một Key.

```lua
-- KEYS[1]: Key giới hạn (ratelimit:apiKey)
-- ARGV[1]: Timestamp hiện tại (ms)
-- ARGV[2]: Độ rộng cửa sổ (ms) (ví dụ: 60000ms = 1 phút)
-- ARGV[3]: Hạn mức tối đa (ví dụ: 100)

local key = KEYS[1]
local now = tonumber(ARGV[1])
local window = tonumber(ARGV[2])
local limit = tonumber(ARGV[3])
local clearBefore = now - window

-- 1. Xóa các request cũ nằm ngoài cửa sổ trượt (trước thời điểm 'clearBefore')
redis.call('ZREMRANGEBYSCORE', key, 0, clearBefore)

-- 2. Đếm số lượng request còn lại trong cửa sổ hiện tại
local currentRequests = redis.call('ZCARD', key)

-- 3. Kiểm tra xem có vượt quá giới hạn hay không
if currentRequests < limit then
    -- Nếu chưa vượt giới hạn, lưu request hiện tại vào ZSET
    redis.call('ZADD', key, now, now .. '_' .. math.random())
    -- Thiết lập thời gian sống (TTL) cho Key bằng độ rộng cửa sổ để tự giải phóng bộ nhớ
    redis.call('EXPIRE', key, math.ceil(window / 1000))
    return 1 -- Cho phép (Allowed)
else
    return 0 -- Bị chặn (Blocked)
end
```

---

### BƯỚC 2: THIẾT KẾ CƠ CHẾ FALLBACK (AN TOÀN KHI REDIS SẬP)

*   **Lựa chọn:** **Fail-Open (Mở cổng tự do)**.
*   **Lý do thiết kế:**
    *   Trong hệ thống tài chính "SafePay", trải nghiệm người dùng và tính liên tục của dịch vụ là cực kỳ quan trọng. 
    *   Nếu Redis bị sập (hoặc kết nối mạng chập chờn) và ta chọn *Fail-Close*, toàn bộ các giao dịch chuyển tiền của khách hàng hợp pháp sẽ bị chặn đứng (lỗi 500 hoặc 429), gây tê liệt hệ thống kinh doanh.
    *   Bằng cách chọn *Fail-Open*, khi không thể kết nối tới Redis, chúng ta ghi nhận cảnh báo (Error Log) và tạm thời bỏ qua bước kiểm tra Rate Limit (cho phép request đi qua). Dù có nguy cơ bị DDoS trong thời gian ngắn, hệ thống vẫn bảo toàn được luồng thanh toán cốt lõi. Chúng ta sẽ kết hợp thêm cảnh báo hệ thống (Alerting) để kỹ sư trực vận hành kịp thời khôi phục Redis.

---

### BƯỚC 3: MÃ NGUỒN SPRING BOOT HOÀN CHỈNH

#### 1. Class Cấu hình Redis và Load Lua Script (`RateLimiterConfig.java`)
```java
package com.safepay.gateway.config;

import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.core.io.ClassPathResource;
import org.springframework.data.redis.connection.RedisConnectionFactory;
import org.springframework.data.redis.core.RedisTemplate;
import org.springframework.data.redis.core.script.DefaultRedisScript;
import org.springframework.data.redis.core.script.RedisScript;
import org.springframework.data.redis.serializer.GenericJackson2JsonRedisSerializer;
import org.springframework.data.redis.serializer.StringRedisSerializer;

@Configuration
public class RateLimiterConfig {

    @Bean
    public RedisTemplate<String, Object> redisTemplate(RedisConnectionFactory connectionFactory) {
        RedisTemplate<String, Object> template = new RedisTemplate<>();
        template.setConnectionFactory(connectionFactory);
        template.setKeySerializer(new StringRedisSerializer());
        template.setValueSerializer(new GenericJackson2JsonRedisSerializer());
        return template;
    }

    /**
     * Nạp Lua Script từ thư mục resources
     */
    @Bean
    @SuppressWarnings("unchecked")
    public RedisScript<Long> rateLimitScript() {
        DefaultRedisScript<Long> script = new DefaultRedisScript<>();
        script.setLocation(new ClassPathResource("scripts/rate_limiter.lua"));
        script.setResultType(Long.class);
        return script;
    }
}
```

*Lưu ý: Bạn cần tạo file `rate_limiter.lua` đặt trong thư mục `src/main/resources/scripts/` với nội dung Lua Script đã thiết kế ở trên (thay thế dòng return `1` thành `return 1L` và `0` thành `return 0L` để khớp kiểu dữ liệu trả về).*

#### 2. Lớp RateLimiter Service triển khai kiểm tra và xử lý Fallback (`RateLimiterService.java`)
```java
package com.safepay.gateway.service;

import lombok.RequiredArgsConstructor;
import lombok.extern.slf4j.Slf4j;
import org.springframework.data.redis.core.RedisTemplate;
import org.springframework.data.redis.core.script.RedisScript;
import org.springframework.stereotype.Service;

import java.util.Collections;
import java.util.List;

@Service
@RequiredArgsConstructor
@Slf4j
public class RateLimiterService {

    private final RedisTemplate<String, Object> redisTemplate;
    private final RedisScript<Long> rateLimitScript;

    // Cấu hình nghiệp vụ SafePay
    private static final String KEY_PREFIX = "ratelimit:";
    private static final String WINDOW_MS = "60000"; // Cửa sổ 1 phút (60,000 ms)
    private static final String LIMIT = "100";       // Giới hạn tối đa 100 requests

    /**
     * Kiểm tra xem API Key có được phép truy cập tiếp hay không.
     * Áp dụng cơ chế Fallback Fail-Open khi Redis lỗi.
     *
     * @param apiKey Khóa API định danh người dùng
     * @return true nếu được phép đi qua, false nếu bị chặn
     */
    public boolean isAllowed(String apiKey) {
        String key = KEY_PREFIX + apiKey;
        String now = String.valueOf(System.currentTimeMillis());

        try {
            List<String> keys = Collections.singletonList(key);
            // Thực thi Lua Script nguyên tử trên Redis
            Long result = redisTemplate.execute(rateLimitScript, keys, now, WINDOW_MS, LIMIT);
            
            boolean allowed = (result != null && result == 1L);
            if (!allowed) {
                log.warn("Rate limit VƯỢT QUÁ: API Key '{}' đã hết lượt truy cập trong phút này.", apiKey);
            }
            return allowed;

        } catch (Exception ex) {
            // CƠ CHẾ FALLBACK: FAIL-OPEN
            log.error("LỖI KẾT NỐI REDIS khi xử lý Rate Limiter cho API Key '{}'. Lỗi: {}. " +
                      "Kích hoạt FALLBACK [FAIL-OPEN] cho phép request đi qua.", apiKey, ex.getMessage());
            // Trả về true để không làm sập luồng API chính của khách hàng
            return true; 
        }
    }
}
```

#### 3. Bộ lọc Spring Interceptor chặn API Key (`RateLimiterInterceptor.java`)
```java
package com.safepay.gateway.interceptor;

import com.safepay.gateway.service.RateLimiterService;
import jakarta.servlet.http.HttpServletRequest;
import jakarta.servlet.http.HttpServletResponse;
import lombok.RequiredArgsConstructor;
import lombok.extern.slf4j.Slf4j;
import org.springframework.stereotype.Component;
import org.springframework.web.servlet.HandlerInterceptor;

@Component
@RequiredArgsConstructor
@Slf4j
public class RateLimiterInterceptor implements HandlerInterceptor {

    private final RateLimiterService rateLimiterService;

    @Override
    public boolean preHandle(HttpServletRequest request, HttpServletResponse response, Object handler) throws Exception {
        // Lấy API Key từ Header của request
        String apiKey = request.getHeader("X-API-KEY");

        if (apiKey == null || apiKey.trim().isEmpty()) {
            log.warn("Yêu cầu bị từ chối: Thiếu X-API-KEY trong Header request.");
            response.sendError(HttpServletResponse.SC_UNAUTHORIZED, "Missing API Key");
            return false;
        }

        // Kiểm tra giới hạn tần suất
        boolean allowed = rateLimiterService.isAllowed(apiKey);

        if (!allowed) {
            log.warn("Yêu cầu từ chối (429): API Key '{}' đã gửi yêu cầu quá tần suất cho phép.", apiKey);
            response.setStatus(429); // HTTP Status 429: Too Many Requests
            response.getWriter().write("{\"error\": \"Too many requests. Please try again after 1 minute.\"}");
            response.setContentType("application/json");
            return false; // Chặn không cho đi tiếp vào Controller
        }

        // Cho phép request tiếp tục đi vào controller xử lý
        return true;
    }
}
```

#### 4. Đăng ký Interceptor vào hệ thống Spring Web MVC (`WebConfig.java`)
```java
package com.safepay.gateway.config;

import com.safepay.gateway.interceptor.RateLimiterInterceptor;
import lombok.RequiredArgsConstructor;
import org.springframework.context.annotation.Configuration;
import org.springframework.web.servlet.config.annotation.InterceptorRegistry;
import org.springframework.web.servlet.config.annotation.WebMvcConfigurer;

@Configuration
@RequiredArgsConstructor
public class WebConfig implements WebMvcConfigurer {

    private final RateLimiterInterceptor rateLimiterInterceptor;

    @Override
    public void addInterceptors(InterceptorRegistry registry) {
        // Áp dụng bộ lọc Rate Limiter cho toàn bộ các API bắt đầu bằng "/api/**"
        registry.addInterceptor(rateLimiterInterceptor).addPathPatterns("/api/**");
    }
}
```
