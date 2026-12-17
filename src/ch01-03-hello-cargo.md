## Hello, Cargo! {#hello-cargo}

Cargo là hệ thống build và trình quản lý package của Rust. Hầu hết các
Rustacean dùng công cụ này để quản lý dự án Rust của họ vì Cargo xử lý rất nhiều
tác vụ cho bạn, chẳng hạn như build mã, tải về các thư viện mà mã của bạn phụ
thuộc vào, và build những thư viện đó. (Chúng ta gọi các thư viện mà mã của bạn
cần là _dependency_.)

Những chương trình Rust đơn giản nhất, như cái chúng ta đã viết cho đến giờ,
không có dependency nào. Nếu chúng ta build dự án “Hello, world!” bằng Cargo, nó
sẽ chỉ dùng phần của Cargo xử lý việc build mã. Khi bạn viết các chương trình
Rust phức tạp hơn, bạn sẽ thêm dependency, và nếu bạn bắt đầu dự án bằng Cargo,
việc thêm dependency sẽ dễ dàng hơn nhiều.

Vì phần lớn các dự án Rust dùng Cargo, phần còn lại của cuốn sách giả định rằng
bạn cũng đang dùng Cargo. Cargo được cài sẵn cùng Rust nếu bạn dùng trình cài
đặt chính thức đã nói đến trong mục [“Cài đặt”][installation]<!-- ignore -->.
Nếu bạn cài Rust bằng cách khác, hãy kiểm tra xem Cargo đã được cài chưa bằng
cách nhập lệnh sau vào terminal:

```console
$ cargo --version
```

Nếu thấy số phiên bản, tức là bạn đã có nó! Nếu thấy lỗi, chẳng hạn `command
not found`, hãy xem tài liệu về phương pháp cài đặt của bạn để biết cách cài
Cargo riêng.

### Tạo dự án với Cargo {#creating-a-project-with-cargo}

Hãy tạo một dự án mới bằng Cargo và xem nó khác thế nào so với dự án “Hello,
world!” ban đầu của chúng ta. Hãy quay lại thư mục _projects_ của bạn (hoặc nơi
bạn đã quyết định lưu mã). Sau đó, trên bất kỳ hệ điều hành nào, hãy chạy:

```console
$ cargo new hello_cargo
$ cd hello_cargo
```

Lệnh đầu tiên tạo một thư mục mới và dự án có tên _hello_cargo_. Chúng ta đặt
tên dự án là _hello_cargo_, và Cargo tạo các file của nó trong một thư mục cùng
tên.

Hãy vào thư mục _hello_cargo_ và liệt kê các file. Bạn sẽ thấy Cargo đã tạo cho
chúng ta hai file và một thư mục: một file _Cargo.toml_ và một thư mục _src_ với
file _main.rs_ bên trong.

Nó cũng đã khởi tạo một kho Git mới cùng với file _.gitignore_. Các file Git sẽ
không được tạo nếu bạn chạy `cargo new` bên trong một kho Git đã có sẵn; bạn có
thể ghi đè hành vi này bằng cách dùng `cargo new --vcs=git`.

> Lưu ý: Git là một hệ thống quản lý phiên bản phổ biến. Bạn có thể đổi `cargo
> new` để dùng một hệ thống quản lý phiên bản khác hoặc không dùng hệ thống nào
> bằng cách dùng cờ `--vcs`. Chạy `cargo new --help` để xem các tùy chọn có sẵn.

Hãy mở _Cargo.toml_ bằng trình soạn thảo văn bản bạn chọn. Nó sẽ trông tương tự
đoạn mã trong Listing 1-2.

<Listing number="1-2" file-name="Cargo.toml" caption="Nội dung của *Cargo.toml* do `cargo new` tạo ra">

```toml
[package]
name = "hello_cargo"
version = "0.1.0"
edition = "2024"

[dependencies]
```

</Listing>

File này ở định dạng [_TOML_][toml]<!-- ignore --> (_Tom’s Obvious, Minimal
Language_), là định dạng cấu hình của Cargo.

Dòng đầu tiên, `[package]`, là tiêu đề của một phần (section), cho biết các câu
lệnh tiếp theo đang cấu hình một package. Khi chúng ta thêm nhiều thông tin hơn
vào file này, chúng ta sẽ thêm các section khác.

Ba dòng tiếp theo thiết lập thông tin cấu hình mà Cargo cần để biên dịch chương
trình của bạn: tên, phiên bản, và edition của Rust sẽ dùng. Chúng ta sẽ nói về
khóa `edition` trong [Phụ lục E][appendix-e]<!-- ignore -->.

Dòng cuối cùng, `[dependencies]`, là điểm bắt đầu của một section để bạn liệt kê
các dependency của dự án. Trong Rust, các gói mã được gọi là _crate_. Chúng ta
sẽ không cần crate nào khác cho dự án này, nhưng sẽ cần trong dự án đầu tiên ở
Chương 2, nên lúc đó chúng ta sẽ dùng section dependencies này.

Bây giờ hãy mở _src/main.rs_ và xem:

<span class="filename">Tên file: src/main.rs</span>

```rust
fn main() {
    println!("Hello, world!");
}
```

Cargo đã tạo cho bạn một chương trình “Hello, world!”, giống hệt cái chúng ta đã
viết trong Listing 1-1! Cho đến giờ, những khác biệt giữa dự án của chúng ta và
dự án do Cargo tạo ra là Cargo đặt mã trong thư mục _src_, và chúng ta có một
file cấu hình _Cargo.toml_ ở thư mục cấp cao nhất.

Cargo mong đợi các file mã nguồn của bạn nằm trong thư mục _src_. Thư mục dự án
cấp cao nhất chỉ dành cho các file README, thông tin giấy phép, file cấu hình và
mọi thứ khác không liên quan đến mã của bạn. Dùng Cargo giúp bạn tổ chức dự án.
Mọi thứ đều có chỗ của nó, và mọi thứ đều nằm đúng chỗ.

Nếu bạn bắt đầu một dự án không dùng Cargo, như chúng ta đã làm với dự án “Hello,
world!”, bạn có thể chuyển nó thành dự án dùng Cargo. Hãy chuyển mã của dự án
vào thư mục _src_ và tạo một file _Cargo.toml_ phù hợp. Một cách dễ để có file
_Cargo.toml_ đó là chạy `cargo init`, lệnh này sẽ tự động tạo nó cho bạn.

### Build và chạy một dự án Cargo {#building-and-running-a-cargo-project}

Bây giờ hãy xem có gì khác khi chúng ta build và chạy chương trình “Hello,
world!” bằng Cargo! Từ thư mục _hello_cargo_ của bạn, hãy build dự án bằng cách
nhập lệnh sau:

```console
$ cargo build
   Compiling hello_cargo v0.1.0 (file:///projects/hello_cargo)
    Finished dev [unoptimized + debuginfo] target(s) in 2.85 secs
```

Lệnh này tạo một file thực thi trong _target/debug/hello_cargo_ (hoặc
_target\debug\hello_cargo.exe_ trên Windows) thay vì trong thư mục hiện tại của
bạn. Vì bản build mặc định là bản debug, Cargo đặt file nhị phân trong một thư
mục tên _debug_. Bạn có thể chạy file thực thi bằng lệnh này:

```console
$ ./target/debug/hello_cargo # or .\target\debug\hello_cargo.exe on Windows
Hello, world!
```

Nếu mọi thứ suôn sẻ, `Hello, world!` sẽ được in ra terminal. Chạy `cargo build`
lần đầu cũng khiến Cargo tạo một file mới ở cấp cao nhất: _Cargo.lock_. File này
theo dõi chính xác phiên bản của các dependency trong dự án của bạn. Dự án này
không có dependency, nên file khá thưa thớt. Bạn sẽ không bao giờ cần sửa file
này thủ công; Cargo quản lý nội dung của nó cho bạn.

Chúng ta vừa build một dự án bằng `cargo build` và chạy nó bằng
`./target/debug/hello_cargo`, nhưng chúng ta cũng có thể dùng `cargo run` để biên
dịch mã rồi chạy file thực thi thu được, tất cả trong một lệnh:

```console
$ cargo run
    Finished dev [unoptimized + debuginfo] target(s) in 0.0 secs
     Running `target/debug/hello_cargo`
Hello, world!
```

Dùng `cargo run` tiện hơn là phải nhớ chạy `cargo build` rồi dùng đường dẫn đầy
đủ đến file nhị phân, nên hầu hết lập trình viên dùng `cargo run`.

Lưu ý rằng lần này chúng ta không thấy kết quả cho biết Cargo đang biên dịch
`hello_cargo`. Cargo nhận ra rằng các file không thay đổi, nên nó không build lại
mà chỉ chạy file nhị phân. Nếu bạn đã sửa mã nguồn, Cargo sẽ build lại dự án
trước khi chạy, và bạn sẽ thấy kết quả này:

```console
$ cargo run
   Compiling hello_cargo v0.1.0 (file:///projects/hello_cargo)
    Finished dev [unoptimized + debuginfo] target(s) in 0.33 secs
     Running `target/debug/hello_cargo`
Hello, world!
```

Cargo cũng cung cấp một lệnh gọi là `cargo check`. Lệnh này kiểm tra nhanh mã của
bạn để đảm bảo nó biên dịch được nhưng không tạo file thực thi:

```console
$ cargo check
   Checking hello_cargo v0.1.0 (file:///projects/hello_cargo)
    Finished dev [unoptimized + debuginfo] target(s) in 0.32 secs
```

Tại sao bạn lại không muốn có file thực thi? Thông thường, `cargo check` nhanh hơn
nhiều so với `cargo build` vì nó bỏ qua bước tạo file thực thi. Nếu bạn liên tục
kiểm tra công việc trong khi viết mã, dùng `cargo check` sẽ đẩy nhanh quá trình
cho bạn biết dự án có còn biên dịch được hay không! Vì vậy, nhiều Rustacean chạy
`cargo check` định kỳ khi viết chương trình để đảm bảo nó biên dịch được. Sau đó,
họ chạy `cargo build` khi sẵn sàng dùng file thực thi.

Hãy tóm tắt những gì chúng ta đã học về Cargo cho đến giờ:

- Chúng ta có thể tạo dự án bằng `cargo new`.
- Chúng ta có thể build dự án bằng `cargo build`.
- Chúng ta có thể build và chạy dự án trong một bước bằng `cargo run`.
- Chúng ta có thể build dự án mà không tạo file nhị phân để kiểm tra lỗi bằng
  `cargo check`.
- Thay vì lưu kết quả build vào cùng thư mục với mã của chúng ta, Cargo lưu nó
  trong thư mục _target/debug_.

Một lợi thế bổ sung của việc dùng Cargo là các lệnh giống nhau bất kể bạn làm
việc trên hệ điều hành nào. Vì vậy, từ đây trở đi, chúng tôi sẽ không đưa ra
hướng dẫn riêng cho Linux và macOS so với Windows nữa.

### Build để phát hành {#building-for-release}

Khi dự án của bạn cuối cùng đã sẵn sàng để phát hành, bạn có thể dùng `cargo build
--release` để biên dịch nó với các tối ưu hóa. Lệnh này sẽ tạo file thực thi
trong _target/release_ thay vì _target/debug_. Các tối ưu hóa làm mã Rust của
bạn chạy nhanh hơn, nhưng bật chúng lên sẽ kéo dài thời gian biên dịch chương
trình. Đó là lý do có hai profile khác nhau: một cho phát triển, khi bạn muốn
build lại nhanh và thường xuyên, và một để build chương trình cuối cùng mà bạn sẽ
đưa cho người dùng, thứ sẽ không bị build lại nhiều lần và sẽ chạy nhanh nhất có
thể. Nếu bạn đang đo hiệu năng (benchmark) thời gian chạy của mã, hãy chắc chắn
chạy `cargo build --release` và benchmark bằng file thực thi trong
_target/release_.

<!-- Old headings. Do not remove or links may break. -->
<a id="cargo-as-convention"></a>

### Tận dụng các quy ước của Cargo {#leveraging-cargos-conventions}

Với các dự án đơn giản, Cargo không mang lại nhiều giá trị so với chỉ dùng
`rustc`, nhưng nó sẽ chứng tỏ giá trị khi chương trình của bạn trở nên phức tạp
hơn. Khi chương trình lớn lên thành nhiều file hoặc cần một dependency, để Cargo
điều phối việc build sẽ dễ dàng hơn nhiều.

Dù dự án `hello_cargo` đơn giản, giờ nó đã dùng nhiều công cụ thực tế mà bạn sẽ
dùng trong suốt sự nghiệp Rust của mình. Thực tế, để làm việc với bất kỳ dự án
có sẵn nào, bạn có thể dùng các lệnh sau để lấy mã về bằng Git, chuyển đến thư
mục của dự án đó và build:

```console
$ git clone example.org/someproject
$ cd someproject
$ cargo build
```

Để biết thêm thông tin về Cargo, hãy xem [tài liệu của nó][cargo].

## Tóm tắt {#summary}

Bạn đã có một khởi đầu rất tốt trên hành trình Rust! Trong chương này, bạn đã học
cách:

- Cài đặt phiên bản ổn định mới nhất của Rust bằng `rustup`.
- Cập nhật lên phiên bản Rust mới hơn.
- Mở tài liệu được cài cục bộ.
- Viết và chạy chương trình “Hello, world!” bằng cách dùng trực tiếp `rustc`.
- Tạo và chạy một dự án mới theo các quy ước của Cargo.

Đây là thời điểm tuyệt vời để xây dựng một chương trình đáng kể hơn nhằm làm
quen với việc đọc và viết mã Rust. Vì vậy, trong Chương 2, chúng ta sẽ xây dựng
một chương trình trò chơi đoán số. Nếu bạn muốn bắt đầu bằng việc tìm hiểu cách
các khái niệm lập trình phổ biến hoạt động trong Rust, hãy xem Chương 3 rồi quay
lại Chương 2.

[installation]: ch01-01-installation.html#installation
[toml]: https://toml.io
[appendix-e]: appendix-05-editions.html
[cargo]: https://doc.rust-lang.org/cargo/
