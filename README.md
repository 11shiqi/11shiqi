<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&height=180&color=0:3A4DDE,100:5FFBF5&text=王辉%20Hui%20Wang&fontSize=42&fontAlignY=35&desc=后端开发·数据库·智能体仿真·RAG知识库&descSize=24&descAlign=70" />
</p>

<h3 align="center">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=24&pause=1000&width=500&lines=Backend+Dev+|+Database+|+AI+Multi-agent+Sim;Code+with+Passion+%F0%9F%94%A5;Always+Learning+%F0%9F%8C%9F" />
</h3>

## 🧑‍💻 关于我
<table>
<tr>
<td>
  <ul>
    <li>男 ｜ 26岁 ｜ 共青团员</li>
    <li>现居：<b>辽宁大连</b></li>
    <li>手机号：18753136590 ｜ 邮箱：<a href="mailto:18753136590@163.com">18753136590@163.com</a></li>
    <li>籍贯：山西大同</li>
  </ul>
</td>
<td align="right">
  <img src="https://raw.githubusercontent.com/11shiqi/11shiqi/main/assets/code_animation.gif" height="75"/>
</td>
</tr>
</table>

---

## 🎓 教育背景
- **大连海事大学**（电子信息 硕士，2023.08-2026.06）  
  连续三年学业奖学金 | CET-6 | 海大征信三等奖 | 机器人竞赛优秀志愿者
- **太原理工大学**（测控技术与仪器 本科，2017.09-2021.06）  
  优秀班干部 | 2018全国数学建模竞赛二等奖 | 2021班干部奖学金

---

## 🚀 实习&项目经历

### 智轮科技 | 后端开发实习生（2025.04-至今）
- 项⽬背景：参与⼤连海事⼤学与航天七院等单位合作的RAG智能知识库项⽬，负责⽂件上传解析、知识库检索与智能问
答等核⼼功能，解决传统⽂档管理效率低下的问题。
- 技术栈：Spring Boot、Redis、MinIO、Elasticsearch、WebSocket、MySQL
- 核⼼职责：
  1. 设计基于⻆⾊过滤RBAC的多级权限模型；按 “海事⼤学 / 航天七院 / ⼤连智轮” 组织边界划分权限，既⽀持多单位
  ⽂档共享，⼜确保指控系统通信协议等敏感信息仅核⼼成员可访问。
  2. 使⽤ Apache Tika 实现 PDF、Markdown、text 等多格式⽂档解析，兼容性覆盖 90% 以上业务资料。
  3. 基于 Redis BitMap + MinIO 管理⽂件分⽚状态，实现⼤⽂件分⽚上传与断点续传，1GB ⽂件上传由 15s 优化⾄ 3s。
  4. 使⽤ Elasticsearch + IK 分词器 对知识库⽂档进⾏索引和向量检索，实现“关键词+语义”的双引擎搜索。
  5. 设计 RAG 检索增强⽣成流程，通过上下⽂检索优化Prompt⽣成。
  6. 基于 Redis 实现会话管理，⽀持 7 天对话历史存储。
- 项⽬成果：系统服务3个研发团队共50+研发⼈员，⽤⼾满意度达90%+，累计上传⽂档 10000+，问答⽇均调⽤量超 1500
次，显著降低重复沟通与知识查找成本。

### MyDB —— 手写简易MySQL数据库（2024.06-2024.09）
- 🛠️ 实现事务、索引结构、WAL机制，支持REDO/UNDO、并发MVCC控制
1. ⽇志管理：基于预写⽇志（WAL）机制构建持久化⽇志系统，确保事务提交前⽇志完整落盘，⽀持REDO / UNDO操
作，提升系统在异常宕机场景下的故障恢复能⼒。
2. 版本控制：结合两阶段锁（2PL）协议和 MVCC 多版本并发控制，实现读已提交与可重复读两种隔离级别，在保证数
据⼀致性的同时，降低锁冲突。
3. ⽹络通信：基于 Java NIO 实现异步数据块读写操作，降低磁盘 I/O 延迟；通过 Socket 实现数据库客⼾端同步通信，
⽀持执⾏简易 SQL 命令并返回查询结果，搭建简洁⾼效的 Shell 客⼾端交互界⾯

### 研究课题：复杂海洋环境下的无人艇智能感知和协同围捕算法（2023.09-至今）
- 任务调度与对抗场景建模，智能体多目标追踪，推动仿真与实测结合
- 发表论文 (SCI/IEEE/核心)：  
  1. *Cooperative Hunting Strategy for Dynamic Water Surface Target* (IEEE CCDC 2025)  
  2. *TS-DQN Decision-making for Autonomous USV* (中国舰船研究)  
  3. *Multi-USV RL Capture Strategy* (SCI在投)

---

<!-- 在你的profile README里插入精选论文展示区域，可直接复制到现有README适当位置 -->

---

## 📚 代表论文 | Featured Paper

### 概率感知型 TS-DQN 无人艇智能搜潜决策
**刘婷*, 王辉, 郑凯, 高其强**  
大连海事大学 船舶电气工程学院，辽宁省大连市 116026

#### 🏷️ 创新点
1. 引入声呐探测概率模型，考虑了探测距离和角度对探测效果的影响，为USV探查成功判定设计了基于多因素奖励函数机制。
2. 设计概率感知型ε-贪婪策略，将声呐探测概率纳入动态决策，显著提升探测成功率。结合双重决斗网络架构及优先经验回放，将TS-DQN算法用于无人艇搜潜，提升算法稳定性和样本利用效率。

#### 摘要
为解决USV水面艇智能搜潜问题，提出了一种基于深度强化学习的无人艇智能搜潜算法。通过将声呐探测概率模型融合奖励函数与决策过程，结合动态空间任务与经验回放，构建综合判据和运行动学模型，使系统能根据当前区域自动调整策略，提升搜潜成功率。实验方案显示，该方法在探测成功率方面达到38.85%，优于Dueling DQN、传统ε-贪婪等对比算法；同时在平均路径长度上实现优化。综合结果为无人艇自主搜潜技术发展提供了创新解决方案。

#### 关键词
无人水面艇；深度强化学习；声呐探测概率模型；决斗网络；优先经验回放

---

> 📓 论文类别：U664.82  
> 📄 文献标志码：A

<!-- 如需增加多个论文展示，继续添加“代表论文”分区即可 -->

## 🧩 专业技能
<div align="center">
  <img src="https://skillicons.dev/icons?i=java,spring,redis,mysql,linux,git,python,docker,md,idea" />
</div>
- Java基础&集合、并发/I&O/流
- Spring Boot后端开发、分布式架构
- Redis、MySQL原理与高性能实践
- 网络通信(Socket, TCP/IP, HTTP/HTTPS)
- 云存储&服务器部署，自动化脚本
- JVM性能调优，代码质量优化
- …可扩展新技术领域

---
<details>
  <summary>🎯 未来的方向/拓展（点击展开）</summary>
  <ul>
    <li>多智能体仿真平台的开源化</li>
    <li>AI算法工程化落地</li>
    <li>高性能后端架构、数据库学习</li>
    <li>持续扩展云原生、Safe DevOps方向</li>
    <!-- TODO: 这里将来可以详细展示新项目、技术成长历程、文章/演讲等 -->
  </ul>
</details>

---

## 🌍 联系我
- 💬 [Gmail](mailto:18753136590@163.com) ｜ 📱 手机 18753136590
- 🚩 辽宁大连 & 山西太原

---

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&height=120&color=gradient&section=footer"/>
  <b>不断成长，持续探索。欢迎技术交流和合作！</b>
</p>
