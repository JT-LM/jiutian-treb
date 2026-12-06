# 贡献指南（CONTRIBUTING.md）

> 说明：本文件由外部贡献者起草，基于仓库现有代码结构整理；具体贡献流程以维护者确认为准。

感谢关注 TReB（Table Reasoning Benchmark）！本指南基于仓库现有结构，说明如何参与贡献。

## 仓库结构速览

```
├── config/                  # 评测配置示例（config_example.json）
├── src/
│   ├── run_eval.py          # 评测入口（--run_step reason / judge 两阶段）
│   ├── llm/vllmcaller.py    # 模型调用（基于 vLLM）
│   ├── reason/              # 三种推理模式：TCoT / PoT / ICoT
│   ├── judge/               # 评测指标：BLEU / ROUGE / EM / LLM-as-a-judge 等
│   ├── sample_format/       # 样本格式定义
│   └── util/                # 文件操作等工具（含 is_safe_path 路径校验）
└── docs/                    # 仅 GitHub 侧：提交指南与榜单页面
```

## 如何接入新模型

模型接入通过 vLLM 完成（见 `src/llm/vllmcaller.py`），无需修改代码：

1. 按 README「Step 2」编写评测配置 JSON，在 `model_config` 中填写推理模型与判分模型的名称、本地路径、GPU 卡号与上下文长度；
2. 在 `dataset_config` 中为每个数据集选择推理模式（`TCoT_md` / `TCoT_html` / `PoT` / `ICoT`）与评测指标（`BLEU` / `ROUGE` / `EM` / `LLM_score` 等）；
3. 参考 `config/config_example.json`，其中包含全部 26 个任务的完整配置示例。

注意：`vllmcaller.py` 当前以 `trust_remote_code=False` 加载模型；如需加载含自定义代码的模型，请自行评估安全性后修改。

## 如何运行评测

```bash
cd src
# 阶段一：模型推理
python -u run_eval.py --config "your-config-file.json" --run_step "reason"
# 阶段二：答案评测
python -u run_eval.py --config "your-config-file.json" --run_step "judge"
```

结果保存在 `eval_output/{version}/{model_name}/{mode}--{dataset}--round{n}--judge.jsonl`，逐行 JSON 中的 `judge_scores` 字段为各项得分。

## 如何向榜单提交结果

榜单提交走独立流程（与代码 PR 无关）：数据集从 ModelScope 下载，提交格式与邮箱见 GitHub 侧 `docs/Submission Guidelines.docx` 与 `docs/submit_demo.jsonl`（JSONL 每行含 `id` / `model_name` / `generation` / `pred_answer` 四个字段，`id` 必须与测试集一致）。

## 如何贡献代码

欢迎以下类型的贡献：

- **修复 Bug**：如评测指标计算、样本解析（`src/result_parsers/`）、路径校验等问题；
- **补充文档**：README 未覆盖的使用细节；
- **新功能**：如新的推理模式适配、新的评测指标。新增指标建议在 `src/judge/` 下按现有 `*_judger.py` 的结构实现，并在 `run_eval.py` 的 `RunConfig.metrics` 中注册。

### PR 约定

- PR 描述请使用中文，说明改动动机、改动范围与验证方式；
- 涉及评测逻辑的改动，请附上实际运行结果（如修改前后的指标输出对比）；
- 请勿在 PR 中包含数据集文件、模型权重或评测输出的大段内容。

## 其他

- 项目基于 Apache 2.0 协议开源，提交即表示同意以同一协议授权；
- README「Note」一节的安全边界声明（代码执行器仅基础防护、仅供学术研究）对贡献同样适用。
