# AI 虚拟角色桌面应用 · 开发方案

> **定位**：个人自用工具 · 仅 Windows · 单机单用户
> **文档日期**：2026-12-17
> **状态**：方案已按 6 轮确认收敛，待进入阶段 0 验证

---

## 目录

1. [项目概述与已确认决策](#1-项目概述与已确认决策)
2. [总体架构](#2-总体架构)
3. [推荐技术栈](#3-推荐技术栈)
4. [功能模块与详细设计](#4-功能模块与详细设计)
5. [数据模型](#5-数据模型)
6. [关键技术决策（ADR）](#6-关键技术决策adr)
7. [开源项目参考与技术对照](#7-开源项目参考与技术对照)
8. [实施计划](#8-实施计划)
9. [合规与风险清单](#9-合规与风险清单)
10. [阶段 0 验证清单与待确认事项](#10-阶段-0-验证清单与待确认事项)
11. [参考链接](#11-参考链接)

---

## 1. 项目概述与已确认决策

### 1.1 产品目标

构建一个个人自用的 AI 虚拟角色桌面应用，核心能力：

1. **桌面虚拟角色**：透明置顶桌宠 + 独立对话窗口；一期角色**只支持通过 AI 能力自定义创建**（纸片人模板：角色设定 → AI 首版出图 → 人工修图 → 槽位映射），不导入任何 2D/Live2D 模型。
2. **AI 交互**：对话窗口实时聊天；角色具备性格、口头禅、职业与定位；设定职业时补充行业知识并在对话中自然体现；具备分层记忆、关系成长与定期主动发起聊天。
3. **CodeBuddy 积分接入**：产品内所有 AI 调用（对话、文案、生图）通过本机已登录的 CodeBuddy CLI 无头模式执行，消耗用户已购 CodeBuddy 套餐积分。
4. **微博运营（对标“罗伯特”）**：不依赖微博官方开放平台，复用 `E:\Projects\zhaipress-for-vscode\src\modules\weibo` 的网页版 AJAX 接口方案；运营由角色职业与细分赛道驱动（如摄影师 → 人像/风光方向的内容支柱：行业知识帖、原创作品帖、行业事件帖、行业评论），配图全部由 AI 原创生成、不复制或套用他人图片；默认“AI 生成 + 人工一键确认”。

### 1.2 已确认的关键约束

| # | 决策项 | 结论 |
|---|---|---|
| 1 | 产品定位 | 个人自用工具（不分发、不上架、不商业化） |
| 2 | 平台 | 仅 Windows |
| 3 | 桌面框架 | Electron + React + TypeScript |
| 4 | 后端 | 不部署独立 Node.js 后端；Electron 主进程（Node.js 运行时）即本地“后端” |
| 5 | 角色模型 | **一期只支持 AI 自定义创建**（纸片人模板 + AI 首版出图 + 人工修）；不导入 2D/Live2D 模型；Live2D 相关能力留作后续可选 |
| 6 | 模板来源 | 先由 AI 出首版，人工修图后入库 |
| 7 | 出图通道 | **只走 CodeBuddy CLI 生图**（v2.39.0 起的 ImageGen / `--text-to-image-model`）；不采用本地 ComfyUI 与云 API |
| 8 | CodeBuddy 积分 | 目标是让产品内消耗走用户已购 CodeBuddy 套餐；走官方的本机 CLI 无头模式，不做逆向桥接/账号池 |
| 9 | 微博接入 | 不走官方开放平台 API；复用 zhaipress `weibo` 网页版接口模块（Cookie 鉴权） |
| 10 | 微博发布档位 | 默认“AI 生成 + 人工一键确认”；应用运行期间自动发现候选帖子 |
| 11 | Cookie 获取 | 一期沿用浏览器复制粘贴 Cookie（模块自带清洗校验），二期可选内嵌登录窗口 |
| 12 | 内容源（一期） | 关注流增量、热门流、热搜榜、指定博主主页、指定帖子评论区 + 手动选帖；原创发博由角色职业与内容支柱驱动（知识帖 / 作品帖 / 事件帖 / 互动），配图全部 AI 原创生成 |
| 13 | 对话形态 | 桌面端独立对话窗口 + 桌宠气泡；支持定期主动发起聊天 |
| 14 | 职业知识 | 设定职业时生成职业知识卡；支持补充资料（粘贴文本 / `.md` / `.txt`），本地检索注入对话 |
| 15 | 微博运营边界（硬规则） | **不对时事与敏感内容进行评论和转发**；评论 / 转发仅限赛道相关的垂直行业内容；原创发博只响应行业活动 / 赛事 / 展会 / 节气等垂直事件，不响应时政与社会热点；内容安全分级在生成前与发送前双重执行，命中即丢弃、不提供绕过 |
| 16 | 微博运营节奏（默认，可调） | 发博 ≤2 条/天（知识 / 作品 / 事件 / 互动配比 40/30/20/10）；评论 ≤10 条/天；事件帖全部人工确认且事实要点必须人工核对；事件事实仅取公开文本摘要；事件配图只用风格化示意插画 / 信息图 |

### 1.3 方案边界（明确不做）

- 不做多用户、账号体系、支付订阅、云同步、多端。
- **一期不做 2D/Live2D 模型导入**（不支持加载用户自备的 Live2D 或图片模型），角色形象只来自应用内的 AI 自定义创建；也不引入 Live2D 运行时。
- 不做 AI 全自动生成带网格绑定的真 Live2D 模型（moc3）；不做生成式重绘现成 Live2D 贴图。
- 不做 `codebuddy2api` 类逆向桥接，不共享/转售账号，不把桌面端密钥放到服务端。
- 一期不做“被 @ / 评论我的”消息源（需二期补抓消息接口）。
- 不做批量账号矩阵、自动刷屏、无人值守自动互评。
- **不对时事与敏感内容做评论或转发**：由内容安全分级在候选生成前与发送前双重拦截，命中即丢弃，不进入候选池、不提供关闭或强制放行开关。

---

## 2. 总体架构

### 2.1 架构图

```
┌────────────────────────────── Electron 应用（单进程组，本地运行） ──────────────────────────────┐
│                                                                                              │
│  渲染进程（React + TypeScript）                          主进程（Node.js，本地“后端”）            │
│  ┌──────────────────────────┐                    ┌────────────────────────────────────────┐  │
│  │ 窗口 A：桌宠窗口           │◀──IPC 事件────────▶│ windowManager：桌宠窗口/对话窗口/托盘    │  │
│  │ 透明/无边框/置顶/点击穿透  │                    │ 单实例锁、全局快捷键、开机自启           │  │
│  │ 纸片人分层渲染（仅此一种）  │                    │                                        │  │
│  │ 气泡/表情/动作/口型       │                    │ chatService：对话管线（上下文组装/记忆/  │  │
│  └──────────────────────────┘                    │ 情绪/成长/流式解析）                   │  │
│  ┌──────────────────────────┐                    │ proactiveService：主动聊天触发与调度     │  │
│  │ 窗口 B：对话窗口           │◀──IPC 流式事件────▶│ characterService：角色库/Persona/模板    │  │
│  │ 消息流/输入/快捷 chips     │                    │ imageService：CLI ImageGen 生图          │  │
│  │ 关系阶段/心情/未读         │                    │ knowledgeService：职业知识卡/资料分块/FTS│  │
│  └──────────────────────────┘                    │ weiboService：zhaipress 模块移植（读/写） │  │
│  ┌──────────────────────────┐                    │ weiboOps：内容源/候选/审核/幂等/冷却     │  │
│  │ 窗口 C：控制面板           │◀──IPC 调用────────▶│ codebuddyProvider：CLI 子进程适配器       │  │
│  │ 角色工坊/审核台/设置/用量  │                    │ store：SQLite + safeStorage(DPAPI)       │  │
│  └──────────────────────────┘                    │ scheduler：定时检查器（5 分钟 tick）      │  │
│                                                  └───────────────┬────────────────────────┘  │
└──────────────────────────────────────────────────────────────────┼───────────────────────────┘
                      │ 子进程 spawn                                │ HTTPS（Cookie + 固定 UA/Referer）
                      ▼                                              ▼
            本机 codebuddy CLI（已登录）                     weibo.com 网页版 AJAX 接口
            -p 无头流式 / ImageGen                          读：关注流/热门/热搜/评论/主页/长文
            消耗用户 CodeBuddy 套餐积分                      写：发博/评论/回复/转发/删除
```

### 2.2 为什么不需要独立后端

| 判断维度 | 结论 |
|---|---|
| 单机单用户、无多端同步 | 不需要 |
| 密钥/凭证安全 | CodeBuddy 登录态由本机 CLI 持有；微博 Cookie 用 `safeStorage`（DPAPI）加密落盘，日志脱敏，足够 |
| 调度 | 应用内定时器 + 托盘常驻；开机自启；关机即停（个人自用可接受） |
| 一次性的公网回调 | 网页版 Cookie 方案无需微博 OAuth，**不再需要备案域名与回调页** |
| 何时才需要独立后端 | 多设备同步、多人使用、关机仍要 7×24 监听/发布、商业化支付——本项目均不做 |

### 2.3 建议工程目录

```
ai-companion/
├─ src/
│  ├─ main/                        # Electron 主进程（本地后端）
│  │  ├─ index.ts                  # 入口：单实例锁、窗口、托盘、自启
│  │  ├─ windows/                  # petWindow / chatWindow / panelWindow
│  │  ├─ ipc/                      # ipcMain.handle 契约与事件广播
│  │  ├─ codebuddy/                # CLI Provider（文本流式 / 结构化 / ImageGen）
│  │  ├─ chat/                     # 对话管线、上下文组装、情绪解析、记忆抽取
│  │  ├─ proactive/                # 主动聊天触发引擎、免打扰与冷却
│  │  ├─ character/                # 角色库、Persona、模板、表达式/动作映射
│  │  ├─ knowledge/                # 职业知识卡、资料分块、FTS5 检索
│  │  ├─ weibo/                    # 从 zhaipress 移植（transport/api/comments/reposts/timeline/...）
│  │  ├─ weibo-ops/                # 内容源、候选生成、审核队列、发布执行、幂等
│  │  ├─ store/                    # SQLite 初始化、迁移、safeStorage 封装、设置
│  │  └─ util/logger.ts
│  ├─ preload/                     # contextBridge 暴露最小 API
│  ├─ renderer/                    # React
│  │  ├─ pet/                      # 桌宠窗口（PIXI/Canvas 纸片人分层渲染）
│  │  ├─ chat/                     # 对话窗口
│  │  └─ panel/                    # 控制面板（角色工坊 / 审核台 / 设置 / 用量）
│  └─ shared/                      # 类型、常量、工具（含移植来的 weibo 类型与 weiboText）
├─ templates/
│  └─ paper/<id>/                  # 纸片人模板：slots PNG + template.json + preview + README
├─ resources/                      # 图标等静态资源
├─ package.json / electron.vite.config.ts / electron-builder.yml
└─ docs/                           # 本方案与模板规格说明
```

---

## 3. 推荐技术栈

| 层 | 选型 | 说明 |
|---|---|---|
| 桌面壳 | Electron + electron-vite + electron-builder（NSIS） | 仅 Windows；AIRI 从 Tauri 迁回 Electron 的先例支持该选择 |
| 渲染层 | React 19 + TypeScript + Tailwind CSS + Zustand + TanStack Query | 用户规范偏好 React/TS；表单用 react-hook-form + zod |
| 状态/通信 | 主进程为唯一状态源；IPC 事件流式推送；`contextIsolation: true`、`nodeIntegration: false` | 预加载只暴露白名单通道 |
| 纸片人渲染 | PixiJS 8（或 Canvas 2D，分层贴图 + 程序化动效） | **一期唯一渲染方案**；不依赖 Cubism，与 AI 自定义角色直接匹配 |
| Live2D 渲染（后续可选） | `pixi-live2d-display` + Live2D Cubism Core（本地 WASM） | 一期不安装、不引入；仅在未来开放 Live2D 模板换肤或模型导入时再评估 |
| 本地存储 | SQLite（`better-sqlite3`，或 `sql.js` 规避原生模块编译）+ FTS5 | 个人数据量小；`sql.js` 零编译风险 |
| 凭证 | Electron `safeStorage`（Windows DPAPI 加密） | 微博 Cookie、设置里可选的其他密钥 |
| AI 通道 | 本机 `codebuddy` CLI（`-p` 无头模式，`--output-format stream-json/json`） | 唯一 LLM 与生图通道；不接 ComfyUI / 云 API |
| 生图 | `codebuddy` CLI ≥ v2.39.0 的 ImageGen 工具（`--text-to-image-model`，国内版默认混元 Hunyuan Image V3） | 阶段 0 实测权限、落盘目录、耗时与积分消耗 |
| 微博 | 移植 zhaipress `src/modules/weibo`（网页版 AJAX + Cookie + 1.2s 节流 + 稳定指纹） | Node 18+ 原生 `fetch`/`AbortSignal.timeout` |
| 日志 | 本地文件日志 + 控制面板查看 | 禁止记录 Cookie / 敏感片段 |

---

## 4. 功能模块与详细设计

### 4.1 桌宠窗口与窗口管理

- **桌宠窗口**：`transparent`、`frame: false`、`alwaysOnTop`、`skipTaskbar`；位置/尺寸/缩放记忆；多显示器与 DPI 适配；点击穿透切换（`setIgnoreMouseEvents(true, { forward: true })`，悬停/命中角色区域时恢复交互）；托盘菜单（显示/隐藏、打开聊天、角色切换、设置、退出）；开机自启；单实例锁。
- **三窗口职责**：桌宠窗口只负责“存在感与表现”；对话窗口负责完整交流；控制面板负责角色工坊、审核台、记忆管理、用量、设置。
- **窗口联动**：对话窗口与桌宠共享当前角色与未读数；消息到达时桌宠切“思考/说话”状态并弹出气泡；点击桌宠气泡可唤起对话窗口。
- **后续可选**：`powerMonitor.getSystemIdleTime()` 空闲检测（主动聊天用）；全局快捷键（默认 `Ctrl+Shift+J` 唤起对话窗口）。

### 4.2 对话窗口

**形态**：独立窗口（约 420×640，可缩放、位置尺寸记忆、可置顶、不抢占焦点）；关闭 = 隐藏到托盘；可由双击桌宠、右键菜单、托盘、全局快捷键打开。

**布局**：
- 顶栏：头像 · 名字 · 关系阶段徽章 · 当前心情图标 · [记忆/状态] · [设置]。
- 消息区：时间分隔；角色气泡（左，流式打字效果）；用户气泡（右）；系统消息（关系升级/解锁/主动消息触发原因）居中灰字；滚动到底自动跟随；向上翻历史每次 30 条。
- 状态条（可折叠）：等级/经验、当前情绪、连续互动天数。
- 输入区：多行输入（Enter 发送 / Shift+Enter 换行）；快捷 chips（“摸摸头 / 今天好累 / 在干嘛 / 讲个行业冷笑话”）；[发送] / [清空会话（保留记忆）]。

**数据流**：
```
renderer → invoke('chat:send', {characterId, text})
main     → chatService 执行对话管线（见 4.4）
main     → event 'chat:delta' {messageId, delta}  （对话窗口与桌宠窗口同时订阅）
main     → event 'chat:done'  {messageId, text, emotion, action, usage}
```

**交互细节**：生成中显示“正在思考…”并可取消（kill 子进程）；失败按原因提示（CLI 未登录 / 超时 / 排队中）并给重试；清空会话 = 新建 session，不删长期记忆与知识；历史支持 FTS5 关键字搜索。

### 4.3 角色工坊与 AI 角色创建

**一期只有一条路径：AI 自定义创建（纸片人模板）**。角色工坊不再提供“导入 2D/Live2D 模型”，也不引入任何 Live2D 运行时/Cubism Core；所有角色形象均来自应用内的创建向导（角色设定 → AI 首版出图 → 人工修图 → 槽位映射 → 入库）。Live2D 相关的模板换肤与模型导入留到后续可选阶段（见 4.3.3），不占一期工期。

#### 4.3.1 AI 自定义创建：纸片人模板（唯一路径）

- **模板组成**：透明 PNG 槽位 + `template.json`。
  - 槽位（一期固定集合）：

    | 槽位文件 | 内容 | 必需 | 说明 |
    |---|---|---|---|
    | `body.png` | 角色主体（头 + 身体，或 `head.png` + `body.png` 两层） | 是 | 正面平视、透明底、无文字、无地面阴影 |
    | `eyes_open.png` / `eyes_closed.png` | 睁眼 / 闭眼 | 是 | 与主体同画布坐标系；缺闭眼时运行时用缩放滤镜近似眨眼 |
    | `mouth_closed.png` / `mouth_half.png` / `mouth_open.png` / `mouth_smile.png` | 嘴型 | 是（至少闭/开两张） | 口型切换与情绪表情共用 |
    | `blush.png` | 腮红 / 害羞 | 否 | 半透明叠加 |
    | `preview.png` | 合成预览 | 是 | 角色库封面 |

  - 槽位命名参考 Auto-live2D-beta 的分层约定（`face / eyewhite / irides / eyelash / eye_close / eyebrow / mouth_open / mouth_close / neck / topwear / front hair_1…`），方便将来直接从分层 PSD 导出；模板实际加载以 `template.json` 中的文件名映射为准。
  - 规格：统一画布坐标系（建议 1024×1024 以上、方形），槽位与主体同尺寸便于直接叠加。
  - `template.json`：槽位文件名映射、槽位锚点（眼/嘴相对头部坐标与偏移/缩放）、头部摆动支点、呼吸幅度与周期、眨眼间隔范围、点击弹跳参数、视线偏移量、情绪→槽位组合映射（`neutral / happy / sad / angry / shy / surprised / sleepy`）。
- **AI 创建向导**：
  1. **角色设定**：CLI 生成结构化 `character.json`（外观描述、风格词、Persona；可选原型库：性格 × 身份 × 对话者身份，减少从空白开始）。
  2. **模板首版出图**：按槽位提示词调用 CLI ImageGen；同角色所有槽位共用同一段角色描述前缀 + 风格词；记录参数；每个槽位多出几张供挑选。
  3. **人工修图**（用户侧）：用 Photopea / PS / Krita 抠图、清边缘、对齐槽位锚点、补齐差分；首版合格时每模板约 0.5–1 小时，需重绘时 2–3 小时。
  4. **槽位上传与微调**：角色工坊按槽位上传；提供锚点坐标滑杆与色相/饱和度调整；实时预览呼吸 / 眨眼 / 口型 / 情绪切换。
  5. **保存**：写入本地角色库 `characters/<id>/`。
- **运行时动效**：呼吸缩放、头部/身体微摆、定时眨眼、口型切换（TTS 或文本节奏）、点击弹跳、视线朝鼠标偏移、情绪素材切换。
- **模板清单（一期）**：

  | 模板 | 类型 | 状态 |
  |---|---|---|
  | paper-01 团子 / Q 版 | 纸片人 | AI 出首版 → 人工修 → 入库 |
  | paper-02 少女半身 | 纸片人 | 同上 |
  | paper-03 少年半身 | 纸片人 | 同上 |

- **工作量**：纸片人运行时 3–4 人日；角色工坊 UI（向导、槽位上传、锚点/调色微调、预览、角色库）3–4 人日；AI 设定生成 + 出图适配 + 差分/锚点自动预处理 2–3 人日。合计约 **7–10 人日**（人工修图由用户侧并行完成）。

#### 4.3.2 出图通道（仅 CodeBuddy CLI）

- 版本前置：`codebuddy --version` ≥ 2.39.0（v2.39.0 发布说明新增 ImageGen 工具、`--text-to-image-model` 参数、`textToImageModel` 配置）。
- 调用约定：
  - 使用**专用空工作目录**（`userData/agent-workspace/gen`）作为 `cwd`；
  - `-p` 无头模式，明确要求“使用 ImageGen 生成图片”，仅授予 `ImageGen` 工具权限（`--allowedTools ImageGen`，阶段 0 实测最小权限；不使用 `--dangerously-skip-permissions`）；
  - 生成结果落在 `<cwd>/generated-images/`，调用前后对比新增文件取结果，或解析 CLI 输出中的保存路径；
  - 记录耗时、是否扣积分、可传尺寸/风格/质量参数的方式。
- **风险与兜底**：若阶段 0 实测 CLI 生图不可用或成本不可接受，由于已排除 ComfyUI 与云 API，兜底只有两种：① AI 生成 SVG/HTML 海报模板，由 Electron 离屏渲染为 PNG（仅适合文字海报/微博配图）；② AI 写提示词，用户手动到其他工具出图后再上传槽位。需在阶段 0 拍板。

#### 4.3.3 后续可选（不纳入一期）：Live2D 模板换肤与模型导入

一期明确不做，以下仅保留方向说明，供二期评估：

- **Live2D 模板换肤**：2–3 个已授权的 Cubism 4 模板模型，AI 只做换色（发色/瞳色/衣服主色）与贴纸叠加（头饰/眼镜跟随 `ParamAngleX/Y`），不做生成式重绘贴图与重新绑定。
- **导入任意 Live2D（Cubism 3/4/5）模型**：`.model3.json` + `.moc3` 解析、资源校验（缺动作/表情仍可显示并提示缺失项）、表情/动作映射面板、参数存在性检测（`ParamMouthOpenY` / `ParamEyeBallX/Y` / `ParamAngleX/Y/Z`）、包围盒适配；引入 `pixi-live2d-display` + Cubism Core（本地 WASM）并重新评估 Live2D SDK 许可。
- 触发条件：二期有明确需要、且阶段 0 已验证的纸片人方案稳定后再评估，不影响一期规划。

### 4.4 角色性格、职业知识与成长上下文

#### 4.4.1 Persona（静态人设卡，放 system prompt）

```json
{
  "name": "小柚",
  "identity": "住在桌面上的新闻版小精灵",
  "traits": [
    {"tag": "毒舌但心软", "weight": 80},
    {"tag": "好奇心强", "weight": 70},
    {"tag": "轻微社恐", "weight": 40}
  ],
  "speaking_style": {
    "sentence": "短句为主，偶尔吐槽",
    "catchphrases": ["啧，", "就这？", "唔…"],
    "address_user": "你（亲近后叫笨蛋主人）",
    "emoji": "低频率",
    "taboo": ["脏话", "政治", "人身攻击"]
  },
  "likes": ["热搜八卦", "甜食"],
  "dislikes": ["被说教"],
  "boundaries": ["不编造新闻事实", "不知道就说不知道", "不提供专业医疗/法律建议"],
  "occupation": {
    "title": "新媒体编辑",
    "field": "内容行业",
    "seniority": "做了 3 年的资深编辑",
    "workplace": "一家资讯媒体",
    "responsibilities": ["追热点选题", "改稿起标题", "盯阅读数据"],
    "jargon": ["打开率", "完读率", "10w+", "标题党"],
    "work_routines": ["每天早会报选题", "突发新闻随时待命"],
    "work_stories": ["被标题改到第 8 版", "半夜爬起来追突发"],
    "boundaries": ["不编造新闻与数据", "不代表所在单位发言"]
  },
  "relationships": {
    "0-20": "陌生且有距离感",
    "21-50": "熟悉，开始吐槽你",
    "51-80": "亲近，会关心你",
    "81-100": "羁绊，会主动分享心事"
  },
  "few_shot": [
    {"user": "今天好累…", "assistant": "啧，又加班？先把水喝了，剩下的明天再烦。"},
    {"user": "帮我起个标题", "assistant": "先把最抓人的那个数字拎出来放前面，不然打开率又得扑街。"}
  ],
  "knowledge_doc_ids": [12, 13]
}
```

- `few_shot` 3–5 组是锁定说话风格最有效的手段（含 1–2 组职业场景示例）。
- 静态部分每轮不变（`--append-system-prompt`）；动态部分（情绪/关系/时间/记忆/知识片段）拼进本轮 user 消息。

#### 4.4.2 单轮对话管线

```
用户输入
  → 读取当前时间/时段、距上次互动时长、连续互动天数、当前情绪/关系阶段
  → 检索：
       memories  top 3–5（相关性 × 重要度 × 新鲜度；中文用 FTS5 trigram + 2-gram 兜底）
       kb_chunks top 1–3（每片 ≤200 字）
  → 组装上下文（预算见 4.4.6）
  → CodeBuddyCliProvider：
       system = 静态 Persona + 输出规则
       user   = [动态状态] + [职业知识片段] + [相关记忆] + [最近 6 轮对话]
  → 流式解析正文 + 末尾情绪标记 [[emotion:xxx]]（可选 [[action:xxx]]）→ 剥离后驱动桌宠
  → 落库 messages
  → 更新关系/情绪/成长（确定性规则）
  → 异步任务：每 4 轮或会话结束抽取记忆（失败不影响对话）
```

#### 4.4.3 职业与行业知识

**两条知识来源：**
1. **职业知识卡（设定职业时一次生成）**：用户填“职业 / 行业 / 职级 / 工作场景”后，调用 CodeBuddy CLI 输出结构化 JSON：日常职责 5–8 条、典型一天、常用术语 10–15 条（含通俗解释）、常见场景/问题 5 条、常见误解 3 条、职业口头禅 3–5 条、新人须知 3 条、边界声明。用户在弹窗中可编辑/删减后保存，写入 `kb_docs(source_type='occupation_card')` 并同步关键字段到 Persona `occupation`。
2. **用户补充资料**：粘贴文本或导入 `.md` / `.txt` 文件 → 按标题/段落切块（300–500 字/块，记录标题路径）→ 写入 `kb_chunks` 与 FTS5 索引；长文可选先让 CLI 提炼要点再入库；用户可查看/禁用/删除文档。

**对话中的体现规则（写入 system prompt）：**
- 相关话题出现时用职业视角、术语和习惯表达；术语首次出现可带半句解释（像真人，不像词典）。
- 普通闲聊不主动报职业、不硬塞术语。
- 被问专业细节时优先依赖知识卡/资料；资料里没有就明确说不太确定/要查一下；**禁止编造行业数据、新闻、法规条文**。
- 医疗/法律/金融类职业必须带“非专业建议”边界。
- 知识 ≠ 记忆：`kb_chunks` 静态不遗忘；`memories` 是用户相关动态记忆，可遗忘/降权。

**检索实现**：FTS5 `trigram` 分词 + 中文 2-gram 兜底，不引入向量模型；每轮检索 ≤10ms 级。

#### 4.4.4 分层记忆

| 层 | 内容 | 维护 |
|---|---|---|
| 会话内 | 最近 6 轮原文（可配 4–8） | messages 表直接读取 |
| 滚动摘要 | 旧对话 ≤200 字摘要 | 每 10 轮或上下文超阈值时生成，写 `sessions.summary` |
| 长期记忆 | `memories`：类型 `fact/event/preference/promise/relation`、内容、重要度 1–5、来源消息 | 每轮≤2 条候选（模型输出 + 规则过滤去重/长度/敏感）；每 4 轮异步抽取；长期未用降权；控制面板可查/改/删 |

#### 4.4.5 成长与状态（确定性规则，不靠模型自由发挥）

- **关系值/阶段**：`affinity` 0–100，四阶段（陌生 0–20 / 熟悉 21–50 / 亲近 51–80 / 羁绊 81–100）。每轮有效对话 +1~2，每日上限（默认 +20），连续互动天数加成；阶段变化写入 `growth_events`，下一轮动态提示“关系刚进入新阶段”，由角色自然体现，不直接报数值。
- **等级/经验**：`xp/level` 用于徽章与解锁（称呼、口头禅、新动作/表情、新话题），与 affinity 独立计算。
- **里程碑**：记住用户生日/考试/喜好、被安慰、共同话题等（记忆类型 `event/promise` 触发），写入 `growth_events`，后续可被检索回访。
- **离线回访**：距上次互动 >24h / >3 天时注入“你们已经 N 天没聊了 + 上次话题”，角色主动提起；晨/晚/节日问候模板。
- **情绪状态**：`mood` 枚举 `neutral/happy/sad/angry/shy/surprised/sleepy`，驱动表情/动作映射；`energy` 影响主动聊天倾向。
- **防 OOC 与漂移**：人设静态放 system；动态状态只放 user 侧；模型不得改写 Persona；记忆写回必须过校验；提供“重置关系 / 重置记忆 / 修正人设”。

#### 4.4.6 上下文预算（控制 CodeBuddy 积分）

| 部分 | 预算 |
|---|---|
| system（Persona + 输出规则 + few-shot） | ≤ 800 中文字 |
| 动态状态 + 职业知识 + 记忆 + 最近 6 轮 | ≤ 800–900 字（知识 1–3 片段、记忆 3–5 条短句、旧对话靠摘要） |
| 输出 | 50–200 字（闲聊） |
| 单轮合计 | 约 1,500–2,000 中文字符级 |

- 每轮启动 CLI 有固定开销（冷启动 + CLI 自身系统提示），需阶段 0 实测单轮耗时与积分消耗。
- 若实时闲聊延迟不可接受：预留 `LlmProvider` 接口，可将闲聊切到本地轻量模型（如 Ollama），文案/评论等重任务继续走 CodeBuddy CLI；设置页可切换。
- 本地用量账本记录每次 CLI 调用的模型、耗时、usage/cost 字段（JSON 输出含成本与耗时元数据）；控制面板展示“本应用本月调用 N 次 / 估算消耗 X 积分”；**真实余额以 CodeBuddy 客户端为准**；提供每日调用/估算消耗上限防烧穿。

#### 4.4.7 输出协议

| 场景 | CLI 调用 | 输出约定 |
|---|---|---|
| 桌宠/对话窗口闲聊 | `-p` + `stream-json`（需实测增量字段），禁工具、`--max-turns 1` | 正文流式 + 末尾 `[[emotion:xxx]]`（可选 `[[action:xxx]]`），解析后剥离；去 markdown 包裹兜底 |
| 主动消息 | 同上，prompt 更短 | 30–80 字 + `[[emotion:xxx]]` |
| 微博文案/评论 | `--output-format json`（`--json-schema` 可选，需实测） | `{text, imagePrompt?}` |
| 记忆抽取（异步） | 独立调用 | JSON `[{type, content, importance}]`，过校验入库 |
| 职业知识卡/角色设定 | 向导中单次调用 | 结构化 JSON |
| 生图 | 专用 cwd，仅允许 `ImageGen` | 从 `generated-images/` 取新增文件 |

### 4.5 主动发起聊天

#### 4.5.1 触发策略（主进程每 5 分钟评估一次）

| 触发类型 | 规则 | 默认 |
|---|---|---|
| 定时随机 | 每天活跃时段内随机 N 个时间点（避开整点） | 开，每天 1–3 次 |
| 空闲关怀 | 系统空闲 ≥ 60 分钟且当天主动次数未达标 | 开 |
| 时间情境 | 早/午/晚、周末、节日 | 开 |
| 记忆回访 | 带日期的承诺/事件到期；距上次互动 >24h / >3 天主动开场 | 开 |
| 成长事件 | 关系升级、连续互动满 7/30 天、解锁新称呼/动作 | 开 |
| 情绪/状态 | 夜间或 energy 低时少发或不发 | 内置规则 |

#### 4.5.2 冷却与打扰控制（硬规则）

- 免打扰时段默认 23:00–08:00 静默；期间触发的顺延到时段开始，过期超过 2 小时的记忆回访丢弃。
- 两次主动消息最小间隔默认 90 分钟；每日上限默认 3 次。
- 用户连续 2 次不回复 → 当天停止主动。
- 仅在应用运行 + 托盘常驻时触发；设置页一键关闭。
- 生成失败不重试刷屏：记录日志，同一天同一触发原因只尝试一次；失败顺延至下一检查周期。

#### 4.5.3 生成与展示

- 专用 prompt：`Persona 静态卡 + 关系阶段 + 当前时间/距上次互动 + 触发原因 + 相关记忆 1–2 条` → 30–80 字自然开场白 + `[[emotion:...]]`；不带完整历史。
- 写入 `messages(channel='proactive', trigger_type, reason)` 与 `proactive_log`。
- 展示：桌宠气泡自动弹出 + 对应动作/表情 + 托盘气泡通知（可关）+ 对话窗口未读红点并置顶；用户点击/回复即标已读并转入正常对话。

### 4.6 CodeBuddy 积分接入（CLI 适配器）

#### 4.6.1 依据的官方能力

- CLI 无头模式：`codebuddy -p "提示词"`；`--output-format text|json|stream-json`；`--append-system-prompt`（仅 `-p`）；`--model`、`--fallback-model`；`--resume` / `--continue`；`--allowedTools` / `--disallowedTools` / `--max-turns` / `--settings` / `--setting-sources`。
- JSON 输出包含成本与时长元数据，可作为本地用量记账依据。
- v2.39.0 新增 ImageGen 工具、`--text-to-image-model` 参数、`textToImageModel` 配置、`/model:text-to-image` 切换模型。

#### 4.6.2 适配器实现要点

1. **探测与预检**：启动时检查 `codebuddy --version`、是否登录；未安装/未登录给出引导。
2. **Windows 调用**：`codebuddy` 是 npm 全局 `.cmd` 垫片，`spawn` 需 `shell: true` 或先 `where codebuddy` 解析完整路径；`cwd` 指向隔离空目录（`userData/agent-workspace/chat` 或 `/gen`），避免把项目源码塞入上下文。
3. **关闭工具**：文本生成类调用禁用工具 + `--max-turns 1`；生图类调用只允许 `ImageGen`。
4. **串行队列**：同一时刻只运行 1 个 CLI 进程（生图与对话共用队列，生图可低优先级等待）；超时（文本 60–90 秒、生图 180 秒）强制 kill；失败重试 ≤1 次。
5. **流式解析**：优先 `stream-json`（增量字段以阶段 0 实测为准）；不支持时降级 `--output-format json` + “思考中”动画；解析失败按纯文本处理。
6. **用量记账**：从最终 result 的 usage/cost 字段记录到 SQLite 调用日志；展示估算消耗；不尝试查询真实余额。
7. **条款与安全**：CLI 是官方产品，个人自用本机已登录账号；不做账号池、不做逆向接口、不共享凭证；注意服务条款对使用范围的约定。

### 4.7 微博运营中心（对标“罗伯特”）

#### 4.7.1 复用对象解读（已读源码）

来源：`E:\Projects\zhaipress-for-vscode\src\modules\weibo`，为**微博网页版内部 AJAX 接口**客户端，不依赖开放平台。

| 能力 | 位置 | 要点 |
|---|---|---|
| 鉴权 | `store/credential.ts:53`、`api/write/interaction.ts:30` | Cookie 必须含 `SUB`；`XSRF-TOKEN` 取自 Cookie；`normalizeCookieInput` 清洗校验（兼容 `Cookie:` 前缀、换行，限制长度与可见 ASCII） |
| 传输与风控 | `transport/httpClient.ts:207`、`:125` | 全局最小间隔 1.2s（先占位再等待，并发排队）；仅 `network/upstream` 重试 2 次；超时、401/403/418 不重试；`WeiboWebError` 分类 `unauthorized / rate-limited / invalid-payload / network / upstream / no-credential` |
| 发博 | `api/write/publish.ts:347`、`:73` | 两步：`pic_upload.php`（`s=json&ori=1&data=1&rotate=0&wm=&app=miniblog&mime=`，body 原始字节）换 `pid` → `/ajax/statuses/update` 表单（`content`、`visible=0`、`share_id`、`vote`、`media`、`need_transcode=1`、`pic_id` JSON、`fp`）；`fp` 由 Cookie 的 SHA-256 派生 33 位、首位 0、同账号稳定 |
| 评论/回复/评论并转发 | `comments/write.ts:132` | `/ajax/comments/create`、`/ajax/comments/reply`（带 `cid`）；`is_repost=1` 一条请求同时生成评论+转发 |
| 转发/删除 | `reposts/write.ts:114`、`:159` | `/ajax/statuses/normal_repost`（`is_comment` 0/1，纯转发附言可空）、`/ajax/statuses/destroy` |
| 读：关注流/热门/分组 | `api/feed.ts:359`、`timeline/query.ts` | `unreadfriendstimeline` / `friendstimeline` / `hottimeline`；`since_id` 增量、`max_id` 翻页（游标只能来自响应）；广告过滤、长文/媒体归一化 |
| 读：评论/子评论/转发列表 | `comments/read.ts:297`、`:322` | `buildComments`（首页 `is_reload=1`；楼中楼 `is_mix=1&fetch_level=1`）、`repostTimeline` |
| 读：热搜/主页/我的赞/长文/话题/表情 | `api/hotRank.ts`、`api/userBlog.ts`、`api/likes.ts`、`api/longText.ts`、`api/topics.ts`、`api/emoticons.ts` | 内容源与素材 |
| 写互斥 | `protocol/writeGate.ts:27` | 同方法同载荷在飞去重，防双击/重发 |
| 端点总表 | `constants.ts:50` | 所有路径集中维护，上游改版只改一处 |
| 字数限制 | `protocol/handlers/interaction.ts` | 评论/转发并评论 ≤140 字；纯转发附言 ≤500 字 |

**可移植性**：仅 7 个外围文件依赖 `vscode`（`app/panel.ts`、`app/config.ts`、`app/weiboDocumentService.ts`、`media/avatar.ts`、`media/intake.ts`、`store/metadataCache.ts`、`store/credential.ts` 的类型）；`transport / api / comments / reposts / timeline / groups / protocol` 全部为纯 Node/TS（`fetch`、`AbortSignal.timeout`、`URL`、`node:crypto`），Electron 主进程直接可跑。

**能力缺口（需知晓）**：没有“@我的 / 评论我的 / 私信”消息接口。一期内容源用关注流、热门流、热搜、指定博主主页、指定帖子评论区 + 手动选帖；二期若要做“被 @ 即回”，需补抓消息页接口新增 `api/mentions.ts`（约 0.5–1 人日 + 联调，接口可能变动）。

#### 4.7.2 移植清单

| 原文件 | 处理 |
|---|---|
| `constants.ts`、`guards.ts`、`transport/`、`api/`、`comments/`、`reposts/`、`timeline/`、`groups/` | 原样拷贝；`@shared/types/weibo`、`@shared/types/weiboMethods`、`@shared/utils/weiboText` 拷到新工程 `src/shared/` |
| `store/credential.ts` | 保留接口与 `normalizeCookieInput`，`vscode.SecretStorage` 换成 `safeStorage` 加密文件/SQLite 存储 |
| `store/metadataCache.ts` | `globalStorageUri` 换成 `app.getPath('userData')`；按账号指纹隔离缓存继续用 |
| `protocol/*`（routes/handlers/deps/support/writeGate） | **保留**作为主进程本地服务层：入参校验与长度收窄继续生效；入口从 webview 消息换成 `ipcMain.handle` |
| `app/*` | 不迁移（VS Code 面板/笔记/文档集成） |
| `media/*` | 不迁移；缩略图展示在主进程用 `session.webRequest.onBeforeSendHeaders` 给 `*.sinaimg.cn` 注入 Referer，或下载到本地缓存 |
| `logger` | 换主进程日志 |
| `index.ts` | 改为新工程门面，导出 `publishWeibo / createPostComment / createPostRepost / destroyPostComment / fetchWeiboFeed / fetchPostComments / fetchCommentReplies / fetchHotRank / fetchUserBlog / WriteGate` 等 |

**移植工作量**：约 1.5–2 人日（拷贝 + 适配层 + 构建配置 + 冒烟：读关注流、读评论、发测试评论、删评论）；仅必需子集约 1–1.5 人日。

#### 4.7.3 运营流程（角色 / 内容支柱驱动 + 内容安全闸门）

```
运营周期（按角色职业与内容支柱排期，应用运行期间受 1.2s 全局节流限制）：
  选题来源：
    ① 内容支柱排期（知识帖 / 作品帖 / 事件帖 / 观察互动帖）
    ② 行业知识库检索（kb_docs / kb_chunks / 职业知识卡）
    ③ 行业事件卡（仅限行业展会 / 赛事 / 发布 / 节气等垂直事件；来源与边界见 4.7.4.C）
    ④ 关注流·热门流·指定博主主页里与角色赛道相关的垂直内容（评论 / 转发对象）
  → 【硬闸门 1｜生成前】内容安全分级：命中时事 / 敏感内容规则 → 直接丢弃（不建卡、不生成候选、不展示、不提供绕过）
  → 相关性筛选：是否命中角色赛道（细分方向关键词 / 博主白名单 / 事件关注表）；去重与冷却
  → 生成：
       原创发博（知识帖 / 作品帖 / 行业事件帖）→ 文案 + 原创配图 prompt（CLI ImageGen）
       评论 / 转发语（仅限垂直行业博主或相关帖，非时事非敏感）→ ≤140 字，不搬运源帖图片
  → 规则校验：事实口径检查、内容安全过滤、原创性 / 相似度检查、AI 显式标识
  → 审核台：按内容支柱分栏展示，一键发送 / 编辑 / 重写 / 重新出图 / 丢弃
  → 【硬闸门 2｜发送前】再次执行内容安全分级（防止编辑 / 重写引入违规内容）
  → 发布执行：createPostComment / createPostRepost / publishWeibo（写操作不重试）
  → 写入 SQLite 任务表（唯一键 account+mid+action，防重复）；失败保留任务供手重发
```

**风控与安全注意点：**
- Cookie 等同账号登录态：`safeStorage` 加密、错误文案与日志不得出现 Cookie；提供“清除凭证并清本地图片缓存”。
- 保留全局 1.2s 节流、`WriteGate`、稳定指纹、写操作不重试；默认只人工确认后发布，避免“脚本刷量”特征。
- 非官方接口会随微博改版失效：端点集中维护；UI 区分“登录过期 / 被限流 / 接口改版”。
- 登录态获取：一期“浏览器复制 Cookie 粘贴”；二期可选内嵌 `BrowserWindow` 登录 weibo.com，从 `session.cookies.get({ url: 'https://weibo.com' })` 取 Cookie。
- **不评论、不转发时事与敏感内容（硬规则）**：内容安全分级在“候选生成前”和“发送前”各执行一次，命中即丢弃并记录命中类别（不记录正文敏感细节）；不提供关闭该规则的开关；详细边界见 4.7.4.D.6。
- 内容标识：发布的文案与配图按《人工智能生成合成内容标识办法》执行（见第 9 节）。

#### 4.7.4 角色驱动的运营：职业赛道、内容支柱、事件响应与原创规范

核心思路：**微博发什么，由角色的职业与细分方向决定**。摄影师就只发摄影相关的内容：人像摄影师专注人像、风光摄影师专注风光；摄影知识、行业事件（航展、BW 等）、评论对象都围绕这个赛道展开；图片全部由 AI 新生成，不复制、不直接套用他人图片。

##### A. 角色 → 运营画像（ContentProfile）

由 `Persona.occupation` 自动派生（向导生成、可在角色工坊编辑），是运营模块的“内容坐标系”：

| 字段 | 说明 | 示例（摄影师） |
|---|---|---|
| `niche` 细分方向 | 决定题材库、术语、视觉风格、事件与评论对象 | 人像摄影师 / 风光摄影师 / 街拍摄影师 / 商业产品摄影师 |
| `pillars` 内容支柱 + `ratio` 配比 | 发博选题的类别与默认比例 | 知识帖 40% / 作品帖 30% / 事件帖 20% / 观察互动 10% |
| `visual_style` 视觉风格 | 画风、色板、构图偏好、画幅（3:4 / 16:9 / 1:1）、负面约束；同一角色所有配图共享风格前缀 | 人像：柔和肤色、浅景深、3:4；风光：低饱和冷暖对比、大场景、16:9 |
| `hashtags` 话题标签 | 常用话题与活动标签 | `#摄影#` `#人像摄影#` `#风光摄影#` `#摄影技巧#` |
| `event_watch` 事件关注表 | 关键词 + 事件类型 + 预设切入角度 | 航展 → 航空摄影；BW/漫展 → 漫展人像；摄影节/大赛 → 作品点评；天象/节气 → 风光 |
| `comment_targets` 评论对象 | 行业博主白名单 + 赛道关键词 | 摄影博主、漫展博主、航空/风光博主 |
| `banned` / `sensitive_policy` 禁忌与边界 | 不评价真实人物、不搬运他人作品、不生成真实人物肖像/品牌 Logo、事件类不伪装新闻现场；**不评论、不转发时事与敏感内容**（边界见 D.6）；敏感规则只允许扩充、不允许关闭 | — |

##### B. 内容支柱与生成模板

| 支柱 | 内容形态 | 示例（摄影） | 生成模板要点 |
|---|---|---|---|
| 知识帖 | 从职业知识卡 / 资料库抽一个具体技巧或误区 | 人像：伦勃朗光布光 3 步；风光：ND 与 CPL 怎么一起用 | 痛点场景 → 3 条要点（步骤 / 参数 / 判断）→ 常见误区 → 互动提问；标注引用的 `kb_refs`，不编造数据；配图为示意图 / 对比图 |
| 作品帖 | 角色“拍”的一组原创作品 + 创作思路 | 三张“城市夜景剪影”，讲机位、快门与后期 | 先定虚构拍摄场景（地点 / 时间 / 天气 / 器材 / 参数）→ 输出拍摄思路 → 用同一风格前缀与场景描述生成 1–3 张同系列原创图 |
| 事件帖 | 事件卡 + 角色视角切入 + 原创示意插画 | 航展：航空摄影追焦参数与安全距离（生成飞机剪影 / 追焦示意图）；BW：漫展人像用光与构图（生成原创插画风角色，不搬运现场图） | 事实要点只来自公开文本摘要（3–5 条），不确定就只发观点；配图默认“风格化示意插画 / 信息图”，不追求新闻现场拟真 |
| 观察互动帖 | 观点、问答、投票、日常 | “拍人像你最常用哪支焦段？” | 短文案 + 可选一张原创图；用于维持活跃，不追热点 |

**评论 / 转发对象**：只评论 / 转发赛道相关的**垂直行业**博主或帖子，必须同时满足：白名单博主或赛道关键词命中 + 归属行业 / 兴趣垂直领域 + 非时事非敏感（边界见 4.7.4.D.6）；先读帖（正文 + 现有评论，CLI 支持读图时附上图片理解）再回应；输出 ≤140 字，补充专业视角 / 友好交流 / 提问，不抬杠不攻击；不搬运源帖图片；沿用冷却、置信度门槛与“先预览再确认”。**时事与敏感内容一律不评论、不转发**（如社会突发事件、灾害事故、案件、政策争议、国际局势、群体对立等，规则层直接丢弃，不进入候选池）。

**人设分离**：微博运营使用独立的 `weibo_persona` 补充（公开场合语气，减少私密口癖与过度撒娇），共享 Persona 的核心性格与职业；`weibo_persona` 可单独编辑。

##### C. 事件响应流程

```
事件源：微博热搜词条 / 关注流 / 关注博主发帖 / 手动录入事件
  → 【硬闸门】事件分级：
       时事 / 敏感 → 直接丢弃（不建卡、不生成事件帖、不生成任何评论或转发候选）
       无法判断是否时事 / 敏感 → 按时事处理，丢弃
  → 仅保留垂直行业事件（命中 event_watch：行业展会 / 赛事 / 器材发布 / 节气天象 / 行业评奖…）
  → 生成事件卡（标题、事实要点 3–5 条、来源链接、事实来源类型、置信标记）
  → 相关性评分（赛道匹配度 × 事件热度 × 角色兴趣）→ 进入事件候选池（不直接生成）
  → 生成事件帖（角色视角切入 + 原创示意插画）；事件帖只发原创内容，不生成针对事件的评论 / 转发候选
  → 审核台（事件帖全部人工确认；事实要点必须人工核对后才可发送）
```

**行业事件边界（示例）**：

| 可响应（仅从本职业技能 / 创作角度发原创事件帖） | 禁止响应（不做原创发博，更不评论、不转发） |
|---|---|
| 摄影 / 动漫 / 航空等垂直行业的展会与赛事（BW、CP、珠海航展等）、器材发布、行业评奖、节气与天象 | 时政与政策、军事冲突与军力评论、外交与国际局势 |
| 只写“作为摄影师怎么拍 / 怎么看器材 / 怎么布光构图”，不评价事件中的组织、人物、国家、政策或军事内容 | 社会突发事件（事故、灾害、伤亡、案件、公共卫生）、网络争议与未核实爆料 |
| 活动只作为创作背景（如“漫展人像的布光思路”），不报道活动本身、不使用活动现场图片 | 民族宗教与领土争议、群体 / 地域 / 性别对立、饭圈互撕、涉未成年人敏感话题、色情低俗与暴力、赌博诈骗、医疗 / 法律 / 金融断言 |

**事实与配图规则**：
- 事件事实仅取自公开文本摘要（热搜词条、公开报道标题摘要，不抓新闻全文）；**禁止编造事件细节、数字、时间地点、伤亡**；不确定时只发与事实无关的赛道知识侧面；事件帖事实要点必须经人工核对才能发送。
- 事件类配图默认“风格化示意插画 / 信息图”：不生成拟真新闻现场图，不生成可识别真实人物；对航空器、建筑等易画错的题材用剪影 / 印象派插画降低细节要求；图内复杂文字由 HTML 海报模板后期叠加，减少生图文字错误。
- 配图与文案都带“AI 生成”标识；事件帖文案不复制新闻原句；不评论事件本身的是非。

##### D. 原创性规范（硬性）

1. **图片只新生成**：只由 ImageGen 按文本 prompt 新生成（或 HTML 海报模板渲染），**禁止**下载、裁剪、拼接、重绘源帖与网络图片，不调用图生图处理他人图片；风格提示只用角色自己的 `visual_style`，不点名模仿具体摄影师 / 博主作品；生成图带“AI 生成”角标与元数据标识。
2. **不生成真实人物肖像**：coser / 模特题材生成虚构的动漫风角色插画，不生成真实人物肖像或与真实 coser 相似的形象；涉及 BW 等活动时只描述活动场景与自己的摄影心得，不使用他人现场照片。
3. **文案原创**：事件事实只取要点；与源文本做 n-gram 重合检查（如连续 8 字重合即要求重写或注明引用）；引用他人观点需 @ 原作者或注明来源。
4. **评论原创**：评论正文原创、不搬运；不做无差别评论与群体刷屏。
5. **审核台展示校验结果**：原创校验（与源帖文本重合度、图片生成方式=原创生成）、事实来源链接、AI 生成标识；未通过校验的候选不允许发送。
6. **不评论、不转发时事与敏感内容（硬规则）**：内容安全分级在「候选生成前」与「发送前」各执行一次，命中即丢弃并在日志记录命中类别（不记录正文敏感细节）；只允许扩充本地规则库，不提供关闭或人工强制放行开关。可响应范围仅限 4.7.4.C 的行业事件，且事件帖只发原创内容、不生成评论 / 转发候选；无法判断是否属于时事 / 敏感时按敏感处理（宁缺毋滥）。

##### E. 数据结构

```sql
content_profiles(character_id PRIMARY KEY, niche TEXT, pillars_json TEXT, ratio_json TEXT,
                 visual_style_json TEXT, hashtags_json TEXT, event_watch_json TEXT,
                 comment_targets_json TEXT, banned_json TEXT, sensitive_policy_json TEXT, updated_at)
events(id, title, summary TEXT, facts_json TEXT, source_url TEXT, source_type,
       category /* industry|current_affairs|sensitive */, verdict /* allowed|rejected */,
       score REAL, created_at)
content_ideas(id, character_id, kind /* knowledge|work|event|opinion|comment */, title TEXT, angle TEXT,
              kb_refs TEXT, event_id TEXT, source_mid TEXT, status /* new|queued|used|dropped */, created_at)
-- weibo_tasks 增列：pillar TEXT, idea_id TEXT, origin /* kb|event|feed|manual */, policy_verdict TEXT, safety_json TEXT
-- weibo_candidates 增列：image_prompt TEXT, originality_json TEXT, safety_json TEXT
safety_rules(id, term TEXT, category /* current_affairs|sensitive */, source /* builtin|user */, enabled INT DEFAULT 1)
```

##### F. 审核台调整

- 按内容支柱分 tab：知识帖 / 作品帖 / 事件帖 / 评论转发；卡片展示来源（kb 片段 / 事件卡 / 源帖）、文案、配图预览与 prompt、原创校验结果、AI 标识，支持发送 / 编辑 / 重写 / 重新出图 / 丢弃。
- 手动创作入口：“按角色生成一条”：输入主题或从知识卡选条目 → 选择支柱（知识 / 作品 / 事件 / 评论）→ 生成候选。
- 内容日历：显示本周各支柱已发 / 剩余配比与每日发博、评论上限使用情况（默认发博 ≤2 条/天、评论 ≤10 条/天，冷却沿用 4.5/4.7.3）。
- **安全隔离区**：被时事 / 敏感规则拦截的来源、事件与候选不进入正常列表，仅显示类别与命中原因（不展示正文细节），不提供发送 / 转发 / 强制放行入口。

##### G. 摄影师示例：人像 vs 风光

| 维度 | 人像摄影师 | 风光摄影师 |
|---|---|---|
| 细分题材 | BW / 漫展 coser、棚拍、城市街拍 | 航展、山川与城市夜景、日出日落 |
| 内容支柱侧重 | 布光、引导模特、焦段选择、肤色后期、漫展实战 | 构图、长曝光、滤镜选择、机位、天气与光线时机 |
| 知识卡术语 | 主辅光、光比、反光板、85mm、肤色还原 | ND / CPL / GND、堆栈、蓝调时刻、全景接片 |
| 事件关注 | BW、CP、漫展、摄影展 | 珠海航展、摄影大赛、天象与节气、城市灯光节 |
| 配图风格 | 人像插画 + 布光示意图（3:4） | 风景插画 / 剪影（16:9 或 3:4） |
| 评论对象 | 摄影博主、漫展博主、妆造 / 模特博主 | 风光 / 航拍博主、航空博主 |

##### H. 与既有模块的衔接

- **职业知识库**（4.4.3）就是知识帖的素材库：`niche` 决定检索关键词与同义词扩展（摄影 → 人像 / 布光 / 曝光 / 焦段…）；知识帖须带 `kb_refs`，检索未命中时只发通用经验并降低“专业断言”强度。
- **出图通道**（4.3.2）不变：作品帖 / 事件帖配图走 CLI ImageGen；失败时以 HTML 海报离屏渲染兜底（角色头像 + 文案 + 示意图 + “AI 生成”角标）。
- **生成上下文**：每类任务使用独立 prompt 模板（见 B），输出 JSON `{ text, hashtags?, imagePrompt?, imageStyle?, kbRefs? }`；事实要点与原创性校验在规则层完成，不交给模型自审。
- **节奏控制**：沿用 4.5 的免打扰与冷却思路——事件响应按“醒来窗口 + 概率闸门”进入候选池，默认人工确认，每日各支柱配额在内容日历中可见。
- **内容安全分级**：独立规则模块（`safetyService`）在生成前与发送前各校验一次；内置词库 + 用户可扩充词库 + 模型辅助判断（规则优先，模型只作兜底，不确定一律按敏感处理）。

### 4.8 审核台与控制面板

- **角色工坊**：角色列表、创建向导（设定 → 出图 → 修图导入 → 锚点/调色 → 情绪映射）、模板管理（3 个内置纸片人模板）、Persona 编辑、语音设置（可选）。
- **微博审核台**：按内容支柱分 tab（知识帖 / 作品帖 / 事件帖 / 评论转发）的候选列表（来源 + 文案 + 配图预览与 prompt + 原创校验 + AI 标识 + 触发类型）、发送 / 编辑 / 重写 / 重新出图 / 丢弃、手动“按角色生成一条”、已发布记录（链接、时间、互动数）、内容日历（支柱配比与每日额度）、运营画像（ContentProfile）编辑、内容源与事件关注配置、冷却与黑名单、Cookie 管理；安全规则页（内置 / 自定义敏感词按分类启停与新增）与安全隔离区（命中类别与原因，无发送 / 转发入口）。
- **记忆与成长**：记忆列表（查看/编辑/删除）、关系阶段与里程碑、重置关系/记忆、职业知识文档管理（知识卡/资料文件，启用/禁用/删除/重新生成）。
- **设置**：主动聊天开关/活跃时段/每日上限/最小间隔/免打扰；模型选择（CLI `--model`）；每日调用与消耗上限；开机自启；快捷键；日志查看。

---

## 5. 数据模型

```sql
-- 角色与设定
characters(id, name, template_id, model_kind /* paper（一期仅此） */, model_path, created_at, updated_at)
character_persona(character_id PRIMARY KEY, json TEXT)          -- Persona 卡（含 occupation）
character_state(character_id PRIMARY KEY, affinity INT, level INT, xp INT,
                mood TEXT, energy INT, streak_days INT,
                last_interaction_at TEXT, daily_gain INT, daily_gain_date TEXT)

-- 对话与记忆
messages(id, character_id, session_id, role /* user|assistant|system */, channel /* chat|proactive */,
         content TEXT, emotion TEXT, action TEXT, trigger_type TEXT, created_at)
sessions(id, character_id, summary TEXT, created_at, updated_at)
memories(id, character_id, type /* fact|event|preference|promise|relation */, content TEXT,
         importance INT, created_at, last_used_at, source_msg_ids TEXT)
growth_events(id, character_id, kind /* stage_up|level_up|milestone|streak */, title, detail, created_at)

-- 职业与行业知识
kb_docs(id, character_id, title, source_type /* occupation_card|user_text|user_file */,
        content TEXT, enabled INT DEFAULT 1, created_at)
kb_chunks(id, doc_id, character_id, chunk_index INT, title_path TEXT, chunk_text TEXT)
kb_fts USING fts5(chunk_text, content='kb_chunks', content_rowid='id', tokenize='trigram')

-- 主动聊天
proactive_log(id, character_id, trigger_type, reason, message_id, created_at, read_at, replied_at)

-- CodeBuddy 用量账本
llm_usage(id, character_id, kind /* chat|proactive|memory|weibo_copy|image|setup */,
          model TEXT, duration_ms INT, prompt_chars INT, output_chars INT,
          cost_json TEXT, created_at)
image_jobs(id, character_id, purpose /* template|portrait|weibo */, prompt TEXT,
           status /* pending|running|done|failed */, output_path TEXT, created_at, finished_at)

-- 微博运营
weibo_credential(key, encrypted_value BLOB, updated_at)          -- safeStorage 加密；或单文件
content_profiles(character_id PRIMARY KEY, niche TEXT, pillars_json TEXT, ratio_json TEXT,
                 visual_style_json TEXT, hashtags_json TEXT, event_watch_json TEXT,
                 comment_targets_json TEXT, banned_json TEXT, sensitive_policy_json TEXT, updated_at)
events(id, title, summary TEXT, facts_json TEXT, source_url TEXT, source_type,
       category /* industry|current_affairs|sensitive */, verdict /* allowed|rejected */,
       score REAL, created_at)
content_ideas(id, character_id, kind /* knowledge|work|event|opinion|comment */, title TEXT, angle TEXT,
              kb_refs TEXT, event_id TEXT, source_mid TEXT, status /* new|queued|used|dropped */, created_at)
weibo_tasks(id, account_key, action /* comment|repost|publish */, target_mid, target_cid,
            mode TEXT, content TEXT, image_path TEXT, status /* draft|pending_review|approved|sent|failed|discarded */,
            pillar TEXT, idea_id TEXT, origin /* kb|event|feed|manual */,
            policy_verdict /* allowed|rejected */, safety_json TEXT,
            error_code TEXT, error_msg TEXT, created_at, sent_at,
            UNIQUE(account_key, action, target_mid, COALESCE(target_cid, ''))
            )                                                    -- 幂等键
weibo_candidates(id, task_id, source_type, source_text, author_name, metrics_json,
                 generated_reason TEXT, image_prompt TEXT, originality_json TEXT, safety_json TEXT)
weibo_source_config(source_type, target_id, keywords_json, enabled)
safety_rules(id, term TEXT, category /* current_affairs|sensitive */, source /* builtin|user */, enabled INT DEFAULT 1)
-- 另：settings 中可存 weibo_persona（微博运营公开语气补充）、safety_policy（只允许扩充规则，不可关闭硬规则）

-- 设置
settings(key PRIMARY KEY, value TEXT)
```

---

## 6. 关键技术决策（ADR）

| # | 决策 | 选择 | 备选与理由 | 主要风险与缓解 |
|---|---|---|---|---|
| 1 | 桌面框架 | Electron + electron-vite + electron-builder | Tauri：透明置顶/点击穿透/多屏/唤醒恢复需大量平台特判（AIRI 2026-10 从 Tauri 迁回 Electron） | 安装包偏大；ASAR 外置资源 + 增量更新缓解 |
| 2 | 后端形态 | 无独立后端，Electron 主进程承担全部业务 | 云 BFF：个人自用无多端/多人需求，增加运维与成本 | 主进程逻辑需分模块；日志与崩溃恢复要健全 |
| 3 | 角色渲染 | 一期仅纸片人分层渲染（PixiJS / Canvas 2D）；**不引入 Live2D 运行时，不做模型导入** | Live2D / pixi-live2d-display / Cubism Core 留作后续可选；一期去掉导入与兼容性成本 | 后续开放 Live2D 时需重新评估 SDK 许可与 Cubism 5 兼容 |
| 4 | 角色创建 | **仅 AI 自定义创建**（纸片人模板：AI 首版出图 + 人工修 + 槽位映射）；槽位命名参考 Auto-live2D-beta | 用户导入 Live2D/2D 模型：一期不做；AI 自动绑定 moc3：不做 | AI 出图一致性差 → 固定角色描述前缀 + 多次出图 + 人工修；模板先跑通 1 个再做其余 2 个 |
| 5 | 出图通道 | 仅 CodeBuddy CLI ImageGen（≥ v2.39.0） | ComfyUI（已排除）、云 API（已排除） | 若实测不可用或成本过高 → HTML/SVG 海报兜底或手动传图，阶段 0 拍板 |
| 6 | 模型调用通道 | 本机 `codebuddy -p` 无头模式，消耗用户已购套餐积分 | 不做 codebuddy2api 逆向桥接（违反条款、凭证风险、随时失效） | CLI 启动慢/积分消耗快 → 选便宜模型、压缩上下文、每日上限；预留 `LlmProvider` 可切本地模型 |
| 7 | 微博接入 | 复用 zhaipress 网页版 AJAX 模块 + Cookie（`safeStorage` 加密） | 官方开放平台（已排除：需审核、安全域名备案、权限受限） | 非官方接口风控/改版 → 节流、稳定指纹、不重试、人工确认、Cookie 粘贴、端点集中 |
| 8 | 微博发布档位 | 默认“AI 生成 + 人工一键确认” | 全自动：风控与“已读乱回”风险高，二期可选 | 置信度阈值 + 频控 + 熔断 |
| 9 | 对话记忆 | 静态 Persona（system）+ 动态状态/记忆/知识（user）+ 异步记忆抽取 | 全量历史直塞：积分爆炸 | 上下文预算 1500–2000 字/轮；旧对话摘要 |
| 10 | 职业知识 | 职业知识卡（CLI 生成）+ 用户资料分块入 FTS5 | 向量库：个人自用量级不需要 | 中文分词用 trigram + 2-gram 兜底 |
| 11 | 主动聊天 | 本地规则触发引擎（定时随机/空闲/时段/记忆回访/成长事件）+ 短 prompt 生成 | 云推送：无后端 | 免打扰、冷却、每日上限、连续忽略降频 |
| 12 | 合规标识 | 文案显式提示 + 图片角标 + 元数据隐式标识 + 应用界面提示 | 法规 2025-09-01 已施行，不可省略 | 导出/保存图片保留标识 |
| 13 | 凭证与密钥 | 微博 Cookie 用 `safeStorage`；CodeBuddy 登录态由本机 CLI 管理 | 明文存配置：禁止 | 日志脱敏；提供清除入口 |

---

## 7. 开源项目参考与技术对照

> 目的：只做**技术对照与开发思路借鉴**（不考虑授权许可）。star 数为 2026-12 检索的约数，具体接口与实现以仓库当前代码为准。
> 组织方式：先给“功能模块 → 参考仓库”总览，再按模块给对照表与“可借鉴机制 → 本方案落点”，最后汇总为可执行的修订建议。

### 7.0 总览：本方案模块 → 参考仓库

| 本方案模块 | 首选参考仓库 | 核心可借鉴点 | 对应章节 |
|---|---|---|---|
| 桌宠壳 / 双窗口 / 流式对话 | desktop-pet、Desktop-pet(React)、Nexus、Cyrene-Agent、aileen-desktop | 透明置顶/点击穿透/气泡窗口/独立聊天窗/流式事件 | 4.1、4.2 |
| 角色表现与 Live2D 资料（后续可选） | Cyrene-Agent、Nexus、aileen-desktop、Any-Lover、BongoCat | 表情/动作/嘴型联动、标记协议；Live2D 运行时与导入校验留作后续可选 | 4.3.3 |
| AI 自定义角色 / 纸片人（模板与自动绑定参考） | Auto-live2D-beta、psd2live、Inochi2D、BongoCat | 分层 PSD 命名规范、自动锚点/差分/物理、PSD→moc3 自动流水线 | 4.3.1 / 4.3.3 |
| 性格 / 记忆 / 成长 / 情绪 | SillyTavern、MaiBot、AstrBot LivingMemory、self_evolution、mem0、memobase、companion-agent 调研 | 世界书关键词注入、总结游标 + 修订号、只追加记忆、画像槽位、关系阶段状态层 | 4.4 |
| 职业知识与检索 | SillyTavern World Info、LivingMemory、claude-mem、Octop | 关键词触发 + FTS5 trigram/二元组、渐进披露、预算截断 | 4.4.3 |
| 主动聊天 | astrbot_plugin_self_evolution、astrbot_plugin_ambient_chat、Cyrene-Agent、MaiBot | 评分分层（ignore/轻量/完整）、未完成话题线索、关注度加权、冷却与拦截 | 4.5 |
| CodeBuddy CLI 适配与用量 | acpx、ccusage、AIRI claude-code 插件、Nexus / Cyrene 的 CLI 接入 | NDJSON 结构化事件、队列/取消/权限/状态、用量幂等与分档计价 | 4.6 |
| 微博接入与 AI 运营 | zhaipress weibo 模块、Chilfish/weibo-sdk、wb_mcp、weibo-master、dsh-weibo-dive、dsh-xiaoheihe、Weibo-archiver、WeiboRoast、Comment-Robert | 端点 SDK 工程化、写作审核流、主动评论概率闸门、发送约束、解析限频、风格数据 | 4.7 / 7.5 |

---

### 7.1 桌宠壳、对话窗口与角色表现（含后续可选的 Live2D 资料）

> 注：一期只做纸片人自定义创建，不引入 Live2D 运行时；本节 Live2D 相关项目作为后续可选阶段的资料对照。

| 仓库 | 技术栈 | 亮点机制 | 对本项目的用法 |
|---|---|---|---|
| **FanyinLiu/Nexus** | Electron + React + TypeScript；Live2D（Cubism）；本地优先 | ① 导入 Cubism 模型**激活前检查资源**，缺动作/表情仍可显示并说明限制；② 长期记忆本机保存，**夜间整理检测矛盾并降权**，不把原始桌面内容送进模型；③ 内置多个形象（Mao/Haruka/Hiyori）；④ 语音输入/输出可选 | **最贴近本方案技术栈**：参考其窗口/渲染/IPC 工程组织与资源校验提示、夜间记忆整理 |
| **Playa-Cyrene/Cyrene-Agent**（约 800+ star，MIT） | Electron + TypeScript；`pixi-live2d-display` + Cubism Core；Windows | ① Live2D 置顶、鼠标交互、自然待机、**嘴型同步**；② 对话内容触发**表情/动作/状态/心情/桌面气泡**；③ 自研 **DMAE 记忆引擎（L0/L1/L2 多层）**；④ **根据时间与用户状态主动发起对话**；⑤ 多模式，其中 **Chat 模式不暴露、不调用任何工具**；⑥ 表情包面板与自动匹配 | 与需求几乎一一对应：参考其 Live2D 表现联动、分层记忆、主动对话触发、Chat 模式禁工具思路 |
| **haixu8396-png/aileen-desktop**（MIT） | Electron；`oh-my-live2d`（Cubism 2/3/4）；Windows NSIS + 便携版 | ① **标记协议**：动作/表情/停顿由角色在回复中自己写，括号动作与心理活动有档位（不用/极少/自然/较多）；回复节奏可调（单条/多条拆分）；② **上下文压缩**：保留最近 N 轮 + 更早压成摘要，用户消息带时间锚点；③ **人设生成室**：原型库（10 性格 + 10 身份）、已有角色模式、对话者身份 → 生成 500–1000 字人设；④ 导入 Live2D 文件夹或粘贴 `model3.json` URL；⑤ 多服务商流式对话 | 参考输出标记协议与档位、摘要压缩策略、人设向导原型库、模型导入方式 |
| **wubh2012/desktop-pet** | Electron + electron-vite + TS + PixiJS + pixi-live2d-display + Cubism Core | 透明无边框置顶、点击/抚摸互动、托盘、**独立气泡窗口跟随**并约束在工作区、位置/尺寸持久化、**本地 HTTP API 可由外部控制** | 桌宠壳与气泡窗口实现；本地 HTTP API 思路可用于将来“外部触发桌宠动作/说话” |
| **git2968/Desktop-pet** | Electron 33 + React 18 + Vite + TS + PIXI + lipsyncpatch + Vosk + MCP | Live2D 表情/动作、**AI 回复联动表情动作**、Persona 配置、离线语音输入、Hatch-Pet 精灵图桌宠、MCP 工具 | React + Electron + PIXI 组合验证；回复→表情/动作映射；精灵图桌宠作为纸片人之外的轻量选项 |
| **KoreaSpring/Any-Lover**（MIT） | 基于 Open-LLM-VTuber 二次封装的单 Windows 应用（Electron） | 桌宠/窗口双模式；本地离线语音（SenseVoice + Kokoro）；**长期记忆自动合并去重**；内置运行时与 ffmpeg 的开箱分发 | 参考“前后端融合为单 Windows 应用”的打包方式与记忆合并去重策略 |
| **moeru-ai/airi**（约 4 万级 star，MIT） | pnpm + Turborepo；Vue 3 + TS；桌面 Electron；`stage-ui-live2d`；VRM/MMD/Spine；DuckDB WASM/pglite 记忆；xsAI；`@moeru/eventa` IPC；插件与自托管后端 | Brain/Ears/Mouth/Body 四象限拆分；Live2D 驱动独立包；`airi-plugin-claude-code` 薄适配器；通过 `acpx` 经 ACP 调用编程智能体；Tauri→Electron 迁移经验 | 架构分层与 IPC 契约；Live2D 驱动解耦；Claude Code 插件与 ACP 接入思路 |
| **Open-LLM-VTuber/Open-LLM-VTuber**（MIT） | Python 后端 + Web 前端 + Electron 壳 | 语音对话与打断、Live2D、透明桌宠模式、离线 ASR/TTS/LLM；**情绪标签 + emoMap 查表**驱动表情（最易复刻的路线） | 语音管线与情绪→表情映射参考 |
| **ayangweb/BongoCat**（约 2.4–2.5 万 star，Apache-2.0） | Tauri + Rust + Vue 3 + Live2D（含 Cubism 5 支持） | 键鼠/手柄输入实时映射桌宠动作；状态机 + “动作阈值动态调整”；自定义模型放 `assets/models/custom`；资源占用低（约 10MB 级） | 可选：全局键鼠活动驱动桌宠小动作；模型目录管理与低占用渲染经验（栈为 Tauri/Rust，仅看思路） |
| **LorisYounger/VPet** | C# / WPF | 300+ 动画状态、摸头/拖拽/爬墙等互动、Mod/Workshop 插件体系 | 桌宠互动类型与状态机设计参考 |
| **semperai/amica**（约 1.6k star，MIT） | Tauri + Web 前端 + VRM（three.js）；Whisper + Silero VAD；多 TTS；本地/云模型 | 3D 角色表情与语音闭环；结构化 emotion 字段 + 实时口型（ChatVRM 一脉） | 情绪表达路线对照；本地模型/多 TTS 抽象 |

**Live2D 渲染与“情绪→表情”路线对照**

| 方案 | 来源 | 做法 | 评估 |
|---|---|---|---|
| LLM 在回复里输出 `[emotion]` 标签 + 后端 `emoMap` 查表 | Open-LLM-VTuber、aileen-desktop 标记协议 | 提示词约定输出格式，解析后映射到表情/动作 | **本项目首选**（流式正文 + 末尾控制行），离线任务用结构化 JSON |
| 独立情感分类小模型给文本打标 | SillyTavern 生态（约 28 情绪标签） | 回复后跑一次分类器换立绘 | 省算力但延迟一次模型调用；本项目暂不引入 |
| 结构化 emotion 字段 + 实时口型 | ChatVRM / Amica | JSON 返回情绪，驱动 3D 面部 | 与“流式标签”等价，用于非流式任务 |

**可借鉴的开发思路：**

1. **模型资源校验要“宽容 + 可解释”**（Nexus）：缺动作/表情不阻止加载，明确列出缺了什么、哪些效果会降级；与 4.3.1 的“参数存在性检测 + 降级”合并实现。
2. **标记协议 + 档位**（aileen-desktop）：除末尾 `[[emotion:xxx]]` 外，允许模型输出轻量动作/停顿标记，并在设置里提供“括号动作密度”档位，避免表现过度或不足；回复节奏支持“单条/多条拆分”，更接近真人聊天。
3. **人设生成向导 = 原型库 + 自定义**（aileen-desktop）：设定面板给“性格原型 × 身份原型 × 对话者身份”可选组合（先预置各 10 个），AI 一次生成 500–1000 字人设草稿再人工改，比从空白写 3–5 个 few-shot 更容易出效果。
4. **Chat 模式禁工具**（Cyrene-Agent）：对话链路固定禁工具/单轮，与 4.6.2 一致；未来若加“工作模式”再单独允许工具。
5. **嘴型同步与表现联动**（Cyrene-Agent、git2968）：先做“文本节奏/情绪切换”，TTS 口型放二期；情绪切换同时触发桌宠动作 + 气泡。

---

### 7.2 AI 自定义角色、分层立绘与 2D 自动绑定

> 注：纸片人模板槽位与自动预处理直接参考 Auto-live2D-beta；psd2live / Inochi2D 为 P2 预研，不纳入一期。

| 仓库 | 技术栈 | 亮点机制 | 对本项目的用法 |
|---|---|---|---|
| **lTwTlol/Auto-live2D-beta**（源自 852wa/Anime2.5DRig） | 浏览器端 JS/WebGL（+ Python 桌面版 WebView2） | 拖入**分层 PSD** 即刻自动 rig 与动画：① 自动左右拆分眼睛/眉毛/睫毛（连通域质心）；② **缺闭眼/闭嘴差分时自动生成**（按锚点缩放、颜色匹配）；③ 自动锚点检测（眼睑、虹膜中心、嘴、颈支点）；④ 发丝检测（最多 6 束）+ 双弹簧物理；⑤ 伪 3D 转头（分层视差 + 错切）；⑥ 呼吸/眨眼/口型/张合跨淡；⑦ 图层命名约定；⑧ MediaPipe FaceMesh 视线追踪 | **纸片人模板槽位规范与自动预处理的直接参考**；其图层命名约定可直接映射为模板槽位 |
| **tsunehimatoi/psd2live** | Java（编辑端）+ Rust 运行时 `p2lrt`（C/.NET/Godot/Web） | 分层 PSD → 自动流水线：图层语义识别 → 连通域双侧拆分 → 自适应三角网格 → 九轴面部经纬网与解耦变形器 → 头发多摆物理与果冻眼 → 循环待机动作；导出 `.cmo3`/`.moc3`；内置 **MCP 服务**供 AI 读写工程；不依赖 Cubism Editor | **“AI 生成 PSD → 自动变可动 Live2D 模型”的路线图级参考**（P2 预研，不纳入一期） |
| **Inochi2D/inochi2d**（约 1.9k star，BSD-2） | D 语言；WASM；`inochi-creator` 编辑端 | 开源 2D puppet 标准与参考实现；PSD 导入；自动网格（automesh 网格配置）；INP 单文件格式；与 Live2D 不兼容需重新绑定 | 开源绑定格式与自动网格思路参考（P2） |
| **ayangweb/BongoCat** | Tauri + Rust + Vue 3 + Live2D | 支持导入自定义 `.model3.json`（含 Cubism 5 加载提交）；模型目录管理 | 模型导入目录与版本兼容验证参考 |
| **guansss/pixi-live2d-display**（MIT） | TypeScript + PixiJS | Cubism 2/3/4 绑定；社区 lipsync 补丁版 | 后续可选阶段的 Live2D 运行时首选；一期不引入；Cubism 5 兼容届时实测 |

**Auto-live2D-beta 图层命名约定（可直接整理为模板规范）**

| 推荐图层名 | 内容 | 说明 |
|---|---|---|
| `face` | 脸部底图 | 锚点参考，必需 |
| `eyewhite` / `irides` | 眼白 / 虹膜 | 虹膜为视线与瞳孔缩放目标；自动左右拆分 |
| `eyelash` / `eye_close` | 睫毛 / 闭眼 | 眨眼时跨淡；缺失可自动生成 |
| `eyebrow` / `nose` | 眉毛 / 鼻子 | 眉毛跟随角度与上下移动 |
| `mouth_open` / `mouth_close` | 张嘴 / 闭嘴 | 口型驱动，缺失可自动生成 |
| `neck` / `topwear` / `bottomwear` / `handwear` / `headwear` | 颈 / 上衣 / 下装 / 手臂 / 头饰 | 呼吸、胸部弹动、手臂高度等驱动目标 |
| `front hair_1`、`back hair_1` … | 前发/后发分束 | 编号后缀作为独立发束物理分组 |

> 其他要点：保持图层扁平（不支持图层组）；建议方形画布（768–2048 已验证）；若“脖颈与躯干”重叠错乱，把脖子并入上衣图层效果更好。

**可借鉴的开发思路：**

1. 模板槽位直接采用上述命名（`face / eyewhite / irides / eyelash / eye_close / eyebrow / mouth_open / mouth_close / ...`），并补一份中文说明的 `template.json`；人工修图时按命名导出分层 PNG。
2. 纸片人运行时增加三项“自动化”能力，降低人工修图量：**自动补闭眼/闭嘴差分**（模板本身已带基准差分；自建角色时可按锚点缩放生成初版再人工修）、**自动锚点检测**（眼睑/虹膜/嘴/颈）、**发束双弹簧物理 + 伪 3D 转头**（可选，提升“活着”的感觉）。
3. 自动生成差分/检测失败的兜底：保持槽位可选，缺失时运行时降级（无 `eye_close` 用缩放滤镜近似眨眼；无口型差分只切换表情）。
4. P2 预研判断：psd2live 已能“分层 PSD → `.moc3`”，Auto-live2D-beta 已能“浏览器拖 PSD 即动”，两者结合可支撑未来“AI 出分层 PSD → 自动生成可动模型”的升级路线；一期不引入（Java/Rust 工具链与稳定性未知）。

---

### 7.3 对话人格、记忆、成长与主动聊天

| 仓库 / 项目 | 技术栈 | 亮点机制 | 对本项目的用法 |
|---|---|---|---|
| **SillyTavern/SillyTavern** | Node.js + 浏览器前端 | ① 角色卡 V2（description、personality、scenario、mes_example、first_mes、alternate_greetings、system_prompt、post_history_instructions）；② **世界书（World Info）**：关键词触发（主/次关键词、AND/OR/NOT、正则 key、大小写策略）、**递归激活**、注入**位置/深度（@D）**、顺序/概率、上下文预算；③ Summarize 滚动摘要；④ 向量存储 / RAG | **知识注入的最佳范本**：职业术语/口头禅/世界观短条目用“关键词触发”，长资料用 FTS 检索；Persona 字段设计与开场白（first_mes）借鉴 |
| **Mai-with-u/MaiBot**（约 7.1k star，GPL-3.0） | Python 3.12 + FastAPI + SQLite(SQLModel) + FAISS(SQ8) + sentence-transformers；微内核 + Protocol 接口 | ① 设计哲学“**最像而不是好**”（会犯错、有自己想法的生命体，不是万能助手）；② 实时思维/心流；③ **表达学习与黑话学习**；④ 基于图的长期记忆；⑤ 动态人格；⑥ 插件 Host-Runner 双进程 IPC；⑦ 多智能体共居 | 对话风格与“主动感”的设计哲学；记忆检索/写入分离；插件化边界（项目内不照搬其重型架构） |
| **AstrBotDevs/AstrBot + LivingMemory 插件** | AstrBot 插件；SQLite FTS5 + 可选 FAISS / 图谱 | ① 记忆经 `extra_user_content` **临时注入、不写入对话历史**；② **总结游标 + 修订号 CAS**：总结提交前校验修订号，被拒则补偿删除新记忆；③ 未总结轮数达阈值后台总结；④ **空闲后下一轮立即补一次总结**；⑤ 原文保留与检索索引分离；⑥ 近重复合并、相反陈述分开、`superseded_memory_ids` 取代标记；⑦ 双路检索（BM25 jieba+中文二元组 / 图谱 FTS5 trigram 短词回退）+ 融合权重（0.5 相关 / 0.25 重要 / 0.25 新鲜，衰减率 0.01）+ MMR + 预算截断 | **记忆系统实现细节的直接参考**：打分公式、空闲补总结、并发安全、取代机制 |
| **Renyus/astrbot_plugin_self_evolution** | AstrBot 插件；SQLite `engagement_state` | ① **主动发言评分分层**：<0.15 ignore、0.15–0.25 react（表情包）、0.25–0.35 text_lite（约 30–50 字轻量句）、≥0.35 full；② **未完成线索 `unfinished_cues`**（未答问题/没接的玩笑/未完话题，TTL 180s，持久化）；③ ActiveMotive 锚点优先级（延续话题/好奇探问/寻求连接/自我保护/轻松气氛）；④ 关系升级双信号：静态 `affinity` + 近期互动余韵（connected / missed / awkward / relief 加成或扣分）；⑤ Persona Arc 阶段递进 + Progress + 离线反刍 | **主动聊天引擎的骨架**：分层决策、未完成话题回访、互动余韵信号、人格阶段推进 |
| **AlionSSS/astrbot_plugin_ambient_chat** | AstrBot 插件（“聊天氛围组”） | 按时机翻关注会话新内容；按**兴趣/关注度加权**决定是否搭话；触发规则 + 拦截规则 + 冷却 + 并发控制 + 决策模型；支持单会话“手动触发一次”验证 | 主动聊天的“先拦截/评分、再决定是否生成”与调试入口（手动触发） |
| **mem0ai/mem0**（约 70k star） | Python/TS SDK + 多种向量库 | v3 路线：**单次 LLM 提取、只追加 ADD**（不原地覆盖），查询时融合语义 + BM25 + 实体链接 + 时间排序选最新事实；三级作用域 user/session/agent | 记忆**只追加 + 检索期选新**，避免 UPDATE/DELETE 丢历史；作用域划分 |
| **memodb-io/memobase**（约 3k star） | FastAPI + Postgres + Redis | 定位“只记用户，不记 agent”：**可配置槽位的用户画像**（主题 → 子主题）+ **事件时间线**；写入走 buffer 批处理摊薄 LLM 调用；读取仅 SQL、在线延迟低 | 用户画像槽位（称呼/工作/喜好/作息/雷点）+ 事件时间线；异步批处理抽取 |
| **Georgelemon1/companion-agent**（调研文档） | 文档 | 结论：开源项目普遍**缺少“好感度/关系阶段”的可见状态层**；国内情感陪伴产品有“事件簿”（阶段性羁绊摘要）与主动行为 | 印证本方案 4.4.5 的 `affinity` 阶段 + `growth_events` + “事件簿”面板方向正确 |
| **FanyinLiu/Nexus** | Electron + React + TS | 长期记忆：偏好/事件/关系线索；**夜间整理检测矛盾并降权** | 增加“夜间整理任务”：矛盾检测、旧事实降权/软退役 |
| **semperai/amica / Open-LLM-VTuber** | Tauri / Electron | 情绪表达系统（见 7.1 三条路线） | 情绪枚举与表现映射 |

**可借鉴的开发思路：**

1. **知识注入双通道**（SillyTavern）：短条目（术语、口头禅、职业规则、边界）走**关键词触发**并按“注入位置”拼到 system 之后，支持递归激活 1 级；长资料（行业文章/制度）走 FTS5 检索。两者共享一个预算上限（如合计 ≤300 字），避免与记忆抢上下文。
2. **记忆写入只追加**（mem0 v3）：不原地 UPDATE；冲突由检索排序选出最新，或在“夜间整理/总结”时标记 `superseded`，保留历史可追溯。
3. **后台总结的三个工程细节**（LivingMemory）：① 未总结轮数达阈值触发；② 长时间空闲后的下一轮**立即补总结**；③ 总结任务带**修订号 CAS**，提交前校验，被拒则丢弃/补偿，避免并发总结写坏游标。
4. **打分公式**（LivingMemory）：`score = 相关性×0.5 + 重要度×0.25 + 新鲜度×0.25`（时间衰减率约 0.01），取 top-k 后按字符预算截断；同类去重 + MMR 降冗余。
5. **主动发言分层**（self_evolution + ambient_chat）：每 5 分钟 tick 时先按触发源与“近期互动余韵/用户是否在忙/是否刚被忽略”算出分值；低分只记日志或给桌宠一个表情反应，中分生成一句轻量开场（30–50 字），高分才生成完整主动消息；支持“手动触发一次”用于调试。
6. **未完成话题回访**：`unfinished_cues`（上次你问的问题角色没答完、上次聊到一半的话题，TTL 可设 30–180 分钟）写入 `proactive_log` 或 `character_state`，下次主动聊天或下一轮对话优先接上，是“活人感”的关键来源。
7. **关系升级双信号**（self_evolution）：除每轮加固定好感外，记录最近一次互动的“余韵”（用户积极回应 connected / 没回 missed / 尴尬 awkward），作为主动消息的加成/降温信号。
8. **“事件簿”面板**（companion-agent 调研）：把 `growth_events` 与里程碑做成可翻阅的“事件簿”，让成长可见、可回看。
9. **用户画像槽位**（memobase）：在 Persona 之外为每个角色维护可配置槽位（称呼/时区作息/工作或学业/喜欢的食物/雷点/当前目标），由记忆抽取更新，注入时作为“你记得的关于 TA 的事”一小段。
10. **产品哲学**（MaiBot）：允许角色有小情绪、小失误与偏好，但不等于胡言乱语——安全边界与事实边界仍在 system prompt 中硬性约束。

---

### 7.4 CodeBuddy CLI 适配与用量统计

| 仓库 | 技术栈 | 亮点机制 | 对本项目的用法 |
|---|---|---|---|
| **openclaw/acpx**（约 3.5k star，MIT） | TypeScript；面向 Agent Client Protocol (ACP) 的无头客户端 | ① **NDJSON 结构化事件**（thinking/tool/done），不做 PTY 抓取；② 持久会话/命名会话/一次性 `exec`；③ 提示队列 + `--no-wait`；④ **协作取消**（`session/cancel`）；⑤ 权限模式（从逐项审批到全部拒绝/批准）；⑥ `--cwd` 边界；⑦ `status` 检查运行/死进程/无会话；⑧ `--format text/json/quiet`；⑨ `--agent` 接自定义 ACP 服务；AIRI 通过 acpx 调用编程智能体 | `CodeBuddyCliProvider` 的接口形态蓝本：队列、取消、状态探测、结构化事件、权限边界；阶段 0 可评估 CodeBuddy 是否支持 ACP 以复用 acpx |
| **ryoppippi/ccusage**（MIT） | Rust CLI（npm 分发） | ① 解析本地 JSONL 用量：**按消息唯一 ID 幂等去重**（resume/压缩导致同消息多次出现，直接累加会翻倍）；② 四档计价：input / output / cache 写入 / cache 读取；③ daily / monthly / session / **blocks（5 小时计费窗口）**；④ `--json` 给程序消费；⑤ 明确“估算非账单” | 本地用量账本：以 CLI `result` 的 usage 为准 + 幂等键 + 分档记录 + “估算值”声明；可按 5 小时窗口观察速率 |
| **moeru-ai/airi 的 `airi-plugin-claude-code`** | Node 薄插件 | 用 Hook（UserPromptSubmit）把 stdin JSON 经 Channel 广播；每次新起进程；stdin 非 TTY/空即非零退出；插件本身不做业务 | 参考“**薄适配器**”原则：Provider 只做进程/协议/清洗，业务逻辑在 `chatService` 等上层 |
| **Nexus / Cyrene-Agent** | Electron + TS | 通过 CLI/Agent 适配层接外部编程智能体与多模型 | 印证“用本机编程 CLI 当推理通道”的可行性 |

**可借鉴的开发思路：**

1. **Provider 接口按 acpx 抽象**：`startTask(prompt, { system, model, tools, cwd }) → { events: AsyncIterable<Event>, cancel(), status() }`；事件类型固定为 `delta（文本增量）/ result（含 usage）/ error / done`。上层 `chatService` 只消费事件流，不关心底层是 `-p` 还是 ACP。
2. **严禁 PTY 解析**：只用 `-p` + `--output-format stream-json/json`，按 JSON 事件边界区分正文/统计/错误；解析失败降级为 json 非流式。
3. **排队 + 协作取消**：同一时刻单进程串行；用户点“停止”= kill 子进程并标记 `aborted`（写回消息状态，不当作错误）；应用退出时清理子进程。
4. **用量幂等**：`llm_usage` 以 `session_id + message_id`（或 `request_id`，以 CLI 实际输出字段为准）为幂等键，重复记录只更新不累加；分别记录 input/output/cache token 与耗时；UI 标注“估算值，真实余额以 CodeBuddy 客户端为准”。
5. **权限边界**：文本类任务 `--disallowedTools` 关闭全部工具 + `--max-turns 1`；生图任务仅放行 `ImageGen`；`cwd` 固定为专用空目录。

---

### 7.5 微博接入与 AI 运营（写作 / 评论专项）

> 先给结论：**有可参考的开源代码，但没有“罗伯特复刻”式的成熟大项目**（原因见本节末尾“生态判断”）。下面按「接入与协议 SDK」「写作（生成 → 审核 → 发布）」「评论（生成 / 自动评论 / 回复）」三组给出，并单列通用自动互动风控参考。

#### 7.5.1 接入、协议与写操作 SDK

| 仓库 | 技术栈 | 亮点机制 | 对本项目的用法 |
|---|---|---|---|
| **zhaipress weibo 模块**（本地既有） | TypeScript（纯 Node + 7 个 vscode 外围文件） | 网页版 AJAX 全链路；1.2s 最小间隔 + 先占位再等待；仅 network/upstream 重试且写操作不重试；写互斥 `WriteGate`；稳定指纹 `fp`；错误六分类；发博（图床换 pid → update）、评论/回复/评论并转发、转发、删除 | 直接移植（详见 4.7.2） |
| **Chilfish/weibo-sdk** | TypeScript（ESM-only）；axios/fetch 可注入 Transport；Zod；citty CLI；tsdown 构建 | ① 四层架构：门面 `WeiboSDK` → 领域 Service → 基础设施（Fetcher / Auth / RateLimit）→ raw/domain 数据层 + 统一错误层；② **EndpointSpec + Zod 集中定义端点**（argsSchema / buildResource / okPolicy / schema）；③ 结构化错误 `WeiboSDKError(code/level/retryable)`；④ **会话自检 selfCheck**（`ajax/profile/detail` 判 Cookie 有效性）；⑤ **真实响应 fixture 驱动 + 结构快照检测 schema 漂移**；⑥ Ports/Core/Plugins 三层扩展（明确不采用多账号 token 池）；⑦ CDN 下载只带 Referer 不带 Cookie | **移植/重构 zhaipress weibo 模块的工程化蓝本**：端点定义范式、错误可重试标记、会话自检、fixture 与 schema 漂移检测；可作为二期替代自维护传输层的候选 |
| **LiDuan520/wb_mcp**（微博生活助理 MCP；有 GoldenSupremeSaltedFish 等分叉） | Electron + TypeScript + MCP（STDIO / HTTP / SSE）；API 封装、工具定义、任务调度、日志 | 工具直接覆盖本项目所需：`post_weibo(content, images, location)`、`reply_comment(postId, commentId, reply)`、`get_mentions(limit)`、`get_comments(limit)`、`like_post / like_comment`、`follow / unfollow`、`get_status`；分叉版另有 `search_posts`、`get_hot_topics`、`post_comment`、`task_scheduler`；行为模板（casual / professional / stealth / fast）含 UA、视口、随机等待；限流 `REQUEST_RATE_LIMIT` / `REQUEST_INTERVAL_MS`；验证码页检测、JS 执行重试；导出 JSON/CSV | **形态最接近“Electron 桌面 + 微博助理”的参考**（目录 `src/main / tools / api / auth / utils` 与本方案 2.3 近似）；借鉴工具参数设计、任务调度与模板化配置；**不照搬**反检测/指纹伪装（与保守风控原则冲突），只保留限流、随机延迟与日志 |
| **qinyuanpei/mcp-server-weibo**（MIT） | Python（FastMCP，uvx 运行）+ `weibo-cli` | 只读数据：用户 / 微博 / 热搜 / 评论 / 话题 / 关系；默认自动申请访客 Cookie；CLI 可扫码登录保存本机会话（二维码协议参考 RicterZ/mcp-server-weibo）；含“人格画像报告”Skill | 二期扫码登录与只读数据源参考；也印证“能读的 MCP 多、能写的少” |
| **MerlinCN/WeiboBot** | Python；H5 API（Cookie）；异步事件驱动 | `@bot.onNewWeibo / onMentionCmt / onNewMsg / onTick` 事件装饰器；主动 `post_weibo` 等 | 二期补“@我的/评论我的”消息源时的事件模型参考 |
| **dreammis/social-auto-upload**（约 1.7–1.8 万 star，MIT） | Python + Playwright + CLI + Agent Skills | 登录态持久化 storageState、多平台（含微博）发布、定时；CLI 包装成 Agent Skill | 未来多平台矩阵扩展参考；“CLI/Skill 便于调试”的形态参考 |

#### 7.5.2 写作（热点 / 草案 → 润色 → 审核 → 发布）

| 仓库 | 技术栈 | 亮点机制 | 对本项目的用法 |
|---|---|---|---|
| **wangchao0502/weibo-master**（微博账号智能管家） | Node.js + Express + node-cron + SQLite + axios + dayjs；原生 HTML/CSS/JS 控制台 | ① **热点草稿生成**：多来源话题聚合（微博热搜 / 知乎热榜 / Google 新闻，可启停与设优先级，微博热搜可配排名区间）→ 内容板块匹配（科技 / 财经 / 娱乐…）→ 大模型生成正文，无命中则按板块自由发挥；② “每日一善”固定话题草稿；③ **AI 润色**（只润色正文，或同时润色图片；失败保留原草稿不写脏数据）；④ **图片生成**（OpenAI 兼容 / DashScope qwen-image，多图构造不同 prompt，宽高可配）；⑤ **草稿状态流转 pending → approved / rejected / sent** + 逻辑删除；⑥ 微博 OAuth 登录 + 账号/帖子统计同步（阅读、点赞、评论、转发）；⑦ 通知中心（飞书/自定义 webhook，已读）；SQLite 定时备份；配置中心 | **写作模块最完整的参考**：草稿状态机、热点→板块→生成流水线、AI 润色、统计同步与通知；接入层仍走官方 OAuth，本项目把接口层换为 zhaipress 模块即可 |
| **Shawn-TKD/echo**（Echo — AI Social Agent） | Chrome 扩展 + StepFun API；本地存储，无后端 | 多平台（X / 微博 / 小红书 / Instagram / LinkedIn）AI 代笔：**人格设定**（背景、立场、语言风格）、**记忆系统**（记录互动历史避免重复）、图文一键生成（文字 + AI 配图）、有图片时自动切换 vision 模型读图、**Queue 审核后再发送**（可关自动点赞/关注） | 借鉴“人格设定 + 互动历史去重 + 审核队列 + 先读图/读帖再写”；扩展注入形态不需要照搬 |
| **zhangyanhui/weibo-auto-publisher** | Python；通义千问 + 模板回退；定时任务 | 模块化：content_generator（AI / 模板双模式）→ weibo_poster / weibo_client → weibo_hot_search → post 定时发布；从热搜评论抓取真实用户名 @互动 | 参考模块拆分与“AI 失败回退模板”；**不采用**随机 @陌生人（骚扰与风控风险） |
| **shiro123444/social-media-ai-system**（HotFlow AI） | Python；Microsoft Agent Framework + MCP + DeepSeek | 顺序 Agent 工作流：感知（15+ 平台热榜，daily-hot-mcp）→ 认知（慢思考分析爆款潜力）→ 创作（平台风格文案/标签/配图建议）→ 行动（xiaohongshu-mcp 发布） | 参考“热点感知 → 分析 → 创作 → 发布”的四段拆分；本方案把“行动”改为人工审核后发布 |
| **wecode-ai/openclaw-weibo** | OpenClaw 插件 | AI 助手通过微博私信被调用（私信 → 命令）；发帖能力有限（可发超话社区） | 仅作“私信入口”思路参考，不纳入一期 |
| **MincongZhou/dsh-fengge-persona**（人设提示词插件，非微博） | 可开关的全局人设提示词段 | 区分“评论型”与“陪伴型”人设；写明“人设只改措辞，不改事实、数字、命令”的干活边界；默认关闭避免污染 | 借鉴到 Persona：微博运营人设与桌宠陪伴人设分开配置，并加入“事实/数字/命令不变”的边界条款 |

#### 7.5.3 评论（生成 / 自动评论 / 回复）

| 仓库 | 技术栈 | 亮点机制 | 对本项目的用法 |
|---|---|---|---|
| **dsh-weibo-dive**（DeepSeek Harness 插件） | 父进程调度 + headless 子进程执行 | ① 醒来窗口（如 19:00–23:00）内醒 n 次；② 每轮掷骰子 `commentChance`（默认 0.35）决定是否回帖；③ 子进程内**模型自己刷一轮**（帖子含 id、正文、赞评转）→ 判断该不该回、回哪条 → `weibo_comment` **先预览再 confirm 发送** → 值得记的写日记 → 输出 `<<<总结>>>`；④ 人设与配置由模型通过工具自己读取；⑤ 用环境变量禁用子进程重复调度 | **最接近“罗伯特式主动评论”的参考**：调度与执行分离、概率闸门、先预览后确认、读帖后再决定回哪条；对应本方案 4.5 触发评分 + 4.7 审核台 |
| **fbbDirge/dsh-xiaoheihe**（小黑盒插件，机制平台通用） | 插件；扫码登录 + Cookie 备用 | 自动浏览 / 自动评论（按作者、可指定/不提及用户）/ 自动回复（默认每 180 秒检查，单条最多 5 次后停止并保留原因）/ 定时发帖（独立发帖人格，AI 选分区话题，最多 1 张梗图）/ 自己帖子回复 / **回复队列持久化**（失败与超额按账号继续，未知结果待确认）/ 发言人格（通用 + 独立回复人格）/ 评论记录（最近 100 条含正文、来信与发送状态）/ **谷时策略**（工作日谷时、周末、节假日、补班）/ **发送约束**（每日额度、共享冷却、账号去重、**发送结果未知时不自动重试**）/ 黑话词库人工确认 | 自动互动的**风控与状态机清单**可直接照搬到微博运营：额度、共享冷却、去重、未知不重试、失败原因保留、评论记录；平台不同但机制一致 |
| **Huanshere/WeiboRoast**（微博吐槽大会，MIT） | Python + Streamlit + weibo-crawler + GPT；`prompts_storage.py` 管理提示词 | 抓取指定用户近 20 条原创微博 → 生成“毒舌/吐槽”风格评论；模型可配置 | 评论风格提示词结构与“先读一批帖子再评”的上下文组织；其攻击性风格需加安全过滤，不直接沿用 |
| **kankan2351/weiboChatlog**（CocoonChat） | Python + 浏览器自动化 + OpenAI 兼容模型 + SQLite + Chroma | 微博群聊轮询监控，识别 @机器人 的请求 → LLM 回复；上下文管理与消息持久化；Docker 部署 | “被 @ 触发 + 上下文管理”的极简实现；二期 @ 回复链路参考 |
| **Kaze287/CommentRobot** | Python + 浏览器自动化 + 情感分析 | 关键词 + 导向词 + 情感分析 → 安抚式回复 | 触发策略与情感分级思路参考 |
| **chaiqingao/SinaWeiboBot**（官方 API 路径） | Python + 开放平台 API + LangChain + APScheduler | 互关用户 @ 机器人时 LLM 自动回复；安全域名与 `rip` 参数实践 | 官方 API 参数细节与 LLM 回复骨架（接入层不采用） |
| **FDUDataNET/Comment-Robert** | 数据集 | 55.7 万帖子 / 102.8 万条 @CommentR 回复；含帖子、评论、用户 | 评论风格 few-shot 抽取、评测集 |
| **JLU-Liupeilin/weibo_robert_llm**（及 `ChenChiShui/weibo_robert_llm`，MIT） | PyTorch + TRL + PEFT + vLLM；Qwen3-4B；LoRA | SFT → Reward Model → DPO / GRPO 多阶段后训练流程（数据转换、训练、推理对比脚本齐全） | 后期若做风格微调的现成流水线；一期只用 few-shot |

#### 7.5.4 生态判断：为什么没有“罗伯特复刻”大项目

1. **罗伯特是微博官方账号**（2023-07 上线，2023-12 更名，2024-03 支持楼中楼），代码未开源；外部只能从交互数据（Comment-Robert）反推风格。
2. **官方开放平台写接口收紧**（需应用审核、安全域名、权限受限），写操作代码大多转向网页 AJAX/Cookie（zhaipress、weibo-sdk、wb_mcp）或浏览器自动化（CommentRobot、CocoonChat、social-auto-upload），这类项目天然小众、易停更。
3. **微博改版频繁、风控严格**，作者不愿做大做强；多数项目只有几十 star，或只做“读”或只做“发”一半。
4. **难点在生成侧而非接口侧**：人设一致、读帖后回应、避免“已读乱回”、内容安全，这些大多写在提示词里，很少沉淀为通用开源模块。

→ 因此本项目的合理组合：**接入层**用 zhaipress 模块（工程化参考 weibo-sdk），**写作与审核流**参考 weibo-master，**评论决策**参考 dsh-weibo-dive + self_evolution，**风控状态机**参考 dsh-xiaoheihe，**评论风格**参考 Comment-Robert / WeiboRoast。

**可借鉴的开发思路：**

1. **评论拉取限频**（Weibo-archiver）：审核台预览帖子时默认拉前 3 条热评 + 博主评论（≤15 条），避免触发 418；翻页仅用户主动点击。
2. **草稿/审核状态机**（weibo-master + dsh-xiaoheihe）：`pending → approved / rejected / sent` 四态 + 逻辑删除；失败不写脏数据；每次发送保留状态与原因；可用托盘/系统通知替代飞书 webhook。
3. **AI 润色**（weibo-master）：审核台选中候选 → 输入修改建议（如“更毒舌一点/更简短”）→ 只重写文案，可选重做配图；失败保留原稿。
4. **热点选题流水线**（weibo-master）：微博热搜为主 → 板块匹配 → 未命中则按角色职业/兴趣自由发挥；一期只做微博热搜，其他来源可选。
5. **主动评论的概率闸门 + 醒来窗口**（dsh-weibo-dive）：不是“看到就回”，而是“活跃时段内按概率醒来 → 读帖 → 决定回哪条 → 预览确认”；与 4.5 的免打扰/冷却叠加，手动触发用于调试。
6. **先读帖（含图）再评**（WeiboRoast / echo vision）：生成前读取正文、评论与图片（CodeBuddy CLI 若支持读图，阶段 0 核实）；按帖子情绪选择安抚/接梗/吐槽语气；攻击性风格必须经过安全过滤。
7. **发送约束清单**（dsh-xiaoheihe）：每日额度、共享冷却、目标去重、单条最多尝试 N 次后停止并保留原因、**发送结果未知不自动重试**（与 zhaipress 写操作不重试一致）、“谷时策略”（避开整点/凌晨集中操作）。
8. **会话自检与 schema 漂移**（weibo-sdk）：启动或首次请求前用 `profile/detail` 判 Cookie 有效性；用真实响应 fixture + 结构快照检测接口改版，改版只在端点层修。
9. **人设边界条款**（dsh-fengge-persona）：微博运营人设独立于桌宠陪伴人设；写明“只改措辞不改事实/数字/命令”，防止把“锐评语气”带进事实判断。
10. **工具化/MCP 化**（wb_mcp、mcp-server-weibo）：把微博读写封装成参数化工具，既方便本机调试 CLI，也方便将来让 CodeBuddy CLI 以受控方式调用；写工具默认不自动执行，仍需审核闸门。
11. **Agents 编排参考**（HotFlow AI、dsh-weibo-dive）：热点感知 → 判断 → 创作 → 审核 → 执行的流水线拆分，与 4.7.3 运营流程一致；“行动”阶段保留人工确认。

---

### 7.6 知识库与检索（FTS5 / 轻量 RAG）

| 仓库 | 机制要点 | 对 FTS5 轻量方案的启发 |
|---|---|---|
| **claude-mem** | SQLite FTS5 + Chroma；观察者代理压缩事件为结构化观察；**渐进披露**：先返回 50–100 token 的紧凑索引，再按需展开时间线，最后按 ID 取 500–1000 token 全文 | 检索先给标题/摘要命中，再按预算取片段；上下文开销随展开量增长 |
| **Octop / octop-memory** | 零外部依赖、Python 标准库 + SQLite FTS5 词法召回；流转 RawEvent → Candidate → AtomCard → EntityPage；手写 `USER.md`/`MEMORY.md` 优先；冲突旧事实软退役 | 词法检索对个人自用已足够；画像/偏好可用“手写覆盖 + 自动抽取”两级优先级 |
| **AstrBot LivingMemory** | BM25（jieba 词元 + 中文连续段二元组）+ FTS5 trigram（短词回退普通匹配）；融合 + 新鲜度衰减 + MMR | 中文 FTS5 分词兜底方案与打分权重直接可用 |
| **agent-memory (Tigerless)** | Markdown 为真相源 + YAML frontmatter `valid_from/invalid_at`；索引可删除重建；`--as-of` 回溯 | 知识/画像可导出为可读文件；索引只作缓存 |

**可借鉴的开发思路：** 职业知识与记忆统一用 SQLite FTS5；中文检索采用“trigram 虚表 + 2-gram 分词兜底”；`kb_docs` 与 `kb_chunks` 分离并保留 `title_path`；检索后按 `score = 相关×0.5 + 重要×0.25 + 新鲜×0.25` 排序并按字符预算截断；`doc.enabled` 控制启停；个人数据量下无需向量库。

---

### 7.7 可落地的修订建议（借鉴 → 改动）

> 注：章节号已按“一期只做 AI 自定义创建、不导入 2D/Live2D 模型”修订；4.3.3 为后续可选内容。

| # | 借鉴来源 | 具体改动 | 对应章节 | 优先级 |
|---|---|---|---|---|
| 1 | Nexus | （后续可选）Live2D 模型导入时：缺动作/表情仍可显示并列出缺失资源与降级效果；一期不涉及 | 4.3.3 | P2 |
| 2 | Auto-live2D-beta | 纸片人模板槽位采用其图层命名约定；增加自动补闭眼/闭嘴差分、自动锚点检测、发束双弹簧物理的初版实现（可简化） | 4.3.1 | P0 |
| 3 | aileen-desktop | 输出标记协议加“括号动作/停顿”档位（不用/极少/自然/较多）；回复节奏支持单条/多条拆分 | 4.4.7 | P1 |
| 4 | aileen-desktop | 角色创建向导加“原型库”（性格 × 身份 × 对话者身份）生成人设草稿 | 4.3.1 / 4.4.1 | P0 |
| 5 | SillyTavern | 职业知识双通道：短条目关键词触发（递归 1 级、注入位置、预算）+ 长资料 FTS5 | 4.4.3 | P0 |
| 6 | mem0 v3、LivingMemory | 记忆只追加；检索期按相关/重要/新鲜选新；冲突在夜间整理标记 superseded | 4.4.4 | P0 |
| 7 | LivingMemory | 总结任务带修订号 CAS；空闲后下一轮立即补总结；未总结轮数阈值（4–6 轮）触发 | 4.4.2 / 4.4.4 | P0 |
| 8 | self_evolution、ambient_chat | 主动聊天先评分/拦截再生成：ignore / 轻量一句 / 完整消息；手动触发入口；连续忽略降频 | 4.5 | P0 |
| 9 | self_evolution | 未完成话题线索 `unfinished_cues`（TTL 30–180 分钟）用于主动开场与下轮接续 | 4.5 / 4.4.4 | P0 |
| 10 | self_evolution | 关系升级增加“互动余韵”信号（connected / missed / awkward / relief） | 4.4.5 | P1 |
| 11 | ccusage | 用量账本：幂等键（会话 + 消息/请求 id）、分档记录 token、明确“估算值”标注 | 4.6.2 | P0 |
| 12 | acpx | Provider 接口：队列、取消、状态探测、NDJSON 事件模型；阶段 0 验证 CodeBuddy 是否支持 ACP 以便复用 acpx | 4.6.2 | P0 |
| 13 | Weibo-archiver | 评论预览限频：前 3 条热评 + 博主评论，≤15 条 | 4.7.3 | P0 |
| 14 | WeiboBot | 二期 `api/mentions` 按事件模型设计（提及我的评论 / 回复 / 关注流） | 4.7.1 | P1 |
| 15 | MediaCrawler | 二期内嵌 BrowserWindow 扫码登录取 Cookie | 4.7.3 | P1 |
| 16 | BongoCat | 可选：全局键鼠活动触发桌宠小动作（打字/点击反应） | 4.1 | P2 |
| 17 | Auto-live2D-beta、psd2live、Inochi2D | 预研“AI 生成分层 PSD → 自动生成可动模型（moc3 或 Inochi2D INP）” | 4.3.3 | P2 |
| 18 | weibo-master | 审核台草稿状态机 pending → approved / rejected / sent + 逻辑删除；AI 润色（失败保留原稿）；热点选题流水线（热搜 → 板块匹配 → 生成） | 4.7.3 / 4.8 | P0 |
| 19 | dsh-weibo-dive | 主动评论“醒来窗口 + 概率闸门 + 读帖后决定 + 预览再确认”，手动触发调试 | 4.5 / 4.7.3 | P1 |
| 20 | dsh-xiaoheihe | 发送约束清单：每日额度、共享冷却、目标去重、单条最多尝试 N 次后停止并保留原因、发送结果未知不重试、评论记录（最近 100 条与状态） | 4.7.3 | P0 |
| 21 | Chilfish/weibo-sdk | 会话自检（profile/detail 判 Cookie）、真实响应 fixture + 结构快照检测 schema 漂移、结构化错误带 retryable | 4.7.2 | P0 |
| 22 | echo、WeiboRoast | 先读帖（含图，若 CLI 支持读图）再生成；按帖子情绪选语气；攻击性风格过安全过滤 | 4.7.3 | P1 |
| 23 | wb_mcp | 微博读写工具参数化（post_weibo / reply_comment / get_mentions / get_comments 等），可提供本地 CLI/MCP 调试；写工具默认不自动执行 | 4.7.2 / 4.8 | P2 |
| 24 | dsh-fengge-persona | 微博运营人设与桌宠陪伴人设分开配置；增加“只改措辞不改事实/数字/命令”的边界条款 | 4.4.1 | P1 |
| 25 | weibo-master、echo | 生成前接入多来源热点（一期仅微博热搜）+ 角色表情/配图建议 | 4.7.3 | P2 |

**选型结论**：技术实现上最值得逐文件精读的是 **Nexus**、**Cyrene-Agent**、**aileen-desktop**（同栈 Electron + React/TS + 记忆 + 主动对话）；机制上最值得照搬的是 **SillyTavern World Info**（知识注入）、**AstrBot LivingMemory + self_evolution**（记忆与主动发言）、**Auto-live2D-beta**（分层立绘规范）、**ccusage**（用量幂等）。**微博方向**：接入与工程化参考 **Chilfish/weibo-sdk**（配合本地 zhaipress 模块），写作与审核流参考 **wangchao0502/weibo-master**，主动评论决策参考 **dsh-weibo-dive**，发送约束参考 **fbbDirge/dsh-xiaoheihe**，工具封装参考 **LiDuan520/wb_mcp**，评论风格数据参考 **Comment-Robert / weibo_robert_llm**，解析与限频参考 **Weibo-archiver**。

---

## 8. 实施计划

> 一期不含 Live2D 模型导入与运行时，角色只做 AI 自定义创建（纸片人模板）：单人全职估算约 **11–12 周**；2 人可压缩到约 7 周。

### 阶段 0 · 验证（第 1 周）

| 验证项 | 内容 | 结论用途 |
|---|---|---|
| CLI 文本能力 | `codebuddy -p` 的 `stream-json` 是否增量、`--include-partial-messages` 是否可用、`--append-system-prompt`、`--model`、禁工具后行为、单轮耗时与积分消耗 | 决定流式解析与上下文预算 |
| CLI 生图能力 | 版本 ≥ 2.39.0；`--text-to-image-model`；`-p` 下 ImageGen 的最小权限参数；输出落盘 `generated-images/`；耗时、积分消耗、尺寸/风格控制 | 决定模板与配图通道；不可用则启动兜底 |
| 微博模块冒烟 | 拷贝 `transport/api/comments/reposts` 到最小 Electron 工程；粘贴 Cookie 后读关注流、读评论、发测试评论并删除 | 确认移植可行与错误码提示 |
| 纸片人渲染原型 | 分层贴图加载、锚点叠加、呼吸/眨眼/口型/情绪切换、点击互动；不需要 Live2D 相关库 | 定纸片人模板规格与运行时方案 |

**验收**：四项各有书面结论；生图可用性明确；微博能完成一次真实评论与删除；纸片人原型可跑通。

### 阶段 1 · 桌宠 + 角色工坊 + 对话窗口（第 2–4 周）

- Electron 双窗口（桌宠透明置顶/点击穿透/托盘/自启/位置记忆 + 对话窗口 IPC 流式）；单实例锁；控制面板窗口骨架。
- 纸片人模板运行时：分层渲染、程序化动效、情绪→槽位映射、鼠标视线偏移、点击/拖拽互动。
- 角色工坊：AI 创建向导（角色设定 → 槽位首版出图 → 人工修图上传 → 锚点/调色微调 → 预览 → 入库）、模板管理、角色库。
- 3 个纸片人模板首版（AI 出图 + 用户人工修，可与开发并行）；差分/锚点自动预处理（可选自动补闭眼/闭嘴差分）。
- CodeBuddy CLI Provider：串行队列、隔离 cwd、超时重试、流式解析、清洗兜底；用量账本 + 每日上限。
- 对话窗口：消息流、流式、快捷 chips、历史分页、清空会话、未读。

**验收**：能从零“角色设定 → AI 出图 → 人工修 → 槽位导入 → 桌面互动”跑通一个新角色；对话流式 + 表情联动；CLI 用量被记录。**不包含**任何外部 2D/Live2D 模型导入。

### 阶段 2 · 性格、职业知识与成长（第 5–6 周）

- Persona 编辑面板（性格、口头禅、职业、定位、few-shot、关系阶段文案、硬性边界）。
- 职业设定向导 + 职业知识卡生成（CLI 结构化输出，可编辑）。
- 资料导入（粘贴 / `.md` / `.txt`）→ 分块 → FTS5 入库；检索注入对话；文档管理。
- 分层记忆：会话摘要、长期记忆异步抽取与过滤、记忆管理面板；关系/成长规则、里程碑、离线回访提示、情绪→表现映射；上下文预算控制。

**验收**：设定职业后多轮对话自然使用职业视角与术语且不编造；换角色知识不串；记忆可查可删；成长阶段变化可感知。

### 阶段 3 · 主动聊天（第 7 周）

- 触发引擎（定时随机/空闲/时段/记忆回访/成长事件）、免打扰与冷却/每日上限/忽略降频、未读与托盘通知、设置页。

**验收**：开启后每日 1–3 次自然主动开场；免打扰时段零打扰；连续忽略 2 次后当天停止；关闭后完全不触发；应用重启后状态不重复。

### 阶段 4 · 微博半自动运营（第 8–11 周）

- 移植完整 `weibo` 模块 + IPC 服务层 + Cookie 管理（safeStorage）。
- 运营画像 ContentProfile（由职业派生 + 可编辑）：细分方向（人像/风光…）、内容支柱与配比、视觉风格指南、话题标签、事件关注表、评论对象白名单、禁忌边界；独立的微博运营人设 `weibo_persona`。
- 内容源：关注流增量、热门流、热搜、指定博主主页、指定帖子评论区、手动选帖；去重与黑名单。
- 原创内容生成（独立 prompt 模板 + JSON 输出）：
  - 知识帖：检索知识库 → 技巧/误区 → 引用 kb_refs + 示意图；
  - 作品帖：虚构拍摄场景 → 创作思路 + 同系列原创图；
  - 事件帖：事件卡（事实要点 3–5 条 + 来源链接）→ 角色视角切入 + 风格化示意插画；
  - 观察互动帖：观点/问答/投票。
- 事件源与事件卡：微博热搜 / 关注流 / 关注博主发帖 / 手动录入 → 命中事件关注表 → 事实要点 + 相关性评分 → 事件候选池（不直接生成）。
- 评论 / 转发：只针对垂直行业博主与赛道相关帖（白名单 + 关键词），且必须通过时事 / 敏感分级；读帖后 140 字内回应；不搬运源帖图片。
- 内容安全闸门（硬规则）：内置时事 / 敏感分类词库（可扩充、不可关闭）；事件分级只保留行业事件；生成前与发送前各校验一次，命中即丢弃；**不对时事与敏感内容做评论或转发**；审核台不提供强制放行。
- 原创性校验：与源文本 n-gram 重合检查、禁止图生图与搬运他人图片、图片仅 ImageGen 新生成、文案与配图 AI 显式标识。
- 审核台：按支柱分 tab、来源与生成依据展示、发送 / 编辑 / 重写 / 重新出图 / 丢弃、手动“按角色生成一条”、内容日历。
- 发布执行：幂等任务表、冷却、每日额度（默认发博 ≤2 条、评论 ≤10 条）、失败不重试、错误码分流提示。

**验收**：设定摄影师（人像 / 风光）后，能生成：① 一条带原创配图的摄影技巧帖（引用知识卡要点）；② 一条原创作品帖（同系列图）；③ 命中航展 / BW 等事件的事件帖（事实要点有来源、配图为示意插画、无他人图片）；④ 一条行业博主帖子的评论候选；⑤ 时事 / 敏感样本（社会突发事件、涉政话题等）在生成前被直接丢弃、不产生任何候选，编辑后发送前二次校验仍能拦截；⑥ 行业事件只产出原创事件帖，不产生针对事件的评论 / 转发候选；审核台显示原创校验与 AI 标识；同一帖不重复评论；登录过期 / 限流提示清晰；每日发博 / 评论额度生效。

### 阶段 5 · 打磨（第 12 周）

- NSIS 安装包与干净 Windows 机器验证；日志与错误提示；设置页；可选：内嵌登录取 Cookie、TTS/语音、`api/mentions.ts`（@我的）。Live2D 相关能力（模板换肤/模型导入）不在本期范围，列为二期评估项。

### 工作量拆分（一期）

| 模块 | 人日 |
|---|---|
| 纸片人运行时（分层渲染 + 动效） | 3–4 |
| 角色工坊 UI（向导/槽位上传/锚点与调色微调/预览/角色库） | 3–4 |
| AI 设定生成 + ImageGen 出图适配 + 差分/锚点预处理 | 2–3 |
| 模板首版出图流水线与规格文档 | 1 |
| 模板人工修图（用户侧） | 每模板 0.5–1（并行） |
| 对话窗口 | 1.5 |
| 主动聊天引擎 | 1.5–2 |
| 职业知识卡 + 知识库检索注入 | 2–3 |
| 记忆异步抽取与面板 | 1 |
| 运营画像 ContentProfile + 内容支柱模板（知识/作品/事件/评论） | 1–1.5 |
| 事件源/事件卡 + 原创性校验（相似度、事实来源、配图规则） | 1–1.5 |
| 内容安全分级规则 + 双重校验（生成前 / 发送前）+ 安全隔离区 | 0.5–1 |
| 审核台支柱分栏 + 内容日历 + 手动生成 | 0.5–1 |
| 微博模块移植 | 1.5–2 |

---

## 9. 合规与风险清单

| 风险 | 等级 | 应对 |
|---|---|---|
| Live2D 授权 | 低（一期不涉及） | 一期只用自绘/AI 出图的纸片人模板，不引入 Cubism SDK 与任何 Live2D 模型；后续若开放 Live2D 模板换肤或模型导入，再评估 SDK 发行许可与“可扩展应用”风险 |
| 微博账号风控/封号 | 高 | 沿用节流、稳定指纹、WriteGate、写不重试；默认人工确认；低频；不批量刷屏；Cookie 仅本机加密 |
| 非官方接口改版失效 | 中 | 端点集中在 `constants.ts`；错误码区分登录过期/限流/改版；改版时只改端点层 |
| AI 生成内容标识（法规） | 高 | 文案显式提示“（AI生成）”或等效；配图加可见角标；导出/保存保留标识；应用对话界面显著提示 AI 生成；不提供去标识功能 |
| 原创性与肖像 / 误导风险（AI 生成事件图、coser 题材） | 高 | 图片仅由 ImageGen 文本 prompt 新生成，禁止搬运、裁剪、图生图他人图片；不生成真实人物肖像与真实 coser 形象；事件类用风格化示意插画而非拟真新闻现场图；事件事实仅取公开文本要点并附来源、禁止编造；文案与源帖做重合度校验；配图与文案带 AI 标识 |
| 内容安全（时事/敏感/谣言/歧视/网暴/隐私） | 高 | **硬规则：不对时事与敏感内容评论、转发**；内容安全分级在生成前与发送前双重执行，命中即丢弃且不提供绕过；仅允许扩充规则库；可响应事件仅限行业活动 / 赛事 / 展会 / 节气，且只发原创内容；规则库 + 提示词安全约束 + 话题黑名单；宁缺毋滥；职业边界声明（医疗 / 法律 / 金融等） |
| CodeBuddy CLI 生图不可用或成本过高 | 高 | 阶段 0 第一天确认；不可用则降级 HTML/SVG 海报或手动出图 |
| CLI 延迟/积分消耗快 | 中 | 压缩上下文、选便宜模型、每日上限、用量账本；预留 `LlmProvider` 切换本地模型 |
| CLI 条款/版本变更 | 中 | 仅使用官方无头模式；关键参数（`--include-partial-messages` 等）实测并做兼容探测；失效时降级 json 输出 |
| 主动聊天打扰 | 中 | 免打扰时段 + 冷却 + 每日上限 + 忽略降频 + 一键关闭 |
| OOC / 记忆漂移 | 中 | 静态 Persona 放 system；动态状态放 user；记忆写回过校验；可重置关系/记忆 |
| 数据丢失 | 中 | SQLite 单文件定期备份到 `userData/backups/`；关键配置导出 |

---

## 10. 阶段 0 验证清单与待确认事项

### 10.1 阶段 0 必测命令（以 `codebuddy --help` 实测为准）

```bash
# 1. 版本与生图能力
codebuddy --version
codebuddy --help

# 2. 文本无头 + 结构化输出（观察结果结构、成本/耗时字段）
codebuddy -p "用一句话自我介绍" --output-format json

# 3. 流式与增量（确认是否有增量事件）
codebuddy -p "用三句话讲一个冷笑话" --output-format stream-json --include-partial-messages

# 4. 禁工具 + 单轮 + 系统提示
codebuddy -p "你好" --append-system-prompt "你是一个毒舌但心软的桌宠" --max-turns 1 --disallowedTools "Bash,Read,Write,Edit"

# 5. 生图（需在专用空目录执行；权限参数以实测为准）
codebuddy -p "生成一张 1024x1024 的测试图片：一只橘猫" --text-to-image-model <模型ID> --allowedTools ImageGen
```

### 10.2 待确认事项

1. **CLI 生图最小权限与积分消耗**：`-p` 下 ImageGen 的权限参数、单张耗时与扣分、是否支持尺寸/风格/seed；不可用时是否接受“HTML/SVG 海报兜底 + 手动传图”。
2. **模板首版人工修图**：由你侧完成，建议先做 1 个模板跑通流程再做其余 2 个；是否需要我同时产出模板规格说明与槽位对齐参考图脚本。
3. **职业资料格式**：一期仅 `.md` / `.txt` + 粘贴文本；是否需要 PDF/Word（二期再加解析）。
4. **对话窗口默认形态**：独立窗口（推荐）或侧边停靠；默认置顶与否；全局快捷键默认 `Ctrl+Shift+J`。
5. **主动聊天默认频率**：建议默认每天 1–3 次、最小间隔 90 分钟、免打扰 23:00–08:00；是否需要调整。
6. **二期是否补“@我的/评论我的”消息接口**：需要补抓消息页接口，存在接口变动风险。
7. **角色来源**：一期仅支持 AI 自定义创建（纸片人模板），不导入外部 2D/Live2D 模型；后续若需 Live2D 模板换肤或模型导入，作为二期评估项（需重新引入 Live2D 运行时并评估许可）。
8. **敏感词库与行业事件关注表的初始清单**：内置时事 / 敏感词库与事件关注表初始内容由我按通用范围拟一版；设置页是否允许你自行扩充（建议允许扩充，按硬规则不提供关闭 / 强制放行开关）。

---

## 11. 参考链接

**CodeBuddy**
- 定价与积分：<https://www.codebuddy.cn/docs/ide/Account/pricing>、<https://copilot.tencent.com/docs/ide/Account/credits>
- CLI 无头模式：<https://www.codebuddy.cn/docs/cli/headless>、<https://copilot.tencent.com/docs/cli/headless>
- CLI 参考：<https://www.codebuddy.cn/docs/cli/reference>
- CLI 常见工作流：<https://www.codebuddy.cn/docs/cli/common-workflows>
- CLI v2.39.0 发布说明（ImageGen / `--text-to-image-model`）：<https://www.codebuddy.cn/docs/cli/release-notes/v2.39.0>

**开源项目**
- Project AIRI：<https://github.com/moeru-ai/airi>
- Open-LLM-VTuber：<https://github.com/Open-LLM-VTuber/Open-LLM-VTuber>
- desktop-pet：<https://github.com/wubh2012/desktop-pet>
- Desktop-pet（React 版）：<https://github.com/git2968/Desktop-pet>
- VPet：<https://github.com/LorisYounger/VPet>
- social-auto-upload：<https://github.com/dreammis/social-auto-upload>
- SinaWeiboBot：<https://github.com/chaiqingao/SinaWeiboBot>
- WeiboBot：<https://github.com/MerlinCN/WeiboBot>
- CommentRobot：<https://github.com/Kaze287/CommentRobot>
- Comment-Robert 数据集：<https://github.com/FDUDataNET/Comment-Robert>
- robert-llm：<https://huggingface.co/Chishui-Chen/robert-llm>
- pixi-live2d-display：<https://github.com/guansss/pixi-live2d-display>

**进一步调研（技术对照用，2026-12 检索）**
- Nexus：<https://github.com/FanyinLiu/Nexus>
- Cyrene-Agent：<https://github.com/Playa-Cyrene/Cyrene-Agent>
- aileen-desktop：<https://github.com/haixu8396-png/aileen-desktop>
- Any-Lover：<https://github.com/KoreaSpring/Any-Lover>
- Amica：<https://github.com/semperai/amica>
- BongoCat：<https://github.com/ayangweb/BongoCat>
- Auto-live2D-beta：<https://github.com/lTwTlol/Auto-live2D-beta>
- psd2live：<https://github.com/tsunehimatoi/psd2live>
- Inochi2D：<https://github.com/Inochi2D/inochi2d>
- MaiBot：<https://github.com/Mai-with-u/MaiBot>
- AstrBot：<https://github.com/AstrBotDevs/AstrBot>
- AstrBot LivingMemory：<https://lxfight-s-astrbot-plugins.github.io/astrbot_plugin_livingmemory/architecture>
- astrbot_plugin_self_evolution：<https://github.com/Renyus/astrbot_plugin_self_evolution>
- astrbot_plugin_ambient_chat：<https://github.com/AlionSSS/astrbot_plugin_ambient_chat>
- SillyTavern：<https://github.com/SillyTavern/SillyTavern>
- mem0：<https://github.com/mem0ai/mem0>
- memobase：<https://github.com/memodb-io/memobase>
- companion-agent 调研：<https://github.com/Georgelemon1/companion-agent>
- ccusage：<https://github.com/ryoppippi/ccusage>
- acpx：<https://github.com/openclaw/acpx>
- Weibo-archiver：<https://github.com/Chilfish/Weibo-archiver>
- MediaCrawler：<https://github.com/NanmiCoder/MediaCrawler>
- weibo_robert_llm：<https://github.com/JLU-Liupeilin/weibo_robert_llm>
- weibo-sdk：<https://github.com/Chilfish/weibo-sdk>
- wb_mcp（微博生活助理 MCP）：<https://github.com/LiDuan520/wb_mcp>
- weibo-master（微博账号智能管家）：<https://github.com/wangchao0502/weibo-master>
- echo（AI Social Agent）：<https://github.com/Shawn-TKD/echo>
- weibo-auto-publisher：<https://github.com/zhangyanhui/weibo-auto-publisher>
- HotFlow AI：<https://github.com/shiro123444/social-media-ai-system>
- WeiboRoast：<https://github.com/Huanshere/WeiboRoast>
- CocoonChat（weiboChatlog）：<https://github.com/kankan2351/weiboChatlog>
- mcp-server-weibo：<https://github.com/qinyuanpei/mcp-server-weibo>
- openclaw-weibo：<https://github.com/wecode-ai/openclaw-weibo>
- dsh-xiaoheihe（自动互动风控机制参考）：<https://github.com/fbbDirge/dsh-xiaoheihe>
- dsh-fengge-persona（人设边界参考）：<https://github.com/MincongZhou/dsh-fengge-persona>
- dsh-weibo-dive（主动评论插件，见 DeepSeek Harness 插件 Hub；仓库地址以插件页为准）

**授权与法规**
- Live2D SDK 发行许可：<https://www.live2d.com/zh-CHS/sdk/license/>
- Live2D Open Software License：<https://www.live2d.com/eula/live2d-open-software-license-agreement_en.html>
- 《人工智能生成合成内容标识办法》：<https://www.cac.gov.cn/2025-03/14/c_1743654684782215.htm>
- 答记者问：<https://www.cac.gov.cn/2025-03/14/c_1743654685896173.htm>

**本地复用代码**
- `E:\Projects\zhaipress-for-vscode\src\modules\weibo`（网页版 AJAX 微博模块）
- `E:\Projects\zhaipress-for-vscode\src\shared\types\weibo.ts`、`src\shared\types\weiboMethods.ts`、`src\shared\utils\weiboText.ts`
