# reading-cloze-builder

[English](README.md) | 中文说明

这是一个 OpenClaw AgentSkill，用来把“文章 + 题目模板”的 Markdown 内容，整理成标准化的阅读挖空训练材料。

## 它能做什么

这个 skill 将流程固定为 5 步：

1. 提取 20 个影响理解的核心词汇（尽量不超过 B1）
2. 在原文中把这 20 个词用 `==词==` 标出来
3. 从这 20 个词里二次筛选 10 个考核词
4. 把这 10 个词按顺序替换成 `1________` 这样的编号空格
5. 再输出一个只高亮这 10 个词的版本

## 仓库结构

```text
.
├── README.md
├── README.zh-CN.md
└── reading-cloze-builder/
    ├── SKILL.md
    ├── assets/
    │   └── day_test_template_v2.md
    └── scripts/
        └── build_output.py
```

## 适用场景

- 给中国学生制作英语阅读训练
- 统一阅读挖空题的出题格式
- 对不同文章复用同一套流程
- 将人工处理流程沉淀为可复用 skill

## 内含资源

- **SKILL.md**：流程说明、筛词规则、质检规则
- **模板文件**：Day_test 风格的 Markdown 空模板
- **build_output.py**：在 Task1-Task5 已经准备好的前提下，自动组装最终输出文件

## 示例命令

```bash
python3 reading-cloze-builder/scripts/build_output.py \
  --template reading-cloze-builder/assets/day_test_template_v2.md \
  --article article.md \
  --group task1.txt \
  --task2 task2.txt \
  --task3 task3.txt \
  --task4 task4.txt \
  --task5 task5.txt \
  --output completed.md
```

## 在 OpenClaw 中打包

可以直接用 OpenClaw 自带脚本打包：

```bash
python3 /opt/homebrew/lib/node_modules/openclaw/skills/skill-creator/scripts/package_skill.py \
  reading-cloze-builder \
  dist
```

运行后会得到一个 `.skill` 包，方便导入或分发。

## 说明

- 如果原模板里引用了 `group_format_template.md` 但没有提供，本 skill 默认回退为清晰的 `[Group]` 编号词表格式。
- 真正“选哪些词”仍然依赖 agent 的语义判断；脚本主要负责把已经完成的 Task 结果稳定拼装成最终 Markdown。
