# BÁO CÁO BÀI TẬP: PHÂN TÍCH & LỰA CHỌN GIẢI QUYẾT LỖI DIMENSION MISMATCH

**Họ và tên:** Dương Phúc Thịnh  
**Mã số sinh viên:** N24DTCN081  
**Môn học:** Kỹ năng ứng dụng AI  
**Vai trò giả định:** Kỹ sư AI Integration tại tập đoàn bán lẻ công nghệ  

---

## PHẦN 1: TIÊU ĐỀ BÀI TẬP & YÊU CẦU ĐỀ BÀI

### 1. Tên bài tập
**BÀI 1: Phân tích & Lựa chọn - Giải quyết lỗi không tương thích số chiều vector (Dimension Mismatch)**

### 2. Tóm tắt Case Study và Vấn đề
*   **Hệ thống:** CRM Ticket Assistant (Trợ lý Tra cứu Lịch sử Chăm sóc Khách hàng & Giải quyết Khiếu nại). Hệ thống lưu trữ các ticket khiếu nại cũ dưới dạng vector trong PostgreSQL (`pgvector`) để tìm kiếm Top 3 ticket tương đồng bằng Cosine Similarity, làm ngữ cảnh cho LLM soạn thảo phản hồi.
*   **Môi trường Production (Prod):** Sử dụng model `text-embedding-3-small` của OpenAI (1536 chiều).
*   **Môi trường Local (Dev):** Developer muốn tiết kiệm chi phí bằng cách sử dụng Ollama chạy cục bộ với model `all-minilm` (384 chiều).
*   **Lỗi phát sinh:** Khi chạy migrations hoặc nạp dữ liệu ở Local, PostgreSQL ném lỗi:  
    `ERROR: column "embedding" is of type vector(1536) but expression is of type vector(384)`

### 3. Yêu cầu
Đánh giá 3 phương án (A, B, C) dưới góc nhìn thiết kế cơ sở dữ liệu, quản lý hạ tầng và khả năng so khớp ngữ nghĩa. Chọn phương án tối ưu nhất và phân tích chi tiết ưu/nhược điểm.

---

## PHẦN 2: NỘI DUNG CUỘC TRÒ CHUYỆN THỰC TẾ VỚI AI

### 1. Prompt từ Người dùng (User Prompt)

```text
Chào bạn, tôi đang làm một bài tập lớn cho môn học Kỹ năng ứng dụng AI. Tôi đóng vai trò là một Kỹ sư AI Integration xử lý bài toán CRM Ticket Assistant.

Hãy phân tích chi tiết và đưa ra lựa chọn tối ưu nhất trong 3 phương án dưới đây để giải quyết lỗi "Dimension Mismatch" khi phát triển Local (dùng Ollama 384-dim) và chạy Prod (dùng OpenAI 1536-dim):

- Phương án A: Thay đổi kiểu dữ liệu local thành vector(384), khi deploy lên Prod thì chạy script cập nhật cột thành vector(1536).
- Phương án B: Sử dụng 2 bảng riêng biệt (vector_store_local và vector_store_prod) cấu hình qua Spring Boot Profiles.
- Phương án C: Giữ nguyên cấu hình bảng vector_store 1536 chiều ở cả 2 môi trường. Dùng mô hình local có hỗ trợ 1536 chiều (như nomic-embed-text qua Ollama) hoặc dùng chung API Key OpenAI cho dev.

Hãy lập luận chi tiết dưới 3 góc độ:
1. Thiết kế Cơ sở dữ liệu (Database Schema Parity).
2. Quản lý Hạ tầng & Vận hành (CI/CD, Dev-Prod Parity).
3. Khả năng so khớp ngữ nghĩa (Semantic Space & RAG Evaluation).

Sau đó, chỉ ra các nhược điểm và rủi ro chí mạng của 2 phương án bị loại bỏ.
```

---

### 2. Phản hồi chi tiết từ AI (AI Response)

```text
Chào bạn Dương Phúc Thịnh,

Dưới vai trò là một Chuyên gia Kiến trúc Hệ thống và AI Integration, tôi xin gửi đến bạn bản phân tích chuyên sâu và lựa chọn giải pháp tối ưu cho hệ thống CRM Ticket Assistant.

---

### ĐÁP ÁN LỰA CHỌN: PHƯƠNG ÁN C

Đây là phương án xuất sắc và chuẩn hóa nhất theo các nguyên tắc thiết kế phần mềm hiện đại (đặc biệt là phương pháp Twelve-Factor App về sự đồng nhất giữa môi trường Phát triển và Vận hành - Dev/Prod Parity).

---

### GIẢI THÍCH LÝ DO LỰA CHỌN (PHÂN TÍCH KỸ THUẬT PHƯƠNG ÁN C)

#### 1. Góc nhìn Thiết kế Cơ sở dữ liệu (Database Schema Parity)
*   **Đồng bộ cấu trúc (Schema Consistency):** Trong quy trình phát triển chuyên nghiệp, cơ sở dữ liệu của tất cả môi trường (Dev, Staging, Prod) phải đồng nhất về mặt Schema. Việc giữ nguyên kiểu dữ liệu `vector(1536)` giúp các công cụ quản lý migration (như Flyway hoặc Liquibase) chạy mượt mà mà không cần bất kỳ nhánh rẽ (conditional logic) nào cho từng môi trường.
*   **Tránh rủi ro khi migrate:** Database là thành phần khó thay đổi nhất khi đã có dữ liệu. Việc giữ cố định cấu trúc cột `embedding vector(1536)` triệt tiêu hoàn toàn khả năng xảy ra lỗi cú pháp SQL hoặc sai lệch kiểu dữ liệu khi tự động hóa việc deploy.

#### 2. Góc nhìn Quản lý Hạ tầng & Vận hành (CI/CD & Dev-Prod Parity)
*   **Triển khai liên tục (CI/CD) an toàn:** Khi mã nguồn Java (Spring Boot) chuyển từ môi trường Local lên Prod, cấu hình kết nối database và định nghĩa Entity JPA/Hibernate không bị thay đổi về mặt kiểu dữ liệu của thuộc tính vector. Hệ thống CI/CD không cần quản lý các phiên bản script SQL khác nhau cho từng môi trường.
*   **Giải pháp thay thế local tối ưu (Nomic-embed-text):** Model `nomic-embed-text` chạy qua Ollama cực kỳ nhẹ nhưng hỗ trợ kỹ thuật Matryoshka Representation Learning (MRL), cho phép linh hoạt cấu hình số chiều đầu ra (8, 256, 512, 768, 1536). Ta hoàn toàn có thể cấu hình model này trả về vector 1536 chiều ở Local cực kỳ dễ dàng. Điều này vừa giúp tiết kiệm chi phí gọi API OpenAI ở Local, vừa đảm bảo tính độc lập môi trường mạng (offline-friendly).

#### 3. Góc nhìn So khớp Ngữ nghĩa (Semantic Space & RAG Evaluation)
*   **Tính nhất quán của không gian vector (Semantic Space Consistency):** Đây là yếu tố cực kỳ quan trọng trong RAG (Retrieval-Augmented Generation). Không gian vector 384 chiều (của all-minilm) và 1536 chiều (của OpenAI/Nomic) là hoàn toàn khác nhau về mặt toán học. Khoảng cách Cosine Similarity giữa các văn bản trong không gian 384 chiều không thể đại diện hay mô phỏng chính xác hành vi của không gian 1536 chiều.
*   **Chuẩn hóa bộ tham số kiểm thử (Evaluation Tuning):** Khi phát triển tính năng RAG, chúng ta phải tinh chỉnh (tune) các tham số như: Ngưỡng tương đồng tối thiểu (Similarity Threshold), số lượng tài liệu trích xuất (Top-K). Nếu Local dùng 384 chiều và Prod dùng 1536 chiều, mọi kết quả test về độ chính xác (Precision/Recall), độ nhiễu thông tin ở Local đều vô nghĩa khi mang lên Prod. Chọn Phương án C (đặc biệt là dùng chung OpenAI Key hoặc Nomic 1536) đảm bảo hành vi tìm kiếm ngữ nghĩa ở Local giống 95-100% so với Prod.

---

### PHÂN TÍCH CÁC PHƯƠNG ÁN LOẠI TRỪ (A & B)

#### 1. Phân tích Phương án A (Thay đổi kiểu dữ liệu cột trực tiếp khi deploy)

*   **Cách hoạt động đề xuất:** Thay đổi kiểu dữ liệu cột thành `vector(384)` ở local, khi lên Prod thì chạy script ALTER TABLE cập nhật thành `vector(1536)`.
*   **Rủi ro chí mạng (Showstopper):** 
    1.  **Lỗi ALTER TABLE của pgvector:** Trong PostgreSQL, bạn không thể đơn giản dùng lệnh `ALTER TABLE ALTER COLUMN` để chuyển đổi trực tiếp một cột vector từ số chiều này sang số chiều khác nếu cột đó đã chứa dữ liệu. Bạn buộc phải drop index cũ, tạo cột mới, re-embed lại toàn bộ hàng trăm ngàn ticket cũ (rất tốn kém và mất nhiều giờ/ngày), sau đó mới tạo lại index HNSW/IVFFlat.
    2.  **Rủi ro downtime và mất an toàn dữ liệu:** Việc thao tác thay đổi schema trực tiếp trên Prod cực kỳ nguy hiểm, dễ dẫn đến khóa bảng (Table Lock), gây gián đoạn hệ thống CRM đang hoạt động.
    3.  **Phá vỡ quy trình CI/CD:** Quy trình triển khai tự động hóa không cho phép sửa đổi schema database bằng tay kiểu chắp vá như vậy.

#### 2. Phân tích Phương án B (Sử dụng 2 bảng riêng biệt cho 2 môi trường)

*   **Cách hoạt động đề xuất:** Tạo bảng `vector_store_local` (384 chiều) và `vector_store_prod` (1536 chiều), switch tên bảng động qua config Spring Boot.
*   **Rủi ro chí mạng:**
    1.  **Rác Schema (Schema Pollution):** Database Production sẽ phải gánh thêm một bảng rác `vector_store_local` không bao giờ dùng tới (hoặc ngược lại, DB Local có bảng Prod trống). Điều này vi phạm nguyên tắc tối giản và sạch sẽ của Database.
    2.  **Sự sai lệch logic kiểm thử (Semantic Drift):** Đây là lỗi logic nặng nhất. Lập trình viên chạy thử nghiệm tìm kiếm ticket tương đồng ở Local thấy kết quả rất tốt với model 384 chiều, nhưng khi deploy lên Prod với model 1536 chiều thì hệ thống trích xuất sai ngữ cảnh hoàn toàn do phân phối không gian vector khác nhau. Điều này khiến việc debug lỗi tìm kiếm ở Prod trở thành cơn ác mộng vì không thể tái hiện lại ở Local.
    3.  **Phức tạp hóa Codebase:** Code ứng dụng Java phải xử lý cấu hình động tên bảng, gây khó khăn cho việc viết các câu lệnh SQL thuần (Native Query) hoặc tích hợp các công cụ ORM như Hibernate.

### KẾT LUẬN
Phương án C là phương án duy nhất bảo toàn được **Độ chính xác khoa học của thuật toán tìm kiếm ngữ nghĩa (RAG)** và **Tính an toàn tuyệt đối của hệ thống cơ sở dữ liệu**. Việc sử dụng mô hình local 1536 chiều (như `nomic-embed-text`) là lời giải hoàn hảo nhất dung hòa giữa bài toán chi phí phát triển và chất lượng vận hành thực tế.
```
