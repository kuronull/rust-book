# Lập trình trò chơi đoán số {#programming-a-guessing-game}

Hãy cùng nhảy vào Rust bằng cách thực hiện một dự án thực hành! Chương này giới
thiệu với bạn một vài khái niệm phổ biến của Rust bằng cách cho bạn thấy cách
dùng chúng trong một chương trình thực tế. Bạn sẽ học về `let`, `match`, phương
thức, hàm liên kết (associated function), crate bên ngoài, và nhiều thứ khác!
Trong các chương tiếp theo, chúng ta sẽ khám phá các ý tưởng này chi tiết hơn.
Trong chương này, bạn chỉ cần thực hành những điều cơ bản.

Chúng ta sẽ cài đặt một bài toán lập trình cổ điển dành cho người mới bắt đầu:
trò chơi đoán số. Cách hoạt động như sau: Chương trình sẽ sinh một số nguyên
ngẫu nhiên từ 1 đến 100. Sau đó nó sẽ yêu cầu người chơi nhập một số dự đoán.
Sau khi nhập dự đoán, chương trình sẽ cho biết dự đoán đó quá thấp hay quá cao.
Nếu dự đoán đúng, trò chơi sẽ in ra lời chúc mừng và thoát.

## Thiết lập một dự án mới {#setting-up-a-new-project}

Để thiết lập một dự án mới, hãy vào thư mục _projects_ mà bạn đã tạo ở Chương 1
và tạo dự án mới bằng Cargo, như sau:

```console
$ cargo new guessing_game
$ cd guessing_game
```

Lệnh đầu tiên, `cargo new`, nhận tên dự án (`guessing_game`) làm đối số đầu
tiên. Lệnh thứ hai chuyển vào thư mục của dự án mới.

Hãy xem file _Cargo.toml_ được tạo ra:

<!-- manual-regeneration
cd listings/ch02-guessing-game-tutorial
rm -rf no-listing-01-cargo-new
cargo new no-listing-01-cargo-new --name guessing_game
cd no-listing-01-cargo-new
cargo run > output.txt 2>&1
cd ../../..
-->

<span class="filename">Tên file: Cargo.toml</span>

```toml
{{#include ../listings/ch02-guessing-game-tutorial/no-listing-01-cargo-new/Cargo.toml}}
```

Như bạn đã thấy ở Chương 1, `cargo new` tạo ra một chương trình “Hello, world!”
cho bạn. Hãy xem file _src/main.rs_:

<span class="filename">Tên file: src/main.rs</span>

```rust
{{#rustdoc_include ../listings/ch02-guessing-game-tutorial/no-listing-01-cargo-new/src/main.rs}}
```

Bây giờ hãy biên dịch chương trình “Hello, world!” này và chạy nó trong cùng một
bước bằng lệnh `cargo run`:

```console
{{#include ../listings/ch02-guessing-game-tutorial/no-listing-01-cargo-new/output.txt}}
```

Lệnh `run` rất tiện khi bạn cần lặp nhanh trên một dự án, như chúng ta sẽ làm
trong trò chơi này, kiểm thử nhanh từng lần lặp trước khi chuyển sang lần tiếp
theo.

Hãy mở lại file _src/main.rs_. Bạn sẽ viết toàn bộ mã trong file này.

## Xử lý một dự đoán {#processing-a-guess}

Phần đầu tiên của chương trình trò chơi đoán số sẽ yêu cầu đầu vào từ người
dùng, xử lý đầu vào đó, và kiểm tra xem đầu vào có đúng dạng mong đợi không. Để
bắt đầu, chúng ta sẽ cho phép người chơi nhập một dự đoán. Hãy nhập đoạn mã
trong Listing 2-1 vào _src/main.rs_.

<Listing number="2-1" file-name="src/main.rs" caption="Mã nhận một dự đoán từ người dùng và in nó ra">

```rust,ignore
{{#rustdoc_include ../listings/ch02-guessing-game-tutorial/listing-02-01/src/main.rs:all}}
```

</Listing>

Đoạn mã này chứa rất nhiều thông tin, vì vậy chúng ta hãy đi qua từng dòng. Để
nhận đầu vào từ người dùng rồi in kết quả ra, chúng ta cần đưa thư viện nhập/xuất
`io` vào phạm vi. Thư viện `io` nằm trong thư viện chuẩn, được gọi là `std`:

```rust,ignore
{{#rustdoc_include ../listings/ch02-guessing-game-tutorial/listing-02-01/src/main.rs:io}}
```

Theo mặc định, Rust có một tập các mục được định nghĩa trong thư viện chuẩn mà
nó đưa vào phạm vi của mọi chương trình. Tập này được gọi là _prelude_, và bạn
có thể xem mọi thứ trong đó [trong tài liệu thư viện chuẩn][prelude].

Nếu một kiểu bạn muốn dùng không nằm trong prelude, bạn phải đưa kiểu đó vào
phạm vi một cách tường minh bằng câu lệnh `use`. Dùng thư viện `std::io` cung
cấp cho bạn một số tính năng hữu ích, bao gồm khả năng nhận đầu vào từ người
dùng.

Như bạn đã thấy ở Chương 1, hàm `main` là điểm vào của chương trình:

```rust,ignore
{{#rustdoc_include ../listings/ch02-guessing-game-tutorial/listing-02-01/src/main.rs:main}}
```

Cú pháp `fn` khai báo một hàm mới; cặp ngoặc đơn `()` cho biết không có tham số;
và dấu ngoặc nhọn `{` mở đầu thân hàm.

Cũng như bạn đã học ở Chương 1, `println!` là một macro in một chuỗi ra màn
hình:

```rust,ignore
{{#rustdoc_include ../listings/ch02-guessing-game-tutorial/listing-02-01/src/main.rs:print}}
```

Đoạn mã này in ra một lời nhắc nêu rõ trò chơi là gì và yêu cầu người dùng nhập
dữ liệu.

### Lưu giá trị bằng biến {#storing-values-with-variables}

Tiếp theo, chúng ta sẽ tạo một _biến_ để lưu đầu vào của người dùng, như sau:

```rust,ignore
{{#rustdoc_include ../listings/ch02-guessing-game-tutorial/listing-02-01/src/main.rs:string}}
```

Giờ chương trình bắt đầu thú vị rồi! Có rất nhiều thứ đang diễn ra trong dòng
nhỏ này. Chúng ta dùng câu lệnh `let` để tạo biến. Đây là một ví dụ khác:

```rust,ignore
let apples = 5;
```

Dòng này tạo một biến mới tên `apples` và gắn nó với giá trị `5`. Trong Rust,
biến mặc định là bất biến (immutable), nghĩa là khi đã gán giá trị cho biến thì
giá trị đó sẽ không thay đổi. Chúng ta sẽ thảo luận chi tiết khái niệm này trong
mục [“Biến và tính khả biến”][variables-and-mutability]<!-- ignore --> ở Chương
3. Để làm một biến khả biến (mutable), chúng ta thêm `mut` trước tên biến:

```rust,ignore
let apples = 5; // immutable
let mut bananas = 5; // mutable
```

> Lưu ý: Cú pháp `//` bắt đầu một chú thích kéo dài đến hết dòng. Rust bỏ qua
> mọi thứ trong chú thích. Chúng ta sẽ thảo luận chi tiết hơn về chú thích ở
> [Chương 3][comments]<!-- ignore -->.

Quay lại chương trình trò chơi đoán số, giờ bạn đã biết `let mut guess` sẽ đưa
vào một biến khả biến tên `guess`. Dấu bằng (`=`) cho Rust biết chúng ta muốn gắn
một thứ gì đó vào biến ngay bây giờ. Bên phải dấu bằng là giá trị mà `guess` được
gắn vào, đó là kết quả của việc gọi `String::new`, một hàm trả về một thể hiện
mới của `String`. [`String`][string]<!-- ignore --> là kiểu chuỗi do thư viện
chuẩn cung cấp, là một đoạn văn bản mã hóa UTF-8 có thể mở rộng.

Cú pháp `::` trong dòng `::new` cho biết `new` là một hàm liên kết (associated
function) của kiểu `String`. _Hàm liên kết_ là một hàm được cài đặt trên một
kiểu, trong trường hợp này là `String`. Hàm `new` này tạo ra một chuỗi rỗng mới.
Bạn sẽ thấy hàm `new` trên nhiều kiểu vì đây là cái tên phổ biến cho hàm tạo ra
một giá trị mới thuộc loại nào đó.

Tóm lại, dòng `let mut guess = String::new();` đã tạo một biến khả biến hiện
đang được gắn với một thể hiện `String` mới và rỗng. Phù!

### Nhận đầu vào từ người dùng {#receiving-user-input}

Hãy nhớ rằng chúng ta đã đưa chức năng nhập/xuất từ thư viện chuẩn vào bằng
`use std::io;` ở dòng đầu tiên của chương trình. Bây giờ chúng ta sẽ gọi hàm
`stdin` từ module `io`, cho phép chúng ta xử lý đầu vào của người dùng:

```rust,ignore
{{#rustdoc_include ../listings/ch02-guessing-game-tutorial/listing-02-01/src/main.rs:read}}
```

Nếu chúng ta không import module `io` bằng `use std::io;` ở đầu chương trình,
chúng ta vẫn có thể dùng hàm này bằng cách viết lời gọi hàm là `std::io::stdin`.
Hàm `stdin` trả về một thể hiện của [`std::io::Stdin`][iostdin]<!-- ignore -->,
là một kiểu đại diện cho handle tới standard input của terminal.

Tiếp theo, dòng `.read_line(&mut guess)` gọi phương thức
[`read_line`][read_line]<!-- ignore --> trên handle standard input để nhận đầu
vào từ người dùng. Chúng ta cũng truyền `&mut guess` làm đối số cho `read_line`
để cho nó biết lưu đầu vào của người dùng vào chuỗi nào. Toàn bộ công việc của
`read_line` là lấy bất cứ thứ gì người dùng gõ vào standard input và nối nó vào
một chuỗi (mà không ghi đè nội dung của chuỗi), nên chúng ta truyền chuỗi đó làm
đối số. Đối số chuỗi cần khả biến để phương thức có thể thay đổi nội dung của
chuỗi.

Dấu `&` cho biết đối số này là một _tham chiếu_ (reference), mang lại cho bạn
cách để nhiều phần của mã truy cập cùng một mẩu dữ liệu mà không cần sao chép dữ
liệu đó vào bộ nhớ nhiều lần. Tham chiếu là một tính năng phức tạp, và một trong
những ưu điểm lớn của Rust là việc dùng tham chiếu an toàn và dễ dàng. Bạn không
cần biết nhiều chi tiết đó để hoàn thành chương trình này. Hiện giờ, tất cả
những gì bạn cần biết là, giống như biến, tham chiếu mặc định là bất biến. Do
đó, bạn cần viết `&mut guess` thay vì `&guess` để làm nó khả biến. (Chương 4 sẽ
giải thích tham chiếu kỹ hơn.)

<!-- Old headings. Do not remove or links may break. -->

<a id="handling-potential-failure-with-the-result-type"></a>

### Xử lý lỗi tiềm ẩn với `Result` {#handling-potential-failure-with-result}

Chúng ta vẫn đang làm việc với dòng mã này. Giờ chúng ta đang bàn đến dòng văn
bản thứ ba, nhưng hãy lưu ý rằng nó vẫn là một phần của một dòng mã logic duy
nhất. Phần tiếp theo là phương thức này:

```rust,ignore
{{#rustdoc_include ../listings/ch02-guessing-game-tutorial/listing-02-01/src/main.rs:expect}}
```

Chúng ta có thể đã viết đoạn mã này như sau:

```rust,ignore
io::stdin().read_line(&mut guess).expect("Failed to read line");
```

Tuy nhiên, một dòng dài khó đọc, nên tốt nhất là chia nhỏ nó. Thường nên xuống
dòng và thêm khoảng trắng để chia nhỏ các dòng dài khi bạn gọi một phương thức
bằng cú pháp `.method_name()`. Bây giờ hãy bàn xem dòng này làm gì.

Như đã đề cập trước đó, `read_line` đặt bất cứ thứ gì người dùng nhập vào chuỗi
mà chúng ta truyền cho nó, nhưng nó cũng trả về một giá trị `Result`.
[`Result`][result]<!-- ignore --> là một [_enumeration_][enums]<!-- ignore -->,
thường gọi là _enum_, là một kiểu có thể ở một trong nhiều trạng thái khả dĩ.
Chúng ta gọi mỗi trạng thái khả dĩ là một _variant_.

[Chương 6][enums]<!-- ignore --> sẽ đề cập chi tiết hơn về enum. Mục đích của
các kiểu `Result` này là mã hóa thông tin xử lý lỗi.

Các variant của `Result` là `Ok` và `Err`. Variant `Ok` cho biết thao tác thành
công, và nó chứa giá trị được tạo ra thành công. Variant `Err` nghĩa là thao tác
thất bại, và nó chứa thông tin về việc thao tác thất bại như thế nào hoặc vì sao.

Các giá trị kiểu `Result`, như giá trị của bất kỳ kiểu nào, có các phương thức
được định nghĩa trên chúng. Một thể hiện của `Result` có [phương thức
`expect`][expect]<!-- ignore --> mà bạn có thể gọi. Nếu thể hiện `Result` này là
giá trị `Err`, `expect` sẽ khiến chương trình bị crash và hiển thị thông điệp mà
bạn truyền làm đối số cho `expect`. Nếu phương thức `read_line` trả về `Err`, rất
có thể đó là kết quả của một lỗi từ hệ điều hành bên dưới. Nếu thể hiện `Result`
này là giá trị `Ok`, `expect` sẽ lấy giá trị trả về mà `Ok` đang giữ và chỉ trả
lại giá trị đó cho bạn để bạn có thể dùng. Trong trường hợp này, giá trị đó là số
byte trong đầu vào của người dùng.

Nếu bạn không gọi `expect`, chương trình vẫn biên dịch được, nhưng bạn sẽ nhận
một cảnh báo:

```console
{{#include ../listings/ch02-guessing-game-tutorial/no-listing-02-without-expect/output.txt}}
```

Rust cảnh báo rằng bạn chưa dùng giá trị `Result` do `read_line` trả về, cho thấy
chương trình chưa xử lý một lỗi có thể xảy ra.

Cách đúng để dập cảnh báo là thực sự viết mã xử lý lỗi, nhưng trong trường hợp
của chúng ta, chúng ta chỉ muốn làm chương trình này crash khi có vấn đề xảy ra,
nên có thể dùng `expect`. Bạn sẽ học về cách phục hồi sau lỗi ở [Chương
9][recover]<!-- ignore -->.

### In giá trị bằng placeholder của `println!` {#printing-values-with-println-placeholders}

Ngoài dấu ngoặc nhọn đóng, chỉ còn một dòng nữa cần bàn trong đoạn mã cho đến
giờ:

```rust,ignore
{{#rustdoc_include ../listings/ch02-guessing-game-tutorial/listing-02-01/src/main.rs:print_guess}}
```

Dòng này in chuỗi hiện chứa đầu vào của người dùng. Cặp ngoặc nhọn `{}` là một
placeholder: hãy hình dung `{}` như những chiếc càng cua nhỏ giữ một giá trị tại
chỗ. Khi in giá trị của một biến, tên biến có thể đặt bên trong ngoặc nhọn. Khi
in kết quả của việc tính một biểu thức, hãy đặt các cặp ngoặc nhọn rỗng trong
chuỗi định dạng, rồi theo sau chuỗi định dạng là một danh sách các biểu thức
phân tách bằng dấu phẩy để in vào từng placeholder ngoặc nhọn rỗng theo cùng thứ
tự. In một biến và kết quả của một biểu thức trong một lần gọi `println!` sẽ như
thế này:

```rust
let x = 5;
let y = 10;

println!("x = {x} and y + 2 = {}", y + 2);
```

Đoạn mã này sẽ in `x = 5 and y + 2 = 12`.

### Kiểm thử phần đầu tiên {#testing-the-first-part}

Hãy kiểm thử phần đầu tiên của trò chơi đoán số. Chạy nó bằng `cargo run`:

<!-- manual-regeneration
cd listings/ch02-guessing-game-tutorial/listing-02-01/
cargo clean
cargo run
input 6 -->

```console
$ cargo run
   Compiling guessing_game v0.1.0 (file:///projects/guessing_game)
    Finished `dev` profile [unoptimized + debuginfo] target(s) in 6.44s
     Running `target/debug/guessing_game`
Guess the number!
Please input your guess.
6
You guessed: 6
```

Đến đây, phần đầu tiên của trò chơi đã xong: chúng ta nhận đầu vào từ bàn phím
rồi in nó ra.

## Sinh một số bí mật {#generating-a-secret-number}

Tiếp theo, chúng ta cần sinh một số bí mật để người dùng cố đoán. Số bí mật nên
khác nhau mỗi lần để trò chơi vui khi chơi nhiều hơn một lần. Chúng ta sẽ dùng
một số ngẫu nhiên từ 1 đến 100 để trò chơi không quá khó. Rust hiện chưa có chức
năng sinh số ngẫu nhiên trong thư viện chuẩn. Tuy nhiên, nhóm Rust cung cấp một
[crate `rand`][randcrate] có chức năng đó.

<!-- Old headings. Do not remove or links may break. -->
<a id="using-a-crate-to-get-more-functionality"></a>

### Tăng thêm chức năng bằng một crate {#increasing-functionality-with-a-crate}

Hãy nhớ rằng crate là một tập hợp các file mã nguồn Rust. Dự án chúng ta đang
xây dựng là một _binary crate_, tức là một file thực thi. Crate `rand` là một
_library crate_, chứa mã được dự định dùng trong các chương trình khác và không
thể tự thực thi.

Việc Cargo điều phối các crate bên ngoài là nơi Cargo thực sự tỏa sáng. Trước khi
có thể viết mã dùng `rand`, chúng ta cần sửa file _Cargo.toml_ để đưa crate
`rand` vào làm dependency. Hãy mở file đó ngay bây giờ và thêm dòng sau vào cuối,
bên dưới tiêu đề section `[dependencies]` mà Cargo đã tạo cho bạn. Hãy chắc chắn
chỉ định `rand` đúng như chúng tôi viết ở đây, với số phiên bản này, nếu không
các ví dụ mã trong hướng dẫn này có thể không chạy được:

<!-- When updating the version of `rand` used, also update the version of
`rand` used in these files so they all match:

* ch01-01-installation.md
* ch07-04-bringing-paths-into-scope-with-the-use-keyword.md
* ch14-03-cargo-workspaces.md
-->

<span class="filename">Tên file: Cargo.toml</span>

```toml
{{#include ../listings/ch02-guessing-game-tutorial/listing-02-02/Cargo.toml:8:}}
```

Trong file _Cargo.toml_, mọi thứ theo sau một tiêu đề đều thuộc section đó, kéo
dài cho đến khi một section khác bắt đầu. Trong `[dependencies]`, bạn cho Cargo
biết dự án của bạn phụ thuộc vào những crate bên ngoài nào và bạn cần phiên bản
nào của các crate đó. Trong trường hợp này, chúng ta chỉ định crate `rand` với
bộ chỉ định phiên bản ngữ nghĩa `0.10.1`. Cargo hiểu [Semantic
Versioning][semver]<!-- ignore --> (đôi khi gọi là _SemVer_), là một chuẩn để
viết số phiên bản. Bộ chỉ định `0.10.1` thực ra là cách viết tắt của `^0.10.1`,
nghĩa là bất kỳ phiên bản nào từ 0.10.1 trở lên nhưng dưới 0.11.0.

Cargo coi các phiên bản này có API công khai tương thích với phiên bản 0.10.1, và
đặc tả này đảm bảo bạn sẽ nhận được bản vá mới nhất mà vẫn biên dịch được với mã
trong chương này. Bất kỳ phiên bản 0.11.0 trở lên nào đều không được đảm bảo có
cùng API với những gì các ví dụ sau đây dùng.

Bây giờ, không thay đổi bất kỳ mã nào, hãy build dự án, như trong Listing 2-2.

<!-- manual-regeneration
cd listings/ch02-guessing-game-tutorial/listing-02-02/
rm Cargo.lock
cargo clean
cargo build -->

<Listing number="2-2" caption="Kết quả khi chạy `cargo build` sau khi thêm crate `rand` làm dependency">

```console
$ cargo build
    Updating crates.io index
     Locking 8 packages to latest Rust 1.96.0 compatible versions
  Downloaded rand_core v0.10.1
  Downloaded chacha20 v0.10.1
  Downloaded rand v0.10.1
  Downloaded 3 crates (162.9KiB) in 0.59s
   Compiling libc v0.2.186
   Compiling rand_core v0.10.1
   Compiling getrandom v0.4.3
   Compiling cfg-if v1.0.4
   Compiling chacha20 v0.10.1
   Compiling rand v0.10.1
   Compiling guessing_game v0.1.0 (file:///projects/guessing_game)
    Finished `dev` profile [unoptimized + debuginfo] target(s) in 2.03s
```

</Listing>

Bạn có thể thấy các số phiên bản khác (nhưng tất cả đều tương thích với mã, nhờ
SemVer!) và các dòng khác (tùy theo hệ điều hành), và các dòng có thể theo thứ tự
khác.

Khi chúng ta đưa vào một dependency bên ngoài, Cargo lấy các phiên bản mới nhất
của mọi thứ mà dependency đó cần từ _registry_, là bản sao dữ liệu từ
[Crates.io][cratesio]. Crates.io là nơi mọi người trong hệ sinh thái Rust đăng
các dự án Rust mã nguồn mở của họ để người khác dùng.

Sau khi cập nhật registry, Cargo kiểm tra section `[dependencies]` và tải về bất
kỳ crate nào được liệt kê mà chưa được tải. Trong trường hợp này, dù chúng ta chỉ
liệt kê `rand` làm dependency, Cargo cũng lấy thêm các crate khác mà `rand` phụ
thuộc để hoạt động. Sau khi tải các crate, Rust biên dịch chúng rồi biên dịch dự
án với các dependency có sẵn.

Nếu bạn chạy lại `cargo build` ngay lập tức mà không thay đổi gì, bạn sẽ không
nhận được kết quả nào ngoài dòng `Finished`. Cargo biết nó đã tải và biên dịch
các dependency, và bạn chưa thay đổi gì về chúng trong file _Cargo.toml_. Cargo
cũng biết bạn chưa thay đổi gì về mã của mình, nên nó cũng không biên dịch lại
phần đó. Không có gì để làm, nó chỉ đơn giản thoát.

Nếu bạn mở file _src/main.rs_, thực hiện một thay đổi nhỏ, rồi lưu và build lại,
bạn sẽ chỉ thấy hai dòng kết quả:

<!-- manual-regeneration
cd listings/ch02-guessing-game-tutorial/listing-02-02/
touch src/main.rs
cargo build -->

```console
$ cargo build
   Compiling guessing_game v0.1.0 (file:///projects/guessing_game)
    Finished `dev` profile [unoptimized + debuginfo] target(s) in 0.13s
```

Những dòng này cho thấy Cargo chỉ cập nhật bản build với thay đổi nhỏ của bạn
trong file _src/main.rs_. Các dependency của bạn không thay đổi, nên Cargo biết
nó có thể tái sử dụng những gì đã tải và biên dịch cho chúng.

<!-- Old headings. Do not remove or links may break. -->
<a id="ensuring-reproducible-builds-with-the-cargo-lock-file"></a>

#### Đảm bảo các bản build có thể tái tạo {#ensuring-reproducible-builds}

Cargo có một cơ chế đảm bảo bạn có thể build lại cùng một artifact mỗi lần bạn
hoặc bất kỳ ai build mã của bạn: Cargo sẽ chỉ dùng các phiên bản của dependency
mà bạn đã chỉ định cho đến khi bạn ra hiệu khác. Ví dụ, giả sử tuần sau phiên bản
0.10.2 của crate `rand` ra mắt, và phiên bản đó chứa một bản sửa lỗi quan trọng,
nhưng cũng chứa một regression sẽ làm hỏng mã của bạn. Để xử lý việc này, Rust
tạo file _Cargo.lock_ vào lần đầu bạn chạy `cargo build`, nên giờ chúng ta có file
này trong thư mục _guessing_game_.

Khi bạn build một dự án lần đầu tiên, Cargo xác định tất cả các phiên bản của
dependency phù hợp với tiêu chí rồi ghi chúng vào file _Cargo.lock_. Khi bạn
build dự án trong tương lai, Cargo sẽ thấy file _Cargo.lock_ tồn tại và sẽ dùng
các phiên bản được chỉ định ở đó thay vì làm lại toàn bộ công việc xác định phiên
bản. Điều này cho bạn một bản build có thể tái tạo một cách tự động. Nói cách
khác, dự án của bạn sẽ giữ ở 0.10.1 cho đến khi bạn nâng cấp một cách tường minh,
nhờ file _Cargo.lock_. Vì file _Cargo.lock_ quan trọng cho các bản build có thể
tái tạo, nó thường được commit vào quản lý mã nguồn cùng với phần còn lại của mã
trong dự án.

#### Cập nhật một crate để có phiên bản mới {#updating-a-crate-to-get-a-new-version}

Khi bạn _muốn_ cập nhật một crate, Cargo cung cấp lệnh `update`, lệnh này sẽ bỏ
qua file _Cargo.lock_ và xác định tất cả phiên bản mới nhất phù hợp với đặc tả
của bạn trong _Cargo.toml_. Cargo sau đó sẽ ghi các phiên bản đó vào file
_Cargo.lock_. Ngược lại, theo mặc định, Cargo sẽ chỉ tìm các phiên bản lớn hơn
0.10.1 và nhỏ hơn 0.11.0. Nếu crate `rand` đã phát hành hai phiên bản mới 0.10.2
và 0.999.0, bạn sẽ thấy như sau nếu chạy `cargo update`:

<!-- manual-regeneration
cd listings/ch02-guessing-game-tutorial/listing-02-02/
cargo update
assuming there is a new version of rand; otherwise use another update
as a guide to creating the hypothetical output shown here -->

```console
$ cargo update
    Updating crates.io index
     Locking 1 package to latest Rust 1.96.0 compatible version
    Updating rand v0.10.1 -> v0.10.2 (available: v0.999.0)
```

Cargo bỏ qua bản phát hành 0.999.0. Đến lúc này, bạn cũng sẽ nhận thấy một thay
đổi trong file _Cargo.lock_ ghi nhận rằng phiên bản crate `rand` bạn đang dùng
giờ là 0.10.2. Để dùng `rand` phiên bản 0.999.0 hoặc bất kỳ phiên bản nào trong
dòng 0.999._x_, bạn sẽ phải sửa file _Cargo.toml_ để trông như sau (đừng thực sự
thực hiện thay đổi này vì các ví dụ sau đây giả định bạn đang dùng `rand` 0.10):

```toml
[dependencies]
rand = "0.999.0"
```

Lần tới khi bạn chạy `cargo build`, Cargo sẽ cập nhật registry các crate có sẵn
và đánh giá lại yêu cầu `rand` của bạn theo phiên bản mới mà bạn đã chỉ định.

Còn rất nhiều điều để nói về [Cargo][doccargo]<!-- ignore --> và [hệ sinh thái
của nó][doccratesio]<!-- ignore -->, chúng ta sẽ thảo luận ở Chương 14, nhưng
hiện giờ, đó là tất cả những gì bạn cần biết. Cargo giúp việc tái sử dụng thư
viện rất dễ dàng, nên các Rustacean có thể viết những dự án nhỏ hơn được lắp ráp
từ nhiều package.

### Sinh một số ngẫu nhiên {#generating-a-random-number}

Hãy bắt đầu dùng `rand` để sinh một số cần đoán. Bước tiếp theo là cập nhật
_src/main.rs_, như trong Listing 2-3.

<Listing number="2-3" file-name="src/main.rs" caption="Thêm mã để sinh một số ngẫu nhiên">

```rust,ignore
{{#rustdoc_include ../listings/ch02-guessing-game-tutorial/listing-02-03/src/main.rs:all}}
```

</Listing>

Đầu tiên, chúng ta thêm dòng `use rand::prelude::*;`. Module `prelude` chứa những
phần được dùng phổ biến nhất của crate `rand`, và `use` làm cho các mục đó có sẵn
trong phạm vi của chương trình chúng ta.

Tiếp theo, chúng ta thêm hai dòng ở giữa. Ở dòng đầu tiên, chúng ta gọi hàm
`rand::rng`, hàm này cho chúng ta bộ sinh số ngẫu nhiên cụ thể mà chúng ta sẽ
dùng: một bộ sinh cục bộ với luồng thực thi hiện tại và được hệ điều hành gieo
hạt (seed). Sau đó, chúng ta gọi phương thức `random_range` trên bộ sinh số ngẫu
nhiên. Phương thức này được định nghĩa bởi trait `RngExt`, là một phần của module
`rand::prelude` mà chúng ta đã đưa vào phạm vi bằng câu lệnh `use
rand::prelude::*;`. Phương thức `random_range` nhận một biểu thức khoảng (range)
làm đối số và sinh một số ngẫu nhiên trong khoảng đó. Loại biểu thức khoảng mà
chúng ta dùng ở đây có dạng `start..=end` và bao gồm cả cận dưới lẫn cận trên,
nên chúng ta cần chỉ định `1..=100` để yêu cầu một số từ 1 đến 100.

> Lưu ý: Bạn sẽ không tự dưng biết cần đưa gì vào phạm vi và gọi phương thức
> hay hàm nào từ một crate, nên mỗi crate có tài liệu kèm hướng dẫn sử dụng. Một
> tính năng gọn gàng khác của Cargo là chạy lệnh `cargo doc --open` sẽ build tài
> liệu do tất cả dependency của bạn cung cấp ở máy cục bộ và mở nó trong trình
> duyệt. Chẳng hạn, nếu bạn quan tâm đến các chức năng khác trong crate `rand`,
> hãy chạy `cargo doc --open` và nhấp vào `rand` ở thanh bên trái.

Dòng mới thứ hai in ra số bí mật. Điều này hữu ích trong lúc chúng ta phát triển
chương trình để có thể kiểm thử, nhưng chúng ta sẽ xóa nó khỏi phiên bản cuối
cùng. Sẽ chẳng còn là trò chơi nếu chương trình in ra đáp án ngay khi nó bắt
đầu!

Hãy thử chạy chương trình vài lần:

<!-- manual-regeneration
cd listings/ch02-guessing-game-tutorial/listing-02-03/
cargo run
4
cargo run
5
-->

```console
$ cargo run
   Compiling guessing_game v0.1.0 (file:///projects/guessing_game)
    Finished `dev` profile [unoptimized + debuginfo] target(s) in 0.02s
     Running `target/debug/guessing_game`
Guess the number!
The secret number is: 7
Please input your guess.
4
You guessed: 4

$ cargo run
    Finished `dev` profile [unoptimized + debuginfo] target(s) in 0.02s
     Running `target/debug/guessing_game`
Guess the number!
The secret number is: 83
Please input your guess.
5
You guessed: 5
```

Bạn sẽ nhận được các số ngẫu nhiên khác nhau, và tất cả đều là số từ 1 đến 100.
Nếu bạn nhận được cảnh báo, có thể yên tâm bỏ qua. Nếu bạn gặp lỗi, hãy kiểm tra
rằng bạn có `rand = "0.10.1"` trong *Cargo.toml*, vì các phiên bản tương lai của
`rand` có thể có API khác, nhưng bất kỳ phiên bản nào trong dòng `0.10` đều chạy
được với mã trong chương này.

## So sánh dự đoán với số bí mật {#comparing-the-guess-to-the-secret-number}

Giờ chúng ta đã có đầu vào của người dùng và một số ngẫu nhiên, chúng ta có thể
so sánh chúng. Bước đó được trình bày trong Listing 2-4. Lưu ý rằng đoạn mã này
chưa biên dịch được, như chúng ta sẽ giải thích.

<Listing number="2-4" file-name="src/main.rs" caption="Xử lý các giá trị trả về có thể có khi so sánh hai số">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch02-guessing-game-tutorial/listing-02-04/src/main.rs:here}}
```

</Listing>

Đầu tiên, chúng ta thêm một câu lệnh `use` nữa, đưa một kiểu có tên
`std::cmp::Ordering` từ thư viện chuẩn vào phạm vi. Kiểu `Ordering` là một enum
khác và có các variant `Less`, `Greater` và `Equal`. Đây là ba kết quả có thể xảy
ra khi bạn so sánh hai giá trị.

Sau đó, chúng ta thêm năm dòng mới ở cuối có dùng kiểu `Ordering`. Phương thức
`cmp` so sánh hai giá trị và có thể được gọi trên bất cứ thứ gì có thể so sánh.
Nó nhận một tham chiếu đến bất cứ thứ gì bạn muốn so sánh: ở đây, nó đang so
sánh `guess` với `secret_number`. Sau đó, nó trả về một variant của enum
`Ordering` mà chúng ta đã đưa vào phạm vi bằng câu lệnh `use`. Chúng ta dùng biểu
thức [`match`][match]<!-- ignore --> để quyết định làm gì tiếp theo dựa trên
variant nào của `Ordering` được trả về từ lời gọi `cmp` với các giá trị trong
`guess` và `secret_number`.

Một biểu thức `match` được tạo thành từ các _nhánh_ (arm). Một nhánh gồm một
_pattern_ để so khớp, và mã sẽ chạy nếu giá trị đưa cho `match` khớp với pattern
của nhánh đó. Rust lấy giá trị đưa cho `match` và lần lượt duyệt qua pattern của
từng nhánh. Pattern và cấu trúc `match` là những tính năng mạnh mẽ của Rust: Chúng
cho phép bạn diễn đạt nhiều tình huống mà mã của bạn có thể gặp, và đảm bảo bạn xử
lý tất cả. Các tính năng này sẽ được đề cập chi tiết lần lượt ở Chương 6 và
Chương 19.

Hãy đi qua một ví dụ với biểu thức `match` mà chúng ta dùng ở đây. Giả sử người
dùng đoán 50 và số bí mật được sinh ngẫu nhiên lần này là 38.

Khi mã so sánh 50 với 38, phương thức `cmp` sẽ trả về `Ordering::Greater` vì 50
lớn hơn 38. Biểu thức `match` nhận giá trị `Ordering::Greater` và bắt đầu kiểm
tra pattern của từng nhánh. Nó xem pattern của nhánh đầu tiên, `Ordering::Less`,
và thấy giá trị `Ordering::Greater` không khớp với `Ordering::Less`, nên nó bỏ
qua mã trong nhánh đó và chuyển sang nhánh tiếp theo. Pattern của nhánh tiếp theo
là `Ordering::Greater`, _khớp_ với `Ordering::Greater`! Mã đi kèm trong nhánh đó
sẽ thực thi và in `Too big!` ra màn hình. Biểu thức `match` kết thúc sau lần khớp
thành công đầu tiên, nên nó sẽ không xét nhánh cuối cùng trong tình huống này.

Tuy nhiên, mã trong Listing 2-4 vẫn chưa biên dịch được. Hãy thử:

<!--
The error numbers in this output should be that of the code **WITHOUT** the
anchor or snip comments
-->

```console
{{#include ../listings/ch02-guessing-game-tutorial/listing-02-04/output.txt}}
```

Cốt lõi của lỗi cho biết có _kiểu không khớp (mismatched types)_. Rust có một hệ
thống kiểu tĩnh, mạnh. Tuy nhiên, nó cũng có suy luận kiểu (type inference). Khi
chúng ta viết `let mut guess = String::new()`, Rust có thể suy ra `guess` phải là
một `String` và không bắt chúng ta viết kiểu. Ngược lại, `secret_number` là một
kiểu số. Một vài kiểu số của Rust có thể có giá trị từ 1 đến 100: `i32`, số 32
bit; `u32`, số 32 bit không dấu; `i64`, số 64 bit; cũng như những kiểu khác. Trừ
khi được chỉ định khác, Rust mặc định dùng `i32`, đó là kiểu của `secret_number`
trừ khi bạn thêm thông tin kiểu ở nơi khác khiến Rust suy ra một kiểu số khác. Lý
do của lỗi là Rust không thể so sánh một chuỗi với một kiểu số.

Cuối cùng, chúng ta muốn chuyển `String` mà chương trình đọc vào thành một kiểu
số để có thể so sánh nó về mặt số học với số bí mật. Chúng ta làm điều đó bằng
cách thêm dòng này vào thân hàm `main`:

<span class="filename">Tên file: src/main.rs</span>

```rust,ignore
{{#rustdoc_include ../listings/ch02-guessing-game-tutorial/no-listing-03-convert-string-to-number/src/main.rs:here}}
```

Dòng đó là:

```rust,ignore
let guess: u32 = guess.trim().parse().expect("Please type a number!");
```

Chúng ta tạo một biến tên `guess`. Nhưng khoan, chẳng phải chương trình đã có
một biến tên `guess` rồi sao? Đúng vậy, nhưng Rust rất hữu ích khi cho phép chúng
ta _che khuất_ (shadow) giá trị trước đó của `guess` bằng một giá trị mới.
_Shadowing_ cho phép chúng ta tái sử dụng tên biến `guess` thay vì buộc chúng ta
tạo hai biến riêng biệt, chẳng hạn `guess_str` và `guess`. Chúng ta sẽ đề cập chi
tiết hơn ở [Chương 3][shadowing]<!-- ignore -->, nhưng hiện giờ, hãy biết rằng
tính năng này thường được dùng khi bạn muốn chuyển một giá trị từ kiểu này sang
kiểu khác.

Chúng ta gắn biến mới này với biểu thức `guess.trim().parse()`. `guess` trong
biểu thức tham chiếu đến biến `guess` ban đầu chứa đầu vào dưới dạng chuỗi.
Phương thức `trim` trên một thể hiện `String` sẽ loại bỏ mọi khoảng trắng ở đầu
và cuối, việc mà chúng ta phải làm trước khi có thể chuyển chuỗi thành `u32`, kiểu
chỉ có thể chứa dữ liệu số. Người dùng phải nhấn <kbd>enter</kbd> để `read_line`
hoàn tất và nhập dự đoán của họ, việc này thêm một ký tự xuống dòng vào chuỗi. Ví
dụ, nếu người dùng gõ <kbd>5</kbd> và nhấn <kbd>enter</kbd>, `guess` trông như
sau: `5\n`. `\n` đại diện cho “xuống dòng” (newline). (Trên Windows, nhấn
<kbd>enter</kbd> cho ra một ký tự carriage return và một newline, `\r\n`.) Phương
thức `trim` loại bỏ `\n` hoặc `\r\n`, chỉ còn lại `5`.

[Phương thức `parse` trên chuỗi][parse]<!-- ignore --> chuyển một chuỗi sang kiểu
khác. Ở đây, chúng ta dùng nó để chuyển từ chuỗi sang số. Chúng ta cần cho Rust
biết chính xác kiểu số mình muốn bằng cách dùng `let guess: u32`. Dấu hai chấm
(`:`) sau `guess` cho Rust biết chúng ta sẽ chú thích kiểu của biến. Rust có một
vài kiểu số tích hợp sẵn; `u32` thấy ở đây là số nguyên 32 bit không dấu. Đây là
lựa chọn mặc định tốt cho một số dương nhỏ. Bạn sẽ học về các kiểu số khác ở
[Chương 3][integers]<!-- ignore -->.

Ngoài ra, chú thích `u32` trong chương trình ví dụ này và phép so sánh với
`secret_number` nghĩa là Rust sẽ suy ra `secret_number` cũng phải là `u32`. Vì
vậy, giờ phép so sánh sẽ diễn ra giữa hai giá trị cùng kiểu!

Phương thức `parse` chỉ hoạt động trên các ký tự có thể chuyển hợp lý thành số
và do đó dễ gây lỗi. Ví dụ, nếu chuỗi chứa `A👍%`, sẽ không có cách nào chuyển
nó thành số. Vì nó có thể thất bại, phương thức `parse` trả về một kiểu `Result`,
giống như phương thức `read_line` (đã thảo luận ở trên trong [“Xử lý lỗi tiềm ẩn
với `Result`”](#handling-potential-failure-with-result)<!-- ignore -->). Chúng ta
sẽ xử lý `Result` này theo cách tương tự bằng cách dùng lại phương thức `expect`.
Nếu `parse` trả về một variant `Err` của `Result` vì nó không thể tạo ra số từ
chuỗi, lời gọi `expect` sẽ làm trò chơi crash và in thông điệp mà chúng ta đưa
cho nó. Nếu `parse` chuyển chuỗi thành số thành công, nó sẽ trả về variant `Ok`
của `Result`, và `expect` sẽ trả về số mà chúng ta muốn từ giá trị `Ok`.

Bây giờ hãy chạy chương trình:

<!-- manual-regeneration
cd listings/ch02-guessing-game-tutorial/no-listing-03-convert-string-to-number/
touch src/main.rs
cargo run
  76
-->

```console
$ cargo run
   Compiling guessing_game v0.1.0 (file:///projects/guessing_game)
    Finished `dev` profile [unoptimized + debuginfo] target(s) in 0.26s
     Running `target/debug/guessing_game`
Guess the number!
The secret number is: 58
Please input your guess.
  76
You guessed: 76
Too big!
```

Tuyệt! Dù có thêm khoảng trắng trước dự đoán, chương trình vẫn nhận ra người
dùng đã đoán 76. Hãy chạy chương trình vài lần để xác minh hành vi khác nhau với
các loại đầu vào khác nhau: đoán đúng số, đoán một số quá cao, và đoán một số quá
thấp.

Giờ phần lớn trò chơi đã chạy được, nhưng người dùng chỉ có thể đoán một lần.
Hãy thay đổi điều đó bằng cách thêm một vòng lặp!

## Cho phép đoán nhiều lần bằng vòng lặp {#allowing-multiple-guesses-with-looping}

Từ khóa `loop` tạo ra một vòng lặp vô hạn. Chúng ta sẽ thêm một vòng lặp để cho
người dùng nhiều cơ hội đoán số hơn:

<span class="filename">Tên file: src/main.rs</span>

```rust,ignore
{{#rustdoc_include ../listings/ch02-guessing-game-tutorial/no-listing-04-looping/src/main.rs:here}}
```

Như bạn thấy, chúng ta đã chuyển mọi thứ từ lời nhắc nhập dự đoán trở đi vào một
vòng lặp. Hãy nhớ thụt vào thêm bốn dấu cách cho mỗi dòng bên trong vòng lặp và
chạy lại chương trình. Chương trình giờ sẽ hỏi dự đoán khác mãi mãi, điều này
thực ra lại đưa ra một vấn đề mới. Có vẻ người dùng không thể thoát!

Người dùng luôn có thể ngắt chương trình bằng phím tắt <kbd>ctrl</kbd>-<kbd>C</kbd>.
Nhưng có một cách khác để thoát khỏi con quái vật không biết thỏa mãn này, như đã
đề cập trong phần thảo luận về `parse` ở [“So sánh dự đoán với số bí
mật”](#comparing-the-guess-to-the-secret-number)<!-- ignore -->: Nếu người dùng
nhập một câu trả lời không phải số, chương trình sẽ crash. Chúng ta có thể tận
dụng điều đó để cho phép người dùng thoát, như được trình bày ở đây:

<!-- manual-regeneration
cd listings/ch02-guessing-game-tutorial/no-listing-04-looping/
touch src/main.rs
cargo run
(too small guess)
(too big guess)
(correct guess)
quit
-->

```console
$ cargo run
   Compiling guessing_game v0.1.0 (file:///projects/guessing_game)
    Finished `dev` profile [unoptimized + debuginfo] target(s) in 0.23s
     Running `target/debug/guessing_game`
Guess the number!
The secret number is: 59
Please input your guess.
45
You guessed: 45
Too small!
Please input your guess.
60
You guessed: 60
Too big!
Please input your guess.
59
You guessed: 59
You win!
Please input your guess.
quit

thread 'main' (6694925) panicked at src/main.rs:28:47:
Please type a number!: ParseIntError { kind: InvalidDigit }
note: run with `RUST_BACKTRACE=1` environment variable to display a backtrace
```

Gõ `quit` sẽ thoát trò chơi, nhưng như bạn sẽ nhận thấy, bất kỳ đầu vào không phải
số nào khác cũng vậy. Điều này nói nhẹ là chưa tối ưu; chúng ta muốn trò chơi
cũng dừng khi đoán đúng số.

### Thoát sau khi đoán đúng {#quitting-after-a-correct-guess}

Hãy lập trình để trò chơi thoát khi người dùng thắng bằng cách thêm câu lệnh
`break`:

<span class="filename">Tên file: src/main.rs</span>

```rust,ignore
{{#rustdoc_include ../listings/ch02-guessing-game-tutorial/no-listing-05-quitting/src/main.rs:here}}
```

Thêm dòng `break` sau `You win!` làm chương trình thoát khỏi vòng lặp khi người
dùng đoán đúng số bí mật. Thoát khỏi vòng lặp cũng có nghĩa là thoát chương
trình, vì vòng lặp là phần cuối cùng của `main`.

### Xử lý đầu vào không hợp lệ {#handling-invalid-input}

Để tinh chỉnh thêm hành vi của trò chơi, thay vì làm chương trình crash khi người
dùng nhập một giá trị không phải số, hãy làm trò chơi bỏ qua giá trị không phải
số để người dùng có thể tiếp tục đoán. Chúng ta có thể làm điều đó bằng cách sửa
dòng chuyển `guess` từ `String` sang `u32`, như trong Listing 2-5.

<Listing number="2-5" file-name="src/main.rs" caption="Bỏ qua một dự đoán không phải số và yêu cầu dự đoán khác thay vì làm crash chương trình">

```rust,ignore
{{#rustdoc_include ../listings/ch02-guessing-game-tutorial/listing-02-05/src/main.rs:here}}
```

</Listing>

Chúng ta chuyển từ lời gọi `expect` sang biểu thức `match` để chuyển từ việc
crash khi có lỗi sang việc xử lý lỗi. Hãy nhớ rằng `parse` trả về kiểu `Result`
và `Result` là một enum có các variant `Ok` và `Err`. Ở đây chúng ta dùng biểu
thức `match`, như đã làm với kết quả `Ordering` của phương thức `cmp`.

Nếu `parse` chuyển được chuỗi thành số thành công, nó sẽ trả về một giá trị `Ok`
chứa số kết quả. Giá trị `Ok` đó sẽ khớp với pattern của nhánh đầu tiên, và biểu
thức `match` sẽ chỉ trả về giá trị `num` mà `parse` tạo ra và đặt bên trong giá
trị `Ok`. Số đó sẽ nằm đúng chỗ chúng ta muốn trong biến `guess` mới mà chúng ta
đang tạo.

Nếu `parse` _không_ chuyển được chuỗi thành số, nó sẽ trả về một giá trị `Err`
chứa nhiều thông tin hơn về lỗi. Giá trị `Err` không khớp với pattern `Ok(num)`
trong nhánh `match` đầu tiên, nhưng khớp với pattern `Err(_)` ở nhánh thứ hai.
Dấu gạch dưới `_` là giá trị bắt tất cả (catch-all); trong ví dụ này, chúng ta
đang nói muốn khớp mọi giá trị `Err`, bất kể chúng chứa thông tin gì bên trong.
Vì vậy, chương trình sẽ thực thi mã của nhánh thứ hai, `continue`, bảo chương
trình chuyển sang lần lặp tiếp theo của `loop` và hỏi dự đoán khác. Như vậy, về
thực chất, chương trình bỏ qua mọi lỗi mà `parse` có thể gặp!

Giờ mọi thứ trong chương trình sẽ chạy như mong đợi. Hãy thử:

<!-- manual-regeneration
cd listings/ch02-guessing-game-tutorial/listing-02-05/
cargo run
(too small guess)
(too big guess)
foo
(correct guess)
-->

```console
$ cargo run
   Compiling guessing_game v0.1.0 (file:///projects/guessing_game)
    Finished `dev` profile [unoptimized + debuginfo] target(s) in 0.13s
     Running `target/debug/guessing_game`
Guess the number!
The secret number is: 61
Please input your guess.
10
You guessed: 10
Too small!
Please input your guess.
99
You guessed: 99
Too big!
Please input your guess.
foo
Please input your guess.
61
You guessed: 61
You win!
```

Tuyệt vời! Chỉ với một chỉnh sửa nhỏ cuối cùng, chúng ta sẽ hoàn thành trò chơi
đoán số. Hãy nhớ rằng chương trình vẫn đang in ra số bí mật. Điều đó hay cho việc
kiểm thử, nhưng nó phá hỏng trò chơi. Hãy xóa `println!` in ra số bí mật. Listing
2-6 cho thấy mã cuối cùng.

<Listing number="2-6" file-name="src/main.rs" caption="Mã hoàn chỉnh của trò chơi đoán số">

```rust,ignore
{{#rustdoc_include ../listings/ch02-guessing-game-tutorial/listing-02-06/src/main.rs}}
```

</Listing>

Đến đây, bạn đã xây dựng thành công trò chơi đoán số. Xin chúc mừng!

## Tóm tắt {#summary}

Dự án này là một cách thực hành để giới thiệu cho bạn nhiều khái niệm mới của
Rust: `let`, `match`, hàm, việc dùng crate bên ngoài, và nhiều thứ khác. Trong vài
chương tiếp theo, bạn sẽ học về các khái niệm này chi tiết hơn. Chương 3 đề cập
các khái niệm mà hầu hết ngôn ngữ lập trình đều có, như biến, kiểu dữ liệu và
hàm, và cho thấy cách dùng chúng trong Rust. Chương 4 khám phá ownership, một tính
năng làm Rust khác biệt với các ngôn ngữ khác. Chương 5 bàn về struct và cú pháp
phương thức, còn Chương 6 giải thích cách enum hoạt động.

[prelude]: ../std/prelude/index.html
[variables-and-mutability]: ch03-01-variables-and-mutability.html#variables-and-mutability
[comments]: ch03-04-comments.html
[string]: ../std/string/struct.String.html
[iostdin]: ../std/io/struct.Stdin.html
[read_line]: ../std/io/struct.Stdin.html#method.read_line
[result]: ../std/result/enum.Result.html
[enums]: ch06-00-enums.html
[expect]: ../std/result/enum.Result.html#method.expect
[recover]: ch09-02-recoverable-errors-with-result.html
[randcrate]: https://crates.io/crates/rand
[semver]: http://semver.org
[cratesio]: https://crates.io/
[doccargo]: https://doc.rust-lang.org/cargo/
[doccratesio]: https://doc.rust-lang.org/cargo/reference/publishing.html
[match]: ch06-02-match.html
[shadowing]: ch03-01-variables-and-mutability.html#shadowing
[parse]: ../std/primitive.str.html#method.parse
[integers]: ch03-02-data-types.html#integer-types
