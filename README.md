# Business-AI-Skills

企业办公 AI 技能库（公开库）。任何人都可以查看本仓库及其提交历史。本仓库只保存可审阅的说明、模板和经过批准的本地技能；不保存公司文件、客户数据、账号、API 密钥、Cookie 或任何凭证。

## 首批技能

| 技能 ID | 用途 | 代码执行 | 数据外发 |
| --- | --- | --- | --- |
| business-presentation | PPT 结构、版式与交付检查 | 否 | 否 |
| business-documents | Word 正式文件起草与校对 | 否 | 否 |
| business-spreadsheets | Excel/表格分析与校验 | 否 | 否 |
| business-pdf | PDF 生成与视觉验收要求 | 否 | 否 |
| project-5w2h | 项目计划、责任与风险跟踪 | 否 | 否 |
| business-research | 有来源的商业调研 | 否；联网前须确认 | 仅经确认后 |
| office-automation | 办公自动化需求梳理与安全边界 | 否；生成脚本前须确认 | 否 |

这些技能是本仓库原创的 Markdown 操作规范，不复制第三方源代码。因此本仓库采用 `LICENSE` 中的 MIT 许可。第三方资料的许可、版本和引入规则见 [catalog/APPROVED-SOURCES.md](catalog/APPROVED-SOURCES.md)。

## 重要区别：入库不等于可调用

- **GitHub 入库**：保存、审查和留存版本；本身不会让 ChatGPT、Codex 或 OpenCode 自动拥有技能。
- **Codex 当前环境**：已经带有 PPT、Word、PDF、表格等办公能力；本仓库不会替换或自动安装它们。
- **OpenCode**：把 `opencode/skills/` 下的各目录复制到项目的 `.opencode/skills/`，或复制到全局技能目录后，OpenCode 才能发现并按需加载。

具体安装、验证和卸载方法见 [docs/INSTALLATION.md](docs/INSTALLATION.md)。

## 审核规则

1. 新来源必须写入来源、许可、固定版本或提交号、审核日期和风险说明。
2. 不执行含有下载、上传、外发消息、修改云端数据、读取凭证或自动安装依赖的脚本，除非另行人工审核和明确授权。
3. 提交前进行敏感信息检查；发现 `.env`、密钥、客户导出文件或身份证/护照等敏感文件时，停止提交。公开库中的历史记录也可能长期可见。

