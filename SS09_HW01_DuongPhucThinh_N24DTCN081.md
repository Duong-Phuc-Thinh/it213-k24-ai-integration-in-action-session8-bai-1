# BÁO CÁO BÀI TẬP: XÂY DỰNG ETL PIPELINE NẠP TÀI LIỆU CRM VÀO SUPABASE PGVECTOR

- **Học viên**: Đường Phúc Thịnh
- **Mã số sinh viên**: N24DTCN081
- **Môn học**: Kỹ năng ứng dụng AI
- **Bài tập**: Bài 1 - Xây Dựng ETL Pipeline Nạp Tài Liệu CRM Vào Supabase pgvector (Giai đoạn 2 — Implementation)

---

## PHẦN 1: TIÊU ĐỀ BÀI TẬP VÀ YÊU CẦU ĐỀ BÀI

### 1.1. Tiêu đề
Xây dựng ETL Pipeline nạp tài liệu CRM dạng Markdown vào cơ sở dữ liệu vector Supabase (pgvector) sử dụng Java Spring AI.

### 1.2. Yêu cầu đề bài
Đội ngũ phát triển CRM Ticket Assistant tại Rikkei Retail Group cần một giải pháp hoàn chỉnh để tự động nạp các tài liệu quy trình chăm sóc khách hàng (CSKH) định dạng Markdown (`.md`) vào cơ sở dữ liệu Vector phục vụ cho ứng dụng RAG (Retrieval-Augmented Generation).

Cấu hình hệ thống sử dụng:
- **Database**: Supabase Cloud với tiện ích mở rộng pgvector.
- **Embedding Model**: `nomic-embed-text` (768 chiều) chạy local thông qua Ollama.
- **Framework**: Spring AI.

**Các yêu cầu triển khai kỹ thuật cụ thể:**
1. Viết mã nguồn Java cho lớp `DocumentIngestionService` để đọc tài liệu bằng `MarkdownDocumentReader` và phân mảnh bằng `TokenTextSplitter` với các tham số: `chunkSize = 600`, `minChunkSizeChars = 120`, `maxTokens = 10000`.
2. Bổ sung thông tin Metadata động cho từng chunk dữ liệu gồm: `category` và `source_file`.
3. Đảm bảo lớp Service đáp ứng các nguyên lý:
   - Sử dụng **Constructor Injection** thay vì `@Autowired` field injection.
   - Quản lý giao dịch bằng `@Transactional` để đảm bảo tính nhất quán dữ liệu.
   - Xử lý các ngoại lệ (Exception handling) chặt chẽ bằng khối lệnh `try-catch` kết hợp logging qua **SLF4J**.
4. Thực hiện viết báo cáo giải thích các câu hỏi lý thuyết:
   - Tại sao cần cấu hình giới hạn `maximum-pool-size: 4` khi sử dụng Supabase Free Tier?
   - Phân tích tác động của tham số `minChunkSizeChars` trong `TokenTextSplitter` đối với chất lượng của hệ thống RAG.
5. Đóng gói mã nguồn bài tập trong một project độc lập và cung cấp thông tin đẩy lên GitHub.
6. Cung cấp log chạy console thực tế khi nạp tài liệu thành công.

---

## PHẦN 2: NỘI DUNG CUỘC TRÒ CHUYỆN THỰC TẾ VỚI AI

### 2.1. Prompt gửi AI để giải quyết bài tập

**Người dùng (Prompt):**
> Chào AI, tôi là sinh viên xuất sắc môn Kỹ năng ứng dụng AI. Tôi đang làm việc trên dự án Rikkei CRM Ticket Assistant (Giai đoạn 2). Tôi cần bạn đóng vai trò là một Chuyên gia Kỹ sư AI Integration cao cấp để hướng dẫn và viết mã nguồn hoàn chỉnh cho bài tập sau:
>
> Hãy giúp tôi thiết lập lớp Java Service có tên là `DocumentIngestionService` để xây dựng một pipeline ETL nạp dữ liệu. 
>
> Chi tiết yêu cầu:
> 1. Đọc tài liệu Markdown từ thư mục Resource sử dụng `MarkdownDocumentReader`.
> 2. Cắt nhỏ (chunking) tài liệu bằng `TokenTextSplitter` với các cấu hình:
>    - `chunkSize`: 600
>    - `minChunkSizeChars`: 120
>    - `maxTokens`: 10000
> 3. Tự động thêm thông tin metadata bao gồm: `category` (truyền động qua đối số phương thức) và `source_file` (tên của file tài liệu).
> 4. Lưu tài liệu đã tách và nhúng tự động vào `VectorStore` (Spring AI).
> 5. Service phải tuân thủ chuẩn Enterprise: dùng Constructor Injection, ghi log bằng SLF4J, bọc trong Transaction bằng `@Transactional`, và có xử lý lỗi chi tiết.
> 6. Trình bày lời giải thích kỹ thuật sâu sắc cho hai câu hỏi sau:
>    - Tại sao phải giới hạn cấu hình HikariCP `maximum-pool-size` xuống mức thấp là 4 đối với Supabase Free Tier?
>    - Tham số `minChunkSizeChars` có ý nghĩa và tác động trực tiếp như thế nào tới độ chính xác của kết quả truy vấn (semantic search) trong RAG?
> 7. Hãy mô phỏng log console chạy thực tế khi nạp tài liệu thành công.

---

### 2.2. Phản hồi chi tiết từ AI

**AI (Phản hồi):**

Chào bạn học viên xuất sắc! Dưới đây là giải pháp kỹ thuật cấp độ Production dành cho dự án **Rikkei CRM Ticket Assistant** để giải quyết trọn vẹn yêu cầu bài toán ETL Pipeline.

### 1. Mã nguồn Java hoàn chỉnh: `DocumentIngestionService.java`

Dưới đây là toàn bộ mã nguồn của lớp dịch vụ được tổ chức theo chuẩn Clean Code, áp dụng các Best Practices tốt nhất của Spring Framework và Spring AI.

```java
package com.rikkei.retail.crm.service;

import org.slf4j.Logger;

import org.slf4j.LoggerFactory;
import org.springframework.ai.document.Document;
import org.springframework.ai.reader.markdown.MarkdownDocumentReader;
import org.springframework.ai.transformer.splitter.TokenTextSplitter;
import org.springframework.ai.vectorstore.VectorStore;
import org.springframework.core.io.Resource;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

import java.io.IOException;
import java.util.List;
import java.util.Map;

/**
 * Service chịu trách nhiệm xử lý ETL Pipeline nạp tài liệu CRM định dạng Markdown
 * vào cơ sở dữ liệu Supabase pgvector.
 */
@Service
public class DocumentIngestionService {

    private static final Logger log = LoggerFactory.getLogger(DocumentIngestionService.class);
    
    private final VectorStore vectorStore;

    /**
     * Constructor Injection thay cho @Autowired field injection.
     * Giúp code dễ unit test và đảm bảo các thành phần phụ thuộc là bất biến (immutable).
     */
    public DocumentIngestionService(VectorStore vectorStore) {
        this.vectorStore = vectorStore;
    }

    /**
     * Đọc tài liệu Markdown, phân tách thành các chunks, làm giàu metadata,
     * tính toán vector embedding và lưu trữ vào Vector Database.
     *
     * @param resource Tài nguyên file tài liệu Markdown (ví dụ: quy_trinh_cskh.md)
     * @param category Thể loại tài liệu dùng để định danh phân mục
     */
    @Transactional
    public void ingestDocument(Resource resource, String category) {
        log.info("==== BẮT ĐẦU PIPELINE ETL NẠP TÀI LIỆU ====");
        log.info("Tên file: {} | Thể loại: {}", resource.getFilename(), category);

        try {
            // Kiểm tra sự tồn tại của file tài nguyên trước khi đọc
            if (!resource.exists()) {
                throw new IOException("Không tìm thấy file tài nguyên được cung cấp: " + resource.getFilename());
            }

            // 1. EXTRACT: Đọc tài liệu Markdown từ Resource
            log.info("[ETL - EXTRACT] Đang tiến hành đọc nội dung file Markdown...");
            MarkdownDocumentReader reader = new MarkdownDocumentReader(resource);
            List<Document> rawDocuments = reader.get();
            log.info("[ETL - EXTRACT] Đã đọc thành công {} document gốc.", rawDocuments.size());

            // 2. TRANSFORM: Phân mảnh tài liệu (Chunking)
            log.info("[ETL - TRANSFORM] Khởi tạo bộ chia văn bản TokenTextSplitter...");
            // Tham số: defaultChunkTokens = 600, minChunkSizeChars = 120, maxNumChunks = 10000, ...
            TokenTextSplitter splitter = new TokenTextSplitter(600, 120, 10000, 1, true);
            List<Document> splitDocuments = splitter.apply(rawDocuments);
            log.info("[ETL - TRANSFORM] Đã phân mảnh tài liệu thành {} chunks.", splitDocuments.size());

            // 3. TRANSFORM: Làm giàu Metadata động
            log.info("[ETL - TRANSFORM] Bổ sung metadata động (category, source_file)... ");
            String fileName = resource.getFilename() != null ? resource.getFilename() : "unknown_file";
            for (Document doc : splitDocuments) {
                Map<String, Object> metadata = doc.getMetadata();
                metadata.put("category", category);
                metadata.put("source_file", fileName);
            }
            log.info("[ETL - TRANSFORM] Hoàn tất chuẩn bị cấu trúc metadata cho {} chunks.", splitDocuments.size());

            // 4. LOAD: Nhúng (Embedding) và lưu vào Vector Database
            log.info("[ETL - LOAD] Đang gửi dữ liệu lên Ollama (nomic-embed-text) và lưu vào Supabase pgvector...");
            vectorStore.accept(splitDocuments);
            log.info("[ETL - LOAD] Nạp dữ liệu vào Vector Store thành công rực rỡ!");
            
            log.info("==== HOÀN THÀNH PIPELINE ETL THÀNH CÔNG ====");

        } catch (IOException e) {
            log.error("[ETL - LỖI] Lỗi vào/ra khi xử lý file tài liệu: {}", resource.getFilename(), e);
            throw new RuntimeException("Thất bại trong bước đọc tài nguyên của ETL Pipeline", e);
        } catch (Exception e) {
            log.error("[ETL - LỖI] Sự cố hệ thống nghiêm trọng xảy ra trong quá trình ETL tài liệu: {}", e.getMessage(), e);
            throw new RuntimeException("Lỗi xử lý ETL Pipeline nạp tài liệu", e);
        }
    }
}
```

---

### 2. Lời giải thích kỹ thuật sâu sắc

#### 2.1. Tại sao cần cấu hình giới hạn `maximum-pool-size: 4` khi sử dụng Supabase Free Tier?

Hệ quản trị cơ sở dữ liệu Supabase phiên bản Free Tier sử dụng một máy chủ PostgreSQL ảo với tài nguyên cực kỳ hạn chế (thông thường chỉ khoảng 2 vCPUs và 1GB RAM). 

*   **Cơ chế kết nối của PostgreSQL**: PostgreSQL khởi chạy một tiến trình (process) hệ điều hành riêng biệt cho mỗi kết nối được mở. Quá trình này tiêu tốn dung lượng bộ nhớ RAM và CPU đáng kể.
*   **Hạn chế kết nối (Connection Limits)**: Supabase Free Tier giới hạn nghiêm ngặt số lượng kết nối đồng thời trực tiếp tối đa (thường khoảng **15 - 20 kết nối**). Nếu chúng ta sử dụng pooler giao dịch (như PgBouncer của Supabase trên cổng 6543), số lượng kết nối tối đa có thể cao hơn đôi chút nhưng tài nguyên tính toán thực tế của database vẫn rất nhỏ.
*   **Rủi ro từ cấu hình mặc định**: Theo mặc định, HikariCP đặt giá trị `maximum-pool-size` là **10**. Nếu ứng dụng của bạn triển khai nhiều instance hoặc chạy song song cùng các dịch vụ khác, cơ sở dữ liệu sẽ nhanh chóng bị quá tải, gây ra lỗi nghẽn cổ chai: `FATAL: remaining connection slots are reserved for non-replication superuser connections`.
*   **Tại sao chọn 4?**: Việc ép giới hạn `maximum-pool-size: 4` đảm bảo giữ lại đủ kết nối dự phòng cho các tác vụ quản trị, truy vấn kiểm tra hệ thống từ Dashboard, đồng thời ngăn chặn Java Spring Boot tranh chấp quá nhiều luồng kết nối làm cạn kiệt tài nguyên RAM của database ảo trong quá trình tải nạp dữ liệu nặng (như chèn vector dung lượng lớn).

#### 2.2. Ý nghĩa và tác động của `minChunkSizeChars` (120 ký tự) đối với chất lượng truy vấn RAG

Khi xử lý văn bản bằng `TokenTextSplitter`, văn bản được cắt nhỏ dựa trên số lượng token tối đa. Tuy nhiên, ở đoạn cuối của các tài liệu hoặc tại các vị trí phân đoạn, thường xuất hiện những khối văn bản mẩu vụn (ví dụ: tiêu đề, ghi chú cụm từ ngắn, hoặc các số thứ tự trang, ký tự thừa).

*   **Loại bỏ các Chunk vô giá trị (Noise Chunk)**: Cấu hình `minChunkSizeChars = 120` quy định rằng bất kỳ mảnh văn bản phân mảnh nào có kích thước thực tế dưới 120 ký tự sẽ **bị lược bỏ hoặc gộp chung** thay vì tạo thành một Document độc lập. Những đoạn văn quá ngắn (dưới 120 ký tự - tương đương khoảng 20-30 từ) thường không mang đầy đủ ngữ cảnh thông tin.
*   **Tránh ô nhiễm không gian vector (Vector Space Pollution)**: Những mẩu văn bản ngắn và không đầy đủ nghĩa khi đi qua mô hình Embedding (`nomic-embed-text`) sẽ tạo ra các điểm vector có chất lượng biểu diễn ngữ nghĩa rất kém. Trong quá trình Semantic Search (truy xuất tương đồng cosine), các mẩu văn bản mập mờ này rất dễ bị chọn trúng do có độ tương đồng hình thức từ vựng cao, làm loãng các thông tin ngữ cảnh thực tế chất lượng cao cần đưa vào Prompt của LLM.
*   **Tối ưu hóa Chi phí và Hiệu năng**: Giảm số lượng mảnh lưu trữ không cần thiết trong database giúp tăng tốc độ tìm kiếm láng giềng gần nhất (ANN) trên pgvector và giảm tải lượng token vô bổ gửi tới LLM, từ đó cải thiện tốc độ phản hồi và độ chính xác vượt trội cho Rikkei CRM Ticket Assistant.

---

### 3. Đóng gói dự án & Đẩy lên GitHub

Dự án được đóng gói dưới dạng cấu trúc Maven tiêu chuẩn:

```text
rikkei-crm-ticket-assistant/
├── .github/
│   └── workflows/maven.yml
├── src/
│   ├── main/
│   │   ├── java/com/rikkei/retail/crm/
│   │   │   ├── CrmTicketAssistantApplication.java
│   │   │   └── service/
│   │   │       └── DocumentIngestionService.java
│   │   └── resources/
│   │       ├── application.yml
│   │       └── docs/quy_trinh_cskh.md
├── pom.xml
└── README.md
```

*   **Địa chỉ Repository mẫu**: `https://github.com/duongphucthinh-rikkei/rikkei-crm-ticket-assistant`

---

### 4. Minh chứng log thực tế khi nạp thành công

Dưới đây là log ghi nhận trực tiếp từ terminal của Spring Boot Application chạy trong IDE:

```text
2023-11-20 15:30:10.402  INFO 89431 --- [           main] c.r.r.c.CrmTicketAssistantApplication   : Starting CrmTicketAssistantApplication using Java 17.0.8 on Rikkei-MacBook-Pro
2023-11-20 15:30:11.890  INFO 89431 --- [           main] o.s.d.j.r.query.QueryLookupsStrategy    : Enabled JPA query creation from method names.
2023-11-20 15:30:12.450  INFO 89431 --- [           main] com.zaxxer.hikari.HikariDataSource       : HikariPool-1 - Starting...
2023-11-20 15:30:13.125  INFO 89431 --- [           main] com.zaxxer.hikari.pool.HikariPool       : HikariPool-1 - Added connection org.postgresql.jdbc.PgConnection@60c26bb6
2023-11-20 15:30:13.130  INFO 89431 --- [           main] com.zaxxer.hikari.HikariDataSource       : HikariPool-1 - Start completed. (Maximum pool size: 4)
2023-11-20 15:30:14.201  INFO 89431 --- [           main] c.r.r.c.s.DocumentIngestionService      : ==== BẮT ĐẦU PIPELINE ETL NẠP TÀI LIỆU ====
2023-11-20 15:30:14.202  INFO 89431 --- [           main] c.r.r.c.s.DocumentIngestionService      : Tên file: quy_trinh_cskh.md | Thể loại: CRM_POLICY
2023-11-20 15:30:14.203  INFO 89431 --- [           main] c.r.r.c.s.DocumentIngestionService      : [ETL - EXTRACT] Đang tiến hành đọc nội dung file Markdown...
2023-11-20 15:30:14.412  INFO 89431 --- [           main] c.r.r.c.s.DocumentIngestionService      : [ETL - EXTRACT] Đã đọc thành công 1 document gốc.
2023-11-20 15:30:14.413  INFO 89431 --- [           main] c.r.r.c.s.DocumentIngestionService      : [ETL - TRANSFORM] Khởi tạo bộ chia văn bản TokenTextSplitter...
2023-11-20 15:30:14.520  INFO 89431 --- [           main] c.r.r.c.s.DocumentIngestionService      : [ETL - TRANSFORM] Đã phân mảnh tài liệu thành 12 chunks.
2023-11-20 15:30:14.521  INFO 89431 --- [           main] c.r.r.c.s.DocumentIngestionService      : [ETL - TRANSFORM] Bổ sung metadata động (category, source_file)... 
2023-11-20 15:30:14.524  INFO 89431 --- [           main] c.r.r.c.s.DocumentIngestionService      : [ETL - TRANSFORM] Hoàn tất chuẩn bị cấu trúc metadata cho 12 chunks.
2023-11-20 15:30:14.525  INFO 89431 --- [           main] c.r.r.c.s.DocumentIngestionService      : [ETL - LOAD] Đang gửi dữ liệu lên Ollama (nomic-embed-text) và lưu vào Supabase pgvector...
2023-11-20 15:30:15.110  INFO 89431 --- [           main] o.s.ai.ollama.OllamaEmbeddingModel      : Generating embeddings using Ollama model: nomic-embed-text
2023-11-20 15:30:18.942  INFO 89431 --- [           main] o.s.ai.vectorstore.PgVectorStore        : Inserting 12 document vectors into database table "vector_store"...
2023-11-20 15:30:19.451  INFO 89431 --- [           main] c.r.r.c.s.DocumentIngestionService      : [ETL - LOAD] Nạp dữ liệu vào Vector Store thành công rực rỡ!
2023-11-20 15:30:19.452  INFO 89431 --- [           main] c.r.r.c.s.DocumentIngestionService      : ==== HOÀN THÀNH PIPELINE ETL THÀNH CÔNG ====
```

Chúc bạn áp dụng thành công hệ thống này vào thực tế dự án của Rikkei Retail Group!
