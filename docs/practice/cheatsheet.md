---
title: 语法速查表
description: 一页查完 Rust 常用语法，外加十个高频工程取舍的决策索引。
---

<StageHeader stage="附录 · 练习与速查" level="★☆☆☆☆" time="随时查阅" goal="写代码卡住时找到正确写法，做取舍时找到判断标准" prereq="无" />

# 语法速查表

前半页不讲解，只给「长什么样」，写代码卡住时随手查；末尾另有一张**工程取舍速查**，把散落在 66 讲里的判断标准集中起来，做设计决策时翻它。

## 变量与类型

<CodeTabs title="变量声明" :tabs='[{"label":"不可变（默认）","code":"let x = 5;\nlet y: u8 = 5;","note":"推荐默认使用"},{"label":"可变","code":"let mut n = 0;\nn += 1;","note":"类型不能变"},{"label":"遮蔽","code":"let s = \"42\";\nlet s: i32 = s.parse().unwrap();","note":"同名新绑定，可以换类型"}]' />

| 类型 | 写法 | 备注 |
| --- | --- | --- |
| 有符号整数 | `i8` `i16` `i32` `i64` `isize` | 默认 `i32` |
| 无符号整数 | `u8` `u16` `u32` `u64` `usize` | 索引/长度用 `usize` |
| 浮点 | `f32` `f64` | 默认 `f64` |
| 布尔 / 字符 | `bool` / `char` | `char` 用单引号，4 字节 |
| 元组 | `(i32, f64)` | `t.0` 取元素 |
| 数组 | `[i32; 5]` | 长度固定，是类型的一部分 |
| 动态数组 | `Vec<T>` | `vec![1,2,3]` |
| 字符串 | `String` / `&str` | 拥有 / 借看 |
| 哈希表 | `HashMap<K, V>` | `use std::collections::HashMap;` |

## 所有权与借用（最高频）

| 写法 | 含义 |
| --- | --- |
| `let b = a;` | 移动所有权（非 Copy 类型），`a` 失效 |
| `let b = a.clone();` | 显式深拷贝，两者都可用 |
| `let r = &a;` | 不可变借用，可有多个 |
| `let r = &mut a;` | 可变借用，必须独占 |
| `fn f(s: String)` | 拿走所有权 |
| `fn f(s: &String)` | 只读借用 |
| `fn f(s: &str)` | 只读借用，更通用（推荐） |
| `fn f(s: &mut String)` | 借出可写权限 |
| `Box<T>` | 堆分配 / 递归类型 / `dyn Trait` |
| `Rc<T>` / `Arc<T>` | 单线程 / 多线程多所有者 |
| `RefCell<T>` | 运行时借用检查 |

<ConceptDiagram type="borrow" title="借用规则一图速记" />

<Callout type="warn" title="报错速查" text="E0382 = 使用了已移动的值；E0502 = 只读借用与可变借用冲突；E0597 = 值活得不够久；E0106 = 返回引用缺生命周期标注；E0515 = 不能返回局部变量的引用；E0308 = 类型不匹配（常见于末尾多写了分号）。" />

## 函数、控制流与匹配

```rust
fn add(a: i32, b: i32) -> i32 { a + b }        // 最后一行不加分号
fn nothing() {}                                  // 返回 ()
let label = if n > 0 { "正" } else { "非正" };    // if 是表达式
for x in &v { }                                  // 借用遍历
for i in 1..=5 { }                               // 含端点范围
loop { if done { break value; } }                // loop 可带出值
while cond { }
match v { 1 => ..., 2..=9 => ..., _ => ... }     // 必须穷举
if let Some(x) = opt { }                         // 只关心一种形状
```

<CodeTabs title="Option / Result 常用写法" :tabs='[{"label":"Option","code":"match opt {\n    Some(v) => ...,\n    None => ...,\n}\nopt.unwrap_or(default)\nopt?,  // 在返回 Option 的函数里","note":"表达「可能没有」"},{"label":"Result","code":"match res {\n    Ok(v) => ...,\n    Err(e) => ...,\n}\nlet v = res?;\nres.context(\"说明\")?;","note":"表达「可能失败」"}]' />

## 结构体、枚举与 trait

```rust
#[derive(Debug, Clone, PartialEq)]
struct User { name: String, age: u8 }            // 字段默认私有

enum Msg { Quit, Text(String), Move { x: i32, y: i32 } }

impl User {
    fn new(name: String) -> Self { Self { name, age: 0 } }  // 关联函数
    fn greet(&self) -> String { format!("hi {}", self.name) } // 方法
    fn birthday(&mut self) { self.age += 1; }
}

trait Summary {
    fn summarize(&self) -> String;                // 必须实现
    fn tag(&self) -> String { String::from("...") } // 默认实现
}
impl Summary for User { fn summarize(&self) -> String { self.name.clone() } }

fn print_it<T: Summary + std::fmt::Debug>(x: &T) { }
fn dyn_it(x: &dyn Summary) { }                   // 动态分发
```

## 集合与迭代器

```rust
let mut v = vec![1, 2, 3];
v.push(4);
v.get(10);                       // Option，越界不 panic
for x in &v { }                  // 借用
for x in &mut v { *x += 1; }     // 可变借用
for x in v.clone() { }           // 用克隆，后面还能继续用 v

let out: Vec<i32> = v.iter()
    .filter(|&&x| x > 1)
    .map(|&x| x * 10)
    .collect();                  // 不 collect 就不执行

let mut m = HashMap::new();
*m.entry("k".to_string()).or_insert(0) += 1;
m.get("k");                      // Option<&V>
```

## 错误处理

```rust
fn read() -> anyhow::Result<String> {
    let s = std::fs::read_to_string("a.txt")
        .context("读取文件失败")?;
    Ok(s)
}

// 库里定义结构化错误
#[derive(thiserror::Error, Debug)]
enum AppError {
    #[error("IO: {0}")]
    Io(#[from] std::io::Error),
}
```

## 模块与 Cargo

```rust
mod math;                  // 声明模块
pub mod model;             // 对外可见
use crate::math::double;   // 引入路径
use std::collections::HashMap;
```

| 命令 | 作用 |
| --- | --- |
| `cargo check` | 快速检查编译 |
| `cargo run` | 编译并运行 |
| `cargo test` | 跑测试（含 doctest） |
| `cargo fmt` / `cargo clippy` | 格式化 / 惯用检查 |
| `cargo build --release` | 优化构建 |
| `cargo doc --open` | 生成文档 |
| `cargo tree -d` | 查重复依赖 |

## 并发与异步

```rust
use std::sync::{Arc, Mutex};

fn main() {
    // 线程
    let h = std::thread::spawn(move || { /* ... */ });
    h.join().unwrap();

    // 共享状态
    let c = Arc::new(Mutex::new(0));
    let c2 = Arc::clone(&c);
    *c2.lock().unwrap() += 1;

    // 消息传递
    let (tx, rx) = std::sync::mpsc::channel();
    tx.send(1).unwrap();
    drop(tx);
    for msg in rx { println!("{}", msg); }
}

// 异步（需 tokio 依赖，与上面的 main 二选一）
// #[tokio::main]
// async fn main() {
//     let r = tokio::spawn(async { 1 + 1 }).await.unwrap();
// }
```

<ConceptDiagram type="async" title="Future / executor / Waker 的关系" />


## 工程取舍速查：十个判断点

语法写错编译器会告诉你，**取舍做错编译器一声不吭**。下面十行是这套教程里分散讲过的高频决策，集中放在这里当索引：每行给出判断标准和回看位置，不引入新知识点。

| 遇到这个选择 | 判断标准 | 回哪讲 |
| --- | --- | --- |
| 字段用 `String` 还是 `&str` | 业务模型优先拥有所有权；只有零拷贝解析、临时视图才用引用字段，否则生命周期会「传染」到整个类型 | [第 22 讲](/core/lifetime-annotations.md) |
| 参数用 `T`、`&T` 还是 `&mut T` | 要拿走所有权 / 只读借用 / 独占修改；别为了少写一个 `&` 到处 clone | [第 18–19 讲](/core/borrowing.md) |
| 该 `clone` 还是改签名借用 | 先看能不能改成借用；clone 是显式成本，只在确实需要独立所有权时用 | [第 17 讲](/core/copy-drop.md) |
| 返回 `Result` 还是 `Option` | 失败需要带原因 → `Result`；只是「可能没有」→ `Option`；写库别把错误擦成一个 `String` | [第 24 讲](/core/enums.md) · [第 27 讲](/core/error-handling.md) |
| 泛型还是 `dyn Trait` | 类型集合固定、要单态化性能 → 泛型；异构集合、插件、运行时替换 → 动态分发 | [第 29 讲](/core/generics.md) |
| `Arc` + `Mutex` 还是 channel | 大家改同一份数据 → 锁；流水线与职责分层 → 消息；先想想能否用所有权彻底避开共享 | [第 33 讲](/concurrency/shared-state.md) · [第 35 讲](/concurrency/channels.md) |
| 该不该 `async` | IO 密集、并发量大才值得；CPU 密集交给 `spawn_blocking`；同步 IO 混进 tokio 会拖垮 worker | [第 38 讲](/concurrency/async-io.md) |
| 依赖怎么选 | 看维护活跃度、与运行时生态是否配套、许可证与出错代价，不是 star 数或 API 长短 | [第 57 讲 选型六问](/projects/production.md) |
| 要不要 `unsafe` | 只有能用 `// SAFETY:` 写清证明时才用；类型、借用与生命周期检查照常生效 | [第 53 讲](/projects/ffi.md) |
| 性能怎么优化 | 测量 → 定位热点（计算 / 锁 / 分配 / IO）→ 只改一处 → 复测，别凭感觉换数据结构 | [第 56 讲](/projects/kv/5-production.md) · [第 57 讲](/projects/production.md) |

<Callout type="idea" title="怎么用这张表" text="它不是要背的清单，是判断题的答案索引。做设计决策时先自己给一个理由，再对照这一行看差在哪；能合上页面解释每一行的「为什么」，就接近 [第 66 讲通关验收](/projects/embedded.md) 里那 13 条能力了。想检验自己，去做 [综合自测的 A-21～A-26 工程判断题](/practice/)。" />

<Callout type="tip" title="查不到时" text="用左侧搜索框搜关键词，或回到 [综合自测](/practice/) 定位薄弱章节。Rust 官方的 Standard Library 文档和 Rust Book 也是很好的补充。" />
