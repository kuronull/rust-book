## Cargo Workspace {#cargo-workspaces}

Ở Chương 12, chúng ta đã xây dựng một package gồm một binary crate và một library crate. Khi dự án của bạn phát triển, bạn có thể thấy library crate tiếp tục lớn lên và bạn muốn tách package của mình thêm thành nhiều library crate. Cargo cung cấp một tính năng gọi là _workspace_ có thể giúp quản lý nhiều package liên quan được phát triển song song.

### Tạo một Workspace {#creating-a-workspace}

_Workspace_ là một tập các package dùng chung cùng _Cargo.lock_ và thư mục đầu ra. Hãy tạo một dự án dùng workspace—chúng ta sẽ dùng mã tầm thường để có thể tập trung vào cấu trúc của workspace. Có nhiều cách để cấu trúc một workspace, nên chúng ta sẽ chỉ trình bày một cách phổ biến. Chúng ta sẽ có một workspace chứa một binary và hai thư viện. Binary, sẽ cung cấp chức năng chính, sẽ phụ thuộc vào hai thư viện. Một thư viện sẽ cung cấp hàm `add_one` và thư viện kia cung cấp hàm `add_two`. Ba crate này sẽ là một phần của cùng một workspace. Chúng ta sẽ bắt đầu bằng cách tạo một thư mục mới cho workspace:

```console
$ mkdir add
$ cd add
```

Tiếp theo, trong thư mục _add_, chúng ta tạo file _Cargo.toml_ sẽ cấu hình toàn bộ workspace. File này sẽ không có section `[package]`. Thay vào đó, nó sẽ bắt đầu bằng một section `[workspace]` cho phép chúng ta thêm các thành viên vào workspace. Chúng ta cũng chú ý dùng phiên bản mới nhất và tốt nhất của thuật toán resolver của Cargo trong workspace bằng cách đặt giá trị `resolver` là `"3"`:

<span class="filename">Tên file: Cargo.toml</span>

```toml
{{#include ../listings/ch14-more-about-cargo/no-listing-01-workspace/add/Cargo.toml}}
```

Tiếp theo, chúng ta sẽ tạo binary crate `adder` bằng cách chạy `cargo new` trong thư mục _add_:

<!-- manual-regeneration
cd listings/ch14-more-about-cargo/output-only-01-adder-crate/add
remove `members = ["adder"]` from Cargo.toml
rm -rf adder
cargo new adder
copy output below
-->

```console
$ cargo new adder
     Created binary (application) `adder` package
      Adding `adder` as member of workspace at `file:///projects/add`
```

Chạy `cargo new` bên trong một workspace cũng tự động thêm package mới được tạo vào khóa `members` trong định nghĩa `[workspace]` trong _Cargo.toml_ của workspace, như sau:

```toml
{{#include ../listings/ch14-more-about-cargo/output-only-01-adder-crate/add/Cargo.toml}}
```

Đến đây, chúng ta có thể build workspace bằng cách chạy `cargo build`. Các file trong thư mục _add_ của bạn sẽ trông như sau:

```text
├── Cargo.lock
├── Cargo.toml
├── adder
│   ├── Cargo.toml
│   └── src
│       └── main.rs
└── target
```

Workspace có một thư mục _target_ ở cấp cao nhất nơi các artifact đã biên dịch sẽ được đặt vào; package `adder` không có thư mục _target_ riêng. Ngay cả khi chúng ta chạy `cargo build` từ bên trong thư mục _adder_, các artifact đã biên dịch vẫn sẽ nằm trong _add/target_ thay vì _add/adder/target_. Cargo cấu trúc thư mục _target_ trong một workspace như thế này vì các crate trong một workspace được dự định phụ thuộc vào nhau. Nếu mỗi crate có thư mục _target_ riêng, mỗi crate sẽ phải biên dịch lại từng crate khác trong workspace để đặt các artifact vào thư mục _target_ riêng của nó. Bằng cách chia sẻ một thư mục _target_, các crate có thể tránh việc build lại không cần thiết.

### Tạo package thứ hai trong Workspace {#creating-the-second-package-in-the-workspace}

Tiếp theo, hãy tạo một package thành viên khác trong workspace và gọi nó là `add_one`. Hãy tạo một library crate mới tên `add_one`:

<!-- manual-regeneration
cd listings/ch14-more-about-cargo/output-only-02-add-one/add
remove `"add_one"` from `members` list in Cargo.toml
rm -rf add_one
cargo new add_one --lib
copy output below
-->

```console
$ cargo new add_one --lib
     Created library `add_one` package
      Adding `add_one` as member of workspace at `file:///projects/add`
```

_Cargo.toml_ cấp cao nhất giờ sẽ bao gồm đường dẫn _add_one_ trong danh sách `members`:

<span class="filename">Tên file: Cargo.toml</span>

```toml
{{#include ../listings/ch14-more-about-cargo/no-listing-02-workspace-with-two-crates/add/Cargo.toml}}
```

Thư mục _add_ của bạn giờ nên có các thư mục và file sau:

```text
├── Cargo.lock
├── Cargo.toml
├── add_one
│   ├── Cargo.toml
│   └── src
│       └── lib.rs
├── adder
│   ├── Cargo.toml
│   └── src
│       └── main.rs
└── target
```

Trong file _add_one/src/lib.rs_, hãy thêm một hàm `add_one`:

<span class="filename">Tên file: add_one/src/lib.rs</span>

```rust,noplayground
{{#rustdoc_include ../listings/ch14-more-about-cargo/no-listing-02-workspace-with-two-crates/add/add_one/src/lib.rs}}
```

Giờ chúng ta có thể cho package `adder` với binary của chúng ta phụ thuộc vào package `add_one` có thư viện của chúng ta. Trước tiên, chúng ta sẽ cần thêm một path dependency vào `add_one` trong _adder/Cargo.toml_.

<span class="filename">Tên file: adder/Cargo.toml</span>

```toml
{{#include ../listings/ch14-more-about-cargo/no-listing-02-workspace-with-two-crates/add/adder/Cargo.toml:6:7}}
```

Cargo không giả định rằng các crate trong một workspace sẽ phụ thuộc vào nhau, nên chúng ta cần tường minh về các mối quan hệ phụ thuộc.

Tiếp theo, hãy dùng hàm `add_one` (từ crate `add_one`) trong crate `adder`. Hãy mở file _adder/src/main.rs_ và đổi hàm `main` để gọi hàm `add_one`, như trong Listing 14-7.

<Listing number="14-7" file-name="adder/src/main.rs" caption="Dùng library crate `add_one` từ crate `adder`">

```rust,ignore
{{#rustdoc_include ../listings/ch14-more-about-cargo/listing-14-07/add/adder/src/main.rs}}
```

</Listing>

Hãy build workspace bằng cách chạy `cargo build` trong thư mục _add_ cấp cao nhất!

<!-- manual-regeneration
cd listings/ch14-more-about-cargo/listing-14-07/add
cargo build
copy output below; the output updating script doesn't handle subdirectories in paths properly
-->

```console
$ cargo build
   Compiling add_one v0.1.0 (file:///projects/add/add_one)
   Compiling adder v0.1.0 (file:///projects/add/adder)
    Finished `dev` profile [unoptimized + debuginfo] target(s) in 0.22s
```

Để chạy binary crate từ thư mục _add_, chúng ta có thể chỉ định package nào trong workspace chúng ta muốn chạy bằng cách dùng đối số `-p` và tên package với `cargo run`:

<!-- manual-regeneration
cd listings/ch14-more-about-cargo/listing-14-07/add
cargo run -p adder
copy output below; the output updating script doesn't handle subdirectories in paths properly
-->

```console
$ cargo run -p adder
    Finished `dev` profile [unoptimized + debuginfo] target(s) in 0.00s
     Running `target/debug/adder`
Hello, world! 10 plus one is 11!
```

Lệnh này chạy mã trong _adder/src/main.rs_, phụ thuộc vào crate `add_one`.

<!-- Old headings. Do not remove or links may break. -->

<a id="depending-on-an-external-package-in-a-workspace"></a>

### Phụ thuộc vào một Package bên ngoài {#depending-on-an-external-package}

Lưu ý rằng workspace chỉ có một file _Cargo.lock_ ở cấp cao nhất, thay vì có một _Cargo.lock_ trong thư mục của mỗi crate. Điều này đảm bảo rằng tất cả các crate đang dùng cùng phiên bản của tất cả các dependency. Nếu chúng ta thêm package `rand` vào các file _adder/Cargo.toml_ và _add_one/Cargo.toml_, Cargo sẽ giải quyết cả hai thành một phiên bản `rand` và ghi lại điều đó trong một _Cargo.lock_ duy nhất. Làm cho tất cả các crate trong workspace dùng cùng các dependency nghĩa là các crate sẽ luôn tương thích với nhau. Hãy thêm crate `rand` vào section `[dependencies]` trong file _add_one/Cargo.toml_ để chúng ta có thể dùng crate `rand` trong crate `add_one`:

<!-- When updating the version of `rand` used, also update the version of
`rand` used in these files so they all match:

* ch01-01-installation.md
* ch02-00-guessing-game-tutorial.md
* ch07-04-bringing-paths-into-scope-with-the-use-keyword.md
-->

<span class="filename">Tên file: add_one/Cargo.toml</span>

```toml
{{#include ../listings/ch14-more-about-cargo/no-listing-03-workspace-with-external-dependency/add/add_one/Cargo.toml:6:7}}
```

Giờ chúng ta có thể thêm `use rand;` vào file _add_one/src/lib.rs_, và build toàn bộ workspace bằng cách chạy `cargo build` trong thư mục _add_ sẽ kéo vào và biên dịch crate `rand`. Chúng ta sẽ nhận một cảnh báo vì chúng ta không tham chiếu đến `rand` mà chúng ta đã đưa vào phạm vi:

<!-- manual-regeneration
cd listings/ch14-more-about-cargo/no-listing-03-workspace-with-external-dependency/add
cargo build
copy output below; the output updating script doesn't handle subdirectories in paths properly
-->

```console
$ cargo build
    Updating crates.io index
  Downloaded rand v0.10.1
   --snip--
   Compiling rand v0.10.1
   Compiling add_one v0.1.0 (file:///projects/add/add_one)
warning: unused import: `rand`
 --> add_one/src/lib.rs:1:5
  |
1 | use rand;
  |     ^^^^
  |
  = note: `#[warn(unused_imports)]` (part of `#[warn(unused)]`) on by default

warning: `add_one` (lib) generated 1 warning (run `cargo fix --lib -p add_one` to apply 1 suggestion)
   Compiling adder v0.1.0 (file:///projects/add/adder)
    Finished `dev` profile [unoptimized + debuginfo] target(s) in 0.95s
```

_Cargo.lock_ cấp cao nhất giờ chứa thông tin về dependency của `add_one` vào `rand`. Tuy nhiên, dù `rand` được dùng ở đâu đó trong workspace, chúng ta không thể dùng nó trong các crate khác trong workspace trừ khi chúng ta cũng thêm `rand` vào các file _Cargo.toml_ của chúng. Ví dụ, nếu chúng ta thêm `use rand;` vào file _adder/src/main.rs_ cho package `adder`, chúng ta sẽ nhận một lỗi:

<!-- manual-regeneration
cd listings/ch14-more-about-cargo/output-only-03-use-rand/add
cargo build
copy output below; the output updating script doesn't handle subdirectories in paths properly
-->

```console
$ cargo build
  --snip--
   Compiling adder v0.1.0 (file:///projects/add/adder)
error[E0432]: unresolved import `rand`
 --> adder/src/main.rs:2:5
  |
2 | use rand;
  |     ^^^^ no external crate `rand`
```

Để sửa điều này, hãy sửa file _Cargo.toml_ cho package `adder` và cho biết rằng `rand` cũng là một dependency của nó. Build package `adder` sẽ thêm `rand` vào danh sách dependency của `adder` trong _Cargo.lock_, nhưng sẽ không có bản sao bổ sung nào của `rand` được tải về. Cargo sẽ đảm bảo rằng mọi crate trong mọi package trong workspace dùng package `rand` sẽ dùng cùng một phiên bản miễn là chúng chỉ định các phiên bản `rand` tương thích, tiết kiệm không gian cho chúng ta và đảm bảo rằng các crate trong workspace sẽ tương thích với nhau.

Nếu các crate trong workspace chỉ định các phiên bản không tương thích của cùng một dependency, Cargo sẽ giải quyết từng cái nhưng vẫn cố giải quyết ít phiên bản nhất có thể.

### Thêm kiểm thử vào Workspace {#adding-a-test-to-a-workspace}

Để cải tiến thêm, hãy thêm một kiểm thử cho hàm `add_one::add_one` trong crate `add_one`:

<span class="filename">Tên file: add_one/src/lib.rs</span>

```rust,noplayground
{{#rustdoc_include ../listings/ch14-more-about-cargo/no-listing-04-workspace-with-tests/add/add_one/src/lib.rs}}
```

Giờ hãy chạy `cargo test` trong thư mục _add_ cấp cao nhất. Chạy `cargo test` trong một workspace được cấu trúc như thế này sẽ chạy các kiểm thử cho tất cả các crate trong workspace:

<!-- manual-regeneration
cd listings/ch14-more-about-cargo/no-listing-04-workspace-with-tests/add
cargo test
copy output below; the output updating script doesn't handle subdirectories in
paths properly
-->

```console
$ cargo test
   Compiling add_one v0.1.0 (file:///projects/add/add_one)
   Compiling adder v0.1.0 (file:///projects/add/adder)
    Finished `test` profile [unoptimized + debuginfo] target(s) in 0.20s
     Running unittests src/lib.rs (target/debug/deps/add_one-93c49ee75dc46543)

running 1 test
test tests::it_works ... ok

test result: ok. 1 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out; finished in 0.00s

     Running unittests src/main.rs (target/debug/deps/adder-3a47283c568d2b6a)

running 0 tests

test result: ok. 0 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out; finished in 0.00s

   Doc-tests add_one

running 0 tests

test result: ok. 0 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out; finished in 0.00s
```

Phần đầu tiên của kết quả cho thấy kiểm thử `it_works` trong crate `add_one` đã đạt. Phần tiếp theo cho thấy không có kiểm thử nào được tìm thấy trong crate `adder`, và rồi phần cuối cùng cho thấy không có kiểm thử tài liệu nào được tìm thấy trong crate `add_one`.

Chúng ta cũng có thể chạy kiểm thử cho một crate cụ thể trong workspace từ thư mục cấp cao nhất bằng cách dùng cờ `-p` và chỉ định tên của crate chúng ta muốn kiểm thử:

<!-- manual-regeneration
cd listings/ch14-more-about-cargo/no-listing-04-workspace-with-tests/add
cargo test -p add_one
copy output below; the output updating script doesn't handle subdirectories in paths properly
-->

```console
$ cargo test -p add_one
    Finished `test` profile [unoptimized + debuginfo] target(s) in 0.00s
     Running unittests src/lib.rs (target/debug/deps/add_one-93c49ee75dc46543)

running 1 test
test tests::it_works ... ok

test result: ok. 1 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out; finished in 0.00s

   Doc-tests add_one

running 0 tests

test result: ok. 0 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out; finished in 0.00s
```

Kết quả này cho thấy `cargo test` chỉ chạy các kiểm thử cho crate `add_one` và không chạy các kiểm thử của crate `adder`.

Nếu bạn xuất bản các crate trong workspace lên [crates.io](https://crates.io/)<!-- ignore -->, mỗi crate trong workspace sẽ cần được xuất bản riêng. Giống như `cargo test`, chúng ta có thể xuất bản một crate cụ thể trong workspace của chúng ta bằng cách dùng cờ `-p` và chỉ định tên của crate chúng ta muốn xuất bản.

Để luyện tập thêm, hãy thêm một crate `add_two` vào workspace này theo cách tương tự như crate `add_one`!

Khi dự án của bạn lớn lên, hãy cân nhắc dùng workspace: nó cho phép bạn làm việc với các thành phần nhỏ hơn, dễ hiểu hơn so với một khối mã lớn. Hơn nữa, giữ các crate trong một workspace có thể làm việc phối hợp giữa các crate dễ dàng hơn nếu chúng thường được thay đổi cùng lúc.
