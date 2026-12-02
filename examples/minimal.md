# 最小调用示例（合成数据，非正式案例结果）

本例仅说明输入、调用方式和输出接口。所有名称、数值和文件均为明确构造的合成材料，不代表真实研究、官方测试案例或平台结果。

## 输入

`/input/case.json`：

```json
{
  "case_id": "synthetic-demo-001",
  "output_contract": {
    "result": "string",
    "sources": "array",
    "status": "string",
    "uncertainty": "array",
    "change_records": "array"
  }
}
```

`/input/task.md`：

```text
依据给定配置和运行日志，用中文撰写简洁的实验章节，并给出复现清单。
```

`/input/demo.yaml`：

```yaml
dataset:
  name: DemoCells
  version: synthetic-v1
  split: [70, 15, 15]
train:
  epochs: 20
  batch_size: 8
  optimizer: Adam
  learning_rate: 0.001
evaluation:
  metric: accuracy
```

`/input/run.log`：

```text
command=python train.py --config demo.yaml
repetitions=3
hardware=CPU
```

## 调用

将以上文件作为科研材料，请求“读取事实底稿，完成实验章节写作，保留来源并列出需要作者确认的复现缺口”。Agent 按 `SKILL.md` 读取实际文件、建立工作证据台账，先保存主稿，再完成复现清单和结构化结果。

## 示意主产物

`/app/output/methods_and_experiments.md`：

```markdown
## 实验设置

本合成示例使用 DemoCells 数据集（版本 synthetic-v1），按 70%、15% 和 15% 划分训练集、验证集和测试集。模型采用 Adam 优化器训练 20 个 epoch，批大小为 8，学习率为 0.001；评价指标为准确率。上述设置来源于 demo.yaml 的 dataset、train 和 evaluation 字段。

运行日志记录的命令为 `python train.py --config demo.yaml`，重复次数为 3，硬件为 CPU。现有材料未提供随机种子，因此数据划分与训练的随机性控制仍需作者确认；在确认前，本示例不声明结果可确定性复现。
```

`/app/output/reproduction_checklist.md`：

```markdown
| 项目 | 当前证据 | 来源 | 状态 |
|---|---|---|---|
| 数据版本与划分 | DemoCells，synthetic-v1；70%/15%/15% | S01：`demo.yaml:dataset` | ready |
| 训练命令 | `python train.py --config demo.yaml` | S02：`run.log:command` | ready |
| 重复次数与硬件 | 3 次；CPU | S02：`run.log:repetitions,hardware` | ready |
| 随机种子 | 所给配置和日志均未报告；影响划分与训练的确定性复现 | S01–S02；CF01 | confirm |
```

## 示意结构化结果

`/app/output/result.json` 遵循本例给定的原始字段；它不是通用官方 schema：

```json
{
  "case_id": "synthetic-demo-001",
  "result": "methods_and_experiments.md；另附 reproduction_checklist.md",
  "sources": [
    {
      "source_id": "S01",
      "path": "/input/demo.yaml",
      "locator": "dataset, train, evaluation",
      "supports": ["F001", "F002", "F003"]
    },
    {
      "source_id": "S02",
      "path": "/input/run.log",
      "locator": "command, repetitions, hardware",
      "supports": ["F004", "F005", "F006"]
    }
  ],
  "status": "partial",
  "uncertainty": [
    {
      "confirmation_id": "CF01",
      "kind": "material_missing",
      "description": "配置和日志均未提供随机种子。",
      "checked_sources": ["S01", "S02"],
      "affects": "数据划分与模型训练的确定性复现",
      "author_action": "请确认各次重复实验的随机种子及其设置方式。"
    }
  ],
  "change_records": [
    {
      "change_id": "CH01",
      "artifact": "methods_and_experiments.md",
      "location": "实验设置",
      "change_type": "created",
      "before": null,
      "after": "依据配置和日志创建实验设置段落，并显式保留随机种子缺口。",
      "reason": "满足实验章节写作与可核验性要求",
      "evidence": ["F001", "F002", "F003", "F004", "F005", "F006"]
    }
  ]
}
```

此处的 `partial` 仅由合成材料中明确设置的随机种子缺口导致；正式执行时必须根据实际合同和证据重新判断。
