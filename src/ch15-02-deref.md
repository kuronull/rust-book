<!-- Old headings. Do not remove or links may break. -->

<a id="treating-smart-pointers-like-regular-references-with-the-deref-trait"></a>
<a id="treating-smart-pointers-like-regular-references-with-deref"></a>

## Xem con trỏ thông minh như tham chiếu thông thường {#treating-smart-pointers-like-regular-references}

Cài đặt trait `Deref` cho phép bạn tùy chỉnh hành vi của _toán tử giải tham chiếu (dereference operator)_ `*` (đừng nhầm với toán tử nhân hay toán tử glob). Bằng cách cài đặt `Deref` sao cho một con trỏ thông minh có thể được đối xử như một tham chiếu thông thường, bạn có thể viết mã hoạt động trên tham chiếu và dùng mã đó với cả con trỏ thông minh.

Trước tiên hãy xem toán tử giải tham chiếu hoạt động thế nào với tham chiếu thông thường. Sau đó, chúng ta sẽ thử định nghĩa một kiểu tùy chỉnh hoạt động giống `Box<T>` và xem vì sao toán tử giải tham chiếu không hoạt động như một tham chiếu trên kiểu mới định nghĩa của chúng ta. Chúng ta sẽ khám phá việc cài đặt trait `Deref` làm cho con trỏ thông minh có thể hoạt động theo những cách tương tự tham chiếu như thế nào. Sau đó, chúng ta sẽ xem tính năng deref coercion của Rust và cách nó cho phép chúng ta làm việc với tham chiếu hoặc con trỏ thông minh.

<!-- Old headings. Do not remove or links may break. -->

<a id="following-the-pointer-to-the-value-with-the-dereference-operator"></a>
<a id="following-the-pointer-to-the-value"></a>

### Lần theo tham chiếu đến giá trị {#following-the-reference-to-the-value}

Một tham chiếu thông thường là một loại con trỏ, và một cách để nghĩ về con trỏ là như một mũi tên đến một giá trị được lưu ở nơi khác. Trong Listing 15-6, chúng ta tạo một tham chiếu đến một giá trị `i32` rồi dùng toán tử giải tham chiếu để lần theo tham chiếu đến giá trị.

<Listing number="15-6" file-name="src/main.rs" caption="Dùng toán tử giải tham chiếu để lần theo một tham chiếu đến một giá trị `i32`">

```rust
{{#rustdoc_include ../listings/ch15-smart-pointers/listing-15-06/src/main.rs}}
```

</Listing>

Biến `x` chứa một giá trị `i32` là `5`. Chúng ta đặt `y` bằng một tham chiếu đến `x`. Chúng ta có thể khẳng định `x` bằng `5`. Tuy nhiên, nếu muốn khẳng định về giá trị trong `y`, chúng ta phải dùng `*y` để lần theo tham chiếu đến giá trị mà nó đang trỏ tới (do đó, _giải tham chiếu_) để trình biên dịch có thể so sánh giá trị thực. Một khi chúng ta giải tham chiếu `y`, chúng ta có quyền truy cập giá trị số nguyên mà `y` đang trỏ tới để có thể so sánh với `5`.

Nếu chúng ta cố viết `assert_eq!(5, y);` thay thế, chúng ta sẽ nhận lỗi biên dịch này:

```console
{{#include ../listings/ch15-smart-pointers/output-only-01-comparing-to-reference/output.txt}}
```

So sánh một số và một tham chiếu đến một số không được phép vì chúng là các kiểu khác nhau. Chúng ta phải dùng toán tử giải tham chiếu để lần theo tham chiếu đến giá trị mà nó đang trỏ tới.

### Dùng `Box<T>` như một tham chiếu {#using-box-like-a-reference}

Chúng ta có thể viết lại mã trong Listing 15-6 để dùng `Box<T>` thay vì tham chiếu; toán tử giải tham chiếu dùng trên `Box<T>` trong Listing 15-7 hoạt động theo cùng cách như toán tử giải tham chiếu dùng trên tham chiếu trong Listing 15-6.

<Listing number="15-7" file-name="src/main.rs" caption="Dùng toán tử giải tham chiếu trên một `Box<i32>`">

```rust
{{#rustdoc_include ../listings/ch15-smart-pointers/listing-15-07/src/main.rs}}
```

</Listing>

Điểm khác biệt chính giữa Listing 15-7 và Listing 15-6 là ở đây chúng ta đặt `y` là một instance của một box trỏ đến một giá trị đã sao chép của `x` thay vì một tham chiếu trỏ đến giá trị của `x`. Trong khẳng định cuối, chúng ta có thể dùng toán tử giải tham chiếu để lần theo con trỏ của box theo cùng cách như khi `y` là một tham chiếu. Tiếp theo, chúng ta sẽ khám phá điều gì đặc biệt về `Box<T>` cho phép chúng ta dùng toán tử giải tham chiếu bằng cách định nghĩa kiểu box của riêng chúng ta.

### Định nghĩa con trỏ thông minh của riêng chúng ta {#defining-our-own-smart-pointer}

Hãy xây dựng một kiểu bọc tương tự kiểu `Box<T>` do thư viện chuẩn cung cấp để trải nghiệm các kiểu con trỏ thông minh hoạt động khác tham chiếu thế nào theo mặc định. Sau đó, chúng ta sẽ xem cách thêm khả năng dùng toán tử giải tham chiếu.

> Lưu ý: Có một khác biệt lớn giữa kiểu `MyBox<T>` mà chúng ta sắp xây dựng và `Box<T>` thật: phiên bản của chúng ta sẽ không lưu dữ liệu trên heap. Chúng ta đang tập trung ví dụ này vào `Deref`, nên nơi dữ liệu thực sự được lưu ít quan trọng hơn hành vi giống con trỏ.

Kiểu `Box<T>` cuối cùng được định nghĩa là một tuple struct với một phần tử, nên Listing 15-8 định nghĩa một kiểu `MyBox<T>` theo cùng cách. Chúng ta cũng sẽ định nghĩa một hàm `new` để khớp với hàm `new` được định nghĩa trên `Box<T>`.

<Listing number="15-8" file-name="src/main.rs" caption="Định nghĩa một kiểu `MyBox<T>`">

```rust
{{#rustdoc_include ../listings/ch15-smart-pointers/listing-15-08/src/main.rs:here}}
```

</Listing>

Chúng ta định nghĩa một struct tên `MyBox` và khai báo một tham số generic `T` vì chúng ta muốn kiểu của mình chứa các giá trị thuộc bất kỳ kiểu nào. Kiểu `MyBox` là một tuple struct với một phần tử kiểu `T`. Hàm `MyBox::new` nhận một tham số kiểu `T` và trả về một instance `MyBox` chứa giá trị được truyền vào.

Hãy thử thêm hàm `main` trong Listing 15-7 vào Listing 15-8 và đổi nó để dùng kiểu `MyBox<T>` chúng ta đã định nghĩa thay vì `Box<T>`. Mã trong Listing 15-9 sẽ không biên dịch được, vì Rust không biết cách giải tham chiếu `MyBox`.

<Listing number="15-9" file-name="src/main.rs" caption="Cố dùng `MyBox<T>` theo cùng cách chúng ta dùng tham chiếu và `Box<T>`">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch15-smart-pointers/listing-15-09/src/main.rs:here}}
```

</Listing>

Đây là lỗi biên dịch kết quả:

```console
{{#include ../listings/ch15-smart-pointers/listing-15-09/output.txt}}
```

Kiểu `MyBox<T>` của chúng ta không thể được giải tham chiếu vì chúng ta chưa cài đặt khả năng đó trên kiểu của mình. Để cho phép giải tham chiếu bằng toán tử `*`, chúng ta cài đặt trait `Deref`.

<!-- Old headings. Do not remove or links may break. -->

<a id="treating-a-type-like-a-reference-by-implementing-the-deref-trait"></a>

### Cài đặt trait `Deref` {#implementing-the-deref-trait}

Như đã thảo luận trong [“Cài đặt một Trait trên một kiểu”][impl-trait]<!-- ignore --> ở Chương 10, để cài đặt một trait chúng ta cần cung cấp các cài đặt cho các phương thức bắt buộc của trait. Trait `Deref`, do thư viện chuẩn cung cấp, yêu cầu chúng ta cài đặt một phương thức tên `deref` mượn `self` và trả về một tham chiếu đến dữ liệu bên trong. Listing 15-10 chứa một cài đặt của `Deref` để thêm vào định nghĩa của `MyBox<T>`.

<Listing number="15-10" file-name="src/main.rs" caption="Cài đặt `Deref` trên `MyBox<T>`">

```rust
{{#rustdoc_include ../listings/ch15-smart-pointers/listing-15-10/src/main.rs:here}}
```

</Listing>

Cú pháp `type Target = T;` định nghĩa một associated type cho trait `Deref` dùng. Associated type là một cách hơi khác để khai báo một tham số generic, nhưng bạn chưa cần lo về chúng bây giờ; chúng ta sẽ đề cập chi tiết hơn ở Chương 20.

Chúng ta điền thân của phương thức `deref` bằng `&self.0` để `deref` trả về một tham chiếu đến giá trị chúng ta muốn truy cập bằng toán tử `*`; hãy nhớ từ [“Tạo các kiểu khác nhau bằng tuple struct”][tuple-structs]<!-- ignore --> ở Chương 5 rằng `.0` truy cập giá trị đầu tiên trong một tuple struct. Hàm `main` trong Listing 15-9 gọi `*` trên giá trị `MyBox<T>` giờ biên dịch được, và các khẳng định đạt!

Không có trait `Deref`, trình biên dịch chỉ có thể giải tham chiếu các tham chiếu `&`. Phương thức `deref` cho trình biên dịch khả năng lấy một giá trị thuộc bất kỳ kiểu nào cài đặt `Deref` và gọi phương thức `deref` để có được một tham chiếu mà nó biết cách giải tham chiếu.

Khi chúng ta nhập `*y` trong Listing 15-9, ở bên dưới Rust thực ra đã chạy mã này:

```rust,ignore
*(y.deref())
```

Rust thay thế toán tử `*` bằng một lời gọi phương thức `deref` rồi một phép giải tham chiếu thông thường để chúng ta không phải nghĩ về việc có cần gọi phương thức `deref` hay không. Tính năng này của Rust cho phép chúng ta viết mã hoạt động giống hệt nhau dù chúng ta có một tham chiếu thông thường hay một kiểu cài đặt `Deref`.

Lý do phương thức `deref` trả về một tham chiếu đến một giá trị, và phép giải tham chiếu thông thường bên ngoài dấu ngoặc đơn trong `*(y.deref())` vẫn cần thiết, liên quan đến hệ thống ownership. Nếu phương thức `deref` trả về giá trị trực tiếp thay vì một tham chiếu đến giá trị, giá trị sẽ bị move ra khỏi `self`. Chúng ta không muốn nhận ownership của giá trị bên trong `MyBox<T>` trong trường hợp này hay trong hầu hết các trường hợp chúng ta dùng toán tử giải tham chiếu.

Lưu ý rằng toán tử `*` được thay thế bằng một lời gọi phương thức `deref` rồi một lời gọi toán tử `*` chỉ một lần, mỗi lần chúng ta dùng `*` trong mã. Vì việc thay thế toán tử `*` không đệ quy vô hạn, chúng ta cuối cùng có dữ liệu kiểu `i32`, khớp với `5` trong `assert_eq!` trong Listing 15-9.

<!-- Old headings. Do not remove or links may break. -->

<a id="implicit-deref-coercions-with-functions-and-methods"></a>
<a id="using-deref-coercions-in-functions-and-methods"></a>

### Dùng Deref Coercion trong hàm và phương thức {#using-deref-coercion-in-functions-and-methods}

_Deref coercion_ chuyển một tham chiếu đến một kiểu cài đặt trait `Deref` thành một tham chiếu đến một kiểu khác. Ví dụ, deref coercion có thể chuyển `&String` thành `&str` vì `String` cài đặt trait `Deref` sao cho nó trả về `&str`. Deref coercion là một tiện ích Rust thực hiện trên các đối số của hàm và phương thức, và nó chỉ hoạt động trên các kiểu cài đặt trait `Deref`. Nó xảy ra tự động khi chúng ta truyền một tham chiếu đến giá trị của một kiểu cụ thể làm đối số cho một hàm hoặc phương thức không khớp với kiểu tham số trong định nghĩa hàm hoặc phương thức. Một chuỗi các lời gọi phương thức `deref` chuyển kiểu chúng ta cung cấp thành kiểu mà tham số cần.

Deref coercion được thêm vào Rust để các lập trình viên viết lời gọi hàm và phương thức không cần thêm nhiều tham chiếu và giải tham chiếu tường minh bằng `&` và `*`. Tính năng deref coercion cũng cho phép chúng ta viết nhiều mã hơn có thể hoạt động với cả tham chiếu hoặc con trỏ thông minh.

Để thấy deref coercion trong thực tế, hãy dùng kiểu `MyBox<T>` chúng ta đã định nghĩa trong Listing 15-8 cũng như cài đặt `Deref` chúng ta đã thêm trong Listing 15-10. Listing 15-11 cho thấy định nghĩa của một hàm có tham số là string slice.

<Listing number="15-11" file-name="src/main.rs" caption="Một hàm `hello` có tham số `name` kiểu `&str`">

```rust
{{#rustdoc_include ../listings/ch15-smart-pointers/listing-15-11/src/main.rs:here}}
```

</Listing>

Chúng ta có thể gọi hàm `hello` với một string slice làm đối số, chẳng hạn `hello("Rust");`. Deref coercion giúp có thể gọi `hello` với một tham chiếu đến một giá trị kiểu `MyBox<String>`, như trong Listing 15-12.

<Listing number="15-12" file-name="src/main.rs" caption="Gọi `hello` với một tham chiếu đến một giá trị `MyBox<String>`, hoạt động nhờ deref coercion">

```rust
{{#rustdoc_include ../listings/ch15-smart-pointers/listing-15-12/src/main.rs:here}}
```

</Listing>

Ở đây chúng ta đang gọi hàm `hello` với đối số `&m`, là một tham chiếu đến một giá trị `MyBox<String>`. Vì chúng ta đã cài đặt trait `Deref` trên `MyBox<T>` trong Listing 15-10, Rust có thể biến `&MyBox<String>` thành `&String` bằng cách gọi `deref`. Thư viện chuẩn cung cấp một cài đặt của `Deref` trên `String` trả về một string slice, và điều này có trong tài liệu API của `Deref`. Rust gọi `deref` lần nữa để biến `&String` thành `&str`, khớp với định nghĩa của hàm `hello`.

Nếu Rust không cài đặt deref coercion, chúng ta sẽ phải viết mã trong Listing 15-13 thay vì mã trong Listing 15-12 để gọi `hello` với một giá trị kiểu `&MyBox<String>`.

<Listing number="15-13" file-name="src/main.rs" caption="Mã chúng ta sẽ phải viết nếu Rust không có deref coercion">

```rust
{{#rustdoc_include ../listings/ch15-smart-pointers/listing-15-13/src/main.rs:here}}
```

</Listing>

`(*m)` giải tham chiếu `MyBox<String>` thành một `String`. Sau đó, `&` và `[..]` lấy một string slice của `String` bằng toàn bộ chuỗi để khớp với chữ ký của `hello`. Mã này không có deref coercion khó đọc, khó viết và khó hiểu hơn với tất cả các ký hiệu này. Deref coercion cho phép Rust xử lý các phép chuyển đổi này tự động cho chúng ta.

Khi trait `Deref` được định nghĩa cho các kiểu liên quan, Rust sẽ phân tích các kiểu và dùng `Deref::deref` bao nhiêu lần cần thiết để có được một tham chiếu khớp với kiểu của tham số. Số lần `Deref::deref` cần được chèn vào được giải quyết tại thời điểm biên dịch, nên không có hình phạt lúc chạy khi tận dụng deref coercion!

<!-- Old headings. Do not remove or links may break. -->

<a id="how-deref-coercion-interacts-with-mutability"></a>

### Xử lý Deref Coercion với tham chiếu khả biến {#handling-deref-coercion-with-mutable-references}

Tương tự cách bạn dùng trait `Deref` để ghi đè toán tử `*` trên các tham chiếu bất biến, bạn có thể dùng trait `DerefMut` để ghi đè toán tử `*` trên các tham chiếu khả biến.

Rust thực hiện deref coercion khi nó tìm thấy các kiểu và cài đặt trait trong ba trường hợp:

1. Từ `&T` sang `&U` khi `T: Deref<Target=U>`
2. Từ `&mut T` sang `&mut U` khi `T: DerefMut<Target=U>`
3. Từ `&mut T` sang `&U` khi `T: Deref<Target=U>`

Hai trường hợp đầu giống nhau ngoại trừ trường hợp thứ hai cài đặt tính khả biến. Trường hợp đầu nói rằng nếu bạn có một `&T`, và `T` cài đặt `Deref` sang một kiểu `U` nào đó, bạn có thể nhận một `&U` một cách trong suốt. Trường hợp thứ hai nói rằng cùng deref coercion xảy ra cho các tham chiếu khả biến.

Trường hợp thứ ba khó hơn: Rust cũng sẽ ép một tham chiếu khả biến thành một tham chiếu bất biến. Nhưng điều ngược lại _không_ thể: tham chiếu bất biến sẽ không bao giờ được ép thành tham chiếu khả biến. Do các quy tắc borrowing, nếu bạn có một tham chiếu khả biến, tham chiếu khả biến đó phải là tham chiếu duy nhất đến dữ liệu đó (nếu không, chương trình sẽ không biên dịch được). Chuyển một tham chiếu khả biến thành một tham chiếu bất biến sẽ không bao giờ phá vỡ các quy tắc borrowing. Chuyển một tham chiếu bất biến thành một tham chiếu khả biến sẽ đòi hỏi tham chiếu bất biến ban đầu là tham chiếu bất biến duy nhất đến dữ liệu đó, nhưng các quy tắc borrowing không đảm bảo điều đó. Do đó, Rust không thể giả định rằng việc chuyển một tham chiếu bất biến thành một tham chiếu khả biến là khả thi.

[impl-trait]: ch10-02-traits.html#implementing-a-trait-on-a-type
[tuple-structs]: ch05-01-defining-structs.html#creating-different-types-with-tuple-structs
