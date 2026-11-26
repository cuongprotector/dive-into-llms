# Steganography (giấu tin) trong văn bản với LLM

Dự án này hiện thực steganography văn bản dựa trên mô hình ngôn ngữ lớn (LLM), dùng mô hình GPT-2 để giấu thông tin trong văn bản được sinh ra. Dự án gồm hai phương pháp mã hóa: mã hóa Huffman (Huffman Coding) và mã hóa độ dài cố định (Fixed Length Coding, FLC).

## Tính năng nổi bật

- Hiện thực steganography trong quá trình sinh văn bản của GPT-2
- Hỗ trợ hai phương pháp mã hóa：
  - Mã hóa Huffman (Huffman Coding)
  - Mã hóa độ dài cố định (Fixed Length Coding, FLC)
- Đồng thời sinh văn bản có giấu tin (stego text) và văn bản thông thường để so sánh

## Yêu cầu môi trường

- Python 3.8+
- PyTorch
- Transformers
- CUDA (tùy chọn, dùng để tăng tốc bằng GPU)

## Các bước cài đặt

Cài đặt các package phụ thuộc：

```bash
pip install torch # Nếu dùng GPU, lưu ý chỉ định phiên bản GPU của torch
pip install transformers
pip install jupyter
```

## Cách sử dụng

1. Mở Jupyter notebook：
```bash
jupyter notebook llm_stega.ipynb
```

2. notebook gồm ba phần chính：
   - Hiện thực mã hóa Huffman
   - Hiện thực mã hóa độ dài cố định (FLC)
   - Sinh văn bản và steganography

3. Sinh văn bản giấu tin：
   - Chọn phương pháp mã hóa (mã hóa Huffman hoặc FLC)
   - Thiết lập tham số (giá trị k của mã hóa)
   - Chạy hàm chính với prompt tùy chỉnh

Code ví dụ：
```python
# Khởi tạo bộ xử lý steganography
k = 2
handle = Huffman(k=2**k, bits=bits)
# Hoặc dùng FLC
# handle = FLC(k=k, bits=bits)

# Sinh văn bản có giấu tin
prompt = "Hello，I'm"
stega_output, normal_output = generate_text_with_steganography(
    model, tokenizer, prompt, handle
)
```

## File đầu ra

Chương trình sẽ sinh ra hai file văn bản：
- `outputs-gpt2-stega.txt`：văn bản có giấu tin
- `outputs-gpt2-normal.txt`：văn bản được sinh bình thường nguyên bản khi không có ràng buộc steganography

## Lưu ý

- Mô hình GPT-2 sẽ được tải tự động ở lần chạy đầu tiên; ở Trung Quốc cũng có thể tải trước mô hình GPT-2 qua mirror https://hf-mirror.com , hoặc dùng các LLM khác.
- Đảm bảo đủ dung lượng đĩa (mô hình khoảng 500MB)
- Nên dùng GPU hỗ trợ CUDA để có hiệu năng tốt hơn
- Độ dài thông tin cần giấu sẽ ảnh hưởng đến độ dài của văn bản được sinh

## Nguyên lý hoạt động

1. Quá trình giấu tin：
   - Chuyển thông tin bí mật thành chuỗi nhị phân
   - Dùng mô hình GPT-2 để sinh văn bản
   - Nhúng các bit thông tin vào văn bản được sinh thông qua phương pháp mã hóa

2. Quá trình giải mã：
   - Dùng cùng mô hình GPT-2 và cùng ngữ cảnh
   - Trích xuất các bit thông tin ẩn từ văn bản thông qua phương pháp giải mã
   - Chuyển chuỗi nhị phân trở lại thông tin gốc
