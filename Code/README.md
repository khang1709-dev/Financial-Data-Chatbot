# Financial RAG Chatbot (Vietnamese Market)

![Python](https://img.shields.io/badge/python-3.8+-blue.svg)
![LangChain](https://img.shields.io/badge/LangChain-⚡-green.svg)
![ChromaDB](https://img.shields.io/badge/ChromaDB-Vector_Store-orange.svg)
![Groq](https://img.shields.io/badge/Groq-Llama_3.3_70B-red.svg)

## Giới thiệu
Đây là dự án Chatbot AI chuyên biệt trong lĩnh vực Tài chính, được xây dựng dựa trên kiến trúc **Retrieval-Augmented Generation (RAG)**. 
Hệ thống có khả năng tự động đọc hiểu, trích xuất và phân tích số liệu từ các Báo cáo tài chính (Bảng Cân đối kế toán, Báo cáo Kết quả kinh doanh, Báo cáo Lưu chuyển tiền tệ) của hàng trăm công ty trên thị trường chứng khoán Việt Nam.

## Tính năng nổi bật
* **Semantic Data Chunking:** Logic chia nhỏ dữ liệu thông minh, tự động lồng ghép ngữ cảnh (tên công ty, năm) vào từng chunk để không làm mất thông tin khi vector hóa.
* **State-of-the-Art Embedding:** Sử dụng mô hình `BAAI/bge-m3` cho khả năng nhúng  và tìm kiếm ngữ nghĩa vượt trội, đặc biệt là với tiếng Việt.
* **High-Performance LLM:** Sử dụng `Llama-3.3-70B-versatile` thông qua Groq API, mang lại tốc độ phản hồi cực nhanh (fast inference) và khả năng tính toán số học, so sánh chỉ số tài chính xuất sắc.
* **Hệ thống đánh giá (Evaluation):** Tích hợp công cụ tự động đánh giá (AI-as-a-Judge) theo các tiêu chí: *Correctness, Faithfulness, Relevancy* dựa trên tập Ground Truth.

## Công nghệ sử dụng
* **Framework:** LangChain
* **Vector Database:** ChromaDB
* **Embedding Model:** BAAI/bge-m3 (HuggingFace)
* **LLM:** Llama-3.3-70B (Groq)
* **Data Processing:** Pandas, Openpyxl

