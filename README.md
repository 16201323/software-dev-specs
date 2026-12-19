# software-dev-specs · 个人软件开发规范

面向 Codex 的跨平台开发技能。适合从零开发个人工作和生活工具，也适合为已有项目补齐中文交互、日志、打包或发布流程。小改动只执行相关阶段。

## 安装

在 Codex 中发送下面这句话，使用 GitHub 仓库中的技能子目录。

> 使用 $skill-installer 将 https://github.com/16201323/software-dev-specs/tree/main/software-dev-specs 安装到全局技能目录。

也可以下载仓库，将内层的 `software-dev-specs/` 文件夹复制到 `$CODEX_HOME/skills/`（默认 `~/.codex/skills/`）。最终应能找到 `skills/software-dev-specs/SKILL.md`。已安装时先核对本地修改，避免覆盖自定义内容。

## 使用示例

在下一轮对话中输入：

> $software-dev-specs 帮我设计一个离线批量重命名工具，运行在 Ubuntu 上，先梳理需求，暂时不要写代码。

> $software-dev-specs 为现有 Windows 应用增加“关于与更新”页面，只手动检查，不在启动时联网。

## 工作方式

1. 创建或维护项目的 AGENTS.md，沿用同一套源码和 Git 历史。
2. 根据已有信息补齐必要需求，按入口筛选 [22 项通用功能](software-dev-specs/references/common-features.md)。
3. 选择适合项目规模的架构，检查开发、构建和测试环境，设计交互。
4. 以最小必要改动实现功能，保留中文注释、运行日志与数据保护。
5. 按修改范围验证，明确区分实际测试和未验证内容。
6. 按目标平台打包。提交、推送源码、创建标签和发布分别遵守授权。

新建项目或目标明显变化时使用 `brainstorming`。新增或重新设计界面时使用 `ui-ux-pro-max`。这两个技能需要另行安装。同名技能优先全局版本，两处均不可用时询问加载范围。

完整规则见 [SKILL.md](software-dev-specs/SKILL.md) 和 [专题目录](software-dev-specs/references/)。本仓库提供技能文件，无需编译。
