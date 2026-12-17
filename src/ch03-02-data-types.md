## Kiểu dữ liệu {#data-types}

Mỗi giá trị trong Rust đều thuộc một _kiểu dữ liệu_ nhất định, cho Rust biết loại
dữ liệu nào đang được chỉ định để nó biết cách làm việc với dữ liệu đó. Chúng ta
sẽ xem xét hai nhóm kiểu dữ liệu: vô hướng (scalar) và phức hợp (compound).

Hãy nhớ rằng Rust là một ngôn ngữ _định kiểu tĩnh_ (statically typed), nghĩa là
nó phải biết kiểu của mọi biến tại thời điểm biên dịch. Trình biên dịch thường có
thể suy ra kiểu chúng ta muốn dùng dựa trên giá trị và cách chúng ta dùng nó.
Trong những trường hợp có nhiều kiểu khả dĩ, chẳng hạn khi chúng ta chuyển một
`String` sang kiểu số bằng `parse` trong mục [“So sánh dự đoán với số bí
mật”][comparing-the-guess-to-the-secret-number]<!-- ignore --> ở Chương 2, chúng
ta phải thêm chú thích kiểu, như sau:

```rust
let guess: u32 = "42".parse().expect("Not a number!");
```

Nếu chúng ta không thêm chú thích kiểu `: u32` như trong đoạn mã trên, Rust sẽ
hiển thị lỗi sau, nghĩa là trình biên dịch cần thêm thông tin từ chúng ta để biết
kiểu nào chúng ta muốn dùng:

```console
{{#include ../listings/ch03-common-programming-concepts/output-only-01-no-type-annotations/output.txt}}
```

Bạn sẽ thấy các chú thích kiểu khác nhau cho các kiểu dữ liệu khác.

### Kiểu vô hướng {#scalar-types}

Một kiểu _vô hướng (scalar)_ đại diện cho một giá trị đơn. Rust có bốn kiểu vô
hướng chính: số nguyên, số dấu phẩy động, Boolean và ký tự. Bạn có thể đã quen với
chúng từ các ngôn ngữ lập trình khác. Hãy xem chúng hoạt động thế nào trong Rust.

#### Kiểu số nguyên {#integer-types}

_Số nguyên_ là một số không có phần thập phân. Chúng ta đã dùng một kiểu số
nguyên ở Chương 2, kiểu `u32`. Khai báo kiểu này cho biết giá trị gắn với nó phải
là một số nguyên không dấu (các kiểu số nguyên có dấu bắt đầu bằng `i` thay vì
`u`) chiếm 32 bit. Bảng 3-1 cho thấy các kiểu số nguyên tích hợp sẵn trong Rust.
Chúng ta có thể dùng bất kỳ biến thể nào trong số này để khai báo kiểu của một giá
trị số nguyên.

<span class="caption">Bảng 3-1: Các kiểu số nguyên trong Rust</span>

| Độ dài  | Có dấu  | Không dấu |
| ------- | ------- | --------- |
| 8-bit   | `i8`    | `u8`      |
| 16-bit  | `i16`   | `u16`     |
| 32-bit  | `i32`   | `u32`     |
| 64-bit  | `i64`   | `u64`     |
| 128-bit | `i128`  | `u128`    |
| Phụ thuộc kiến trúc | `isize` | `usize`  |

Mỗi biến thể có thể là có dấu hoặc không dấu và có kích thước tường minh. _Có
dấu_ và _không dấu_ đề cập đến việc con số có thể âm hay không—nói cách khác, con
số có cần đi kèm dấu (có dấu) hay nó sẽ luôn dương và do đó có thể biểu diễn mà
không cần dấu (không dấu). Điều này giống việc viết số trên giấy: khi dấu quan
trọng, số được viết kèm dấu cộng hoặc dấu trừ; tuy nhiên, khi có thể yên tâm giả
định số đó dương, nó được viết không có dấu. Các số có dấu được lưu bằng cách biểu
diễn [bù hai (two’s complement)][twos-complement]<!-- ignore -->.

Mỗi biến thể có dấu có thể lưu các số từ −(2<sup>n − 1</sup>) đến 2<sup>n −
1</sup> − 1 (bao gồm cả hai đầu), trong đó _n_ là số bit mà biến thể đó dùng. Vì
vậy, một `i8` có thể lưu các số từ −(2<sup>7</sup>) đến 2<sup>7</sup> − 1, tức là từ
−128 đến 127. Các biến thể không dấu có thể lưu các số từ 0 đến 2<sup>n</sup> − 1,
nên một `u8` có thể lưu các số từ 0 đến 2<sup>8</sup> − 1, tức là từ 0 đến 255.

Ngoài ra, các kiểu `isize` và `usize` phụ thuộc vào kiến trúc của máy tính mà
chương trình của bạn đang chạy: 64 bit nếu bạn dùng kiến trúc 64 bit và 32 bit nếu
bạn dùng kiến trúc 32 bit.

Bạn có thể viết các literal số nguyên ở bất kỳ dạng nào trong Bảng 3-2. Lưu ý rằng
các literal số có thể thuộc nhiều kiểu số cho phép dùng hậu tố kiểu, chẳng hạn
`57u8`, để chỉ định kiểu. Literal số cũng có thể dùng `_` làm dấu phân cách trực
quan để số dễ đọc hơn, chẳng hạn `1_000`, có giá trị giống như khi bạn viết
`1000`.

<span class="caption">Bảng 3-2: Các literal số nguyên trong Rust</span>

| Literal số         | Ví dụ         |
| ------------------ | ------------- |
| Thập phân          | `98_222`      |
| Thập lục phân      | `0xff`        |
| Bát phân           | `0o77`        |
| Nhị phân           | `0b1111_0000` |
| Byte (chỉ `u8`)    | `b'A'`        |

Vậy làm sao biết nên dùng kiểu số nguyên nào? Nếu bạn không chắc, các giá trị mặc
định của Rust nhìn chung là nơi tốt để bắt đầu: kiểu số nguyên mặc định là `i32`.
Tình huống chính để bạn dùng `isize` hoặc `usize` là khi đánh chỉ mục (index) một
loại collection nào đó.

> ##### Tràn số nguyên
>
> Giả sử bạn có một biến kiểu `u8` có thể chứa các giá trị từ 0 đến 255. Nếu bạn
> cố đổi biến thành một giá trị nằm ngoài khoảng đó, chẳng hạn 256, _tràn số
> nguyên (integer overflow)_ sẽ xảy ra, có thể dẫn đến một trong hai hành vi. Khi
> bạn biên dịch ở chế độ debug, Rust bao gồm các bước kiểm tra tràn số nguyên khiến
> chương trình của bạn _panic_ lúc chạy nếu hành vi này xảy ra. Rust dùng thuật
> ngữ _panicking_ khi một chương trình thoát với lỗi; chúng ta sẽ thảo luận sâu hơn
> về panic trong mục [“Lỗi không thể phục hồi với
> `panic!`”][unrecoverable-errors-with-panic]<!-- ignore --> ở Chương 9.
>
> Khi bạn biên dịch ở chế độ release với cờ `--release`, Rust _không_ bao gồm các
> bước kiểm tra tràn số nguyên gây panic. Thay vào đó, nếu xảy ra tràn số, Rust
> thực hiện _quấn vòng theo bù hai (two’s complement wrapping)_. Nói ngắn gọn, các
> giá trị lớn hơn giá trị tối đa mà kiểu có thể chứa sẽ “quấn vòng” về giá trị tối
> thiểu mà kiểu có thể chứa. Với `u8`, giá trị 256 thành 0, giá trị 257 thành 1, và
> cứ thế. Chương trình sẽ không panic, nhưng biến sẽ có một giá trị có lẽ không
> phải điều bạn mong đợi. Dựa vào hành vi quấn vòng của tràn số nguyên được coi là
> một lỗi.
>
> Để xử lý tường minh khả năng tràn số, bạn có thể dùng các họ phương thức này do
> thư viện chuẩn cung cấp cho các kiểu số nguyên thủy:
>
> - Quấn vòng trong mọi chế độ biên dịch bằng các phương thức `wrapping_*`, chẳng
>   hạn `wrapping_add`.
> - Trả về giá trị `None` nếu có tràn số bằng các phương thức `checked_*`.
> - Trả về giá trị cùng một Boolean cho biết có tràn số hay không bằng các phương
>   thức `overflowing_*`.
> - Bão hòa tại giá trị tối thiểu hoặc tối đa của giá trị bằng các phương thức
>   `saturating_*`.

#### Kiểu số dấu phẩy động {#floating-point-types}

Rust cũng có hai kiểu nguyên thủy cho _số dấu phẩy động_, là các số có dấu thập
phân. Các kiểu dấu phẩy động của Rust là `f32` và `f64`, có kích thước lần lượt là
32 bit và 64 bit. Kiểu mặc định là `f64` vì trên các CPU hiện đại, nó có tốc độ
xấp xỉ `f32` nhưng có khả năng chính xác hơn. Mọi kiểu dấu phẩy động đều có dấu.

Đây là một ví dụ cho thấy số dấu phẩy động trong thực tế:

<span class="filename">Tên file: src/main.rs</span>

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-06-floating-point/src/main.rs}}
```

Số dấu phẩy động được biểu diễn theo chuẩn IEEE-754.

#### Các phép toán số học {#numeric-operations}

Rust hỗ trợ các phép toán cơ bản mà bạn mong đợi cho mọi kiểu số: cộng, trừ, nhân,
chia và lấy phần dư. Phép chia số nguyên cắt bỏ phần thập phân theo hướng về 0 để
ra số nguyên gần nhất. Đoạn mã sau cho thấy cách bạn dùng từng phép toán số học
trong một câu lệnh `let`:

<span class="filename">Tên file: src/main.rs</span>

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-07-numeric-operations/src/main.rs}}
```

Mỗi biểu thức trong các câu lệnh này dùng một toán tử toán học và được tính thành
một giá trị duy nhất, sau đó được gắn với một biến. [Phụ lục B][appendix_b]<!--
ignore --> chứa danh sách tất cả các toán tử mà Rust cung cấp.

#### Kiểu Boolean {#the-boolean-type}

Như trong hầu hết các ngôn ngữ lập trình khác, kiểu Boolean trong Rust có hai giá
trị khả dĩ: `true` và `false`. Boolean có kích thước một byte. Kiểu Boolean trong
Rust được chỉ định bằng `bool`. Ví dụ:

<span class="filename">Tên file: src/main.rs</span>

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-08-boolean/src/main.rs}}
```

Cách chính để dùng giá trị Boolean là thông qua các câu điều kiện, chẳng hạn biểu
thức `if`. Chúng ta sẽ đề cập cách biểu thức `if` hoạt động trong Rust ở mục
[“Luồng điều khiển”][control-flow]<!-- ignore -->.

#### Kiểu ký tự {#the-character-type}

Kiểu `char` của Rust là kiểu chữ cái nguyên thủy nhất của ngôn ngữ. Đây là một vài
ví dụ về khai báo giá trị `char`:

<span class="filename">Tên file: src/main.rs</span>

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-09-char/src/main.rs}}
```

Lưu ý rằng chúng ta chỉ định literal `char` bằng dấu nháy đơn, khác với literal
chuỗi dùng dấu nháy kép. Kiểu `char` của Rust có kích thước 4 byte và biểu diễn một
giá trị vô hướng Unicode (Unicode scalar value), nghĩa là nó có thể biểu diễn nhiều
hơn rất nhiều so với chỉ ASCII. Chữ cái có dấu; ký tự Trung Quốc, Nhật Bản và Hàn
Quốc; emoji; và khoảng trắng độ rộng bằng không đều là các giá trị `char` hợp lệ
trong Rust. Các giá trị vô hướng Unicode nằm trong khoảng từ `U+0000` đến `U+D7FF`
và từ `U+E000` đến `U+10FFFF` (bao gồm cả hai đầu). Tuy nhiên, “ký tự” thực ra không
phải là một khái niệm trong Unicode, nên trực giác của con người về “ký tự” có thể
không khớp với `char` trong Rust. Chúng ta sẽ thảo luận chi tiết chủ đề này trong
[“Lưu văn bản mã hóa UTF-8 với String”][strings]<!-- ignore --> ở Chương 8.

### Kiểu phức hợp {#compound-types}

_Kiểu phức hợp (compound type)_ có thể nhóm nhiều giá trị thành một kiểu. Rust có
hai kiểu phức hợp nguyên thủy: tuple và array.

#### Kiểu Tuple {#the-tuple-type}

_Tuple_ là một cách tổng quát để nhóm một số giá trị với nhiều kiểu khác nhau thành
một kiểu phức hợp. Tuple có độ dài cố định: sau khi khai báo, chúng không thể tăng
hay giảm kích thước.

Chúng ta tạo một tuple bằng cách viết một danh sách các giá trị phân cách bằng dấu
phẩy bên trong cặp dấu ngoặc đơn. Mỗi vị trí trong tuple có một kiểu, và các kiểu của
những giá trị khác nhau trong tuple không nhất thiết phải giống nhau. Chúng ta đã
thêm các chú thích kiểu tùy chọn trong ví dụ này:

<span class="filename">Tên file: src/main.rs</span>

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-10-tuples/src/main.rs}}
```

Biến `tup` gắn với toàn bộ tuple vì tuple được coi là một phần tử phức hợp duy nhất.
Để lấy các giá trị riêng lẻ ra khỏi tuple, chúng ta có thể dùng khớp mẫu (pattern
matching) để destructure một giá trị tuple, như sau:

<span class="filename">Tên file: src/main.rs</span>

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-11-destructuring-tuples/src/main.rs}}
```

Chương trình này đầu tiên tạo một tuple và gắn nó với biến `tup`. Sau đó nó dùng một
pattern với `let` để lấy `tup` và biến nó thành ba biến riêng biệt, `x`, `y` và `z`.
Việc này được gọi là _destructuring_ vì nó chia một tuple đơn thành ba phần. Cuối
cùng, chương trình in giá trị của `y`, là `6.4`.

Chúng ta cũng có thể truy cập trực tiếp một phần tử của tuple bằng cách dùng dấu
chấm (`.`) theo sau là chỉ số của giá trị muốn truy cập. Ví dụ:

<span class="filename">Tên file: src/main.rs</span>

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-12-tuple-indexing/src/main.rs}}
```

Chương trình này tạo tuple `x` rồi truy cập từng phần tử của tuple bằng chỉ số tương
ứng. Như hầu hết các ngôn ngữ lập trình, chỉ số đầu tiên trong tuple là 0.

Tuple không có giá trị nào có một cái tên đặc biệt, _unit_. Giá trị này và kiểu
tương ứng của nó đều được viết là `()` và biểu diễn một giá trị rỗng hoặc một kiểu
trả về rỗng. Các biểu thức ngầm trả về giá trị unit nếu chúng không trả về giá trị
nào khác.

#### Kiểu Array {#the-array-type}

Một cách khác để có một tập hợp nhiều giá trị là dùng _array_. Không giống tuple,
mọi phần tử của array phải có cùng kiểu. Không giống array ở một số ngôn ngữ khác,
array trong Rust có độ dài cố định.

Chúng ta viết các giá trị trong array dưới dạng danh sách phân cách bằng dấu phẩy
bên trong cặp ngoặc vuông:

<span class="filename">Tên file: src/main.rs</span>

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-13-arrays/src/main.rs}}
```

Array hữu ích khi bạn muốn dữ liệu được cấp phát trên stack, giống như các kiểu khác
mà chúng ta đã thấy cho đến giờ, thay vì trên heap (chúng ta sẽ thảo luận thêm về
stack và heap ở [Chương 4][stack-and-heap]<!-- ignore -->) hoặc khi bạn muốn đảm
bảo luôn có một số lượng phần tử cố định. Tuy nhiên, array không linh hoạt bằng kiểu
vector. Vector là một kiểu collection tương tự do thư viện chuẩn cung cấp, _được
phép_ tăng hoặc giảm kích thước vì nội dung của nó nằm trên heap. Nếu bạn không chắc
nên dùng array hay vector, nhiều khả năng bạn nên dùng vector. [Chương
8][vectors]<!-- ignore --> thảo luận chi tiết hơn về vector.

Tuy nhiên, array hữu ích hơn khi bạn biết số phần tử sẽ không cần thay đổi. Ví dụ,
nếu bạn dùng tên các tháng trong một chương trình, bạn có lẽ sẽ dùng array thay vì
vector vì bạn biết nó sẽ luôn chứa 12 phần tử:

```rust
let months = ["January", "February", "March", "April", "May", "June", "July",
              "August", "September", "October", "November", "December"];
```

Bạn viết kiểu của một array bằng cặp ngoặc vuông chứa kiểu của từng phần tử, một dấu
chấm phẩy, rồi đến số phần tử trong array, như sau:

```rust
let a: [i32; 5] = [1, 2, 3, 4, 5];
```

Ở đây, `i32` là kiểu của mỗi phần tử. Sau dấu chấm phẩy, số `5` cho biết array chứa
năm phần tử.

Bạn cũng có thể khởi tạo một array chứa cùng một giá trị cho mọi phần tử bằng cách
chỉ định giá trị ban đầu, theo sau là dấu chấm phẩy, rồi độ dài của array trong cặp
ngoặc vuông, như trình bày ở đây:

```rust
let a = [3; 5];
```

Array tên `a` sẽ chứa `5` phần tử mà ban đầu tất cả đều được đặt bằng giá trị `3`.
Cách này giống việc viết `let a = [3, 3, 3, 3, 3];` nhưng ngắn gọn hơn.

<!-- Old headings. Do not remove or links may break. -->
<a id="accessing-array-elements"></a>

#### Truy cập phần tử của array {#array-element-access}

Array là một khối bộ nhớ đơn có kích thước đã biết và cố định, có thể được cấp phát
trên stack. Bạn có thể truy cập các phần tử của array bằng cách đánh chỉ mục, như
sau:

<span class="filename">Tên file: src/main.rs</span>

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-14-array-indexing/src/main.rs}}
```

Trong ví dụ này, biến tên `first` sẽ nhận giá trị `1` vì đó là giá trị ở chỉ số
`[0]` trong array. Biến tên `second` sẽ nhận giá trị `2` từ chỉ số `[1]` trong
array.

#### Truy cập phần tử array không hợp lệ {#invalid-array-element-access}

Hãy xem điều gì xảy ra nếu bạn cố truy cập một phần tử của array nằm ngoài phần cuối
của array. Giả sử bạn chạy đoạn mã này, tương tự trò chơi đoán số ở Chương 2, để lấy
một chỉ số array từ người dùng:

<span class="filename">Tên file: src/main.rs</span>

```rust,ignore,panics
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-15-invalid-array-access/src/main.rs}}
```

Đoạn mã này biên dịch thành công. Nếu bạn chạy mã này bằng `cargo run` và nhập `0`,
`1`, `2`, `3` hoặc `4`, chương trình sẽ in ra giá trị tương ứng tại chỉ số đó trong
array. Nếu thay vào đó bạn nhập một số vượt quá phần cuối của array, chẳng hạn `10`,
bạn sẽ thấy kết quả như sau:

<!-- manual-regeneration
cd listings/ch03-common-programming-concepts/no-listing-15-invalid-array-access
cargo run
10
-->

```console
thread 'main' panicked at src/main.rs:19:19:
index out of bounds: the len is 5 but the index is 10
note: run with `RUST_BACKTRACE=1` environment variable to display a backtrace
```

Chương trình gây ra lỗi lúc chạy tại điểm dùng một giá trị không hợp lệ trong thao
tác đánh chỉ mục. Chương trình thoát với một thông báo lỗi và không thực thi câu lệnh
`println!` cuối cùng. Khi bạn cố truy cập một phần tử bằng đánh chỉ mục, Rust sẽ kiểm
tra xem chỉ số bạn chỉ định có nhỏ hơn độ dài array không. Nếu chỉ số lớn hơn hoặc
bằng độ dài, Rust sẽ panic. Việc kiểm tra này phải diễn ra lúc chạy, đặc biệt trong
trường hợp này, vì trình biên dịch không thể biết người dùng sẽ nhập giá trị nào khi
họ chạy mã sau đó.

Đây là một ví dụ về các nguyên tắc an toàn bộ nhớ của Rust trong thực tế. Ở nhiều
ngôn ngữ cấp thấp, loại kiểm tra này không được thực hiện, và khi bạn cung cấp một
chỉ số sai, bộ nhớ không hợp lệ có thể bị truy cập. Rust bảo vệ bạn khỏi loại lỗi
này bằng cách thoát ngay lập tức thay vì cho phép truy cập bộ nhớ và tiếp tục. Chương
9 thảo luận thêm về cách xử lý lỗi của Rust và cách bạn có thể viết mã dễ đọc, an
toàn mà không panic cũng không cho phép truy cập bộ nhớ không hợp lệ.

[comparing-the-guess-to-the-secret-number]: ch02-00-guessing-game-tutorial.html#comparing-the-guess-to-the-secret-number
[twos-complement]: https://en.wikipedia.org/wiki/Two%27s_complement
[control-flow]: ch03-05-control-flow.html#control-flow
[strings]: ch08-02-strings.html#storing-utf-8-encoded-text-with-strings
[stack-and-heap]: ch04-01-what-is-ownership.html#the-stack-and-the-heap
[vectors]: ch08-01-vectors.html
[unrecoverable-errors-with-panic]: ch09-01-unrecoverable-errors-with-panic.html
[appendix_b]: appendix-02-operators.md
