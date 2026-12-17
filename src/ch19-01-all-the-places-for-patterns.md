## Tất cả những nơi có thể dùng Pattern {#all-the-places-patterns-can-be-used}

Pattern xuất hiện ở nhiều nơi trong Rust, và bạn đã dùng chúng rất nhiều mà không nhận ra! Mục này thảo luận tất cả những nơi pattern hợp lệ.

### Các nhánh `match` {#match-arms}

Như đã thảo luận ở Chương 6, chúng ta dùng pattern trong các nhánh của biểu thức `match`. Về mặt hình thức, biểu thức `match` được định nghĩa là từ khóa `match`, một giá trị để match, và một hoặc nhiều nhánh match gồm một pattern và một biểu thức để chạy nếu giá trị khớp với pattern của nhánh đó, như sau:

<!--
  Manually formatted rather than using Markdown intentionally: Markdown does not
  support italicizing code in the body of a block like this!
-->

<pre><code>match <em>VALUE</em> {
    <em>PATTERN</em> => <em>EXPRESSION</em>,
    <em>PATTERN</em> => <em>EXPRESSION</em>,
    <em>PATTERN</em> => <em>EXPRESSION</em>,
}</code></pre>

Ví dụ, đây là biểu thức `match` từ Listing 6-5 match trên một giá trị `Option<i32>` trong biến `x`:

```rust,ignore
match x {
    None => None,
    Some(i) => Some(i + 1),
}
```

Các pattern trong biểu thức `match` này là `None` và `Some(i)` ở bên trái mỗi mũi tên.

Một yêu cầu với biểu thức `match` là chúng cần đầy đủ (exhaustive) theo nghĩa là tất cả các khả năng cho giá trị trong biểu thức `match` phải được tính đến. Một cách để đảm bảo bạn đã bao phủ mọi khả năng là có một pattern bắt tất cả cho nhánh cuối: ví dụ, một tên biến khớp với bất kỳ giá trị nào không bao giờ có thể thất bại và do đó bao phủ mọi trường hợp còn lại.

Pattern `_` cụ thể sẽ khớp với bất cứ thứ gì, nhưng nó không bao giờ gắn với một biến, nên nó thường được dùng ở nhánh match cuối. Pattern `_` có thể hữu ích khi bạn muốn bỏ qua mọi giá trị không được chỉ định, chẳng hạn. Chúng ta sẽ đề cập pattern `_` chi tiết hơn trong [“Bỏ qua giá trị trong một Pattern”][ignoring-values-in-a-pattern]<!-- ignore --> ở phần sau của chương này.

### Câu lệnh `let` {#let-statements}

Trước chương này, chúng ta chỉ thảo luận tường minh việc dùng pattern với `match` và `if let`, nhưng thực tế, chúng ta cũng đã dùng pattern ở những nơi khác, bao gồm trong các câu lệnh `let`. Ví dụ, hãy xét phép gán biến đơn giản này với `let`:

```rust
let x = 5;
```

Mỗi lần bạn dùng một câu lệnh `let` như thế này, bạn đã dùng pattern, dù có thể bạn không nhận ra! Về mặt hình thức hơn, một câu lệnh `let` trông như sau:

<!--
  Manually formatted rather than using Markdown intentionally: Markdown does not
  support italicizing code in the body of a block like this!
-->

<pre>
<code>let <em>PATTERN</em> = <em>EXPRESSION</em>;</code>
</pre>

Trong các câu lệnh như `let x = 5;` với một tên biến ở vị trí PATTERN, tên biến chỉ là một dạng pattern đặc biệt đơn giản. Rust so sánh biểu thức với pattern và gán bất kỳ tên nào nó tìm thấy. Vì vậy, trong ví dụ `let x = 5;`, `x` là một pattern có nghĩa “gắn thứ khớp ở đây với biến `x`.” Vì tên `x` là toàn bộ pattern, pattern này thực chất có nghĩa “gắn mọi thứ với biến `x`, bất kể giá trị là gì.”

Để thấy rõ hơn khía cạnh khớp mẫu của `let`, hãy xét Listing 19-1, dùng một pattern với `let` để destructure một tuple.


<Listing number="19-1" caption="Dùng một pattern để destructure một tuple và tạo ba biến cùng lúc">

```rust
{{#rustdoc_include ../listings/ch19-patterns-and-matching/listing-19-01/src/main.rs:here}}
```

</Listing>

Ở đây, chúng ta khớp một tuple với một pattern. Rust so sánh giá trị `(1, 2, 3)` với pattern `(x, y, z)` và thấy giá trị khớp với pattern—tức là nó thấy số phần tử giống nhau ở cả hai—nên Rust gắn `1` với `x`, `2` với `y` và `3` với `z`. Bạn có thể nghĩ pattern tuple này như việc lồng ba pattern biến riêng lẻ bên trong nó.

Nếu số phần tử trong pattern không khớp với số phần tử trong tuple, kiểu tổng thể sẽ không khớp và chúng ta sẽ nhận lỗi trình biên dịch. Ví dụ, Listing 19-2 cho thấy một nỗ lực destructure một tuple ba phần tử thành hai biến, sẽ không hoạt động.

<Listing number="19-2" caption="Tạo sai một pattern có các biến không khớp với số phần tử trong tuple">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch19-patterns-and-matching/listing-19-02/src/main.rs:here}}
```

</Listing>

Cố biên dịch mã này dẫn đến lỗi kiểu này:

```console
{{#include ../listings/ch19-patterns-and-matching/listing-19-02/output.txt}}
```

Để sửa lỗi, chúng ta có thể bỏ qua một hoặc nhiều giá trị trong tuple bằng `_` hoặc `..`, như bạn sẽ thấy trong mục [“Bỏ qua giá trị trong một Pattern”][ignoring-values-in-a-pattern]<!-- ignore -->. Nếu vấn đề là chúng ta có quá nhiều biến trong pattern, giải pháp là làm các kiểu khớp nhau bằng cách loại bỏ biến để số biến bằng số phần tử trong tuple.

### Biểu thức điều kiện `if let` {#conditional-if-let-expressions}

Ở Chương 6, chúng ta đã thảo luận cách dùng biểu thức `if let` chủ yếu như một cách ngắn hơn để viết tương đương của một `match` chỉ khớp một trường hợp. Tùy chọn, `if let` có thể có một `else` tương ứng chứa mã để chạy nếu pattern trong `if let` không khớp.

Listing 19-3 cho thấy cũng có thể trộn và khớp các biểu thức `if let`, `else if` và `else if let`. Làm vậy cho chúng ta linh hoạt hơn một biểu thức `match` trong đó chúng ta chỉ có thể biểu đạt một giá trị để so sánh với các pattern. Ngoài ra, Rust không yêu cầu các điều kiện trong một chuỗi các nhánh `if let`, `else if` và `else if let` phải liên quan đến nhau.

Mã trong Listing 19-3 xác định màu nào để làm nền dựa trên một loạt kiểm tra cho một số điều kiện. Với ví dụ này, chúng ta đã tạo các biến với giá trị được viết cứng mà một chương trình thực có thể nhận từ đầu vào của người dùng.

<Listing number="19-3" file-name="src/main.rs" caption="Trộn `if let`, `else if`, `else if let` và `else`">

```rust
{{#rustdoc_include ../listings/ch19-patterns-and-matching/listing-19-03/src/main.rs}}
```

</Listing>

Nếu người dùng chỉ định một màu yêu thích, màu đó được dùng làm nền. Nếu không có màu yêu thích nào được chỉ định và hôm nay là thứ Ba, màu nền là xanh lá. Ngược lại, nếu người dùng chỉ định tuổi của họ dưới dạng chuỗi và chúng ta có thể phân tích nó thành một số thành công, màu là tím hoặc cam tùy thuộc vào giá trị của số. Nếu không điều kiện nào trong số này áp dụng, màu nền là xanh dương.

Cấu trúc điều kiện này cho phép chúng ta hỗ trợ các yêu cầu phức tạp. Với các giá trị được viết cứng chúng ta có ở đây, ví dụ này sẽ in `Using purple as the background color`.

Bạn có thể thấy `if let` cũng có thể đưa vào các biến mới che khuất các biến hiện có theo cùng cách các nhánh `match` làm: dòng `if let Ok(age) = age` đưa vào một biến `age` mới chứa giá trị bên trong variant `Ok`, che khuất biến `age` hiện có. Điều này nghĩa là chúng ta cần đặt điều kiện `if age > 30` trong khối đó: chúng ta không thể kết hợp hai điều kiện này thành `if let Ok(age) = age && age > 30`. `age` mới mà chúng ta muốn so sánh với 30 không hợp lệ cho đến khi phạm vi mới bắt đầu với dấu ngoặc nhọn.

Nhược điểm của việc dùng biểu thức `if let` là trình biên dịch không kiểm tra tính đầy đủ, trong khi với biểu thức `match` thì có. Nếu chúng ta bỏ khối `else` cuối cùng và do đó bỏ sót việc xử lý một số trường hợp, trình biên dịch sẽ không cảnh báo chúng ta về lỗi logic có thể có.

### Vòng lặp điều kiện `while let` {#while-let-conditional-loops}

Tương tự về cấu trúc với `if let`, vòng lặp điều kiện `while let` cho phép một vòng lặp `while` chạy chừng nào một pattern tiếp tục khớp. Trong Listing 19-4, chúng ta cho thấy một vòng lặp `while let` chờ các thông điệp được gửi giữa các thread, nhưng trong trường hợp này kiểm tra một `Result` thay vì một `Option`.

<Listing number="19-4" caption="Dùng vòng lặp `while let` để in các giá trị chừng nào `rx.recv()` trả về `Ok`">

```rust
{{#rustdoc_include ../listings/ch19-patterns-and-matching/listing-19-04/src/main.rs:here}}
```

</Listing>

Ví dụ này in `1`, `2` rồi `3`. Phương thức `recv` lấy thông điệp đầu tiên ra khỏi phía nhận của channel và trả về một `Ok(value)`. Khi chúng ta lần đầu thấy `recv` ở Chương 16, chúng ta đã unwrap lỗi trực tiếp, hoặc chúng ta tương tác với nó như một iterator bằng vòng lặp `for`. Tuy nhiên, như Listing 19-4 cho thấy, chúng ta cũng có thể dùng `while let`, vì phương thức `recv` trả về một `Ok` mỗi lần có thông điệp đến, chừng nào bên gửi còn tồn tại, rồi tạo ra một `Err` khi phía gửi ngắt kết nối.

### Vòng lặp `for` {#for-loops}

Trong một vòng lặp `for`, giá trị ngay sau từ khóa `for` là một pattern. Ví dụ, trong `for x in y`, `x` là pattern. Listing 19-5 minh họa cách dùng một pattern trong vòng lặp `for` để destructure, hay tách ra, một tuple như một phần của vòng lặp `for`.


<Listing number="19-5" caption="Dùng một pattern trong vòng lặp `for` để destructure một tuple">

```rust
{{#rustdoc_include ../listings/ch19-patterns-and-matching/listing-19-05/src/main.rs:here}}
```

</Listing>

Mã trong Listing 19-5 sẽ in ra như sau:


```console
{{#include ../listings/ch19-patterns-and-matching/listing-19-05/output.txt}}
```

Chúng ta điều hợp một iterator bằng phương thức `enumerate` để nó tạo ra một giá trị và chỉ số của giá trị đó, được đặt vào một tuple. Giá trị đầu tiên được tạo ra là tuple `(0, 'a')`. Khi giá trị này được khớp với pattern `(index, value)`, index sẽ là `0` và value sẽ là `'a'`, in ra dòng đầu tiên của kết quả.


### Tham số hàm {#function-parameters}

Tham số hàm cũng có thể là pattern. Mã trong Listing 19-6, khai báo một hàm tên `foo` nhận một tham số tên `x` kiểu `i32`, giờ hẳn đã trông quen thuộc.

<Listing number="19-6" caption="Một chữ ký hàm dùng pattern trong các tham số">

```rust
{{#rustdoc_include ../listings/ch19-patterns-and-matching/listing-19-06/src/main.rs:here}}
```

</Listing>

Phần `x` là một pattern! Như chúng ta đã làm với `let`, chúng ta có thể khớp một tuple trong các đối số của hàm với pattern. Listing 19-7 tách các giá trị trong một tuple khi chúng ta truyền nó cho một hàm.

<Listing number="19-7" file-name="src/main.rs" caption="Một hàm có các tham số destructure một tuple">

```rust
{{#rustdoc_include ../listings/ch19-patterns-and-matching/listing-19-07/src/main.rs}}
```

</Listing>

Mã này in `Current location: (3, 5)`. Các giá trị `&(3, 5)` khớp với pattern `&(x, y)`, nên `x` là giá trị `3` và `y` là giá trị `5`.

Chúng ta cũng có thể dùng pattern trong danh sách tham số của closure theo cùng cách như trong danh sách tham số của hàm vì closure tương tự hàm, như đã thảo luận ở Chương 13.

Đến đây, bạn đã thấy nhiều cách dùng pattern, nhưng pattern không hoạt động giống nhau ở mọi nơi chúng ta có thể dùng chúng. Ở một số nơi, pattern phải là irrefutable; trong các hoàn cảnh khác, chúng có thể là refutable. Chúng ta sẽ thảo luận hai khái niệm này tiếp theo.

[ignoring-values-in-a-pattern]: ch19-03-pattern-syntax.html#ignoring-values-in-a-pattern
