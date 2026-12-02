# Lab RAG với PostgreSQL và pgvector

Truy xuất hai đoạn liên quan nhất đến câu hỏi đổi trả, trong phạm vi một cửa hàng. Lab dùng vector giả lập ba chiều để chạy bằng SQL với Docker.

## 1. Khởi động PostgreSQL

```powershell
docker run -d --rm --name rag-pgvector-lab -e POSTGRES_PASSWORD=rag-local -e POSTGRES_DB=rag_lab pgvector/pgvector:0.8.2-pg16
docker exec rag-pgvector-lab pg_isready -h 127.0.0.1 -U postgres -d rag_lab
```

Chạy lại `pg_isready` nếu PostgreSQL còn khởi động. Khi thấy `accepting connections`, mở psql.

```powershell
docker exec -it rag-pgvector-lab psql -U postgres -d rag_lab
```

## 2. Lưu và truy xuất đoạn văn

Chạy các câu SQL trong cùng phiên psql. Mỗi hàng chứa nội dung, định danh đoạn và embedding. Khóa chính nhận diện từng đoạn trong phạm vi cửa hàng và tài liệu.

```sql
CREATE EXTENSION IF NOT EXISTS vector;

CREATE TEMP TABLE rag_chunks (
    tenant_id text NOT NULL,
    document_id text NOT NULL,
    chunk_no integer NOT NULL CHECK (chunk_no > 0),
    content text NOT NULL,
    embedding vector(3) NOT NULL,
    PRIMARY KEY (tenant_id, document_id, chunk_no)
);

INSERT INTO rag_chunks (tenant_id, document_id, chunk_no, content, embedding)
VALUES
    ('shop-a', 'doi-tra', 1, 'Gửi yêu cầu đổi trả trong 7 ngày kể từ lúc nhận hàng.', '[1,0.1,0]'),
    ('shop-a', 'doi-tra', 2, 'Sản phẩm đổi trả phải còn nguyên tem.', '[0.9,0.2,0]'),
    ('shop-a', 'bao-hanh', 1, 'Bảo hành 12 tháng kể từ ngày mua.', '[0,0.1,1]'),
    ('shop-b', 'doi-tra', 1, 'Thời hạn đổi trả là 30 ngày.', '[1,0,0]');

SELECT tenant_id, document_id, chunk_no, content,
       embedding <=> '[1,0,0]'::vector AS distance
FROM rag_chunks
WHERE tenant_id = 'shop-a'
ORDER BY embedding <=> '[1,0,0]'::vector
LIMIT 2;
```

`<=>` tính khoảng cách cosine. Giá trị nhỏ hơn nghĩa là hai vector gần nhau hơn theo độ đo này.

| Thứ tự | Cửa hàng | Tài liệu | Đoạn |
| --- | --- | --- | --- |
| 1 | `shop-a` | `doi-tra` | 1 |
| 2 | `shop-a` | `doi-tra` | 2 |

`shop-b` có vector trùng với vector câu hỏi. Điều kiện `WHERE` giới hạn kết quả về `shop-a`. Trong ứng dụng, backend lấy cửa hàng từ phiên đăng nhập và truyền giá trị bằng tham số SQL. Dùng embedding cùng mô hình, cùng số chiều cho đoạn văn và câu hỏi.

## 3. Thử chỉ mục HNSW

```sql
CREATE INDEX rag_chunks_embedding_hnsw ON rag_chunks
USING hnsw (embedding vector_cosine_ops);
```

HNSW tìm láng giềng gần đúng. Với bốn hàng, PostgreSQL có thể chọn quét tuần tự. Trên dữ liệu lớn hơn, dùng `EXPLAIN (ANALYZE, BUFFERS)` để xem kế hoạch và so sánh kết quả với truy xuất chính xác. Khi dùng HNSW cùng bộ lọc, kiểm tra số hàng và chất lượng truy xuất trên từng phạm vi cửa hàng vì bộ lọc có thể loại bớt ứng viên sau khi quét chỉ mục.

Thoát psql bằng `\q`. Dừng container để xóa môi trường lab tạm.

```powershell
docker stop rag-pgvector-lab
```

## Nguồn

- Khoảng cách, HNSW, bộ lọc và Docker. [pgvector 0.8.2](https://github.com/pgvector/pgvector/tree/v0.8.2)
