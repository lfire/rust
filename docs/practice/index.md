---
title: 综合自测
description: 按阶段分组的知识自测 + 工程判断题，答错会给出解释并直接链接回对应讲次。
---

<StageHeader stage="附录 · 练习与速查" level="★★★☆☆" time="约 30 分钟" goal="定位薄弱讲次，并评估自己的工程判断力" prereq="建议走完 66 讲之后再来" />

# 综合自测

这份题库分两部分，用来**定位薄弱点**，不是用来打分：

- **A-1～A-20 知识题**：按 L1–L5 分组，查「记不记得」；
- **A-21～A-26 工程判断题**：考选型、错误处理、并发取舍、性能排查、宿主边界与 unsafe，查「会不会用」。

每道题答错都会给出解释，解析里的讲次名可以**直接点回对应页面**，不用自己去侧栏翻。本页末尾的「达标评估」会告诉你什么程度算通关、错题该回补哪一讲。

<ProgressTracker />

## L1 · 编程地基

<Quiz no="A-1" q="Rust 既没有 GC 也不需要手动 free，它靠什么保证内存被正确释放？" :options='["运行时引用计数", "编译期确定所有权与作用域，自动插入释放代码", "操作系统定期回收", "程序员写 drop 调用"]' answer="1" explain="Rust 靠编译期确定所有权与作用域、自动插入释放代码。回 [第 05 讲 栈与堆](/foundation/memory.md) 与 [第 16 讲 所有权三法则](/core/ownership.md)。" />

<Quiz no="A-2" q="关于栈和堆，哪一句是错的？" :options='["栈上数据大小需在编译期确定", "函数返回时栈帧自动销毁", "堆上的数据必须有人负责释放", "String 的字符直接全部存放在栈上"]' answer="3" explain="String 在栈上只存指针/长度/容量，字符在堆上。回 [第 05 讲 栈与堆](/foundation/memory.md)。" />

## L2 · Rust 语法

<Quiz no="A-3" q="想让变量后面可以重新赋值，正确写法是？" :options='["let x = 5;", "let mut x = 5;", "var x = 5;", "const mut x = 5;"]' answer="1" explain="见 [第 09 讲 变量、可变性与类型推导](/basics/variables.md)。" />

<Quiz no="A-4" q="函数最后一个表达式后面加了分号，会导致？" :options='["返回值变成单元类型，若声明了返回类型则编译失败", "没有影响", "自动转成字符串", "运行变慢"]' answer="0" explain="见 [第 11 讲 函数、语句与表达式](/basics/functions.md)。" />

<Quiz no="A-5" q="`match` 少写了一个分支，编译器会？" :options='["运行时 panic", "报 non-exhaustive patterns", "自动补一个默认分支", "静默跳过"]' answer="1" explain="见 [第 13 讲 match 与模式匹配入门](/basics/match-basics.md)。" />

<Quiz no="A-6" q="`cargo check` 相比 `cargo build` 的特点是？" :options='["会生成可发布的二进制文件", "只做检查不生成产物，速度更快", "只能检查测试代码", "会自动格式化代码"]' answer="1" explain="见 [第 14 讲 Cargo 与项目结构](/basics/cargo.md)。" />

## L3 · 核心机制（重点）

<Quiz no="A-7" q="执行 `let b = a;` 后 a 不能再用，最准确的解释是？" :options='["a 被删除了", "堆数据被搬走了", "所有权移交给 b，保证只有一个人负责释放堆内存", "String 不允许被打印两次"]' answer="2" explain="见 [第 16 讲 所有权三法则与 Move](/core/ownership.md)。" />

<Quiz no="A-8" q="同一时刻，下面哪种借用组合合法？" :options='["一个 &mut T 与一个 &T 共存", "两个 &mut T 共存", "多个 &T 共存", "旧 &T 已不再使用后再创建一个 &mut T"]' answer="2,3" multi="true" explain="见 [第 19 讲 可变借用与借用规则](/core/mutable-borrow.md)。" />

<Quiz no="A-9" q="生命周期标注 a 的作用是？" :options='["延长变量存活时间", "描述引用之间的约束关系供编译器检查", "在运行时追踪对象", "把值移到静态区"]' answer="1" explain="见 [第 22 讲 生命周期标注与省略规则](/core/lifetime-annotations.md)。" />

<Quiz no="A-10" q="Rust 里「一个值可能不存在」用哪个类型表达？" :options='["null", "Option 的 Some / None", "空字符串", "bool 加一个标记变量"]' answer="1" explain="见 [第 24 讲 enum、Option 与 Result](/core/enums.md)。" />

<Quiz no="A-11" q="`?` 运算符遇到 Err 时会？" :options='["panic", "从当前函数提前返回这个 Err", "转成 None 继续执行", "打印后忽略"]' answer="1" explain="见 [第 27 讲 错误处理](/core/error-handling.md)。" />

<Quiz no="A-12" q="`T: Clone + Debug` 表示？" :options='["T 必须同时实现两个 trait", "T 只能是 Clone 类型", "函数返回两个值", "T 是动态分发"]' answer="0" explain="见 [第 29 讲 泛型与 trait bound](/core/generics.md)。" />

<Quiz no="A-13" q="`Rc&lt;T&gt;` 不能跨线程，应该换成？" :options='["Box", "Arc", "RefCell", "Cow"]' answer="1" explain="Arc 用原子操作维护引用计数。见 [第 30 讲 智能指针](/core/smart-pointers.md)。" />

## L4 · 并发与异步

<Quiz no="A-14" q="`thread::spawn` 的闭包常需要 move，因为？" :options='["闭包会更快", "新线程可能比当前函数活得久，不能借用栈上局部变量", "spawn 强制要求", "move 会自动加锁"]' answer="1" explain="见 [第 31 讲 数据竞争与 Send/Sync](/concurrency/send-sync.md) 与 [第 32 讲 线程](/concurrency/threads.md)。" />

<Quiz no="A-15" q="Future::poll 返回 Pending 表示？" :options='["出错了", "还没完成，让出线程，就绪时由 Waker 唤醒", "Future 已销毁", "需要新线程"]' answer="1" explain="见 [第 36 讲 Future 与 executor](/concurrency/future-executor.md)。" />

<Quiz no="A-16" q="关于 channel，哪些说法正确？" :options='["send 会转移值的所有权", "所有 tx 被 drop 后 recv 返回 Err", "sync_channel 提供背压", "一个 channel 可以有多个 rx 同时消费"]' answer="0,1,2" multi="true" explain="标准库 mpsc 是单消费者；多个 rx 要用 broadcast。见 [第 35 讲 消息传递 Channel](/concurrency/channels.md)。" />

## L5 · 工程实战

<Quiz no="A-17" q="KV Server 把 Storage 定义成 trait，最大收益是？" :options='["编译更快", "存储实现可替换，上层代码不必改动", "能少写测试", "Rust 强制要求"]' answer="1" explain="见 [第 45 讲 KV 第 1 步](/projects/kv/1-memory.md)。" />

<Quiz no="A-18" q="TCP 上为什么需要自定义帧？" :options='["为了加密", "TCP 是字节流没有消息边界，需要长度前缀划分消息", "为了压缩", "protobuf 要求"]' answer="1" explain="见 [第 46 讲 KV 第 2 步](/projects/kv/2-network.md)。" />

<Quiz no="A-19" q="做一次大重构时，最稳妥的顺序是？" :options='["先全部重写再补测试", "先确保测试全绿，再小步改动，每步保持测试通过", "先上线再修", "跳过测试直接改"]' answer="1" explain="见 [第 55 讲 KV 第 4 步](/projects/kv/4-refactor.md)。" />

<Quiz no="A-20" q="本教程的工程场景是按什么逻辑组织的？" :options='["按语法出现顺序", "先按场景分类，类内按难度递进，另加一条贯穿线", "按代码行数", "随机"]' answer="1" explain="见 [场景地图](/projects/)。" />

## 工程判断力（A-21～A-26）

上面 20 题查的是「记不记得」，下面 6 题查的是「会不会用」。真实工作里没有人问你 `Send` 的定义，但每天都要做这些取舍 —— **这部分才是「从零基础到能独立交付」的分界线**。

<Quiz no="A-21" q="要给一个长期运行、每秒上万请求的内部服务选 HTTP 框架，最该先问的是？" :options='["哪个 crate star 最多", "团队能否维护、生态是否与异步运行时和中间件配套、出错代价有多大", "哪个 API 最短", "能不能一行代码写完"]' answer="1" explain="工程选型先看约束与维护成本，不是 API 长短。见 [第 57 讲 选型六问](/projects/production.md)。" />

<Quiz no="A-22" q="写一个要发布给别人的库，错误类型应该怎么设计？" :options='["全用 anyhow 把错误擦成一个类型", "用 thiserror 定义具体错误枚举，让调用方能 match", "全部转成 String", "出错就 panic"]' answer="1" explain="库要暴露可匹配的错误类型；应用层才适合用 anyhow 聚合上下文。见 [第 27 讲 错误处理](/core/error-handling.md) 与 [第 57 讲](/projects/production.md)。" />

<Quiz no="A-23" q="两个任务要改同一份计数器，另有一条流水线要把结果交给下游。分别更合适的是？" :options='["两处都用 channel", "前者用 Arc + Mutex，后者用 channel", "两处都用 Arc + Mutex", "两处都开新线程各写各的"]' answer="1" explain="共享同一份数据用锁，职责分层的流水线用消息传递。见 [第 33 讲 共享状态](/concurrency/shared-state.md) 与 [第 35 讲 Channel](/concurrency/channels.md)。" />

<Quiz no="A-24" q="线上服务变慢了，第一步最该做什么？" :options='["把 HashMap 换成手写结构", "先测量，定位热点是计算、锁竞争、内存分配还是等待 IO", "加更多线程", "全局改成 unsafe"]' answer="1" explain="先测量、再只改一处并复测；凭感觉优化常常改错地方。见 [第 56 讲 KV 生产化](/projects/kv/5-production.md) 与 [第 57 讲 性能优化四步法](/projects/production.md)。" />

<Quiz no="A-25" q="把 Rust 模块编译进浏览器 WASM 时，最需要额外考虑的是？" :options='["Rust 语法要换一套", "JS 与 Rust 各自管理内存，跨线性内存传大数组有拷贝成本", "浏览器不支持 panic", "必须改用 C 写"]' answer="1" explain="宿主边界决定内存与类型怎么映射。见 [第 58 讲 WASM 工具链](/projects/frontend/wasm.md) 与 [场景地图](/projects/)。" />

<Quiz no="A-26" q="关于 unsafe，哪一句是对的？" :options='["unsafe 会关闭借用检查器", "unsafe 块里类型、借用与生命周期检查照常，只是多出五种能力，需要写 SAFETY 注释", "unsafe 只影响性能，与安全无关", "用了 unsafe 就不必写测试"]' answer="1" explain="unsafe 是把部分内存安全证明责任交给程序员，不是关掉检查器。见 [第 53 讲 unsafe 与 FFI](/projects/ffi.md)。" />

## 达标评估：让错题变成下一步

这份题库不是用来打分的。**答错的价值在于把「我好像不太懂」变成「我卡在第 19 讲」**，然后有一个可以立刻执行的动作。

| 错题集中在 | 说明什么 | 立刻回补 |
| --- | --- | --- |
| A-1～A-6 | 地基或语法还有洞 | 回 L1–L2，重点亲手敲，别只看讲解 |
| A-7～A-13 | L3 没吃透（最常见） | 回第 16–29 讲重做预测题，配合 [所有权实验台](/basics/ownership-first-look.md) |
| A-14～A-16 | 并发 / 异步直觉没建立 | 回第 31–38 讲，先手写一次 executor，再看 tokio |
| A-17～A-20 | 工程主线没串起来 | 从 [KV 贯穿线总览](/projects/kv/) 按五步连读 |
| A-21～A-26 错 3 道以上 | 知识记住了，但判断力还没练出来 | 挑一个 [工程场景](/projects/) 改成自己的需求，并写一份 ADR |

<Callout type="idea" title="什么算达标" text="知识题（A-1～A-20）错 3 道以内，且每道错题都能定位到具体讲次；判断题（A-21～A-26）至少答对 4 道，并能说出另外两道为什么错。满足这两条后，再去 [第 66 讲的通关验收](/projects/embedded.md) 勾那 13 条能力清单 —— 两处都过，才算这套教程真正通关。" />

<Callout type="tip" title="错题怎么用" text="把答错的题对应章节重读一遍，再做一遍该节的「预测输出」和「补全代码」。Rust 的理解是螺旋式的 —— 第二遍看所有权，常常会有第一遍完全没有的通透感。" />

<CheckList id="quiz-check" title="自测完成" :items='["我完成了全部 26 道题", "每道错题都能说出对应讲次", "我把错题对应的章节重新看了一遍", "工程判断题至少答对 4 道，并能解释错的那几道", "我知道接下来该回哪一讲补，或该做哪个项目"]' />

[查阅语法速查表 →](/practice/cheatsheet.md) · [看看常见问题 →](/practice/faq.md) · [回到 66 讲完整目录 →](/guide/curriculum.md)
