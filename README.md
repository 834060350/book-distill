# book-distill · 书本蒸馏

> 把一本有方法论的书，变成 agent 能反复调用的 skill（book-map + SKILL.md + references）。

一个可安装的 **AI 技能（Agent Skill）**：`SKILL.md` + 参考文档 + 示例，适用于 DSH / Claude Code / 任何读取 `SKILL.md` 的 agent。

## 它解决什么

读书笔记看完就忘、金句堆在一起用不上；想要的是"这本书的方法能在我做事时被调用"。市面上的拆书稿是给人听的，不是给 agent 执行的。

## 什么时候用

- "把这本书做成 skill / 蒸馏这本书 / 把书变成 agent 技能 / 读完这本书帮我提炼成能用的东西"
- 给 PDF/EPUB/TXT/MD 或章节文本

## 特性

- 六步：取文本 → 章节地图 → 逐章蒸馏 → 合并去重 → 写 SKILL.md → 评测与版权检查
- 每章卡片：主张 / 框架 / 步骤 / 反例边界 / 可引用句（≤3）
- 交付 book-map.md + 可安装 skill
- 评测表：3 个真实任务 before/after（准确/可执行/简洁/不编造）
- 版权检查：引用 ≤ 全书 1% 且标出处

## 安装

```bash
# 方式 A：复制到 DSH 技能目录（目录名需为 book-distill）
cp -r . ~/.dsh/skills/book-distill
# 方式 B：用 skills CLI（如环境支持）
npx skills add 834060350/book-distill
```

装好后直接说触发词即可；也可以打开 `SKILL.md`，把流程/输出格式/硬规则贴给任意大模型手动使用。

## 示例

| 示例文件 | 内容 |
|---|---|
| `examples/sample-book.md` | 虚构 3 章小书《把一件事做完》 |
| `examples/sample-output.md` | 蒸馏结果：4 个框架 → 1 个 60 行 skill + 评测表 |

## 参考与文件

```
book-distill/
├─ SKILL.md
├─ references/
│  └─ pipeline.md
│  └─ templates.md
├─ examples/
├─ LICENSE
└─ README.md
```

- `references/pipeline.md` — 完整流水线与 prompt 要点
- `references/templates.md` — 章节卡片 / book-map / SKILL 模板

## 边界与注意

- 示例书是虚构的；**真实书的蒸馏尚未跑**（等用户提供书与视频路线）
- 只适合有方法论的书，不适合小说/纯理论
- 不复制原文大段内容

## 相关

- 合集仓库：[834060350/ai-studio-skills](https://github.com/834060350/ai-studio-skills) —— 全部 10 个技能、工作台、演示与需求调研
- 需求来源与调研方法见合集 `docs/`

## License

MIT
