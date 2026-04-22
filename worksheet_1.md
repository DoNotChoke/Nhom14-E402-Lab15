# Worksheet 1

## 1. Xác định bối cảnh khách hàng, tổ chức sử dụng sản phẩm

Sản phẩm này phù hợp với bối cảnh một trường đại học, học viện hoặc cơ sở giáo dục đang cần số hóa hoạt động tư vấn tuyển sinh và hỗ trợ sinh viên đầu vào. Tổ chức sử dụng sản phẩm chủ yếu là phòng tuyển sinh, phòng đào tạo, phòng công tác sinh viên hoặc bộ phận chuyển đổi số trong nhà trường. Trong thực tế, các đơn vị này thường phải tiếp nhận số lượng lớn câu hỏi lặp lại từ thí sinh, phụ huynh và sinh viên năm nhất, đặc biệt vào các giai đoạn cao điểm như mùa tuyển sinh, nhập học, đăng ký học phần hoặc xử lý thủ tục học vụ. Vì vậy, chatbot không chỉ là công cụ trả lời tự động mà còn là một lớp hỗ trợ vận hành cho bộ máy hành chính giáo dục, giúp chuẩn hóa thông tin, tăng khả năng phục vụ và giảm tải cho cán bộ.

## 2. Liệt kê dữ liệu mà hệ thống sẽ động đến

Hệ thống sẽ động đến các nhóm dữ liệu chính sau.
- Dữ liệu tri thức nghiệp vụ và hành chính, bao gồm FAQ tuyển sinh, quy định đào tạo, quy chế học vụ, biểu mẫu, hướng dẫn thủ tục, thông báo, lịch học, mốc thời gian quan trọng và các tài liệu nội bộ được phép công bố cho người học.
- Dữ liệu tương tác, bao gồm câu hỏi người dùng, lịch sử hội thoại, log truy vấn, phản hồi người dùng và dữ liệu đánh giá chất lượng câu trả lời.
- Dữ liệu hệ thống, bao gồm chỉ mục tìm kiếm, vector embedding, metadata tài liệu, dữ liệu cấu hình và dữ liệu giám sát vận hành. Nếu mở rộng phạm vi triển khai, hệ thống có thể còn liên quan đến dữ liệu định danh cơ bản của người dùng như mã sinh viên, email trường, vai trò người dùng hoặc khoa/ngành để cá nhân hóa câu trả lời theo bối cảnh.

## 3. Đánh giá mức độ nhạy cảm của dữ liệu

Mức độ nhạy cảm của dữ liệu trong hệ thống là trung bình đến cao, tùy theo loại dữ liệu cụ thể. Các tài liệu như FAQ công khai, thông tin tuyển sinh chung hoặc hướng dẫn biểu mẫu công khai có mức nhạy cảm thấp. Tuy nhiên, các quy định nội bộ, biểu mẫu có luồng xử lý hành chính, log truy vấn, lịch sử hội thoại và dữ liệu người dùng có thể mang tính nhạy cảm trung bình vì chúng phản ánh hành vi sử dụng, nhu cầu tư vấn và đôi khi có chứa thông tin cá nhân. Nếu hệ thống tích hợp sâu với dữ liệu sinh viên như mã số sinh viên, trạng thái học tập, thông tin ngành học hoặc hồ sơ liên quan đến học vụ, mức độ nhạy cảm sẽ tăng lên đáng kể vì khi đó hệ thống bắt đầu chạm tới dữ liệu cá nhân và dữ liệu nghiệp vụ nội bộ. Do đó, khi phân tích triển khai, cần phân tách rõ dữ liệu công khai, dữ liệu nội bộ và dữ liệu cá nhân để áp dụng chính sách bảo vệ phù hợp.

## 4. Chọn cloud, on-prem hay hybrid? và lý do cho mô hình đó

Mô hình phù hợp nhất là hybrid. Với bài toán này, nhà trường cần vừa đảm bảo khả năng mở rộng linh hoạt vào mùa cao điểm, vừa kiểm soát tốt dữ liệu và các thành phần nhạy cảm. Hạ tầng cloud phù hợp cho các thành phần cần co giãn theo lưu lượng như web frontend, API gateway, load balancer, cache, hàng đợi tác vụ hoặc các dịch vụ phục vụ tra cứu tri thức công khai. Trong khi đó, các dữ liệu nội bộ, kho văn bản nhạy cảm, hệ thống tích hợp với dữ liệu sinh viên hoặc các thành phần yêu cầu kiểm soát truy cập chặt chẽ nên được đặt on-prem hoặc private environment của tổ chức. Cách tiếp cận hybrid cho phép tận dụng ưu điểm của cloud về khả năng scale và triển khai nhanh, đồng thời vẫn giữ được tính kiểm soát, tuân thủ và an toàn dữ liệu đối với các tài sản thông tin quan trọng của nhà trường.

## 5. Dữ liệu có cần được rời khỏi tổ chức không?

Không phải mọi dữ liệu đều cần rời khỏi tổ chức. Các tài liệu công khai như FAQ tuyển sinh, thông báo tuyển sinh hoặc hướng dẫn nhập học có thể được đồng bộ ra môi trường cloud để phục vụ truy cập nhanh và chịu tải lớn. Ngược lại, các tài liệu nội bộ, log hội thoại chi tiết, dữ liệu định danh người dùng và các thông tin liên quan đến học vụ cá nhân nên được ưu tiên lưu trữ và xử lý trong phạm vi kiểm soát của tổ chức. Nếu hệ thống sử dụng mô hình AI hoặc dịch vụ bên ngoài, cần cân nhắc chỉ gửi phần ngữ cảnh tối thiểu cần thiết, thực hiện ẩn hoặc loại bỏ thông tin nhạy cảm trước khi truyền đi, đồng thời có chính sách rõ ràng về lưu trữ, mã hóa và kiểm toán. Nói cách khác, dữ liệu có thể rời khỏi tổ chức ở mức chọn lọc, nhưng không nên mặc định toàn bộ dữ liệu đều đi ra ngoài.

## 6. Luồng hoạt động

```mermaid
flowchart TD
    A[Người dùng đặt câu hỏi] --> B[Chatbot API]
    B --> C[Kiểm tra loại câu hỏi và quyền truy cập]
    C --> D[Tìm kiếm trong FAQ, quy định, biểu mẫu]
    D --> E[Tạo ngữ cảnh trả lời]
    E --> F[Mô hình/Agent sinh câu trả lời]
    F --> G[Trả kết quả cho người dùng]
    G --> H[Lưu log và phản hồi để theo dõi chất lượng]
```

## 7. Kiến trúc chi tiết: dùng gì để làm gì?

Để hệ thống dễ phân tích về deployment và cost, có thể mô tả kiến trúc chi tiết theo từng thành phần như sau.

- **Frontend Web hoặc Chat UI**: dùng để người dùng cuối như thí sinh, sinh viên năm nhất hoặc cán bộ tuyển sinh gửi câu hỏi và nhận phản hồi từ chatbot.
- **API Backend (FastAPI hoặc Node.js service)**: dùng để nhận request từ frontend, kiểm tra xác thực cơ bản, điều phối luồng xử lý và trả kết quả về cho người dùng.
- **LangChain hoặc LangGraph**: dùng để xây pipeline agent/RAG, quản lý các bước như rewrite câu hỏi, retrieval, tạo ngữ cảnh, gọi model và fallback.
- **LLM provider hoặc model server**: dùng để sinh câu trả lời tự nhiên từ ngữ cảnh đã truy xuất. Nếu dùng dịch vụ ngoài thì có thể gọi API model; nếu tự triển khai thì dùng model server nội bộ.
- **Vector Database (Milvus, pgvector hoặc Elasticsearch vector search)**: dùng để lưu embedding và truy xuất ngữ nghĩa các đoạn FAQ, quy định, biểu mẫu và tài liệu học vụ.
- **Elasticsearch hoặc OpenSearch**: dùng để keyword search, full-text search và hỗ trợ hybrid retrieval khi cần tìm chính xác theo từ khóa, mã biểu mẫu hoặc điều khoản cụ thể.
- **PostgreSQL**: dùng để lưu metadata tài liệu, thông tin phiên bản văn bản, dữ liệu cấu hình, lịch sử ticket escalation và các dữ liệu nghiệp vụ có cấu trúc.
- **Redis**: dùng để semantic cache, session cache, rate limiting và lưu các dữ liệu tạm thời nhằm tăng tốc phản hồi trong mùa cao điểm.
- **Object Storage (MinIO, S3 hoặc storage nội bộ)**: dùng để lưu file nguồn như PDF, DOCX, biểu mẫu, quy chế, thông báo và các tài liệu được ingest vào hệ thống.
- **Worker / Queue (Celery, RabbitMQ, Kafka hoặc Redis Queue)**: dùng để xử lý bất đồng bộ các tác vụ như ingest tài liệu mới, tạo embedding, re-index, tổng hợp log hoặc gửi cảnh báo.
- **Langfuse**: dùng để tracing, quan sát pipeline LLM, theo dõi prompt, token usage, latency, cost mỗi request và đánh giá chất lượng trả lời theo từng phiên.
- **ELK Stack (Elasticsearch, Logstash, Kibana) hoặc OpenSearch stack**: dùng để logging hệ thống, tập trung log từ API, worker, retrieval layer và model gateway để debug và monitor vận hành.
- **Prometheus + Grafana**: dùng để monitor hạ tầng và dịch vụ thời gian thực như CPU, memory, request rate, error rate, p95 latency, queue length và cache hit rate.
- **Keycloak hoặc hệ thống SSO của trường**: dùng để xác thực người dùng nội bộ, phân quyền theo vai trò như thí sinh, sinh viên, cán bộ tuyển sinh hoặc cán bộ đào tạo.
- **Nginx / API Gateway / Load Balancer**: dùng để phân phối tải, giới hạn tốc độ truy cập, bảo vệ hệ thống ở lớp ngoài và hỗ trợ scale khi traffic tăng mạnh.
- **CI/CD pipeline**: dùng để tự động build, test và triển khai hệ thống, giúp cập nhật phiên bản nhanh hơn và giảm rủi ro khi thay đổi.

Chia thành 5 lớp chính:
- **Lớp giao diện**: frontend chat.
- **Lớp điều phối**: API backend + LangChain/LangGraph.
- **Lớp AI và retrieval**: LLM + vector DB + Elasticsearch.
- **Lớp dữ liệu**: PostgreSQL + object storage.
- **Lớp vận hành**: Redis + queue + Langfuse + ELK + Prometheus/Grafana.
