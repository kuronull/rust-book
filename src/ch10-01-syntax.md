## Kiểu dữ liệu Generic {#generic-data-types}

Chúng ta dùng generic để tạo các định nghĩa cho những mục như chữ ký hàm hoặc struct, mà sau đó chúng ta có thể dùng với nhiều kiểu dữ liệu cụ thể khác nhau. Trước tiên hãy xem cách định nghĩa hàm, struct, enum và phương thức bằng generic. Sau đó, chúng ta sẽ thảo luận generic ảnh hưởng đến hiệu năng mã như thế
nào.

### Trong định nghĩa hàm {#in-function-definitions}

Khi định nghĩa một hàm dùng generic, chúng ta đặt generic trong chữ ký của hàm tại nơi chúng ta thường chỉ định kiểu dữ liệu của các tham số và giá trị trả về. Làm vậy khiến mã của chúng ta linh hoạt hơn và cung cấp nhiều chức năng hơn cho người gọi hàm trong khi ngăn chặn trùng lặp mã.

Tiếp tục với hàm `largest` của chúng ta, Listing 10-4 cho thấy hai hàm cùng tìm giá trị lớn nhất trong một slice. Sau đó chúng ta sẽ kết hợp chúng thành một hàm duy nhất dùng generic.

<Listing number="10-4" file-name="src/main.rs" caption="Hai hàm chỉ khác nhau ở tên và kiểu trong chữ ký của chúng">

```rust
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/listing-10-04/src/main.rs:here}}
```

</Listing>

Hàm `largest_i32` là hàm chúng ta đã tách trong Listing 10-3 tìm `i32` lớn nhất trong một slice. Hàm `largest_char` tìm `char` lớn nhất trong một slice. Thân hai hàm có cùng mã, nên hãy loại bỏ sự trùng lặp bằng cách đưa vào một tham số kiểu generic trong một hàm duy nhất.

Để tham số hóa các kiểu trong một hàm đơn mới, chúng ta cần đặt tên cho tham số kiểu, giống như chúng ta làm với các tham số giá trị của một hàm. Bạn có thể dùng bất kỳ định danh nào làm tên tham số kiểu. Nhưng chúng ta sẽ dùng `T` vì, theo quy ước, tên tham số kiểu trong Rust ngắn, thường chỉ một chữ cái, và quy
ước đặt tên kiểu của Rust là UpperCamelCase. Viết tắt của _type_, `T` là lựa chọn mặc định của hầu hết lập trình viên Rust.

Khi chúng ta dùng một tham số trong thân hàm, chúng ta phải khai báo tên tham số trong chữ ký để trình biên dịch biết tên đó nghĩa là gì. Tương tự, khi chúng ta dùng một tên tham số kiểu trong chữ ký hàm, chúng ta phải khai báo tên tham số kiểu trước khi dùng nó. Để định nghĩa hàm `largest` generic, chúng ta đặt
các khai báo tên kiểu bên trong dấu ngoặc nhọn góc, `<>`, giữa tên hàm và danh sách tham số, như sau:

```rust,ignore
fn largest<T>(list: &[T]) -> &T {
```

Chúng ta đọc định nghĩa này là “Hàm `largest` là generic trên một kiểu `T` nào đó.” Hàm này có một tham số tên `list`, là một slice các giá trị kiểu `T`. Hàm `largest` sẽ trả về một tham chiếu đến một giá trị cùng kiểu `T`.

Listing 10-5 cho thấy định nghĩa hàm `largest` kết hợp dùng kiểu dữ liệu generic trong chữ ký của nó. Listing cũng cho thấy cách chúng ta có thể gọi hàm với một slice các giá trị `i32` hoặc `char`. Lưu ý rằng mã này chưa biên dịch được.

<Listing number="10-5" file-name="src/main.rs" caption="Hàm `largest` dùng tham số kiểu generic; mã này chưa biên dịch được">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/listing-10-05/src/main.rs}}
```

</Listing>

Nếu biên dịch mã này ngay bây giờ, chúng ta sẽ nhận lỗi này:

```console
{{#include ../listings/ch10-generic-types-traits-and-lifetimes/listing-10-05/output.txt}}
```

Văn bản trợ giúp nhắc đến `std::cmp::PartialOrd`, là một trait, và chúng ta sẽ nói về trait ở mục tiếp theo. Hiện giờ, hãy biết rằng lỗi này nói rằng thân của `largest` sẽ không hoạt động với mọi kiểu khả dĩ mà `T` có thể là. Vì chúng ta muốn so sánh các giá trị kiểu `T` trong thân hàm, chúng ta chỉ có thể
dùng các kiểu mà giá trị của chúng có thể được sắp thứ tự. Để cho phép so sánh, thư viện chuẩn có trait `std::cmp::PartialOrd` mà bạn có thể cài đặt trên các kiểu (xem Phụ lục C để biết thêm về trait này). Để sửa Listing 10-5, chúng ta có thể làm theo gợi ý của văn bản trợ giúp và hạn chế các kiểu hợp lệ cho
`T` chỉ còn những kiểu cài đặt `PartialOrd`. Listing khi đó sẽ biên dịch được, vì thư viện chuẩn cài đặt `PartialOrd` trên cả `i32` và `char`.

### Trong định nghĩa struct {#in-struct-definitions}

Chúng ta cũng có thể định nghĩa struct để dùng một tham số kiểu generic trong một hoặc nhiều trường bằng cú pháp `<>`. Listing 10-6 định nghĩa một struct `Point<T>` để chứa các giá trị tọa độ `x` và `y` thuộc bất kỳ kiểu nào.

<Listing number="10-6" file-name="src/main.rs" caption="Một struct `Point<T>` chứa các giá trị `x` và `y` kiểu `T`">

```rust
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/listing-10-06/src/main.rs}}
```

</Listing>

Cú pháp dùng generic trong định nghĩa struct tương tự cú pháp dùng trong định nghĩa hàm. Đầu tiên, chúng ta khai báo tên của tham số kiểu bên trong dấu ngoặc nhọn góc ngay sau tên struct. Sau đó, chúng ta dùng kiểu generic trong định nghĩa struct tại nơi chúng ta lẽ ra chỉ định các kiểu dữ liệu cụ thể.

Lưu ý rằng vì chúng ta chỉ dùng một kiểu generic để định nghĩa `Point<T>`, định nghĩa này nói rằng struct `Point<T>` là generic trên một kiểu `T` nào đó, và các trường `x` và `y` _đều_ cùng kiểu đó, dù kiểu đó là gì. Nếu chúng ta tạo một instance của `Point<T>` có các giá trị thuộc các kiểu khác nhau, như trong
Listing 10-7, mã của chúng ta sẽ không biên dịch được.

<Listing number="10-7" file-name="src/main.rs" caption="Các trường `x` và `y` phải cùng kiểu vì cả hai có cùng kiểu dữ liệu generic `T`.">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/listing-10-07/src/main.rs}}
```

</Listing>

Trong ví dụ này, khi chúng ta gán giá trị số nguyên `5` cho `x`, chúng ta cho trình biên dịch biết rằng kiểu generic `T` sẽ là một số nguyên cho instance này của `Point<T>`. Sau đó, khi chúng ta chỉ định `4.0` cho `y`, mà chúng ta đã định nghĩa có cùng kiểu với `x`, chúng ta sẽ nhận lỗi không khớp kiểu như
sau:

```console
{{#include ../listings/ch10-generic-types-traits-and-lifetimes/listing-10-07/output.txt}}
```

Để định nghĩa một struct `Point` trong đó `x` và `y` đều là generic nhưng có thể có kiểu khác nhau, chúng ta có thể dùng nhiều tham số kiểu generic. Ví dụ, trong Listing 10-8, chúng ta đổi định nghĩa của `Point` để generic trên các kiểu `T` và `U` trong đó `x` có kiểu `T` và `y` có kiểu `U`.

<Listing number="10-8" file-name="src/main.rs" caption="Một `Point<T, U>` generic trên hai kiểu để `x` và `y` có thể là các giá trị thuộc các kiểu khác nhau">

```rust
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/listing-10-08/src/main.rs}}
```

</Listing>

Giờ tất cả các instance của `Point` được trình bày đều được phép! Bạn có thể dùng bao nhiêu tham số kiểu generic tùy ý trong một định nghĩa, nhưng dùng nhiều hơn một vài tham số làm mã khó đọc. Nếu bạn thấy mình cần nhiều kiểu generic trong mã, đó có thể là dấu hiệu mã của bạn cần được tái cấu trúc thành các phần
nhỏ hơn.

### Trong định nghĩa enum {#in-enum-definitions}

Như chúng ta đã làm với struct, chúng ta có thể định nghĩa enum để chứa các kiểu dữ liệu generic trong các variant của chúng. Hãy xem lại enum `Option<T>` mà thư viện chuẩn cung cấp, mà chúng ta đã dùng ở Chương 6:

```rust
enum Option<T> {
    Some(T),
    None,
}
```

Định nghĩa này giờ hẳn đã hợp lý hơn với bạn. Như bạn thấy, enum `Option<T>` là generic trên kiểu `T` và có hai variant: `Some`, chứa một giá trị kiểu `T`, và một variant `None` không chứa giá trị nào. Bằng cách dùng enum `Option<T>`, chúng ta có thể biểu diễn khái niệm trừu tượng về một giá trị tùy chọn, và vì
`Option<T>` là generic, chúng ta có thể dùng abstraction này bất kể kiểu của giá trị tùy chọn là gì.

Enum cũng có thể dùng nhiều kiểu generic. Định nghĩa của enum `Result` mà chúng ta đã dùng ở Chương 9 là một ví dụ:

```rust
enum Result<T, E> {
    Ok(T),
    Err(E),
}
```

Enum `Result` là generic trên hai kiểu, `T` và `E`, và có hai variant: `Ok`, chứa một giá trị kiểu `T`, và `Err`, chứa một giá trị kiểu `E`. Định nghĩa này làm cho việc dùng enum `Result` thuận tiện ở bất kỳ nơi nào chúng ta có một thao tác có thể thành công (trả về một giá trị kiểu `T` nào đó) hoặc thất bại (trả về
một lỗi kiểu `E` nào đó). Thực tế, đây là thứ chúng ta đã dùng để mở một file trong Listing 9-3, trong đó `T` được điền bằng kiểu `std::fs::File` khi file được mở thành công và `E` được điền bằng kiểu `std::io::Error` khi có vấn đề khi mở file.

Khi bạn nhận ra các tình huống trong mã có nhiều định nghĩa struct hoặc enum chỉ khác nhau ở kiểu của các giá trị chúng chứa, bạn có thể tránh trùng lặp bằng cách dùng kiểu generic thay thế.

### Trong định nghĩa phương thức {#in-method-definitions}

Chúng ta có thể cài đặt phương thức trên struct và enum (như chúng ta đã làm ở Chương 5) và cũng dùng kiểu generic trong định nghĩa của chúng. Listing 10-9 cho thấy struct `Point<T>` chúng ta đã định nghĩa trong Listing 10-6 với một phương thức tên `x` được cài đặt trên nó.

<Listing number="10-9" file-name="src/main.rs" caption="Cài đặt một phương thức tên `x` trên struct `Point<T>` sẽ trả về một tham chiếu đến trường `x` kiểu `T`">

```rust
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/listing-10-09/src/main.rs}}
```

</Listing>

Ở đây, chúng ta đã định nghĩa một phương thức tên `x` trên `Point<T>` trả về một tham chiếu đến dữ liệu trong trường `x`.

Lưu ý rằng chúng ta phải khai báo `T` ngay sau `impl` để có thể dùng `T` nhằm chỉ định rằng chúng ta đang cài đặt phương thức trên kiểu `Point<T>`. Bằng cách khai báo `T` là một kiểu generic sau `impl`, Rust có thể nhận ra rằng kiểu trong dấu ngoặc nhọn góc ở `Point` là một kiểu generic thay vì một kiểu cụ thể.
Chúng ta có thể chọn một tên khác cho tham số generic này so với tham số generic được khai báo trong định nghĩa struct, nhưng dùng cùng tên là theo thông lệ. Nếu bạn viết một phương thức trong một `impl` khai báo một kiểu generic, phương thức đó sẽ được định nghĩa trên bất kỳ instance nào của kiểu, bất kể kiểu
cụ thể nào cuối cùng thay thế cho kiểu generic.

Chúng ta cũng có thể chỉ định các ràng buộc trên kiểu generic khi định nghĩa phương thức trên kiểu. Chẳng hạn, chúng ta có thể cài đặt phương thức chỉ trên các instance `Point<f32>` thay vì trên các instance `Point<T>` với bất kỳ kiểu generic nào. Trong Listing 10-10, chúng ta dùng kiểu cụ thể `f32`, nghĩa là chúng
ta không khai báo kiểu nào sau `impl`.

<Listing number="10-10" file-name="src/main.rs" caption="Một khối `impl` chỉ áp dụng cho một struct có một kiểu cụ thể cho tham số kiểu generic `T`">

```rust
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/listing-10-10/src/main.rs:here}}
```

</Listing>

Mã này có nghĩa là kiểu `Point<f32>` sẽ có một phương thức `distance_from_origin`; các instance khác của `Point<T>` trong đó `T` không phải kiểu `f32` sẽ không có phương thức này được định nghĩa. Phương thức đo khoảng cách từ điểm của chúng ta đến điểm có tọa độ (0.0, 0.0) và dùng các phép toán chỉ có sẵn cho các kiểu
dấu phẩy động.

Các tham số kiểu generic trong định nghĩa struct không phải lúc nào cũng giống với những tham số bạn dùng trong chữ ký phương thức của cùng struct đó. Listing 10-11 dùng các kiểu generic `X1` và `Y1` cho struct `Point` và `X2` và `Y2` cho chữ ký phương thức `mixup` để làm ví dụ rõ ràng hơn. Phương thức tạo một instance
`Point` mới với giá trị `x` từ `Point` của `self` (kiểu `X1`) và giá trị `y` từ `Point` được truyền vào (kiểu `Y2`).

<Listing number="10-11" file-name="src/main.rs" caption="Một phương thức dùng các kiểu generic khác với định nghĩa struct của nó">

```rust
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/listing-10-11/src/main.rs}}
```

</Listing>

Trong `main`, chúng ta đã định nghĩa một `Point` có một `i32` cho `x` (với giá trị `5`) và một `f64` cho `y` (với giá trị `10.4`). Biến `p2` là một struct `Point` có một string slice cho `x` (với giá trị `"Hello"`) và một `char` cho `y` (với giá trị `c`). Gọi `mixup` trên `p1` với đối số `p2` cho chúng ta `p3`, sẽ
có một `i32` cho `x` vì `x` đến từ `p1`. Biến `p3` sẽ có một `char` cho `y` vì `y` đến từ `p2`. Lời gọi macro `println!` sẽ in `p3.x = 5, p3.y = c`.

Mục đích của ví dụ này là minh họa một tình huống trong đó một số tham số generic được khai báo với `impl` và một số được khai báo với định nghĩa phương thức. Ở đây, các tham số generic `X1` và `Y1` được khai báo sau `impl` vì chúng đi cùng định nghĩa struct. Các tham số generic `X2` và `Y2` được khai báo sau `fn mixup`
vì chúng chỉ liên quan đến phương thức.

### Hiệu năng của mã dùng generic {#performance-of-code-using-generics}

Bạn có thể thắc mắc liệu có chi phí lúc chạy khi dùng các tham số kiểu generic hay không. Tin tốt là việc dùng kiểu generic sẽ không làm chương trình của bạn chạy chậm hơn so với dùng kiểu cụ thể.

Rust đạt được điều này bằng cách thực hiện monomorphization (đơn hình hóa) mã dùng generic tại thời điểm biên dịch. _Monomorphization_ là quá trình biến mã generic thành mã cụ thể bằng cách điền các kiểu cụ thể được dùng khi biên dịch. Trong quá trình này, trình biên dịch làm ngược lại các bước chúng ta đã dùng để tạo
hàm generic trong Listing 10-5: trình biên dịch xem tất cả các nơi mã generic được gọi và sinh mã cho các kiểu cụ thể mà mã generic được gọi với.

Hãy xem cách điều này hoạt động bằng cách dùng enum generic `Option<T>` của thư viện chuẩn:

```rust
let integer = Some(5);
let float = Some(5.0);
```

Khi Rust biên dịch mã này, nó thực hiện monomorphization. Trong quá trình đó, trình biên dịch đọc các giá trị đã được dùng trong các instance `Option<T>` và nhận ra hai loại `Option<T>`: một là `i32` và một là `f64`. Do đó, nó mở rộng định nghĩa generic của `Option<T>` thành hai định nghĩa chuyên biệt cho `i32` và `f64`,
nhờ đó thay thế định nghĩa generic bằng các định nghĩa cụ thể.

Phiên bản đã monomorphize của mã trông tương tự như sau (trình biên dịch dùng các tên khác với những tên chúng ta đang dùng ở đây để minh họa):

<Listing file-name="src/main.rs">

```rust
enum Option_i32 {
    Some(i32),
    None,
}

enum Option_f64 {
    Some(f64),
    None,
}

fn main() {
    let integer = Option_i32::Some(5);
    let float = Option_f64::Some(5.0);
}
```

</Listing>

`Option<T>` generic được thay thế bằng các định nghĩa cụ thể do trình biên dịch tạo ra. Vì Rust biên dịch mã generic thành mã chỉ định kiểu trong mỗi instance, chúng ta không phải trả chi phí lúc chạy khi dùng generic. Khi mã chạy, nó hoạt động y như thể chúng ta đã nhân đôi từng định nghĩa bằng tay. Quá trình
monomorphization làm cho generic của Rust cực kỳ hiệu quả lúc chạy.
