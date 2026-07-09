# Bài tập 1 - Session 06: Thực hành Tối ưu hóa Lưu trữ Giỏ hàng

## 1. Multiple Options & Trade-offs: Các Phương án Lưu trữ Giỏ hàng

Để giải quyết vấn đề nghẽn cổ chai cho hệ thống thương mại điện tử SpeedyCart do giỏ hàng có tần suất đọc/ghi cực kỳ lớn, dưới đây là phân tích và so sánh 3 phương án lưu trữ phổ biến:

| Tiêu chí | Cơ sở dữ liệu quan hệ (SQL Database) | In-memory Cache (Redis) | Client-side (Cookie / Local Storage) |
| :--- | :--- | :--- | :--- |
| **Tốc độ đọc/ghi** | **Chậm nhất**. Việc truy xuất phải thông qua ổ cứng (disk I/O) và các thao tác lock/transaction, dễ dẫn đến nghẽn cổ chai khi lượng truy cập lớn. | **Rất nhanh**. Dữ liệu được lưu trữ trên RAM, cung cấp độ trễ ở mức sub-millisecond, hoàn toàn phù hợp cho các thao tác đọc/ghi liên tục. | **Nhanh (tại client)**. Không cần gọi API hay truy vấn database, tuy nhiên tốc độ phụ thuộc vào trình duyệt và thiết bị của người dùng. |
| **Tính đồng nhất dữ liệu** | **Cao nhất**. Tuân thủ ACID, dữ liệu nhất quán và có thể đồng bộ dễ dàng trên nhiều thiết bị của cùng một người dùng. | **Cao**. Nếu thiết kế tốt, dữ liệu đồng nhất trên các thiết bị. Tuy nhiên, có thể mất dữ liệu tạm thời nếu hệ thống sập mà chưa kịp persist. | **Thấp**. Dữ liệu chỉ nằm trên thiết bị cụ thể. Nếu người dùng chuyển sang điện thoại hoặc máy tính khác, giỏ hàng sẽ không được đồng bộ. |
| **Khả năng chịu lỗi / Mất mát** | **Rất an toàn**. Dữ liệu được lưu trữ bền vững trên đĩa cứng, có các cơ chế backup và replication mạnh mẽ. | **Có rủi ro mất mát**. Vì lưu trên RAM, nếu server mất điện, dữ liệu chưa kịp snapshot sẽ bị mất. Tuy nhiên có thể cấu hình AOF/RDB để giảm thiểu rủi ro. | **Rủi ro cao do người dùng**. Dữ liệu có thể bị mất nếu người dùng xóa cookie/cache, hoặc trình duyệt tự động dọn dẹp do hết dung lượng lưu trữ. |
| **Độ phức tạp triển khai** | **Thấp đến Trung bình**. Các dự án thường đã có sẵn SQL DB, chỉ cần tạo thêm bảng. Tuy nhiên, tối ưu I/O lại rất phức tạp. | **Trung bình**. Đòi hỏi phải thiết lập và duy trì thêm một hệ thống Redis Server (hoặc cluster), cần cấu hình memory management và persistence. | **Thấp**. Hoàn toàn dùng Javascript ở frontend, không tốn tài nguyên server. Tuy nhiên, cần mã hóa nếu có dữ liệu nhạy cảm. |

---

## 2. What-if Scenario: Nếu cụm máy chủ Redis đột ngột mất điện?

**Câu hỏi giả định:** "Chuyện gì xảy ra nếu chọn Redis làm giỏ hàng nhưng cụm máy chủ Redis đột ngột mất điện?"

**Hậu quả:** 
Vì Redis là cơ sở dữ liệu In-memory (lưu trên RAM), nếu máy chủ mất điện đột ngột và chưa kịp ghi xuống đĩa, dữ liệu giỏ hàng của toàn bộ khách hàng đang hoạt động trong khoảng thời gian chưa sao lưu sẽ bị mất trắng. Điều này dẫn đến trải nghiệm tồi tệ, làm giảm tỷ lệ chuyển đổi và doanh thu.

**Giải pháp khắc phục:**

1. **Cấu hình cơ chế Persistence (Bền vững dữ liệu) của Redis:**
   - **RDB (Redis Database Backup):** Cấu hình Redis tạo bản snapshot định kỳ (ví dụ: mỗi 5 phút hoặc sau 1000 lượt thay đổi). RDB giúp khôi phục dữ liệu nhanh nhưng vẫn có nguy cơ mất dữ liệu giữa các lần chụp snapshot.
   - **AOF (Append Only File):** Cấu hình Redis ghi log mọi thao tác write (ví dụ: `appendfsync everysec`). Nếu sự cố xảy ra, Redis sẽ chạy lại các log này để khôi phục dữ liệu. AOF đảm bảo dữ liệu an toàn hơn, thường chỉ mất tối đa 1 giây dữ liệu.
   - **Khuyến nghị:** Kết hợp cả RDB và AOF. Dùng RDB để backup tổng thể và AOF để khôi phục chi tiết.

2. **Cơ chế Fallback (Dự phòng) ở cấp độ Ứng dụng (Application Level):**
   - **Try/Catch khi tương tác với Redis:** Nếu ứng dụng nhận thấy kết nối tới Redis bị lỗi (Timeout / Connection Refused), hệ thống không được báo lỗi cho người dùng ngay lập tức.
   - **Ghi tạm xuống SQL Database (hoặc Message Queue):** Kích hoạt cơ chế Fallback bằng cách lưu tạm thay đổi giỏ hàng xuống hệ thống SQL hoặc đẩy vào một hàng đợi (như RabbitMQ / Kafka) chờ xử lý đồng bộ lại.
   - **Client-side Caching (Fallback thứ cấp):** Trong thời gian Redis sập, có thể yêu cầu Frontend tạm thời giữ giỏ hàng trong Local Storage/Cookie và thực hiện đồng bộ (sync) lại với server ngay khi hệ thống Redis được khôi phục.

---

## 3. Implementation: Cấu hình `RedisTemplate` an toàn trong Spring Boot

Dưới đây là đoạn mã Java cấu hình Spring Boot để kết nối với Redis. Chúng ta sử dụng `Jackson2JsonRedisSerializer` để dễ dàng Serialize/Deserialize đối tượng `Cart` sang định dạng JSON, thân thiện cho việc lưu trữ và đọc dữ liệu.

```java
package com.speedycart.config;

import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.data.redis.connection.RedisConnectionFactory;
import org.springframework.data.redis.core.RedisTemplate;
import org.springframework.data.redis.serializer.Jackson2JsonRedisSerializer;
import org.springframework.data.redis.serializer.StringRedisSerializer;
import com.fasterxml.jackson.databind.ObjectMapper;
import com.fasterxml.jackson.databind.jsontype.BasicPolymorphicTypeValidator;
import com.fasterxml.jackson.databind.jsontype.PolymorphicTypeValidator;

/**
 * Cấu hình Redis cho hệ thống SpeedyCart.
 * Vai trò: Khởi tạo và thiết lập các bộ Serializer cho RedisTemplate
 * giúp lưu trữ các đối tượng Java (như Giỏ hàng) dưới dạng JSON một cách an toàn.
 */
@Configuration
public class RedisConfig {

    @Bean
    public RedisTemplate<String, Object> redisTemplate(RedisConnectionFactory connectionFactory) {
        // Khởi tạo RedisTemplate
        RedisTemplate<String, Object> template = new RedisTemplate<>();
        
        // Thiết lập ConnectionFactory để kết nối tới Redis Server
        template.setConnectionFactory(connectionFactory);

        // 1. Cấu hình Serializer cho Key (Dùng String)
        // Key của giỏ hàng thường là "cart:{userId}", nên dùng StringRedisSerializer để dễ đọc trong Redis CLI
        StringRedisSerializer stringSerializer = new StringRedisSerializer();
        template.setKeySerializer(stringSerializer);
        template.setHashKeySerializer(stringSerializer);

        // 2. Cấu hình Serializer cho Value (Dùng JSON)
        // Cấu hình ObjectMapper để hỗ trợ lưu trữ kiểu dữ liệu (Class Type) của Object vào JSON (Tránh lỗi mất kiểu khi deserialize)
        ObjectMapper objectMapper = new ObjectMapper();
        
        // Cấu hình Validator để cho phép Jackson deserialize một cách an toàn (tránh các rủi ro bảo mật liên quan đến Deserialization)
        PolymorphicTypeValidator ptv = BasicPolymorphicTypeValidator.builder()
                .allowIfBaseType(Object.class)
                .build();
        objectMapper.activateDefaultTyping(ptv, ObjectMapper.DefaultTyping.NON_FINAL);
        
        // Khởi tạo Jackson2JsonRedisSerializer với class Object và cấu hình ObjectMapper (Spring Data Redis 3.x)
        Jackson2JsonRedisSerializer<Object> jsonSerializer = new Jackson2JsonRedisSerializer<>(objectMapper, Object.class);

        template.setValueSerializer(jsonSerializer);
        template.setHashValueSerializer(jsonSerializer);

        // Đảm bảo các cấu hình được áp dụng
        template.afterPropertiesSet();

        return template;
    }
}
```
