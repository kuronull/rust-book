## Định nghĩa và khởi tạo struct {#defining-and-instantiating-structs}

Struct tương tự tuple, đã thảo luận ở mục [“Kiểu Tuple”][tuples]<!-- ignore -->, ở chỗ cả hai đều chứa nhiều giá trị
liên quan. Giống tuple, các phần của một struct có thể có kiểu khác nhau. Không giống tuple, trong struct bạn sẽ đặt tên
cho từng mẩu dữ liệu để rõ ràng các giá trị có ý nghĩa gì. Việc thêm các tên này nghĩa là struct linh hoạt hơn tuple:
bạn không phải dựa vào thứ tự của dữ liệu để chỉ định hoặc truy cập các giá trị của một thể hiện (instance).

Để định nghĩa một struct, chúng ta nhập từ khóa `struct` và đặt tên cho toàn bộ struct. Tên của struct nên mô tả ý nghĩa
của các mẩu dữ liệu được nhóm lại với nhau. Sau đó, bên trong dấu ngoặc nhọn, chúng ta định nghĩa tên và kiểu của các mẩu
dữ liệu, mà chúng ta gọi là các _trường (field)_. Ví dụ, Listing 5-1 cho thấy một struct lưu thông tin về một tài khoản
người dùng.

<Listing number="5-1" file-name="src/main.rs" caption="Định nghĩa struct `User`">

```rust
{{#rustdoc_include ../listings/ch05-using-structs-to-structure-related-data/listing-05-01/src/main.rs:here}}
```

</Listing>

Để dùng một struct sau khi định nghĩa, chúng ta tạo một _instance_ của struct đó bằng cách chỉ định giá trị cụ thể cho
từng trường. Chúng ta tạo một instance bằng cách nêu tên của struct rồi thêm dấu ngoặc nhọn chứa các cặp _`key: value`_,
trong đó các key là tên của các trường và các value là dữ liệu chúng ta muốn lưu trong các trường đó. Chúng ta không cần
chỉ định các trường theo cùng thứ tự mà chúng ta khai báo trong struct. Nói cách khác, định nghĩa struct giống như một
khuôn mẫu tổng quát cho kiểu, và các instance điền vào khuôn mẫu đó bằng dữ liệu cụ thể để tạo ra các giá trị của kiểu.
Ví dụ, chúng ta có thể khai báo một người dùng cụ thể như trong Listing 5-2.

<Listing number="5-2" file-name="src/main.rs" caption="Tạo một instance của struct `User`">

```rust
{{#rustdoc_include ../listings/ch05-using-structs-to-structure-related-data/listing-05-02/src/main.rs:here}}
```

</Listing>

Để lấy một giá trị cụ thể từ một struct, chúng ta dùng ký hiệu dấu chấm. Ví dụ, để truy cập địa chỉ email của người dùng
này, chúng ta dùng `user1.email`. Nếu instance là khả biến, chúng ta có thể thay đổi một giá trị bằng cách dùng ký hiệu
dấu chấm và gán vào một trường cụ thể. Listing 5-3 cho thấy cách thay đổi giá trị trong trường `email` của một instance
`User` khả biến.

<Listing number="5-3" file-name="src/main.rs" caption="Thay đổi giá trị trong trường `email` của một instance `User`">

```rust
{{#rustdoc_include ../listings/ch05-using-structs-to-structure-related-data/listing-05-03/src/main.rs:here}}
```

</Listing>

Lưu ý rằng toàn bộ instance phải khả biến; Rust không cho phép chúng ta chỉ đánh dấu một số trường là khả biến. Như với
bất kỳ biểu thức nào, chúng ta có thể tạo một instance mới của struct làm biểu thức cuối cùng trong thân hàm để trả về
ngầm instance mới đó.

Listing 5-4 cho thấy hàm `build_user` trả về một instance `User` với email và username được cung cấp. Trường `active` nhận
giá trị `true`, và `sign_in_count` nhận giá trị `1`.

<Listing number="5-4" file-name="src/main.rs" caption="Hàm `build_user` nhận một email và username và trả về một instance `User`">

```rust
{{#rustdoc_include ../listings/ch05-using-structs-to-structure-related-data/listing-05-04/src/main.rs:here}}
```

</Listing>

Việc đặt tên tham số hàm giống tên các trường của struct là hợp lý, nhưng phải lặp lại tên các trường và biến `email` và
`username` hơi tẻ nhạt. Nếu struct có nhiều trường hơn, việc lặp lại từng tên sẽ còn khó chịu hơn. May mắn là có một cách
viết tắt tiện lợi!

<!-- Old headings. Do not remove or links may break. -->

<a id="using-the-field-init-shorthand-when-variables-and-fields-have-the-same-name"></a>

### Dùng cú pháp viết tắt khởi tạo trường {#using-the-field-init-shorthand}

Vì tên tham số và tên trường struct giống hệt nhau trong Listing 5-4, chúng ta có thể dùng cú pháp _viết tắt khởi tạo
trường (field init shorthand)_ để viết lại `build_user` sao cho nó hoạt động y hệt nhưng không có sự lặp lại của `username`
và `email`, như trong Listing 5-5.

<Listing number="5-5" file-name="src/main.rs" caption="Hàm `build_user` dùng cú pháp viết tắt khởi tạo trường vì các tham số `username` và `email` có cùng tên với các trường struct">

```rust
{{#rustdoc_include ../listings/ch05-using-structs-to-structure-related-data/listing-05-05/src/main.rs:here}}
```

</Listing>

Ở đây, chúng ta đang tạo một instance mới của struct `User`, có một trường tên `email`. Chúng ta muốn đặt giá trị của
trường `email` bằng giá trị trong tham số `email` của hàm `build_user`. Vì trường `email` và tham số `email` có cùng tên,
chúng ta chỉ cần viết `email` thay vì `email: email`.

<!-- Old headings. Do not remove or links may break. -->

<a id="creating-instances-from-other-instances-with-struct-update-syntax"></a>

### Tạo instance bằng cú pháp cập nhật struct {#creating-instances-with-struct-update-syntax}

Việc tạo một instance mới của struct bao gồm hầu hết các giá trị từ một instance khác cùng kiểu, nhưng thay đổi một số giá
trị, thường rất hữu ích. Bạn có thể làm điều này bằng cú pháp cập nhật struct (struct update syntax).

Trước tiên, trong Listing 5-6 chúng ta cho thấy cách tạo một instance `User` mới trong `user2` theo cách thông thường, không
dùng cú pháp cập nhật. Chúng ta đặt giá trị mới cho `email` nhưng ngoài ra dùng các giá trị giống như từ `user1` mà chúng ta
đã tạo trong Listing 5-2.

<Listing number="5-6" file-name="src/main.rs" caption="Tạo một instance `User` mới dùng tất cả giá trị từ `user1` trừ một giá trị">

```rust
{{#rustdoc_include ../listings/ch05-using-structs-to-structure-related-data/listing-05-06/src/main.rs:here}}
```

</Listing>

Dùng cú pháp cập nhật struct, chúng ta có thể đạt cùng hiệu quả với ít mã hơn, như trong Listing 5-7. Cú pháp `..` chỉ định
rằng các trường còn lại không được đặt tường minh sẽ có cùng giá trị với các trường trong instance đã cho.

<Listing number="5-7" file-name="src/main.rs" caption="Dùng cú pháp cập nhật struct để đặt giá trị `email` mới cho một instance `User` nhưng dùng phần còn lại của các giá trị từ `user1`">

```rust
{{#rustdoc_include ../listings/ch05-using-structs-to-structure-related-data/listing-05-07/src/main.rs:here}}
```

</Listing>

Mã trong Listing 5-7 cũng tạo một instance trong `user2` có giá trị `email` khác nhưng có cùng giá trị cho các trường
`username`, `active` và `sign_in_count` từ `user1`. `..user1` phải đặt ở cuối để chỉ định rằng bất kỳ trường còn lại nào sẽ
lấy giá trị từ các trường tương ứng trong `user1`, nhưng chúng ta có thể chọn chỉ định giá trị cho bao nhiêu trường tùy ý theo
bất kỳ thứ tự nào, bất kể thứ tự các trường trong định nghĩa của struct.

Lưu ý rằng cú pháp cập nhật struct dùng `=` như một phép gán; điều này là do nó move dữ liệu, giống như chúng ta đã thấy ở mục
[“Biến và dữ liệu tương tác bằng Move”][move]<!-- ignore -->. Trong ví dụ này, chúng ta không thể dùng `user1` sau khi tạo
`user2` vì `String` trong trường `username` của `user1` đã bị move vào `user2`. Nếu chúng ta đã đưa cho `user2` các giá trị
`String` mới cho cả `email` và `username`, và do đó chỉ dùng các giá trị `active` và `sign_in_count` từ `user1`, thì `user1`
vẫn hợp lệ sau khi tạo `user2`. Cả `active` và `sign_in_count` đều là các kiểu cài đặt trait `Copy`, nên hành vi chúng ta đã thảo
luận ở mục [“Dữ liệu chỉ có trên stack: Copy”][copy]<!-- ignore --> sẽ áp dụng. Chúng ta cũng vẫn có thể dùng `user1.email` trong ví
dụ này, vì giá trị của nó không bị move ra khỏi `user1`.

<!-- Old headings. Do not remove or links may break. -->

<a id="using-tuple-structs-without-named-fields-to-create-different-types"></a>

### Tạo các kiểu khác nhau bằng tuple struct {#creating-different-types-with-tuple-structs}

Rust cũng hỗ trợ các struct trông giống tuple, gọi là _tuple struct_. Tuple struct có thêm ý nghĩa do tên struct cung cấp nhưng
không có tên gắn với các trường của chúng; thay vào đó, chúng chỉ có kiểu của các trường. Tuple struct hữu ích khi bạn muốn đặt
tên cho cả tuple và biến tuple thành một kiểu khác với các tuple khác, và khi việc đặt tên cho từng trường như trong struct thông
thường sẽ dài dòng hoặc thừa.

Để định nghĩa một tuple struct, hãy bắt đầu với từ khóa `struct` và tên struct theo sau là các kiểu trong tuple. Ví dụ, ở đây
chúng ta định nghĩa và dùng hai tuple struct tên `Color` và `Point`:

<Listing file-name="src/main.rs">

```rust
{{#rustdoc_include ../listings/ch05-using-structs-to-structure-related-data/no-listing-01-tuple-structs/src/main.rs}}
```

</Listing>

Lưu ý rằng các giá trị `black` và `origin` có kiểu khác nhau vì chúng là instance của các tuple struct khác nhau. Mỗi struct bạn
định nghĩa là một kiểu riêng, dù các trường bên trong struct có thể có cùng kiểu. Ví dụ, một hàm nhận tham số kiểu `Color` không
thể nhận `Point` làm đối số, dù cả hai kiểu đều gồm ba giá trị `i32`. Ngoài ra, các instance tuple struct tương tự tuple ở chỗ bạn
có thể destructure chúng thành từng phần riêng lẻ, và bạn có thể dùng `.` theo sau là chỉ số để truy cập một giá trị riêng lẻ. Không
giống tuple, tuple struct yêu cầu bạn nêu tên kiểu của struct khi destructure chúng. Ví dụ, chúng ta sẽ viết `let Point(x, y, z) =
origin;` để destructure các giá trị trong điểm `origin` thành các biến tên `x`, `y` và `z`.

<!-- Old headings. Do not remove or links may break. -->

<a id="unit-like-structs-without-any-fields"></a>

### Định nghĩa Unit-Like Struct {#defining-unit-like-structs}

Bạn cũng có thể định nghĩa các struct không có trường nào! Chúng được gọi là _unit-like struct_ vì chúng hoạt động tương tự `()`, kiểu
unit mà chúng ta đã đề cập ở mục [“Kiểu Tuple”][tuples]<!-- ignore -->. Unit-like struct có thể hữu ích khi bạn cần cài đặt một
trait trên một kiểu nào đó nhưng không có dữ liệu nào bạn muốn lưu trong chính kiểu đó. Chúng ta sẽ thảo luận trait ở Chương 10. Đây
là ví dụ về khai báo và khởi tạo một unit struct tên `AlwaysEqual`:

<Listing file-name="src/main.rs">

```rust
{{#rustdoc_include ../listings/ch05-using-structs-to-structure-related-data/no-listing-04-unit-like-structs/src/main.rs}}
```

</Listing>

Để định nghĩa `AlwaysEqual`, chúng ta dùng từ khóa `struct`, tên mong muốn, rồi một dấu chấm phẩy. Không cần dấu ngoặc nhọn hay ngoặc
đơn! Sau đó, chúng ta có thể có một instance của `AlwaysEqual` trong biến `subject` theo cách tương tự: dùng tên chúng ta đã định
nghĩa, không có dấu ngoặc nhọn hay ngoặc đơn nào. Hãy tưởng tượng rằng sau này chúng ta sẽ cài đặt hành vi cho kiểu này sao cho mọi
instance của `AlwaysEqual` luôn bằng mọi instance của bất kỳ kiểu nào khác, có lẽ để có một kết quả đã biết cho mục đích kiểm thử.
Chúng ta sẽ không cần dữ liệu nào để cài đặt hành vi đó! Bạn sẽ thấy ở Chương 10 cách định nghĩa trait và cài đặt chúng trên bất kỳ
kiểu nào, kể cả unit-like struct.

> ### Ownership của dữ liệu struct
>
> Trong định nghĩa struct `User` ở Listing 5-1, chúng ta dùng kiểu `String` có ownership thay vì kiểu string slice `&str`. Đây là một lựa
> chọn có chủ ý vì chúng ta muốn mỗi instance của struct này sở hữu toàn bộ dữ liệu của nó và dữ liệu đó hợp lệ chừng nào toàn bộ struct còn
> hợp lệ.
>
> Struct cũng có thể lưu các tham chiếu đến dữ liệu do thứ khác sở hữu, nhưng để làm vậy cần dùng _lifetime_, một tính năng Rust mà chúng ta
> sẽ thảo luận ở Chương 10. Lifetime đảm bảo dữ liệu được struct tham chiếu hợp lệ chừng nào struct còn hợp lệ. Giả sử bạn cố lưu một tham
> chiếu trong struct mà không chỉ định lifetime, như đoạn sau trong *src/main.rs*; cách này sẽ không chạy được:
>
> <Listing file-name="src/main.rs">
>
> <!-- CAN'T EXTRACT SEE https://github.com/rust-lang/mdBook/issues/1127 -->
>
> ```rust,ignore,does_not_compile
> struct User {
>     active: bool,
>     username: &str,
>     email: &str,
>     sign_in_count: u64,
> }
>
> fn main() {
>     let user1 = User {
>         active: true,
>         username: "someusername123",
>         email: "someone@example.com",
>         sign_in_count: 1,
>     };
> }
> ```
>
> </Listing>
>
> Trình biên dịch sẽ phàn nàn rằng nó cần các bộ chỉ định lifetime:
>
> ```console
> $ cargo run
>    Compiling structs v0.1.0 (file:///projects/structs)
> error[E0106]: missing lifetime specifier
>  --> src/main.rs:3:15
>   |
> 3 |     username: &str,
>   |               ^ expected named lifetime parameter
>   |
> help: consider introducing a named lifetime parameter
>   |
> 1 ~ struct User<'a> {
> 2 |     active: bool,
> 3 ~     username: &'a str,
>   |
>
> error[E0106]: missing lifetime specifier
>  --> src/main.rs:4:12
>   |
> 4 |     email: &str,
>   |            ^ expected named lifetime parameter
>   |
> help: consider introducing a named lifetime parameter
>   |
> 1 ~ struct User<'a> {
> 2 |     active: bool,
> 3 |     username: &str,
> 4 ~     email: &'a str,
>   |
>
> For more information about this error, try `rustc --explain E0106`.
> error: could not compile `structs` (bin "structs") due to 2 previous errors
> ```
>
> Ở Chương 10, chúng ta sẽ thảo luận cách sửa các lỗi này để bạn có thể lưu tham chiếu trong struct, nhưng hiện giờ, chúng ta sẽ sửa các lỗi
> như thế này bằng cách dùng các kiểu có ownership như `String` thay vì tham chiếu như `&str`.

<!-- manual-regeneration
for the error above
after running update-rustc.sh:
pbcopy < listings/ch05-using-structs-to-structure-related-data/no-listing-02-reference-in-struct/output.txt
paste above
add `> ` before every line -->

[tuples]: ch03-02-data-types.html#the-tuple-type
[move]: ch04-01-what-is-ownership.html#variables-and-data-interacting-with-move
[copy]: ch04-01-what-is-ownership.html#stack-only-data-copy
