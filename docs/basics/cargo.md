---
title: 第 14 讲 · Cargo 与项目结构
description: 读懂 Cargo.toml、加第一个依赖、拆分模块、写第一个单元测试。
---

<StageHeader stage="L2 · 第 14 讲" level="★★☆☆☆" time="约 40 分钟" goal="能创建、组织、测试一个 Rust 项目" prereq="变量 / 函数 / 控制流" />

# 第 14 讲 · Cargo 与项目结构

代码写到几十行以后，就该学会把项目「组织起来」了。Rust 的答案是一个工具全包：**Cargo**。

## `Cargo.toml`：项目的身份证

```toml
[package]
name = "todo"
version = "0.1.0"
edition = "2021"          # 版次，决定语言的一些默认行为

[dependencies]
serde = { version = "1.0", features = ["derive"] }
serde_json = "1.0"
```

- `[package]`：项目自身信息。
- `[dependencies]`：依赖的 crate 及版本。版本 `"1.0"` 表示「兼容 1.x」，Cargo 会挑一个具体版本锁进 `Cargo.lock`。
- `features = [...]`：crate 的可选功能，按需开启可以少编译很多东西。

<Callout type="tip" title="Cargo.lock 要不要提交？" text="做可执行程序（本教程的所有项目）时应该提交它，保证团队和 CI 用完全一致的依赖版本；做给别人用的库时通常不提交。别手动编辑它。" />

## 加一个依赖，跑起来

<StepBox title="用 rand 写一个随机数小程序" :steps='[{"title":"创建项目","body":"`cargo new lucky` 然后 `cd lucky`。"},{"title":"声明依赖","body":"在 `Cargo.toml` 的 `[dependencies]` 下面添加 rand 依赖，版本写 0.8（等价命令：`cargo add rand@0.8`）。","tip":"第一次 cargo run 时 Cargo 会自动从 crates.io 下载。"},{"title":"写代码","body":"在 `src/main.rs` 里 `use rand::Rng;` 并调用 `rand::thread_rng().gen_range(1..=100)`。"},{"title":"运行验证","body":"`cargo run`，每次应输出不同的 1 到 100 之间的数字。"}]' />

照着改完的 `Cargo.toml` 长这样（新建项目时把 `[package]` 里的 name 换成 `lucky`）：

```toml
[package]
name = "lucky"
version = "0.1.0"
edition = "2021"

[dependencies]
rand = "0.8"
```

```rust
use rand::Rng;

fn main() {
    let mut rng = rand::thread_rng();
    let n: i32 = rng.gen_range(1..=100);
    println!("今天的幸运数字是 {}", n);
}
```

这段代码用了第三方 crate，Rust Playground 装不了 `rand`，请在本地项目里执行 `cargo run`。

从建项目到跑起来，一次完整迭代其实就这五步：

<FlowTimeline title="一次 Cargo 迭代" :steps='[{"title":"cargo new","desc":"生成 Cargo.toml 与 src/main.rs","tone":"blue"},{"title":"cargo add","desc":"把依赖写进 Cargo.toml 并解析版本","tone":"orange"},{"title":"编辑代码","desc":"在 src/ 里写实现与同文件的单元测试","tone":"green"},{"title":"cargo test","desc":"跑单元测试、集成测试与文档测试","tone":"purple"},{"title":"cargo run","desc":"编译并执行；增量构建只重编改动过的 crate","tone":"blue"}]' direction="horizontal" />

## 模块：把代码拆到不同文件

```text
src/
├── main.rs        # 入口
├── math.rs        # 子模块
└── model/
    └── mod.rs     # 目录模块
```

下面是**两个文件**的内容，按注释分别保存成 `src/math.rs` 与 `src/main.rs`，在本地 cargo 项目里运行。不要整块粘进同一个文件（会报 `file not found for module math`）；Rust Playground 只有一个文件，点「在线运行」也会得到这个报错，属正常。

```rust
// src/math.rs
pub fn double(n: i32) -> i32 { n * 2 }

// src/main.rs
mod math;                 // 声明有 math 这个模块
use crate::math::double;  // 把函数引入当前作用域

fn main() {
    println!("{}", double(4));
}
```

三个关键字先分清楚：

| 关键字 | 作用 |
| --- | --- |
| `mod` | 声明/定义一个模块（可以理解为「有个这个文件」） |
| `use` | 把某个路径引入当前作用域，省得每次写全名 |
| `pub` | 让项对模块外可见（默认私有） |

<Callout type="idea" title="为什么要分模块" text="当 main.rs 超过一两百行，找代码就会变慢。按职责拆分（网络 / 存储 / 模型 / 协议）之后，L5 的 KV Server 才能一层层演进而不乱。这套分层思路现在就该开始习惯。" />

<ConceptDiagram type="pipeline" title="L5 会把一个服务拆成协议层 / 服务层 / 存储层，每层用 trait 解耦" />

## 单元测试：写在代码旁边

```rust
pub fn double(n: i32) -> i32 { n * 2 }

#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn test_double() {
        assert_eq!(double(4), 8);
        assert_eq!(double(0), 0);
    }
}
```

把上面这段放进 `src/lib.rs`（或 `src/main.rs`）末尾，再运行 `cargo test`。`#[cfg(test)]` 表示这段只在测试时编译；`assert_eq!` 不相等就 panic 并打印两边的值。

## 常用命令速查

| 命令 | 作用 |
| --- | --- |
| `cargo new` / `cargo init` | 新建项目 / 在当前目录初始化 |
| `cargo add <crate>` | 添加依赖，自动写入 `Cargo.toml` |
| `cargo check` | 快速检查能否编译（写代码时最常用） |
| `cargo run` | 编译并运行 |
| `cargo build --release` | 优化编译，产物在 `target/release/` |
| `cargo test` | 跑所有测试 |
| `cargo fmt` | 统一格式化代码 |
| `cargo clippy` | 静态检查，给出惯用写法建议 |
| `cargo doc --open` | 生成并打开项目文档 |

<Quiz no="14-1" q="关于 Cargo，下面哪个说法是错的？" :options='["依赖写在 Cargo.toml 的 [dependencies] 下", "Cargo.lock 由 Cargo 自动维护，记录精确版本", "cargo check 会生成可以直接发布的可执行文件", "pub 让模块内的项对外可见"]' answer="2" explain="cargo check 只做检查不生成二进制；要产物得用 cargo build。" />

<Quiz no="14-2" q="想在 main.rs 里使用 math.rs 中的函数，哪些做法是正确的？" :options='["用 mod math; 声明模块", "被调函数需要用 pub 标记（跨模块可见）", "可以用 use 把路径引入作用域", "必须把 math.rs 改名为 main.rs"]' answer="0,1,2" multi="true" explain="mod 声明模块、pub 开放可见性、use 简化路径，三者各司其职。" />

<Exercise title="给项目加个模块，再给它写测试" task="在 cargo 项目里新建 src/greet.rs，写一个 pub fn hello(name: &str) 返回一句问候字符串，然后在 main.rs 里用 mod 和 use 调用它；接着在 greet.rs 末尾补一个 #[cfg(test)] 测试模块，用 assert_eq! 验证输出；最后 cargo run 与 cargo test 都跑一遍。" hints='["跨模块函数要写 pub", "参数借用一个字符串切片即可，本节照抄签名就行", "返回值类型写成 String，用 format! 宏拼接", "测试模块写在 greet.rs 里：#[cfg(test)] mod tests { use super::*; #[test] fn ... }，断言写 assert_eq!(hello(&quot;小明&quot;), ...)"]' solution="// src/greet.rs\npub fn hello(name: &str) -&gt; String {\n    format!(&quot;你好，{}！欢迎学习 Rust。&quot;, name)\n}\n\n#[cfg(test)]\nmod tests {\n    use super::*;\n\n    #[test]\n    fn hello_includes_name() {\n        assert_eq!(hello(&quot;小明&quot;), &quot;你好，小明！欢迎学习 Rust。&quot;);\n    }\n}\n\n// src/main.rs\nmod greet;\nuse greet::hello;\n\nfn main() {\n    println!(&quot;{}&quot;, hello(&quot;小明&quot;));\n}\n\n// 终端：cargo run 看到问候语，cargo test 看到 1 passed" explain="沿用第 10 讲的 &str 参数与 String 返回值；背后的所有权规则会在 L3 展开。把测试写在被测函数旁边，是 Rust 项目最常见的组织方式 —— 这一讲的目标里「测试」那一半，靠的就是这个 assert_eq!。" />

## 小结

- `Cargo.toml` 管项目与依赖，`Cargo.lock` 锁精确版本。
- `mod` 声明模块、`use` 引路径、`pub` 开可见性。
- 单元测试写在 `#[cfg(test)] mod tests` 里，`cargo test` 运行。
- `cargo check` / `fmt` / `clippy` 是日常三件套。

<CheckList id="cargo-check" title="学完本节，你应该能…" :items='["读懂并修改 Cargo.toml 的依赖段", "把一个函数拆到独立模块并在 main 里调用", "写出一个 assert_eq! 单元测试", "说出 cargo check / fmt / clippy 各自的用途"]' />

[上一讲：第 13 讲 match 与模式匹配入门 →](/basics/match-basics.md) · [下一讲：第 15 讲 阶段综合：成绩统计程序 →](/basics/capstone.md)
