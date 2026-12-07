# REC-8K 细粒度互补计数数据集构建

本目录保存从 REC-8K 构建细粒度、可复核、可互补计数的查询子集的完整一期流水线。流程固定图像和原始指代表达式，在原查询已经选中的目标中寻找可见新增条件，再将目标划分为互补的正集和补集。

对一个根查询 `r` 和新增条件 `p`，最终得到：

- 正查询：原约束 + `p`；
- 补查询：原约束 + `not p`；
- 两侧继承同一张图像、同一个根查询和同一图像级 train/val/test 划分；
- 两侧点集互斥，合并后覆盖根查询的全部去重坐标。

这类标注用于研究查询细化时的实例成员变化，也可为子集间对比学习、互补预测和计数一致性约束提供数据。训练 loss 和模型实现不在本仓库中。

> 本 README 描述的是已完成并可复核的一期正式流程。`step6.5` 相关的纯文本/图文筛选实验属于另一个未接入工作流的实验分支，本目录
> README、正式运行顺序和默认产物均不依赖它。

## 数据集结果

最终导出的细粒度标注包含 **8,305 对互补查询、16,610 条子查询**，覆盖 **3,709 张 REC-8K 图像和 4,982 个原始根查询**。

| 划分     |      图像 | 原始根查询 |    互补对 |   细化查询 |
|----------|----------:|-----------:|----------:|-----------:|
| train    |     2,401 |      3,281 |     5,639 |     11,278 |
| val      |       701 |        908 |     1,412 |      2,824 |
| test     |       607 |        793 |     1,254 |      2,508 |
| **合计** | **3,709** |  **4,982** | **8,305** | **16,610** |

REC-8K 原始标注规模为 8,011 张图像、17,122 条 Image–RE 样本和 286,621 条点记录。本项目复用原图像和点标注，不新增图像。最终子集的正、补两侧分别保存
`subset_polarity=yes/no`，并通过 `complement_caption` 双向关联。

最终标注的主要文件是：

- `anno/annotations.json`：原始 REC-8K 风格标注，只读输入；
- `anno/splits.json`：原始图像级 train/val/test 划分，只读输入；
- `anno/annotations_subset.json`：独立导出的细粒度子集标注；
- `anno/instance_data.jsonl`：按根查询展开的实例表；
- `anno/final_subsets.jsonl`：人工审核和门禁复验后的子集节点；
- `anno/subset_captions.jsonl`：step9 生成并审核的子集表达式记录；
- `anno/step13_final_audit_report.json`：最终审计报告（运行后生成）。

本仓库不包含 REC-8K 图像。使用者必须根据 REC-8K 的原始发布方式准备图像，并遵守 REC-8K、各底层数据源和图像文件的许可条款。

## 文档导航

- [数据集筛选与构建.md](数据集筛选与构建.md)：一期构建方法、门禁、人工审核、导出和复核统计。
- [数据集特点与分布分析.md](数据集特点与分布分析.md)：最终子集的规模、分布、互补关系和训练含义。
- `recsub/`：所有步骤共享的配置、IO、裁剪、词表、模型调用、门禁和审计实现。
- `review/`：多人审核任务、审核状态、审核清单和互补坐标审核记录。
- `tests/`：轻量级工具测试。

论文材料：

- `D:\OneDrive\Pythoncode\rec_paper\CVPR_REC.pdf`
- `D:\OneDrive\Pythoncode\rec_paper\CVPR_REC_SUP.pdf`

论文中的方法名称为 RichREC；论文还描述了利用互补查询关系进行建模的 ConReCount。论文实验和模型代码不属于本数据集构建目录。

## 方法概览

```text
REC-8K annotations.json + splits.json
                 │
                 ▼
step1  展开根查询和实例表
                 │
                 ▼
step2  从已有标注建立属性词表
                 │
                 ▼
step3  三视图开放式属性提取
                 │
                 ▼
step4  短语归一化、词表匹配和候选预算
                 │
                 ▼
step5  固定候选下逐实例 yes/no/unknown 判断
                 │
                 ▼
step6  自动门禁和正/补子集生成
                 │
                 ▼
step7  浏览器人工审核
                 │
                 ▼
step8  汇总审核结果并重新复验门禁
                 │
                 ▼
step9  合成正/补查询短语并做语言检查
                 │
                 ▼
step10 人工选择或编辑最终短语
                 │
                 ▼
step11 导出独立 annotations_subset.json
                 │
                 ▼
step12 审核并处理互补双方的共享坐标
                 │
                 ▼
step13 最终审计和可选清理
```

每个新增条件只独立划分根查询一次。不同条件的正集允许重叠；只有同一条件产生的正集和补集互为互补，不能把不同条件的子集简单相加。

## 环境准备

建议使用 Python 3.10 或更高版本，并从项目根目录运行脚本。

在线路径的核心依赖：

```powershell
python -m pip install openai Pillow tqdm
```

本地 Qwen 路径还需要与 CUDA、PyTorch 版本匹配的：

```powershell
python -m pip install torch transformers accelerate peft bitsandbytes
```

使用向量归一化时，需要准备 Qwen3-Embedding 权重。图片目录、在线模型、本地模型和向量模型均可通过环境变量设置：

```powershell
$env:REC_IMAGE_DIR = "F:/REC-8K/rec-8k/"
$env:REC_EMBEDDING_MODEL = "F:/model/Qwen3-Embedding-0.6B"
$env:REC_LOCAL_MODEL = "F:/model/Qwen3.5-0.8B"
```

在线调用默认使用 Qwen DashScope 兼容接口：

```powershell
$env:REC_PROVIDER = "qwen"
$env:DASHSCOPE_API_KEY = "..."
$env:REC_MODEL = "qwen3.8-flash"
```

也可以选择 DeepSeek 兼容接口：

```powershell
$env:REC_PROVIDER = "deepseek"
$env:DEEPSEEK_API_KEY = "..."
$env:REC_MODEL = "deepseek-flash"
```

所有默认路径、采样参数、门禁阈值和裁剪参数集中在 [`recsub/config.py`](recsub/config.py)。单次试跑优先使用命令行参数覆盖，不要为了小样本实验修改共享默认值。

## 正式流水线

### Step 1：展开实例表

```powershell
python step1_data_preprocess.py
```

输入 `anno/annotations.json`，输出 `anno/instance_data.jsonl`。实例表为每个 `(image, root caption, point)` 分配稳定
`instance_id`，保留类别、原始属性、坐标和层级索引。后续步骤使用它作为统一父点集。

### Step 2：建立属性词表

```powershell
# 为 val/test 根建立全量词表
python step2_build_vocabulary.py --split all

# 为 train 根建立训练词表
python step2_build_vocabulary.py --split train \
  --output anno/attribute_vocabulary_train.json
```

训练根只使用训练标注得到的词表；val/test 根使用全量词表。当前统计为训练词表 714 个条目、全量词表 1,161
个条目。词表条目由类别、维度、取值、相关动词和极性共同确定，不能只用自由文本作为下游标签。

### Step 3：开放式属性提取

在线：

```powershell
python step3_extract_attributes_online.py --sample-per-category 2
python step3_extract_attributes_online.py --sample-per-category 0
```

本地：

```powershell
python step3_extract_attributes_local.py \
  --model-path $env:REC_LOCAL_MODEL \
  --sample-per-category 2
```

每个实例使用三种有固定顺序的视图：带标记的全图、带标记的上下文裁剪和不带标记的细节裁剪。开放式提取阶段不把词表提供给模型，词表只在
step4 归一化时介入。

在线和本地结果分别写入 `anno/extract_result.jsonl` 与 `anno/extract_result_local.jsonl`。中断后可续跑；失败记录应使用
`step3_split_failed_extractions.py` 分离后重试。

### Step 4：归一化和候选预算

```powershell
python step4_normalize_predicates.py
```

多 GPU 归一化可按图片分片运行：

```powershell
$env:CUDA_VISIBLE_DEVICES = "0,1,2,3"
python step4_normalize_predicates_parallel.py
```

该步骤完成开放短语去重、别名归一化、向量匹配、跨记录证据合并和根级候选预算。每个根最多保留 30
个候选，候选顺序优先考虑同类别且有视觉证据的条件，再考虑跨类别条件和词表补选条件。

### Step 5：逐实例三值判断

在线：

```powershell
python step5_judge_predicates_online.py
```

本地：

```powershell
python step5_judge_predicates_local.py \
  --model-path $env:REC_LOCAL_MODEL \
  --model-mode nf4 \
  --batch-size 16
```

模型对每个候选和每个根内实例输出 `yes`、`no` 或 `unknown`。证据不足、遮挡、目标太小、部位不可见或结构化响应失败，都不能被当作
`no`。失败记录使用 `step5_split_failed_judgments.py` 分离。

### Step 6：自动门禁和正/补子集

```powershell
python step6_build_subsets.py
```

默认门禁：

- 两侧已知支持数至少各 2；
- `unknown / parent <= 0.90`；
- `min(yes, no) / parent >= 0.10`；
- 同根不同候选的正集 Jaccard 相似度不超过 0.80；
- 每个根最多保留 3 个新增条件；
- 通过的正集生成一个补集，补集由根点集减去正集得到。

`unknown` 在 step3–step6 不得自动补成 `no`。自动阶段会写入 `anno/fine_grained_subsets.jsonl` 和
`anno/subset_decisions_log.jsonl`，拒绝日志必须保留实际计数和触发门禁。

### 关于 step6.5

`step6.5` 的纯文本兼容性筛选、图文可判性试验和历史规则校准不属于当前正式流水线。本目录本次同步和开源准备不接入这些未完成实验，也不要求它们的缓存、依赖或输出文件。正式流程从
step6 直接进入 step7。

### Step 7：人工审核

首次构建审核条目并启动本地页面：

```powershell
python step7_review_sheet.py
```

按图片范围审核：

```powershell
python step7_review_sheet.py --start 1000 --end 2000
```

多人审核任务：

```powershell
python step7_review_sheet.py --prepare-tasks 9 --images-per-task 1000 \
  --review-dir review
```

审核者需要检查原图、根表达式、新增条件和逐点分组，可以修改 `yes/no/unknown`
、保留或废弃候选。冻结任务目录包含清单、CSV、状态和任务指纹；不要让多个审核进程写入同一个任务目录。

### Step 8：汇总和复验

```powershell
python step8_merge_review_results.py
```

该步骤检查任务完整性，合并多人审核结果，并在人工修正后的三值标签上重新执行支持度、平衡度和同根冗余门禁。审核后仍为 `unknown`
的根内实例按协议进入补集，同时保留原始审核状态和来源。

最终结果写入 `anno/final_subsets.jsonl`，作为 step9 的默认输入。

### Step 9：合成子查询表达式

在线：

```powershell
python step9_compose_captions_online.py --limit 10 --check-fingerprint
python step9_compose_captions_online.py --limit 0 --check-fingerprint
```

本地：

```powershell
python step9_compose_captions_local.py \
  --model-path $env:REC_LOCAL_MODEL \
  --limit 10
```

模型先根据类别、原属性和新增条件合成属性短语，再单独进行语言审核。完整 caption 由代码拼接类别词和属性短语，避免模型改写目标类别。结果写入
`anno/subset_captions.jsonl` 或本地版本文件。

### Step 10：人工确认语言结果

```powershell
python step10_review_captions.py
```

页面只展示失败、`no` 或未完成的条目，并保留模型历次候选。人工可以直接确认历史候选，也可以编辑后保存。人工确认优先于后续模型历史结果。完成后先执行
step11 的 dry-run。

### Step 11：导出独立标注

```powershell
python step11_export_rec8k.py --dry-run
python step11_export_rec8k.py --overwrite
```

输出 `anno/annotations_subset.json`，不会覆盖 `anno/annotations.json`，也不会生成新的 split 文件。每条导出记录包含：

- `class`、`attribute`、`points`、`type`；
- `root_caption`；
- `subset_polarity`：`yes` 或 `no`；
- `complement_caption`：同图同根的互补 caption。

导出前会校验图片级划分、正负 pair 的双向引用、点坐标来源和最终语言审核状态。

### Step 12：互补双方共享坐标审核

```powershell
# 启动审核页面
python step12_review_overlaps.py

# 先预览，不写最终标注
python step12_apply_overlap_reviews.py --dry-run

# 确认后应用，并自动生成备份
python step12_apply_overlap_reviews.py --apply
```

REC-8K 中不同实例 ID 可能对应相同坐标。step12 只处理互补正/补双方的共享坐标，审核后对每个 caption 做精确坐标去重。原始
`annotations.json` 始终只读。

### Step 13：最终审计

```powershell
python step13_final_audit.py
```

审计内容包括：重复坐标、正/补 pair 覆盖、共享点、step8 等价门禁、同图同文本异点集冲突和 caption 关联。只有确认报告后才使用：

```powershell
python step13_final_audit.py --apply
```

`--apply` 仅在存在不通过最终等价门禁的 pair 时备份并删除对应正/补记录，不修改原始 REC-8K 标注。

## 输出格式和不变量

最终子集使用图片到 caption 的嵌套 JSON 结构，新增记录至少包含：

```json
{
  "class": "pen",
  "attribute": "...",
  "points": [[x, y], [x, y]],
  "type": "...",
  "root_caption": "red pen",
  "subset_polarity": "yes",
  "complement_caption": "pen that is red and not ..."
}
```

对每个互补 pair，必须满足：

```text
positive_points ∩ negative_points = ∅
positive_points ∪ negative_points = deduplicated_root_points
len(positive_points) >= 2
len(negative_points) >= 2
```

同一根的不同新增条件可以共享目标点；共享点不表示它们互为补集。下游构造对比样本时，应使用 `root_caption`、`predicate_id`、
`subset_polarity` 和 `complement_caption` 共同判断关系。

## 续跑、失败记录和指纹

step3、step5 和 step9 都支持追加式续跑。每次运行的配置指纹保存在输出旁的 `.run.json` 文件中；正式复跑建议加
`--check-fingerprint`。修改模型、prompt、输入文件、裁剪尺寸、候选预算或采样参数后，应使用新的输出路径或先明确清理旧结果。

失败记录必须与成功记录分开保存：

```powershell
python step3_split_failed_extractions.py --input anno/extract_result.jsonl
python step5_split_failed_judgments.py --input anno/predicate_labels.jsonl
python step9_split_failed_captions.py --input anno/subset_captions.jsonl
```

`fix_jsonl_format.py` 用于修复外部 JSON/JSONL 格式，不是流水线步骤：

```powershell
python fix_jsonl_format.py anno --dry-run
python fix_jsonl_format.py anno
```

## 验证和测试

运行轻量工具测试：

```powershell
python -m unittest discover -s tests -p "test_*.py"
```

建议在发布前按以下顺序验证：

1. `step11_export_rec8k.py --dry-run` 检查输入和导出统计；
2. `step12_apply_overlap_reviews.py --dry-run` 检查共享坐标变更；
3. `step13_final_audit.py` 检查互补覆盖、门禁和文本冲突；
4. 对 `anno/annotations_subset.json` 计算 SHA-256，并把校验值写入发布记录；
5. 检查图片路径、API key、模型权重和临时目录没有被提交。

## 开源发布边界

发布前请确认：

- 代码、配置、文档和最终标注中的路径不包含本机绝对路径；
- API key、模型权重、原始图像和临时缓存不在 Git 中；
- REC-8K 及各底层数据源的许可允许当前分发方式；
- `annotations_subset.json` 的字段说明、统计口径和 SHA-256 已随发布版本固定；
- 论文中的实验结果与当前导出文件版本一致；
- 未接入的 `step6.5` 实验不会被文档误写成正式数据构建步骤。

本项目当前没有在代码中声明新的许可证。发布代码和标注时，应在仓库根目录补充与作者、REC-8K 和底层图像来源许可一致的 LICENSE 和
NOTICE 文件。

## 相关工作和引用

本数据集构建基于 REC-8K 的图像、指代表达式和点标注。使用 REC-8K 时，应同时引用其原始论文和官方数据说明。使用本目录产生的
RichREC 风格细粒度互补标注时，请引用本项目对应论文版本，并在发布时替换为正式的作者、会议和 DOI 信息。

论文材料当前仍包含匿名审稿版本，因此 README 不在此处写入未经确认的作者信息或最终 BibTeX。
