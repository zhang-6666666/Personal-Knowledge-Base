---
title: Obsidian 技能使用指南
tags:
  - 工具/Obsidian
---

# Obsidian 技能使用指南

换电脑时，完整克隆这个仓库，在 Codex 中把包含 `AGENTS.md` 的目录打开为项目。手动复制时也要保留隐藏目录 `.agents/skills/`。在项目里新开对话，输入 `$` 查看可用技能。

试试这条只读指令，检查 [[学科知识地图.canvas|学科知识地图]] 能否正常引用其他白板。

> 用 $json-canvas 检查学科知识地图中的连线和双链，列出失效的链接，不修改文件。

## 按任务选技能

| 想做的事 | 在 Codex 里输入 | 本机条件 |
| --- | --- | --- |
| 整理概念笔记、双链和标注 | `$obsidian-markdown` | 能访问库文件 |
| 编辑白板节点、分组和连线 | `$json-canvas` | 能访问库文件 |
| 给数据库添加筛选或公式 | `$obsidian-bases` | 能访问库文件 |
| 查询当前库、调用插件命令 | `$obsidian-cli` | 打开桌面端并启用内置命令行 |
| 从网页提取正文 | `$defuddle` | 安装 Defuddle 命令行工具 |
| 根据模板批量生成笔记 | `$knap` | 安装 Knap 命令行工具 |
| 在无桌面环境使用 Sync 或 Publish | `$obsidian-headless` | 安装 Obsidian Headless 并订阅相应服务 |

## 换设备后

前三项可以直接处理本地文件。需要控制桌面端时，按 [Obsidian CLI 中文指南](https://obsidian.md/zh/help/cli) 启用命令行，再用 `obsidian help` 检查。

> [!important] Git 同步单独配置
> 本库的 `.obsidian/` 不随 Git 迁移。新设备要延续每小时同步，请配置自己的 GitHub 身份和仓库访问权限，安装并启用 Obsidian Git。在 Git 的 Automatic 页面把 Auto commit-and-sync interval 设为 `60` 分钟，保持提交与推送共用一个间隔。同步期间保持该库打开。使用 Git 时，无需为此另开 Obsidian Sync。

本库随附 [Obsidian Skills 1.2.4](https://github.com/obsidianmd/obsidian-skills/tree/43d0e1faa2c671b07264cfd5e2406d6f5745eba5/plugins/obsidian/skills) 的七个技能和参考文件。许可证在 `.agents/skills/LICENSE`。更多说明见 [Obsidian 中文帮助](https://obsidian.md/zh/help/connectors) 和 [Codex 项目技能文档](https://developers.openai.com/codex/skills/)。
