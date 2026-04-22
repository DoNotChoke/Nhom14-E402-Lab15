# Worksheet 4

## 1. Scale khi traffic tăng đột biến, response chậm

Khi traffic tăng đột biến, hệ thống không nên chỉ mở rộng một thành phần duy nhất mà cần scale theo từng lớp chức năng. Ở lớp tiếp nhận request, cần có load balancer và autoscaling cho API server để tránh nghẽn tại điểm vào. Ở lớp xử lý hội thoại, cần tách riêng các thành phần như truy xuất tài liệu, orchestration agent, cache và gọi model để có thể scale độc lập. Ví dụ, nếu bottleneck nằm ở bước gọi model hoặc vector search thì chỉ tăng số instance cho các worker tương ứng sẽ hiệu quả hơn là tăng toàn bộ hệ thống.

Để xử lý response chậm trong giai đoạn cao điểm, nên ưu tiên các kỹ thuật giảm tải trước khi chỉ nghĩ đến việc tăng tài nguyên. Những hướng quan trọng gồm có semantic caching cho các câu hỏi lặp lại, giới hạn số lượng tài liệu đưa vào ngữ cảnh, giảm chiều dài lịch sử hội thoại, áp dụng rate limiting cho các client gửi quá dày và tách các tác vụ không cần trả kết quả ngay ra khỏi luồng đồng bộ. Ngoài ra, hệ thống nên có hàng đợi để làm phẳng burst traffic, nhờ đó tránh tình trạng toàn bộ request cùng dồn trực tiếp vào model hoặc backend truy xuất.

Về mặt kiến trúc, một hướng thực dụng là chia thành hai chế độ vận hành. Chế độ bình thường ưu tiên chất lượng trả lời tối đa với pipeline đầy đủ. Chế độ cao điểm ưu tiên độ ổn định, trong đó hệ thống được phép giảm bớt độ sâu retrieval, dùng cache tích cực hơn, route nhiều request sang mô hình rẻ hơn hoặc trả lời bằng flow đơn giản đối với các câu FAQ phổ biến. Cách tiếp cận này giúp duy trì chất lượng trải nghiệm ở mức chấp nhận được thay vì để toàn hệ thống chậm đồng loạt.

## 2. Request nào cần real-time, request nào có thể async?

Những request cần real-time là các truy vấn hỏi đáp trực tiếp của người dùng khi họ đang tương tác với chatbot. Ví dụ, hỏi về điều kiện xét tuyển, hồ sơ nhập học, thời hạn nộp giấy tờ, cách đăng ký học phần, cách xin biểu mẫu hoặc giải thích một quy định học vụ. Đây là các tình huống mà người dùng kỳ vọng phản hồi gần như ngay lập tức, vì chatbot được sử dụng như một công cụ hỗ trợ tương tác tức thời. Ngoài ra, các request kiểm tra quyền truy cập, xác thực vai trò hoặc truy xuất dữ liệu cá nhân phục vụ câu trả lời cũng nên được xử lý trong luồng đồng bộ nếu chúng quyết định trực tiếp nội dung phản hồi.

Các request có thể async là những tác vụ nền không cần kết quả tức thời cho người dùng. Ví dụ gồm cập nhật tài liệu mới, re-index dữ liệu, tạo embedding, làm sạch log, tổng hợp thống kê usage, đánh giá chất lượng câu trả lời, gửi cảnh báo cho quản trị viên, đồng bộ dữ liệu từ phòng đào tạo hoặc tạo báo cáo về các câu hỏi phổ biến trong tuần. Ngoài ra, nếu chatbot cần escalte sang con người, việc tạo ticket, chuyển tiếp hội thoại hoặc gửi email thông báo cũng có thể xử lý bất đồng bộ. Tách rõ hai nhóm request này là rất quan trọng vì nó giúp hệ thống giữ được tốc độ phản hồi cho phần tương tác cốt lõi, đồng thời vẫn duy trì các chức năng vận hành cần thiết ở hậu trường.

## 3. Mô tả tác động tới user khi: traffic tăng, provider timeout, response chậm

Khi traffic tăng mạnh, tác động đầu tiên mà người dùng cảm nhận được là chatbot phản hồi chậm hơn, đôi khi phải chờ lâu mới thấy câu trả lời. Nếu hệ thống không có cơ chế bảo vệ phù hợp, người dùng còn có thể gặp tình trạng timeout, nhận câu trả lời không đầy đủ hoặc phải gửi lại nhiều lần. Trong bối cảnh tuyển sinh và học vụ, điều này làm giảm niềm tin vào hệ thống rất nhanh, đặc biệt khi người dùng đang cần thông tin gấp về hạn nộp hồ sơ, thủ tục hoặc lịch quan trọng.

Khi provider model hoặc dịch vụ bên ngoài bị timeout, trải nghiệm của người dùng có thể tệ hơn nữa vì lỗi thường xảy ra theo cách khó hiểu. Người dùng có thể nhìn thấy chatbot quay vòng lâu rồi trả lỗi chung chung, hoặc nhận một câu trả lời bị cắt giữa chừng. Nếu sự cố xảy ra đúng mùa cao điểm, cảm nhận của người dùng sẽ là hệ thống “không đáng tin” ngay cả khi dữ liệu của trường là đúng. Do đó, reliability ở đây không chỉ là uptime kỹ thuật mà còn là độ ổn định cảm nhận được từ phía người dùng.

Khi response chậm nhưng chưa hẳn lỗi, tác động vẫn đáng kể. Người dùng có thể mất kiên nhẫn, gửi lặp lại cùng một câu hỏi, vô tình làm tải hệ thống tăng thêm. Một số người dùng sẽ bỏ sang gọi điện, nhắn tin trực tiếp cho cán bộ hoặc tự tìm thông tin ở nguồn khác, khiến mục tiêu giảm tải cho nhà trường không đạt được. Vì vậy, trong hệ thống này, chậm kéo dài gần như cũng là một dạng failure ở góc độ trải nghiệm.

## 4. Chọn ra các metric cần monitor

Về online metrics, nhóm cần theo dõi các chỉ số phản ánh trực tiếp sức khỏe vận hành của hệ thống. Trước hết là request per second, số lượng user đồng thời, latency trung bình và latency ở tail như p95 hoặc p99 để phát hiện tình trạng chậm trong giờ cao điểm. Tiếp theo là error rate, timeout rate, cache hit rate, queue length, tỷ lệ fallback, tỷ lệ retry khi gọi provider và tỷ lệ thành công của các bước retrieval hoặc orchestration. Ngoài ra, cần theo dõi token usage trung bình trên mỗi request, chi phí trung bình theo phiên, tốc độ trả lời streaming nếu có và mức sử dụng tài nguyên như CPU, memory, GPU hoặc throughput của vector database.

Về offline metrics, nên tách riêng để đánh giá chất lượng hệ thống mà không phụ thuộc trực tiếp vào tải runtime. Các metric quan trọng gồm retrieval recall, precision của tài liệu được lấy ra, answer groundedness, answer accuracy so với bộ câu hỏi kiểm thử, tỷ lệ hallucination, citation correctness và tỷ lệ câu trả lời đúng ở các nhóm intent khác nhau như tuyển sinh, học vụ hay biểu mẫu. Ngoài ra, nếu hệ thống dùng model routing hoặc fallback flow, nhóm cũng nên đo chất lượng theo từng luồng để biết chiến lược tối ưu cost có làm giảm chất lượng hay không.

Online metrics giúp trả lời câu hỏi hệ thống có đang chạy ổn định không, còn offline metrics giúp trả lời câu hỏi hệ thống có trả lời đúng và hữu ích không. Một hệ thống có latency đẹp nhưng trả lời sai vẫn là hệ thống thất bại. Ngược lại, một hệ thống có chất lượng tốt trên benchmark nhưng sập trong giờ cao điểm cũng không đạt yêu cầu triển khai thực tế.

## 5. Fallback proposal

Fallback proposal nên được thiết kế theo nhiều tầng thay vì chỉ có một phương án duy nhất. Tầng đầu tiên là fallback sang semantic cache hoặc exact cache nếu câu hỏi đủ giống với các câu đã có câu trả lời đáng tin cậy. Đây là phương án rẻ nhất và nhanh nhất, đặc biệt hiệu quả trong mùa tuyển sinh khi nhiều người hỏi cùng một nội dung.

Tầng thứ hai là fallback sang rule-based flow hoặc FAQ flow đối với các câu hỏi thuộc nhóm phổ biến, có cấu trúc rõ và ít cần suy luận. Ví dụ như hỏi về hồ sơ, mốc thời gian, link biểu mẫu, địa chỉ liên hệ, quy trình nhập học hoặc hướng dẫn đăng ký học phần cơ bản. Với nhóm này, rule-based flow rất phù hợp vì ổn định, rẻ và ít phụ thuộc vào provider.

Tầng thứ ba là fallback sang mô hình nhỏ hơn hoặc mô hình dự phòng khi provider chính bị timeout hoặc quá tải. Nếu hệ thống đang dùng một model mạnh cho các request phức tạp, nên có một model nhẹ hơn để trả lời ở chế độ degraded mode. Mô hình dự phòng này không cần tốt bằng mô hình chính trong mọi trường hợp, nhưng phải đủ để trả lời các câu hỏi phổ biến ở mức chấp nhận được.

Tầng cuối cùng là human escalation. Đây là phương án cần thiết cho các trường hợp chatbot không đủ tự tin, gặp câu hỏi vượt ngoài dữ liệu, câu hỏi quá nhạy cảm hoặc đã fallback nhiều lần mà vẫn không trả lời tốt. Human escalation đặc biệt quan trọng với các vấn đề liên quan đến hồ sơ cá nhân, ngoại lệ quy chế, khiếu nại, tình huống đặc biệt về nhập học hoặc các trường hợp mà câu trả lời sai có thể gây hậu quả thực tế cho người học. Khi escalte sang con người, hệ thống nên chuyển kèm tóm tắt hội thoại, intent dự đoán và các tài liệu đã tra cứu để cán bộ xử lý nhanh hơn.

Vì vậy, phương án fallback phù hợp nhất không phải chọn một trong ba mà là kết hợp cả ba theo thứ tự ưu tiên. Với câu hỏi lặp lại thì ưu tiên cache. Với câu hỏi hành chính rõ mẫu thì ưu tiên rule-based flow. Với câu hỏi cần sinh ngôn ngữ nhưng provider chính lỗi thì chuyển sang model dự phòng. Và với câu hỏi nhạy cảm hoặc độ tự tin thấp thì escalte sang con người. Đây là phương án cân bằng tốt giữa chi phí, độ ổn định và an toàn vận hành.
