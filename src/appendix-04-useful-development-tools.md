## Phụ lục D: Công cụ phát triển hữu ích {#appendix-d-useful-development-tools}

Trong phụ lục này, chúng ta nói về một số công cụ phát triển hữu ích mà dự án Rust cung cấp. Chúng ta sẽ xem định dạng tự động, cách nhanh để áp dụng các bản sửa cảnh báo, một linter, và tích hợp với IDE.

### Định dạng tự động bằng `rustfmt` {#automatic-formatting-with-rustfmt}

Công cụ `rustfmt` định dạng lại mã của bạn theo phong cách mã của cộng đồng. Nhiều dự án cộng tác dùng `rustfmt` để ngăn các tranh cãi về phong cách nào cần dùng khi viết Rust: mọi người định dạng mã của họ bằng công cụ này.

Các bản cài đặt Rust bao gồm `rustfmt` theo mặc định, nên bạn hẳn đã có các chương trình `rustfmt` và `cargo-fmt` trên hệ thống. Hai lệnh này tương tự `rustc` và `cargo` ở chỗ `rustfmt` cho phép kiểm soát chi tiết hơn và `cargo-fmt` hiểu các quy ước của một dự án dùng Cargo. Để định dạng bất kỳ dự án Cargo nào, hãy nhập:

```console
$ cargo fmt
```

Chạy lệnh này định dạng lại tất cả mã Rust trong crate hiện tại. Điều này chỉ nên đổi phong cách mã, không đổi ngữ nghĩa mã. Để biết thêm về `rustfmt`, xem [tài liệu của nó][rustfmt].

### Sửa mã của bạn bằng `rustfix` {#fix-your-code-with-rustfix}

Công cụ `rustfix` đi kèm các bản cài đặt Rust và có thể tự động sửa các cảnh báo của trình biên dịch có cách sửa vấn đề rõ ràng mà nhiều khả năng là điều bạn muốn. Bạn có lẽ đã thấy các cảnh báo trình biên dịch trước đây. Ví dụ, hãy xét mã này:

<span class="filename">Tên file: src/main.rs</span>

```rust
fn main() {
    let mut x = 42;
    println!("{x}");
}
```

Ở đây, chúng ta đang định nghĩa biến `x` là khả biến, nhưng chúng ta không bao giờ thực sự thay đổi nó. Rust cảnh báo chúng ta về điều đó:

```console
$ cargo build
   Compiling myprogram v0.1.0 (file:///projects/myprogram)
warning: variable does not need to be mutable
 --> src/main.rs:2:9
  |
2 |     let mut x = 0;
  |         ----^
  |         |
  |         help: remove this `mut`
  |
  = note: `#[warn(unused_mut)]` on by default
```

Cảnh báo gợi ý chúng ta xóa từ khóa `mut`. Chúng ta có thể tự động áp dụng gợi ý đó bằng công cụ `rustfix` bằng cách chạy lệnh `cargo fix`:

```console
$ cargo fix
    Checking myprogram v0.1.0 (file:///projects/myprogram)
      Fixing src/main.rs (1 fix)
    Finished dev [unoptimized + debuginfo] target(s) in 0.59s
```

Khi chúng ta xem lại _src/main.rs_, chúng ta sẽ thấy `cargo fix` đã đổi mã:

<span class="filename">Tên file: src/main.rs</span>

```rust
fn main() {
    let x = 42;
    println!("{x}");
}
```

Biến `x` giờ là bất biến, và cảnh báo không còn xuất hiện.

Bạn cũng có thể dùng lệnh `cargo fix` để chuyển mã của bạn giữa các edition Rust khác nhau. Edition được đề cập trong [Phụ lục E][editions]<!-- ignore -->.

### Thêm nhiều lint hơn với Clippy {#more-lints-with-clippy}

Công cụ Clippy là một tập hợp các lint để phân tích mã của bạn để bạn có thể bắt các lỗi phổ biến và cải thiện mã Rust của mình. Clippy đi kèm các bản cài đặt Rust tiêu chuẩn.

Để chạy các lint của Clippy trên bất kỳ dự án Cargo nào, hãy nhập:

```console
$ cargo clippy
```

Ví dụ, giả sử bạn viết một chương trình dùng một giá trị xấp xỉ của một hằng số toán học, chẳng hạn pi, như chương trình này:

<Listing file-name="src/main.rs">

```rust
fn main() {
    let x = 3.1415;
    let r = 8.0;
    println!("the area of the circle is {}", x * r * r);
}
```

</Listing>

Chạy `cargo clippy` trên dự án này cho ra lỗi này:

```text
error: approximate value of `f{32, 64}::consts::PI` found
 --> src/main.rs:2:13
  |
2 |     let x = 3.1415;
  |             ^^^^^^
  |
  = note: `#[deny(clippy::approx_constant)]` on by default
  = help: consider using the constant directly
  = help: for further information visit https://rust-lang.github.io/rust-clippy/master/index.html#approx_constant
```

Lỗi này cho bạn biết rằng Rust đã định nghĩa sẵn một hằng số `PI` chính xác hơn, và chương trình của bạn sẽ đúng hơn nếu bạn dùng hằng số đó. Khi đó bạn sẽ đổi mã để dùng hằng số `PI`.

Mã sau không gây ra bất kỳ lỗi hay cảnh báo nào từ Clippy:

<Listing file-name="src/main.rs">

```rust
fn main() {
    let x = std::f64::consts::PI;
    let r = 8.0;
    println!("the area of the circle is {}", x * r * r);
}
```

</Listing>

Để biết thêm về Clippy, xem [tài liệu của nó][clippy].

### Tích hợp IDE dùng `rust-analyzer` {#ide-integration-using-rust-analyzer}

Để hỗ trợ tích hợp IDE, cộng đồng Rust khuyến nghị dùng [`rust-analyzer`][rust-analyzer]<!-- ignore -->. Công cụ này là một tập hợp các tiện ích lấy trình biên dịch làm trung tâm giao tiếp bằng [Language Server Protocol][lsp]<!-- ignore -->, một đặc tả để các IDE và ngôn ngữ lập trình giao tiếp với nhau. Nhiều client khác nhau có thể dùng `rust-analyzer`, chẳng hạn [plug-in Rust analyzer cho Visual Studio Code][vscode].

Truy cập [trang chủ][rust-analyzer]<!-- ignore --> của dự án `rust-analyzer` để xem hướng dẫn cài đặt, rồi cài đặt hỗ trợ language server trong IDE cụ thể của bạn. IDE của bạn sẽ có thêm các khả năng như tự động hoàn thành, nhảy đến định nghĩa và lỗi nội tuyến.

[rustfmt]: https://github.com/rust-lang/rustfmt
[editions]: appendix-05-editions.md
[clippy]: https://github.com/rust-lang/rust-clippy
[rust-analyzer]: https://rust-analyzer.github.io
[lsp]: http://langserver.org/
[vscode]: https://marketplace.visualstudio.com/items?itemName=rust-lang.rust-analyzer
