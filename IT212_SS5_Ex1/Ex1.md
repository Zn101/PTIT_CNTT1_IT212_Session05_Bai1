---

# BÀI 1: Tối ưu hóa lưu trữ Giỏ hàng (What-if Scenario & Multiple Options)

## 1. Phân tích bối cảnh

Module Shopping Cart của SpeedyCart có số lượng thao tác đọc/ghi rất lớn vì người dùng thường xuyên thêm sản phẩm, cập nhật số lượng hoặc xóa sản phẩm khỏi giỏ hàng. Nếu mọi thao tác đều ghi trực tiếp xuống cơ sở dữ liệu SQL thì sẽ tạo ra áp lực lớn lên Database, gây tăng độ trễ và giảm khả năng mở rộng hệ thống.

Do đó cần thiết kế prompt theo nhiều góc nhìn thay vì chỉ yêu cầu AI "chọn công nghệ tốt nhất". Prompt phải buộc AI:

* Đưa ra nhiều phương án lưu trữ khác nhau.
* So sánh ưu nhược điểm giữa các phương án.
* Phân tích tình huống sự cố (What-if).
* Đưa ra giải pháp chống mất dữ liệu.
* Sinh mã cấu hình Redis bằng Spring Boot.

---

# 2. Prompt đã thiết kế

```text
Role:
Bạn là System Architect có kinh nghiệm thiết kế hệ thống E-commerce hiệu năng cao.

Goal:
Đề xuất giải pháp lưu trữ tối ưu cho Shopping Cart của hệ thống SpeedyCart có tần suất đọc/ghi rất lớn.

Context:
Hệ thống hiện đang lưu giỏ hàng trực tiếp trong SQL Database gây nghẽn hệ thống và tăng độ trễ.
Shopping Cart chỉ là dữ liệu tạm thời nhưng vẫn cần đảm bảo hạn chế mất dữ liệu của khách hàng.

Task:
1. Đề xuất ít nhất 3 phương án lưu trữ dữ liệu Shopping Cart.
2. So sánh các phương án bằng bảng.
3. Phân tích tình huống Redis Cluster bị crash hoặc mất điện.
4. Đề xuất giải pháp chống mất dữ liệu.
5. Sinh cấu hình RedisTemplate bằng Java Spring Boot.

Constraints:
- Phải đề xuất tối thiểu 3 lựa chọn:
  + SQL Database
  + Redis In-memory Cache
  + Session/Cookie phía Client
- Phân tích trade-off theo các tiêu chí:
  + Tốc độ đọc/ghi
  + Tính đồng nhất dữ liệu
  + Khả năng chịu lỗi và mất dữ liệu
  + Độ phức tạp triển khai
- Phân tích What-if Scenario:
  "Nếu Redis Cluster bị crash hoặc mất nguồn điện thì chuyện gì xảy ra?"
- Bắt buộc đề xuất:
  + Redis Persistence RDB
  + Redis Persistence AOF
  + Fallback lưu xuống SQL Database
- Sinh mã cấu hình RedisTemplate bằng Spring Boot 3 và Java 17.
- Cấu hình serializer an toàn.
- Không hard-code thông tin kết nối.

Output Format:
1. Danh sách các phương án.
2. Bảng so sánh Trade-offs.
3. Phân tích What-if Scenario.
4. Giải pháp chống mất dữ liệu.
5. Mã Java cấu hình RedisTemplate.
```

---

# 3. Minh chứng chạy thực tế (Text Log)

### User

```text
[Prompt ở trên]
```

---

### AI

# Các phương án lưu trữ Shopping Cart

### Phương án 1: SQL Database

* Dữ liệu lưu trực tiếp xuống MySQL.
* Độ tin cậy cao.
* Không tối ưu cho lượng truy cập lớn.

### Phương án 2: Redis In-memory Cache

* Tốc độ đọc/ghi rất nhanh.
* Phù hợp cho dữ liệu tạm thời.
* Cần cơ chế persistence để tránh mất dữ liệu.

### Phương án 3: Session/Cookie phía Client

* Giảm tải server.
* Dễ triển khai.
* Dữ liệu có thể bị giả mạo hoặc vượt giới hạn dung lượng.

---

# Bảng so sánh

| Tiêu chí               | SQL Database | Redis Cache | Session/Cookie |
| ---------------------- | ------------ | ----------- | -------------- |
| Tốc độ đọc/ghi         | Trung bình   | Rất nhanh   | Rất nhanh      |
| Tính đồng nhất dữ liệu | Cao          | Trung bình  | Thấp           |
| Chịu lỗi               | Cao          | Trung bình  | Thấp           |
| Nguy cơ mất dữ liệu    | Thấp         | Trung bình  | Cao            |
| Độ phức tạp triển khai | Thấp         | Trung bình  | Thấp           |
| Khả năng mở rộng       | Trung bình   | Cao         | Cao            |

---

# What-if Scenario

### Tình huống

Redis Cluster bị crash hoặc mất điện.

### Hậu quả

* Toàn bộ dữ liệu Shopping Cart đang nằm trong RAM có thể bị mất.
* Người dùng đăng nhập lại sẽ thấy giỏ hàng trống.
* Trải nghiệm khách hàng bị ảnh hưởng.

### Giải pháp

#### Redis RDB Persistence

Định kỳ snapshot dữ liệu xuống đĩa.

Ví dụ:

```conf
save 900 1
save 300 10
save 60 10000
```

Ưu điểm:

* Khôi phục nhanh.

Nhược điểm:

* Có thể mất dữ liệu giữa hai lần snapshot.

---

#### Redis AOF Persistence

Ghi lại toàn bộ lệnh ghi.

```conf
appendonly yes
appendfsync everysec
```

Ưu điểm:

* Giảm mất dữ liệu xuống khoảng 1 giây.

Nhược điểm:

* Tệp AOF lớn hơn.

---

#### Fallback xuống SQL Database

Khi Redis không khả dụng:

```
Redis unavailable
↓
Save Cart to MySQL
↓
Redis recovered
↓
Synchronize Cart back to Redis
```

Mô hình Hybrid:

```
Application
      |
      ↓
Redis Cache
      |
Redis Down?
      |
     YES
      ↓
MySQL Database
```

Giải pháp này giúp dữ liệu giỏ hàng không biến mất hoàn toàn.

---

# RedisTemplate Configuration (Spring Boot 3 + Java 17)

```java
@Configuration
public class RedisConfig {

    @Bean
    public RedisTemplate<String, Object> redisTemplate(
            RedisConnectionFactory connectionFactory) {

        RedisTemplate<String, Object> template = new RedisTemplate<>();

        template.setConnectionFactory(connectionFactory);

        GenericJackson2JsonRedisSerializer serializer =
                new GenericJackson2JsonRedisSerializer();

        template.setKeySerializer(new StringRedisSerializer());
        template.setValueSerializer(serializer);
        template.setHashKeySerializer(new StringRedisSerializer());
        template.setHashValueSerializer(serializer);

        template.afterPropertiesSet();

        return template;
    }
}
```

Ví dụ cấu hình:

```yaml
spring:
  data:
    redis:
      host: localhost
      port: 6379
```

Không hard-code host hoặc password trong source code.

---

# Kết luận

Giải pháp phù hợp nhất cho SpeedyCart là kiến trúc Hybrid:

```
Application
      ↓
Redis Cache
      ↓
RDB + AOF Persistence
      ↓
Fallback MySQL
```

Kiến trúc này vừa đảm bảo tốc độ truy cập cao, vừa giảm nguy cơ mất dữ liệu khi Redis gặp sự cố.
