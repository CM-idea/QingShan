<div align="center">

# 青衫输入法

**留得青衫在，不怕没柴烧。**

[![License: GPL-3.0](https://img.shields.io/badge/license-GPL--3.0-blue.svg)](./LICENSE)

青衫输入法（Qingshan IME）是一个中文输入法项目，目标是整合「水杉输入法」与「青简输入法」两套开源实现的源码，以统一、现代化的界面呈现。

</div>

## 简介

中文输入法生态中存在许多长期维护、功能扎实的实现，但界面与交互往往停留在较早的设计风格上。青衫输入法希望在不牺牲输入体验的前提下，将成熟实现的输入能力与更符合当下习惯的界面结合起来。

具体而言，本项目关注三件事：

- **源码整合**：以水杉输入法与青简输入法为基础，梳理并合并两套实现的代码，形成单一、可维护的基线。
- **界面现代化**：重做候选窗、状态栏、设置界面等用户可见部分，提升可读性与一致性。
- **许可合规**：以 GPL-3.0 发布，并在合入上游代码时逐一确认其许可证兼容性。

## 当前进度

| 阶段 | 状态 |
| --- | --- |
| 项目定位与规划 | 已完成 |
| 上游源码梳理与许可证确认 | 进行中 |
| 代码合入 | 未开始 |
| 界面重设计 | 未开始 |
| 可用构建 / 首个版本 | 未开始 |

上表反映的是仓库的真实进展。在代码合入之前，本项目不提供下载、安装包或任何形式的「抢先版」。

## 构建与使用

暂不适用。仓库中目前没有可编译的代码，因此不存在构建步骤，也不提供安装或使用说明。待源码合入、构建流程确定后，本节会补充受支持的平台、依赖与构建命令；在此之前，请勿依据第三方教程尝试构建。

## 仓库结构

```text
.
├── README.md   # 项目说明
└── LICENSE     # GNU General Public License v3.0 全文
```

## 参与贡献

在代码合入之前，欢迎通过 Issue 讨论以下方向：

- 两套上游实现中值得保留的能力与需要舍弃的部分；
- 界面与交互层面的设计建议；
- 上游源码的许可证与版权归属情况。

提交代码前请注意：本项目以 GPL-3.0 发布，任何贡献都将以同一许可证授权；来自其他项目的代码必须与其许可证兼容，并在提交时注明来源。

## 上游项目与致谢

本项目建立在两项已有工作的基础之上：

- [水杉输入法](https://github.com/metasequoiaime)：面向 Windows 的开源输入法，采用纯 TSF 方案，以 GPL-3.0 许可发布。
- [青简输入法](https://github.com/qingjian-team)：跨平台开源输入法，以 GPL-3.0-or-later 许可发布。

上述项目的代码与文档版权归各自作者所有。本项目在整合过程中会保留原始版权声明，并遵循其许可证条款。感谢上游作者的长期投入，使这类项目得以被继续维护与改进。

## 许可证

本项目以 [GNU General Public License v3.0](./LICENSE) 发布。你可以在遵守该许可证条款的前提下使用、修改与再分发本项目。

```text
Copyright (C) 2026 青衫输入法 contributors

This program is free software: you can redistribute it and/or modify
it under the terms of the GNU General Public License as published by
the Free Software Foundation, either version 3 of the License, or
(at your option) any later version.

This program is distributed in the hope that it will be useful,
but WITHOUT ANY WARRANTY; without even the implied warranty of
MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
GNU General Public License for more details.

You should have received a copy of the GNU General Public License
along with this program.  If not, see <https://www.gnu.org/licenses/>.
```
