## Hàm {#functions}

Hàm xuất hiện phổ biến trong mã Rust. Bạn đã thấy một trong những hàm quan trọng
nhất của ngôn ngữ: hàm `main`, là điểm vào của nhiều chương trình. Bạn cũng đã thấy
từ khóa `fn`, cho phép bạn khai báo hàm mới.

Mã Rust dùng _snake case_ làm phong cách quy ước cho tên hàm và tên biến, trong đó
mọi chữ cái đều viết thường và các từ được ngăn cách bằng dấu gạch dưới. Đây là một
chương trình chứa ví dụ về định nghĩa hàm:

<span class="filename">Tên file: src/main.rs</span>

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-16-functions/src/main.rs}}
```

Chúng ta định nghĩa một hàm trong Rust bằng cách nhập `fn` theo sau là tên hàm và
một cặp dấu ngoặc đơn. Dấu ngoặc nhọn cho trình biên dịch biết thân hàm bắt đầu và
kết thúc ở đâu.

Chúng ta có thể gọi bất kỳ hàm nào đã định nghĩa bằng cách nhập tên của nó theo sau
là một cặp dấu ngoặc đơn. Vì `another_function` được định nghĩa trong chương trình,
nó có thể được gọi từ bên trong hàm `main`. Lưu ý rằng chúng ta định nghĩa
`another_function` _sau_ hàm `main` trong mã nguồn; chúng ta cũng có thể định nghĩa
nó trước. Rust không quan tâm bạn định nghĩa hàm ở đâu, chỉ cần chúng được định nghĩa
ở đâu đó trong một phạm vi mà bên gọi có thể thấy được.

Hãy bắt đầu một dự án binary mới tên _functions_ để khám phá thêm về hàm. Đặt ví dụ
`another_function` vào _src/main.rs_ và chạy nó. Bạn sẽ thấy kết quả sau:

```console
{{#include ../listings/ch03-common-programming-concepts/no-listing-16-functions/output.txt}}
```

Các dòng được thực thi theo thứ tự chúng xuất hiện trong hàm `main`. Đầu tiên thông
điệp “Hello, world!” được in ra, rồi `another_function` được gọi và thông điệp của nó
được in ra.

### Tham số {#parameters}

Chúng ta có thể định nghĩa hàm có các _tham số (parameter)_, là các biến đặc biệt
thuộc chữ ký (signature) của hàm. Khi một hàm có tham số, bạn có thể cung cấp cho nó
các giá trị cụ thể cho những tham số đó. Về mặt kỹ thuật, các giá trị cụ thể được gọi
là _đối số (argument)_, nhưng trong giao tiếp thường ngày, người ta có xu hướng dùng
từ _parameter_ và _argument_ thay thế cho nhau, để chỉ cả các biến trong định nghĩa
của hàm lẫn các giá trị cụ thể được truyền vào khi bạn gọi hàm.

Trong phiên bản này của `another_function`, chúng ta thêm một tham số:

<span class="filename">Tên file: src/main.rs</span>

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-17-functions-with-parameters/src/main.rs}}
```

Hãy thử chạy chương trình này; bạn sẽ nhận được kết quả sau:

```console
{{#include ../listings/ch03-common-programming-concepts/no-listing-17-functions-with-parameters/output.txt}}
```

Phần khai báo của `another_function` có một tham số tên `x`. Kiểu của `x` được chỉ
định là `i32`. Khi chúng ta truyền `5` vào `another_function`, macro `println!` đặt
`5` vào chỗ cặp ngoặc nhọn chứa `x` trong chuỗi định dạng.

Trong chữ ký hàm, bạn _phải_ khai báo kiểu của từng tham số. Đây là một quyết định
có chủ ý trong thiết kế của Rust: yêu cầu chú thích kiểu trong định nghĩa hàm nghĩa là
trình biên dịch gần như không bao giờ cần bạn dùng chúng ở nơi khác trong mã để biết
bạn muốn nói kiểu nào. Trình biên dịch cũng có thể đưa ra thông báo lỗi hữu ích hơn
nếu nó biết hàm mong đợi những kiểu nào.

Khi định nghĩa nhiều tham số, hãy ngăn cách các khai báo tham số bằng dấu phẩy, như
sau:

<span class="filename">Tên file: src/main.rs</span>

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-18-functions-with-multiple-parameters/src/main.rs}}
```

Ví dụ này tạo một hàm tên `print_labeled_measurement` với hai tham số. Tham số đầu
tiên tên `value` và là `i32`. Tham số thứ hai tên `unit_label` và có kiểu `char`.
Sau đó hàm in ra văn bản chứa cả `value` và `unit_label`.

Hãy thử chạy mã này. Thay chương trình hiện có trong file _src/main.rs_ của dự án
_functions_ bằng ví dụ trên và chạy nó bằng `cargo run`:

```console
{{#include ../listings/ch03-common-programming-concepts/no-listing-18-functions-with-multiple-parameters/output.txt}}
```

Vì chúng ta gọi hàm với `5` làm giá trị cho `value` và `'h'` làm giá trị cho
`unit_label`, kết quả của chương trình chứa những giá trị đó.

### Câu lệnh và biểu thức {#statements-and-expressions}

Thân hàm gồm một chuỗi các câu lệnh (statement), có thể kết thúc bằng một biểu thức
(expression). Cho đến giờ, các hàm chúng ta đề cập chưa có biểu thức kết thúc, nhưng
bạn đã thấy một biểu thức là một phần của câu lệnh. Vì Rust là một ngôn ngữ dựa trên
biểu thức, đây là một sự phân biệt quan trọng cần hiểu. Các ngôn ngữ khác không có
những phân biệt tương tự, nên hãy xem câu lệnh và biểu thức là gì và sự khác biệt của
chúng ảnh hưởng thế nào đến thân hàm.

- _Câu lệnh_ là các chỉ thị thực hiện một hành động nào đó và không trả về giá trị.
- _Biểu thức_ được tính ra một giá trị kết quả.

Hãy xem vài ví dụ.

Thực ra chúng ta đã dùng câu lệnh và biểu thức. Tạo một biến và gán giá trị cho nó
bằng từ khóa `let` là một câu lệnh. Trong Listing 3-1, `let y = 6;` là một câu lệnh.

<Listing number="3-1" file-name="src/main.rs" caption="Khai báo hàm `main` chứa một câu lệnh">

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/listing-03-01/src/main.rs}}
```

</Listing>

Định nghĩa hàm cũng là câu lệnh; toàn bộ ví dụ trên tự nó là một câu lệnh. (Tuy nhiên,
như chúng ta sẽ thấy ngay sau đây, việc gọi hàm không phải là câu lệnh.)

Câu lệnh không trả về giá trị. Do đó, bạn không thể gán một câu lệnh `let` cho biến
khác, như đoạn mã sau cố làm; bạn sẽ nhận lỗi:

<span class="filename">Tên file: src/main.rs</span>

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-19-statements-vs-expressions/src/main.rs}}
```

Khi chạy chương trình này, lỗi bạn nhận được trông như sau:

```console
{{#include ../listings/ch03-common-programming-concepts/no-listing-19-statements-vs-expressions/output.txt}}
```

Câu lệnh `let y = 6` không trả về giá trị, nên không có gì để `x` gắn vào. Điều này
khác với những gì xảy ra ở các ngôn ngữ khác, như C và Ruby, nơi phép gán trả về giá
trị của phép gán. Ở những ngôn ngữ đó, bạn có thể viết `x = y = 6` và cho cả `x` lẫn
`y` đều có giá trị `6`; trong Rust thì không như vậy.

Biểu thức được tính ra một giá trị và chiếm phần lớn phần còn lại của mã bạn sẽ viết
trong Rust. Hãy xét một phép toán, chẳng hạn `5 + 6`, là một biểu thức được tính ra
giá trị `11`. Biểu thức có thể là một phần của câu lệnh: trong Listing 3-1, `6` trong
câu lệnh `let y = 6;` là một biểu thức được tính ra giá trị `6`. Gọi một hàm là một
biểu thức. Gọi một macro là một biểu thức. Một khối phạm vi mới được tạo bằng dấu
ngoặc nhọn là một biểu thức, ví dụ:

<span class="filename">Tên file: src/main.rs</span>

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-20-blocks-are-expressions/src/main.rs}}
```

Biểu thức này:

```rust,ignore
{
    let x = 3;
    x + 1
}
```

là một khối mà trong trường hợp này được tính ra `4`. Giá trị đó được gắn vào `y` như
một phần của câu lệnh `let`. Hãy lưu ý dòng `x + 1` không có dấu chấm phẩy ở cuối,
khác với hầu hết các dòng bạn đã thấy cho đến giờ. Biểu thức không bao gồm dấu chấm
phẩy kết thúc. Nếu bạn thêm dấu chấm phẩy vào cuối một biểu thức, bạn biến nó thành
câu lệnh, và khi đó nó sẽ không trả về giá trị. Hãy ghi nhớ điều này khi bạn khám phá
giá trị trả về của hàm và biểu thức tiếp theo.

### Hàm có giá trị trả về {#functions-with-return-values}

Hàm có thể trả giá trị về cho mã gọi chúng. Chúng ta không đặt tên cho các giá trị
trả về, nhưng phải khai báo kiểu của chúng sau một mũi tên (`->`). Trong Rust, giá trị
trả về của hàm đồng nghĩa với giá trị của biểu thức cuối cùng trong khối thân hàm. Bạn
có thể trả về sớm từ một hàm bằng cách dùng từ khóa `return` và chỉ định một giá trị,
nhưng hầu hết các hàm trả về biểu thức cuối cùng một cách ngầm định. Đây là một ví dụ
về hàm trả về một giá trị:

<span class="filename">Tên file: src/main.rs</span>

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-21-function-return-values/src/main.rs}}
```

Không có lời gọi hàm, macro, hay thậm chí câu lệnh `let` nào trong hàm `five`—chỉ có
số `5` đứng một mình. Đó là một hàm hoàn toàn hợp lệ trong Rust. Lưu ý rằng kiểu trả
về của hàm cũng được chỉ định, là `-> i32`. Hãy thử chạy mã này; kết quả sẽ trông như
sau:

```console
{{#include ../listings/ch03-common-programming-concepts/no-listing-21-function-return-values/output.txt}}
```

Số `5` trong `five` là giá trị trả về của hàm, đó là lý do kiểu trả về là `i32`. Hãy
xem xét điều này chi tiết hơn. Có hai điểm quan trọng: Thứ nhất, dòng `let x = five();`
cho thấy chúng ta đang dùng giá trị trả về của một hàm để khởi tạo một biến. Vì hàm
`five` trả về `5`, dòng đó giống như sau:

```rust
let x = 5;
```

Thứ hai, hàm `five` không có tham số và định nghĩa kiểu của giá trị trả về, nhưng thân
hàm chỉ là một số `5` lẻ loi không có dấu chấm phẩy vì nó là một biểu thức mà chúng ta
muốn trả về giá trị.

Hãy xem một ví dụ khác:

<span class="filename">Tên file: src/main.rs</span>

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-22-function-parameter-and-return/src/main.rs}}
```

Chạy mã này sẽ in `The value of x is: 6`. Nhưng điều gì xảy ra nếu chúng ta đặt dấu
chấm phẩy ở cuối dòng chứa `x + 1`, biến nó từ biểu thức thành câu lệnh?

<span class="filename">Tên file: src/main.rs</span>

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-23-statements-dont-return-values/src/main.rs}}
```

Biên dịch mã này sẽ tạo ra lỗi, như sau:

```console
{{#include ../listings/ch03-common-programming-concepts/no-listing-23-statements-dont-return-values/output.txt}}
```

Thông báo lỗi chính, `mismatched types`, tiết lộ vấn đề cốt lõi của mã này. Định nghĩa
của hàm `plus_one` nói rằng nó sẽ trả về một `i32`, nhưng câu lệnh không được tính ra
giá trị, điều được biểu diễn bằng `()`, kiểu unit. Do đó, không có gì được trả về, mâu
thuẫn với định nghĩa hàm và dẫn đến lỗi. Trong kết quả này, Rust đưa ra một thông điệp
có thể giúp sửa vấn đề này: nó gợi ý xóa dấu chấm phẩy, điều sẽ khắc phục được lỗi.
