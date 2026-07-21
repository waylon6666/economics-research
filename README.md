# Economics Research

面向经济、金融与管理研究的 Codex 插件。它不提供按主题堆砌的研究配方，而是用证据门槛约束问题构造、测度、比较、推断、结果解释和复现。

## 核心入口

使用 `$econ-research` 开始一项研究。总入口先建立主张、测度、比较和证据四张卡，再将任务路由至文献定位、数据审计、因果识别、Stata 估计、结果审查或证据账本模块。

插件不会读取用户的私有数据，也不会把未核验的日期、变量、文献结论或结果写成事实。

## 本地安装

克隆仓库后，将仓库根目录作为本地 Marketplace 添加到 Codex，再安装 `economics-research` 插件。插件清单位于 [marketplace.json](.agents/plugins/marketplace.json)，实际插件位于 `plugins/economics-research/`。

## 公开边界

仓库仅包含通用工作流、空白模板与公开许可的元数据。不得提交受许可数据、第三方论文和代码、私人文件、本机路径、凭证、日志或未发表结论。详细规则见 [SOURCE_AUDIT.md](plugins/economics-research/SOURCE_AUDIT.md)。

## 许可证

本项目采用 [MIT License](LICENSE)。
