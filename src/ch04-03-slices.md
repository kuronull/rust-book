## Kiểu Slice {#the-slice-type}

_Slice_ cho phép bạn tham chiếu đến một dãy phần tử liên tiếp trong một
[collection](ch08-00-common-collections.md)<!-- ignore -->. Slice là một loại tham chiếu, nên nó
không có ownership.

Đây là một bài toán lập trình nhỏ: Viết một hàm nhận một chuỗi các từ được ngăn cách bằng dấu cách
và trả về từ đầu tiên mà nó tìm thấy trong chuỗi đó. Nếu hàm không tìm thấy dấu cách nào trong chuỗi,
thì toàn bộ chuỗi phải là một từ, nên toàn bộ chuỗi sẽ được trả về.

> Lưu ý: Với mục đích giới thiệu slice, trong mục này chúng ta giả định chỉ có ASCII; một thảo luận kỹ
> hơn về xử lý UTF-8 nằm trong mục [“Lưu văn bản mã hóa UTF-8 với String”][strings]<!-- ignore --> của
> Chương 8.

Hãy làm qua cách chúng ta viết chữ ký của hàm này mà không dùng slice, để hiểu vấn đề mà slice sẽ giải
quyết:

```rust,ignore
fn first_word(s: &String) -> ?
```

Hàm `first_word` có một tham số kiểu `&String`. Chúng ta không cần ownership, nên như vậy là ổn. (Trong
Rust theo thông lệ, các hàm không nhận ownership của đối số trừ khi cần, và lý do cho điều đó sẽ trở nên
rõ ràng khi chúng ta tiếp tục.) Nhưng chúng ta nên trả về gì? Chúng ta thực sự không có cách nào để nói về
*một phần* của chuỗi. Tuy nhiên, chúng ta có thể trả về chỉ số của điểm kết thúc từ, được biểu thị bởi
một dấu cách. Hãy thử, như trong Listing 4-7.

<Listing number="4-7" file-name="src/main.rs" caption="Hàm `first_word` trả về một giá trị chỉ số byte vào tham số `String`">

```rust
{{#rustdoc_include ../listings/ch04-understanding-ownership/listing-04-07/src/main.rs:here}}
```

</Listing>

Vì chúng ta cần duyệt qua `String` từng phần tử một và kiểm tra xem một giá trị có phải là dấu cách hay
không, chúng ta sẽ chuyển `String` thành một array các byte bằng phương thức `as_bytes`.

```rust,ignore
{{#rustdoc_include ../listings/ch04-understanding-ownership/listing-04-07/src/main.rs:as_bytes}}
```

Tiếp theo, chúng ta tạo một iterator trên array các byte bằng phương thức `iter`:

```rust,ignore
{{#rustdoc_include ../listings/ch04-understanding-ownership/listing-04-07/src/main.rs:iter}}
```

Chúng ta sẽ thảo luận iterator chi tiết hơn ở [Chương 13][ch13]<!-- ignore -->. Hiện giờ, hãy biết rằng
`iter` là một phương thức trả về từng phần tử trong một collection và `enumerate` bọc kết quả của `iter`
và trả về từng phần tử như một phần của một tuple thay thế. Phần tử đầu tiên của tuple do `enumerate` trả
về là chỉ số, và phần tử thứ hai là một tham chiếu đến phần tử. Cách này tiện hơn một chút so với tự tính
chỉ số.

Vì phương thức `enumerate` trả về một tuple, chúng ta có thể dùng pattern để destructure tuple đó. Chúng ta
sẽ thảo luận thêm về pattern ở [Chương 6][ch6]<!-- ignore -->. Trong vòng lặp `for`, chúng ta chỉ định một
pattern có `i` cho chỉ số trong tuple và `&item` cho byte đơn trong tuple. Vì chúng ta nhận một tham chiếu
đến phần tử từ `.iter().enumerate()`, chúng ta dùng `&` trong pattern.

Bên trong vòng lặp `for`, chúng ta tìm byte biểu diễn dấu cách bằng cách dùng cú pháp byte literal. Nếu tìm
thấy dấu cách, chúng ta trả về vị trí. Nếu không, chúng ta trả về độ dài của chuỗi bằng `s.len()`.

```rust,ignore
{{#rustdoc_include ../listings/ch04-understanding-ownership/listing-04-07/src/main.rs:inside_for}}
```

Giờ chúng ta đã có cách tìm chỉ số của điểm kết thúc từ đầu tiên trong chuỗi, nhưng có một vấn đề. Chúng ta
đang trả về một `usize` đứng riêng, nhưng nó chỉ là một con số có ý nghĩa trong ngữ cảnh của `&String`. Nói
cách khác, vì nó là một giá trị tách biệt với `String`, không có gì đảm bảo nó vẫn còn hợp lệ trong tương lai.
Hãy xét chương trình trong Listing 4-8 dùng hàm `first_word` từ Listing 4-7.

<Listing number="4-8" file-name="src/main.rs" caption="Lưu kết quả từ lời gọi hàm `first_word` rồi thay đổi nội dung `String`">

```rust
{{#rustdoc_include ../listings/ch04-understanding-ownership/listing-04-08/src/main.rs:here}}
```

</Listing>

Chương trình này biên dịch không có lỗi nào và cũng sẽ như vậy nếu chúng ta dùng `word` sau khi gọi
`s.clear()`. Vì `word` hoàn toàn không liên kết với trạng thái của `s`, `word` vẫn chứa giá trị `5`. Chúng ta
có thể dùng giá trị `5` đó với biến `s` để cố trích xuất từ đầu tiên ra, nhưng đây sẽ là một lỗi vì nội dung
của `s` đã thay đổi kể từ khi chúng ta lưu `5` vào `word`.

Phải lo lắng việc chỉ số trong `word` bị lệch với dữ liệu trong `s` thật tẻ nhạt và dễ sai sót! Việc quản lý
các chỉ số này còn mong manh hơn nếu chúng ta viết hàm `second_word`. Chữ ký của nó sẽ phải trông như sau:

```rust,ignore
fn second_word(s: &String) -> (usize, usize) {
```

Giờ chúng ta đang theo dõi một chỉ số bắt đầu _và_ một chỉ số kết thúc, và chúng ta có thêm nhiều giá trị được
tính từ dữ liệu ở một trạng thái cụ thể nhưng hoàn toàn không gắn với trạng thái đó. Chúng ta có ba biến không
liên quan trôi nổi cần được giữ đồng bộ.

May mắn là Rust có giải pháp cho vấn đề này: string slice.

### String Slice {#string-slices}

_String slice_ là một tham chiếu đến một dãy phần tử liên tiếp của một `String`, và nó trông như thế này:

```rust
{{#rustdoc_include ../listings/ch04-understanding-ownership/no-listing-17-slice/src/main.rs:here}}
```

Thay vì là một tham chiếu đến toàn bộ `String`, `hello` là một tham chiếu đến một phần của `String`, được chỉ
định trong phần phụ `[0..5]`. Chúng ta tạo slice bằng cách dùng một range trong cặp ngoặc vuông bằng cách chỉ
định `[starting_index..ending_index]`, trong đó _`starting_index`_ là vị trí đầu tiên trong slice và
_`ending_index`_ lớn hơn vị trí cuối cùng trong slice một đơn vị. Bên trong, cấu trúc dữ liệu slice lưu vị trí
bắt đầu và độ dài của slice, tương ứng với _`ending_index`_ trừ _`starting_index`_. Vì vậy, trong trường hợp
`let world = &s[6..11];`, `world` sẽ là một slice chứa một con trỏ tới byte ở chỉ số 6 của `s` với giá trị độ
dài là `5`.

Hình 4-7 cho thấy điều này dưới dạng sơ đồ.

<img alt="Ba bảng: một bảng biểu diễn dữ liệu stack của s, trỏ đến byte ở chỉ số 0 trong một bảng dữ liệu chuỗi
&quot;hello world&quot; trên heap. Bảng thứ ba biểu diễn dữ liệu stack của slice world, có giá trị độ dài là 5
và trỏ đến byte 6 của bảng dữ liệu heap." src="img/trpl04-07.svg" class="center" style="width: 50%;" />

<span class="caption">Hình 4-7: Một string slice tham chiếu đến một phần của `String`</span>

Với cú pháp range `..` của Rust, nếu bạn muốn bắt đầu từ chỉ số 0, bạn có thể bỏ giá trị trước hai dấu chấm. Nói
cách khác, những cách viết này bằng nhau:

```rust
let s = String::from("hello");

let slice = &s[0..2];
let slice = &s[..2];
```

Tương tự, nếu slice của bạn bao gồm byte cuối cùng của `String`, bạn có thể bỏ số ở cuối. Điều đó có nghĩa là
những cách viết này bằng nhau:

```rust
let s = String::from("hello");

let len = s.len();

let slice = &s[3..len];
let slice = &s[3..];
```

Bạn cũng có thể bỏ cả hai giá trị để lấy slice của toàn bộ chuỗi. Vì vậy, những cách viết này bằng nhau:

```rust
let s = String::from("hello");

let len = s.len();

let slice = &s[0..len];
let slice = &s[..];
```

> Lưu ý: Các chỉ số của range trong string slice phải nằm tại ranh giới ký tự UTF-8 hợp lệ. Nếu bạn cố tạo một
> string slice ở giữa một ký tự nhiều byte, chương trình của bạn sẽ thoát với một lỗi.

Với tất cả thông tin này, hãy viết lại `first_word` để trả về một slice. Kiểu biểu thị “string slice” được viết
là `&str`:

<Listing file-name="src/main.rs">

```rust
{{#rustdoc_include ../listings/ch04-understanding-ownership/no-listing-18-first-word-slice/src/main.rs:here}}
```

</Listing>

Chúng ta lấy chỉ số cho điểm kết thúc của từ theo cách giống như trong Listing 4-7, bằng cách tìm lần xuất hiện
đầu tiên của dấu cách. Khi tìm thấy dấu cách, chúng ta trả về một string slice dùng phần đầu của chuỗi và chỉ số
của dấu cách làm chỉ số bắt đầu và kết thúc.

Giờ khi gọi `first_word`, chúng ta nhận lại một giá trị đơn gắn với dữ liệu bên dưới. Giá trị này được tạo thành từ
một tham chiếu đến điểm bắt đầu của slice và số phần tử trong slice.

Trả về một slice cũng sẽ hoạt động với hàm `second_word`:

```rust,ignore
fn second_word(s: &String) -> &str {
```

Giờ chúng ta có một API đơn giản khó làm sai hơn nhiều vì trình biên dịch sẽ đảm bảo các tham chiếu vào `String`
vẫn hợp lệ. Hãy nhớ lỗi trong chương trình ở Listing 4-8, khi chúng ta lấy chỉ số đến cuối từ đầu tiên nhưng sau
đó xóa chuỗi nên chỉ số của chúng ta không còn hợp lệ? Đoạn mã đó sai về mặt logic nhưng không hiện bất kỳ lỗi
tức thời nào. Các vấn đề sẽ xuất hiện sau đó nếu chúng ta tiếp tục dùng chỉ số từ đầu tiên với một chuỗi đã bị
làm rỗng. Slice làm cho lỗi này không thể xảy ra và cho chúng ta biết sớm hơn nhiều rằng mã của chúng ta có vấn
đề. Dùng phiên bản slice của `first_word` sẽ gây ra lỗi lúc biên dịch:

<Listing file-name="src/main.rs">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch04-understanding-ownership/no-listing-19-slice-error/src/main.rs:here}}
```

</Listing>

Đây là lỗi của trình biên dịch:

```console
{{#include ../listings/ch04-understanding-ownership/no-listing-19-slice-error/output.txt}}
```

Hãy nhớ từ các quy tắc borrowing rằng nếu chúng ta có một tham chiếu bất biến đến một thứ gì đó, chúng ta không
thể đồng thời lấy một tham chiếu khả biến. Vì `clear` cần cắt ngắn `String`, nó cần lấy một tham chiếu khả biến.
`println!` sau lời gọi `clear` dùng tham chiếu trong `word`, nên tham chiếu bất biến phải vẫn còn hoạt động tại
điểm đó. Rust không cho phép tham chiếu khả biến trong `clear` và tham chiếu bất biến trong `word` tồn tại cùng
lúc, và việc biên dịch thất bại. Rust không chỉ làm cho API của chúng ta dễ dùng hơn mà còn loại bỏ cả một lớp lỗi
ngay tại thời điểm biên dịch!

<!-- Old headings. Do not remove or links may break. -->

<a id="string-literals-are-slices"></a>

#### String Literal là Slice {#string-literals-as-slices}

Hãy nhớ rằng chúng ta đã nói về việc string literal được lưu bên trong file nhị phân. Giờ chúng ta đã biết về
slice, chúng ta có thể hiểu đúng về string literal:

```rust
let s = "Hello, world!";
```

Kiểu của `s` ở đây là `&str`: nó là một slice trỏ đến điểm cụ thể đó của file nhị phân. Đây cũng là lý do string
literal bất biến; `&str` là một tham chiếu bất biến.

#### String Slice làm tham số {#string-slices-as-parameters}

Biết rằng bạn có thể lấy slice của literal và giá trị `String` dẫn chúng ta đến một cải tiến nữa cho `first_word`,
đó là chữ ký của nó:

```rust,ignore
fn first_word(s: &String) -> &str {
```

Một Rustacean có kinh nghiệm hơn sẽ viết chữ ký như trong Listing 4-9 vì nó cho phép chúng ta dùng cùng một hàm
trên cả giá trị `&String` lẫn giá trị `&str`.

<Listing number="4-9" caption="Cải thiện hàm `first_word` bằng cách dùng string slice làm kiểu của tham số `s`">

```rust,ignore
{{#rustdoc_include ../listings/ch04-understanding-ownership/listing-04-09/src/main.rs:here}}
```

</Listing>

Nếu có một string slice, chúng ta có thể truyền nó trực tiếp. Nếu có một `String`, chúng ta có thể truyền một slice
của `String` hoặc một tham chiếu đến `String`. Sự linh hoạt này tận dụng deref coercion, một tính năng chúng ta sẽ
đề cập trong mục [“Dùng Deref Coercion trong hàm và phương thức”][deref-coercions]<!-- ignore --> của Chương 15.

Định nghĩa một hàm nhận string slice thay vì tham chiếu đến `String` làm cho API của chúng ta tổng quát và hữu ích
hơn mà không mất chức năng nào:

<Listing file-name="src/main.rs">

```rust
{{#rustdoc_include ../listings/ch04-understanding-ownership/listing-04-09/src/main.rs:usage}}
```

</Listing>

### Các Slice khác {#other-slices}

String slice, như bạn có thể hình dung, dành riêng cho chuỗi. Nhưng cũng có một kiểu slice tổng quát hơn. Hãy xét
array này:

```rust
let a = [1, 2, 3, 4, 5];
```

Giống như chúng ta có thể muốn tham chiếu đến một phần của chuỗi, chúng ta có thể muốn tham chiếu đến một phần của
array. Chúng ta sẽ làm như sau:

```rust
let a = [1, 2, 3, 4, 5];

let slice = &a[1..3];

assert_eq!(slice, &[2, 3]);
```

Slice này có kiểu `&[i32]`. Nó hoạt động giống string slice, bằng cách lưu một tham chiếu đến phần tử đầu tiên và
một độ dài. Bạn sẽ dùng loại slice này cho đủ loại collection khác. Chúng ta sẽ thảo luận các collection này chi tiết
khi nói về vector ở Chương 8.

## Tóm tắt {#summary}

Các khái niệm ownership, borrowing và slice đảm bảo an toàn bộ nhớ trong các chương trình Rust tại thời điểm biên
dịch. Ngôn ngữ Rust cho bạn quyền kiểm soát việc sử dụng bộ nhớ theo cách giống các ngôn ngữ lập trình hệ thống khác.
Nhưng việc để chủ sở hữu dữ liệu tự động dọn dẹp dữ liệu đó khi chủ sở hữu đi ra khỏi phạm vi nghĩa là bạn không phải
viết và gỡ lỗi thêm mã để có được quyền kiểm soát này.

Ownership ảnh hưởng đến cách nhiều phần khác của Rust hoạt động, nên chúng ta sẽ nói thêm về các khái niệm này xuyên
suốt phần còn lại của cuốn sách. Hãy chuyển sang Chương 5 và xem cách nhóm các mẩu dữ liệu lại với nhau trong một
`struct`.

[ch13]: ch13-02-iterators.html
[ch6]: ch06-02-match.html#patterns-that-bind-to-values
[strings]: ch08-02-strings.html#storing-utf-8-encoded-text-with-strings
[deref-coercions]: ch15-02-deref.html#using-deref-coercions-in-functions-and-methods
