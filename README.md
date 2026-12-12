# SX-bianjuAI-skill
# 通用小说—剧本工作流

把中文小说原文、章节梗概或已有知识库，整理为可核验的 Canon、可表演剧本和导演交接事实源。

它适合：

- 从零建立小说改编短剧项目；
- 让 Agent 自动拆解一篇你不想先阅读的小说；
- 整理角色、世界观、道具、地点、能力和时间线；
- 将小说改为适合表演、分镜和 AI 视频制作衔接的剧本；
- 管理跨章节的服装、伤势、道具、人物关系与知情状态。

## 核心原则

原文 → 候选拆解 → 已确认 Canon → 章节事实包 → 剧本 → 导演交接

Agent 可以自动阅读和归类原文，但不会把猜测伪装成事实。原文明确内容、推断内容、冲突内容和待确认项会被分开记录。

## 快速开始
(首次使用请先阅读NEW-SXskill(BianJu)26-11-30/portable-novel-screenplay-workflow/references/first-use-guide.md 文件)

1. 将 assets/project-workspace-template/ 复制到你的项目根目录。
2. 将小说原文放入 source/chapters/（章节）。
3. 填写项目根目录的 project-config.json。
4. 填写 screenplay-context/（剧本上下文）中的 source-manifest.json。
5. 在支持 Skills 的 Agent 中调用本 Skill。

## 自动拆解小说

如果你不想先阅读小说原文，可以直接对 Agent 说：

~~~text
请使用本 Skill 自动拆解 source/chapters/ 中的小说原文。
我不先阅读原文。请先生成阅读替代摘要、章节清单、角色/地点/道具候选、时间线、规则候选和待确认问题；
不要把推测直接写入 Canon，等我确认后再入库。
~~~

Agent 会先在 screenplay-context/intake-reports/（拆解报告）生成候选报告。你只需要审核摘要和待确认问题；确认后，明确事实才会写入 canon/（正典/正式设定）。

## 目录概览

| 目录 | 用途 |
| --- | --- |
| source/（来源） | 放小说正文和未定笔记。 |
| canon/（正典/正式设定） | 放已经确认、后续必须遵守的故事事实。 |
| production-assets/（制作资产） | 放角色、场景、道具、风格等稳定制作说明。 |
| screenplay-context/（剧本上下文） | 放拆解报告、事实包、连续性、审计和导演交接资料。 |
| deliveries/（交付物） | 放最终剧本和其他正式成品。 |

## 文档

- 详细操作：references/first-use-guide.md
- 工作区结构：references/workspace-layout.md
- Canon 字段：references/canon-content-spec.md
- 章节事实包：references/fact-pack-spec.md
- 场次规则：references/scene-contract.md

## Skill 文件

- SKILL.md：Agent 使用的正式工作流规则，请勿改名为 README。
- README.md：给 GitHub 访客和人类使用者的项目首页。

## 许可证

发布前，请在本目录加入 LICENSE 或 LICENSE.md，并填写著作权人、允许使用范围和禁止行为。若希望他人可使用但不得转售、再发布或冒充原创，请使用自定义个人使用许可，不要选择 MIT License。

