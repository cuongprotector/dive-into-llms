# Dive into LLMs：Mô hình ngôn ngữ lớn đa phương thức (Multimodal LLM)

Dẫn nhập: Phần này giới thiệu các kiến trúc phổ biến và phương pháp xây dựng mô hình ngôn ngữ lớn đa phương thức

> Sự xuất hiện của mô hình ngôn ngữ lớn cho mọi người thấy rằng trí tuệ bậc cao đã được thể hiện đầy đủ trên modality ngôn ngữ. Là mô hình ngôn ngữ lớn đa phương thức có khả năng mô phỏng thế giới thực đầy đủ hơn, nó làm thế nào để đạt được năng lực hiểu và sinh đa phương thức mạnh mẽ hơn? Liệu mô hình ngôn ngữ lớn đa phương thức có giúp hiện thực hóa AGI?


## Mục tiêu của hướng dẫn này

1. Làm quen với các loại mô hình ngôn ngữ lớn đa phương thức
2. Nắm vững framework kỹ thuật chung của mô hình ngôn ngữ lớn đa phương thức
3. Nắm vững việc xây dựng, huấn luyện và inference mô hình ngôn ngữ lớn đa phương thức



## 1. Kiến thức lý thuyết chuẩn bị



### 1.1 Tìm hiểu các loại mô hình ngôn ngữ lớn đa phương thức

- Phân loại các mô hình ngôn ngữ lớn đa phương thức hiện có theo chức năng và modality được hỗ trợ


> Trước khi xây dựng mô hình ngôn ngữ lớn đa phương thức (MLLM), các nhà nghiên cứu trong lĩnh vực này đã đạt được một đồng thuận, một tiền đề then chốt: nhờ scaling law và các hiện tượng emergent (nổi trội), các LLM dựa trên ngôn ngữ hiện nay đã có khả năng hiểu ngữ nghĩa mạnh mẽ, điều này có nghĩa là ngôn ngữ đã trở thành modality then chốt mang trí tuệ, vì vậy trí tuệ ngôn ngữ được xem là trung tâm (hub) của trí tuệ đa phương thức. Do đó, hầu như tất cả MLLM đều được xây dựng trên các LLM dựa trên ngôn ngữ, với LLM đóng vai trò module ra quyết định cốt lõi, tương tự bộ não hoặc bộ xử lý trung tâm. Nói cách khác, bằng cách thêm các module hoặc encoder modality phi văn bản bên ngoài, LLM được trao khả năng nhận thức/thao tác đa phương thức.

Chúng tôi chia các MLLM hiện có thành các loại khác nhau dựa trên modality và chức năng mà chúng hỗ trợ.

![mllm](assets/MLLM-summary.png)


- Đọc hướng dẫn đầy đủ：[[Slides](https://github.com/Lordog/dive-into-llms/blob/main/documents/chapter6/mllms.pdf)] 


- Thêm các bài tổng quan (survey) liên quan
    - [A Survey on Multimodal Large Language Models, https://github.com/BradyFU/Awesome-Multimodal-Large-Language-Models, 2023](https://github.com/BradyFU/Awesome-Multimodal-Large-Language-Models)
    - [MM-LLMs: Recent Advances in MultiModal Large Language Models, 2023](https://arxiv.org/pdf/2401.13601)


### 1.2 Tìm hiểu framework kỹ thuật chung của mô hình ngôn ngữ lớn đa phương thức


- Kiến trúc một：LLM as Task Scheduler

> Hiện nay cộng đồng có hai kiến trúc MLLM phổ biến.
Kiến trúc thứ nhất là kiến trúc "LLM làm bộ điều phối/bộ điều khiển rời rạc". Như hình dưới, vai trò của LLM là nhận tín hiệu văn bản và phát ra các lệnh văn bản cho các module phía sau. Mọi việc truyền thông điệp bên trong hệ thống đều được thực hiện thông qua các lệnh văn bản thuần do LLM xuất ra làm môi giới. Giữa các module chức năng khác nhau không có tương tác.


![Architecture1](assets/Architecture1.png)

- Kiến trúc hai：LLM as Joint Part of System

> Kiến trúc thứ hai là framework encoder-LLM-decoder.
Đây cũng là kiến trúc phổ biến nhất hiện nay. Trong đó vai trò của LLM là nhận thức thông tin đa phương thức và tự đưa ra phản hồi, thao tác trong cấu trúc encoder-LLM-decoder. Do đó, điểm khác biệt then chốt giữa kiến trúc này và kiến trúc thứ nhất là: LLM đóng vai trò thành phần kết hợp then chốt của hệ thống, trực tiếp nhận thông tin đa phương thức từ bên ngoài, và ủy thác chỉ thị cho decoder/generator theo cách mượt mà hơn. Trong framework encoder-LLM-decoder, như hình dưới, encoder xử lý các tín hiệu đã mã hóa từ nhiều modality, LLM đóng vai trò người ra quyết định cốt lõi, còn decoder quản lý đầu ra đa phương thức.

![Architecture2](assets/Architecture2.png)





## 2. Thực hành MLLM đa phương thức tổng quát

> Thực hành quá trình xây dựng MLLM tổng quát "từ bất kỳ modality đến bất kỳ modality" (any-to-any)


### 2.1 Hướng tới MLLM tổng quát thống nhất "any-to-any modality"：NExT-GPT

> Nghiên cứu MLLM trong tương lai nhất định sẽ phát triển theo hướng generalist (tổng quát) ngày càng cao, vì vậy sẽ bao gồm càng nhiều modality, chức năng càng tốt. NExT-GPT là một trong những công trình tiên phong nhất hiện nay trong lĩnh vực này, lần đầu tiên đưa ra khái niệm MLLM "any-to-any modality". Kiến trúc này hiện thực được các chức năng mạnh mẽ, đặt nền móng cho hướng nghiên cứu mô hình ngôn ngữ lớn đa phương thức trong tương lai.

![NExT-GPT](assets/NExT-GPT-screen.png)


> Phần thực hành code về mô hình ngôn ngữ lớn đa phương thức của buổi học này sẽ lấy code của NExT-GPT làm đối tượng, phân tích và thực hành từ nông đến sâu.

[NExT-GPT Project](https://next-gpt.github.io/)

[Code repo NExT-GPT GitHub](https://github.com/NExT-GPT/NExT-GPT)




### 2.2 Duyệt qua cấu trúc code


```
├── figures
├── data
│   ├── T-X_pair_data  
│   │   ├── audiocap                      # text-autio pairs data
│   │   │   ├── audios                    # audio files
│   │   │   └── audiocap.json             # the audio captions
│   │   ├── cc3m                          # text-image paris data
│   │   │   ├── images                    # image files
│   │   │   └── cc3m.json                 # the image captions
│   │   └── webvid                        # text-video pairs data
│   │   │   ├── videos                    # video files
│   │   │   └── webvid.json               # the video captions
│   ├── IT_data                           # instruction data
│   │   ├── T+X-T_data                    # text+[image/audio/video] to text instruction data
│   │   │   ├── alpaca                    # textual instruction data
│   │   │   ├── llava                     # visual instruction data
│   │   ├── T-T+X                         # synthesized text to text+[image/audio/video] instruction data
│   │   └── MosIT                         # Modality-switching Instruction Tuning instruction data
├── code
│   ├── config
│   │   ├── base.yaml                     # the model configuration 
│   │   ├── stage_1.yaml                  # enc-side alignment training configuration
│   │   ├── stage_2.yaml                  # dec-side alignment training configuration
│   │   └── stage_3.yaml                  # instruction-tuning configuration
│   ├── dsconfig
│   │   ├── stage_1.json                  # deepspeed configuration for enc-side alignment training
│   │   ├── stage_2.json                  # deepspeed configuration for dec-side alignment training
│   │   └── stage_3.json                  # deepspeed configuration for instruction-tuning training
│   ├── datast
│   │   ├── base_dataset.py
│   │   ├── catalog.py                    # the catalog information of the dataset
│   │   ├── cc3m_datast.py                # process and load text-image pair dataset
│   │   ├── audiocap_datast.py            # process and load text-audio pair dataset
│   │   ├── webvid_dataset.py             # process and load text-video pair dataset
│   │   ├── T+X-T_instruction_dataset.py  # process and load text+x-to-text instruction dataset
│   │   ├── T-T+X_instruction_dataset.py  # process and load text-to-text+x instruction dataset
│   │   └── concat_dataset.py             # process and load multiple dataset
│   ├── model                     
│   │   ├── ImageBind                     # the code from ImageBind Model
│   │   ├── common
│   │   ├── anyToImageVideoAudio.py       # the main model file
│   │   ├── agent.py
│   │   ├── modeling_llama.py
│   │   ├── custom_ad.py                  # the audio diffusion 
│   │   ├── custom_sd.py                  # the image diffusion
│   │   ├── custom_vd.py                  # the video diffusion
│   │   ├── layers.py                     # the output projection layers
│   │   └── ...  
│   ├── scripts
│   │   ├── train.sh                      # training NExT-GPT script
│   │   └── app.sh                        # deploying demo script
│   ├── header.py
│   ├── process_embeddings.py             # precompute the captions embeddings
│   ├── train.py                          # training
│   ├── inference.py                      # inference
│   ├── demo_app.py                       # deploy Gradio demonstration 
│   └── ...
├── ckpt                           
│   ├── delta_ckpt                        # tunable NExT-GPT params
│   │   ├── nextgpt         
│   │   │   ├── 7b_tiva_v0                # the directory to save the log file
│   │   │   │   ├── log                   # the logs
│   └── ...       
│   ├── pretrained_ckpt                   # frozen params of pretrained modules
│   │   ├── imagebind_ckpt
│   │   │   ├──huge                       # version
│   │   │   │   └──imagebind_huge.pth
│   │   ├── vicuna_ckpt
│   │   │   ├── 7b_v0                     # version
│   │   │   │   ├── config.json
│   │   │   │   ├── pytorch_model-00001-of-00002.bin
│   │   │   │   ├── tokenizer.model
│   │   │   │   └── ...
├── LICENCE.md
├── README.md
└── requirements.txt
```


### 2.3 Cài đặt môi trường

Trước hết hãy clone repo và cài đặt môi trường cần thiết, có thể hoàn tất cài đặt môi trường bằng cách chạy các lệnh sau：

```
conda env create -n nextgpt python=3.8

conda activate nextgpt

# CUDA 11.6
conda install pytorch==1.13.1 torchvision==0.14.1 torchaudio==0.13.1 pytorch-cuda=11.6 -c pytorch -c nvidia

git clone https://github.com/NExT-GPT/NExT-GPT.git
cd NExT-GPT

pip install -r requirements.txt
```




### 2.4 Bắt đầu với inference của hệ thống


#### 2.4.1 Nạp checkpoint của mô hình NExT-GPT đã pre-train

- **Bước 1**：Nạp `các tham số bị đóng băng (frozen)`. [NExT-GPT](https://github.com/NExT-GPT/NExT-GPT) được huấn luyện dựa trên các mô hình hoặc module hiện có sau, vui lòng chuẩn bị checkpoint theo hướng dẫn.
    - `ImageBind` là encoder thống nhất cho ảnh/video/âm thanh. Có thể tải checkpoint pre-trained từ [đây](https://dl.fbaipublicfiles.com/imagebind/imagebind_huge.pth), phiên bản là `huge`. Sau đó đặt file `imagebind_huge.pth` vào [[./ckpt/pretrained_ckpt/imagebind_ckpt/huge]](ckpt/pretrained_ckpt/imagebind_ckpt/).
    - `Vicuna`：Trước hết chuẩn bị LLaMA theo hướng dẫn [[tại đây]](ckpt/pretrained_ckpt/prepare_vicuna.md). Sau đó đặt mô hình pre-trained vào [[./ckpt/pretrained_ckpt/vicuna_ckpt/]](ckpt/pretrained_ckpt/vicuna_ckpt/).
    - `Image Diffusion` dùng để sinh ảnh. NExT-GPT dùng [Stable Diffusion](https://huggingface.co/runwayml/stable-diffusion-v1-5) phiên bản `v1-5`. (_sẽ được tự động tải trong code_)
    - `Audio Diffusion` dùng để sinh nội dung âm thanh. NExT-GPT dùng [AudioLDM](https://github.com/haoheliu/AudioLDM) phiên bản `l-full`. (_sẽ được tự động tải trong code_)
    - `Video Diffusion` dùng để sinh video. Chúng tôi dùng [ZeroScope](https://huggingface.co/cerspense/zeroscope_v2_576w) phiên bản `v2_576w`. (_sẽ được tự động tải trong code_)

- **Bước 2**：Nạp `các tham số có thể điều chỉnh (tunable)`.

Đặt hệ thống NExT-GPT vào [[./ckpt/delta_ckpt/nextgpt/7b_tiva_v0]](./ckpt/delta_ckpt/nextgpt/7b_tiva_v0). Có thể chọn 1) dùng tham số do bạn tự huấn luyện, hoặc 2) tải checkpoint đã được huấn luyện sẵn từ [Huggingface](https://huggingface.co/ChocoWu/nextgpt_7b_tiva_v0).


#### 2.4.2 Triển khai Gradio Demo

Sau khi nạp xong checkpoint, bạn có thể chạy demo cục bộ theo cách sau：
```angular2html
cd ./code
bash scripts/app.sh
```
Các tham số chính được chỉ định như sau：
- `--nextgpt_ckpt_path`：đường dẫn đến tham số NExT-GPT đã pre-train.



#### 2.4.3 Thực hành các ví dụ test

Phiên bản hiện tại hỗ trợ đầu vào là tổ hợp bất kỳ của bốn modality: văn bản, ảnh, video, âm thanh, và đầu ra là tổ hợp modality tùy ý.
Đồng thời hỗ trợ tương tác nhiều lượt có ngữ cảnh.

Mời các bạn tự chạy để xem hiệu quả test.

- **Case-1**：đầu vào T+I, đầu ra T+A

![case1](assets/T+I-T+A.png)


- **Case-2**：đầu vào T+V, đầu ra T+A

![case2](assets/T+V-T+A.png)


- **Case-3**：đầu vào T+I, đầu ra T+I+V

![case3](assets/T+I-T+I+V.png)


- **Case-4**：đầu vào T, đầu ra T+I+V+A

![case4](assets/T-T+I+V+A.png)







### 2.5 Quá trình huấn luyện hệ thống


#### 2.5.1 Chuẩn bị dữ liệu

Vui lòng tải các bộ dữ liệu sau dùng để huấn luyện mô hình：

A) Dữ liệu cặp T-X
  - Dữ liệu `CC3M` gồm các cặp ***văn bản-ảnh***, vui lòng làm theo hướng dẫn này [[here]](./data/T-X_pair_data/cc3m/prepare.md). Sau đó đặt dữ liệu vào [[./data/T-X_pair_data/cc3m]](./data/T-X_pair_data/cc3m).
  - Dữ liệu `WebVid` gồm các cặp ***văn bản-video***, tham khảo [[instruction]](./data/T-X_pair_data/webvid/prepare.md). File cần được lưu trong [[./data/T-X_pair_data/webvid]](./data/T-X_pair_data/webvid).
  - Dữ liệu `AudioCap` gồm các cặp ***văn bản-âm thanh***, tham khảo [[instruction]](./data/T-X_pair_data/audiocap/prepare.md). Lưu dữ liệu vào [[./data/T-X_pair_data/audiocap]](./data/T-X_pair_data/audiocap).

B) Dữ liệu instruction tuning (tinh chỉnh theo chỉ thị)
  - T+X-T
    - ***Dữ liệu chỉ thị thị giác*** (from `LLaVA`), tải từ [đây](https://github.com/haotian-liu/LLaVA/blob/main/docs/Data.md) và đặt vào [[./data/IT_data/T+X-T_data/llava]](./data/IT_data/T+X-T_data/llava/).
    - ***Dữ liệu chỉ thị văn bản*** (from `Alpaca`), tải từ [đây](https://github.com/tatsu-lab/stanford_alpaca) và đặt vào [[./data/IT_data/T+X-T_data/alpaca/]](data/IT_data/T+X-T_data/alpaca/).
    - ***Dữ liệu chỉ thị video*** (from `VideoChat`), tải từ [đây](https://github.com/OpenGVLab/InternVideo/tree/main/Data/instruction_data) và đặt vào [[./data/IT_data/T+X-T_data/videochat/]](data/IT_data/T+X-T_data/videochat/).

    Lưu ý：Sau khi tải bộ dữ liệu, vui lòng chạy `preprocess_dataset.py` để tiền xử lý bộ dữ liệu, thống nhất định dạng.
  - T-X+T (T2M)
    - Bộ dữ liệu chỉ thị `T-X+T` (T2M) được lưu trong [[./data/IT_data/T-T+X_data]](./data/IT_data/T-T+X_data).
   
  - MosIT
    - Xem hướng dẫn tải dữ liệu [tại đây](./data/IT_data/MosIT_data/). Cuối cùng đặt vào [[./data/IT_data/MosIT_data/]](./data/IT_data/MosIT_data/).




#### 2.5.2 Chuẩn bị embedding vector

Trong huấn luyện alignment (căn chỉnh) ở phía decoder của NExT-GPT, chúng ta cực tiểu hóa khoảng cách giữa biểu diễn của Signal Token và caption. Để đảm bảo hiệu suất cao của hệ thống và tiết kiệm chi phí thời gian, bộ nhớ, chúng tôi dùng text encoder trong từng diffusion model để tính trước (precompute) text embedding của caption ảnh, âm thanh và video.

Trước khi huấn luyện NExT-GPT, vui lòng chạy lệnh sau, các file `embedding` được sinh ra sẽ được lưu tại [[./data/embed]](./data/embed).
```
cd ./code/
python process_embeddings.py ../data/T-X_pair_data/cc3m/cc3m.json image ../data/embed/ runwayml/stable-diffusion-v1-5
```


Giải thích tham số：
- args[1]: đường dẫn file caption；
- args[2]: modality, có thể là `image`, `video` và `audio`；
- args[3]: đường dẫn lưu file embedding vector；
- args[4]: tên diffusion model pre-trained tương ứng.




#### 2.5.3 Huấn luyện ba giai đoạn


Trước hết tham khảo file cấu hình cơ sở [[./code/config/base.yaml]](./code/config/base.yaml) để nắm các thiết lập hệ thống cơ bản của toàn bộ module.

Sau đó chạy script sau để bắt đầu huấn luyện NExT-GPT：
```
cd ./code
bash scripts/train.sh
```

Lệnh cụ thể như sau：
```
deepspeed --include localhost:0 --master_addr 127.0.0.1 --master_port 28459 train.py \
    --model nextgpt \
    --stage 1\
    --save_path  ../ckpt/delta_ckpt/nextgpt/7b_tiva_v0/\
    --log_path ../ckpt/delta_ckpt/nextgpt/7b_tiva_v0/log/
```
Trong đó các tham số chính：
- `--include`: `localhost:0` nghĩa là số cuda `0` của GPU trong deepspeed.
- `--stage`: giai đoạn huấn luyện.
- `--save_path`: thư mục lưu trọng số delta sau huấn luyện. Thư mục này sẽ được tạo tự động.
- `--log_path`: thư mục lưu file log.



Toàn bộ quá trình huấn luyện NExT-GPT gồm 3 bước：

- **Bước 1**：Multimodal alignment phía encoder lấy LLM làm trung tâm. Giai đoạn này huấn luyện ***lớp input projection***, đồng thời đóng băng ImageBind, LLM và lớp output projection.
  
  Chỉ cần chạy script `train.sh` ở trên và đặt：`--stage 1`
  
  Cũng vui lòng tham khảo file cấu hình chạy [[./code/config/stage_1.yaml]](./code/config/stage_1.yaml) và file cấu hình deepspeed [[./code/dsconfig/stage_1.yaml]](./code/dsconfig/stage_1.yaml) để biết thêm thông tin cấu hình từng bước.

  Lưu ý rằng các bộ dữ liệu dùng trong bước này được chứa trong `dataset_name_list`, và tên bộ dữ liệu phải khớp chính xác với định nghĩa trong [[./code/dataset/catalog.py]](./code/dataset/catalog.py).



- **Bước 2**：Alignment bám theo chỉ thị (instruction-following) phía decoder. Giai đoạn này huấn luyện ***lớp output projection***, đồng thời đóng băng ImageBind, LLM và lớp input projection.

  Chỉ cần chạy script `train.sh` ở trên và đặt：`--stage 2`

  Cũng vui lòng tham khảo file cấu hình chạy [[./code/config/stage_2.yaml]](./code/config/stage_2.yaml) và file cấu hình deepspeed [[./code/dsconfig/stage_2.yaml]](./code/dsconfig/stage_2.yaml) để biết thêm thông tin cấu hình từng bước.



- **Bước 3**：Instruction tuning. Giai đoạn này thực hiện các điều chỉnh sau trên bộ dữ liệu chỉ thị: 1) điều chỉnh ***LLM*** thông qua LoRA, 2) điều chỉnh ***lớp input projection*** và 3) điều chỉnh ***lớp output projection***.

  Chỉ cần chạy script `train.sh` ở trên và đặt：`--stage 3`

  Cũng vui lòng tham khảo file cấu hình chạy [[./code/config/stage_3.yaml]](./code/config/stage_3.yaml) và file cấu hình deepspeed [[./code/dsconfig/stage_3.yaml]](./code/dsconfig/stage_3.yaml) để biết thêm thông tin cấu hình từng bước.
