# BÀI LÀM: PHÂN TÍCH & LỰA CHỌN CẤU HÌNH ĐA MÔI TRƯỜNG (SPRING PROFILES)

## 1. PHƯƠNG ÁN TỐI ƯU NHẤT: PHƯƠNG ÁN B

### **Đáp án:** Phương án B là phương án tối ưu nhất.

---

### **Lý do lựa chọn (Dựa trên Spring Profiles, Tính đóng gói & Bảo trì):**

1. **Cơ chế hoạt động chuẩn của Spring Profiles (`application-{profile}.properties`):**
   * Spring Boot có cơ chế tự động nạp các file cấu hình theo quy tắc đặt tên `application-{profile}.properties`. 
   * Khi `spring.profiles.active=local`, Spring Boot sẽ nạp file `application.properties` (cấu hình chung) và ghi đè/bổ sung bằng file `application-local.properties`. File `application-cloud.properties` hoàn toàn bị bỏ qua (không được nạp vào `Environment`).

2. **Tính đóng gói (Encapsulation) và cô lập tài nguyên:**
   * **Môi trường Local:** Chỉ khai báo cấu hình Ollama (`spring.ai.ollama.*`). Spring AI sẽ chỉ kích hoạt `OllamaAutoConfiguration` để khởi tạo bean `OllamaChatModel`.
   * **Môi trường Cloud (Staging/Production):** Chỉ khai báo cấu hình OpenAI (`spring.ai.openai.*`). Spring AI sẽ chỉ kích hoạt `OpenAiAutoConfiguration` để khởi tạo bean `OpenAiChatModel`.
   * Việc tách biệt này đảm bảo các biến môi trường nhạy cảm (như `${OPENROUTER_API_KEY}`) chỉ được yêu cầu ở môi trường Cloud, giúp lập trình viên chạy local không cần phải cấu hình mock API Key.

3. **Linh hoạt triển khai mà không cần sửa mã nguồn Java:**
   * Trên môi trường `local`, ứng dụng mặc định dùng `spring.profiles.active=local` trong `application.properties`.
   * Khi đóng gói và deploy lên Staging/Production, ta chỉ cần truyền biến môi trường hoặc tham số dòng lệnh mà **không cần đụng vào code Java**:
     * Qua biến môi trường: `SPRING_PROFILES_ACTIVE=cloud`
     * Qua câu lệnh Jar: `java -jar app.jar --spring.profiles.active=cloud`

---

## 2. PHÂN TÍCH HẠN CHẾ VÀ LỖI KỸ THUẬT CỦA CÁC PHƯƠNG ÁN CÒN LẠI

### **Nhược điểm & Lỗi kỹ thuật ở Phương án A:**

1. **Xung đột Auto-Configuration (Conflict Bean / Ambiguity):**
   * Nếu dự án bao gồm cả 2 dependency `spring-ai-ollama-spring-boot-starter` và `spring-ai-openai-spring-boot-starter`, việc khai báo đồng thời cả `spring.ai.ollama.*` và `spring.ai.openai.*` trong cùng một file `application.properties` sẽ khiến Spring Boot cố gắng khởi tạo **cả 2 Beans**: `OllamaChatModel` và `OpenAiChatModel`.
   * Cả 2 Bean này đều implement interface `ChatModel`. Khi ứng dụng inject `ChatModel` vào Service mà không dùng `@Qualifier`, Spring Container sẽ ném ra ngoại lệ:
     > `NoUniqueBeanDefinitionException: No qualifying bean of type 'org.springframework.ai.chat.model.ChatModel' available: expected single matching bean but found 2`

2. **Gây lỗi khởi tạo ứng dụng ở môi trường Local:**
   * Vì cấu hình OpenAI luôn tồn tại, Spring AI sẽ cố gắng xác thực và khởi tạo client OpenAI ngay khi bật app ở local. Nếu lập trình viên local chưa thiết lập biến môi trường `OPENROUTER_API_KEY`, ứng dụng sẽ bị **crash ngay từ bước Startup** (lỗi Missing API Key hoặc Placeholder unresolvable).

3. **Vi phạm nguyên tắc quản lý môi trường:**
   * Trộn lẫn cấu hình của tất cả môi trường vào một file duy nhất làm mất đi ý nghĩa của Spring Profiles, gây rối rắm và khó quản lý khi hệ thống phình to.

---

### **Nhược điểm & Lỗi kỹ thuật ở Phương án C:**

1. **Sai Key cấu hình chuẩn của Spring AI:**
   * Spring AI quy định rõ tên các thuộc tính cấu hình chuẩn để Auto-Configuration ánh xạ tự động.
   * Phương án C dùng key tự chế: `spring.ai.ollama.url` và `spring.ai.openai.url`.
   * Key chuẩn của Spring AI phải là: `spring.ai.ollama.base-url` và `spring.ai.openai.base-url`. 
   * Do sai key chuẩn, Spring AI Auto-Configuration sẽ **không nhận diện được** và không thể tự động tạo các Bean `ChatModel`.

2. **Vi phạm yêu cầu đề bài ("Không sửa đổi mã nguồn Java"):**
   * Để nhận diện key tự định nghĩa `spring.ai.active-model-type=ollama` và switch giữa 2 model, lập trình viên **bắt buộc phải viết mã nguồn Java**:
     * Viết class `@ConfigurationProperties` custom.
     * Tự tạo Bean bằng tay và dùng `@ConditionalOnProperty(name = "spring.ai.active-model-type", havingValue = "ollama")`.
   * Điều này đi ngược lại hoàn toàn với yêu cầu: *"chuyển đổi linh hoạt thông qua cấu hình properties mà không cần sửa đổi bất kỳ dòng mã nguồn Java nào"*.

---

## 3. BẢNG SO SÁNH TỔNG HỢP

| Tiêu chí | Phương án A | Phương án B (Tối ưu) | Phương án C |
| :--- | :--- | :--- | :--- |
| **Dùng Key chuẩn Spring AI** | Có | Có | Không (Dùng `.url` thay vì `.base-url`) |
| **Tránh xung đột Bean `ChatModel`** | Không (Khởi tạo cả 2 Bean) | Có (Chỉ nạp 1 Bean tương ứng với Profile) | Bị lỗi Auto-config do sai key |
| **Không cần sửa Code Java** | Cần `@Qualifier` hoặc `@Primary` để fix lỗi | Tận dụng 100% Auto-configuration | Phải viết Code Java custom Bean |
| **Tính đóng gói & Dễ bảo trì** | Kém (Gộp chung cấu hình) | Rất cao (Tách biệt từng Profile) | Kém (Cấu hình không rõ ràng) |
