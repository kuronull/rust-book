## Package và Crate {#packages-and-crates}

Những phần đầu tiên của hệ thống module mà chúng ta sẽ đề cập là package và crate.

_Crate_ là lượng mã nhỏ nhất mà trình biên dịch Rust xem xét tại một thời điểm. Ngay cả khi bạn chạy `rustc` thay vì `cargo` và truyền một file mã nguồn duy nhất (như chúng ta đã làm từ lâu ở mục [“Kiến thức cơ
bản về chương trình Rust”][basics]<!-- ignore --> trong Chương 1), trình biên dịch vẫn coi file đó là một crate. Crate có thể chứa module, và các module có thể được định nghĩa trong các file khác được biên dịch cùng
crate, như chúng ta sẽ thấy ở các mục tiếp theo.

Một crate có thể ở một trong hai dạng: binary crate hoặc library crate. _Binary crate_ là các chương trình bạn có thể biên dịch thành file thực thi để chạy, chẳng hạn một chương trình dòng lệnh hoặc một server. Mỗi
binary crate phải có một hàm tên `main` định nghĩa điều xảy ra khi file thực thi chạy. Tất cả các crate chúng ta đã tạo cho đến giờ đều là binary crate.

_Library crate_ không có hàm `main`, và chúng không biên dịch thành file thực thi. Thay vào đó, chúng định nghĩa chức năng nhằm chia sẻ với nhiều dự án. Ví dụ, crate `rand` mà chúng ta đã dùng ở [Chương
2][rand]<!-- ignore --> cung cấp chức năng sinh số ngẫu nhiên. Hầu hết thời gian khi các Rustacean nói “crate”, họ muốn nói library crate, và họ dùng “crate” thay thế cho khái niệm lập trình chung là “thư viện
(library)”.

_Crate root_ là một file mã nguồn mà trình biên dịch Rust bắt đầu từ đó và tạo thành module gốc của crate (chúng ta sẽ giải thích module sâu hơn ở [“Kiểm soát phạm vi và tính riêng tư bằng
Module”][modules]<!-- ignore -->).

_Package_ là một gói gồm một hoặc nhiều crate cung cấp một tập chức năng. Một package chứa một file _Cargo.toml_ mô tả cách build các crate đó. Cargo thực ra là một package chứa binary crate cho công cụ dòng lệnh
mà bạn đã dùng để build mã. Package Cargo cũng chứa một library crate mà binary crate phụ thuộc vào. Các dự án khác có thể phụ thuộc vào library crate của Cargo để dùng cùng logic mà công cụ dòng lệnh Cargo dùng.

Một package có thể chứa bao nhiêu binary crate tùy ý, nhưng tối đa chỉ một library crate. Một package phải chứa ít nhất một crate, dù là library hay binary crate.

Hãy đi qua điều xảy ra khi chúng ta tạo một package. Đầu tiên, chúng ta nhập lệnh `cargo new my-project`:

```console
$ cargo new my-project
     Created binary (application) `my-project` package
$ ls my-project
Cargo.toml
src
$ ls my-project/src
main.rs
```

Sau khi chạy `cargo new my-project`, chúng ta dùng `ls` để xem Cargo tạo ra những gì. Trong thư mục _my-project_, có một file _Cargo.toml_, cho chúng ta một package. Cũng có một thư mục _src_ chứa _main.rs_. Hãy mở
_Cargo.toml_ trong trình soạn thảo văn bản và lưu ý rằng không có đề cập nào đến _src/main.rs_. Cargo tuân theo một quy ước rằng _src/main.rs_ là crate root của một binary crate cùng tên với package. Tương tự,
Cargo biết rằng nếu thư mục package chứa _src/lib.rs_, package chứa một library crate cùng tên với package, và _src/lib.rs_ là crate root của nó. Cargo truyền các file crate root cho `rustc` để build thư viện hoặc
binary.

Ở đây, chúng ta có một package chỉ chứa _src/main.rs_, nghĩa là nó chỉ chứa một binary crate tên `my-project`. Nếu một package chứa _src/main.rs_ và _src/lib.rs_, nó có hai crate: một binary và một library, cả hai
đều cùng tên với package. Một package có thể có nhiều binary crate bằng cách đặt các file trong thư mục _src/bin_: mỗi file sẽ là một binary crate riêng.

[basics]: ch01-02-hello-world.html#rust-program-basics
[modules]: ch07-02-defining-modules-to-control-scope-and-privacy.html
[rand]: ch02-00-guessing-game-tutorial.html#generating-a-random-number
