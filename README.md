# 📄 PDF RAG Assistant

Ứng dụng chatbot thông minh cho phép bạn đặt câu hỏi và nhận câu trả lời dựa trên nội dung từ tài liệu PDF, sử dụng kỹ thuật **Retrieval-Augmented Generation (RAG)**.

---

## 🚀 Tính năng

- **Upload PDF**: Tải lên và xử lý tài liệu PDF bất kỳ
- **Semantic Chunking**: Chia tài liệu thành các đoạn có ý nghĩa dựa trên ngữ nghĩa
- **Vector Search**: Tìm kiếm ngữ nghĩa với ChromaDB
- **Chat Interface**: Giao diện chat thân thiện, hỗ trợ tiếng Việt
- **Lịch sử hội thoại**: Lưu và hiển thị toàn bộ lịch sử chat trong phiên làm việc

---

## 🏗️ Kiến trúc hệ thống

```
PDF Upload
    │
    ▼
PyPDFLoader (Đọc PDF)
    │
    ▼
SemanticChunker (Chia đoạn theo ngữ nghĩa)
    │
    ▼
HuggingFace Embeddings (bkai vietnamese-bi-encoder)
    │
    ▼
ChromaDB (Vector Store)
    │
    ▼
Retriever ──► RAG Chain ──► Vicuna-7B LLM ──► Câu trả lời
                  ▲
                  │
            Câu hỏi người dùng
```

---

## 🛠️ Công nghệ sử dụng

| Thành phần | Công nghệ |
|---|---|
| Framework UI | [Streamlit](https://streamlit.io/) |
| LLM | [Vicuna-7B v1.5](https://huggingface.co/lmsys/vicuna-7b-v1.5) |
| Embedding Model | [bkai vietnamese-bi-encoder](https://huggingface.co/bkai-foundation-models/vietnamese-bi-encoder) |
| Vector Database | [ChromaDB](https://www.trychroma.com/) |
| RAG Framework | [LangChain](https://www.langchain.com/) |
| PDF Loader | LangChain PyPDFLoader |
| Text Splitter | SemanticChunker |

---

## ⚙️ Cài đặt

### Yêu cầu hệ thống

- Python 3.9+
- CUDA-compatible GPU (khuyến nghị, tối thiểu 16GB VRAM cho Vicuna-7B)
- RAM: tối thiểu 16GB

### 1. Clone repository

```bash
git clone <repository-url>
cd pdf-rag-assistant
```

### 2. Tạo môi trường ảo

```bash
python -m venv venv

# Windows
venv\Scripts\activate

# Linux/macOS
source venv/bin/activate
```

### 3. Cài đặt dependencies

```bash
pip install -r requirements.txt
```

### 4. Chạy ứng dụng

```bash
streamlit run app.py
```

Ứng dụng sẽ tự động mở tại `http://localhost:8501`

---

## 📦 Requirements

Tạo file `requirements.txt` với nội dung sau:

```
streamlit
torch
langchain
langchain-community
langchain-huggingface
langchain-experimental
langchain-chroma
transformers
sentence-transformers
pypdf
chromadb
```

---

## 📖 Hướng dẫn sử dụng

1. **Khởi động ứng dụng** — Chờ hệ thống tải các AI models (lần đầu có thể mất vài phút)
2. **Upload PDF** — Chọn file PDF từ sidebar và nhấn **"Xử lý PDF"**
3. **Đặt câu hỏi** — Nhập câu hỏi liên quan đến nội dung tài liệu trong ô chat
4. **Xem câu trả lời** — AI sẽ tìm kiếm và trả lời dựa trên nội dung PDF
5. **Xóa lịch sử** — Nhấn **"Xóa lịch sử chat"** để bắt đầu cuộc hội thoại mới

---

## 📂 Cấu trúc dự án

```
pdf-rag-assistant/
├── app.py              # File chính của ứng dụng Streamlit
├── requirements.txt    # Danh sách thư viện cần cài đặt
├── README.md           # Tài liệu hướng dẫn
└── logo.png            # Logo ứng dụng (tùy chọn)
```

---

## ⚠️ Lưu ý

- **Lần chạy đầu tiên** sẽ tự động tải model Vicuna-7B (~14GB) và embedding model về máy. Cần kết nối internet ổn định.
- Ứng dụng hiện **không sử dụng BitsAndBytes quantization** để đảm bảo tương thích với Windows. Nếu bộ nhớ GPU hạn chế, có thể bật lại tùy chọn này.
- Mỗi lần upload PDF mới, **lịch sử chat sẽ được reset** tự động.
- Vector database được lưu **trong bộ nhớ** (in-memory), sẽ mất khi tắt ứng dụng.

---

## 🔧 Tùy chỉnh

### Thay đổi LLM

Chỉnh sửa biến `MODEL_NAME` trong hàm `load_llm()`:

```python
MODEL_NAME = "lmsys/vicuna-7b-v1.5"  # Thay bằng model khác
```

### Thay đổi Embedding Model

Chỉnh sửa trong hàm `load_embeddings()`:

```python
return HuggingFaceEmbeddings(model_name="bkai-foundation-models/vietnamese-bi-encoder")
```

### Điều chỉnh Semantic Chunking

```python
semantic_splitter = SemanticChunker(
    embeddings=st.session_state.embeddings,
    buffer_size=1,                          # Số câu xung quanh để xét ngữ cảnh
    breakpoint_threshold_type="percentile", # Kiểu ngưỡng phân đoạn
    breakpoint_threshold_amount=95          # Ngưỡng phần trăm (càng cao → đoạn càng dài)
)
```

---

## 📄 License

MIT License — Tự do sử dụng và phát triển.