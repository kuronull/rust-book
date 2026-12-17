## Cài đặt {#installation}

Bước đầu tiên là cài đặt Rust. Chúng ta sẽ tải Rust thông qua `rustup`, một công
cụ dòng lệnh để quản lý các phiên bản Rust và các công cụ liên quan. Bạn sẽ cần
kết nối internet để tải về.

> Lưu ý: Nếu vì lý do nào đó bạn không muốn dùng `rustup`, hãy xem [trang Các
> phương pháp cài đặt Rust khác][otherinstall] để biết thêm lựa chọn.

Các bước sau đây cài đặt phiên bản ổn định mới nhất của trình biên dịch Rust.
Các đảm bảo về tính ổn định của Rust bảo đảm rằng mọi ví dụ trong cuốn sách mà
biên dịch được sẽ tiếp tục biên dịch được với các phiên bản Rust mới hơn. Kết
quả đầu ra có thể khác đôi chút giữa các phiên bản vì Rust thường xuyên cải
thiện các thông báo lỗi và cảnh báo. Nói cách khác, bất kỳ phiên bản ổn định nào
mới hơn mà bạn cài bằng các bước này đều sẽ hoạt động đúng như mong đợi với nội
dung của cuốn sách.

> ### Quy ước ký hiệu dòng lệnh
>
> Trong chương này và xuyên suốt cuốn sách, chúng ta sẽ trình bày một số lệnh
> dùng trong terminal. Các dòng bạn cần nhập vào terminal đều bắt đầu bằng `$`.
> Bạn không cần gõ ký tự `$`; đó là dấu nhắc dòng lệnh được hiển thị để đánh
> dấu điểm bắt đầu của mỗi lệnh. Các dòng không bắt đầu bằng `$` thường hiển
> thị kết quả đầu ra của lệnh trước đó. Ngoài ra, các ví dụ dành riêng cho
> PowerShell sẽ dùng `>` thay vì `$`.

### Cài đặt `rustup` trên Linux hoặc macOS {#installing-rustup-on-linux-or-macos}

Nếu bạn dùng Linux hoặc macOS, hãy mở terminal và nhập lệnh sau:

```console
$ curl --proto '=https' --tlsv1.2 https://sh.rustup.rs -sSf | sh
```

Lệnh này tải về một script và bắt đầu cài đặt công cụ `rustup`, công cụ sẽ cài
phiên bản ổn định mới nhất của Rust. Bạn có thể được yêu cầu nhập mật khẩu. Nếu
cài đặt thành công, dòng sau sẽ xuất hiện:

```text
Rust is installed now. Great!
```

Bạn cũng sẽ cần một _linker_, là chương trình mà Rust dùng để ghép các kết quả
biên dịch thành một file. Nhiều khả năng bạn đã có sẵn. Nếu gặp lỗi linker, bạn
nên cài một trình biên dịch C, thường đã bao gồm một linker. Trình biên dịch C
cũng hữu ích vì một số package Rust phổ biến phụ thuộc vào mã C và cần trình
biên dịch C.

Trên macOS, bạn có thể có trình biên dịch C bằng cách chạy:

```console
$ xcode-select --install
```

Người dùng Linux nhìn chung nên cài GCC hoặc Clang, tùy theo tài liệu của bản
phân phối của họ. Ví dụ, nếu bạn dùng Ubuntu, bạn có thể cài package
`build-essential`.

### Cài đặt `rustup` trên Windows {#installing-rustup-on-windows}

Trên Windows, hãy truy cập [https://www.rust-lang.org/tools/install][install]<!-- ignore
--> và làm theo hướng dẫn cài đặt Rust. Ở một bước nào đó trong quá trình cài
đặt, bạn sẽ được yêu cầu cài Visual Studio. Nó cung cấp một linker và các thư
viện gốc cần thiết để biên dịch chương trình. Nếu cần thêm trợ giúp cho bước
này, hãy xem
[https://rust-lang.github.io/rustup/installation/windows-msvc.html][msvc]<!--
ignore -->.

Phần còn lại của cuốn sách dùng các lệnh chạy được trên cả _cmd.exe_ lẫn
PowerShell. Nếu có điểm khác biệt cụ thể, chúng tôi sẽ giải thích nên dùng cái
nào.

### Khắc phục sự cố {#troubleshooting}

Để kiểm tra xem bạn đã cài Rust đúng cách chưa, hãy mở một shell và nhập dòng
sau:

```console
$ rustc --version
```

Bạn sẽ thấy số phiên bản, mã hash của commit và ngày commit của phiên bản ổn
định mới nhất đã phát hành, theo định dạng sau:

```text
rustc x.y.z (abcabcabc yyyy-mm-dd)
```

Nếu thấy thông tin này, bạn đã cài Rust thành công! Nếu không thấy, hãy kiểm tra
xem Rust có nằm trong biến hệ thống `%PATH%` của bạn không, như sau.

Trong Windows CMD, dùng:

```console
> echo %PATH%
```

Trong PowerShell, dùng:

```powershell
> echo $env:Path
```

Trên Linux và macOS, dùng:

```console
$ echo $PATH
```

Nếu mọi thứ đều đúng mà Rust vẫn không hoạt động, có nhiều nơi bạn có thể nhờ
giúp đỡ. Hãy tìm hiểu cách liên lạc với các Rustacean khác (một biệt danh ngộ
nghĩnh mà chúng tôi dùng để gọi chính mình) trên [trang cộng đồng][community].

### Cập nhật và gỡ cài đặt {#updating-and-uninstalling}

Khi Rust đã được cài qua `rustup`, việc cập nhật lên phiên bản mới phát hành rất
dễ dàng. Từ shell của bạn, hãy chạy script cập nhật sau:

```console
$ rustup update
```

Để gỡ cài đặt Rust và `rustup`, hãy chạy script gỡ cài đặt sau từ shell:

```console
$ rustup self uninstall
```

<!-- Old headings. Do not remove or links may break. -->
<a id="local-documentation"></a>

### Đọc tài liệu cục bộ {#reading-the-local-documentation}

Bản cài đặt Rust cũng bao gồm một bản sao tài liệu cục bộ để bạn có thể đọc
ngoại tuyến. Chạy `rustup doc` để mở tài liệu cục bộ trong trình duyệt.

Bất cứ khi nào một kiểu hoặc hàm được thư viện chuẩn cung cấp mà bạn không chắc
nó làm gì hay dùng thế nào, hãy dùng tài liệu giao diện lập trình ứng dụng
(API) để tìm hiểu!

<!-- Old headings. Do not remove or links may break. -->
<a id="text-editors-and-integrated-development-environments"></a>

### Dùng trình soạn thảo văn bản và IDE {#using-text-editors-and-ides}

Cuốn sách này không giả định bạn dùng công cụ nào để viết mã Rust. Gần như bất
kỳ trình soạn thảo văn bản nào cũng làm được việc! Tuy nhiên, nhiều trình soạn
thảo văn bản và môi trường phát triển tích hợp (IDE) có hỗ trợ sẵn cho Rust. Bạn
luôn có thể tìm thấy danh sách khá cập nhật của nhiều trình soạn thảo và IDE
trên [trang công cụ][tools] của website Rust.

### Làm việc ngoại tuyến với cuốn sách này {#working-offline-with-this-book}

Trong một số ví dụ, chúng ta sẽ dùng các package Rust ngoài thư viện chuẩn. Để
làm theo các ví dụ đó, bạn cần có kết nối internet hoặc đã tải trước các
dependency đó. Để tải trước các dependency, bạn có thể chạy các lệnh sau. (Chúng
ta sẽ giải thích chi tiết `cargo` là gì và mỗi lệnh này làm gì ở phần sau.)

<!-- When updating the version of `rand` used, also update the version of
`rand` used in these files so they all match:

* ch02-00-guessing-game-tutorial.md
* ch07-04-bringing-paths-into-scope-with-the-use-keyword.md
* ch14-03-cargo-workspaces.md
-->

```console
$ cargo new get-dependencies
$ cd get-dependencies
$ cargo add rand@0.10.1 trpl@0.2.0
```

Lệnh này sẽ lưu cache các bản tải về của những package này để bạn không cần tải
lại sau đó. Sau khi chạy lệnh này, bạn không cần giữ lại thư mục
`get-dependencies`. Nếu đã chạy lệnh này, bạn có thể dùng cờ `--offline` với mọi
lệnh `cargo` trong phần còn lại của cuốn sách để dùng các bản đã cache thay vì
cố dùng mạng.

[otherinstall]: https://forge.rust-lang.org/infra/other-installation-methods.html
[install]: https://www.rust-lang.org/tools/install
[msvc]: https://rust-lang.github.io/rustup/installation/windows-msvc.html
[community]: https://www.rust-lang.org/community
[tools]: https://www.rust-lang.org/tools
