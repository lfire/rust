---
title: 66 讲完整目录
description: 六阶段递进 + 九类工程场景的完整 66 讲目录，含难度、对应页面与落地状态。
pageClass: curriculum-page
---

# 66 讲完整目录

这是整套教程的**总索引**：L0–L4 共 38 讲打基础，L5 共 28 讲工程实战，合计 66 讲（其中 58–66 是扩展新增的 9 讲场景）。纵向六阶段递进，L5 横向按九类工程场景分类、类内由易到难，另有 KV Server 贯穿线与 Rust × 前端专题线。

<Callout type="tip" title="怎么用这份目录" text="66 讲全部独立成页，每讲都能点进对应页面学习，也都配了随堂练习。学习顺序建议按编号走，L5 可按自己工作最接近的场景切入。" />

| 阶段 | 讲次 | 讲数 | 说明 | 建议用时 | 建议分几次 |
| --- | --- | --- | --- | --- | --- |
| L0 导学 | 01–03 | 3 | 建立信心，跑起第一行代码 | 约 2.5 小时 | 2 次 |
| L1 编程地基 | 04–08 | 5 | 补齐零基础词汇 | 约 4 小时 | 3 次 |
| L2 Rust 语法 | 09–15 | 7 | 写得出几十行小程序 | 约 7 小时 | 5 次 |
| L3 核心机制 | 16–30 | 15 | 全书重点，第 30 讲分上下两篇 | 约 20 小时 | 11 次以上 |
| L4 并发异步 | 31–38 | 8 | 线程、共享、消息、Future | 约 8.5 小时 | 6 次 |
| L5 工程实战 | 39–66 | 28 | 九类场景 + 贯穿线 + 前端专题 | 约 35 小时 | 按项目自选 |

**状态图例**：✅ 独立成页。**66 讲已全部一讲一页**，每讲都有独立页面、随堂练习与前后讲衔接。第 30 讲由上下两篇组成；第 57 讲是 A–F 类（服务器 / 本机进程主线）的阶段收束，**第 66 讲才是整套教程的最后一讲**。

## 学习节奏：这套教程要投入多少时间

上表的「建议用时」是**完整学习时间**：通读 + 亲手敲一遍每段代码 + 做完随堂题并读解析 + 完成末尾练习，口径见 [如何使用这套教程](/guide/index.md)。不是「读完文字」的时间。66 讲合计约 **76 小时**（第 30 讲由上下两篇组成，两篇都已计入），再加上可选的 [所有权初体验](/basics/ownership-first-look.md) 过渡页与使用说明，约 77 小时。

| 你每天能投入 | 大概要走多久 |
| --- | --- |
| 1 小时（在职、下班后） | 约 11 周 |
| 2 小时 | 约 6 周 |
| 只在周末学（每天 4 小时） | 约 10 个周末 |
| 全职集中学 | 约 2 周，但不建议连着赶 L3 |

这是**有效学习时间**，不是日历时间。中间请留出卡住、回头复习、以及自己改点东西试一试的余量 —— 后者才是把知识变成能力的地方。零基础最常见的失败不是学不会，而是按「每讲十几分钟」排了计划，第三天发现严重落后就放弃了。

### 星级怎么读，为什么 L5 会「变简单」

星级衡量的是**这一讲相对零基础的抽象程度与所需前置知识**，不是全书的绝对难度刻度：

- L0–L4 是一条不断加高的坡：从 1 星爬到 5 星（L3 所有权、L4 的 Future/Pin）。
- **第 39 讲降到 1 星、第 58 讲降到 3 星是刻意设计**：L5 进入工程实战、G 类换到浏览器 / 桌面宿主时，都要从一个能跑通的最小项目重新起步，先让手热起来，再在类内往上爬。这不是内容断裂，也不是前面白学了 —— 第 39 讲用的仍是 L2 语法，只是不再同时叠加新概念。
- 所以同一颗星在 L1 和 L5 含义不同：前者是「概念新鲜」，后者是「工程规模小」。看星级排顺序时请结合所属阶段。

<Callout type="warn" title="L3 请按最慢的一档安排" text="第 16～30 讲占了全书约四分之一的用时，却只有 15 讲。这里一讲卡住两三天是正常的；把它当成爬坡，不要当成落后。" />

## 六个阶段的出口标准

「学完」不等于「读完」。下表是每个阶段**出口**的可验证标准：不看答案、不看参考实现，能独立做到，才建议进下一阶段。做不到的那条会告诉你该回到哪几讲，比硬往下赶省时间得多。

| 阶段 | 出口标准（独立做到） | 这些能力下一步用在哪 |
| --- | --- | --- |
| L0 | 本地新建 cargo 项目并跑通 Hello World；把打印内容改成自己的；说清 `cargo check` 与 `cargo run` 的区别 | L2 起每个例子都要自己跑，不再只看讲解 |
| L1 | 画出一段程序里值在栈与堆上的位置；解释「整数赋值后两个变量都能用、`String` 不行」；说清引用为什么既不抢所有权也不会悬空 | L3 所有权、借用、生命周期的全部推理 |
| L2 | 独立写出约 50 行、含函数 / 循环 / match / Vec 的程序并补一个 `#[test]`；能建多文件模块、加一个外部依赖 | 第 15 讲成绩统计；L5 每个项目的骨架 |
| L3 | 读懂 E0382 / E0502 / E0597 / E0106 并独立修好；用 `Result` 与 `?` 组织错误而不是到处 unwrap；用 trait 与泛型写出可复用代码，说清何时用 `dyn Trait` | L4 的 `Send` / `Sync` 推导；L5 的 KV 存储抽象与错误链 |
| L4 | 判断一个类型能否跨线程；用 `Arc` + `Mutex` 或 channel 写出并发程序；说清 Future 为什么惰性、Waker 做什么、同步 IO 为什么会卡死 tokio | 第 47 讲 KV 异步化、第 51 讲手写 MPSC channel |
| L5 | 从需求出发选场景与 crate，搭出可编译可测试的项目；补上错误链、结构化日志、测试与 CI；写一份 ADR 说清关键取舍；说清目标宿主给 Rust 提供了什么、拿走了什么 | 自己的项目 —— 这才是「通关」的真正含义 |

<Callout type="idea" title="怎么用这张表" text="每阶段最后一讲结束时回来勾一遍。勾不满就回到对应讲次重做练习，不要带着缺口进下一阶段：L3 的借用规则没吃透，到 L4 会变成「看不懂为什么 Rc 不能跨线程」；L2 没自己建过项目，到 L5 每个项目都会卡在 Cargo.toml 上。全站每讲末尾的 CheckList 是这张表在日常粒度上的版本。" />

## L0 · 导学（01–03）

| # | 讲名 | 难度 | 对应页面 | 状态 |
| --- | --- | --- | --- | --- |
| 01 | 开篇：基础概念串讲 | ★ | [第 01 讲 开篇](/guide/opening.md) | ✅ |
| 02 | 装好环境：rustup、cargo 与 Playground | ★ | [装好你的 Rust 环境](/guide/setup.md) | ✅ |
| 03 | 第一行代码：fn main 与 println! | ★ | [第一行 Rust 代码](/guide/hello.md) | ✅ |

## L1 · 编程地基（04–08）

| # | 讲名 | 难度 | 对应页面 | 状态 |
| --- | --- | --- | --- | --- |
| 04 | 程序、数据、值与类型 | ★ | [程序、数据、值与类型](/foundation/concepts.md) | ✅ |
| 05 | 栈与堆：数据住在哪 | ★★ | [栈与堆](/foundation/memory.md) | ✅ |
| 06 | 指针、引用与地址 | ★★ | [指针、引用与地址](/foundation/pointers.md) | ✅ |
| 07 | 函数、方法、闭包与表达式 | ★★ | [函数、方法、闭包与表达式](/foundation/callables.md) | ✅ |
| 08 | 为什么值得学 Rust | ★ | [为什么值得学 Rust](/foundation/why-rust.md) | ✅ |

## L2 · Rust 语法（09–15）

| # | 讲名 | 难度 | 对应页面 | 状态 |
| --- | --- | --- | --- | --- |
| 09 | 变量、可变性与类型推导 | ★★ | [变量、可变性与类型推导](/basics/variables.md) | ✅ |
| 10 | 字符串：&str 与 String | ★★ | [字符串 &str 与 String](/basics/strings.md) | ✅ |
| 11 | 函数、语句与表达式 | ★★ | [函数、语句与表达式](/basics/functions.md) | ✅ |
| 12 | 控制流：if / loop / while / for | ★★ | [控制流 if / loop / while / for](/basics/control-flow.md) | ✅ |
| 13 | match 与模式匹配入门 | ★★ | [match 与模式匹配入门](/basics/match-basics.md) | ✅ |
| 14 | Cargo、模块与第一个依赖 | ★★ | [Cargo 与项目结构](/basics/cargo.md) | ✅ |
| 15 | 阶段综合：写一个成绩统计程序 | ★★ | [阶段综合](/basics/capstone.md) | ✅ |

<Callout type="note" title="编号之外的一页过渡" text="L2 与 L3 之间还有一页 [所有权初体验](/basics/ownership-first-look.md)，用交互实验台先建立直觉，**不计入 66 讲编号**；可选，跳过不影响 01→66 的讲次连续性。" />

## L3 · 核心机制（16–30）

| # | 讲名 | 难度 | 对应页面 | 状态 |
| --- | --- | --- | --- | --- |
| 16 | 所有权三法则与 Move | ★★★ | [所有权三法则与 Move](/core/ownership.md) | ✅ |
| 17 | Copy、Clone 与自动 drop | ★★★ | [Copy、Clone 与自动 drop](/core/copy-drop.md) | ✅ |
| 18 | 借用与引用 &T | ★★★ | [借用与引用 &T](/core/borrowing.md) | ✅ |
| 19 | 可变借用 &mut 与借用规则 | ★★★★ | [可变借用与借用规则](/core/mutable-borrow.md) | ✅ |
| 20 | 切片 &str / &[T] 再认识 | ★★★ | [切片 &str 与 &[T]](/core/slices.md) | ✅ |
| 21 | 生命周期：引用不能比活得更久 | ★★★★ | [生命周期直觉](/core/lifetime.md) | ✅ |
| 22 | 生命周期标注与省略规则 | ★★★★ | [生命周期标注与省略规则](/core/lifetime-annotations.md) | ✅ |
| 23 | struct、impl 与方法 | ★★★ | [struct、impl 与方法](/core/struct-enum.md) | ✅ |
| 24 | enum、Option 与 Result | ★★★ | [enum、Option 与 Result](/core/enums.md) | ✅ |
| 25 | 模式匹配进阶 | ★★★ | [模式匹配进阶](/core/patterns.md) | ✅ |
| 26 | 集合容器：Vec / HashMap | ★★★ | [集合容器 Vec / HashMap](/core/collections.md) | ✅ |
| 27 | 错误处理：Result、? 与错误类型 | ★★★ | [错误处理](/core/error-handling.md) | ✅ |
| 28 | trait：定义、实现与常用 trait | ★★★★ | [Trait：定义与实现](/core/traits.md) | ✅ |
| 29 | 泛型、trait bound 与 trait object | ★★★★ | [泛型与 trait bound](/core/generics.md) | ✅ |
| 30 | 智能指针、闭包与迭代器（阶段收束，上下两篇） | ★★★★ | [上篇 智能指针](/core/smart-pointers.md) · [下篇 闭包与迭代器](/core/closures-iterators.md) | ✅ |

## L4 · 并发与异步（31–38）

| # | 讲名 | 难度 | 对应页面 | 状态 |
| --- | --- | --- | --- | --- |
| 31 | 并发为什么难：数据竞争与 Send/Sync | ★★★ | [数据竞争与 Send/Sync](/concurrency/send-sync.md) | ✅ |
| 32 | 线程、move 闭包与 JoinHandle | ★★★ | [线程与 Send](/concurrency/threads.md) | ✅ |
| 33 | 共享状态：Arc + Mutex | ★★★★ | [共享状态](/concurrency/shared-state.md) | ✅ |
| 34 | Atomic、Condvar 与 RwLock | ★★★★ | [Atomic、Condvar 与 RwLock](/concurrency/atomics.md) | ✅ |
| 35 | Channel：通过通信共享内存 | ★★★ | [消息传递 Channel](/concurrency/channels.md) | ✅ |
| 36 | Future 与 executor：异步的底层 | ★★★★★ | [Future 与 executor](/concurrency/future-executor.md) | ✅ |
| 37 | async/await、Waker 与 Pin | ★★★★★ | [async/await、Waker 与 Pin](/concurrency/async.md) | ✅ |
| 38 | 异步 IO、Stream / Sink 与 tokio | ★★★★★ | [异步 IO、Stream / Sink 与 tokio](/concurrency/async-io.md) | ✅ |

## L5 · 工程实战（39–66，九类场景）

### A 命令行工具（39–43）

| # | 讲名 | 难度 | 对应页面 | 状态 |
| --- | --- | --- | --- | --- |
| 39 | 猜数字游戏 | ★ | [猜数字游戏](/projects/guess-number.md) | ✅ |
| 40 | mini-grep 文件搜索 | ★★ | [mini-grep](/projects/mini-grep.md) | ✅ |
| 41 | 网页抓取转 Markdown | ★★ | [网页抓取转 Markdown](/projects/scrape-url.md) | ✅ |
| 42 | 待办清单：serde 持久化 | ★★★ | [待办清单](/projects/todo-cli.md) | ✅ |
| 43 | CLI 工程化：子命令、退出码与集成测试 | ★★★ | [CLI 工程化](/projects/cli-engineering.md) | ✅ |

### B 网络服务（44–48，含 KV 第 1–3 步）

| # | 讲名 | 难度 | 对应页面 | 状态 |
| --- | --- | --- | --- | --- |
| 44 | 图片服务器 | ★★★ | [图片服务器](/projects/image-server.md) | ✅ |
| 45 | KV 第 1 步 内存版与 trait 抽象 | ★★★ | [KV 第 1 步](/projects/kv/1-memory.md) | ✅ |
| 46 | KV 第 2 步 网络与协议帧 | ★★★★ | [KV 第 2 步](/projects/kv/2-network.md) | ✅ |
| 47 | KV 第 3 步 TLS 与异步 | ★★★★ | [KV 第 3 步](/projects/kv/3-async.md) | ✅ |
| 48 | 网络编程进阶：连接管理与优雅关闭 | ★★★★ | [网络编程进阶](/projects/network-advanced.md) | ✅ |

### C 数据处理（49–50）

| # | 讲名 | 难度 | 对应页面 | 状态 |
| --- | --- | --- | --- | --- |
| 49 | SQL / CSV 查询工具与 AST | ★★★ | [SQL / CSV 数据工具](/projects/sql-data-tool.md) | ✅ |
| 50 | 数据工程：sqlx、DataFusion 与半结构化分析 | ★★★★ | [数据工程](/projects/data-engineering.md) | ✅ |

### D 并发系统（51–52）

| # | 讲名 | 难度 | 对应页面 | 状态 |
| --- | --- | --- | --- | --- |
| 51 | 手写 MPSC channel | ★★★★ | [手写 MPSC channel](/projects/mpsc-channel.md) | ✅ |
| 52 | Actor 模型与任务分发 | ★★★★ | [Actor 模型与任务分发](/projects/actor.md) | ✅ |

### E 跨语言与底层（53–54）

| # | 讲名 | 难度 | 对应页面 | 状态 |
| --- | --- | --- | --- | --- |
| 53 | unsafe Rust 与 FFI | ★★★★★ | [unsafe Rust 与 FFI](/projects/ffi.md) | ✅ |
| 54 | 用 PyO3 写 Python 扩展 | ★★★★ | [PyO3 扩展](/projects/pyo3.md) | ✅ |

### F 架构与生产化（55–57，含 KV 第 4–5 步）

| # | 讲名 | 难度 | 对应页面 | 状态 |
| --- | --- | --- | --- | --- |
| 55 | KV 第 4 步 大重构与 Pub/Sub | ★★★★★ | [KV 第 4 步](/projects/kv/4-refactor.md) | ✅ |
| 56 | KV 第 5 步 配置、测试、压测、监控与 CI/CD | ★★★★★ | [KV 第 5 步](/projects/kv/5-production.md) | ✅ |
| 57 | 软件架构、生态与持续精进 | ★★★★★ | [软件架构、生态与持续精进](/projects/production.md) | ✅ |

### G Rust × 前端与桌面（58–63，扩展新增）

| # | 讲名 | 难度 | 对应页面 | 状态 |
| --- | --- | --- | --- | --- |
| 58 | WASM 工具链：wasm-bindgen 与 wasm-pack | ★★★ | [WASM 工具链](/projects/frontend/wasm.md) | ✅ |
| 59 | 实战：Rust 计算模块加速前端 | ★★★★ | [Rust 计算模块加速前端](/projects/frontend/wasm-practice.md) | ✅ |
| 60 | Leptos / Yew：纯 Rust 写前端 SPA | ★★★★ | [Leptos 写前端 SPA](/projects/frontend/leptos.md) | ✅ |
| 61 | Tauri：Rust 后端 + WebView 桌面应用 | ★★★★ | [Tauri 桌面应用](/projects/frontend/tauri.md) | ✅ |
| 62 | napi-rs：Node 原生插件与前端工具链 | ★★★★★ | [Node 原生插件](/projects/frontend/node-addon.md) | ✅ |
| 63 | 全栈同构：axum + 前端 + 类型共享 | ★★★★ | [全栈类型共享](/projects/frontend/fullstack.md) | ✅ |

### H 云原生与边缘（64–65，扩展新增）

| # | 讲名 | 难度 | 对应页面 | 状态 |
| --- | --- | --- | --- | --- |
| 64 | tonic gRPC 微服务 | ★★★★ | [tonic gRPC 微服务](/projects/grpc.md) | ✅ |
| 65 | Serverless 与边缘 WASM | ★★★★ | [边缘与 Serverless](/projects/edge.md) | ✅ |

### I 嵌入式与图形（66，扩展新增）

| # | 讲名 | 难度 | 对应页面 | 状态 |
| --- | --- | --- | --- | --- |
| 66 | no_std 嵌入式与 wgpu / Bevy 概览 | ★★★★★ | [嵌入式与图形](/projects/embedded.md) | ✅ |

## 两条贯穿线

| 线 | 涉及讲次 | 作用 |
| --- | --- | --- |
| KV Server 五步演进 | 45、46、47、55、56 | 用一个项目串起 trait → 网络 → TLS/异步 → 重构 → CI/CD |
| Rust × 前端专题 | 58–63 | 五条宿主路径，从 [场景总览](/projects/frontend/) 出发 |

<ConceptDiagram type="pipeline" title="知识主线：地基 → 语法 → 所有权 → 并发 → 九类工程场景"
  labels="编程地基::值 / 内存|Rust 语法::变量 / 函数|核心机制::所有权 / trait|工程实战::并发 / 九类场景"
  caption="地基 → 语法 → 核心机制 → 并发 → 工程：一条不能跳的依赖链" />

<Quiz no="A-1" q="这套 66 讲目录的组织逻辑是？" :options='["按语法点出现顺序", "六阶段递进 + L5 九类场景分类、类内难度递进，另有两条贯穿线", "按代码行数排序", "按原始教材讲次原样搬过来"]' answer="1" explain="六阶段是依赖关系：L2 的字符串在 L3 变成所有权的主角，L3 的 trait 在 L5 撑起 KV 服务，L4 的异步在 KV 第 3 步落地；L5 再按九类场景横向分类、类内由易到难，所以既不是语法点顺序，也不是按代码行数排的。" />

<Quiz no="A-2" q="这份目录里每一讲标 ✅ 是什么意思？" :options='["内容还没写", "该讲已有独立页面，内容与练习完整", "仅对付费用户开放", "需要额外安装工具"]' answer="1" explain="66 讲全部一讲一页，每讲都能点进对应页面；第 30 讲由上下两篇组成。" />

<ProgressTracker />

<CheckList id="curriculum-check" title="使用这份目录" :items='["能说出六个阶段各覆盖哪些讲次", "我能按自己的方向从 L5 挑场景切入", "能说出两条贯穿线各串起哪几讲、解决什么问题", "我知道每节可以打卡并查看总进度"]' />

[从第 01 讲开始 →](/guide/opening.md) · [如何使用这套教程 →](/guide/index.md) · [直接看工程场景地图 →](/projects/)
