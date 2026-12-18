# AI 开发与学习指南 · Dev Guides Collection

这是一组可直接阅读的中文指南。内容涵盖 Cursor、Antigravity、Claude Code 辅助开发和 AI 辅助复习。仓库没有应用运行入口，也不需要安装 npm 依赖。

## 从哪一篇开始

| 你想做什么 | 阅读入口 | 使用边界 |
| --- | --- | --- |
| 了解 Cursor 的常用操作、快捷键和工作流 | [Cursor 使用指南](Cursor使用指南.md) | 菜单、订阅和用量以你实际使用的版本为准。 |
| 调整 Antigravity 的工作模式和项目规则 | [Antigravity 优化设置指南](Antigravity优化设置指南.md) | 先在测试项目验证设置，避免把示例直接覆盖到日常项目。 |
| 用 Claude Code 辅助需求拆解、实现和交接 | [编程指南 CC](编程指南CC.md) | 提示词是示例，不是项目实测或发布门禁。 |
| 设计 AI 辅助复习和学习追踪 | [青海高考复习指南 CC](高考复习指南CC.md) | 省情章节讨论的是 2025 年，报考政策以当年考试院公告为准。 |
| 查阅 n8n 工作流数据附表 | [工作流数据集（XLSX）](n8n_workflows_数据集.xlsx) | 这是表格，不是可直接导入或执行的 n8n 工作流。 |

在 GitHub 打开任一指南即可。需要离线查阅时，可下载仓库并用 Markdown 编辑器打开对应文件。不需要登录工具账号来阅读，也不要把密钥、个人材料或内部路径填进公开示例。

## 目录结构与主题索引 / Directory Structure & Topic Index

| 文件 | 类型 | 主题范围 | 适用对象 |
| --- | --- | --- | --- |
| [`Cursor使用指南.md`](Cursor使用指南.md) | Markdown | Cursor 安装、常用操作、快捷键与 AI 编程工作流 | 使用 Cursor 的开发者 |
| [`Antigravity优化设置指南.md`](Antigravity优化设置指南.md) | Markdown | Antigravity 工作模式、规则配置与项目级调优建议 | 使用 Antigravity 的开发者 |
| [`编程指南CC.md`](编程指南CC.md) | Markdown | Claude Code 需求拆解、实现节奏与任务交接实践 | 使用 Claude Code 的开发者 |
| [`高考复习指南CC.md`](高考复习指南CC.md) | Markdown | AI 辅助复习策略、学习追踪与青海 2025 省情参考 | 备考学生与家长 |
| [`n8n_workflows_数据集.xlsx`](n8n_workflows_数据集.xlsx) | Excel 表格 | n8n 工作流参考数据附表（不可直接导入执行） | 自动化工作流调研者 |
| [`SECURITY.md`](SECURITY.md) | Markdown | 安全问题报告渠道与处理说明 | 协作者与安全研究者 |
| [`.github/workflows/repository-hygiene.yml`](.github/workflows/repository-hygiene.yml) | GitHub Actions | 仓库卫生检查（README、SECURITY、敏感文件拦截与许可检查） | 维护者与贡献者 |
| [`LICENSE`](LICENSE) | Text | MIT 开源许可证全文 | 所有使用者 |

## 使用与导航指南 / Usage & Navigation

本仓库是纯文档与参考数据集，无构建或运行命令。在线可直接点击上表阅读；本地检索和离线查阅可运行：

```bash
git clone https://github.com/shengdabai/Dev-Guides-Collection.git
cd Dev-Guides-Collection

# 按关键词在全部中文指南中检索（任选其一）
grep -rn "关键词" *.md
```

## Start here

This is a documentation collection, not a Node.js app. Open the Chinese-language [Cursor guide](Cursor使用指南.md), [Antigravity guide](Antigravity优化设置指南.md), [Claude Code workflow guide](编程指南CC.md), or [Qinghai AI study guide](高考复习指南CC.md). The study guide includes a historical 2025 policy section. Check the current exam authority notices and your actual software version before acting on time-sensitive examples. The [XLSX dataset](n8n_workflows_数据集.xlsx) is a reference table, not an executable workflow.

## 维护与安全

文档修改前检查相对链接。涉及菜单、模型、价格或报考政策时，在对应版本或官方公告复核。仓库的 Repository Hygiene 工作流（[`.github/workflows/repository-hygiene.yml`](.github/workflows/repository-hygiene.yml)）只检查仓库结构与敏感文件，不验证这些外部事实。

由 [Tony Sheng](https://github.com/shengdabai) 维护。安全问题按 [SECURITY.md](SECURITY.md) 报告。

## 许可 / License

本项目采用 [MIT License](LICENSE) 开源许可。
