# Nền tảng RAG

RAG (Retrieval-Augmented Generation) truy xuất dữ liệu liên quan đến câu hỏi, rồi đưa dữ liệu đó vào ngữ cảnh để mô hình ngôn ngữ trả lời. Ví dụ, trợ lý cửa hàng tìm chính sách đổi trả và dẫn đúng mục chứa thời hạn.

## Hai luồng xử lý

```mermaid
flowchart LR
    D["Tài liệu"] --> C["Chia đoạn và tạo embedding"]
    C --> I[("Chỉ mục truy xuất")]
    Q["Câu hỏi"] --> R["Tìm đoạn liên quan"]
    I --> R
    R --> A["LLM trả lời kèm nguồn"]
```

1. **Lập chỉ mục.** Tách tài liệu theo tiêu đề hoặc mục. Lưu từng đoạn cùng mã nguồn, vị trí và phiên bản. Với tìm kiếm vector, lưu embedding của từng đoạn.
2. **Trả lời.** Tìm các đoạn liên quan bằng từ khóa, vector hoặc kết hợp cả hai. Gửi các đoạn được chọn cùng câu hỏi cho LLM. Kiểm tra câu trả lời dựa trên nguồn đã truy xuất.

| Khái niệm | Vai trò |
| --- | --- |
| Chunk | Một đoạn đủ ngữ cảnh để tìm và trích dẫn riêng. |
| Embedding | Dãy số do mô hình embedding tạo ra. Dùng cùng mô hình để biểu diễn câu hỏi và đoạn văn, rồi so khoảng cách giữa các vector. |
| Top-k | Tối đa `k` kết quả đứng đầu theo tiêu chí tìm kiếm. |
| Reranker | Chấm lại mức liên quan của từng đoạn với câu hỏi sau bước truy xuất ban đầu. |
| Grounding | Dựa nội dung trả lời trên bằng chứng cụ thể trong các đoạn nguồn. |

## Thử với ba đoạn văn

| Mã đoạn | Nội dung |
| --- | --- |
| `doi-tra#1` | Gửi yêu cầu đổi trả trong 7 ngày kể từ lúc nhận hàng. |
| `doi-tra#2` | Sản phẩm đổi trả phải còn nguyên tem. |
| `bao-hanh#1` | Bảo hành 12 tháng kể từ ngày mua. |

1. Với câu hỏi “Tôi có bao lâu để yêu cầu đổi trả?”, chọn `doi-tra#1` làm đoạn nguồn.
2. Trả lời “Bạn có 7 ngày kể từ lúc nhận hàng để gửi yêu cầu đổi trả [doi-tra#1].”
3. Với câu hỏi “Ai trả phí vận chuyển khi đổi trả?”, ba đoạn trên thiếu thông tin về phí. Phản hồi “Chưa tìm thấy thông tin phí vận chuyển trong tài liệu hiện có.”

## Đọc tiếp

Dựng luồng lập chỉ mục và hỏi đáp trên máy local. [Pipeline RAG cơ bản](01-basic-rag-workflow.md)

## Nguồn

- Bài báo giới thiệu RAG. [Lewis và cộng sự, 2020](https://arxiv.org/abs/2005.11401)
- Các giai đoạn của một ứng dụng RAG. [LlamaIndex](https://developers.llamaindex.ai/python/framework/understanding/rag/)
