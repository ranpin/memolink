# memolink

> 给端侧 Agent 做的记忆系统：在 Jetson Orin 上全程离线地记住用户的事实、经历和技能——从对话里提取、自动处理新旧记忆的矛盾（旧值失效但可回溯）、按问题类型检索、按归属和可见范围隔离，不依赖云端。C++ 实现，embedding 和 LLM 都在本地跑。

> 🎬 **在线 Demo**（均为 Orin 真实转录回放，非模拟、非指标陈列；两段演示已合并到同一页、顶部标签切换）：
> - 🧠 **记忆系统生命周期**：<https://ranpin.github.io/memolink/> —— 提取 → 消解 → 检索 → 矛盾更新 → 版本回溯 → 删除
> - 🚗 **座舱助手**（记忆系统驱动的车载应用）：<https://ranpin.github.io/memolink/#cockpit> —— SUPERSEDE 版本化 + 类型特化检索 + **多驾驶员治理拦截** + **摄像头多模态观察（Q9）**

## 核心结果

数字均由仓库内程序在 **Orin 实跑**生成、可复现，与 LLM 生成解耦。口径：embedding 用 bge-small-zh-v1.5 ONNX INT8（LongMemEval 换 bge-small-en-v1.5 INT8，只改配置）；消解/提取用本地 qwen3-4b-q4_k_m（微调 checkpoint，非 stock instruct）；Q9 caption 用 Qwen3-VL-4B Q4_K_M。

| 闸门 | 内容 | 实测判据（Orin） |
|---|---|---|
| **Q1** | 版本化 CRUD（独立 `memory` 表 + 非破坏性版本化） | 41/41 单元测试 |
| **Q2** | 五操作消解（三层判定 + System-2 本地 4B） | 五分类 70%、可记四类 84%、目标定位 14/14 |
| **Q3** | 类型特化检索（意图路由 + 同类型加权 + 时间衰减） | 条件性提升：v2 基准 hit@1 **+31.2pp**（episodic 3/8→8/8） |
| **Q4** | 受约束提取（本地 4B，JSON 数组输出） | 编造率 **3.7%**（上界）、答案查全 56.7%、JSON 解析 98.4% |
| **Q5** | LongMemEval 接入 + 跨语言 config-only 切换 | s 变体 recall@10=0.78 / MRR=0.62；中英切换 5/5（dim 512↔384） |
| **Q6** | `memolink` CLI 八命令 + 生命周期 demo | 八命令 Orin 全跑通；线上 Playwright 23/23 |
| **Q7** | 治理标签过滤 + 强度衰减淘汰 | test_memory_governance 27/27（owner/scope/authority 过滤 + episodic 先淘汰 / procedural 最后） |
| **Q9** | 多模态记忆（帧→VLM caption→observed 记忆）+ authority 感知消解 | M2 authority 裁决 **18/18**（冲突场景集）；M3 既有闸门不回归；M4b 关键字段 **8/9**（14 帧 Commons 真实图）+ 钉分辨率 + 二次确认降级 |

基础设施对拍（Orin 实测）：自写 C++ WordPiece 分词器与 HuggingFace 逐 token **25/25** 一致；ONNX INT8 embedding 与 Python onnxruntime 余弦 **1.00000000**（见[测试说明](docs/testing.md)）。

一句话结论：记忆全生命周期在 Orin 离线跑通、每个机制有实测闸门；本地小模型的语义判断有已知误差，机制细节与诚实边界见 [v2 设计文档 §15](docs/memory_v2_design.md) 与 [Q9 方案 §5](docs/q9_multimodal_plan.md)。

## 文档导航

| 文档 | 内容 |
|---|---|
| [memory_v2_design.md](docs/memory_v2_design.md) | **权威设计**：Q1–Q7 + Q9 闸门、五操作消解 / 版本化 / 类型检索 / 治理机制、实测结果、诚实边界 |
| [q9_multimodal_plan.md](docs/q9_multimodal_plan.md) | Q9 多模态：caption-then-embed、authority 感知消解、M1–M4 实测与遗留收尾项 |
| [architecture.md](docs/architecture.md) | 四层架构（app → api → core → infra）、各层职责、legacy 代码处置与设计遗产 |
| [database.md](docs/database.md) | `memory` 表 schema：治理 / 版本化 / 溯源字段、暴力余弦检索的取舍 |
| [testing.md](docs/testing.md) | 闸门测试矩阵（哪个测试验哪个闸门）+ Orin 运行方式 |
| [orin_edge_plan.md](docs/orin_edge_plan.md) | P0–P5 端侧化演进计划、设备依赖事实、Python 原型实测（F1–F3） |
| [e2e_qa_plan.md](docs/e2e_qa_plan.md) | Q8 端到端 QA 三臂评测方案（memolink vs 朴素 RAG vs 无记忆；已预注册、未开工） |
| [cockpit_demo_transcript.md](docs/cockpit_demo_transcript.md) | 座舱助手 demo 的 Orin 真实转录全文（线上演示页的数据来源） |

## 目录结构

```tree
memolink/
├── src/
│   ├── app/              应用层：cli/（memolink 八命令）+ cockpit/（座舱助手）
│   ├── memory/
│   │   ├── api/          MemorySystem 门面（应用唯一入口）
│   │   └── core/         记忆核：MemoryStore（存储/检索）· MemoryResolver（消解）· MemoryExtractor（提取）
│   ├── infra/            基础设施：embedding/（ONNX INT8）· llm/（llama-server 客户端）· storage/（SQLite）
│   └── legacy/           旧 MIRIX 桌面代码（已移出构建，仅参考；第三方署名见 NOTICE）
├── bench/                基准与评测脚本 + 语料/场景集/结果归档（一览表见 bench/README.md）
├── test/                 C++ 闸门测试（Q1–Q7/Q9）+ 基础设施对拍；v1 旧测试已移出构建
├── docs/                 文档 8 篇（见上表）+ demo 页 index.html（cockpit.html 为旧链接跳转兜底）
│   └── frames/           demo 来源帧 + ATTRIBUTION.md（Commons 署名）
├── database/             SQLite 库文件目录（*.db 已 gitignore）
├── config.ini            配置：数据库路径 / [edge] 模型与分词器路径 / 本地 llama-server 地址
├── CMakeLists.txt        构建（-DMEMOLINK_ENABLE_EDGE=ON 开端侧）
└── LICENSE               MIT
```

## 进展与计划

- [x] P0–P5 端侧化：C++ WordPiece + ONNX INT8 embedding（对拍 25/25、余弦 1.00000000）、三域检索评测
- [x] Q1–Q7 闸门全部通过（Orin 实跑）：版本化 CRUD、五操作消解、类型特化检索、受约束提取、LongMemEval 接入、CLI + demo 页、治理与淘汰
- [x] Q9 多模态机制：authority 裁决 18/18、既有闸门不回归、caption 关键字段 8/9 + 钉分辨率 + 二次确认降级
- [x] 座舱助手应用 + 在线 demo 页（生命周期 / 座舱双 tab，Playwright 23/23）
- [x] 旧桌面端代码隔离进 `src/legacy/` 并移出构建
- [ ] Q9 收尾：拦下方向的真实应用 demo（受提取器既有限制与真实语料相似度不足所阻，机制层 18/18 已验）
- [ ] Q9 遗留风险：caption「稳定误读」二次确认挡不住；运动模糊 / 逆光 / 小字号等难例未测
- [ ] Q8 端到端 QA 三臂评测（方案已预注册、未开工，见 [e2e_qa_plan.md](docs/e2e_qa_plan.md)）
- [ ] 治理硬化展望：private 落盘加密、API 层强制 owner（设计文档 §8，未实现）

## 快速开始

```bash
sudo apt install -y libsqlite3-dev libcurl4-openssl-dev libjsoncpp-dev
# config.ini 的 [edge] 段填本地 embedding 模型与分词器路径
# config.ini 的 local_url 填本地 llama-server 地址（System-2 消解 + 提取用）
mkdir build && cd build
cmake .. -DMEMOLINK_ENABLE_EDGE=ON
make -j8 memolink
./memolink ingest "用户喜欢深蓝色的车" --type semantic
./memolink recall "我的车是什么颜色偏好" --top 3
```

- 闸门测试矩阵与逐个测试的运行方式见 [docs/testing.md](docs/testing.md)；设备依赖与 llama-server 部署见 [docs/orin_edge_plan.md](docs/orin_edge_plan.md) §5。
- 端侧构建只依赖 sqlite3 + curl + jsoncpp + onnxruntime；旧桌面端代码在 `src/legacy/`，不参与构建。

## CLI：`memolink` 八命令

```bash
memolink extract  --user "..." --assistant "..."   # ① 提取候选事实
memolink ingest   "..." --type semantic            # ②③ 消解 + 存储
memolink recall   "..." --top 4 [--type T]         # ④ 类型特化检索
memolink update   <id> "..."                       # 显式更新
memolink remove   <id>                             # 记录级删除
memolink list     [--type T] [--invalid]           # 列举
memolink history  <id>                             # 版本链
memolink stats                                     # 统计
```

## 应用示例：座舱助手

`cockpit_assistant` 是记忆系统驱动的**车载对话应用**，与 `memolink` CLI 共用同一个记忆核——同一套记忆系统既能驱动命令行工具，也能驱动车载助手。一段多轮对话点亮独有机制：

- **SUPERSEDE 版本化**：搬家后地址更新，旧值失效保留、`history` 可回溯
- **类型特化检索**：「上次充电在哪」→ episodic、「座椅加热怎么开」→ procedural
- **多驾驶员治理**：换驾驶员后，他人私人记忆（住址/孩子学校）被拦截，共享记忆（车辆参数）仍可见
- **摄像头多模态观察（Q9）**：座舱帧 → 本地 Qwen3-VL caption → 二次确认 → 以 observed 可信度入库；与口述（asserted）冲突时按可信度裁决（observed 取代 asserted、保留版本链），文字复读不一致则降为 inferred

```bash
make -j8 cockpit_assistant                                    # 构建（需 EDGE=ON + 本地 llama-server）
./cockpit_assistant run ../bench/cockpit_demo_script.json     # 脚本化对话（demo 转录来源）
./cockpit_assistant chat --owner 张三                          # 交互式
```

> 消解/提取有已知误差、治理是访问控制不是加密、caption 误读风险等诚实边界，完整清单见[设计文档 §15](docs/memory_v2_design.md)与 [Q9 方案 §5](docs/q9_multimodal_plan.md)。

## 许可与致谢

- 代码 MIT——见 [`LICENSE`](LICENSE)。
- 模型来源（均为本地推理，零 API 成本）：embedding 用 bge-small-zh-v1.5 ONNX INT8（英文评测用 bge-small-en-v1.5）；消解/提取用 qwen3-4b-q4_k_m（「Checkpoint 500 Merged」微调 checkpoint，非 stock instruct，llama-server）；Q9 caption 用 Qwen3-VL-4B-Instruct Q4_K_M。
- 上游参考 [MIRIX](https://github.com/Mirix-AI/MIRIX)（多类型记忆分类）；旧桌面端第三方代码署名见 `src/legacy/NOTICE`。
- 评测基准 [LongMemEval](https://github.com/xiaowu0162/LongMemEval)（MIT）；demo 与 M4 评测帧来自 Wikimedia Commons（署名见 [docs/frames/ATTRIBUTION.md](docs/frames/ATTRIBUTION.md) 与 `bench/eval/m4_frames.json`）。