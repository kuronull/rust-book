## Kiểu nâng cao {#advanced-types}

Hệ thống kiểu của Rust có một số tính năng mà chúng ta đã đề cập nhưng chưa thảo luận. Chúng ta sẽ bắt đầu bằng việc thảo luận newtype nói chung khi xem xét vì sao chúng hữu ích như các kiểu. Sau đó, chúng ta sẽ chuyển sang bí danh kiểu (type alias), một tính năng tương tự newtype nhưng với ngữ nghĩa hơi khác. Chúng ta cũng sẽ thảo luận kiểu `!` và các kiểu có kích thước động.

<!-- Old headings. Do not remove or links may break. -->

<a id="using-the-newtype-pattern-for-type-safety-and-abstraction"></a>

### An toàn kiểu và Abstraction với mẫu Newtype {#type-safety-and-abstraction-with-the-newtype-pattern}

Mục này giả định bạn đã đọc mục trước [“Cài đặt Trait bên ngoài với mẫu Newtype”][newtype]<!-- ignore -->. Mẫu newtype cũng hữu ích cho các tác vụ ngoài những gì chúng ta đã thảo luận cho đến giờ, bao gồm việc thực thi tĩnh rằng các giá trị không bao giờ bị nhầm lẫn và chỉ ra đơn vị của một giá trị. Bạn đã thấy một ví dụ dùng newtype để chỉ ra đơn vị trong Listing 20-16: hãy nhớ rằng các struct `Millimeters` và `Meters` bọc các giá trị `u32` trong một newtype. Nếu chúng ta viết một hàm có tham số kiểu `Millimeters`, chúng ta sẽ không thể biên dịch một chương trình vô tình cố gọi hàm đó với một giá trị kiểu `Meters` hoặc một `u32` thường.

Chúng ta cũng có thể dùng mẫu newtype để trừu tượng hóa một số chi tiết cài đặt của một kiểu: kiểu mới có thể phơi bày một API công khai khác với API của kiểu bên trong riêng tư.

Newtype cũng có thể ẩn cài đặt bên trong. Ví dụ, chúng ta có thể cung cấp một kiểu `People` để bọc một `HashMap<i32, String>` lưu ID của một người gắn với tên của họ. Mã dùng `People` sẽ chỉ tương tác với API công khai chúng ta cung cấp, chẳng hạn một phương thức để thêm một chuỗi tên vào tập hợp `People`; mã đó sẽ không cần biết rằng chúng ta gán một ID `i32` cho các tên ở bên trong. Mẫu newtype là một cách nhẹ để đạt được tính đóng gói nhằm ẩn chi tiết cài đặt, mà chúng ta đã thảo luận trong mục [“Đóng gói ẩn chi tiết cài đặt”][encapsulation-that-hides-implementation-details]<!-- ignore --> ở Chương 18.

<!-- Old headings. Do not remove or links may break. -->

<a id="creating-type-synonyms-with-type-aliases"></a>

### Từ đồng nghĩa kiểu và Type Alias {#type-synonyms-and-type-aliases}

Rust cung cấp khả năng khai báo một _type alias_ (bí danh kiểu) để đặt cho một kiểu hiện có một tên khác. Cho việc này chúng ta dùng từ khóa `type`. Ví dụ, chúng ta có thể tạo bí danh `Kilometers` cho `i32` như sau:

```rust
{{#rustdoc_include ../listings/ch20-advanced-features/no-listing-04-kilometers-alias/src/main.rs:here}}
```

Bây giờ bí danh `Kilometers` là một _từ đồng nghĩa_ của `i32`; không như các kiểu `Millimeters` và `Meters` chúng ta tạo trong Listing 20-16, `Kilometers` không phải là một kiểu mới, riêng biệt. Các giá trị có kiểu `Kilometers` sẽ được đối xử giống các giá trị kiểu `i32`:

```rust
{{#rustdoc_include ../listings/ch20-advanced-features/no-listing-04-kilometers-alias/src/main.rs:there}}
```

Vì `Kilometers` và `i32` là cùng một kiểu, chúng ta có thể cộng các giá trị của cả hai kiểu và có thể truyền các giá trị `Kilometers` cho các hàm nhận tham số `i32`. Tuy nhiên, dùng phương pháp này, chúng ta không có được các lợi ích kiểm tra kiểu mà chúng ta có từ mẫu newtype đã thảo luận ở trên. Nói cách khác, nếu chúng ta nhầm lẫn các giá trị `Kilometers` và `i32` ở đâu đó, trình biên dịch sẽ không báo lỗi cho chúng ta.

Trường hợp sử dụng chính của từ đồng nghĩa kiểu là giảm sự lặp lại. Ví dụ, chúng ta có thể có một kiểu dài như thế này:

```rust,ignore
Box<dyn Fn() + Send + 'static>
```

Viết kiểu dài này trong các chữ ký hàm và như các chú thích kiểu khắp mã có thể tẻ nhạt và dễ sai sót. Hãy tưởng tượng có một dự án đầy mã như trong Listing 20-25.

<Listing number="20-25" caption="Dùng một kiểu dài ở nhiều nơi">

```rust
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-25/src/main.rs:here}}
```

</Listing>

Một type alias làm mã này dễ quản lý hơn bằng cách giảm sự lặp lại. Trong Listing 20-26, chúng ta đã đưa vào một bí danh tên `Thunk` cho kiểu dài dòng và có thể thay thế tất cả các chỗ dùng kiểu bằng bí danh ngắn hơn `Thunk`.

<Listing number="20-26" caption="Đưa vào một type alias, `Thunk`, để giảm sự lặp lại">

```rust
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-26/src/main.rs:here}}
```

</Listing>

Mã này dễ đọc và viết hơn nhiều! Chọn một cái tên có ý nghĩa cho một type alias cũng có thể giúp truyền đạt ý định của bạn (_thunk_ là một từ chỉ mã sẽ được đánh giá vào lúc sau, nên đó là một cái tên phù hợp cho một closure được lưu trữ).

Type alias cũng thường được dùng với kiểu `Result<T, E>` để giảm sự lặp lại. Hãy xét module `std::io` trong thư viện chuẩn. Các thao tác I/O thường trả về một `Result<T, E>` để xử lý các tình huống khi thao tác không hoạt động được. Thư viện này có một struct `std::io::Error` biểu diễn tất cả các lỗi I/O khả dĩ. Nhiều hàm trong `std::io` sẽ trả về `Result<T, E>` với `E` là `std::io::Error`, chẳng hạn các hàm này trong trait `Write`:

```rust,noplayground
{{#rustdoc_include ../listings/ch20-advanced-features/no-listing-05-write-trait/src/lib.rs}}
```

`Result<..., Error>` được lặp lại rất nhiều. Do đó, `std::io` có khai báo type alias này:

```rust,noplayground
{{#rustdoc_include ../listings/ch20-advanced-features/no-listing-06-result-alias/src/lib.rs:here}}
```

Vì khai báo này nằm trong module `std::io`, chúng ta có thể dùng bí danh đầy đủ điều kiện `std::io::Result<T>`; tức là một `Result<T, E>` với `E` được điền là `std::io::Error`. Các chữ ký hàm của trait `Write` cuối cùng trông như thế này:

```rust,noplayground
{{#rustdoc_include ../listings/ch20-advanced-features/no-listing-06-result-alias/src/lib.rs:there}}
```

Type alias giúp theo hai cách: nó làm mã dễ viết hơn _và_ nó cho chúng ta một giao diện nhất quán trên toàn bộ `std::io`. Vì nó là một bí danh, nó chỉ là một `Result<T, E>` khác, nghĩa là chúng ta có thể dùng bất kỳ phương thức nào hoạt động trên `Result<T, E>` với nó, cũng như cú pháp đặc biệt như toán tử `?`.

### Kiểu Never không bao giờ trả về {#the-never-type-that-never-returns}

Rust có một kiểu đặc biệt tên `!` được biết trong thuật ngữ lý thuyết kiểu là _kiểu rỗng (empty type)_ vì nó không có giá trị. Chúng ta thích gọi nó là _kiểu never_ vì nó thế chỗ kiểu trả về khi một hàm sẽ không bao giờ trả về. Đây là một ví dụ:

```rust,noplayground
{{#rustdoc_include ../listings/ch20-advanced-features/no-listing-07-never-type/src/lib.rs:here}}
```

Mã này được đọc là “hàm `bar` trả về never.” Các hàm trả về never được gọi là _hàm phân kỳ (diverging function)_. Chúng ta không thể tạo giá trị của kiểu `!`, nên `bar` không bao giờ có thể trả về.

Nhưng một kiểu mà bạn không bao giờ có thể tạo giá trị thì có ích gì? Hãy nhớ mã từ Listing 2-5, một phần của trò chơi đoán số; chúng ta đã tái hiện một chút của nó ở đây trong Listing 20-27.

<Listing number="20-27" caption="Một `match` với một nhánh kết thúc bằng `continue`">

```rust,ignore
{{#rustdoc_include ../listings/ch02-guessing-game-tutorial/listing-02-05/src/main.rs:ch19}}
```

</Listing>

Lúc đó, chúng ta đã bỏ qua một số chi tiết trong mã này. Trong mục [“Cấu trúc điều khiển luồng `match`”][the-match-control-flow-construct]<!-- ignore --> ở Chương 6, chúng ta đã thảo luận rằng các nhánh `match` đều phải trả về cùng một kiểu. Vì vậy, ví dụ, mã sau không hoạt động:

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch20-advanced-features/no-listing-08-match-arms-different-types/src/main.rs:here}}
```

Kiểu của `guess` trong mã này sẽ phải là một số nguyên _và_ một chuỗi, và Rust yêu cầu `guess` chỉ có một kiểu. Vậy, `continue` trả về gì? Làm sao chúng ta được phép trả về một `u32` từ một nhánh và có một nhánh khác kết thúc bằng `continue` trong Listing 20-27?

Như bạn có thể đã đoán, `continue` có một giá trị `!`. Tức là, khi Rust tính kiểu của `guess`, nó xem xét cả hai nhánh match, nhánh trước có giá trị `u32` và nhánh sau có giá trị `!`. Vì `!` không bao giờ có thể có giá trị, Rust quyết định rằng kiểu của `guess` là `u32`.

Cách mô tả chính thức hành vi này là các biểu thức kiểu `!` có thể được ép (coerce) thành bất kỳ kiểu nào khác. Chúng ta được phép kết thúc nhánh `match` này bằng `continue` vì `continue` không trả về giá trị; thay vào đó, nó chuyển điều khiển về đầu vòng lặp, nên trong trường hợp `Err`, chúng ta không bao giờ gán giá trị cho `guess`.

Kiểu never cũng hữu ích với macro `panic!`. Hãy nhớ hàm `unwrap` mà chúng ta gọi trên các giá trị `Option<T>` để tạo ra một giá trị hoặc panic với định nghĩa này:

```rust,ignore
{{#rustdoc_include ../listings/ch20-advanced-features/no-listing-09-unwrap-definition/src/lib.rs:here}}
```

Trong mã này, điều tương tự xảy ra như trong `match` ở Listing 20-27: Rust thấy `val` có kiểu `T` và `panic!` có kiểu `!`, nên kết quả của toàn bộ biểu thức `match` là `T`. Mã này hoạt động vì `panic!` không tạo ra giá trị; nó kết thúc chương trình. Trong trường hợp `None`, chúng ta sẽ không trả về giá trị từ `unwrap`, nên mã này hợp lệ.

Một biểu thức cuối cùng có kiểu `!` là một vòng lặp:

```rust,ignore
{{#rustdoc_include ../listings/ch20-advanced-features/no-listing-10-loop-returns-never/src/main.rs:here}}
```

Ở đây, vòng lặp không bao giờ kết thúc, nên `!` là kiểu của biểu thức. Tuy nhiên, điều này sẽ không đúng nếu chúng ta bao gồm một `break`, vì vòng lặp sẽ kết thúc khi nó tới `break`.

### Kiểu có kích thước động và trait `Sized` {#dynamically-sized-types-and-the-sized-trait}

Rust cần biết một số chi tiết nhất định về các kiểu của nó, chẳng hạn cần cấp phát bao nhiêu không gian cho một giá trị của một kiểu cụ thể. Điều này để lại một góc của hệ thống kiểu hơi khó hiểu lúc đầu: khái niệm _kiểu có kích thước động (dynamically sized types)_. Đôi khi được gọi là _DST_ hoặc _kiểu không có kích thước (unsized types)_, các kiểu này cho phép chúng ta viết mã dùng các giá trị mà kích thước chỉ có thể biết lúc chạy.

Hãy đào sâu vào chi tiết của một kiểu có kích thước động tên `str`, mà chúng ta đã dùng xuyên suốt cuốn sách. Đúng vậy, không phải `&str`, mà chính `str` đứng riêng, là một DST. Trong nhiều trường hợp, chẳng hạn khi lưu văn bản do người dùng nhập, chúng ta không thể biết chuỗi dài bao nhiêu cho đến lúc chạy. Điều đó nghĩa là chúng ta không thể tạo một biến kiểu `str`, cũng không thể nhận một đối số kiểu `str`. Hãy xét mã sau, không hoạt động:

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch20-advanced-features/no-listing-11-cant-create-str/src/main.rs:here}}
```

Rust cần biết cần cấp phát bao nhiêu bộ nhớ cho bất kỳ giá trị nào của một kiểu cụ thể, và tất cả các giá trị của một kiểu phải dùng cùng một lượng bộ nhớ. Nếu Rust cho phép chúng ta viết mã này, hai giá trị `str` này sẽ cần chiếm cùng một lượng không gian. Nhưng chúng có độ dài khác nhau: `s1` cần 12 byte lưu trữ và `s2` cần 15. Đây là lý do không thể tạo một biến chứa một kiểu có kích thước động.

Vậy chúng ta làm gì? Trong trường hợp này, bạn đã biết câu trả lời: chúng ta làm kiểu của `s1` và `s2` là string slice (`&str`) thay vì `str`. Hãy nhớ từ mục [“String Slice”][string-slices]<!-- ignore --> ở Chương 4 rằng cấu trúc dữ liệu slice chỉ lưu vị trí bắt đầu và độ dài của slice. Vì vậy, dù `&T` là một giá trị duy nhất lưu địa chỉ bộ nhớ nơi `T` nằm, một string slice là _hai_ giá trị: địa chỉ của `str` và độ dài của nó. Do đó, chúng ta có thể biết kích thước của một giá trị string slice tại thời điểm biên dịch: nó gấp đôi độ dài của một `usize`. Tức là, chúng ta luôn biết kích thước của một string slice, bất kể chuỗi nó tham chiếu dài bao nhiêu. Nhìn chung, đây là cách các kiểu có kích thước động được dùng trong Rust: chúng có thêm một chút metadata lưu kích thước của thông tin động. Quy tắc vàng của các kiểu có kích thước động là chúng ta luôn phải đặt các giá trị của kiểu có kích thước động đằng sau một loại con trỏ nào đó.

Chúng ta có thể kết hợp `str` với mọi loại con trỏ: ví dụ, `Box<str>` hoặc `Rc<str>`. Thực tế, bạn đã thấy điều này trước đây nhưng với một kiểu có kích thước động khác: trait. Mỗi trait là một kiểu có kích thước động mà chúng ta có thể tham chiếu bằng cách dùng tên của trait. Trong mục [“Dùng Trait Object để trừu tượng hóa hành vi chung”][using-trait-objects-to-abstract-over-shared-behavior]<!-- ignore --> ở Chương 18, chúng ta đã đề cập rằng để dùng trait như trait object, chúng ta phải đặt chúng đằng sau một con trỏ, chẳng hạn `&dyn Trait` hoặc `Box<dyn Trait>` (`Rc<dyn Trait>` cũng được).

Để làm việc với DST, Rust cung cấp trait `Sized` để xác định liệu kích thước của một kiểu có được biết tại thời điểm biên dịch hay không. Trait này được tự động cài đặt cho mọi thứ mà kích thước được biết tại thời điểm biên dịch. Ngoài ra, Rust ngầm thêm một ràng buộc `Sized` vào mọi hàm generic. Tức là, một định nghĩa hàm generic như thế này:

```rust,ignore
{{#rustdoc_include ../listings/ch20-advanced-features/no-listing-12-generic-fn-definition/src/lib.rs}}
```

thực sự được xử lý như thể chúng ta đã viết như thế này:

```rust,ignore
{{#rustdoc_include ../listings/ch20-advanced-features/no-listing-13-generic-implicit-sized-bound/src/lib.rs}}
```

Theo mặc định, các hàm generic sẽ chỉ hoạt động trên các kiểu có kích thước đã biết tại thời điểm biên dịch. Tuy nhiên, bạn có thể dùng cú pháp đặc biệt sau để nới lỏng hạn chế này:

```rust,ignore
{{#rustdoc_include ../listings/ch20-advanced-features/no-listing-14-generic-maybe-sized/src/lib.rs}}
```

Một trait bound trên `?Sized` nghĩa là “`T` có thể hoặc không là `Sized`,” và ký hiệu này ghi đè mặc định rằng các kiểu generic phải có kích thước đã biết tại thời điểm biên dịch. Cú pháp `?Trait` với ý nghĩa này chỉ có sẵn cho `Sized`, không phải bất kỳ trait nào khác.

Cũng lưu ý rằng chúng ta đã đổi kiểu của tham số `t` từ `T` thành `&T`. Vì kiểu có thể không phải `Sized`, chúng ta cần dùng nó đằng sau một loại con trỏ nào đó. Trong trường hợp này, chúng ta đã chọn một tham chiếu.

Tiếp theo, chúng ta sẽ nói về hàm và closure!

[encapsulation-that-hides-implementation-details]: ch18-01-what-is-oo.html#encapsulation-that-hides-implementation-details
[string-slices]: ch04-03-slices.html#string-slices
[the-match-control-flow-construct]: ch06-02-match.html#the-match-control-flow-construct
[using-trait-objects-to-abstract-over-shared-behavior]: ch18-02-trait-objects.html#using-trait-objects-to-abstract-over-shared-behavior
[newtype]: ch20-02-advanced-traits.html#implementing-external-traits-with-the-newtype-pattern
