# HA 3D Home · 项目展示页

[HA 3D Home](https://github.com/sunhuipeng/ha-3d-home) 的项目展示站：把一个「轻量级 Home Assistant 3D 全屋智能控制中心」讲清楚——它能做什么、长什么样、怎么用插件扩展。共四个页面：`index.html`（项目介绍）、`studio.html`（插件开发台）、`automation.html`（自动化执行平台）、`history.html`（开发历程）。

纯静态 HTML / CSS / JavaScript，无构建、无依赖、无 CDN，双击任意页面就能打开，也可以直接丢到任意静态托管。

## 这个页面解决什么问题

一个开源项目通常只有 README 和几张截图，访客很难在 30 秒内理解它到底特别在哪。这个页面用一条完整的叙事线回答三个问题：

1. **它能做什么**——首屏一句话 + 三枚亮点徽章（全插件化 / 立体房屋背景 / 实体实时驱动）；
2. **用起来是什么感觉**——页面内嵌一个用 CSS 3D 复刻的大屏模型，可以拖拽转视角、长按改旋转锚点、点设备开关灯、切楼层和背景、一键执行场景，不需要安装任何东西；
3. **它是怎么做的**——面向开发者的架构图、两类插件（device 含门窗 / background）的分工、卡片引擎、生命周期代码示例、模型绘制方式、目录结构。

同时照顾两类读者：普通用户看前半段（`互动演示` / `小白上手` / `界面拆解` / `设备适配`），开发者直接跳到 `开发者` 与 `插件库`。

文案口径以四个项目当前实现为准：`ha-3d-home`（主应用）、`ha3d-plugin-studio`（开发台）、`ha3d-skill`（AI 技能包）、`ha3d-app`（Android 空壳）。数字类描述（插件数、MCP 工具数）会随版本变化，改动源码后记得回来看一眼页面。

## 页面结构

| 页面 / 区块 | 内容 |
| --- | --- |
| `index.html` Hero | 主标题、亮点徽章、四张轮播截图、关键数字、技术栈 |
| 互动演示 | CSS 3D 复刻的大屏模型，支持拖拽、楼层切换、设备开关、场景执行 |
| 小白上手 | 四步说明：连 HA（服务端代管令牌）、画户型、摆家具与设备、打开页面；亮点卡含房间温湿度、数据卡历史曲线 |
| 界面拆解 | 展示页与编辑器的截图标注，点击编号定位到对应功能说明 |
| 设备适配 | 宽屏 / 窄屏（含横屏大屏三段式判据）、Android 空壳 App、TV 遥控、亮色 / 暗色 |
| 开发者 | 架构图（同源 WS 代理）、两类插件（device 含门窗 / background）、卡片引擎、按需加载 / 插件清理 / 登录门禁、GLB 与代码的分工 |
| 插件库 | 14 个内置插件卡片，按设备 / 门窗 / 背景分 tab 筛选 |
| 插件工作台 | Studio 的 MCP 能力与 AI 生成流程简介（46 个工具，含家具包） |
| 部署 | Docker compose 与推内网镜像仓库两种方式；HA 令牌不下发浏览器、可选登录门禁 |
| `studio.html` | 插件开发台介绍：核心能力（含独立技能包）、快速开始、MCP 工具、部署 |
| `automation.html` | 自动化执行平台介绍：两个痛点、三模式验证链、管理面板真实截图、MCP + 内置 Skill、生态联动、公开镜像部署 |
| `history.html` | 8 天开发历程快照（截至 11-06）+「11-06 之后」补充段（截至 11-23） |

## 目录结构

```
ha3d-site/
├── index.html          # 项目介绍页（全部文案）
├── studio.html         # 插件开发台介绍页
├── automation.html     # 自动化执行平台介绍页
├── history.html        # 8 天开发历程 + 后续进展
├── assets/
│   ├── automation-topology.webp  # 居控中枢全局运行拓扑截图（压缩）
│   └── automation-detail.webp    # 居控中枢单脚本详情截图（压缩）
├── css/style.css       # 全部样式（亮色主题，含 3D 演示动画）
├── js/
│   ├── main.js         # 页面交互：轮播、标注联动、页签、数字滚动、插件筛选
│   └── demo.js         # 演示大屏：CSS 3D 场景构建、拖拽视角、设备与场景状态
├── assets/             # 实机截图（WebP + PNG）
├── images/             # studio 页用到的图片
└── README.md
```

## 本地预览

直接双击 `index.html` 即可。若想走 HTTP（更接近线上环境）：

```bash
python3 -m http.server 8000
# 打开 http://localhost:8000
```

## 部署

纯静态站点，把整个目录推到仓库后开启 GitHub Pages（Source 选分支根目录）即可，无需任何构建步骤。

页面内部所有资源都用相对路径，因此放在子目录（如 `https://用户名.github.io/仓库名/`）也能正常工作。

## 想改内容时看哪里

| 想改的东西 | 位置 |
| --- | --- |
| 文案、标题、插件卡片 | `index.html` / `studio.html` / `automation.html` / `history.html` |
| 配色、间距、圆角 | `css/style.css` 顶部的 `:root` 变量 |
| 首屏轮播截图 | `index.html` 中 `.carousel` 里的 `.c-slide`，图片放 `assets/` |
| 演示大屏的户型、家具、设备 | `js/demo.js` 顶部的 `PLAN` / `FURN` / `floors` |
| 页面交互行为 | `js/main.js` |

改动 CSS 或 JS 后记得同步 `index.html` 里引用末尾的版本号（`style.css?v=2026xxxx`），否则浏览器可能继续用缓存。

## 相关链接

- 主项目源码：https://github.com/sunhuipeng/ha-3d-home （站内 Gitee 入口：https://gitee.com/sunhuip/ha-3d-home）
- 插件开发台：https://gitee.com/sunhuip/ha3d-plugin-studio
- AI 技能包：https://gitee.com/sunhuip/ha3d-skill
- Android 空壳 App：仓库内网地址 `http://fnos.local:4000/sunhuipeng/ha3d-app.git`（暂无公开地址）
- 本站设计、编码与调试：由 [WorkBuddy](https://www.workbuddy.cn) 完成

> 注：各项目本地仓库 remote 指向内网 `fnos.local:4000`，以上为对外公开地址口径（App 除外）；统一对外地址时记得同步相关页面里的 Gitee 链接。

## 说明

站内的 3D 演示是**用 CSS 3D 复刻的示意模型**，用于展示交互形态，并非主项目的真实渲染结果；真实大屏基于 Three.js 与 GLB 模型，需要连接 Home Assistant 才有完整功能。截图均来自主项目实际运行界面。
