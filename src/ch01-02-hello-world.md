## Hello, World! {#hello-world}

Giờ bạn đã cài đặt Rust, đã đến lúc viết chương trình Rust đầu tiên. Khi học một
ngôn ngữ mới, theo truyền thống ta sẽ viết một chương trình nhỏ in dòng chữ
`Hello, world!` ra màn hình, vì vậy chúng ta cũng sẽ làm như thế ở đây!

> Lưu ý: Cuốn sách này giả định bạn đã quen thuộc ở mức cơ bản với dòng lệnh.
> Rust không đặt ra yêu cầu cụ thể nào về cách bạn soạn thảo, công cụ bạn dùng
> hay nơi bạn đặt mã, vì vậy nếu bạn thích dùng IDE thay vì dòng lệnh, cứ thoải
> mái dùng IDE yêu thích của mình. Hiện nay nhiều IDE đã hỗ trợ Rust ở một mức
> độ nào đó; hãy xem tài liệu của IDE để biết chi tiết. Nhóm Rust đã tập trung
> vào việc cung cấp hỗ trợ IDE tuyệt vời thông qua `rust-analyzer`. Xem [Phụ lục
> D][devtools]<!-- ignore --> để biết thêm chi tiết.

<!-- Old headings. Do not remove or links may break. -->
<a id="creating-a-project-directory"></a>

### Thiết lập thư mục dự án {#project-directory-setup}

Bạn sẽ bắt đầu bằng việc tạo một thư mục để lưu mã Rust của mình. Đối với Rust,
mã của bạn nằm ở đâu không quan trọng, nhưng với các bài tập và dự án trong cuốn
sách này, chúng tôi gợi ý tạo một thư mục _projects_ trong thư mục home của bạn
và giữ tất cả các dự án ở đó.

Hãy mở terminal và nhập các lệnh sau để tạo thư mục _projects_ và một thư mục
cho dự án “Hello, world!” bên trong thư mục _projects_.

Với Linux, macOS và PowerShell trên Windows, hãy nhập:

```console
$ mkdir ~/projects
$ cd ~/projects
$ mkdir hello_world
$ cd hello_world
```

Với CMD trên Windows, hãy nhập:

```cmd
> mkdir "%USERPROFILE%\projects"
> cd /d "%USERPROFILE%\projects"
> mkdir hello_world
> cd hello_world
```

<!-- Old headings. Do not remove or links may break. -->
<a id="writing-and-running-a-rust-program"></a>

### Kiến thức cơ bản về chương trình Rust {#rust-program-basics}

Tiếp theo, hãy tạo một file mã nguồn mới và đặt tên là _main.rs_. File Rust luôn
kết thúc bằng phần mở rộng _.rs_. Nếu tên file có nhiều hơn một từ, quy ước là
dùng dấu gạch dưới để ngăn cách chúng. Ví dụ, hãy dùng _hello_world.rs_ thay vì
_helloworld.rs_.

Bây giờ hãy mở file _main.rs_ bạn vừa tạo và nhập đoạn mã trong Listing 1-1.

<Listing number="1-1" file-name="main.rs" caption="Một chương trình in ra `Hello, world!`">

```rust
fn main() {
    println!("Hello, world!");
}
```

</Listing>

Lưu file và quay lại cửa sổ terminal, ở thư mục _~/projects/hello_world_. Trên
Linux hoặc macOS, hãy nhập các lệnh sau để biên dịch và chạy file:

```console
$ rustc main.rs
$ ./main
Hello, world!
```

Trên Windows, hãy nhập lệnh `.\main` thay vì `./main`:

```powershell
> rustc main.rs
> .\main
Hello, world!
```

Bất kể hệ điều hành nào, chuỗi `Hello, world!` sẽ được in ra terminal. Nếu bạn
không thấy kết quả này, hãy xem lại phần
[“Khắc phục sự cố”][troubleshooting]<!-- ignore --> trong mục Cài đặt để biết
cách nhờ trợ giúp.

Nếu `Hello, world!` đã được in ra, xin chúc mừng! Bạn đã chính thức viết một
chương trình Rust. Điều đó khiến bạn trở thành một lập trình viên Rust—chào
mừng bạn!

<!-- Old headings. Do not remove or links may break. -->

<a id="anatomy-of-a-rust-program"></a>

### Cấu trúc của một chương trình Rust {#the-anatomy-of-a-rust-program}

Hãy xem xét chi tiết chương trình “Hello, world!” này. Đây là mảnh ghép đầu
tiên:

```rust
fn main() {

}
```

Những dòng này định nghĩa một hàm có tên `main`. Hàm `main` rất đặc biệt: nó
luôn là đoạn mã đầu tiên chạy trong mọi chương trình Rust thực thi được. Ở đây,
dòng đầu tiên khai báo một hàm tên `main`, không có tham số và không trả về gì
cả. Nếu có tham số, chúng sẽ nằm bên trong cặp dấu ngoặc đơn (`()`).

Thân hàm được bao trong `{}`. Rust yêu cầu có dấu ngoặc nhọn bao quanh mọi thân
hàm. Phong cách tốt là đặt dấu ngoặc nhọn mở trên cùng dòng với phần khai báo
hàm, cách nhau một dấu cách.

> Lưu ý: Nếu bạn muốn bám theo một phong cách chuẩn trên các dự án Rust, bạn có
> thể dùng công cụ định dạng tự động tên `rustfmt` để định dạng mã theo một
> phong cách cụ thể (xem thêm về `rustfmt` trong
> [Phụ lục D][devtools]<!-- ignore -->). Nhóm Rust đã đưa công cụ này vào bản
> phân phối Rust chuẩn, giống như `rustc`, nên nó hẳn đã được cài sẵn trên máy
> của bạn!

Thân của hàm `main` chứa đoạn mã sau:

```rust
println!("Hello, world!");
```

Dòng này làm toàn bộ công việc trong chương trình nhỏ này: nó in văn bản ra màn
hình. Có ba chi tiết quan trọng cần lưu ý ở đây.

Thứ nhất, `println!` gọi một macro của Rust. Nếu nó gọi một hàm, nó sẽ được viết
là `println` (không có `!`). Macro của Rust là một cách viết mã sinh ra mã để mở
rộng cú pháp Rust, và chúng ta sẽ bàn chi tiết hơn về chúng ở [Chương
20][ch20-macros]<!-- ignore -->. Hiện giờ, bạn chỉ cần biết rằng dấu `!` nghĩa
là bạn đang gọi một macro thay vì một hàm thông thường, và macro không phải lúc
nào cũng tuân theo các quy tắc giống như hàm.

Thứ hai, bạn thấy chuỗi `"Hello, world!"`. Chúng ta truyền chuỗi này làm đối số
cho `println!`, và chuỗi được in ra màn hình.

Thứ ba, chúng ta kết thúc dòng bằng dấu chấm phẩy (`;`), cho biết biểu thức này
đã xong và biểu thức tiếp theo sẵn sàng bắt đầu. Hầu hết các dòng mã Rust kết
thúc bằng dấu chấm phẩy.

<!-- Old headings. Do not remove or links may break. -->
<a id="compiling-and-running-are-separate-steps"></a>

### Biên dịch và thực thi {#compilation-and-execution}

Bạn vừa chạy một chương trình mới tạo, vậy hãy xem xét từng bước trong quá
trình đó.

Trước khi chạy một chương trình Rust, bạn phải biên dịch nó bằng trình biên dịch
Rust, bằng cách nhập lệnh `rustc` và truyền cho nó tên file mã nguồn, như sau:

```console
$ rustc main.rs
```

Nếu bạn có nền tảng C hoặc C++, bạn sẽ nhận thấy điều này tương tự `gcc` hoặc
`clang`. Sau khi biên dịch thành công, Rust xuất ra một file nhị phân thực thi.

Trên Linux, macOS và PowerShell trên Windows, bạn có thể thấy file thực thi bằng
cách nhập lệnh `ls` trong shell:

```console
$ ls
main  main.rs
```

Trên Linux và macOS, bạn sẽ thấy hai file. Với PowerShell trên Windows, bạn sẽ
thấy cùng ba file như khi dùng CMD. Với CMD trên Windows, bạn sẽ nhập như sau:

```cmd
> dir /B %= the /B option says to only show the file names =%
main.exe
main.pdb
main.rs
```

Kết quả này cho thấy file mã nguồn có phần mở rộng _.rs_, file thực thi (_main.exe_
trên Windows, nhưng _main_ trên mọi nền tảng khác), và, khi dùng Windows, một
file chứa thông tin gỡ lỗi với phần mở rộng _.pdb_. Từ đây, bạn chạy file _main_
hoặc _main.exe_, như sau:

```console
$ ./main # or .\main on Windows
```

Nếu _main.rs_ của bạn là chương trình “Hello, world!”, dòng này sẽ in `Hello,
world!` ra terminal.

Nếu bạn quen hơn với một ngôn ngữ động như Ruby, Python hoặc JavaScript, bạn có
thể chưa quen với việc biên dịch và chạy chương trình là hai bước riêng biệt.
Rust là một ngôn ngữ _biên dịch trước (ahead-of-time compiled)_, nghĩa là bạn có
thể biên dịch một chương trình và đưa file thực thi cho người khác, và họ có thể
chạy nó mà không cần cài Rust. Nếu bạn đưa cho ai đó một file _.rb_, _.py_ hoặc
_.js_, họ cần cài đặt một bản triển khai Ruby, Python hoặc JavaScript tương ứng.
Nhưng với các ngôn ngữ đó, bạn chỉ cần một lệnh để biên dịch và chạy chương
trình. Mọi thứ trong thiết kế ngôn ngữ đều là sự đánh đổi.

Chỉ biên dịch bằng `rustc` là đủ cho các chương trình đơn giản, nhưng khi dự án
lớn dần, bạn sẽ muốn quản lý tất cả các tùy chọn và dễ dàng chia sẻ mã của mình.
Tiếp theo, chúng tôi sẽ giới thiệu công cụ Cargo, giúp bạn viết các chương trình
Rust thực tế.

[troubleshooting]: ch01-01-installation.html#troubleshooting
[devtools]: appendix-04-useful-development-tools.html
[ch20-macros]: ch20-05-macros.html
