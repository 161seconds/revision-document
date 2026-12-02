# Vận hành RAG trong production

Ví dụ xuyên suốt dùng chính sách đổi trả của hai cửa hàng. Cửa hàng A cập nhật thời hạn từ 7 lên 14 ngày, còn cửa hàng B áp dụng 30 ngày. Trợ lý cần đọc chính sách đang có hiệu lực của đúng cửa hàng và dẫn tới đoạn nguồn.

## Cập nhật chỉ mục theo phiên bản

1. Gắn mã tài liệu ổn định và phiên bản mới khi nguồn thay đổi. Với mỗi đoạn, lưu vị trí có thể mở lại như số trang, tiêu đề mục hoặc mã đoạn.
2. Tạo các đoạn và embedding cho phiên bản mới. Dùng khóa gồm cửa hàng, tài liệu, phiên bản và số đoạn để chạy lại cùng một công việc lập chỉ mục.
3. Chuyển phiên bản đang phục vụ sau khi dữ liệu mới đã sẵn sàng truy xuất. Lọc truy vấn theo phiên bản đang có hiệu lực.
4. Khi gỡ tài liệu hoặc thu hồi quyền, cập nhật phạm vi truy xuất và làm mất hiệu lực kết quả đã lưu liên quan.

## Truy xuất, kiểm tra quyền và trích dẫn

- Backend lấy cửa hàng và quyền tài liệu từ phiên đăng nhập. Áp dụng bộ lọc quyền trong bước truy xuất trước khi đưa đoạn văn vào ngữ cảnh của LLM.
- Coi nội dung truy xuất là dữ liệu tham khảo. Giữ chỉ dẫn của ứng dụng ở phần riêng và kiểm tra quyền mở nguồn trước khi trả liên kết trích dẫn.
- Gắn trích dẫn với mã đoạn và phiên bản cụ thể. Kiểm tra từng thông tin chính có được đoạn trích hỗ trợ. Khi thiếu bằng chứng, thông báo thiếu nguồn hoặc hỏi lại để làm rõ.
- Nếu dùng cache, tách theo phạm vi quyền và phiên bản tài liệu. Kiểm tra quyền hiện hành trước khi dùng kết quả cache.

## Kiểm tra trước mỗi lần thay model hoặc chỉ mục

| Tình huống | Kết quả cần kiểm tra |
| --- | --- |
| Khách cửa hàng A hỏi thời hạn | Trả 14 ngày, trích chính sách đang có hiệu lực của A. |
| Nguồn cửa hàng B có độ tương đồng cao | Kết quả truy xuất của khách A chỉ chứa tài liệu khách được phép đọc. |
| Tài liệu đã bị gỡ hoặc người dùng mất quyền | Đoạn tương ứng bị loại trước khi tạo câu trả lời, kể cả khi đã có kết quả cache. |
| Hỏi về khoản phí chưa có trong chính sách | Phản hồi thiếu nguồn. |
| Tìm thấy tài liệu đúng nhưng câu trả lời trích nhầm đoạn | Bài kiểm tra độ bám nguồn phát hiện câu trả lời sai. |

Theo dõi **Recall@k** để đo tỷ lệ đoạn liên quan xuất hiện trong `k` kết quả đầu trên bộ câu hỏi có nhãn. Đo riêng tỷ lệ câu trả lời được nguồn hỗ trợ. Ghi độ trễ p95 theo bước truy xuất, xếp hạng lại và sinh câu trả lời để xác định điểm chậm.

## Nguồn

- Thước đo liên quan và độ bám nguồn. [Đánh giá RAG](05-rag-evaluation.md)
- Phân quyền và rủi ro của kho embedding dùng chung. [OWASP LLM08](https://genai.owasp.org/llmrisk/llm082025-vector-and-embedding-weaknesses/)
