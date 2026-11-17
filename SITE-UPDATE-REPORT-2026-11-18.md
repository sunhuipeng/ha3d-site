# site 内容更新审计报告

- 审计日期：2026-11-18
- 审计对象：`ha3d-site/`（index.html / studio.html / history.html / README.md）
- 对照基准：`ha-3d-home`、`ha3d-plugin-studio` 当前代码与文档（截至 2026-11-17 的提交）

## 一、结论摘要

site 最后一次提交是 **2026-11-06**，正好停在「8 天开发历程」的 Day 8，此后 home / studio 又经历了一轮大改（11-10 Express 化、11-12 GLB 边界调整、11-14 家具包、11-15 单页统一 + 去掉 display.html / ?type=、11-17 收尾）。因此 site 里有一批**已经失效的硬描述**，不只是数字过期，而是架构口径变了。

最需要先处理的三类：

1. **技术栈变了** —— home 从「零 npm 依赖」改成 **Express 依赖 + Vite 构建**，site 多处还写着「零依赖 / 0 npm 依赖 / node server.js 无需 npm install」。
2. **页面结构变了** —— `display.html` 已删除，现在是 `index.html` 单页自适应（PanelApp + 1024px 断点），site 的「两页各司其职」「切到 display.html」整段失效。
3. **插件分类变了** —— `opening` 已并入 `device`（门窗用 `type: door/window` 区分），site 还在讲「三类插件」「opening 门窗插件」一大段。

其次是 MCP 工具数（site 写 26、历程页写 30，代码实际已注册 **45**）、家具数（site 写 24 种）、部署命令（`pack:image` 已不存在）等。

---

## 二、必须修正的过时描述（按严重程度）

### A. 技术栈 / 架构口径（严重，涉及首页 meta、架构图、部署段）

| # | site 位置 | 当前写法 | 实际情况 | 建议 |
|---|---|---|---|---|
| A1 | `index.html` 6、12、16（meta description） | 「零 npm 依赖」「零依赖」 | `package.json` 依赖 `express ^4.22.3`，前端 Vite 构建 | 改为「Express + Vue 3 + Vite + Three.js」 |
| A2 | `index.html` 81（首页数字） | `0` / npm 依赖 | 1 个运行时依赖（Express）+ 前端 devDependencies | 换成别的数字（如插件数、工具数），或改标注 |
| A3 | `index.html` 113（技术栈条） | `Node · 零依赖` | Express 服务 + Vite 前端 | 改成 `Node · Express` |
| A4 | `index.html` 383 | 「一个后端 374 行，剩下全是插件」 | 后端已拆成 `server/` 多文件（routes / lib），前端为 `web/src/` 多模块 | 改成「服务层 + 插件，各司其职」之类，别再报 374 行 |
| A5 | `index.html` 385、422（架构图内文字） | 「没有构建步骤、没有 npm 依赖、没有框架魔法」「Node 服务 · 零依赖」 | 有 Vite 构建步骤、有 Express 依赖 | 架构图文案整段重写 |
| A6 | `index.html` 1145 | 「本地直接 `node server.js`（无需 npm install）」 | 入口是 `server/index.js`，需 `npm install`，热重启用 `npm run serve`（8077） | 改为 `npm install && npm run serve` |
| A7 | `index.html` 1208 / `studio.html` 820 | `npm install && npm run client:build && npm start` | studio 仍适用，无误 | 保留 |
| A8 | `history.html` 907、1017、1320、1396 | 「Node 零依赖」「服务端零 npm 依赖」「零 npm 依赖、单容器部署」 | 均已过期（同 A1） | 历程页如作为历史快照可保留叙述，但「下一步」段（1396）需改 |

### B. 页面结构 / 入口（严重，影响整个「界面拆解」区块）

| # | site 位置 | 当前写法 | 实际情况 | 建议 |
|---|---|---|---|---|
| B1 | `index.html` 234 | 「切到 `display.html` 挂到平板或电视上」 | `display.html` / `DisplayApp.vue` 已于 11-15 删除 | 改成「同一个 `index.html`，宽屏自动变左 3D + 右竖栏」 |
| B2 | `index.html` 277–360 | 「两个页面，各司其职」整段 + `display.html` / `/display.html` / `/?view=3d` 标注图 | 现在只有 `index.html` + `edit.html` 两个 HTML；展示页固定挂载 PanelApp，按 1024px 断点切换窄屏单列 / 宽屏分栏 | 这一节需要按新布局重画文案（截图也要换） |
| B3 | `index.html` 292、339、408 | `/display.html`、`/?view=3d`、`display.html · 大屏展示页` | 均不存在 | 删除或替换 |
| B4 | `index.html` 1163 | 「打开 `display.html` 挂到平板上」 | 同 B1 | 改 |
| B5 | `README.md`（site）17–25、36–39 | 描述「双页」「display 页面」 | 与 B 段一致 | 同步更新 site 的 README |

> 相关：URL `?type=` 也已彻底移除（home 与 app 都不再读写），site 里目前没提到，无需处理，但新文案注意别再加。

### C. 插件分类 / 数量（严重，影响「插件库」「开发者」两节）

| # | site 位置 | 当前写法 | 实际情况 | 建议 |
|---|---|---|---|---|
| C1 | `index.html` 411、642、645、662 | 「三类插件」「kind=device/opening/background」 | `opening` 已废弃，门窗就是 `kind:'device'`，靠 `type:'door'/'window'` 区分。引擎只认 **两类**：`device`、`background` | 改「两类」，把门窗作为 device 的一个 type 来讲 |
| C2 | `index.html` 462、475、480、540、545、561 | 插件库 `opening` tab + 4 张 opening 卡片 | 已无 opening 这一 kind | 按 `type` 重新分组（如「设备 / 门窗 / 背景」只做展示分类，别叫 kind） |
| C3 | `index.html` 79、450、458 | 「17 个插件」「13 内置 + 4 自定义」 | `assets/plugins/` 现有 **14** 个内置插件目录（13 device + 1 background）；`custom/plugins/` 有 6 个 | 数字改为 14 内置（或 20 含自定义），卡片列表按实际插件重排 |
| C4 | `index.html` 80、228、1065 | 「24 种家具形态」 | `assets/catalog.json` 现为 6 个条目；`custom/models/` 有 15 个 GLB；家具已改为 studio 家具包（`catalog` 项目）产出 | 「24」需按当前实际重核，建议改成「家具包」说法 |
| C5 | `index.html` 801–898 | 「亮点 · 门窗插件」整段 | 内容（锚点、`plan2d`、GLB 门框 + 代码门扇、`isOn`）本身没错，只是分类名错 | 标题改为「设备插件 · 门窗」，正文基本可留 |
| C6 | `README.md`（site）13、25 | 「三类插件的分工」「device / opening / background」 | 同 C1 | 同步改 |

### D. MCP 工具数 / studio 能力（严重，影响 studio 页与首页工作台区块）

| # | site 位置 | 当前写法 | 实际情况 | 建议 |
|---|---|---|---|---|
| D1 | `index.html` 572、1221；`studio.html` 9、86、101、676、838 | 「MCP Server（26 个工具）」「26 个工具」 | `server/mcp/` 实际注册 **45** 个工具（README 写 44，历程页写 30，三处互相矛盾） | 统一改成 45（或写「40+」避免频繁改）；工具清单也要补新工具 |
| D2 | `history.html` 9、848、931、1357 | 「30 个 MCP 工具」「起步 25 → 现在 30」 | 同 D1 | 历程页标为「截至 11-06 快照」，或更新到 45 |
| D3 | `studio.html` 快速开始（约 480、516）、101 | 「建项目选类型：设备 · 门窗 · 背景，三选一」 | studio 现在三种 `kind` 是 **device（含门窗）/ background / catalog（家具包）** | 改「设备 / 背景 / 家具包」，并补家具包说明 |
| D4 | `studio.html` 491 | 「GLB 上传/拆分/重命名/删除，返回结构摘要与代码引用检查」 | 11-12 起服务端**不解析** GLB 内容（顶点/包围盒/材质明细不返回），只保留 `split` 与 `fix-materials` 两类写操作；AI 下载 GLB 到本地自行解析 | 按「GLB 处理边界」重写这段 |
| D5 | `studio.html` 676–760（26 工具网格） | 只列了 26 个工具 | 缺 `studio_get_catalog_*`（10 个家具工具）、`studio_sync_config`、`studio_render`、`studio_card_screenshot`、`studio_get_lock`、`studio_delete_models`、`studio_create/copy_project`、`studio_open_project` 等 | 工具网格扩充 / 改为分类展示 |
| D6 | `studio.html` 713、734 | 对话示例里写 `ha3d-plugin-dev` | 技能 11-05 已改名 `ha3d-plugin-studio` | 改技能名（`history.html` 1101 是史实，保留） |
| D7 | `index.html` 572–610 / `studio.html` 773+ | 「AI 一句话生成插件」流程 | 流程本身仍准确，但技能步骤里已有「配置锁 / sync_config 先行 / 快照对账」等细节 | 可补一句「配置锁避免人机互改、快照对账防呆」 |

### E. 部署说明（中等，命令已失效）

| # | site 位置 | 当前写法 | 实际情况 | 建议 |
|---|---|---|---|---|
| E1 | `index.html` 1191、1258；`studio.html` 883、897 | `npm run pack:image:amd64` / `npm run pack:image` | 两个项目的 `package.json` 都**只剩 `push:image:arm64`**，`pack:image*` 脚本已删除 | 改成 `npm run push:image:arm64`（推内网仓库），或说明需 `bash scripts/push-image.sh` |
| E2 | `index.html` 1264；`studio.html` 891 | 「镜像暂时都未上传镜像仓库」 | 现在推送脚本指向内网仓库 `192.168.31.16:4000/...`，compose 里也写了替换镜像名的注释 | 改成「已推内网仓库 / 或本地 build」两种路径 |
| E3 | `index.html` 1189、1256 | 「离线包 · docker load」 | 现有脚本是 push 到仓库，不再产出 `dist/*.tar` 离线包 | 删除离线包段落，或确认是否有别的打包方式 |
| E4 | `index.html` 1170 附近 compose 片段 | Home compose 挂 data + custom 两个卷 | 一致，无需改 | 保留（可补 `HA3D_INSTALL_KEY` 环境变量） |

---

## 三、应该补充的新能力（site 完全没提）

这些是 11-06 之后新增、site 里找不到对应内容的：

1. **TV / 遥控模式**（home 11-15）—— `web/src/engine/tvFocus.js`，宽屏下方向键/遥控器四区导航，App 壳内自动开启、浏览器用 `?tv=1`。建议在「界面拆解」或单独一小节展示，这是很直观的卖点。
2. **Android 空壳 App（ha3d-app）**—— home 展示页已按空壳 App 适配，🏠 图标可唤起服务器地址设置；三套内网地址口径。site 的「三个项目关系」可以扩展成四个（home / studio / skill / app）。
3. **家具包（catalog 项目）**—— studio 第三种项目类型，一条 GLB 对应一条家具条目，整包发布到 home 的 `custom/models/<项目id>/`；10 个 catalog MCP 工具。这是 studio 页缺失的一大块能力。
4. **配置快照 + 对账提醒**（studio）—— `snapshot` 记录配置，发布前 diff 提醒但不拦；site 只提了「版本号自动写回」。
5. **配置锁（人机互斥）**—— `studio_lock_config` / `unlock` / `get_lock`，AI 改配置时把左侧面板设为只读，刷新即解锁。
6. **单窗口收敛**—— `studio_single_window`，多标签页场景必备。
7. **GLB 材质修复 / 拆分的服务端边界**（见 D4）。
8. **技能独立仓库**—— `https://gitee.com/sunhuip/ha3d-skill.git`，site 有链接但没讲「为什么独立」（history 里有，可链接过去）。

---

## 四、次要 / 需确认项

| 项 | 说明 |
|---|---|
| 仓库地址口径 | site 链 `gitee.com/sunhuip/*`，site 的 README 链 `github.com/sunhuipeng/ha-3d-home`，本地三个仓库的 remote 都是内网 `fnos.local:4000`。**请确认对外公开用哪个地址**，再统一全站。 |
| history 页定位 | 「8 天历程」本身作为时间快照是合理的，但里面的「30 工具 / 20 插件 / 40 提交」是 11-06 的实测值。建议页头明确标注「截至 2026-11-06」，或追加一段「后续进展（11-07 ~ 11-17）」简述本文列出的新能力。 |
| 截图资源 | `assets/` 现有 13 个图片（4 张 case PNG + 9 张 WebP），site README 写「5 张 WebP 截图」已不准；且 `display.html` 那张截图需要换成新的统一展示页截图。 |
| studio 页技术栈 | 写的是 Express / Vue 3 / Three.js / MCP·SSE / GLB / Node.js，无误。 |
| 「参考 JMGLink 实现」 | site 页脚保留 attribution，可不动。 |
| 证书 / 协议 | PolyForm Noncommercial 1.0.0，site 未提，非必须。 |

---

## 五、建议的修改顺序

1. **先改「硬错误」**：A1–A6（零依赖）、B1–B4（display.html）、C1–C4（三类插件 / 数字）、D1–D4（工具数 / 项目类型 / GLB 边界）、E1–E3（部署命令）。这些不改会直接误导读者。
2. **再补新能力**：第三节的 TV 模式、空壳 App、家具包、配置锁 / 快照 / 单窗口。
3. **最后收尾**：history 页加「截至 11-06」说明或后续进展段；统一仓库链接；更新 site 的 README 与截图。

> 本报告只做分析与建议，未修改任何页面文件。报告放在 `ha3d-site/SITE-UPDATE-REPORT-2026-11-18.md`。
