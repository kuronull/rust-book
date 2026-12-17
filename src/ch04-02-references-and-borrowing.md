## Tham chiếu và việc mượn (Borrowing) {#references-and-borrowing}

Vấn đề với đoạn mã tuple trong Listing 4-5 là chúng ta phải trả `String` về cho hàm gọi
để vẫn có thể dùng `String` sau lời gọi `calculate_length`, vì `String` đã bị move vào
`calculate_length`. Thay vào đó, chúng ta có thể cung cấp một tham chiếu đến giá trị
`String`. Tham chiếu giống như một con trỏ ở chỗ nó là một địa chỉ mà chúng ta có thể lần
theo để truy cập dữ liệu được lưu tại địa chỉ đó; dữ liệu đó thuộc sở hữu của một biến
khác. Không giống con trỏ, tham chiếu được đảm bảo trỏ tới một giá trị hợp lệ của một kiểu
cụ thể trong suốt vòng đời của tham chiếu đó.

Đây là cách bạn định nghĩa và dùng hàm `calculate_length` có tham số là một tham chiếu đến
một đối tượng thay vì nhận ownership của giá trị:

<Listing file-name="src/main.rs">

```rust
{{#rustdoc_include ../listings/ch04-understanding-ownership/no-listing-07-reference/src/main.rs:all}}
```

</Listing>

Đầu tiên, hãy để ý rằng toàn bộ mã tuple trong phần khai báo biến và giá trị trả về của hàm
đã biến mất. Thứ hai, hãy lưu ý rằng chúng ta truyền `&s1` vào `calculate_length` và, trong
định nghĩa của nó, chúng ta nhận `&String` thay vì `String`. Các dấu và (ampersand) này biểu
diễn tham chiếu, và chúng cho phép bạn tham chiếu đến một giá trị mà không nhận ownership của
nó. Hình 4-6 mô tả khái niệm này.

<img alt="Ba bảng: bảng cho s chỉ chứa một con trỏ tới bảng cho s1. Bảng cho s1 chứa dữ
liệu stack của s1 và trỏ đến dữ liệu chuỗi trên heap." src="img/trpl04-06.svg"
class="center" />

<span class="caption">Hình 4-6: Sơ đồ của `&String` `s` trỏ tới `String` `s1`</span>

> Lưu ý: Điều ngược lại của việc tham chiếu bằng `&` là _giải tham chiếu (dereferencing)_,
> được thực hiện bằng toán tử giải tham chiếu `*`. Chúng ta sẽ thấy một số cách dùng toán tử
> giải tham chiếu ở Chương 8 và thảo luận chi tiết về giải tham chiếu ở Chương 15.

Hãy xem kỹ hơn lời gọi hàm ở đây:

```rust
{{#rustdoc_include ../listings/ch04-understanding-ownership/no-listing-07-reference/src/main.rs:here}}
```

Cú pháp `&s1` cho phép chúng ta tạo một tham chiếu _tham chiếu đến_ giá trị của `s1` nhưng
không sở hữu nó. Vì tham chiếu không sở hữu nó, giá trị mà nó trỏ tới sẽ không bị drop khi
tham chiếu ngừng được dùng.

Tương tự, chữ ký của hàm dùng `&` để cho biết kiểu của tham số `s` là một tham chiếu. Hãy
thêm một số chú thích giải thích:

```rust
{{#rustdoc_include ../listings/ch04-understanding-ownership/no-listing-08-reference-with-annotations/src/main.rs:here}}
```

Phạm vi mà biến `s` có hiệu lực giống phạm vi của bất kỳ tham số hàm nào, nhưng giá trị mà
tham chiếu trỏ tới không bị drop khi `s` ngừng được dùng, vì `s` không có ownership. Khi các
hàm có tham số là tham chiếu thay vì giá trị thực, chúng ta sẽ không cần trả các giá trị về
để trả lại ownership, vì chúng ta chưa bao giờ có ownership.

Chúng ta gọi hành động tạo một tham chiếu là _borrowing_ (mượn). Như trong đời thực, nếu ai
đó sở hữu một thứ gì, bạn có thể mượn nó từ họ. Khi xong việc, bạn phải trả lại. Bạn không
sở hữu nó.

Vậy, điều gì xảy ra nếu chúng ta cố sửa đổi thứ mình đang mượn? Hãy thử đoạn mã trong
Listing 4-6. Tiết lộ trước: nó không chạy được!

<Listing number="4-6" file-name="src/main.rs" caption="Cố sửa đổi một giá trị được mượn">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch04-understanding-ownership/listing-04-06/src/main.rs}}
```

</Listing>

Đây là lỗi:

```console
{{#include ../listings/ch04-understanding-ownership/listing-04-06/output.txt}}
```

Giống như biến mặc định là bất biến, tham chiếu cũng vậy. Chúng ta không được phép sửa đổi
thứ mà chúng ta có tham chiếu tới.

### Tham chiếu khả biến {#mutable-references}

Chúng ta có thể sửa mã từ Listing 4-6 để cho phép sửa đổi một giá trị được mượn chỉ với vài
chỉnh sửa nhỏ, dùng một _tham chiếu khả biến (mutable reference)_ thay thế:

<Listing file-name="src/main.rs">

```rust
{{#rustdoc_include ../listings/ch04-understanding-ownership/no-listing-09-fixes-listing-04-06/src/main.rs}}
```

</Listing>

Đầu tiên, chúng ta đổi `s` thành `mut`. Sau đó, chúng ta tạo một tham chiếu khả biến bằng
`&mut s` ở nơi gọi hàm `change` và cập nhật chữ ký hàm để nhận một tham chiếu khả biến với
`some_string: &mut String`. Điều này làm rất rõ rằng hàm `change` sẽ thay đổi giá trị mà nó
mượn.

Tham chiếu khả biến có một hạn chế lớn: nếu bạn có một tham chiếu khả biến đến một giá trị,
bạn không thể có bất kỳ tham chiếu nào khác đến giá trị đó. Đoạn mã này cố tạo hai tham chiếu
khả biến đến `s` sẽ thất bại:

<Listing file-name="src/main.rs">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch04-understanding-ownership/no-listing-10-multiple-mut-not-allowed/src/main.rs:here}}
```

</Listing>

Đây là lỗi:

```console
{{#include ../listings/ch04-understanding-ownership/no-listing-10-multiple-mut-not-allowed/output.txt}}
```

Lỗi này nói rằng đoạn mã không hợp lệ vì chúng ta không thể mượn `s` dưới dạng khả biến nhiều
hơn một lần tại một thời điểm. Lần mượn khả biến đầu tiên nằm trong `r1` và phải kéo dài cho
đến khi nó được dùng trong `println!`, nhưng giữa lúc tạo tham chiếu khả biến đó và lúc dùng
nó, chúng ta đã cố tạo một tham chiếu khả biến khác trong `r2` mượn cùng dữ liệu với `r1`.

Hạn chế ngăn nhiều tham chiếu khả biến đến cùng một dữ liệu tại cùng một thời điểm cho phép
thay đổi nhưng theo cách được kiểm soát rất chặt chẽ. Đây là điều mà các Rustacean mới thường
vật lộn vì hầu hết các ngôn ngữ cho phép bạn thay đổi bất cứ khi nào bạn muốn. Lợi ích của việc
có hạn chế này là Rust có thể ngăn chặn data race ngay tại thời điểm biên dịch. _Data race_
tương tự như race condition và xảy ra khi ba hành vi sau cùng xuất hiện:

- Hai hoặc nhiều con trỏ truy cập cùng một dữ liệu tại cùng một thời điểm.
- Ít nhất một trong các con trỏ đang được dùng để ghi vào dữ liệu.
- Không có cơ chế nào được dùng để đồng bộ hóa việc truy cập dữ liệu.

Data race gây ra hành vi không xác định (undefined behavior) và có thể khó chẩn đoán và sửa khi
bạn cố truy tìm chúng lúc chạy; Rust ngăn chặn vấn đề này bằng cách từ chối biên dịch mã có
data race!

Như mọi khi, chúng ta có thể dùng dấu ngoặc nhọn để tạo một phạm vi mới, cho phép có nhiều tham
chiếu khả biến, chỉ là không phải _đồng thời_:

```rust
{{#rustdoc_include ../listings/ch04-understanding-ownership/no-listing-11-muts-in-separate-scopes/src/main.rs:here}}
```

Rust áp dụng một quy tắc tương tự khi kết hợp tham chiếu khả biến và bất biến. Đoạn mã này gây
ra lỗi:

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch04-understanding-ownership/no-listing-12-immutable-and-mutable-not-allowed/src/main.rs:here}}
```

Đây là lỗi:

```console
{{#include ../listings/ch04-understanding-ownership/no-listing-12-immutable-and-mutable-not-allowed/output.txt}}
```

Phù! Chúng ta _cũng_ không thể có một tham chiếu khả biến trong khi có một tham chiếu bất biến
đến cùng một giá trị.

Người dùng của một tham chiếu bất biến không mong đợi giá trị đột nhiên thay đổi ngay dưới chân
họ! Tuy nhiên, nhiều tham chiếu bất biến được cho phép vì không ai chỉ đọc dữ liệu lại có khả
năng ảnh hưởng đến việc đọc dữ liệu của người khác.

Lưu ý rằng phạm vi của một tham chiếu bắt đầu từ nơi nó được đưa vào và tiếp tục cho đến lần cuối
cùng tham chiếu đó được dùng. Ví dụ, đoạn mã này sẽ biên dịch được vì lần dùng cuối cùng của các
tham chiếu bất biến nằm trong `println!`, trước khi tham chiếu khả biến được đưa vào:

```rust
{{#rustdoc_include ../listings/ch04-understanding-ownership/no-listing-13-reference-scope-ends/src/main.rs:here}}
```

Phạm vi của các tham chiếu bất biến `r1` và `r2` kết thúc sau `println!` nơi chúng được dùng lần
cuối, tức là trước khi tham chiếu khả biến `r3` được tạo. Các phạm vi này không chồng lên nhau,
nên đoạn mã này được cho phép: trình biên dịch có thể biết rằng tham chiếu không còn được dùng tại
một điểm trước khi phạm vi kết thúc.

Dù các lỗi về borrowing đôi khi có thể gây bực bội, hãy nhớ rằng đó là trình biên dịch Rust chỉ ra
một lỗi tiềm ẩn sớm (lúc biên dịch thay vì lúc chạy) và cho bạn thấy chính xác vấn đề nằm ở đâu.
Nhờ vậy, bạn không phải truy tìm lý do vì sao dữ liệu của mình không như bạn nghĩ.

### Tham chiếu treo (Dangling Reference) {#dangling-references}

Trong các ngôn ngữ có con trỏ, rất dễ vô tình tạo ra một _con trỏ treo (dangling pointer)_—một
con trỏ tham chiếu đến một vị trí trong bộ nhớ có thể đã được giao cho người khác—bằng cách giải
phóng một vùng nhớ trong khi vẫn giữ con trỏ tới vùng nhớ đó. Ngược lại, trong Rust, trình biên
dịch đảm bảo rằng tham chiếu sẽ không bao giờ là tham chiếu treo: nếu bạn có một tham chiếu đến
một dữ liệu nào đó, trình biên dịch sẽ đảm bảo dữ liệu đó không đi ra khỏi phạm vi trước khi tham
chiếu đến dữ liệu đó làm vậy.

Hãy thử tạo một tham chiếu treo để xem Rust ngăn chặn chúng bằng lỗi lúc biên dịch như thế nào:

<Listing file-name="src/main.rs">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch04-understanding-ownership/no-listing-14-dangling-reference/src/main.rs}}
```

</Listing>

Đây là lỗi:

```console
{{#include ../listings/ch04-understanding-ownership/no-listing-14-dangling-reference/output.txt}}
```

Thông báo lỗi này đề cập đến một tính năng chúng ta chưa đề cập: lifetime. Chúng ta sẽ thảo luận chi
tiết về lifetime ở Chương 10. Nhưng, nếu bạn bỏ qua những phần về lifetime, thông báo này chứa
chìa khóa cho việc vì sao đoạn mã này có vấn đề:

```text
this function's return type contains a borrowed value, but there is no value
for it to be borrowed from
```

Hãy xem kỹ hơn chính xác điều gì đang xảy ra ở từng giai đoạn của mã `dangle`:

<Listing file-name="src/main.rs">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch04-understanding-ownership/no-listing-15-dangling-reference-annotated/src/main.rs:here}}
```

</Listing>

Vì `s` được tạo bên trong `dangle`, khi mã của `dangle` kết thúc, `s` sẽ bị giải phóng. Nhưng chúng
ta đã cố trả về một tham chiếu đến nó. Điều đó có nghĩa là tham chiếu này sẽ trỏ tới một `String` không
hợp lệ. Thế thì không ổn! Rust sẽ không cho chúng ta làm điều này.

Giải pháp ở đây là trả về trực tiếp `String`:

```rust
{{#rustdoc_include ../listings/ch04-understanding-ownership/no-listing-16-no-dangle/src/main.rs:here}}
```

Cách này chạy không có vấn đề gì. Ownership được move ra ngoài, và không có gì bị giải phóng.

### Các quy tắc của tham chiếu {#the-rules-of-references}

Hãy tóm tắt những gì chúng ta đã thảo luận về tham chiếu:

- Tại bất kỳ thời điểm nào, bạn có thể có _hoặc_ một tham chiếu khả biến _hoặc_ bất kỳ số lượng
  tham chiếu bất biến nào.
- Tham chiếu phải luôn hợp lệ.

Tiếp theo, chúng ta sẽ xem một loại tham chiếu khác: slice.
