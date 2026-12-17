## Phương thức (Method) {#methods}

Phương thức tương tự hàm: chúng ta khai báo chúng bằng từ khóa `fn` và một cái tên, chúng có thể có tham số và giá trị trả về, và chúng chứa một số mã được chạy khi phương
thức được gọi từ nơi khác. Không giống hàm, phương thức được định nghĩa trong ngữ cảnh của một struct (hoặc một enum hoặc một trait object, mà chúng ta đề cập lần lượt
ở [Chương 6][enums]<!-- ignore --> và [Chương 18][trait-objects]<!-- ignore -->), và tham số đầu tiên của chúng luôn là `self`, đại diện cho instance của struct mà phương
thức đang được gọi trên đó.

<!-- Old headings. Do not remove or links may break. -->

<a id="defining-methods"></a>

### Cú pháp phương thức {#method-syntax}

Hãy đổi hàm `area` có một instance `Rectangle` làm tham số và thay vào đó tạo một phương thức `area` được định nghĩa trên struct `Rectangle`, như trong Listing 5-13.

<Listing number="5-13" file-name="src/main.rs" caption="Định nghĩa phương thức `area` trên struct `Rectangle`">

```rust
{{#rustdoc_include ../listings/ch05-using-structs-to-structure-related-data/listing-05-13/src/main.rs}}
```

</Listing>

Để định nghĩa hàm trong ngữ cảnh của `Rectangle`, chúng ta bắt đầu một khối `impl` (implementation - cài đặt) cho `Rectangle`. Mọi thứ trong khối `impl` này sẽ được gắn với kiểu
`Rectangle`. Sau đó, chúng ta chuyển hàm `area` vào trong dấu ngoặc nhọn của `impl` và đổi tham số đầu tiên (và trong trường hợp này, duy nhất) thành `self` trong chữ ký và ở
mọi nơi trong thân hàm. Trong `main`, nơi chúng ta gọi hàm `area` và truyền `rect1` làm đối số, chúng ta có thể dùng _cú pháp phương thức (method syntax)_ để gọi phương thức
`area` trên instance `Rectangle`. Cú pháp phương thức đi sau một instance: chúng ta thêm một dấu chấm theo sau là tên phương thức, dấu ngoặc đơn, và bất kỳ đối số nào.

Trong chữ ký của `area`, chúng ta dùng `&self` thay vì `rectangle: &Rectangle`. `&self` thực ra là viết tắt của `self: &Self`. Trong một khối `impl`, kiểu `Self` là một bí danh
cho kiểu mà khối `impl` dành cho. Phương thức phải có một tham số tên `self` kiểu `Self` làm tham số đầu tiên, nên Rust cho phép bạn viết tắt điều này bằng chỉ tên `self` ở
vị trí tham số đầu tiên. Lưu ý rằng chúng ta vẫn cần dùng `&` trước cách viết tắt `self` để cho biết phương thức này mượn instance `Self`, giống như chúng ta đã làm trong
`rectangle: &Rectangle`. Phương thức có thể nhận ownership của `self`, mượn `self` bất biến, như chúng ta đã làm ở đây, hoặc mượn `self` khả biến, giống như với bất kỳ tham số
nào khác.

Chúng ta chọn `&self` ở đây vì cùng lý do chúng ta dùng `&Rectangle` trong phiên bản hàm: chúng ta không muốn nhận ownership, và chúng ta chỉ muốn đọc dữ liệu trong struct, không
ghi vào nó. Nếu chúng ta muốn thay đổi instance mà chúng ta đã gọi phương thức trên đó như một phần của việc phương thức làm, chúng ta sẽ dùng `&mut self` làm tham số đầu tiên.
Có một phương thức nhận ownership của instance bằng cách chỉ dùng `self` làm tham số đầu tiên là hiếm; kỹ thuật này thường được dùng khi phương thức biến đổi `self` thành một thứ
khác và bạn muốn ngăn người gọi dùng instance gốc sau khi biến đổi.

Lý do chính để dùng phương thức thay vì hàm, ngoài việc cung cấp cú pháp phương thức và không phải lặp lại kiểu của `self` trong chữ ký của mọi phương thức, là để tổ chức. Chúng ta
đã đặt mọi thứ chúng ta có thể làm với một instance của một kiểu vào một khối `impl` thay vì bắt những người dùng mã của chúng ta trong tương lai phải tìm kiếm các khả năng của
`Rectangle` ở nhiều nơi khác nhau trong thư viện chúng ta cung cấp.

Lưu ý rằng chúng ta có thể chọn đặt cho một phương thức cùng tên với một trong các trường của struct. Ví dụ, chúng ta có thể định nghĩa một phương thức trên `Rectangle` cũng tên
là `width`:

<Listing file-name="src/main.rs">

```rust
{{#rustdoc_include ../listings/ch05-using-structs-to-structure-related-data/no-listing-06-method-field-interaction/src/main.rs:here}}
```

</Listing>

Ở đây, chúng ta chọn làm cho phương thức `width` trả về `true` nếu giá trị trong trường `width` của instance lớn hơn `0` và `false` nếu giá trị là `0`: chúng ta có thể dùng một
trường trong phương thức cùng tên cho bất kỳ mục đích nào. Trong `main`, khi chúng ta theo sau `rect1.width` bằng dấu ngoặc đơn, Rust biết chúng ta muốn nói đến phương thức
`width`. Khi chúng ta không dùng dấu ngoặc đơn, Rust biết chúng ta muốn nói đến trường `width`.

Thường, nhưng không phải luôn luôn, khi chúng ta đặt cho phương thức cùng tên với một trường, chúng ta muốn nó chỉ trả về giá trị trong trường và không làm gì khác. Các phương thức
như vậy được gọi là _getter_, và Rust không tự động cài đặt chúng cho các trường struct như một số ngôn ngữ khác. Getter hữu ích vì bạn có thể làm trường private nhưng phương thức
public và do đó cho phép truy cập chỉ đọc vào trường đó như một phần của API công khai của kiểu. Chúng ta sẽ thảo luận public và private là gì và cách chỉ định một trường hoặc
phương thức là public hay private ở [Chương 7][public]<!-- ignore -->.

> ### Toán tử `->` đâu rồi?
>
> Trong C và C++, hai toán tử khác nhau được dùng để gọi phương thức: bạn dùng `.` nếu gọi phương thức trực tiếp trên đối tượng và `->` nếu gọi phương thức trên một con trỏ tới đối
> tượng và cần giải tham chiếu con trỏ trước. Nói cách khác, nếu `object` là một con trỏ, `object->something()` tương tự `(*object).something()`.
>
> Rust không có toán tử tương đương `->`; thay vào đó, Rust có một tính năng gọi là _tham chiếu và giải tham chiếu tự động (automatic referencing and dereferencing)_. Gọi phương
> thức là một trong số ít nơi trong Rust có hành vi này.
>
> Đây là cách nó hoạt động: khi bạn gọi một phương thức bằng `object.something()`, Rust tự động thêm `&`, `&mut` hoặc `*` để `object` khớp với chữ ký của phương thức. Nói cách khác,
> những cách viết sau là như nhau:
>
> <!-- CAN'T EXTRACT SEE BUG https://github.com/rust-lang/mdBook/issues/1127 -->
>
> ```rust
> # #[derive(Debug,Copy,Clone)]
> # struct Point {
> #     x: f64,
> #     y: f64,
> # }
> #
> # impl Point {
> #    fn distance(&self, other: &Point) -> f64 {
> #        let x_squared = f64::powi(other.x - self.x, 2);
> #        let y_squared = f64::powi(other.y - self.y, 2);
> #
> #        f64::sqrt(x_squared + y_squared)
> #    }
> # }
> # let p1 = Point { x: 0.0, y: 0.0 };
> # let p2 = Point { x: 5.0, y: 6.5 };
> p1.distance(&p2);
> (&p1).distance(&p2);
> ```
>
> Cách đầu tiên trông gọn gàng hơn nhiều. Hành vi tham chiếu tự động này hoạt động vì phương thức có một bên nhận (receiver) rõ ràng—kiểu của `self`. Với receiver và tên của một
> phương thức, Rust có thể xác định chắc chắn phương thức đang đọc (`&self`), thay đổi (`&mut self`), hay tiêu thụ (`self`). Việc Rust làm cho borrowing ngầm định với receiver của
> phương thức là một phần lớn giúp ownership thân thiện trong thực tế.

### Phương thức với nhiều tham số hơn {#methods-with-more-parameters}

Hãy thực hành dùng phương thức bằng cách cài đặt phương thức thứ hai trên struct `Rectangle`. Lần này chúng ta muốn một instance của `Rectangle` nhận một instance khác của `Rectangle`
và trả về `true` nếu `Rectangle` thứ hai có thể nằm hoàn toàn trong `self` (`Rectangle` đầu tiên); nếu không, nó sẽ trả về `false`. Tức là, một khi chúng ta đã định nghĩa phương thức
`can_hold`, chúng ta muốn có thể viết chương trình trong Listing 5-14.

<Listing number="5-14" file-name="src/main.rs" caption="Dùng phương thức `can_hold` chưa được viết">

```rust,ignore
{{#rustdoc_include ../listings/ch05-using-structs-to-structure-related-data/listing-05-14/src/main.rs}}
```

</Listing>

Kết quả mong đợi sẽ trông như sau vì cả hai kích thước của `rect2` đều nhỏ hơn kích thước của `rect1`, nhưng `rect3` rộng hơn `rect1`:

```text
Can rect1 hold rect2? true
Can rect1 hold rect3? false
```

Chúng ta biết mình muốn định nghĩa một phương thức, nên nó sẽ nằm trong khối `impl Rectangle`. Tên phương thức sẽ là `can_hold`, và nó sẽ nhận một borrow bất biến của một `Rectangle`
khác làm tham số. Chúng ta có thể biết kiểu của tham số sẽ là gì bằng cách xem mã gọi phương thức: `rect1.can_hold(&rect2)` truyền vào `&rect2`, là một borrow bất biến đến `rect2`,
một instance của `Rectangle`. Điều này hợp lý vì chúng ta chỉ cần đọc `rect2` (thay vì ghi, nghĩa là chúng ta cần một borrow khả biến), và chúng ta muốn `main` giữ lại ownership của
`rect2` để có thể dùng lại nó sau khi gọi phương thức `can_hold`. Giá trị trả về của `can_hold` sẽ là một Boolean, và phần cài đặt sẽ kiểm tra xem chiều rộng và chiều cao của `self` có
lần lượt lớn hơn chiều rộng và chiều cao của `Rectangle` kia hay không. Hãy thêm phương thức `can_hold` mới vào khối `impl` từ Listing 5-13, như trong Listing 5-15.

<Listing number="5-15" file-name="src/main.rs" caption="Cài đặt phương thức `can_hold` trên `Rectangle` nhận một instance `Rectangle` khác làm tham số">

```rust
{{#rustdoc_include ../listings/ch05-using-structs-to-structure-related-data/listing-05-15/src/main.rs:here}}
```

</Listing>

Khi chạy mã này với hàm `main` trong Listing 5-14, chúng ta sẽ nhận được kết quả mong muốn. Phương thức có thể nhận nhiều tham số mà chúng ta thêm vào chữ ký sau tham số `self`, và các
tham số đó hoạt động giống như tham số trong hàm.

### Hàm liên kết (Associated Function) {#associated-functions}

Mọi hàm được định nghĩa trong một khối `impl` được gọi là _hàm liên kết (associated function)_ vì chúng gắn với kiểu được đặt tên sau `impl`. Chúng ta có thể định nghĩa các hàm liên kết không
có `self` làm tham số đầu tiên (và do đó không phải là phương thức) vì chúng không cần một instance của kiểu để làm việc. Chúng ta đã dùng một hàm như vậy: hàm `String::from` được định nghĩa
trên kiểu `String`.

Các hàm liên kết không phải là phương thức thường được dùng cho các hàm khởi tạo (constructor) sẽ trả về một instance mới của struct. Chúng thường được gọi là `new`, nhưng `new` không phải
là một tên đặc biệt và không được tích hợp sẵn vào ngôn ngữ. Ví dụ, chúng ta có thể chọn cung cấp một hàm liên kết tên `square` có một tham số kích thước và dùng nó làm cả chiều rộng lẫn chiều
cao, nhờ đó dễ tạo một `Rectangle` hình vuông hơn thay vì phải chỉ định cùng một giá trị hai lần:

<span class="filename">Tên file: src/main.rs</span>

```rust
{{#rustdoc_include ../listings/ch05-using-structs-to-structure-related-data/no-listing-03-associated-functions/src/main.rs:here}}
```

Các từ khóa `Self` trong kiểu trả về và trong thân hàm là bí danh cho kiểu xuất hiện sau từ khóa `impl`, trong trường hợp này là `Rectangle`.

Để gọi hàm liên kết này, chúng ta dùng cú pháp `::` với tên struct; `let sq = Rectangle::square(3);` là một ví dụ. Hàm này nằm trong không gian tên của struct: cú pháp `::` được dùng cho cả
hàm liên kết và không gian tên được tạo bởi module. Chúng ta sẽ thảo luận module ở [Chương 7][modules]<!-- ignore -->.

### Nhiều khối `impl` {#multiple-impl-blocks}

Mỗi struct được phép có nhiều khối `impl`. Ví dụ, Listing 5-15 tương đương với mã trong Listing 5-16, trong đó mỗi phương thức nằm trong khối `impl` riêng của nó.

<Listing number="5-16" caption="Viết lại Listing 5-15 dùng nhiều khối `impl`">

```rust
{{#rustdoc_include ../listings/ch05-using-structs-to-structure-related-data/listing-05-16/src/main.rs:here}}
```

</Listing>

Ở đây không có lý do gì để tách các phương thức này thành nhiều khối `impl`, nhưng đây là cú pháp hợp lệ. Chúng ta sẽ thấy một trường hợp mà nhiều khối `impl` hữu ích ở Chương 10, nơi chúng ta
thảo luận kiểu generic và trait.

## Tóm tắt {#summary}

Struct cho phép bạn tạo các kiểu tùy chỉnh có ý nghĩa với miền của bạn. Bằng cách dùng struct, bạn có thể giữ các mẩu dữ liệu liên quan được kết nối với nhau và đặt tên cho từng mẩu để mã của bạn
rõ ràng. Trong các khối `impl`, bạn có thể định nghĩa các hàm gắn với kiểu của mình, và phương thức là một loại hàm liên kết cho phép bạn chỉ định hành vi mà các instance của struct có.

Nhưng struct không phải là cách duy nhất bạn có thể tạo kiểu tùy chỉnh: hãy chuyển sang tính năng enum của Rust để thêm một công cụ khác vào bộ đồ nghề của bạn.

[enums]: ch06-00-enums.html
[trait-objects]: ch18-02-trait-objects.md
[public]: ch07-03-paths-for-referring-to-an-item-in-the-module-tree.html#exposing-paths-with-the-pub-keyword
[modules]: ch07-02-defining-modules-to-control-scope-and-privacy.html
