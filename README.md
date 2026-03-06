# reading-cloze-builder

English | [中文说明](README.zh-CN.md)

An OpenClaw AgentSkill for turning article-based markdown templates into structured reading-cloze worksheets.

## What it does

This skill standardizes a five-step workflow:

1. Extract 20 core vocabulary items (B1 or below when possible)
2. Mark all 20 words in the source text with `==word==`
3. Select 10 assessment words with balanced distribution
4. Replace those 10 words with numbered blanks like `1________`
5. Produce a final 10-word highlighted version

## Repository structure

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

## Use cases

- Build English reading worksheets for Chinese learners
- Standardize vocabulary-cloze exercises
- Reuse the same evaluation format across passages
- Package the workflow as a reusable OpenClaw skill

## Included resources

- **SKILL.md**: workflow instructions and quality rules
- **Template asset**: Day_test-style markdown skeleton
- **build_output.py**: deterministic assembler for final markdown output

## Example command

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

## Install in OpenClaw

You can package the skill with OpenClaw's packaging script:

```bash
python3 /opt/homebrew/lib/node_modules/openclaw/skills/skill-creator/scripts/package_skill.py \
  reading-cloze-builder \
  dist
```

Then import or distribute the generated `.skill` archive.

## Notes

- If `group_format_template.md` is missing, the skill falls back to a clean `[Group]` numbered list.
- The semantic selection of words is still done by the agent; the script assembles final output after those choices are made.
