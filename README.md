# Bài 1: Phân tích & Lựa chọn — Cấu hình đa môi trường (Profiles)

**Sinh viên thực hiện:** Đào Trọng Trí (Mã SV: PTIT062)

## Đáp Án Của Em:
Theo em, **phương án tối ưu nhất là: Phương án B.**

---

## 1. Phân Tích Phương Án Tối Ưu (Phương Án B)
Em chọn Phương án B vì đây là cách giải quyết chuẩn xác và tối ưu nhất dựa trên các lý do sau:

- **Sử Dụng Đúng Cơ Chế Của Spring Profiles:** Phương án B tách biệt rõ ràng các file cấu hình cho từng môi trường cụ thể (`application-local.properties` cho local và `application-cloud.properties` cho cloud/production). Nhờ cơ chế nhận diện tự động của Spring, khi `spring.profiles.active=local` được khai báo ở file `application.properties` gốc, Spring Boot sẽ chỉ nạp thêm file `application-local.properties` và bỏ qua `application-cloud.properties`.
- **Tính Đóng Gói Và Dễ Bảo Trì:** Các tham số của Ollama và OpenRouter/Gemini không bị lẫn lộn vào nhau. Khi cần thay đổi cấu hình API, cấu hình model ở môi trường Production, lập trình viên sẽ không sợ vô tình chạm vào hay làm hỏng cấu hình của môi trường Local. Điều này đáp ứng hoàn hảo tiêu chí "không cần sửa đổi bất kỳ dòng mã nguồn Java nào" mà chỉ cần thay đổi biến môi trường.

---

## 2. Phân Tích Hạn Chế Và Lỗi Của Các Phương Án Còn Lại
Theo em tìm hiểu, các phương án khác mắc phải các vấn đề sau:

### Phương Án A (Gộp Chung Cấu Hình)
- **Lỗi Xung Đột (Conflict) Bean ChatModel:** Việc khai báo song song cấu hình của cả Ollama (`spring.ai.ollama...`) và OpenAI (`spring.ai.openai...`) trong cùng một tệp `application.properties` sẽ khiến cơ chế Auto-Configuration của Spring AI đồng thời tạo ra hai Beans: `OllamaChatModel` và `OpenAiChatModel`.
- **Hệ Quả:** Khi ứng dụng khởi chạy và cần inject `ChatModel` vào một Service nào đó, Spring sẽ báo lỗi `NoUniqueBeanDefinitionException` vì nó không biết phải chọn Bean nào trong hai Bean khả dụng. Hơn nữa, việc khởi tạo những Bean không cần thiết (như tạo Bean OpenAI ở môi trường local) gây lãng phí tài nguyên.

### Phương Án C (Tự Thiết Lập Key Cấu Hình Riêng)
- **Cấu Hình Sai Key Chuẩn Của Spring AI:** Phương án C sử dụng các key không thuộc chuẩn của thư viện Spring AI (ví dụ `spring.ai.ollama.url` thay vì `spring.ai.ollama.base-url`). Điều này làm cho cơ chế Auto-Configuration của Spring AI hoàn toàn không nhận diện được và hệ thống sẽ không thể kết nối tới mô hình.
- **Vi phạm yêu cầu "không can thiệp mã nguồn Java":** Việc sử dụng thuộc tính tự chế như `spring.ai.active-model-type=ollama` đòi hỏi lập trình viên phải tự viết code Java (sử dụng `@ConditionalOnProperty`, tự khai báo Bean...) để xử lý logic "nếu là ollama thì dùng bean này, nếu là openai thì dùng bean kia". Điều này hoàn toàn đi ngược lại yêu cầu của đề bài là chỉ dựa vào cấu hình properties.
