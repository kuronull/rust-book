## Một chương trình ví dụ dùng struct {#an-example-program-using-structs}

Để hiểu khi nào chúng ta có thể muốn dùng struct, hãy viết một chương trình tính diện tích của một hình chữ nhật. Chúng ta
sẽ bắt đầu bằng cách dùng các biến đơn lẻ rồi tái cấu trúc chương trình cho đến khi chúng ta dùng struct thay thế.

Hãy tạo một dự án binary mới bằng Cargo tên _rectangles_ nhận chiều rộng và chiều cao của một hình chữ nhật được chỉ định bằng
pixel và tính diện tích của hình chữ nhật. Listing 5-8 cho thấy một chương trình ngắn với một cách làm đúng việc đó trong
_src/main.rs_ của dự án.

<Listing number="5-8" file-name="src/main.rs" caption="Tính diện tích của một hình chữ nhật được chỉ định bởi các biến chiều rộng và chiều cao riêng biệt">

```rust
{{#rustdoc_include ../listings/ch05-using-structs-to-structure-related-data/listing-05-08/src/main.rs:all}}
```

</Listing>

Bây giờ, hãy chạy chương trình này bằng `cargo run`:

```console
{{#include ../listings/ch05-using-structs-to-structure-related-data/listing-05-08/output.txt}}
```

Mã này thành công trong việc tính diện tích hình chữ nhật bằng cách gọi hàm `area` với từng kích thước, nhưng chúng ta có thể làm
nhiều hơn để mã rõ ràng và dễ đọc hơn.

Vấn đề với mã này thể hiện rõ trong chữ ký của `area`:

```rust,ignore
{{#rustdoc_include ../listings/ch05-using-structs-to-structure-related-data/listing-05-08/src/main.rs:here}}
```

Hàm `area` được cho là tính diện tích của một hình chữ nhật, nhưng hàm chúng ta viết có hai tham số, và không có chỗ nào trong
chương trình cho thấy rõ các tham số này có liên quan với nhau. Nhóm chiều rộng và chiều cao lại với nhau sẽ dễ đọc và dễ quản lý
hơn. Chúng ta đã thảo luận một cách có thể làm điều đó ở mục [“Kiểu Tuple”][the-tuple-type]<!-- ignore --> của Chương 3: bằng
cách dùng tuple.

### Tái cấu trúc bằng Tuple {#refactoring-with-tuples}

Listing 5-9 cho thấy một phiên bản khác của chương trình dùng tuple.

<Listing number="5-9" file-name="src/main.rs" caption="Chỉ định chiều rộng và chiều cao của hình chữ nhật bằng một tuple">

```rust
{{#rustdoc_include ../listings/ch05-using-structs-to-structure-related-data/listing-05-09/src/main.rs}}
```

</Listing>

Ở một khía cạnh, chương trình này tốt hơn. Tuple cho phép chúng ta thêm một chút cấu trúc, và giờ chúng ta chỉ truyền một đối số. Nhưng
ở khía cạnh khác, phiên bản này kém rõ ràng hơn: tuple không đặt tên cho các phần tử của chúng, nên chúng ta phải đánh chỉ mục vào các
phần của tuple, làm phép tính của chúng ta kém hiển nhiên.

Lẫn lộn chiều rộng và chiều cao sẽ không ảnh hưởng đến phép tính diện tích, nhưng nếu chúng ta muốn vẽ hình chữ nhật lên màn hình, thì sẽ
có ảnh hưởng! Chúng ta sẽ phải nhớ rằng `width` là chỉ số tuple `0` và `height` là chỉ số tuple `1`. Điều này sẽ còn khó hơn cho người khác
tìm hiểu và ghi nhớ nếu họ dùng mã của chúng ta. Vì chúng ta chưa truyền đạt ý nghĩa của dữ liệu trong mã, giờ rất dễ gây ra lỗi.

<!-- Old headings. Do not remove or links may break. -->

<a id="refactoring-with-structs-adding-more-meaning"></a>

### Tái cấu trúc bằng Struct {#refactoring-with-structs}

Chúng ta dùng struct để thêm ý nghĩa bằng cách gắn nhãn cho dữ liệu. Chúng ta có thể biến tuple đang dùng thành một struct có tên cho toàn
bộ cũng như tên cho từng phần, như trong Listing 5-10.

<Listing number="5-10" file-name="src/main.rs" caption="Định nghĩa struct `Rectangle`">

```rust
{{#rustdoc_include ../listings/ch05-using-structs-to-structure-related-data/listing-05-10/src/main.rs}}
```

</Listing>

Ở đây, chúng ta đã định nghĩa một struct và đặt tên là `Rectangle`. Bên trong dấu ngoặc nhọn, chúng ta định nghĩa các trường là `width` và
`height`, cả hai đều có kiểu `u32`. Sau đó, trong `main`, chúng ta tạo một instance cụ thể của `Rectangle` có chiều rộng `30` và chiều cao
`50`.

Hàm `area` của chúng ta giờ được định nghĩa với một tham số, mà chúng ta đặt tên là `rectangle`, có kiểu là một borrow bất biến của một
instance struct `Rectangle`. Như đã đề cập ở Chương 4, chúng ta muốn mượn struct thay vì nhận ownership của nó. Nhờ vậy, `main` giữ lại
ownership của nó và có thể tiếp tục dùng `rect1`, đó là lý do chúng ta dùng `&` trong chữ ký hàm và ở nơi chúng ta gọi hàm.

Hàm `area` truy cập các trường `width` và `height` của instance `Rectangle` (lưu ý rằng truy cập các trường của một instance struct được mượn
không move các giá trị trường, đó là lý do bạn thường thấy việc mượn struct). Chữ ký hàm `area` của chúng ta giờ nói chính xác điều chúng ta
muốn: Tính diện tích của `Rectangle`, dùng các trường `width` và `height` của nó. Điều này truyền đạt rằng chiều rộng và chiều cao có liên quan
đến nhau, và nó đặt tên mô tả cho các giá trị thay vì dùng các giá trị chỉ số tuple `0` và `1`. Đây là một thắng lợi về sự rõ ràng.

<!-- Old headings. Do not remove or links may break. -->

<a id="adding-useful-functionality-with-derived-traits"></a>

### Thêm chức năng bằng các Trait được derive {#adding-functionality-with-derived-traits}

Sẽ rất hữu ích nếu có thể in một instance của `Rectangle` khi chúng ta đang gỡ lỗi chương trình và xem giá trị của tất cả các trường. Listing
5-11 thử dùng [macro `println!`][println]<!-- ignore --> như chúng ta đã dùng ở các chương trước. Tuy nhiên, cách này sẽ không chạy được.

<Listing number="5-11" file-name="src/main.rs" caption="Cố in một instance `Rectangle`">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch05-using-structs-to-structure-related-data/listing-05-11/src/main.rs}}
```

</Listing>

Khi biên dịch mã này, chúng ta nhận một lỗi với thông điệp cốt lõi này:

```text
{{#include ../listings/ch05-using-structs-to-structure-related-data/listing-05-11/output.txt:3}}
```

Macro `println!` có thể thực hiện nhiều kiểu định dạng, và theo mặc định, dấu ngoặc nhọn bảo `println!` dùng định dạng gọi là `Display`: đầu ra
nhằm cho người dùng cuối tiêu thụ trực tiếp. Các kiểu nguyên thủy chúng ta đã thấy cho đến giờ cài đặt `Display` theo mặc định vì chỉ có một cách
bạn muốn hiển thị `1` hoặc bất kỳ kiểu nguyên thủy nào khác cho người dùng. Nhưng với struct, cách `println!` nên định dạng đầu ra kém rõ ràng hơn vì
có nhiều khả năng hiển thị hơn: Bạn có muốn dấu phẩy hay không? Bạn có muốn in dấu ngoặc nhọn không? Có nên hiển thị tất cả các trường không? Do sự mơ hồ
này, Rust không cố đoán chúng ta muốn gì, và struct không có sẵn một cài đặt `Display` để dùng với `println!` và placeholder `{}`.

Nếu tiếp tục đọc các lỗi, chúng ta sẽ tìm thấy ghi chú hữu ích này:

```text
{{#include ../listings/ch05-using-structs-to-structure-related-data/listing-05-11/output.txt:9:10}}
```

Hãy thử! Lời gọi macro `println!` giờ sẽ trông như `println!("rect1 is {rect1:?}");`. Đặt bộ chỉ định `:?` bên trong dấu ngoặc nhọn bảo `println!` rằng chúng
ta muốn dùng một định dạng đầu ra gọi là `Debug`. Trait `Debug` cho phép chúng ta in struct theo cách hữu ích cho lập trình viên để chúng ta có thể
thấy giá trị của nó khi đang gỡ lỗi mã.

Hãy biên dịch mã với thay đổi này. Chán thật! Chúng ta vẫn nhận lỗi:

```text
{{#include ../listings/ch05-using-structs-to-structure-related-data/output-only-01-debug/output.txt:3}}
```

Nhưng một lần nữa, trình biên dịch đưa ra một ghi chú hữu ích:

```text
{{#include ../listings/ch05-using-structs-to-structure-related-data/output-only-01-debug/output.txt:9:10}}
```

Rust _có_ bao gồm chức năng in thông tin gỡ lỗi, nhưng chúng ta phải chủ động bật chức năng đó cho struct của mình. Để làm vậy, chúng ta thêm thuộc tính
ngoài (outer attribute) `#[derive(Debug)]` ngay trước định nghĩa struct, như trong Listing 5-12.

<Listing number="5-12" file-name="src/main.rs" caption="Thêm thuộc tính để derive trait `Debug` và in instance `Rectangle` bằng định dạng debug">

```rust
{{#rustdoc_include ../listings/ch05-using-structs-to-structure-related-data/listing-05-12/src/main.rs}}
```

</Listing>

Bây giờ khi chạy chương trình, chúng ta sẽ không nhận lỗi nào, và sẽ thấy kết quả sau:

```console
{{#include ../listings/ch05-using-structs-to-structure-related-data/listing-05-12/output.txt}}
```

Tuyệt! Đầu ra này không đẹp nhất, nhưng nó cho thấy giá trị của tất cả các trường của instance này, điều chắc chắn sẽ giúp ích khi gỡ lỗi. Khi có các struct
lớn hơn, sẽ hữu ích khi có đầu ra dễ đọc hơn một chút; trong những trường hợp đó, chúng ta có thể dùng `{:#?}` thay vì `{:?}` trong chuỗi `println!`. Trong ví dụ
này, dùng kiểu `{:#?}` sẽ xuất ra như sau:

```console
{{#include ../listings/ch05-using-structs-to-structure-related-data/output-only-02-pretty-debug/output.txt}}
```

Một cách khác để in một giá trị bằng định dạng `Debug` là dùng [macro `dbg!`][dbg]<!-- ignore -->, macro này nhận ownership của một biểu thức (khác với `println!`,
nhận một tham chiếu), in ra tên file và số dòng nơi lời gọi macro `dbg!` đó xuất hiện trong mã của bạn cùng với giá trị kết quả của biểu thức đó, và trả lại
ownership của giá trị.

> Lưu ý: Gọi macro `dbg!` in ra luồng console lỗi chuẩn (`stderr`), khác với `println!`, in ra luồng console đầu ra chuẩn (`stdout`). Chúng ta sẽ nói thêm về
> `stderr` và `stdout` trong [mục “Chuyển hướng lỗi sang standard error” ở Chương 12][err]<!-- ignore -->.

Đây là một ví dụ mà chúng ta quan tâm đến giá trị được gán cho trường `width`, cũng như giá trị của toàn bộ struct trong `rect1`:

```rust
{{#rustdoc_include ../listings/ch05-using-structs-to-structure-related-data/no-listing-05-dbg-macro/src/main.rs}}
```

Chúng ta có thể đặt `dbg!` quanh biểu thức `30 * scale` và, vì `dbg!` trả lại ownership của giá trị biểu thức, trường `width` sẽ nhận cùng giá trị như khi không có lời
gọi `dbg!`. Chúng ta không muốn `dbg!` nhận ownership của `rect1`, nên chúng ta dùng một tham chiếu đến `rect1` ở lời gọi tiếp theo. Đây là kết quả của ví dụ này:

```console
{{#include ../listings/ch05-using-structs-to-structure-related-data/no-listing-05-dbg-macro/output.txt}}
```

Chúng ta có thể thấy phần đầu của kết quả đến từ dòng 10 của _src/main.rs_ nơi chúng ta đang gỡ lỗi biểu thức `30 * scale`, và giá trị kết quả của nó là `60` (định dạng
`Debug` được cài đặt cho số nguyên chỉ in giá trị của chúng). Lời gọi `dbg!` ở dòng 14 của _src/main.rs_ xuất giá trị của `&rect1`, là struct `Rectangle`. Đầu ra này
dùng định dạng `Debug` đẹp của kiểu `Rectangle`. Macro `dbg!` có thể thực sự hữu ích khi bạn cố tìm hiểu mã của mình đang làm gì!

Ngoài trait `Debug`, Rust đã cung cấp một số trait để chúng ta dùng với thuộc tính `derive` có thể thêm hành vi hữu ích cho các kiểu tùy chỉnh. Các trait đó và hành vi
của chúng được liệt kê trong [Phụ lục C][app-c]<!-- ignore -->. Chúng ta sẽ đề cập cách cài đặt các trait này với hành vi tùy chỉnh cũng như cách tạo trait của riêng
bạn ở Chương 10. Cũng có nhiều thuộc tính khác ngoài `derive`; để biết thêm thông tin, xem [mục “Attributes” của Rust Reference][attributes].

Hàm `area` của chúng ta rất cụ thể: nó chỉ tính diện tích hình chữ nhật. Sẽ hữu ích nếu gắn hành vi này chặt chẽ hơn với struct `Rectangle` vì nó sẽ không hoạt động với bất kỳ
kiểu nào khác. Hãy xem cách chúng ta có thể tiếp tục tái cấu trúc mã này bằng cách biến hàm `area` thành một phương thức `area` được định nghĩa trên kiểu `Rectangle`.

[the-tuple-type]: ch03-02-data-types.html#the-tuple-type
[app-c]: appendix-03-derivable-traits.md
[println]: ../std/macro.println.html
[dbg]: ../std/macro.dbg.html
[err]: ch12-06-writing-to-stderr-instead-of-stdout.html
[attributes]: ../reference/attributes.html
