# Suy luận toán học với LLM
Dự án này hiện thực code giúp mô hình ngôn ngữ quy mô lớn (LLM) học suy luận toán học. Kỹ thuật chính là dùng Supervised Finetuning (SFT) để mô hình học các câu trả lời do DeepSeek-R1 sinh ra, qua đó học các kỹ năng suy luận toán học phức tạp (như reflection - tự phản tư, kiểm tra lại kết quả, v.v.).
Thí nghiệm này dựa trên bộ dữ liệu [DeepMath-103K](https://huggingface.co/datasets/zwhe99/DeepMath-103K) và mô hình [Qwen/Qwen2.5-Math-1.5B](https://huggingface.co/Qwen/Qwen2.5-Math-1.5B), dẫn dắt người đọc bước đầu thử nghiệm toàn bộ quy trình data distillation (chưng cất dữ liệu) trên các tác vụ toán học.

## Mục đích thí nghiệm
- Tìm hiểu việc làm sạch và tiền xử lý các bộ dữ liệu liên quan đến toán học
- Tìm hiểu các phương pháp cơ bản để fine-tuning LLM
- Tìm hiểu các phương pháp cơ bản để dùng LLM thực hiện inference
- Tìm hiểu các phương pháp cơ bản để đánh giá năng lực toán học của mô hình

## Yêu cầu môi trường

- Python 3.8+
- PyTorch
- Transformers
- Datasets
- vllm
- GPU có ít nhất 40GB VRAM

## Tài liệu thí nghiệm

1. Mở Jupyter notebook：
```bash
jupyter notebook sft_math.ipynb
```

2. notebook gồm một số phần chính：
   - Tải và tiền xử lý bộ dữ liệu
   - Nạp mô hình, huấn luyện
   - Sinh (generate) và đánh giá mô hình

3. Vui lòng tham khảo notebook để biết thao tác và giải thích cụ thể.

## File đầu ra

Quá trình huấn luyện sẽ tạo ra các file checkpoint; sau khi sinh xong sẽ lưu kết quả sinh.

## Lưu ý

- Mô hình và dữ liệu cần được tải từ huggingface; ở Trung Quốc có thể tải qua mirror https://hf-mirror.com .
- Đảm bảo đủ dung lượng đĩa để lưu file mô hình gốc, file dữ liệu và checkpoint sau huấn luyện (hãy dự trữ ít nhất 50GB dung lượng)
- Cần dùng GPU có ít nhất 40GB VRAM
