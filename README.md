<p align="center">
<h1 align="center">Dive into LLMs: A Hands-On Programming Tutorial Series</h1>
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
  <a href="#-project-motivation">Project Motivation</a>/
  <a href="#-tutorial-contents">Tutorial Contents</a>/
  <a href="#-contributors">Contributors</a>
</p>
</div>

This repository is an English translation of [《动手学大模型》](https://github.com/Lordog/dive-into-llms) ([Lordog/dive-into-llms](https://github.com/Lordog/dive-into-llms)). Tutorial links below open the translated materials in this fork, [quangddoo/dive-into-llms](https://github.com/quangddoo/dive-into-llms).

## 💡 Updates

2025/06/06  Thank you all for your attention and positive feedback! We have updated this tutorial in the following two ways:

- [x] Launched the free public-interest tutorial "Full-Process LLM Development" built on domestic (Chinese) hardware and software (with slides, lab manuals, and videos). Special thanks to the Huawei Ascend community for their support!
- [x] Updated the content of the original programming tutorial series and added new topics (mathematical reasoning, GUI agents, LLM alignment, steganography, etc.)!

## 🎯 Project Motivation

The "Dive into LLMs" hands-on programming tutorial series is expanded from the lecture notes of the Shanghai Jiao Tong University courses "Frontier Technologies in Natural Language Processing" (NIS8021) and "AI Security Technology" (NIS3353) (instructor: [张倬胜](https://bcmi.sjtu.edu.cn/home/zhangzs/)). It aims to provide introductory programming references for large language models. This tutorial is a free public-interest resource. Through simple hands-on practice, it helps students get started with LLMs quickly and carry out course projects or academic research more effectively.

## 📚 Tutorial Contents

| Tutorial         | Description                                                  | Links                                                        |
| ---------------- | ------------------------------------------------------------ | ------------------------------------------------------------ |
| Fine-tuning and Deployment | A guide to fine-tuning and deploying pre-trained models: want to improve a pre-trained model's performance on a specific task? Let's pick a suitable pre-trained model, fine-tune it on the task, and deploy the fine-tuned model as an easy-to-use demo! | [[Slides](https://github.com/quangddoo/dive-into-llms/tree/main/documents/chapter1/dive-into-llm.pdf)] [[Tutorial](https://github.com/quangddoo/dive-into-llms/tree/main/documents/chapter1/README.md)] [[Script](https://github.com/quangddoo/dive-into-llms/tree/main/documents/chapter1/dive-tuning.ipynb)] |
| Prompt Learning and Chain-of-Thought | A guide to LLM API calls and reasoning: "AI begging for encouragement online? LLMs sometimes give astonishingly wrong answers to certain questions, but maybe all they want is a little 'encouragement'" | [[Slides](https://github.com/quangddoo/dive-into-llms/tree/main/documents/chapter2/dive-into-prompting.pdf)] [[Tutorial](https://github.com/quangddoo/dive-into-llms/tree/main/documents/chapter2/README.md)] [[Script](https://github.com/quangddoo/dive-into-llms/tree/main/documents/chapter2/dive-prompting.ipynb)] |
| Knowledge Editing | Editing methods and tools for language models: want to control what a language model remembers about specific knowledge? Let's choose a suitable editing method, edit specific knowledge, and verify the edited model! | [[Slides](https://github.com/quangddoo/dive-into-llms/blob/main/documents/chapter3/dive_edit_0410.pdf)] [[Tutorial](https://github.com/quangddoo/dive-into-llms/tree/main/documents/chapter3/README.md)]  [[Script](https://github.com/quangddoo/dive-into-llms/tree/main/documents/chapter3/dive_edit.ipynb)] |
| Mathematical Reasoning | How can LLMs learn mathematical reasoning? Let's quickly distill a mini R1! | [[Slides](https://github.com/quangddoo/dive-into-llms/blob/main/documents/chapter4/math.pdf)] [[Tutorial](https://github.com/quangddoo/dive-into-llms/tree/main/documents/chapter4/README.md)]  [[Script](https://github.com/quangddoo/dive-into-llms/tree/main/documents/chapter4/sft_math.ipynb)] |
| Model Watermarking | Text watermarking for language models: embed watermarks invisible to humans into the content generated by a language model | [[Slides](https://github.com/quangddoo/dive-into-llms/blob/main/documents/chapter5/watermark.pdf)] [[Tutorial](https://github.com/quangddoo/dive-into-llms/tree/main/documents/chapter5/README.md)]  [[Script](https://github.com/quangddoo/dive-into-llms/tree/main/documents/chapter5/watermark.ipynb)] |
| Jailbreak Attacks | To get better security, start by learning to attack. Let's see how jailbreak attacks pry open an LLM's mouth! | [[Slides](https://github.com/quangddoo/dive-into-llms/blob/main/documents/chapter6/dive-Jailbreak.pdf)] [[Tutorial](https://github.com/quangddoo/dive-into-llms/tree/main/documents/chapter6/README.md)] [[Script](https://github.com/quangddoo/dive-into-llms/tree/main/documents/chapter6/dive-jailbreak.ipynb)] |
| LLM Steganography | "Invisible ink"! Want an LLM to answer fluently while quietly carrying information that only "insiders" can recognize? LLM steganography shows you how! | [[Slides](https://github.com/quangddoo/dive-into-llms/blob/main/documents/chapter7/stega.pdf)] [[Tutorial](https://github.com/quangddoo/dive-into-llms/tree/main/documents/chapter7/README.md)] [[Script](https://github.com/quangddoo/dive-into-llms/tree/main/documents/chapter7/llm_stega.ipynb)] |
| Multimodal Models | As multimodal large language models can simulate the real world more fully, how do they achieve stronger multimodal understanding and generation? Can multimodal LLMs help achieve AGI? | [[Slides](https://github.com/quangddoo/dive-into-llms/blob/main/documents/chapter8/mllms.pdf)]  [[Tutorial](https://github.com/quangddoo/dive-into-llms/tree/main/documents/chapter8/README.md)] [[Script](https://github.com/quangddoo/dive-into-llms/tree/main/documents/chapter8/mllms.ipynb)] |
| GUI Agents | Want to be fed without lifting a finger and free up your hands? Let's have an AI Agent order takeout, reply to messages, and compare shopping prices for you! | [[Slides](https://github.com/quangddoo/dive-into-llms/blob/main/documents/chapter9/GUIagent.pdf)]  [[Tutorial](https://github.com/quangddoo/dive-into-llms/tree/main/documents/chapter9/README.md)] [[Script](https://github.com/quangddoo/dive-into-llms/tree/main/documents/chapter9/GUIagent.ipynb)] |
| Agent Safety | LLM agents are on their way to becoming the operating systems of the future. But can LLMs recognize risks and threats in open-ended agent scenarios? | [[Slides](https://github.com/quangddoo/dive-into-llms/blob/main/documents/chapter10/dive-into-safety.pdf)] [[Tutorial](https://github.com/quangddoo/dive-into-llms/tree/main/documents/chapter10/README.md)] [[Script](https://github.com/quangddoo/dive-into-llms/tree/main/documents/chapter10/agent.ipynb)] |
| RLHF Safety Alignment | A guide to PPO-based RLHF experiments: this tutorial is "very dangerous"; after reading it, check whether your LLM is sneering. | [[Slides](https://github.com/quangddoo/dive-into-llms/blob/main/documents/chapter11/RLHF.pdf)] [[Tutorial](https://github.com/quangddoo/dive-into-llms/tree/main/documents/chapter11/README.md)] [[Script](https://github.com/quangddoo/dive-into-llms/tree/main/documents/chapter11/RLHF.ipynb)] |



## 🔥 New Release: "Full-Process LLM Development" on Domestic Hardware and Software

- **✨ Our free public-interest tutorial "Full-Process LLM Development", developed jointly with Huawei Ascend, is now online! Cutting-edge technology plus code practice, guiding you step by step to master AI large models ✨**: 

  Building on the original "Dive into LLMs" tutorial series, we developed the "Full-Process LLM Development" course series jointly with Huawei. The series is built on Ascend software and hardware and comes in several forms, including slides, lab manuals, and videos. It is divided into beginner, intermediate, and advanced tracks for different LLM practice needs, and aims to turn cutting-edge technology into code practice, giving researchers and developers a full-process development guide, from the basics to advanced topics, for getting started quickly, applying models already supported on Ascend, and migrating and tuning new models.
  
- **🚀 Explore the "Full-Process LLM Development" course series on the Ascend community**: 
  
  👉 "[LLM Development Learning Zone](https://www.hiascend.com/edu/growth/lm-development#classification-floor-1)" @ Ascend Community 👈 
  
- **✨ Course Content Preview ✨**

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

## 🙏 Disclaimer

All content in this tutorial comes solely from the contributors' personal experience, data on the internet, and knowledge accumulated in their daily research. All tips are for reference only and are not guaranteed to be 100% correct. If you have any questions, feel free to submit an Issue or PR. In addition, the badges used in this project come from the internet; if they infringe your image copyright, please contact us and we will remove them. Thank you.

## 🤝 Contributing

This tutorial is a work in progress, so omissions are inevitable. PRs and issue discussions are welcome.

## ❤️ Contributors

Thanks to the following teachers and students for their support and contributions to this project:

**"Dive into LLMs" tutorial series development team**:

- Shanghai Jiao Tong University: [张倬胜](https://bcmi.sjtu.edu.cn/home/zhangzs/)、[袁童鑫](https://github.com/Lordog)、[马欣贝](https://scholar.google.com/citations?user=LpUi3EgAAAAJ&hl=zh-CN&oi=ao)、 [何志威](https://zwhe99.github.io)、[杜巍](https://scholar.google.com/citations?user=tFYUBLkAAAAJ&hl=en)、[赵皓东](https://dongdongzhaoup.github.io/)、[吴宗儒](https://zrw00.github.io/)、[吴铮](https://wuzheng02.github.io/)、[董凌众](https://github.com/LZ-Dong)、[张玉龙](https://aslan-yulong.github.io/)

- National University of Singapore: [费豪](http://haofei.vip/)

**"Full-Process LLM Development" tutorial series development team:**

- Shanghai Jiao Tong University: [张倬胜](https://bcmi.sjtu.edu.cn/home/zhangzs/)、[刘功申](https://infosec.sjtu.edu.cn/DirectoryDetail.aspx?id=75)、[陈星宇](https://scholar.google.com/citations?user=d-dNtjrMJ5YC&hl=en)、[程彭洲](https://scholar.google.com/citations?user=qxnwzDUAAAAJ&hl=en)、[董凌众](https://github.com/LZ-Dong)、 [何志威](https://zwhe99.github.io)、[鞠天杰](https://scholar.google.com/citations?user=f8PPcnoAAAAJ&hl=en)、[马欣贝](https://scholar.google.com/citations?user=LpUi3EgAAAAJ&hl=zh-CN&oi=ao)、 [吴铮](https://scholar.google.com/citations?hl=zh-CN&user=qBM1UbUAAAAJ&view_op=list_works&gmla=AIfU4H6PG9JyjRub6BYIIZ4isQE7MBAM3Eoec6OJfX4z_8-pOE8bI1Wgdo3XL5qOZWR3U-h-lIP2q0zXt5gzyFKMSg7MNnBBWLv5d1IVG30UANczTP0)、[吴宗儒](https://zrw00.github.io/)、[闫子赫](https://scholar.google.com/citations?user=O2YfSHoAAAAJ&hl=zh-CN)、[姚杳](https://scholar.google.com/citations?user=tLMP3IkAAAAJ)、[袁童鑫](https://github.com/Lordog)、[赵皓东](https://dongdongzhaoup.github.io/);

- Huawei Ascend Community: ZOMI、谢乾、程黎明、楼梨华、焦泽昱

## 🌟 Star History

[![Star History Chart](https://api.star-history.com/svg?repos=Lordog/dive-into-llms&type=Date)](https://star-history.com/#Lordog/dive-into-llms&Date)
