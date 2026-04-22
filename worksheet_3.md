# Worksheet 3

## 1. Chọn ra 3 chiến lược optimization tốt nhất

Ba chiến lược tối ưu chi phí phù hợp nhất với bài toán agent chatbot hỗ trợ tuyển sinh, giải đáp học vụ và đồng hành với sinh viên mới là model routing, semantic caching và prompt compression kết hợp kiểm soát ngữ cảnh RAG. Đây là ba hướng tối ưu có tác động trực tiếp đến phần chi phí lớn nhất của hệ thống là inference và lượng token xử lý trên mỗi request, đồng thời vẫn tương đối khả thi để triển khai trong bối cảnh một hệ thống phục vụ số lượng lớn câu hỏi lặp lại theo mùa vụ.

Model routing phù hợp vì không phải mọi câu hỏi đều cần gọi cùng một mô hình có chi phí cao. Nhiều truy vấn như hỏi thời hạn, biểu mẫu, quy định đơn giản hoặc FAQ có thể được xử lý bằng mô hình nhỏ hơn hoặc thậm chí bằng luồng truy xuất có cấu trúc. Semantic caching phù hợp vì trong bối cảnh tuyển sinh và học vụ, tỷ lệ câu hỏi lặp lại rất cao, đặc biệt vào mùa cao điểm. Prompt compression và kiểm soát độ dài ngữ cảnh lại phù hợp vì chatbot kiểu RAG rất dễ bị đội chi phí do nhồi quá nhiều đoạn tài liệu vào một lần gọi mô hình, trong khi không phải đoạn nào cũng thật sự cần thiết cho câu trả lời.

## 2. Phân tích các chiến lược

### 2.1. Model routing

Model routing là chiến lược phân luồng request đến các mô hình khác nhau tùy theo độ khó, độ nhạy cảm và loại câu hỏi. Mục tiêu là chỉ dùng mô hình đắt hơn cho những trường hợp thật sự cần suy luận phức tạp, còn các câu hỏi phổ biến, ngắn, dễ tra cứu thì đi qua mô hình nhỏ hơn hoặc pipeline rẻ hơn.

Phần chi phí được tiết kiệm lớn nhất là chi phí inference. Nếu toàn bộ request đều chạy qua cùng một mô hình chất lượng cao, chi phí trung bình trên mỗi câu hỏi sẽ rất cao, đặc biệt trong mùa tuyển sinh khi khối lượng câu hỏi lặp lại tăng mạnh. Với model routing, các câu FAQ đơn giản như điều kiện xét tuyển, thời hạn nộp hồ sơ, học phí, biểu mẫu, địa điểm nộp giấy tờ hoặc các câu hỏi học vụ ngắn có thể được xử lý bằng mô hình nhỏ, hệ thống template hoặc cơ chế trả lời dựa trên đoạn trích phù hợp. Chỉ những câu hỏi nhiều ý, cần tổng hợp nhiều văn bản hoặc có dấu hiệu nhạy cảm mới được đẩy sang mô hình mạnh hơn.

Trade-off của chiến lược này là độ phức tạp hệ thống tăng lên. Hệ thống phải có bước phân loại request đủ tốt để tránh việc route sai. Nếu một câu hỏi khó bị đẩy nhầm sang mô hình yếu hơn, chất lượng trả lời có thể giảm hoặc câu trả lời thiếu chính xác. Ngoài ra, nhóm triển khai cũng phải xây logic đánh giá thế nào là câu đơn giản, câu nào cần escalation, và khi nào cần fallback sang mô hình tốt hơn.

Cách áp dụng phù hợp là thiết kế một tầng phân loại nhẹ trước bước sinh câu trả lời. Ví dụ, hệ thống có thể chia thành ba luồng. Luồng thứ nhất là FAQ hoặc câu hỏi có mẫu rất rõ, có thể trả lời trực tiếp từ dữ liệu chuẩn hóa. Luồng thứ hai là câu hỏi cần RAG nhưng chỉ cần mô hình nhỏ hoặc trung bình để diễn đạt lại từ tài liệu. Luồng thứ ba là câu hỏi phức tạp, đa ý, cần so sánh quy định hoặc cần độ an toàn cao, khi đó mới dùng mô hình mạnh hơn. Với chatbot tuyển sinh và học vụ, model routing là chiến lược rất thực dụng vì phân bố câu hỏi thường lệch mạnh về phía các câu lặp lại và dễ phân loại.

### 2.2. Semantic caching

Semantic caching là chiến lược lưu lại kết quả cho các câu hỏi đã từng được xử lý và tái sử dụng câu trả lời hoặc kết quả retrieval khi các câu hỏi mới có ý nghĩa tương đương. Đây là một tối ưu đặc biệt hiệu quả với chatbot tuyển sinh vì rất nhiều người dùng hỏi cùng một nội dung nhưng diễn đạt khác nhau.

Phần chi phí tiết kiệm được gồm chi phí inference, một phần chi phí retrieval và cả độ trễ phản hồi. Khi một câu hỏi gần giống với câu đã có trong cache, hệ thống có thể dùng lại câu trả lời đã được kiểm chứng hoặc ít nhất dùng lại tập tài liệu ngữ cảnh đã truy xuất trước đó. Điều này giúp giảm số lần gọi mô hình, giảm token input và tăng tốc độ phản hồi trong giờ cao điểm. Đây là lợi ích rất lớn vì mùa tuyển sinh thường có các cụm câu hỏi lặp đi lặp lại như “khi nào nhập học”, “hồ sơ gồm những gì”, “nộp online hay trực tiếp”, “đăng ký học phần ở đâu”, “xin giấy xác nhận như thế nào”.

Trade-off của semantic caching là rủi ro trả lời bằng thông tin cũ hoặc không còn phù hợp theo thời điểm. Trong bài toán giáo dục, dữ liệu thay đổi theo từng đợt tuyển sinh, từng khóa và từng học kỳ. Nếu cache không có cơ chế hết hạn hoặc gắn phiên bản tài liệu, hệ thống có thể trả về thông tin lỗi thời. Ngoài ra, xác định hai câu hỏi có “đủ giống nhau” hay không cũng không đơn giản. Nếu ngưỡng match đặt quá thấp, cache hit ít và không tiết kiệm được bao nhiêu. Nếu ngưỡng quá cao, hệ thống có thể dùng nhầm câu trả lời cho một trường hợp khác biệt nhỏ nhưng quan trọng.

Cách áp dụng hợp lý là chỉ cache các nhóm câu hỏi ổn định, ít thay đổi và có nguồn trả lời rõ ràng, đồng thời gắn cache với phiên bản dữ liệu hoặc thời hạn hiệu lực. Có thể triển khai theo hai tầng. Tầng thứ nhất là exact cache cho các câu hỏi trùng lặp gần như hoàn toàn. Tầng thứ hai là semantic cache dựa trên embedding để bắt các biến thể diễn đạt. Với những chủ đề nhạy cảm về thời gian hoặc chính sách, hệ thống nên gắn TTL ngắn hoặc buộc revalidate theo phiên bản tài liệu mới nhất. Đây là chiến lược rất nên ưu tiên vì vừa giảm cost, vừa cải thiện trải nghiệm phản hồi.

### 2.3. Prompt compression và kiểm soát ngữ cảnh RAG

Prompt compression ở đây không chỉ là rút ngắn câu lệnh hệ thống, mà quan trọng hơn là nén và kiểm soát độ dài của ngữ cảnh được đưa vào mô hình. Trong hệ thống RAG, chi phí thường tăng mạnh khi pipeline truy xuất quá nhiều đoạn tài liệu, đưa cả những phần ít liên quan vào prompt hoặc giữ lịch sử hội thoại dài không cần thiết.

Phần chi phí tiết kiệm lớn nhất là token input, và gián tiếp là latency. Nếu giảm được số lượng đoạn ngữ cảnh từ mỗi request mà vẫn giữ đủ bằng chứng trả lời, chi phí trên mỗi lượt hỏi sẽ giảm rất rõ rệt. Với bài toán chatbot tuyển sinh - học vụ, nhiều câu hỏi thực chất chỉ cần 1 đến 3 đoạn văn bản đúng nguồn là đủ để trả lời. Tuy nhiên nếu hệ thống lấy quá nhiều top-k document, thêm lịch sử hội thoại dài và giữ prompt hướng dẫn quá nặng, mỗi request sẽ trở nên đắt hơn mức cần thiết.

Trade-off của chiến lược này là rủi ro mất thông tin quan trọng. Nếu cắt quá tay, mô hình có thể thiếu bằng chứng, dẫn đến trả lời ngắn nhưng không đủ hoặc suy diễn sai. Trong một số trường hợp, người dùng hỏi câu phức tạp có nhiều ràng buộc, việc nén ngữ cảnh quá mức có thể làm mất các điều kiện ngoại lệ nằm sâu trong văn bản. Do đó, prompt compression không nên làm theo kiểu cắt ngắn đồng loạt, mà cần dựa trên mức liên quan và loại câu hỏi.

Cách áp dụng phù hợp là kết hợp nhiều kỹ thuật nhỏ. Trước hết, tối ưu retrieval để chỉ lấy ít đoạn nhưng chất lượng cao hơn, thay vì lấy nhiều đoạn rồi để mô hình tự chọn. Tiếp theo, loại bỏ phần header, footer, điều khoản lặp lại và nội dung hành chính không liên quan khi xây dựng chunk. Ngoài ra, có thể thêm một bước rút gọn ngữ cảnh bằng model nhỏ hoặc rule-based summarization trước khi chuyển sang model chính. Với lịch sử hội thoại, chỉ giữ lại các lượt gần nhất hoặc phần nào thật sự liên quan đến câu hỏi hiện tại. Đây là chiến lược mang lại hiệu quả đều đặn cho gần như mọi request, nên rất có giá trị về mặt tối ưu chi phí dài hạn.

## 3. Chốt chiến lược nào làm ngay, nào để sau

Chiến lược nên làm ngay là semantic caching và prompt compression kết hợp kiểm soát ngữ cảnh RAG. Lý do là hai chiến lược này có tác động nhanh đến chi phí thực tế, ít phụ thuộc vào việc thay đổi toàn bộ kiến trúc và đặc biệt phù hợp với đặc điểm truy vấn lặp lại của bài toán tuyển sinh - học vụ. Semantic caching giúp giảm số lần gọi mô hình trong mùa cao điểm, còn prompt compression giúp hạ chi phí token gần như trên mọi request. Cả hai đều tương đối dễ đo lường hiệu quả bằng các chỉ số như cache hit rate, token trung bình mỗi request, latency trung bình và chi phí trên mỗi phiên làm việc.

Model routing cũng rất đáng làm, nhưng phù hợp để triển khai ngay sau khi nhóm đã có dữ liệu vận hành ban đầu và hiểu rõ phân bố truy vấn thực tế. Nếu làm quá sớm, hệ thống có thể route chưa chuẩn do chưa đủ dữ liệu để xác định câu nào thật sự đơn giản, câu nào cần mô hình mạnh hơn. Vì vậy, model routing nên được xem là bước tối ưu giai đoạn hai: làm sau khi đã có log truy vấn, nhóm câu hỏi phổ biến và benchmark chất lượng giữa các luồng xử lý khác nhau.

Tóm lại, thứ tự ưu tiên hợp lý là làm ngay semantic caching, làm ngay prompt compression và tối ưu ngữ cảnh RAG, sau đó mới triển khai model routing ở mức hoàn chỉnh. Cách tiếp cận này cân bằng tốt giữa hiệu quả tiết kiệm chi phí, độ an toàn triển khai và khả năng nâng cấp dần theo quy mô người dùng thực tế.
