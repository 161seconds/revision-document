# Retrieval-Augmented Generation (RAG)

## Lộ trình từ cơ bản đến nâng cao

0. **Nền tảng RAG** gồm luồng lập chỉ mục, truy xuất và trả lời kèm nguồn. [Nhập môn](00-rag-fundamentals.md)
1. **Pipeline RAG cơ bản** với LlamaIndex và Ollama. [Hướng dẫn](01-basic-rag-workflow.md) · [Notebook](../ai-engineering-hub/simple-rag-workflow/workflow.ipynb)
2. **Hỏi đáp tài liệu** với Llama 3.3, Qdrant và Streamlit. [Hướng dẫn](02-document-chat-rag.md) · [Notebook](../ai-engineering-hub/document-chat-rag/rag_demo.ipynb) · [Ứng dụng](../ai-engineering-hub/document-chat-rag/app.py)
3. **Kiến trúc RAG đa ngôn ngữ và grounding** gồm chia đoạn, truy xuất lai FAISS + BM25 và kiểm tra trích dẫn. [Chuyên đề](03-multilingual-rag-and-grounding.md) · [Mã mẫu grounding](../hackathon-rmit-2026/04-starter-code/task3_rag_grounding.py)
4. **Embedding và reranking đa ngôn ngữ** với BGE-M3 và cross-encoder. [Chuyên đề](04-multilingual-embeddings-and-reranking.md)
5. **Đánh giá RAG** bằng Ragas và TruLens để đo độ liên quan và độ bám nguồn. [Chuyên đề](05-rag-evaluation.md)
6. **Truy xuất vector trong PostgreSQL** với pgvector, lọc theo cửa hàng và chỉ mục HNSW. [Lab SQL](06-postgresql-pgvector.md)
7. **Vận hành RAG trong production** gồm phân quyền, cập nhật chỉ mục, kiểm tra trích dẫn và theo dõi chất lượng. [Hướng dẫn](07-production-rag.md)

## Nguồn

- Chuyên đề tiếng Việt từ [RMIT Hackathon 2026](../hackathon-rmit-2026/03-tech-knowledge/).
- Hướng dẫn thực hành của patchy631. [AI Engineering Hub](../ai-engineering-hub/README.md) · [Giấy phép MIT](../ai-engineering-hub/LICENSE)
