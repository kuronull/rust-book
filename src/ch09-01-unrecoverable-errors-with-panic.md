## Lỗi không thể phục hồi với `panic!` {#unrecoverable-errors-with-panic}

Đôi khi những điều tồi tệ xảy ra trong mã của bạn, và bạn không thể làm gì về điều đó. Trong những trường hợp này, Rust có macro `panic!`. Có hai cách để gây ra panic trong thực tế: bằng cách thực hiện một hành động khiến mã của chúng ta panic
(chẳng hạn truy cập array vượt quá phần cuối) hoặc bằng cách gọi tường minh macro `panic!`. Trong cả hai trường hợp, chúng ta gây ra một panic trong chương trình. Theo mặc định, các panic này sẽ in một thông báo lỗi, unwind (tháo cuộn), dọn dẹp
stack, và thoát. Thông qua một biến môi trường, bạn cũng có thể cho Rust hiển thị call stack khi panic xảy ra để dễ truy tìm nguồn gốc của panic hơn.

> ### Unwinding stack hay Abort khi phản ứng với panic
>
> Theo mặc định, khi một panic xảy ra, chương trình bắt đầu _unwinding_, nghĩa là Rust đi ngược lên stack và dọn dẹp dữ liệu từ mỗi hàm nó gặp. Tuy nhiên, đi ngược lại và dọn dẹp là rất nhiều công việc. Vì vậy Rust cho phép bạn chọn giải pháp
> thay thế là _abort_ ngay lập tức, kết thúc chương trình mà không dọn dẹp.
>
> Bộ nhớ mà chương trình đang dùng khi đó sẽ cần được hệ điều hành dọn dẹp. Nếu trong dự án của bạn cần làm file nhị phân kết quả nhỏ nhất có thể, bạn có thể chuyển từ unwinding sang aborting khi panic bằng cách thêm `panic = 'abort'` vào các
> section `[profile]` thích hợp trong file _Cargo.toml_. Ví dụ, nếu bạn muốn abort khi panic ở chế độ release, hãy thêm:
>
> ```toml
> [profile.release]
> panic = 'abort'
> ```

Hãy thử gọi `panic!` trong một chương trình đơn giản:

<Listing file-name="src/main.rs">

```rust,should_panic,panics
{{#rustdoc_include ../listings/ch09-error-handling/no-listing-01-panic/src/main.rs}}
```

</Listing>

Khi chạy chương trình, bạn sẽ thấy một kết quả như sau:

```console
{{#include ../listings/ch09-error-handling/no-listing-01-panic/output.txt}}
```

Lời gọi `panic!` gây ra thông báo lỗi nằm trong hai dòng cuối. Dòng đầu tiên cho thấy thông điệp panic của chúng ta và nơi trong mã nguồn mà panic xảy ra: _src/main.rs:2:5_ cho biết đó là dòng thứ hai, ký tự thứ năm của file
_src/main.rs_ của chúng ta.

Trong trường hợp này, dòng được chỉ ra là một phần của mã của chúng ta, và nếu chúng ta đến dòng đó, chúng ta thấy lời gọi macro `panic!`. Trong các trường hợp khác, lời gọi `panic!` có thể nằm trong mã mà mã của chúng ta gọi, và tên file cùng số dòng
được báo cáo bởi thông báo lỗi sẽ là mã của người khác nơi macro `panic!` được gọi, chứ không phải dòng mã của chúng ta cuối cùng dẫn đến lời gọi `panic!`.

<!-- Old headings. Do not remove or links may break. -->

<a id="using-a-panic-backtrace"></a>

Chúng ta có thể dùng backtrace của các hàm mà lời gọi `panic!` đến từ đó để xác định phần mã của chúng ta gây ra vấn đề. Để hiểu cách dùng backtrace của `panic!`, hãy xem một ví dụ khác và xem nó như thế nào khi một lời gọi `panic!` đến từ một thư viện vì
một lỗi trong mã của chúng ta thay vì từ mã của chúng ta gọi trực tiếp macro. Listing 9-1 có một số mã cố truy cập một chỉ số trong vector vượt quá phạm vi các chỉ số hợp lệ.

<Listing number="9-1" file-name="src/main.rs" caption="Cố truy cập một phần tử vượt quá phần cuối của vector, điều này sẽ gây ra lời gọi `panic!`">

```rust,should_panic,panics
{{#rustdoc_include ../listings/ch09-error-handling/listing-09-01/src/main.rs}}
```

</Listing>

Ở đây, chúng ta đang cố truy cập phần tử thứ 100 của vector (nằm ở chỉ số 99 vì đánh chỉ số bắt đầu từ không), nhưng vector chỉ có ba phần tử. Trong tình huống này, Rust sẽ panic. Dùng `[]` được cho là trả về một phần tử, nhưng nếu bạn truyền một chỉ số
không hợp lệ, không có phần tử nào mà Rust có thể trả về ở đây mà đúng.

Trong C, cố đọc vượt quá phần cuối của một cấu trúc dữ liệu là hành vi không xác định (undefined behavior). Bạn có thể nhận bất cứ thứ gì nằm tại vị trí trong bộ nhớ tương ứng với phần tử đó trong cấu trúc dữ liệu, dù bộ nhớ đó không thuộc cấu trúc ấy. Điều này
được gọi là _buffer overread_ và có thể dẫn đến các lỗ hổng bảo mật nếu kẻ tấn công có thể thao túng chỉ số theo cách đọc dữ liệu mà họ không được phép đọc được lưu sau cấu trúc dữ liệu.

Để bảo vệ chương trình của bạn khỏi loại lỗ hổng này, nếu bạn cố đọc một phần tử tại một chỉ số không tồn tại, Rust sẽ dừng thực thi và từ chối tiếp tục. Hãy thử và xem:

```console
{{#include ../listings/ch09-error-handling/listing-09-01/output.txt}}
```

Lỗi này chỉ vào dòng 4 của _main.rs_ nơi chúng ta cố truy cập chỉ số 99 của vector trong `v`.

Dòng `note:` cho chúng ta biết rằng chúng ta có thể đặt biến môi trường `RUST_BACKTRACE` để lấy backtrace của chính xác điều gì đã xảy ra gây ra lỗi. _Backtrace_ là danh sách tất cả các hàm đã được gọi để đến điểm này. Backtrace trong Rust hoạt động như ở các ngôn
ngữ khác: chìa khóa để đọc backtrace là bắt đầu từ trên cùng và đọc cho đến khi bạn thấy các file do bạn viết. Đó là điểm mà vấn đề bắt nguồn. Các dòng phía trên điểm đó là mã mà mã của bạn đã gọi; các dòng phía dưới là mã đã gọi mã của bạn. Các dòng trước và sau này
có thể bao gồm mã lõi của Rust, mã thư viện chuẩn, hoặc các crate bạn đang dùng. Hãy thử lấy một backtrace bằng cách đặt biến môi trường `RUST_BACKTRACE` thành bất kỳ giá trị nào ngoại trừ `0`. Listing 9-2 cho thấy kết quả tương tự những gì bạn sẽ thấy.

<!-- manual-regeneration
cd listings/ch09-error-handling/listing-09-01
RUST_BACKTRACE=1 cargo run
copy the backtrace output below
check the backtrace number mentioned in the text below the listing
-->

<Listing number="9-2" caption="Backtrace được tạo bởi lời gọi `panic!` được hiển thị khi biến môi trường `RUST_BACKTRACE` được đặt">

```console
$ RUST_BACKTRACE=1 cargo run
thread 'main' panicked at src/main.rs:4:6:
index out of bounds: the len is 3 but the index is 99
stack backtrace:
   0: rust_begin_unwind
             at /rustc/4d91de4e48198da2e33413efdcd9cd2cc0c46688/library/std/src/panicking.rs:692:5
   1: core::panicking::panic_fmt
             at /rustc/4d91de4e48198da2e33413efdcd9cd2cc0c46688/library/core/src/panicking.rs:75:14
   2: core::panicking::panic_bounds_check
             at /rustc/4d91de4e48198da2e33413efdcd9cd2cc0c46688/library/core/src/panicking.rs:273:5
   3: <usize as core::slice::index::SliceIndex<[T]>>::index
             at file:///home/.rustup/toolchains/1.85/lib/rustlib/src/rust/library/core/src/slice/index.rs:274:10
   4: core::slice::index::<impl core::ops::index::Index<I> for [T]>::index
             at file:///home/.rustup/toolchains/1.85/lib/rustlib/src/rust/library/core/src/slice/index.rs:16:9
   5: <alloc::vec::Vec<T,A> as core::ops::index::Index<I>>::index
             at file:///home/.rustup/toolchains/1.85/lib/rustlib/src/rust/library/alloc/src/vec/mod.rs:3361:9
   6: panic::main
             at ./src/main.rs:4:6
   7: core::ops::function::FnOnce::call_once
             at file:///home/.rustup/toolchains/1.85/lib/rustlib/src/rust/library/core/src/ops/function.rs:250:5
note: Some details are omitted, run with `RUST_BACKTRACE=full` for a verbose backtrace.
```

</Listing>

Thật nhiều kết quả! Kết quả chính xác bạn thấy có thể khác tùy theo hệ điều hành và phiên bản Rust. Để có backtrace với thông tin này, các debug symbol phải được bật. Debug symbol được bật theo mặc định khi dùng `cargo build` hoặc `cargo run` mà không có cờ
`--release`, như chúng ta đang làm ở đây.

Trong kết quả ở Listing 9-2, dòng 6 của backtrace chỉ vào dòng trong dự án của chúng ta gây ra vấn đề: dòng 4 của _src/main.rs_. Nếu chúng ta không muốn chương trình panic, chúng ta nên bắt đầu điều tra tại vị trí được chỉ ra bởi dòng đầu tiên nhắc đến một file
chúng ta viết. Trong Listing 9-1, nơi chúng ta cố ý viết mã sẽ panic, cách sửa panic là không yêu cầu một phần tử vượt quá phạm vi các chỉ số của vector. Khi mã của bạn panic trong tương lai, bạn sẽ cần tìm hiểu mã đang thực hiện hành động gì với những giá trị nào
để gây ra panic và mã nên làm gì thay thế.

Chúng ta sẽ quay lại `panic!` và khi nào nên và không nên dùng `panic!` để xử lý các điều kiện lỗi trong mục [“Nên `panic!` hay không nên `panic!`”][to-panic-or-not-to-panic]<!-- ignore --> ở phần sau của chương này. Tiếp theo, chúng ta sẽ xem cách phục hồi sau
lỗi bằng `Result`.

[to-panic-or-not-to-panic]: ch09-03-to-panic-or-not-to-panic.html#to-panic-or-not-to-panic
