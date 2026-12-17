<!-- Old headings. Do not remove or links may break. -->

<a id="installing-binaries-from-cratesio-with-cargo-install"></a>

## Cài đặt file thực thi với `cargo install` {#installing-binaries-with-cargo-install}

Lệnh `cargo install` cho phép bạn cài đặt và dùng các binary crate cục bộ. Điều này không nhằm thay thế các package hệ thống; nó nhằm là một cách thuận tiện để các lập trình viên Rust cài đặt các công cụ mà người khác đã chia sẻ trên [crates.io](https://crates.io/)<!-- ignore -->. Lưu ý rằng bạn chỉ có thể cài đặt các package có mục tiêu binary. _Mục tiêu binary_ là chương trình chạy được được tạo ra nếu crate có file _src/main.rs_ hoặc một file khác được chỉ định là binary, khác với mục tiêu thư viện không tự chạy được nhưng phù hợp để đưa vào các chương trình khác. Thường crate có thông tin trong file README về việc crate là một thư viện, có mục tiêu binary, hay cả hai.

Tất cả các binary được cài đặt bằng `cargo install` được lưu trong thư mục _bin_ của thư mục gốc cài đặt. Nếu bạn cài đặt Rust bằng _rustup.rs_ và không có cấu hình tùy chỉnh nào, thư mục này sẽ là *$HOME/.cargo/bin*. Hãy đảm bảo thư mục này nằm trong `$PATH` của bạn để có thể chạy các chương trình bạn đã cài đặt bằng `cargo install`.

Ví dụ, ở Chương 12 chúng ta đã đề cập rằng có một bản cài đặt Rust của công cụ `grep` tên `ripgrep` để tìm kiếm file. Để cài đặt `ripgrep`, chúng ta có thể chạy lệnh sau:

<!-- manual-regeneration
cargo install something you don't have, copy relevant output below
-->

```console
$ cargo install ripgrep
    Updating crates.io index
  Downloaded ripgrep v14.1.1
  Downloaded 1 crate (213.6 KB) in 0.40s
  Installing ripgrep v14.1.1
--snip--
   Compiling grep v0.3.2
    Finished `release` profile [optimized + debuginfo] target(s) in 6.73s
  Installing ~/.cargo/bin/rg
   Installed package `ripgrep v14.1.1` (executable `rg`)
```

Dòng áp chót của kết quả cho thấy vị trí và tên của file nhị phân đã cài đặt, trong trường hợp `ripgrep` là `rg`. Miễn là thư mục cài đặt nằm trong `$PATH` của bạn, như đã đề cập trước đó, bạn có thể chạy `rg --help` và bắt đầu dùng một công cụ tìm kiếm file nhanh hơn, “Rust” hơn!
