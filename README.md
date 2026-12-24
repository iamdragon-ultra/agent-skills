# agent-skills

我自己的 Agent 技能合集，可直接复制到 Claude / 豆包等 agent 的技能目录使用。

## 技能列表

### interactive-teach — 交互式讲解页

把一个知识点和一道例题做成可拖参数的讲解页：结论条 + 五步卡片 + 滑杆 + SVG 图 + 实时读数。

- 触发：用户说「一步一步教会我」「做成交互式 UI」「拖一下看变化」
- 适用：概率统计、信号与系统、电路、数字电路、算法等「改参数看结果」的理工科知识点
- 参考实现：`interactive-teach/assets/renderer-skeleton.html`（二项分布的正态近似，可直接用浏览器打开）
- 可交互知识点速查：`interactive-teach/references/knowledge-map.md`

## 安装

把技能目录整体复制到你的技能根目录，例如：

```bash
cp -r interactive-teach ~/.claude/skills/
```

豆包：

```bash
cp -r interactive-teach ~/.doubao/agent_mode/workspace/.user_skills/
```

技能在新会话加载后生效。

## 目录约定

每个技能一个文件夹，至少包含 `SKILL.md`（frontmatter: name / display_name / description）；可选 `references/`（知识参考）与 `assets/`（模板、示例）。
