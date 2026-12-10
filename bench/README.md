# bench/ — 基准与评测脚本一览

> 数字均由仓库内程序在 **Jetson Orin（dog）实跑**生成。测量纪律与踩坑记录保留在各脚本头 docstring。
> 结论落点：F1–F3 见 [../docs/orin_edge_plan.md](../docs/orin_edge_plan.md) §6；Q2/Q4 见 [../docs/memory_v2_design.md](../docs/memory_v2_design.md) §5/§6；Q9 M4 见 [../docs/q9_multimodal_plan.md](../docs/q9_multimodal_plan.md) §8.7。

## 脚本一览

| 脚本 | 用途 | 输入 → 输出 | 标注 |
|---|---|---|---|
| `tokenizer_parity.py` | P2 对拍参照：HF tokenizers 编码同一批字符串，供 C++ 自写 WordPiece 逐 token 比对（`test_tokenizer_parity`） | tokenizer.json + `parity_strings.txt` → 每行 token id 序列（stdout） | canonical（对拍参照侧） |
| `embed_parity.py` | P2 对拍参照：Python onnxruntime 算 embedding，供 C++ ONNX INT8 余弦比对（`test_embed_parity`） | tokenizer.json + model.onnx + strings.txt → L2 归一化向量（out.txt） | canonical（对拍参照侧） |
| `calibrate_thresholds.py` | Q2 阈值标定：按期望动作分组测 top-1 相似度分布，从实测推导 θ_new / θ_dup（不拍脑袋） | tokenizer.json + model.onnx + `eval/resolve_scenarios.json` → 分组相似度分布（stdout） | canonical |
| `extract_eval.py` | Q4 提取评测：本地 4B 受约束 JSON 提取的答案查全 + 编造率（LongMemEval `has_answer` 金标，低落地率样本人工核验） | longmemeval_oracle.json + 本地 llama-server → 逐题/汇总指标（stdout） | canonical |
| `eval/m4_eval.py` | Q9 M4 caption 可靠性：14 帧 Commons 真实图的关键字段命中（M4b）+ 编造核验（M4a），V4 prompt、640 长边、temperature=0 | `eval/m4_frames.json` + VLM llama-server → 逐帧结果 JSON（归档于 `eval/m4_results.json`） | canonical |
| `bench_embed.py` | F1：bge-small-zh FP32 vs INT8 的延迟 / 内存 / 余弦对比（独立子进程测 RSS、模型大小含 external data） | ONNX 模型目录 → f1_embed.json（归档于 `results/`） | 历史（Python 原型期；输出路径按当时布局，结论已沉淀 docs） |
| `bench_retrieval.py` | F2：numpy 暴力 vs faiss 精确 / HNSW / IVF 的规模实验（回答「端侧记忆量级要不要 ANN」） | 带簇结构合成向量（N=1k/10k/100k）→ f2_retrieval.json（归档于 `results/`） | 历史（Python 原型期） |
| `compare_topk.py` | P4：对比两次检索评测的 top-k 命中集合与顺序（INT8 vs FP32，余弦高≠排序不翻转） | 两份评测结果 JSON → 集合/顺序差异（stdout） | 历史（P 阶段） |

## 数据与结果目录

| 目录 / 文件 | 内容 |
|---|---|
| `corpus/` | 三域种子语料（cockpit / robot / av；手写合成、标注自给，证明「换域不改代码」） |
| `eval/` | 评测场景集：`resolve_scenarios.json`（Q2 30 场景）、`authority_scenarios.json`（Q9 M2 18 冲突场景）、`typed_retrieval(_v2).json`（Q3）、`m4_frames.json`（Q9 14 帧，含真值/许可证/作者）、`*_eval.json`（三域检索标注） |
| `results/` | 实测结果归档：f1/f2/f3（原型期）+ 三域 INT8/FP32 检索评测 |
| `data/` | 外部数据（**已 gitignore，按需下载**）：LongMemEval + 英文模型 `models-en/`（bge-small-en-v1.5 INT8） |
| `cockpit_demo_script.json` / `cockpit_demo_store.json` | 座舱 demo 的脚本化对话与种子库（线上转录的来源，见 [../docs/cockpit_demo_transcript.md](../docs/cockpit_demo_transcript.md)） |
| `parity_strings.txt` | 对拍字符串集（zh/en/混排/标点/emoji/ja/ko） |