# Fine-tuning và triển khai mô hình ngôn ngữ pre-trained

> Dẫn nhập: Phần này giới thiệu việc fine-tuning mô hình pre-trained.
Muốn nâng cao hiệu năng của mô hình pre-trained trên một tác vụ cụ thể? Hãy chọn một mô hình pre-trained phù hợp, fine-tune trên tác vụ đó, rồi triển khai mô hình đã fine-tune thành một Demo dễ sử dụng!
## Mục tiêu của hướng dẫn này：
1. Làm quen với bộ công cụ Transformers
2. Nắm vững fine-tuning và inference (suy luận) mô hình pre-trained (phiên bản tách rời có thể tùy biến & phiên bản tích hợp mặc định)
3. Nắm vững cách triển khai Demo bằng Gradio Spaces
4. Hiểu cách lựa chọn và các kịch bản ứng dụng của các loại mô hình pre-trained khác nhau
## Nội dung của hướng dẫn này：
### 1. Chuẩn bị：
#### 1.1 Tìm hiểu bộ công cụ：Transformers
https://github.com/huggingface/transformers

> 🤗 Transformers cung cấp các API và công cụ giúp dễ dàng tải về và huấn luyện các mô hình pre-trained tiên tiến. Sử dụng mô hình pre-trained giúp giảm chi phí tính toán và lượng phát thải carbon, đồng thời tiết kiệm thời gian và tài nguyên cần thiết để huấn luyện từ đầu. Các mô hình này hỗ trợ những tác vụ phổ biến trên nhiều modality khác nhau, chẳng hạn：
📝 Xử lý ngôn ngữ tự nhiên：phân loại văn bản, nhận dạng thực thể có tên (NER), hỏi đáp, language modeling, tóm tắt, dịch máy, trắc nghiệm (multiple choice) và sinh văn bản.
🖼️ Thị giác máy tính：phân loại ảnh, phát hiện đối tượng (object detection) và phân đoạn ngữ nghĩa (semantic segmentation).
🗣️ Âm thanh：nhận dạng giọng nói tự động và phân loại âm thanh.
🐙 Đa phương thức：hỏi đáp trên bảng, nhận dạng ký tự quang học (OCR), trích xuất thông tin từ tài liệu quét, phân loại video và hỏi đáp trực quan (visual question answering).

Tài liệu tiếng Trung chi tiết：https://huggingface.co/docs/transformers/main/zh/index

![huggingface](./assets/huggingface.PNG)

#### 1.2 Cài đặt môi trường：lấy phân loại văn bản (ví dụ: phát hiện tin giả) làm ví dụ
1. Vào kho ví dụ về phân loại văn bản, tham khảo readme để nắm các tham số chính, rồi tải requirements.txt và run_classification.py

https://github.com/huggingface/transformers/tree/main/examples/pytorch/text-classification

2. Cài đặt môi trường：
- 1. Tạo môi trường mới bằng conda：conda create -n llm python=3.9
- 2. Vào môi trường ảo：conda activate llm
- 3. pip install transformers
- 4. Xóa torch được tự động cài trong requirements.txt, rồi chạy pip install -r requirements.txt

> Nếu tốc độ tải chậm, có thể dùng mirror trong nước (Trung Quốc)：pip [Packages] -i https://pypi.tuna.tsinghua.edu.cn/simple

> Nếu cài pytorch bằng mirror trong nước, hệ thống sẽ tự chọn phiên bản CPU của pytorch và không thể chạy GPU, vì vậy——

- 5. conda install pytorch

> Nếu tốc độ tải chậm, có thể cấu hình conda mirror theo bài blog này：https://blog.csdn.net/weixin_42797483/article/details/132048218

3. Chuẩn bị dữ liệu：Chúng ta lấy bộ dữ liệu tweet giả trên Kaggle làm ví dụ：https://www.kaggle.com/c/nlp-getting-started/data

#### 1.3 Gói project đã xử lý sẵn (code demo và dữ liệu)
（1）Phiên bản tách rời có thể tùy biến (các module chính được tách rời để dễ hiểu, có thể tùy chỉnh việc nạp dữ liệu, kiến trúc mô hình, metric đánh giá, v.v.)

[Link tải TextClassificationCustom](https://pan.quark.cn/s/00dae5c2b128)

（2）Phiên bản tích hợp mặc định (code phong phú và phức tạp hơn, thường gọi trực tiếp thông qua hyperparameter, có rào cản phát triển nhất định)

[Link tải TextClassification](https://pan.quark.cn/s/9d0510f1c98d)


### 2. Phát triển tùy biến dựa trên phiên bản tách rời (sản phẩm khả dụng tối thiểu - MVP)
Gồm ba file chính：main.py là chương trình chính, utils_data.py là file nạp và xử lý dữ liệu, modeling_bert.py là file kiến trúc mô hình

![project structure](./assets/0.png)

#### 2.1 Hiểu các module chính
1. Nạp và xử lý dữ liệu (utils_data.py)
![utils_data.py](./assets/1.png)

2. Nạp mô hình (modeling_bert.py)

![modeling_bert_1.py](./assets/2.png)

![modeling_bert_2.py](./assets/3.png)


3. Huấn luyện/kiểm định/dự đoán (main.py)

![main.py](./assets/4.png)

#### 2.2 Chạy trọn quy trình huấn luyện/kiểm định/dự đoán
```shell
python main.py
```

### 3. Fine-tuning dựa trên phiên bản tích hợp (Optional, dựa trên run_classification.py)

#### 3.1 Hiểu các module chính：
1. Nạp dữ liệu (định dạng csv hoặc json)
![load data](./assets/5.png)

2. Xử lý dữ liệu
![process data](./assets/6.png)

3. Nạp mô hình
![load model](./assets/7.png)

4. Huấn luyện/kiểm định/dự đoán
![train dev predict](./assets/8.png)

#### 3.2 Huấn luyện mô hình
Vừa kiểm định trên tập dev, vừa dự đoán trên tập test, thực thi script sau：

```shell
python run_classification.py \
    --model_name_or_path  bert-base-uncased \
    --train_file data/train.csv \
    --validation_file data/val.csv \
    --test_file data/test.csv \
    --shuffle_train_dataset \
    --metric_name accuracy \
    --text_column_name "text" \
    --text_column_delimiter "\n" \
    --label_column_name "target" \
    --do_train \
    --do_eval \
    --do_predict \
    --max_seq_length 512 \
    --per_device_train_batch_size 32 \
    --learning_rate 2e-5 \
    --num_train_epochs 1 \
    --output_dir experiments/
```

Nếu gặp lỗi hoặc bị treo, thường là do vấn đề mạng：

1. <u>Khi tải mô hình báo "Network is unreachable", hãy tải mô hình về máy thủ công：https://huggingface.co/google-bert/bert-base-uncased</u>
2. <u>Nếu sau khi nạp xong dữ liệu mà bị treo, nhấn CTRL+C để dừng và thấy treo ở "connection", thì nguyên nhân là kết nối mạng thất bại khi package evaluate nạp metric đánh giá.</u>

![bug](./assets/9.png)

Lúc này, có thể vào GitHub của evaluate để tải toàn bộ package：https://github.com/huggingface/evaluate/tree/main, rồi trong hyperparameter đổi đường dẫn --metric_name thành đường dẫn metric cục bộ, tức là：

```shell
python run_classification.py \
    --model_name_or_path  bert-base-uncased \
    --train_file data/train.csv \
    --validation_file data/val.csv \
    --test_file data/test.csv \
    --shuffle_train_dataset \
    --metric_name evaluate/metrics/accuracy/accuracy.py \
    --text_column_name "text" \
    --text_column_delimiter "\n" \
    --label_column_name "target" \
    --do_train \
    --do_eval \
    --do_predict \
    --max_seq_length 512 \
    --per_device_train_batch_size 32 \
    --learning_rate 2e-5 \
    --num_train_epochs 1 \
    --output_dir experiments/
```

![reference result](./assets/10.png)


### 4. Triển khai mô hình：sau khi huấn luyện xong, chúng ta có thể dựng demo online trên Gradio Spaces
#### 4.1 Hướng dẫn Gradio Spaces
https://huggingface.co/docs/hub/en/spaces-sdks-gradio
#### 4.2 Tạo spaces
1. https://huggingface.co/new-space?sdk=gradio
2. Note：Nếu không truy cập được, hãy thử dùng công cụ vượt tường lửa (VPN)

![Gradio Spaces](./assets/gradio.png)

#### 4.3 Code inference chính
Xem chi tiết trong app.py của gói project

![app.py](./assets/11.png)

#### 4.4 Tải app.py, file cấu hình môi trường và mô hình lên Gradio Spaces
1. File cấu hình (requirements.txt)
```
transformers==4.30.2
torch==2.0.0
```

2. Tổng quan các file

![file overview](./assets/12.png)


3. Kết quả Demo
Ví dụ triển khai thành công để tham khảo：https://huggingface.co/spaces/cooelf/text-classification
Trong đó, ở mục "Files" góc trên bên phải có thể xem source code.

![Files](./assets/13.png)


4. Easter egg：Trên nền tảng Spaces có thể xem các Demo hot theo tuần, đồng thời có thể tìm kiếm các LLM và Demo mà bạn quan tâm để thử
![Spaces](./assets/14.png)


### 5. Bài tập nâng cao
1. Thử các tác vụ phân loại/hồi quy khác, ví dụ phân loại cảm xúc, phân loại tin tức, phân loại lỗ hổng bảo mật, v.v.
2. Thử các loại mô hình khác, ví dụ T5, ELECTRA, v.v.
### 6. Một số mô hình thường dùng khác
1. Mô hình hỏi đáp：https://github.com/huggingface/transformers/tree/main/examples/pytorch/question-answering
2. Tóm tắt văn bản：https://github.com/huggingface/transformers/tree/main/examples/pytorch/summarization
3. Gọi Llama2 để inference：https://huggingface.co/docs/transformers/en/model_doc/llama2
4. Fine-tuning nhẹ (lightweight) Llama2 (LoRA)：  https://github.com/peremartra/Large-Language-Model-Notebooks-Course/blob/main/5-Fine%20Tuning/LoRA_Tuning_PEFT.ipynb


### 7. Đọc mở rộng
1. Một [bài tổng quan (survey)](https://mp.weixin.qq.com/s?__biz=Mzk0MTYzMzMxMA==&mid=2247484539&idx=1&sn=6ee42baab4ad792e74ac6a89d7dd87d9&chksm=c2ce3e0af5b9b71c578cb6836e09cce5f60b4a1cfffadc1c4c98211fc0af621bfaaaa8fe0aff&mpshare=1&scene=24&srcid=0331FO6iqVqs5Vx3iHrtqouQ&sharer_shareinfo=45c3fb78d9cfb9627908da44dd7f5559&sharer_shareinfo_first=45c3fb78d9cfb9627908da44dd7f5559&key=a2847c972f830c4143e00e0430f657d8ab5acae4ad24ca628213273021453a3a9e17984627e2ab8506d1dcf6e1fabd9ec3123a5f71d2a65295ad6f6f56da2224d4a6e3228237c237447bbf48a6eff1f53e1971503f26c3fb5b9d99d27eca7266529a5f86d75bada7ec10bf314687bfcbf9fa3b09b8e36e73f6d6a154a5ce5ff0&ascene=14&uin=NzE3NzkyOTQx&devicetype=iMac20%2C1+OSX+OSX+14.2.1+build(23C71) dài 43 trang phân tích toàn diện và chuyên sâu về các mô hình ngôn ngữ lớn (LLMs) (do tác giả Word2Vec thực hiện)
   
    Tên bài báo：Large Language Models: A Survey

    Link bài báo：https://arxiv.org/pdf/2402.06196.pdf

2. [Đọc kỹ bài báo GPT, GPT-2, GPT-3 【Đọc kỹ bài báo】](https://www.bilibili.com/video/BV1AF411b7xQ?t=0.0)

3. [Đọc kỹ bài báo InstructGPT 【Đọc kỹ bài báo·48】](https://www.bilibili.com/video/BV1hd4y187CR?t=0.4)
