# 太初有道，后来有了类型

用 Rust 重写《圣经》和《史记》。

《圣经》按新教的 66 卷编排，《史记》按 130 篇编排。每篇挑一个场景或命题，写成一个能跑的 Rust 函数。共 196 篇，零第三方依赖。

## 项羽为什么不肯过江东？

因为他在巨鹿就把舟 `move` 了。

```rust
struct 舟;
struct 釜;

let 退路 = (舟, 釜);
let 渡河 = move || {
    let (船, 锅) = 退路;
    drop(船);
    drop(锅);
    ["粮"; 3]
};

let 口粮 = 渡河();
// 渡河();  // error[E0382]: use of moved value: `渡河`
```

这段闭包只能调用一次。编译器比诸侯更早知道，项羽没有退路了。

## 摩西怎么分红海？

```rust
let mut 海 = ["水"; 8];
let (左, 右) = 海.split_at_mut(4);
左[3] = "干";
右[0] = "地";
let 路 = 海[3..5].concat();
海.fill("水");
```

百姓过去了，借用也结束了。

## 开卷

直接读 [Rust 源码](classics.rs)，或用浏览器打开 [离线阅读版](classics.html)。支持搜篇名、正文和代码，按左右方向键翻篇。

安装 Rust 和 Cargo 后，在解压出的项目目录（含 Cargo.toml）中运行以下命令。

```sh
cargo run -- --code 项羽本纪
cargo run -- --code 出埃及记
cargo run -- --list
cargo run -- 全部
cargo test
```

也可以单文件编译。请保留文件名 `classics.rs`，程序会在编译时把源码嵌入可执行文件，供 `--code` 展示。

```sh
rustc --edition=2021 classics.rs
./classics --code 商君列传
```

## 版本说明

这是文学改编，包含拟写的对白和评语。篇目参考 [《圣经》和合本](https://zh.wikisource.org/wiki/聖經_(和合本)) 和 [《史记》维基文库点校本](https://zh.wikisource.org/wiki/史記_(維基文庫點校本))。

> 太史公曰，天下之事，患在所有权不明，生命周期不定，及多人同时可变借用也。
