# 你好，我是黄翩然 👋

哈尔滨工业大学硕士研究生，研究**具身智能中的代码策略**：让大模型写出的机器人程序在真实世界里看得见自己的执行、错了能接得住、做过一次就能越做越好。

工程上，我喜欢把设备、数据、能力与调度流程连成可运行的完整系统，并在真机上处理性能、可观测性、异构设备接入和稳定性问题。

- 🎓 研究方向：具身智能、代码即策略（Code as Policies）、机器人系统与边缘计算
- 🛠️ 工作方式：架构设计、性能分析、代码审查、部署调试与问题排查
- 🤖 当前关注：冷启动机器人操作中的执行期自我监控与恢复、跨试次经验与工具沉淀，以及从人类示教视频理解任务意图
- 📍 坐标：中国·哈尔滨

## 代表项目

### [CaAP: Code as Adaptive Policies for Cold-Start Robot Manipulation](https://hollow2003.github.io/CaAP-ProjectPage/)

第一作者 · [arXiv:2611.40563](https://arxiv.org/abs/2611.40563) · [项目主页](https://hollow2003.github.io/CaAP-ProjectPage/)

大模型生成调用感知与控制 API 的 Python 程序完成操作任务。试次内，程序自己决定观察哪段动作（自适应过程监控），发现假设不成立时保留现场与程序状态交给下一轮（可继承交接）；试次间，LoreCraft 把成功与失败沉淀为经验和可执行工具。LIBERO-PRO 零样本平均成功率 53.9%，约为最强代码基线的 3 倍；每任务 15 次在线适应后达到 73.1%。在星海图 R1 Pro 真机上，可从一段人类示教视频推断多阶段任务并完成，冻结后的程序在物体重排和干扰物下无需再调用模型。

`LLM` `Code as Policies` `Robot Manipulation` `VLM` `LIBERO-PRO`

### [Edge Sidecar Logger](https://github.com/hollow2003/edge_sidecarlogger)

可配置的边缘日志采集系统。使用 C 实现多线程 sidecar，支持 HTTP、Redis 和 Unix FIFO 数据采集，包含进程监控、动态采集配置、NTP 时间同步与动态库插件。

`C` `Redis` `HTTP` `Unix FIFO` `Dynamic Library`

### [Remote Logger](https://github.com/hollow2003/remote_logger)

Edge Sidecar Logger 的中心侧数据处理组件。根据 JSON Schema 动态生成数据库表和 SQLAlchemy ORM 类，将边缘端日志转换为结构化数据。

`Python` `JSON Schema` `SQLAlchemy` `Redis` `PostgreSQL`

### [Robot & Server Simulator](https://github.com/hollow2003/server_and_robot_simulator)

面向机器人数据采集的早期原型：通过 UDP 发现设备，读取设备提供的 JSON Schema，按订阅频率轮询 API 并写入结构化数据库。

`Python` `Flask` `UDP Discovery` `JSON Schema` `SQLite`

### [Karpathy LLM Wiki Best Practice](https://github.com/hollow2003/Karpathy-LLM-Wiki-Best-Practice)

面向 LLM Agent 和 Obsidian 的长期知识库模板。使用 `raw / wiki / schema` 三层结构管理原始资料、可复用知识和 Agent 行为规则，支持持续累积、索引和维护。

`LLM Agent` `Obsidian` `Markdown` `Knowledge Management`

<details>
<summary><strong>更多早期探索</strong></summary>

- [sidecar_launcher](https://github.com/hollow2003/sidecar_launcher)：边缘 sidecar 进程启动与管理组件
- [Nginx_Lua_Proxy](https://github.com/hollow2003/Nginx_Lua_Proxy)：基于 Nginx + Lua 的边缘数据预处理实验
- [Admin_panel](https://github.com/hollow2003/Admin_panel)：数据采集系统控制面板
- [Intelligent_Box](https://github.com/hollow2003/Intelligent_Box)：基于 STM32 的温湿度自动控制终端

</details>

## 技术栈

![C](https://img.shields.io/badge/C-00599C?style=flat-square&logo=c&logoColor=white)
![C++](https://img.shields.io/badge/C++-00599C?style=flat-square&logo=c%2B%2B&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![ROS](https://img.shields.io/badge/ROS-22314E?style=flat-square&logo=ros&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white)

## GitHub 数据

<p>
  <img height="150" src="https://github-readme-stats.vercel.app/api?username=hollow2003&show_icons=true&hide_border=true&locale=cn" alt="GitHub 统计" />
  <img height="150" src="https://github-readme-stats.vercel.app/api/top-langs/?username=hollow2003&layout=compact&hide_border=true&locale=cn" alt="常用语言" />
</p>

## 联系我

- 📧 25S003016@stu.hit.edu.cn
- 🔗 [GitHub](https://github.com/hollow2003)

> 让真实设备、可复用能力与稳定的软件架构一起工作。
