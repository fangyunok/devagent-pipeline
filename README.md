# DevAgent Pipeline · 从需求到代码评审的失败追踪

[![CI](https://github.com/fangyunok/devagent-pipeline/actions/workflows/ci.yml/badge.svg)](https://github.com/fangyunok/devagent-pipeline/actions/workflows/ci.yml)
![Python](https://img.shields.io/badge/python-3.10%20%7C%203.11%20%7C%203.12-blue)

**同样是测试失败，该改需求解析，还是改生成的代码？** 四个 Agent 依次解析需求、生成代码、执行测试、评审变更。每一步都保留输入或产物，便于回看一条需求从哪一步开始偏离预期。

[评测报告](reports/latest/report.md) · [任务与断言](data/eval_tasks.jsonl) · [执行记录](reports/latest/traces.json) · [归因规则](src/devagent/eval/attribution.py) · [知识库候选](reports/latest/knowledge_candidates.md)

## 从两次失败看归因

[内置离线后端](src/devagent/llm.py)通过规则模拟模型的常见错误。仓库报告中的 8 条开发任务有 6 条达到预期。另两条都在测试阶段触发断言，原因各不相同。

| 任务 | 执行记录 | 优先排查 |
| --- | --- | --- |
| [DEF-003](data/eval_tasks.jsonl#L3) 要求写操作留痕 | [任务卡](reports/latest/traces.json#L92-L138)将 `requires_audit_log` 设为 `false`。写入后审计日志为空，评审也没有指出遗漏。 | **需求解析**。模拟后端只识别“审计”，漏掉了“留痕”。 |
| [QA-005](data/eval_tasks.jsonl#L5) 要求 TTL 为 0 时立即过期 | [任务卡](reports/latest/traces.json#L187-L234)保留了边界条件，但实现只处理正数 TTL，导致 `get("z")` 仍返回旧值。 | **代码生成**。检查过期时间的分支和边界测试。 |

[归因模块](src/devagent/eval/attribution.py)先检查预期的审计要求和目标模块，再看测试结果和评审决策。这些规则给出排查起点，遇到新任务仍需结合具体断言和执行记录判断。

## 离线回放

Python 3.10+ 即可运行仓库自带的演示，无需模型密钥或第三方依赖。测试阶段会实际执行代码，默认使用本机子进程，仅用于可信任务。

```bash
git clone https://github.com/fangyunok/devagent-pipeline.git
cd devagent-pipeline
python scripts/run_eval.py --backend mock --explain 5 --out-dir reports/local
```

打开 `reports/local/report.md`，查找 `DEF-003` 或 `QA-005`。命令显式指定输出目录，保留 [`reports/latest/`](reports/latest/) 下的参考结果。

| 想看什么 | 仓库中的对应文件 |
| --- | --- |
| 指标、失分样例和失败归因 | [report.md](reports/latest/report.md) |
| 运行配置、阈值、通过与否 | [summary.json](reports/latest/summary.json) · [metrics.json](reports/latest/metrics.json) |
| 逐任务的任务卡、生成代码、执行结果与评审意见 | [traces.json](reports/latest/traces.json) |
| 按任务 ID 查找阶段事件与耗时 | [trace.jsonl](reports/latest/trace.jsonl) |
| 供人工审核的改进建议 | [knowledge_candidates.md](reports/latest/knowledge_candidates.md) |

## 四个阶段如何衔接

[`DevPipeline.run_task`](src/devagent/pipeline.py) 按顺序调用四个 Agent。`expected_card` 和 `expected_issues` 留给评测器使用。

| 阶段 | 处理方式 | 产物 |
| --- | --- | --- |
| [需求解析](src/devagent/agents/requirement.py) | 结合原始需求、缺陷单或历史变更与检索到的文档，提取目标模块和验收条件 | `TaskCard` |
| [代码生成](src/devagent/agents/coder.py) | 结合任务卡、原文与项目规范生成文件，记录检索到的文档 ID | `CodeChange` |
| [测试执行](src/devagent/agents/tester.py) | 在执行器中运行生成代码和任务自带的 Python 断言 | `TestReport` |
| [代码评审](src/devagent/agents/reviewer.py) | 对照任务卡和规范给出问题类别、位置、理由及放行决定 | `ReviewReport` |

**执行边界**　测试先于评审。默认的[子进程执行器](src/devagent/sandbox.py)有超时控制，未强制限制内存，也无法为不可信代码提供充分隔离。Docker 后端会禁用容器网络，设置内存和进程数限制。若找不到 `docker` 命令，它会回退到本机子进程。运行不可信输入或真实模型生成的代码前，请准备独立的受控环境并确认实际执行后端。

## 如何理解参考结果

以下数据来自已保存的 [`mock` 运行摘要](reports/latest/summary.json)。模型响应由规则生成，测试由 Python 执行。数字用于说明[评分算法](src/devagent/eval/metrics.py)如何区分不同环节的错误，不能据此判断线上模型表现。

| 评测层 | 数据范围 | 参考结果 |
| --- | --- | --- |
| 结构化输出（Model） | [8 条开发任务](data/eval_tasks.jsonl)与 [6 条额外探针](data/model_probes.jsonl)的任务卡 | 字段级 Precision、Recall、F1 均为 0.8571。命中 12，误报 2，漏报 2。应弃答的 3 条用例均未违规。 |
| 执行与评审（Harness） | 8 条完整开发任务 | 测试通过 6/8，评审放行或拦截判断正确 7/8，端到端成功 6/8。评审 Precision 为 1.0000，Recall 为 0.6667。 |
| 文档检索（Retrieval） | [8 条标注查询](data/retrieval_queries.jsonl)与 [3 篇文档](knowledge_docs/) | Recall@3 为 1.0000，MRR 为 0.8750。 |

- **字段级统计**汇总所有样本的字段。多出的 `extra.user_id` 和 `extra.admin` 分别计为误报。若同一字段值错误，同时计一次误报和一次漏报。
- **端到端成功**要求测试通过，且评审的放行或拦截决定符合预期。若样本要求拒绝该变更，成功拦截也可计为正确决策。
- **检索范围**只有 3 篇文档，取前 3 篇会覆盖整个知识库。新报告增加首位命中率 Hit@1 和衡量相关文档整体排名的 nDCG@k。MRR@k 计算前 k 篇中首个相关结果的排名倒数，未命中计 0。可在输出目录的 `retrieval_cases.json` 逐条查看标注和实际排名。

## 对比一次改动

```bash
# 对比仓库保存的结果，输出到单独目录
python scripts/run_eval.py --baseline reports/latest/summary.json --out-dir reports/candidate --fail-on-regression

# 单独检查端到端成功率，0.80 高于示例中的 0.75，预期以 1 退出
python scripts/run_eval.py --threshold e2e_success_rate=0.80 --out-dir reports/strict --fail-on-regression
```

[评测门禁](src/devagent/eval/gate.py)检查八项默认最低阈值。指定 `--threshold` 会替换默认阈值集合，需要多项时可重复传入。启用 `--baseline` 后，模型和执行指标还会与历史结果逐项比较，默认允许 0.02 的绝对波动。检索指标单独列在报告中。`--fail-on-regression` 使阈值或基线检查失败时返回退出码 1。

## 检索和知识库维护

[知识库](src/devagent/knowledge.py)读取模块地图、编码规范和 FAQ，以英文标识符和中文二元组分词。[索引](src/devagent/retrieval.py)将词频映射到 256 维向量，归一化后按余弦相似度排序。安装 `python -m pip install -e ".[faiss]"` 后可自动使用 FAISS 的 `IndexFlatIP`，两种后端共享同一套编码。

当前索引对 UTF-8 编码的词元使用 CRC32 分桶，跨进程复现时无需设置 `PYTHONHASHSEED`。上表引用的历史报告使用 Python 内置 `hash()`，排名可能与新结果不同。

### 用不同措辞检查检索排名

[12 条改写查询](tests/fixtures/retrieval_paraphrases.jsonl)覆盖编码规范、历史问题和模块归属，每类 4 条，每条标注 1 篇直接回答问题的文档。下面的命令只更换检索标注，开发任务和模型探针保持不变。

```bash
python scripts/run_eval.py --retrieval-queries tests/fixtures/retrieval_paraphrases.jsonl --retrieval-k 2 --out-dir reports/paraphrases
```

用 Python 3.12 和标准库索引回放，首位命中 **7/12**，前两位命中 **11/12**，MRR@2 为 **0.7500**，nDCG@2 为 **0.7936**。例如，[第 11 条查询](tests/fixtures/retrieval_paraphrases.jsonl#L11)询问新组件应如何填写归属字段，答案在[模块地图](knowledge_docs/module_map.md)，但前两位返回了 FAQ 和编码规范。这组小样本便于定位检索失误，不能据此推断线上命中率。

```bash
# 单独生成检索标注集，保留原始评测数据
python scripts/build_retrieval_set.py --input data/raw_corpus_example.jsonl --out reports/local/retrieval_queries.jsonl

# 使用原有评测集，缩小检索范围
python scripts/run_eval.py --retrieval-k 1 --out-dir reports/top1
```

[清洗脚本](scripts/build_retrieval_set.py)从[原始语料示例](data/raw_corpus_example.jsonl)提取查询和相关文档 ID，跳过空文本或缺少 `relevant` 标注的记录。评测自建数据时，在同一目录放入 `eval_tasks.jsonl`、`model_probes.jsonl` 和 `retrieval_queries.jsonl`，再用 `--data-dir` 指向该目录。

本次报告把两次开发任务失败和两条多余字段记录去重后整理为 [3 条知识库候选](reports/latest/knowledge_candidates.md)。可以人工审核后更新 [FAQ](knowledge_docs/faq.md) 并重新评估检索排名。模拟后端按固定规则响应，修改文档能否改善真实生成质量还需另做模型对照实验。

## 可选模型与运行配置

[模型客户端](src/devagent/llm.py)支持 OpenAI 兼容端点，对超时、HTTP 429 和部分服务端错误执行指数退避重试。在受控环境中配置 `OPENAI_API_KEY`、`OPENAI_BASE_URL`、`OPENAI_MODEL` 后，可运行以下 Bash 命令。调用会向该端点发送任务、文档或生成代码，可能产生费用。

```bash
DEVAGENT_SANDBOX_BACKEND=docker python scripts/run_eval.py --backend openai --out-dir reports/model
```

[配置模块](src/devagent/config.py)按默认值、环境变量、显式参数的顺序读取配置。[命令行入口](scripts/run_eval.py)默认指定 `--backend mock` 和仓库内的 `knowledge_docs/`，切换时请用 `--backend` 或 `--knowledge-dir`。

| 环境变量 | 默认值 | 用途 |
| --- | --- | --- |
| `DEVAGENT_LLM_MAX_RETRIES` | 3 | 最多重试次数 |
| `DEVAGENT_LLM_TIMEOUT` | 120 | 单次请求超时秒数 |
| `DEVAGENT_LLM_BACKOFF` | 1 | 退避初始秒数 |
| `DEVAGENT_LOG_LEVEL` | INFO | 日志级别 |
| `DEVAGENT_TRACE` | true | 记录阶段事件至 `trace.jsonl` |
| `DEVAGENT_SANDBOX_BACKEND` | subprocess | 执行后端，可选 `docker` |
| `DEVAGENT_SANDBOX_TIMEOUT` | 10 | 执行超时参数（秒） |
| `DEVAGENT_SANDBOX_MAX_MEMORY_MB` | 256 | Docker 容器内存上限（MB） |

## 测试与后续计划

```bash
python -m pip install -e ".[dev]"
python -m pytest -q
```

[测试集](tests/)覆盖字段计分、失败归因、执行器、检索、配置和门禁。[GitHub Actions](.github/workflows/ci.yml) 配置了 Ruff、mypy、Python 3.10–3.12 测试矩阵、离线阈值检查与 FAISS 检索验证。

后续计划包括扩充真实任务与检索语料、比较多路召回和重排、支持多文件变更与增量评审，并将固定历史基线接入 CI。
