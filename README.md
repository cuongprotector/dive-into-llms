<p align="center">
<h1 align="center">Chuỗi hướng dẫn thực hành lập trình 《Dive into LLMs》(动手学大模型)</h1>
</p>
<p align="center">
  	<a href="https://img.shields.io/badge/version-v0.1.0-blue">
      <img alt="version" src="https://img.shields.io/badge/version-v0.1.0-blue?color=FF8000?color=009922" />
    </a>
  <a >
       <img alt="Status-building" src="https://img.shields.io/badge/Status-building-blue" />
  	</a>
  <a >
       <img alt="PRs-Welcome" src="https://img.shields.io/badge/PRs-Welcome-red" />
  	</a>
   	<a href="https://github.com/Lordog/dive-into-llms/stargazers">
       <img alt="stars" src="https://img.shields.io/github/stars/Lordog/dive-into-llms" />
  	</a>
  	<a href="https://github.com/Lordog/dive-into-llms/network/members">
       <img alt="FORK" src="https://img.shields.io/github/forks/Lordog/dive-into-llms?color=FF8000" />
  	</a>
    <a href="https://github.com/Lordog/dive-into-llms/issues">
      <img alt="Issues" src="https://img.shields.io/github/issues/Lordog/dive-into-llms?color=0088ff"/>
    </a>
    <br />
</p>


<div align="center">
<p align="center">
  <a href="#-động-cơ-dự-án">Động cơ dự án</a>/
  <a href="#-mục-lục-hướng-dẫn">Mục lục hướng dẫn</a>/
  <a href="#-danh-sách-người-đóng-góp">Danh sách người đóng góp</a>
</p>
</div>

> **Ghi chú về bản dịch:** Đây là bản dịch tiếng Việt (nhánh `translate-vietnamese`) của repo gốc [Lordog/dive-into-llms](https://github.com/Lordog/dive-into-llms). Các thuật ngữ kỹ thuật được giữ nguyên tiếng Anh (fine-tuning, prompt, token, embedding, ...). Liên kết tới slide và notebook vẫn trỏ về repo gốc.

## 💡 Updates

2025/06/06  Cảm ơn sự quan tâm và những phản hồi tích cực của các bạn! Chúng tôi đã cập nhật hướng dẫn này ở hai khía cạnh sau:

- [x] Ra mắt bộ hướng dẫn phi lợi nhuận "Toàn bộ quy trình phát triển LLM" (大模型开发全流程) trên nền tảng nội địa (gồm PPT, sổ tay thực nghiệm và video). Xin đặc biệt cảm ơn sự hỗ trợ của cộng đồng Huawei Ascend (昇腾)!
- [x] Cập nhật nội dung trên nền chuỗi hướng dẫn thực hành gốc, đồng thời bổ sung các chủ đề mới (suy luận toán học, GUI Agent, căn chỉnh (alignment) LLM, steganography, v.v.)!

## 🎯 Động cơ dự án

Chuỗi hướng dẫn thực hành lập trình 《Dive into LLMs》được mở rộng từ giáo trình của hai học phần tại Đại học Giao thông Thượng Hải: 《Công nghệ tiên tiến về xử lý ngôn ngữ tự nhiên》(NIS8021) và 《Công nghệ an toàn trí tuệ nhân tạo》(NIS3353) (giảng viên: [张倬胜](https://bcmi.sjtu.edu.cn/home/zhangzs/)). Mục tiêu là cung cấp tài liệu tham khảo lập trình nhập môn về LLM. Hướng dẫn này mang tính phi lợi nhuận và hoàn toàn miễn phí. Thông qua các bài thực hành đơn giản, chúng tôi giúp các bạn sinh viên nhanh chóng làm quen với LLM, từ đó thực hiện tốt hơn các đồ án môn học hoặc nghiên cứu học thuật.

## 📚 Mục lục hướng dẫn

| Nội dung hướng dẫn | Giới thiệu | Địa chỉ |
| ---------------- | ------------------------------------------------------------ | ------------------------------------------------------------ |
| Fine-tuning và triển khai | Hướng dẫn fine-tuning và triển khai mô hình pre-trained: muốn nâng cao hiệu năng của mô hình pre-trained trên một tác vụ cụ thể? Hãy chọn một mô hình pre-trained phù hợp, fine-tune trên tác vụ đó, rồi triển khai mô hình đã fine-tune thành một Demo dễ sử dụng! | [[Slide](https://github.com/Lordog/dive-into-llms/tree/main/documents/chapter1/dive-into-llm.pdf)] [[Hướng dẫn](https://github.com/Lordog/dive-into-llms/tree/main/documents/chapter1/README.md)] [[Notebook](https://github.com/Lordog/dive-into-llms/tree/main/documents/chapter1/dive-tuning.ipynb)] |
| Prompt learning và Chain-of-Thought | Hướng dẫn gọi API và suy luận (inference) với LLM: "AI xin được động viên?" Câu trả lời của LLM cho một số câu hỏi khiến người ta kinh ngạc, nhưng có thể nó chỉ đang chờ một lời "động viên" | [[Slide](https://github.com/Lordog/dive-into-llms/tree/main/documents/chapter2/dive-into-prompting.pdf)] [[Hướng dẫn](https://github.com/Lordog/dive-into-llms/tree/main/documents/chapter2/README.md)] [[Notebook](https://github.com/Lordog/dive-into-llms/tree/main/documents/chapter2/dive-prompting.ipynb)] |
| Knowledge Editing | Phương pháp và công cụ chỉnh sửa mô hình ngôn ngữ: muốn điều khiển những kiến thức mà mô hình ngôn ngữ ghi nhớ? Hãy chọn phương pháp chỉnh sửa phù hợp, chỉnh sửa một kiến thức cụ thể, rồi kiểm chứng mô hình sau khi chỉnh sửa! | [[Slide](https://github.com/Lordog/dive-into-llms/blob/main/documents/chapter3/dive_edit_0410.pdf)] [[Hướng dẫn](https://github.com/Lordog/dive-into-llms/tree/main/documents/chapter3/README.md)]  [[Notebook](https://github.com/Lordog/dive-into-llms/tree/main/documents/chapter3/dive_edit.ipynb)] |
| Suy luận toán học | Làm thế nào để LLM học được suy luận toán học? Hãy cùng nhanh chóng distill một mini R1! | [[Slide](https://github.com/Lordog/dive-into-llms/blob/main/documents/chapter4/math.pdf)] [[Hướng dẫn](https://github.com/Lordog/dive-into-llms/tree/main/documents/chapter4/README.md)]  [[Notebook](https://github.com/Lordog/dive-into-llms/tree/main/documents/chapter4/sft_math.ipynb)] |
| Watermark cho mô hình | Watermark văn bản của mô hình ngôn ngữ: nhúng vào nội dung do mô hình ngôn ngữ sinh ra một watermark mà con người không nhìn thấy được | [[Slide](https://github.com/Lordog/dive-into-llms/blob/main/documents/chapter5/watermark.pdf)] [[Hướng dẫn](https://github.com/Lordog/dive-into-llms/tree/main/documents/chapter5/README.md)]  [[Notebook](https://github.com/Lordog/dive-into-llms/tree/main/documents/chapter5/watermark.ipynb)] |
| Tấn công Jailbreak | Muốn có được an toàn tốt hơn, trước hết phải học cách tấn công. Hãy tìm hiểu tấn công jailbreak "cậy miệng" LLM như thế nào! | [[Slide](https://github.com/Lordog/dive-into-llms/blob/main/documents/chapter6/dive-Jailbreak.pdf)] [[Hướng dẫn](https://github.com/Lordog/dive-into-llms/tree/main/documents/chapter6/README.md)] [[Notebook](https://github.com/Lordog/dive-into-llms/tree/main/documents/chapter6/dive-jailbreak.ipynb)] |
| Steganography cho LLM | "Mực vô hình"! Muốn LLM vừa trả lời trôi chảy vừa lặng lẽ mang theo thông tin mà chỉ "người một nhà" mới nhận ra được? Steganography cho LLM sẽ cho bạn câu trả lời! | [[Slide](https://github.com/Lordog/dive-into-llms/blob/main/documents/chapter7/stega.pdf)] [[Hướng dẫn](https://github.com/Lordog/dive-into-llms/tree/main/documents/chapter7/README.md)] [[Notebook](https://github.com/Lordog/dive-into-llms/tree/main/documents/chapter7/llm_stega.ipynb)] |
| Mô hình đa phương thức (multimodal) | Là mô hình ngôn ngữ lớn đa phương thức có khả năng mô phỏng thế giới thực đầy đủ hơn, nó làm thế nào để đạt được năng lực hiểu và sinh đa phương thức mạnh mẽ hơn? Liệu MLLM có giúp hiện thực hóa AGI? | [[Slide](https://github.com/Lordog/dive-into-llms/blob/main/documents/chapter8/mllms.pdf)]  [[Hướng dẫn](https://github.com/Lordog/dive-into-llms/tree/main/documents/chapter8/README.md)] [[Notebook](https://github.com/Lordog/dive-into-llms/tree/main/documents/chapter8/mllms.ipynb)] |
| GUI Agent | Muốn "há miệng chờ sung", giải phóng đôi tay? Vậy hãy cùng để AI Agent đặt đồ ăn, trả lời tin nhắn, mua sắm so sánh giá thay bạn! | [[Slide](https://github.com/Lordog/dive-into-llms/blob/main/documents/chapter9/GUIagent.pdf)]  [[Hướng dẫn](https://github.com/Lordog/dive-into-llms/tree/main/documents/chapter9/README.md)] [[Notebook](https://github.com/Lordog/dive-into-llms/tree/main/documents/chapter9/GUIagent.ipynb)] |
| An toàn Agent | Agent LLM đang bước vào hành trình hướng tới hệ điều hành của tương lai. Tuy nhiên, trong các kịch bản agent mở, LLM có nhận ra được rủi ro và mối đe dọa hay không? | [[Slide](https://github.com/Lordog/dive-into-llms/blob/main/documents/chapter10/dive-into-safety.pdf)] [[Hướng dẫn](https://github.com/Lordog/dive-into-llms/tree/main/documents/chapter10/README.md)] [[Notebook](https://github.com/Lordog/dive-into-llms/tree/main/documents/chapter10/agent.ipynb)] |
| Căn chỉnh an toàn (safety alignment) bằng RLHF | Hướng dẫn thực nghiệm RLHF dựa trên PPO: hướng dẫn này "rất nguy hiểm", sau khi đọc xong hãy kiểm tra xem LLM của bạn có đang cười lạnh hay không. | [[Slide](https://github.com/Lordog/dive-into-llms/blob/main/documents/chapter11/RLHF.pdf)] [[Hướng dẫn](https://github.com/Lordog/dive-into-llms/tree/main/documents/chapter11/README.md)] [[Notebook](https://github.com/Lordog/dive-into-llms/tree/main/documents/chapter11/RLHF.ipynb)] |



## 🔥 Mới ra mắt: 《Toàn bộ quy trình phát triển LLM》trên nền tảng nội địa

- **✨ Chúng tôi phối hợp với Huawei Ascend (昇腾) chính thức ra mắt bộ hướng dẫn phi lợi nhuận 《Toàn bộ quy trình phát triển LLM》! Công nghệ tiên tiến + thực hành code, cầm tay chỉ việc để bạn làm chủ các LLM ✨**:

  Trên nền chuỗi hướng dẫn gốc 《Dive into LLMs》, chúng tôi phối hợp với Huawei phát triển chuỗi khóa học 《Toàn bộ quy trình phát triển LLM》. Chuỗi hướng dẫn này được phát triển trên phần mềm và phần cứng nền tảng của Ascend, bao gồm nhiều hình thức như PPT, sổ tay thực nghiệm và video. Hướng dẫn chia thành các chuỗi sơ cấp, trung cấp và cao cấp, hướng tới các nhu cầu thực hành LLM khác nhau; mục đích là đưa công nghệ tiên tiến vào thực hành code, cung cấp cho các nhà nghiên cứu và nhà phát triển một hướng dẫn phát triển toàn bộ quy trình từ nông đến sâu để nhanh chóng bắt đầu, ứng dụng các mô hình mà Ascend đã hỗ trợ, cũng như migrate và tối ưu hóa các mô hình mới.
  
- **🚀 Hãy đến cộng đồng Ascend để khám phá chuỗi khóa học 《Toàn bộ quy trình phát triển LLM》**： 
  
  👉《[Khu học tập phát triển LLM](https://www.hiascend.com/edu/growth/lm-development#classification-floor-1)》@ Cộng đồng Ascend 👈 
  
- **✨ Giới thiệu nội dung khóa học ✨**

  <!-- <img src="./pics/icon/title.jpg" width="300"/>
  <img src="./pics/icon/cover.png" width="300"/>
  <img src="./pics/icon/team.png" width="300"/>
  <img src="./pics/icon/agent.png" width="300"/> -->

<p align = "center">
  <img src="./pics/icon/title.jpg" width="48%"/>
  <img src="./pics/icon/cover.png" width="48%"/>
  <img src="./pics/icon/team.png" width="48%"/>
  <img src="./pics/icon/agent.png" width="48%"/>
</p>

## 🙏 Tuyên bố miễn trừ trách nhiệm

Toàn bộ nội dung của hướng dẫn này chỉ đến từ kinh nghiệm cá nhân của những người đóng góp, dữ liệu internet và những tích lũy liên quan trong công việc nghiên cứu hằng ngày. Mọi mẹo và kỹ thuật chỉ mang tính tham khảo, không đảm bảo chính xác tuyệt đối. Nếu có bất kỳ vấn đề nào, hoan nghênh gửi Issue hoặc PR. Ngoài ra, các badge dùng trong dự án này lấy từ internet; nếu xâm phạm bản quyền hình ảnh của bạn, xin liên hệ để chúng tôi xóa, cảm ơn.

## 🤝 Hoan nghênh đóng góp

Hướng dẫn này hiện là một dự án đang được thực hiện, những thiếu sót là khó tránh khỏi; hoan nghênh mọi PR và thảo luận qua issue.

## ❤️ Danh sách người đóng góp

Cảm ơn các thầy cô và các bạn sinh viên dưới đây đã ủng hộ và đóng góp cho dự án này:

**Nhóm phát triển chuỗi hướng dẫn 《Dive into LLMs》**：

- Đại học Giao thông Thượng Hải：[张倬胜](https://bcmi.sjtu.edu.cn/home/zhangzs/)、[袁童鑫](https://github.com/Lordog)、[马欣贝](https://scholar.google.com/citations?user=LpUi3EgAAAAJ&hl=zh-CN&oi=ao)、 [何志威](https://zwhe99.github.io)、[杜巍](https://scholar.google.com/citations?user=tFYUBLkAAAAJ&hl=en)、[赵皓东](https://dongdongzhaoup.github.io/)、[吴宗儒](https://zrw00.github.io/)、[吴铮](https://wuzheng02.github.io/)、[董凌众](https://github.com/LZ-Dong)、[张玉龙](https://aslan-yulong.github.io/)

- Đại học Quốc gia Singapore：[费豪](http://haofei.vip/)

**Nhóm phát triển chuỗi hướng dẫn 《Toàn bộ quy trình phát triển LLM》：**

- Đại học Giao thông Thượng Hải：[张倬胜](https://bcmi.sjtu.edu.cn/home/zhangzs/)、[刘功申](https://infosec.sjtu.edu.cn/DirectoryDetail.aspx?id=75)、[陈星宇](https://scholar.google.com/citations?user=d-dNtjrMJ5YC&hl=en)、[程彭洲](https://scholar.google.com/citations?user=qxnwzDUAAAAJ&hl=en)、[董凌众](https://github.com/LZ-Dong)、 [何志威](https://zwhe99.github.io)、[鞠天杰](https://scholar.google.com/citations?user=f8PPcnoAAAAJ&hl=en)、[马欣贝](https://scholar.google.com/citations?user=LpUi3EgAAAAJ&hl=zh-CN&oi=ao)、 [吴铮](https://scholar.google.com/citations?hl=zh-CN&user=qBM1UbUAAAAJ&view_op=list_works&gmla=AIfU4H6PG9JyjRub6BYIIZ4isQE7MBAM3Eoec6OJfX4z_8-pOE8bI1Wgdo3XL5qOZWR3U-h-lIP2q0zXt5gzyFKMSg7MNnBBWLv5d1IVG30UANczTP0)、[吴宗儒](https://zrw00.github.io/)、[闫子赫](https://scholar.google.com/citations?user=O2YfSHoAAAAJ&hl=zh-CN)、[姚杳](https://scholar.google.com/citations?user=tLMP3IkAAAAJ)、[袁童鑫](https://github.com/Lordog)、[赵皓东](https://dongdongzhaoup.github.io/);

- Cộng đồng Huawei Ascend：ZOMI、谢乾、程黎明、楼梨华、焦泽昱

## 🌟 Star History

[![Star History Chart](https://api.star-history.com/svg?repos=Lordog/dive-into-llms&type=Date)](https://star-history.com/#Lordog/dive-into-llms&Date)
