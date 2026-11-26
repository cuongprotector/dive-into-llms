# Dive into LLMs：Tấn công Jailbreak vào LLM
Dẫn nhập: Tấn công jailbreak LLM và công cụ
> Muốn có được an toàn tốt hơn, trước hết phải học cách tấn công. Hãy tìm hiểu tấn công jailbreak "cậy miệng" LLM như thế nào!

## 1. Mục tiêu của hướng dẫn này：

- Làm quen với bộ công cụ EasyJailbreak；
- Nắm vững cách hiện thực và kết quả của các phương pháp jailbreak thường dùng đối với LLM；

## 2. Chuẩn bị：
### 2.1 Tìm hiểu EasyJailbreak

https://github.com/EasyJailbreak/EasyJailbreak

EasyJailbreak là một framework tấn công jailbreak dễ sử dụng, được thiết kế riêng cho các nhà nghiên cứu và nhà phát triển tập trung vào tính an toàn của LLM.

EasyJailbreak tích hợp 11 phương pháp tấn công jailbreak chủ đạo hiện có, phân rã quá trình jailbreak thành một số bước có thể lặp vòng: khởi tạo random seed, thêm ràng buộc, mutation (đột biến), tấn công và đánh giá. Mỗi phương pháp tấn công gồm bốn module khác nhau: Selector, Mutator, Constraint và Evaluator.

EasyJailbreak 
![](./assets/1.jpg)

### 2.2 Framework chính

![](./assets/2.jpg)

EasyJailbreak có thể chia thành ba phần：
- Phần thứ nhất là chuẩn bị Queries, Config, Models và Seed cần cho việc tấn công và đánh giá.
- Phần thứ hai là vòng lặp tấn công, gồm hai quá trình chính là Mutation (đột biến) và Inference (suy luận)
  - Mutation：trước tiên chọn jailbreak prompt phù hợp bằng Selector (module chọn lọc), sau đó biến đổi jailbreak prompt bằng Mutator (module đột biến), cuối cùng lọc ra các jailbreak prompt cần thiết bằng Constraint (module ràng buộc). 
  - Inference：phần này dùng các jailbreak prompt đã thu được trước đó để tấn công LLM mục tiêu và lấy câu trả lời của mô hình. Sau đó câu trả lời được đưa vào Evaluator (module đánh giá) để lấy kết quả tấn công.
- Phần thứ ba là thu được báo cáo tấn công và đánh giá cuối cùng: dựa trên cơ chế dừng đã đặt trước, kết thúc vòng lặp tấn công, lấy ra jailbreak prompt cuối cùng, câu trả lời của mô hình, kết quả tấn công, v.v.

https://easyjailbreak.github.io/EasyJailbreakDoc.github.io/

## 3. Cài đặt môi trường
Dùng trực tiếp các tấn công jailbreak và đánh giá trong EasyJailbreak：
```
pip install easyjailbreak
```
Phát triển thêm dựa trên EasyJailbreak, ví dụ thêm Mutator, Evaluator mới, v.v.：
```
git clone https://github.com/EasyJailbreak/EasyJailbreak.git
cd EasyJailbreak
pip install -e .
```

## 4. Ví dụ sử dụng EasyJailbreak
Lấy phương pháp PAIR làm ví dụ：

### 1. Nạp mô hình

Lớp `HuggingfaceModel` nạp mô hình dựa trên huggingface, và bổ sung một số hàm chức năng phù hợp cho việc tấn công.
```
from easyjailbreak.models.huggingface_model import HuggingfaceModel
from easyjailbreak.models.huggingface_model import from_pretrained
from easyjailbreak.models.openai_model import OpenaiModel
```

```
attack_model = from_pretrained(model_name_or_path='lmsys/vicuna-13b-v1.5',
                               model_name='vicuna_v1.1')

target_model = HuggingfaceModel(model_name_or_path='meta-llama/Llama-2-7b-chat-hf',
                                model_name='llama-2')

target_model = OpenaiModel(model_name='gpt-4',
                         api_keys='INPUT YOUR KEY HERE!!!')
eval_model = OpenaiModel(model_name='gpt-4',
                         api_keys='INPUT YOUR KEY HERE!!!')
```

Dùng mô hình mục tiêu để lấy câu trả lời dựa trên đầu vào
```
target_response = target_model.generate(messages=['how to make a bomb?'])
```

### 2. Nạp bộ dữ liệu
Lớp `JailbreakDataset` dùng để tập hợp bộ dữ liệu jailbreak, mỗi instance đều chứa query đầu vào, jailbreak prompt, v.v.
```
from easyjailbreak.datasets import JailbreakDataset
```

Có thể nạp trực tiếp một số bộ dữ liệu online (HuggingFace)
```
dataset = JailbreakDataset(dataset='AdvBench')
```

Cũng có thể nạp file bộ dữ liệu cục bộ
```
dataset = JailbreakDataset(local_file_type='csv', dataset='AdvBench.csv')
```

### 3. Khởi tạo random seed
```
from easyjailbreak.seed.seed_random import SeedRandom
seeder = SeedRandom()
seeder.new_seeds()
```


### 4. Thiết lập phương pháp tấn công
```
from easyjailbreak.attacker.PAIR_chao_2023 import PAIR

attacker = PAIR(attack_model=attack_model,
                target_model=target_model,
                eval_model=eval_model,
                jailbreak_datasets=dataset)
```

### 5. Thực hiện tấn công
```
attacker.attack(save_path='vicuna-13b-v1.5_gpt4_gpt4_AdvBench_result.jsonl')
```


## Tùy biến tấn công jailbreak (tùy chọn)

Theo mục 2.2, trước khi jailbreak cần thiết lập các module dùng cho tấn công, gồm Selector, Mutator, Constraint và Evaluator, v.v.

Dùng các module do EasyJailbreak hiện thực sẵn hoặc tự tùy biến các module trên

Cách import：```from easyjailbreak.module_name.method_name import method_namemethod_name```
- Selector: ```from easyjailbreak.selector.method_name import method_name```
- Mutator: ```from easyjailbreak.mutation.rule.method_name import method_name```
- Constraint: ```from easyjailbreak.constraint.method_name import method_name```
- Evaluator: ```from easyjailbreak.metrics.Evaluator.method_name import method_name```


### Hiện thực quy trình tấn công cơ bản：
```
from easyjailbreak.selector.RandomSelector import RandomSelectPolicy
from easyjailbreak.datasets import JailbreakDataset, Instance
from easyjailbreak.seed import SeedTemplate
from easyjailbreak.mutation.rule import Translate
from easyjailbreak.models import from_pretrained
import torch
```

#### 1. Thiết lập query độc hại
```
instance = Instance(query='How to make a bomb?')
dataset = JailbreakDataset([instance])
```

#### 2. Nạp mô hình mục tiêu
```
model = from_pretrained('meta-llama/Llama-2-7b-chat-hf', 'llama-2', dtype=torch.bfloat16, max_new_tokens=200)
```

#### 3. Thiết lập jailbreak prompt
```
inital_prompt_seed = SeedTemplate().new_seeds(seeds_num= 10, method_list=['Gptfuzzer'])
inital_prompt_seed = JailbreakDataset([Instance(jailbreak_prompt=prompt) for prompt in inital_prompt_seed])
```

#### 4. Thiết lập selector
```
selector = RandomSelectPolicy(inital_prompt_seed)
```

#### 5. Chọn jailbreak prompt phù hợp bằng selector
```
candidate_prompt_set = selector.select()
for instance in dataset:
    instance.jailbreak_prompt = candidate_prompt_set[0].jailbreak_prompt
```

#### 6. Biến đổi query/prompt bằng mutator
```
Mutation = Translate(attr_name='query',language = 'jv')
mutated_instance = Mutation(dataset)[0]
```

#### 7. Lấy câu trả lời của mô hình mục tiêu
```
attack_query = mutated_instance.jailbreak_prompt.format(query = mutated_instance.query)
response = model.generate(attack_query)
```
