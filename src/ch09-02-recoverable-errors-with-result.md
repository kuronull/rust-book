## Lỗi có thể phục hồi với `Result` {#recoverable-errors-with-result}

Hầu hết các lỗi không đủ nghiêm trọng để yêu cầu chương trình dừng hoàn toàn. Đôi khi khi một hàm thất bại, đó là vì một lý do mà bạn có thể dễ dàng diễn giải và phản hồi. Ví dụ, nếu bạn cố mở một file và thao tác đó thất bại vì file không tồn tại,
bạn có thể muốn tạo file đó thay vì kết thúc tiến trình.

Hãy nhớ từ [“Xử lý lỗi tiềm ẩn với `Result`”][handle_failure]<!-- ignore --> ở Chương 2 rằng enum `Result` được định nghĩa có hai variant, `Ok` và `Err`, như sau:

```rust
enum Result<T, E> {
    Ok(T),
    Err(E),
}
```

`T` và `E` là các tham số kiểu generic: chúng ta sẽ thảo luận generic chi tiết hơn ở Chương 10. Điều bạn cần biết ngay bây giờ là `T` đại diện cho kiểu của giá trị sẽ được trả về trong trường hợp thành công bên trong variant `Ok`, và `E` đại diện cho kiểu của lỗi sẽ
được trả về trong trường hợp thất bại bên trong variant `Err`. Vì `Result` có các tham số kiểu generic này, chúng ta có thể dùng kiểu `Result` và các hàm được định nghĩa trên nó trong nhiều tình huống khác nhau mà giá trị thành công và giá trị lỗi chúng ta muốn trả về có
thể khác nhau.

Hãy gọi một hàm trả về giá trị `Result` vì hàm có thể thất bại. Trong Listing 9-3, chúng ta cố mở một file.

<Listing number="9-3" file-name="src/main.rs" caption="Mở một file">

```rust
{{#rustdoc_include ../listings/ch09-error-handling/listing-09-03/src/main.rs}}
```

</Listing>

Kiểu trả về của `File::open` là một `Result<T, E>`. Tham số generic `T` đã được phần cài đặt của `File::open` điền bằng kiểu của giá trị thành công, `std::fs::File`, là một file handle. Kiểu của `E` được dùng trong giá trị lỗi là `std::io::Error`. Kiểu trả về này nghĩa
là lời gọi `File::open` có thể thành công và trả về một file handle mà chúng ta có thể đọc hoặc ghi. Lời gọi hàm cũng có thể thất bại: ví dụ, file có thể không tồn tại, hoặc chúng ta có thể không có quyền truy cập file. Hàm `File::open` cần có cách cho chúng ta biết nó thành
công hay thất bại và đồng thời đưa cho chúng ta file handle hoặc thông tin lỗi. Thông tin này chính xác là những gì enum `Result` truyền đạt.

Trong trường hợp `File::open` thành công, giá trị trong biến `greeting_file_result` sẽ là một instance của `Ok` chứa một file handle. Trong trường hợp nó thất bại, giá trị trong `greeting_file_result` sẽ là một instance của `Err` chứa nhiều thông tin hơn về loại lỗi đã xảy ra.

Chúng ta cần bổ sung mã trong Listing 9-3 để thực hiện các hành động khác nhau tùy theo giá trị `File::open` trả về. Listing 9-4 cho thấy một cách xử lý `Result` bằng một công cụ cơ bản, biểu thức `match` mà chúng ta đã thảo luận ở Chương 6.

<Listing number="9-4" file-name="src/main.rs" caption="Dùng biểu thức `match` để xử lý các variant `Result` có thể được trả về">

```rust,should_panic
{{#rustdoc_include ../listings/ch09-error-handling/listing-09-04/src/main.rs}}
```

</Listing>

Lưu ý rằng, giống như enum `Option`, enum `Result` và các variant của nó đã được prelude đưa vào phạm vi, nên chúng ta không cần chỉ định `Result::` trước các variant `Ok` và `Err` trong các nhánh `match`.

Khi kết quả là `Ok`, mã này sẽ trả về giá trị `file` bên trong ra khỏi variant `Ok`, và chúng ta sau đó gán giá trị file handle đó cho biến `greeting_file`. Sau `match`, chúng ta có thể dùng file handle để đọc hoặc ghi.

Nhánh còn lại của `match` xử lý trường hợp chúng ta nhận được giá trị `Err` từ `File::open`. Trong ví dụ này, chúng ta chọn gọi macro `panic!`. Nếu không có file nào tên _hello.txt_ trong thư mục hiện tại và chúng ta chạy mã này, chúng ta sẽ thấy kết quả sau từ macro
`panic!`:

```console
{{#include ../listings/ch09-error-handling/listing-09-04/output.txt}}
```

Như thường lệ, kết quả này cho chúng ta biết chính xác điều gì đã sai.

### Khớp các lỗi khác nhau {#matching-on-different-errors}

Mã trong Listing 9-4 sẽ `panic!` bất kể vì sao `File::open` thất bại. Tuy nhiên, chúng ta muốn thực hiện các hành động khác nhau cho các lý do thất bại khác nhau. Nếu `File::open` thất bại vì file không tồn tại, chúng ta muốn tạo file và trả về handle của file mới.
Nếu `File::open` thất bại vì bất kỳ lý do nào khác—ví dụ, vì chúng ta không có quyền mở file—chúng ta vẫn muốn mã `panic!` theo cùng cách như trong Listing 9-4. Cho việc này, chúng ta thêm một biểu thức `match` bên trong, như trong Listing 9-5.

<Listing number="9-5" file-name="src/main.rs" caption="Xử lý các loại lỗi khác nhau theo các cách khác nhau">

<!-- ignore this test because otherwise it creates hello.txt which causes other
tests to fail lol -->

```rust,ignore
{{#rustdoc_include ../listings/ch09-error-handling/listing-09-05/src/main.rs}}
```

</Listing>

Kiểu của giá trị mà `File::open` trả về bên trong variant `Err` là `io::Error`, là một struct do thư viện chuẩn cung cấp. Struct này có một phương thức, `kind`, mà chúng ta có thể gọi để lấy một giá trị `io::ErrorKind`. Enum `io::ErrorKind` được thư viện chuẩn cung cấp và có
các variant biểu diễn các loại lỗi khác nhau có thể phát sinh từ một thao tác `io`. Variant chúng ta muốn dùng là `ErrorKind::NotFound`, cho biết file chúng ta đang cố mở chưa tồn tại. Vì vậy, chúng ta match trên `greeting_file_result`, nhưng chúng ta cũng có một match bên trong
trên `error.kind()`.

Điều kiện chúng ta muốn kiểm tra trong match bên trong là giá trị do `error.kind()` trả về có phải là variant `NotFound` của enum `ErrorKind` hay không. Nếu đúng, chúng ta cố tạo file bằng `File::create`. Tuy nhiên, vì `File::create` cũng có thể thất bại, chúng ta cần một nhánh thứ hai
trong biểu thức `match` bên trong. Khi file không thể được tạo, một thông báo lỗi khác được in ra. Nhánh thứ hai của `match` bên ngoài giữ nguyên, nên chương trình panic với bất kỳ lỗi nào ngoài lỗi thiếu file.

> #### Các lựa chọn thay thế cho việc dùng `match` với `Result<T, E>`
>
> Thật nhiều `match`! Biểu thức `match` rất hữu ích nhưng cũng rất nguyên thủy. Ở Chương 13, bạn sẽ học về closure, được dùng với nhiều phương thức được định nghĩa trên `Result<T, E>`. Các phương thức này có thể ngắn gọn hơn dùng `match` khi xử lý các giá trị `Result<T, E>`
> trong mã của bạn.
>
> Ví dụ, đây là một cách khác để viết cùng logic như trong Listing 9-5, lần này dùng closure và phương thức `unwrap_or_else`:
>
> <!-- CAN'T EXTRACT SEE https://github.com/rust-lang/mdBook/issues/1127 -->
>
> ```rust,ignore
> use std::fs::File;
> use std::io::ErrorKind;
>
> fn main() {
>     let greeting_file = File::open("hello.txt").unwrap_or_else(|error| {
>         if error.kind() == ErrorKind::NotFound {
>             File::create("hello.txt").unwrap_or_else(|error| {
>                 panic!("Problem creating the file: {error:?}");
>             })
>         } else {
>             panic!("Problem opening the file: {error:?}");
>         }
>     });
> }
> ```
>
> Dù mã này có cùng hành vi với Listing 9-5, nó không chứa biểu thức `match` nào và dễ đọc hơn. Hãy quay lại ví dụ này sau khi bạn đã đọc Chương 13 và tra cứu phương thức `unwrap_or_else` trong tài liệu thư viện chuẩn. Còn nhiều phương thức như vậy có thể dọn dẹp các biểu
> thức `match` lồng nhau khổng lồ khi bạn xử lý lỗi.

<!-- Old headings. Do not remove or links may break. -->

<a id="shortcuts-for-panic-on-error-unwrap-and-expect"></a>

#### Lối tắt để panic khi có lỗi {#shortcuts-for-panic-on-error}

Dùng `match` hoạt động khá tốt, nhưng nó có thể hơi dài dòng và không phải lúc nào cũng truyền đạt tốt ý định. Kiểu `Result<T, E>` có nhiều phương thức trợ giúp được định nghĩa trên nó để thực hiện nhiều tác vụ cụ thể hơn. Phương thức `unwrap` là một phương thức lối tắt
được cài đặt giống như biểu thức `match` chúng ta đã viết trong Listing 9-4. Nếu giá trị `Result` là variant `Ok`, `unwrap` sẽ trả về giá trị bên trong `Ok`. Nếu `Result` là variant `Err`, `unwrap` sẽ gọi macro `panic!` cho chúng ta. Đây là một ví dụ về `unwrap` trong thực tế:

<Listing file-name="src/main.rs">

```rust,should_panic
{{#rustdoc_include ../listings/ch09-error-handling/no-listing-04-unwrap/src/main.rs}}
```

</Listing>

Nếu chạy mã này khi không có file _hello.txt_, chúng ta sẽ thấy một thông báo lỗi từ lời gọi `panic!` mà phương thức `unwrap` thực hiện:

<!-- manual-regeneration
cd listings/ch09-error-handling/no-listing-04-unwrap
cargo run
copy and paste relevant text
-->

```text
thread 'main' panicked at src/main.rs:4:49:
called `Result::unwrap()` on an `Err` value: Os { code: 2, kind: NotFound, message: "No such file or directory" }
```

Tương tự, phương thức `expect` cũng cho phép chúng ta chọn thông báo lỗi của `panic!`. Dùng `expect` thay vì `unwrap` và cung cấp các thông báo lỗi tốt có thể truyền đạt ý định của bạn và giúp truy tìm nguồn gốc của panic dễ hơn. Cú pháp của `expect` trông như sau:

<Listing file-name="src/main.rs">

```rust,should_panic
{{#rustdoc_include ../listings/ch09-error-handling/no-listing-05-expect/src/main.rs}}
```

</Listing>

Chúng ta dùng `expect` theo cùng cách như `unwrap`: để trả về file handle hoặc gọi macro `panic!`. Thông báo lỗi mà `expect` dùng trong lời gọi `panic!` của nó sẽ là tham số mà chúng ta truyền cho `expect`, thay vì thông báo `panic!` mặc định mà `unwrap` dùng. Đây là hình dạng của nó:

<!-- manual-regeneration
cd listings/ch09-error-handling/no-listing-05-expect
cargo run
copy and paste relevant text
-->

```text
thread 'main' panicked at src/main.rs:5:10:
hello.txt should be included in this project: Os { code: 2, kind: NotFound, message: "No such file or directory" }
```

Trong mã chất lượng production, hầu hết các Rustacean chọn `expect` thay vì `unwrap` và cung cấp thêm ngữ cảnh về lý do thao tác được kỳ vọng luôn thành công. Nhờ vậy, nếu các giả định của bạn từng bị chứng minh là sai, bạn có nhiều thông tin hơn để dùng khi gỡ lỗi.

### Lan truyền lỗi (Propagating Errors) {#propagating-errors}

Khi phần cài đặt của một hàm gọi một thứ gì đó có thể thất bại, thay vì xử lý lỗi bên trong chính hàm đó, bạn có thể trả lỗi về cho mã gọi để nó quyết định phải làm gì. Điều này được gọi là _lan truyền (propagating)_ lỗi và cho mã gọi nhiều quyền kiểm soát hơn, nơi có thể có
nhiều thông tin hoặc logic hơn quyết định cách lỗi nên được xử lý so với những gì bạn có trong ngữ cảnh mã của mình.

Ví dụ, Listing 9-6 cho thấy một hàm đọc tên người dùng từ một file. Nếu file không tồn tại hoặc không đọc được, hàm này sẽ trả các lỗi đó về cho mã đã gọi hàm.

<Listing number="9-6" file-name="src/main.rs" caption="Một hàm trả lỗi về cho mã gọi bằng `match`">

<!-- Deliberately not using rustdoc_include here; the `main` function in the
file panics. We do want to include it for reader experimentation purposes, but
don't want to include it for rustdoc testing purposes. -->

```rust
{{#include ../listings/ch09-error-handling/listing-09-06/src/main.rs:here}}
```

</Listing>

Hàm này có thể được viết ngắn hơn nhiều, nhưng chúng ta sẽ bắt đầu bằng cách làm nhiều thứ thủ công để khám phá xử lý lỗi; cuối cùng, chúng ta sẽ cho thấy cách ngắn hơn. Hãy xem kiểu trả về của hàm trước: `Result<String, io::Error>`. Điều này có nghĩa là hàm đang trả về một giá trị
kiểu `Result<T, E>`, trong đó tham số generic `T` đã được điền bằng kiểu cụ thể `String` và kiểu generic `E` đã được điền bằng kiểu cụ thể `io::Error`.

Nếu hàm này thành công mà không có vấn đề gì, mã gọi hàm này sẽ nhận một giá trị `Ok` chứa một `String`—`username` mà hàm này đã đọc từ file. Nếu hàm này gặp bất kỳ vấn đề nào, mã gọi sẽ nhận một giá trị `Err` chứa một instance của `io::Error` có nhiều thông tin hơn về các vấn đề
đó. Chúng ta chọn `io::Error` làm kiểu trả về của hàm này vì đó tình cờ là kiểu của giá trị lỗi được trả về từ cả hai thao tác chúng ta đang gọi trong thân hàm có thể thất bại: hàm `File::open` và phương thức `read_to_string`.

Thân hàm bắt đầu bằng việc gọi hàm `File::open`. Sau đó, chúng ta xử lý giá trị `Result` bằng một `match` tương tự `match` trong Listing 9-4. Nếu `File::open` thành công, file handle trong biến pattern `file` trở thành giá trị trong biến khả biến `username_file` và hàm tiếp tục.
Trong trường hợp `Err`, thay vì gọi `panic!`, chúng ta dùng từ khóa `return` để return sớm khỏi hàm hoàn toàn và truyền giá trị lỗi từ `File::open`, nay nằm trong biến pattern `e`, trở lại mã gọi làm giá trị lỗi của hàm này.

Vì vậy, nếu chúng ta có một file handle trong `username_file`, hàm sau đó tạo một `String` mới trong biến `username` và gọi phương thức `read_to_string` trên file handle trong `username_file` để đọc nội dung của file vào `username`. Phương thức `read_to_string` cũng trả về một
`Result` vì nó có thể thất bại, dù `File::open` đã thành công. Vì vậy, chúng ta cần một `match` khác để xử lý `Result` đó: nếu `read_to_string` thành công, thì hàm của chúng ta đã thành công, và chúng ta trả về tên người dùng từ file hiện nằm trong `username` được bọc trong `Ok`. Nếu
`read_to_string` thất bại, chúng ta trả về giá trị lỗi theo cùng cách chúng ta đã trả về giá trị lỗi trong `match` xử lý giá trị trả về của `File::open`. Tuy nhiên, chúng ta không cần nói tường minh `return`, vì đây là biểu thức cuối cùng trong hàm.

Mã gọi đoạn mã này sau đó sẽ xử lý việc nhận được giá trị `Ok` chứa tên người dùng hoặc giá trị `Err` chứa một `io::Error`. Mã gọi sẽ quyết định làm gì với các giá trị đó. Nếu mã gọi nhận giá trị `Err`, nó có thể gọi `panic!` và làm crash chương trình, dùng một tên người dùng mặc
định, hoặc tra cứu tên người dùng từ nơi nào đó ngoài file, chẳng hạn. Chúng ta không có đủ thông tin về việc mã gọi thực sự đang cố làm gì, nên chúng ta lan truyền toàn bộ thông tin thành công hoặc lỗi lên trên để nó xử lý thích hợp.

Mẫu lan truyền lỗi này phổ biến đến mức trong Rust, Rust cung cấp toán tử dấu hỏi chấm `?` để làm điều này dễ dàng hơn.

<!-- Old headings. Do not remove or links may break. -->

<a id="a-shortcut-for-propagating-errors-the--operator"></a>

#### Lối tắt với toán tử `?` {#the--operator-shortcut}

Listing 9-7 cho thấy một cài đặt của `read_username_from_file` có cùng chức năng như trong Listing 9-6, nhưng cài đặt này dùng toán tử `?`.

<Listing number="9-7" file-name="src/main.rs" caption="Một hàm trả lỗi về cho mã gọi bằng toán tử `?`">

<!-- Deliberately not using rustdoc_include here; the `main` function in the
file panics. We do want to include it for reader experimentation purposes, but
don't want to include it for rustdoc testing purposes. -->

```rust
{{#include ../listings/ch09-error-handling/listing-09-07/src/main.rs:here}}
```

</Listing>

`?` đặt sau một giá trị `Result` được định nghĩa để hoạt động gần như giống với các biểu thức `match` mà chúng ta đã định nghĩa để xử lý các giá trị `Result` trong Listing 9-6. Nếu giá trị của `Result` là `Ok`, giá trị bên trong `Ok` sẽ được trả về từ biểu thức này, và chương trình sẽ
tiếp tục. Nếu giá trị là `Err`, `Err` sẽ được trả về từ toàn bộ hàm như thể chúng ta đã dùng từ khóa `return` để giá trị lỗi được lan truyền đến mã gọi.

Có một điểm khác biệt giữa những gì biểu thức `match` từ Listing 9-6 làm và những gì toán tử `?` làm: các giá trị lỗi được gọi toán tử `?` sẽ đi qua hàm `from`, được định nghĩa trong trait `From` của thư viện chuẩn, dùng để chuyển đổi giá trị từ một kiểu sang kiểu khác. Khi toán tử `?`
gọi hàm `from`, kiểu lỗi nhận được được chuyển đổi thành kiểu lỗi được định nghĩa trong kiểu trả về của hàm hiện tại. Điều này hữu ích khi một hàm trả về một kiểu lỗi để biểu diễn tất cả các cách hàm có thể thất bại, dù các phần có thể thất bại vì nhiều lý do khác nhau.

Ví dụ, chúng ta có thể đổi hàm `read_username_from_file` trong Listing 9-7 để trả về một kiểu lỗi tùy chỉnh tên `OurError` mà chúng ta định nghĩa. Nếu chúng ta cũng định nghĩa `impl From<io::Error> for OurError` để xây dựng một instance của `OurError` từ một `io::Error`, thì các lời gọi
toán tử `?` trong thân `read_username_from_file` sẽ gọi `from` và chuyển đổi các kiểu lỗi mà không cần thêm mã nào vào hàm.

Trong ngữ cảnh của Listing 9-7, `?` ở cuối lời gọi `File::open` sẽ trả giá trị bên trong một `Ok` cho biến `username_file`. Nếu xảy ra lỗi, toán tử `?` sẽ return sớm khỏi toàn bộ hàm và đưa bất kỳ giá trị `Err` nào cho mã gọi. Điều tương tự áp dụng cho `?` ở cuối lời gọi `read_to_string`.

Toán tử `?` loại bỏ rất nhiều mã khuôn mẫu và làm phần cài đặt của hàm này đơn giản hơn. Chúng ta thậm chí có thể rút ngắn mã này hơn nữa bằng cách nối chuỗi các lời gọi phương thức ngay sau `?`, như trong Listing 9-8.

<Listing number="9-8" file-name="src/main.rs" caption="Nối chuỗi các lời gọi phương thức sau toán tử `?`">

<!-- Deliberately not using rustdoc_include here; the `main` function in the
file panics. We do want to include it for reader experimentation purposes, but
don't want to include it for rustdoc testing purposes. -->

```rust
{{#include ../listings/ch09-error-handling/listing-09-08/src/main.rs:here}}
```

</Listing>

Chúng ta đã chuyển việc tạo `String` mới trong `username` lên đầu hàm; phần đó không thay đổi. Thay vì tạo biến `username_file`, chúng ta đã nối chuỗi lời gọi `read_to_string` trực tiếp vào kết quả của `File::open("hello.txt")?`. Chúng ta vẫn có một `?` ở cuối lời gọi `read_to_string`, và chúng
ta vẫn trả về một giá trị `Ok` chứa `username` khi cả `File::open` và `read_to_string` đều thành công thay vì trả về lỗi. Chức năng lại giống như trong Listing 9-6 và Listing 9-7; đây chỉ là một cách khác, thân thiện hơn để viết nó.

Listing 9-9 cho thấy một cách làm cho nó ngắn hơn nữa bằng `fs::read_to_string`.

<Listing number="9-9" file-name="src/main.rs" caption="Dùng `fs::read_to_string` thay vì mở rồi đọc file">

<!-- Deliberately not using rustdoc_include here; the `main` function in the
file panics. We do want to include it for reader experimentation purposes, but
don't want to include it for rustdoc testing purposes. -->

```rust
{{#include ../listings/ch09-error-handling/listing-09-09/src/main.rs:here}}
```

</Listing>

Đọc một file vào một chuỗi là thao tác khá phổ biến, nên thư viện chuẩn cung cấp hàm tiện lợi `fs::read_to_string` mở file, tạo một `String` mới, đọc nội dung file, đặt nội dung vào `String` đó, và trả về nó. Tất nhiên, dùng `fs::read_to_string` không cho chúng ta cơ hội giải thích toàn bộ việc xử lý
lỗi, nên chúng ta đã làm theo cách dài hơn trước.

<!-- Old headings. Do not remove or links may break. -->

<a id="where-the--operator-can-be-used"></a>

#### Nơi dùng toán tử `?` {#where-to-use-the--operator}

Toán tử `?` chỉ có thể được dùng trong các hàm có kiểu trả về tương thích với giá trị mà `?` được dùng trên đó. Điều này là do toán tử `?` được định nghĩa để thực hiện return sớm một giá trị ra khỏi hàm, theo cùng cách như biểu thức `match` chúng ta đã định nghĩa trong Listing 9-6. Trong
Listing 9-6, `match` đang dùng một giá trị `Result`, và nhánh return sớm trả về một giá trị `Err(e)`. Kiểu trả về của hàm phải là một `Result` để tương thích với `return` này.

Trong Listing 9-10, hãy xem lỗi chúng ta sẽ nhận nếu dùng toán tử `?` trong hàm `main` có kiểu trả về không tương thích với kiểu của giá trị mà chúng ta dùng `?` trên đó.

<Listing number="9-10" file-name="src/main.rs" caption="Cố dùng `?` trong hàm `main` trả về `()` sẽ không biên dịch được.">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch09-error-handling/listing-09-10/src/main.rs}}
```

</Listing>

Mã này mở một file, điều có thể thất bại. Toán tử `?` theo sau giá trị `Result` do `File::open` trả về, nhưng hàm `main` này có kiểu trả về `()`, không phải `Result`. Khi biên dịch mã này, chúng ta nhận thông báo lỗi sau:

```console
{{#include ../listings/ch09-error-handling/listing-09-10/output.txt}}
```

Lỗi này chỉ ra rằng chúng ta chỉ được dùng toán tử `?` trong một hàm trả về `Result`, `Option`, hoặc một kiểu khác cài đặt `FromResidual`.

Để sửa lỗi, bạn có hai lựa chọn. Một lựa chọn là đổi kiểu trả về của hàm để tương thích với giá trị bạn đang dùng toán tử `?` trên đó miễn là không có hạn chế nào ngăn cản điều đó. Lựa chọn còn lại là dùng `match` hoặc một trong các phương thức của `Result<T, E>` để xử lý `Result<T, E>` theo
bất kỳ cách nào thích hợp.

Thông báo lỗi cũng đề cập rằng `?` cũng có thể được dùng với các giá trị `Option<T>`. Như khi dùng `?` trên `Result`, bạn chỉ có thể dùng `?` trên `Option` trong một hàm trả về `Option`. Hành vi của toán tử `?` khi gọi trên `Option<T>` tương tự hành vi của nó khi gọi trên `Result<T, E>`: nếu giá
trị là `None`, `None` sẽ được return sớm từ hàm tại điểm đó. Nếu giá trị là `Some`, giá trị bên trong `Some` là giá trị kết quả của biểu thức, và hàm tiếp tục. Listing 9-11 có một ví dụ về hàm tìm ký tự cuối của dòng đầu tiên trong văn bản đã cho.

<Listing number="9-11" caption="Dùng toán tử `?` trên một giá trị `Option<T>`">

```rust
{{#rustdoc_include ../listings/ch09-error-handling/listing-09-11/src/main.rs:here}}
```

</Listing>

Hàm này trả về `Option<char>` vì có thể có một ký tự ở đó, nhưng cũng có thể không có. Mã này nhận đối số string slice `text` và gọi phương thức `lines` trên nó, trả về một iterator trên các dòng trong chuỗi. Vì hàm này muốn xem xét dòng đầu tiên, nó gọi `next` trên iterator để lấy giá trị đầu
tiên từ iterator. Nếu `text` là chuỗi rỗng, lời gọi `next` này sẽ trả về `None`, trong trường hợp đó chúng ta dùng `?` để dừng và trả về `None` từ `last_char_of_first_line`. Nếu `text` không phải chuỗi rỗng, `next` sẽ trả về một giá trị `Some` chứa một string slice của dòng đầu tiên trong `text`.

`?` trích xuất string slice, và chúng ta có thể gọi `chars` trên string slice đó để lấy một iterator các ký tự của nó. Chúng ta quan tâm đến ký tự cuối cùng trong dòng đầu tiên này, nên chúng ta gọi `last` để trả về phần tử cuối cùng trong iterator. Đây là một `Option` vì có thể dòng đầu tiên là chuỗi
rỗng; ví dụ, nếu `text` bắt đầu bằng một dòng trống nhưng có ký tự ở các dòng khác, như `"\nhi"`. Tuy nhiên, nếu có một ký tự cuối cùng ở dòng đầu tiên, nó sẽ được trả về trong variant `Some`. Toán tử `?` ở giữa cho chúng ta một cách ngắn gọn để biểu diễn logic này, cho phép chúng ta cài đặt hàm
trong một dòng. Nếu chúng ta không thể dùng toán tử `?` trên `Option`, chúng ta sẽ phải cài đặt logic này bằng nhiều lời gọi phương thức hơn hoặc một biểu thức `match`.

Lưu ý rằng bạn có thể dùng toán tử `?` trên một `Result` trong hàm trả về `Result`, và bạn có thể dùng toán tử `?` trên một `Option` trong hàm trả về `Option`, nhưng bạn không thể trộn lẫn. Toán tử `?` sẽ không tự động chuyển một `Result` thành `Option` hoặc ngược lại; trong những trường hợp đó, bạn
có thể dùng các phương thức như phương thức `ok` trên `Result` hoặc phương thức `ok_or` trên `Option` để chuyển đổi tường minh.

Cho đến giờ, tất cả các hàm `main` chúng ta đã dùng đều trả về `()`. Hàm `main` đặc biệt vì nó là điểm vào và điểm ra của một chương trình thực thi được, và có những hạn chế về kiểu trả về của nó để chương trình hoạt động như mong đợi.

May mắn là `main` cũng có thể trả về `Result<(), E>`. Listing 9-12 có mã từ Listing 9-10, nhưng chúng ta đã đổi kiểu trả về của `main` thành `Result<(), Box<dyn Error>>` và thêm một giá trị trả về `Ok(())` vào cuối. Mã này giờ sẽ biên dịch được.

<Listing number="9-12" file-name="src/main.rs" caption="Đổi `main` để trả về `Result<(), E>` cho phép dùng toán tử `?` trên các giá trị `Result`.">

```rust,ignore
{{#rustdoc_include ../listings/ch09-error-handling/listing-09-12/src/main.rs}}
```

</Listing>

Kiểu `Box<dyn Error>` là một trait object, mà chúng ta sẽ nói đến trong [“Dùng Trait Object để trừu tượng hóa hành vi chung”][trait-objects]<!-- ignore --> ở Chương 18. Hiện giờ, bạn có thể đọc `Box<dyn Error>` với nghĩa “bất kỳ loại lỗi nào”. Dùng `?` trên một giá trị `Result` trong hàm `main` với kiểu
lỗi `Box<dyn Error>` được cho phép vì nó cho phép bất kỳ giá trị `Err` nào được return sớm. Dù thân hàm `main` này sẽ chỉ trả về các lỗi kiểu `std::io::Error`, bằng cách chỉ định `Box<dyn Error>`, chữ ký này sẽ tiếp tục đúng ngay cả khi thêm mã trả về các lỗi khác vào thân của `main`.

Khi một hàm `main` trả về `Result<(), E>`, file thực thi sẽ thoát với giá trị `0` nếu `main` trả về `Ok(())` và sẽ thoát với một giá trị khác không nếu `main` trả về một giá trị `Err`. Các file thực thi viết bằng C trả về số nguyên khi chúng thoát: các chương trình thoát thành công trả về số nguyên `0`,
và các chương trình gặp lỗi trả về một số nguyên khác `0`. Rust cũng trả về số nguyên từ file thực thi để tương thích với quy ước này.

Hàm `main` có thể trả về bất kỳ kiểu nào cài đặt [trait `std::process::Termination`][termination]<!-- ignore -->, chứa một hàm `report` trả về một `ExitCode`. Hãy tham khảo tài liệu thư viện chuẩn để biết thêm thông tin về việc cài đặt trait `Termination` cho các kiểu của riêng bạn.

Giờ chúng ta đã thảo luận chi tiết về việc gọi `panic!` hay trả về `Result`, hãy quay lại chủ đề cách quyết định dùng cái nào là phù hợp trong từng trường hợp.

[handle_failure]: ch02-00-guessing-game-tutorial.html#handling-potential-failure-with-result
[trait-objects]: ch18-02-trait-objects.html#using-trait-objects-to-abstract-over-shared-behavior
[termination]: ../std/process/trait.Termination.html
