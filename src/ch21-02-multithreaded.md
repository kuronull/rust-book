<!-- Old headings. Do not remove or links may break. -->

<a id="turning-our-single-threaded-server-into-a-multithreaded-server"></a>
<a id="from-single-threaded-to-multithreaded-server"></a>

## Từ máy chủ đơn luồng đến đa luồng {#from-a-single-threaded-to-a-multithreaded-server}

Hiện giờ, máy chủ sẽ xử lý lần lượt từng yêu cầu, nghĩa là nó sẽ không xử lý kết nối thứ hai cho đến khi kết nối đầu tiên xử lý xong. Nếu máy chủ nhận ngày càng nhiều yêu cầu, việc thực thi tuần tự này sẽ ngày càng kém tối ưu. Nếu máy chủ nhận một yêu cầu mất nhiều thời gian để xử lý, các yêu cầu sau sẽ phải đợi cho đến khi yêu cầu dài đó xong, dù các yêu cầu mới có thể được xử lý nhanh. Chúng ta sẽ cần sửa điều này, nhưng trước tiên hãy xem vấn đề đang diễn ra.

<!-- Old headings. Do not remove or links may break. -->

<a id="simulating-a-slow-request-in-the-current-server-implementation"></a>

### Mô phỏng một yêu cầu chậm {#simulating-a-slow-request}

Chúng ta sẽ xem một yêu cầu xử lý chậm có thể ảnh hưởng đến các yêu cầu khác gửi đến cài đặt máy chủ hiện tại của chúng ta thế nào. Listing 21-10 cài đặt việc xử lý một yêu cầu tới _/sleep_ với một phản hồi chậm được mô phỏng sẽ khiến máy chủ ngủ năm giây trước khi phản hồi.

<Listing number="21-10" file-name="src/main.rs" caption="Mô phỏng một yêu cầu chậm bằng cách ngủ năm giây">

```rust,no_run
{{#rustdoc_include ../listings/ch21-web-server/listing-21-10/src/main.rs:here}}
```

</Listing>

Chúng ta đã chuyển từ `if` sang `match` vì giờ có ba trường hợp. Chúng ta cần khớp tường minh trên một slice của `request_line` để so khớp pattern với các giá trị string literal; `match` không tự động tham chiếu và giải tham chiếu, như phương thức so sánh bằng.

Nhánh đầu tiên giống khối `if` từ Listing 21-9. Nhánh thứ hai khớp một yêu cầu tới _/sleep_. Khi nhận yêu cầu đó, máy chủ sẽ ngủ năm giây trước khi hiển thị trang HTML thành công. Nhánh thứ ba giống khối `else` từ Listing 21-9.

Bạn có thể thấy máy chủ của chúng ta nguyên thủy đến mức nào: các thư viện thực sẽ xử lý việc nhận diện nhiều yêu cầu theo cách ít dài dòng hơn nhiều!

Khởi động máy chủ bằng `cargo run`. Sau đó, mở hai cửa sổ trình duyệt: một cho _http://127.0.0.1:7878_ và một cho _http://127.0.0.1:7878/sleep_. Nếu bạn nhập URI _/_ vài lần, như trước, bạn sẽ thấy nó phản hồi nhanh. Nhưng nếu bạn nhập _/sleep_ rồi tải _/_, bạn sẽ thấy _/_ đợi cho đến khi `sleep` ngủ đủ năm giây trước khi tải.

Có nhiều kỹ thuật chúng ta có thể dùng để tránh các yêu cầu bị tồn đọng sau một yêu cầu chậm, bao gồm dùng async như chúng ta đã làm ở Chương 17; kỹ thuật chúng ta sẽ cài đặt là một thread pool.

### Cải thiện thông lượng bằng Thread Pool {#improving-throughput-with-a-thread-pool}

Một _thread pool_ là một nhóm các thread đã được sinh ra, sẵn sàng và đang chờ để xử lý một tác vụ. Khi chương trình nhận một tác vụ mới, nó gán một trong các thread trong pool cho tác vụ, và thread đó sẽ xử lý tác vụ. Các thread còn lại trong pool sẵn sàng xử lý bất kỳ tác vụ nào khác đến trong khi thread đầu tiên đang xử lý. Khi thread đầu tiên xử lý xong tác vụ của nó, nó được trả về pool các thread nhàn rỗi, sẵn sàng xử lý một tác vụ mới. Một thread pool cho phép bạn xử lý các kết nối đồng thời, tăng thông lượng của máy chủ.

Chúng ta sẽ giới hạn số thread trong pool ở một số nhỏ để bảo vệ chúng ta khỏi các cuộc tấn công DoS; nếu chương trình của chúng ta tạo một thread mới cho mỗi yêu cầu khi nó đến, một người gửi 10 triệu yêu cầu đến máy chủ của chúng ta có thể gây tàn phá bằng cách dùng hết tất cả tài nguyên của máy chủ và làm việc xử lý yêu cầu đình trệ.

Thay vì sinh số thread không giới hạn, chúng ta sẽ có một số lượng thread cố định đang chờ trong pool. Các yêu cầu đến được gửi đến pool để xử lý. Pool sẽ duy trì một hàng đợi các yêu cầu đến. Mỗi thread trong pool sẽ lấy một yêu cầu từ hàng đợi này, xử lý yêu cầu, rồi hỏi hàng đợi một yêu cầu khác. Với thiết kế này, chúng ta có thể xử lý đồng thời tối đa _`N`_ yêu cầu, với _`N`_ là số thread. Nếu mỗi thread đang phản hồi một yêu cầu chạy lâu, các yêu cầu sau vẫn có thể bị tồn đọng trong hàng đợi, nhưng chúng ta đã tăng số yêu cầu chạy lâu mà chúng ta có thể xử lý trước khi đạt đến điểm đó.

Kỹ thuật này chỉ là một trong nhiều cách để cải thiện thông lượng của một máy chủ web. Các tùy chọn khác bạn có thể khám phá là mô hình fork/join, mô hình async I/O đơn luồng và mô hình async I/O đa luồng. Nếu bạn quan tâm đến chủ đề này, bạn có thể đọc thêm về các giải pháp khác và thử cài đặt chúng; với một ngôn ngữ cấp thấp như Rust, tất cả các tùy chọn này đều khả thi.

Trước khi bắt đầu cài đặt một thread pool, hãy nói về việc dùng pool nên trông như thế nào. Khi bạn đang cố thiết kế mã, viết giao diện client trước có thể giúp định hướng thiết kế của bạn. Viết API của mã sao cho nó được cấu trúc theo cách bạn muốn gọi; sau đó, cài đặt chức năng trong cấu trúc đó thay vì cài đặt chức năng rồi mới thiết kế API công khai.

Tương tự cách chúng ta dùng phát triển hướng kiểm thử (test-driven development) trong dự án ở Chương 12, chúng ta sẽ dùng phát triển hướng trình biên dịch (compiler-driven development) ở đây. Chúng ta sẽ viết mã gọi các hàm chúng ta muốn, rồi chúng ta sẽ xem các lỗi từ trình biên dịch để xác định nên thay đổi gì tiếp theo để làm mã hoạt động. Tuy nhiên, trước khi làm vậy, chúng ta sẽ khám phá kỹ thuật mà chúng ta sẽ không dùng làm điểm khởi đầu.

<!-- Old headings. Do not remove or links may break. -->

<a id="code-structure-if-we-could-spawn-a-thread-for-each-request"></a>

#### Sinh một thread cho mỗi yêu cầu {#spawning-a-thread-for-each-request}

Đầu tiên, hãy khám phá mã của chúng ta có thể trông như thế nào nếu nó tạo một thread mới cho mỗi kết nối. Như đã đề cập trước đó, đây không phải kế hoạch cuối cùng của chúng ta do các vấn đề của việc có thể sinh số lượng thread không giới hạn, nhưng đó là điểm khởi đầu để có một máy chủ đa luồng hoạt động trước. Sau đó, chúng ta sẽ thêm thread pool như một cải tiến, và việc đối chiếu hai giải pháp sẽ dễ hơn.

Listing 21-11 cho thấy các thay đổi cần thực hiện trong `main` để sinh một thread mới xử lý mỗi stream trong vòng lặp `for`.

<Listing number="21-11" file-name="src/main.rs" caption="Sinh một thread mới cho mỗi stream">

```rust,no_run
{{#rustdoc_include ../listings/ch21-web-server/listing-21-11/src/main.rs:here}}
```

</Listing>

Như bạn đã học ở Chương 16, `thread::spawn` sẽ tạo một thread mới rồi chạy mã trong closure trong thread mới. Nếu bạn chạy mã này và tải _/sleep_ trong trình duyệt, rồi _/_ trong hai tab trình duyệt nữa, bạn sẽ thấy các yêu cầu tới _/_ không phải đợi _/sleep_ xong. Tuy nhiên, như chúng ta đã đề cập, điều này cuối cùng sẽ làm quá tải hệ thống vì bạn sẽ tạo thread mới mà không có giới hạn.

Bạn cũng có thể nhớ từ Chương 17 rằng đây chính xác là loại tình huống mà async và await thực sự tỏa sáng! Hãy ghi nhớ điều đó khi chúng ta xây dựng thread pool và nghĩ xem mọi thứ sẽ khác hay giống thế nào với async.

<!-- Old headings. Do not remove or links may break. -->

<a id="creating-a-similar-interface-for-a-finite-number-of-threads"></a>

#### Tạo một số lượng thread hữu hạn {#creating-a-finite-number-of-threads}

Chúng ta muốn thread pool của mình hoạt động theo cách tương tự, quen thuộc để việc chuyển từ thread sang thread pool không đòi hỏi các thay đổi lớn đối với mã dùng API của chúng ta. Listing 21-12 cho thấy giao diện giả định của một struct `ThreadPool` chúng ta muốn dùng thay cho `thread::spawn`.

<Listing number="21-12" file-name="src/main.rs" caption="Giao diện `ThreadPool` lý tưởng của chúng ta">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch21-web-server/listing-21-12/src/main.rs:here}}
```

</Listing>

Chúng ta dùng `ThreadPool::new` để tạo một thread pool mới với số thread có thể cấu hình, trong trường hợp này là bốn. Sau đó, trong vòng lặp `for`, `pool.execute` có giao diện tương tự `thread::spawn` ở chỗ nó nhận một closure mà pool nên chạy cho mỗi stream. Chúng ta cần cài đặt `pool.execute` để nó nhận closure và đưa nó cho một thread trong pool chạy. Mã này chưa biên dịch được, nhưng chúng ta sẽ thử để trình biên dịch có thể hướng dẫn chúng ta cách sửa.

<!-- Old headings. Do not remove or links may break. -->

<a id="building-the-threadpool-struct-using-compiler-driven-development"></a>

#### Xây dựng `ThreadPool` bằng phát triển hướng trình biên dịch {#building-threadpool-using-compiler-driven-development}

Thực hiện các thay đổi trong Listing 21-12 vào _src/main.rs_, rồi hãy dùng các lỗi trình biên dịch từ `cargo check` để dẫn dắt việc phát triển của chúng ta. Đây là lỗi đầu tiên chúng ta nhận được:

```console
{{#include ../listings/ch21-web-server/listing-21-12/output.txt}}
```

Tuyệt! Lỗi này cho chúng ta biết chúng ta cần một kiểu hoặc module `ThreadPool`, nên chúng ta sẽ xây dựng một cái ngay bây giờ. Cài đặt `ThreadPool` của chúng ta sẽ độc lập với loại công việc mà máy chủ web đang làm. Vì vậy, hãy chuyển crate `hello` từ binary crate sang library crate để chứa cài đặt `ThreadPool` của chúng ta. Sau khi chuyển sang library crate, chúng ta cũng có thể dùng thư viện thread pool riêng biệt cho bất kỳ công việc nào chúng ta muốn làm bằng thread pool, không chỉ để phục vụ các yêu cầu web.

Tạo một file _src/lib.rs_ chứa nội dung sau, là định nghĩa đơn giản nhất của một struct `ThreadPool` mà chúng ta có thể có lúc này:

<Listing file-name="src/lib.rs">

```rust,noplayground
{{#rustdoc_include ../listings/ch21-web-server/no-listing-01-define-threadpool-struct/src/lib.rs}}
```

</Listing>


Sau đó, sửa file _main.rs_ để đưa `ThreadPool` vào phạm vi từ library crate bằng cách thêm mã sau vào đầu _src/main.rs_:

<Listing file-name="src/main.rs">

```rust,ignore
{{#rustdoc_include ../listings/ch21-web-server/no-listing-01-define-threadpool-struct/src/main.rs:here}}
```

</Listing>

Mã này vẫn chưa hoạt động, nhưng hãy kiểm tra lại để nhận lỗi tiếp theo cần xử lý:

```console
{{#include ../listings/ch21-web-server/no-listing-01-define-threadpool-struct/output.txt}}
```

Lỗi này cho biết tiếp theo chúng ta cần tạo một hàm liên kết tên `new` cho `ThreadPool`. Chúng ta cũng biết rằng `new` cần có một tham số có thể nhận `4` làm đối số và nên trả về một instance `ThreadPool`. Hãy cài đặt hàm `new` đơn giản nhất có các đặc điểm đó:

<Listing file-name="src/lib.rs">

```rust,noplayground
{{#rustdoc_include ../listings/ch21-web-server/no-listing-02-impl-threadpool-new/src/lib.rs}}
```

</Listing>

Chúng ta chọn `usize` làm kiểu của tham số `size` vì chúng ta biết số thread âm thì vô nghĩa. Chúng ta cũng biết chúng ta sẽ dùng số `4` này làm số phần tử trong một tập hợp các thread, đó là mục đích của kiểu `usize`, như đã thảo luận trong mục [“Kiểu số nguyên”][integer-types]<!-- ignore --> ở Chương 3.

Hãy kiểm tra lại mã:

```console
{{#include ../listings/ch21-web-server/no-listing-02-impl-threadpool-new/output.txt}}
```

Giờ lỗi xảy ra vì chúng ta chưa có phương thức `execute` trên `ThreadPool`. Hãy nhớ từ mục [“Tạo một số lượng thread hữu hạn”](#creating-a-finite-number-of-threads)<!-- ignore --> rằng chúng ta đã quyết định thread pool của mình nên có một giao diện tương tự `thread::spawn`. Ngoài ra, chúng ta sẽ cài đặt hàm `execute` để nó nhận closure được đưa cho và đưa nó cho một thread nhàn rỗi trong pool chạy.

Chúng ta sẽ định nghĩa phương thức `execute` trên `ThreadPool` để nhận một closure làm tham số. Hãy nhớ từ mục [“Di chuyển giá trị đã nắm bắt ra khỏi Closure”][moving-out-of-closures]<!-- ignore --> ở Chương 13 rằng chúng ta có thể nhận closure làm tham số với ba trait khác nhau: `Fn`, `FnMut` và `FnOnce`. Chúng ta cần quyết định dùng loại closure nào ở đây. Chúng ta biết cuối cùng chúng ta sẽ làm điều gì đó tương tự cài đặt `thread::spawn` của thư viện chuẩn, nên chúng ta có thể xem chữ ký của `thread::spawn` có những ràng buộc nào trên tham số của nó. Tài liệu cho chúng ta thấy như sau:

```rust,ignore
pub fn spawn<F, T>(f: F) -> JoinHandle<T>
    where
        F: FnOnce() -> T,
        F: Send + 'static,
        T: Send + 'static,
```

Tham số kiểu `F` là cái chúng ta quan tâm ở đây; tham số kiểu `T` liên quan đến giá trị trả về, và chúng ta không quan tâm đến nó. Chúng ta có thể thấy `spawn` dùng `FnOnce` làm trait bound trên `F`. Đây có lẽ cũng là cái chúng ta muốn, vì cuối cùng chúng ta sẽ truyền đối số nhận được trong `execute` cho `spawn`. Chúng ta có thể tự tin hơn rằng `FnOnce` là trait chúng ta muốn dùng vì thread chạy một yêu cầu sẽ chỉ thực thi closure của yêu cầu đó một lần, khớp với `Once` trong `FnOnce`.

Tham số kiểu `F` cũng có trait bound `Send` và lifetime bound `'static`, hữu ích trong tình huống của chúng ta: chúng ta cần `Send` để chuyển closure từ thread này sang thread khác và `'static` vì chúng ta không biết thread sẽ mất bao lâu để thực thi. Hãy tạo một phương thức `execute` trên `ThreadPool` sẽ nhận một tham số generic kiểu `F` với các ràng buộc này:

<Listing file-name="src/lib.rs">

```rust,noplayground
{{#rustdoc_include ../listings/ch21-web-server/no-listing-03-define-execute/src/lib.rs:here}}
```

</Listing>

Chúng ta vẫn dùng `()` sau `FnOnce` vì `FnOnce` này biểu diễn một closure không nhận tham số và trả về kiểu unit `()`. Giống như định nghĩa hàm, kiểu trả về có thể được bỏ khỏi chữ ký, nhưng ngay cả khi chúng ta không có tham số, chúng ta vẫn cần dấu ngoặc đơn.

Một lần nữa, đây là cài đặt đơn giản nhất của phương thức `execute`: nó không làm gì, nhưng chúng ta chỉ đang cố làm mã biên dịch được. Hãy kiểm tra lại:

```console
{{#include ../listings/ch21-web-server/no-listing-03-define-execute/output.txt}}
```

Nó biên dịch được! Nhưng lưu ý rằng nếu bạn thử `cargo run` và thực hiện một yêu cầu trong trình duyệt, bạn sẽ thấy các lỗi trong trình duyệt mà chúng ta đã thấy ở đầu chương. Thư viện của chúng ta thực sự chưa gọi closure được truyền cho `execute`!

> Lưu ý: Một câu nói bạn có thể nghe về các ngôn ngữ có trình biên dịch nghiêm ngặt, như Haskell và Rust, là “Nếu mã biên dịch được thì nó chạy đúng.” Nhưng câu nói này không đúng phổ quát. Dự án của chúng ta biên dịch được, nhưng nó hoàn toàn không làm gì cả! Nếu chúng ta đang xây dựng một dự án thật, hoàn chỉnh, đây sẽ là thời điểm tốt để bắt đầu viết unit test để kiểm tra rằng mã biên dịch được _và_ có hành vi chúng ta muốn.

Hãy cân nhắc: điều gì sẽ khác ở đây nếu chúng ta thực thi một future thay vì một closure?

#### Kiểm tra số lượng thread trong `new` {#validating-the-number-of-threads-in-new}

Chúng ta chưa làm gì với các tham số của `new` và `execute`. Hãy cài đặt thân của các hàm này với hành vi chúng ta muốn. Để bắt đầu, hãy nghĩ về `new`. Trước đó chúng ta đã chọn một kiểu không dấu cho tham số `size` vì một pool với số thread âm là vô nghĩa. Tuy nhiên, một pool với không thread cũng vô nghĩa, nhưng không là một `usize` hoàn toàn hợp lệ. Chúng ta sẽ thêm mã kiểm tra `size` lớn hơn không trước khi trả về một instance `ThreadPool`, và chúng ta sẽ cho chương trình panic nếu nhận không bằng cách dùng macro `assert!`, như trong Listing 21-13.

<Listing number="21-13" file-name="src/lib.rs" caption="Cài đặt `ThreadPool::new` để panic nếu `size` bằng không">

```rust,noplayground
{{#rustdoc_include ../listings/ch21-web-server/listing-21-13/src/lib.rs:here}}
```

</Listing>

Chúng ta cũng đã thêm một số tài liệu cho `ThreadPool` bằng doc comment. Lưu ý rằng chúng ta đã theo các thực hành tài liệu tốt bằng cách thêm một mục nêu ra các tình huống mà hàm của chúng ta có thể panic, như đã thảo luận ở Chương 14. Hãy thử chạy `cargo doc --open` và nhấp vào struct `ThreadPool` để xem tài liệu được sinh cho `new` trông như thế nào!

Thay vì thêm macro `assert!` như chúng ta đã làm ở đây, chúng ta có thể đổi `new` thành `build` và trả về một `Result` như chúng ta đã làm với `Config::build` trong dự án I/O ở Listing 12-9. Nhưng trong trường hợp này chúng ta đã quyết định rằng việc cố tạo một thread pool không có thread nào nên là một lỗi không thể phục hồi. Nếu bạn cảm thấy tham vọng, hãy thử viết một hàm tên `build` với chữ ký sau để so sánh với hàm `new`:

```rust,ignore
pub fn build(size: usize) -> Result<ThreadPool, PoolCreationError> {
```

#### Tạo không gian để lưu các thread {#creating-space-to-store-the-threads}

Giờ chúng ta đã có cách để biết mình có số lượng thread hợp lệ để lưu trong pool, chúng ta có thể tạo các thread đó và lưu chúng trong struct `ThreadPool` trước khi trả về struct. Nhưng làm sao chúng ta “lưu” một thread? Hãy xem lại chữ ký `thread::spawn`:

```rust,ignore
pub fn spawn<F, T>(f: F) -> JoinHandle<T>
    where
        F: FnOnce() -> T,
        F: Send + 'static,
        T: Send + 'static,
```

Hàm `spawn` trả về một `JoinHandle<T>`, với `T` là kiểu mà closure trả về. Hãy thử dùng `JoinHandle` luôn và xem điều gì xảy ra. Trong trường hợp của chúng ta, các closure chúng ta truyền cho thread pool sẽ xử lý kết nối và không trả về gì, nên `T` sẽ là kiểu unit `()`.

Mã trong Listing 21-14 sẽ biên dịch, nhưng nó chưa tạo thread nào. Chúng ta đã đổi định nghĩa của `ThreadPool` để chứa một vector các instance `thread::JoinHandle<()>`, khởi tạo vector với sức chứa `size`, thiết lập một vòng lặp `for` sẽ chạy một số mã để tạo các thread, và trả về một instance `ThreadPool` chứa chúng.

<Listing number="21-14" file-name="src/lib.rs" caption="Tạo một vector để `ThreadPool` chứa các thread">

```rust,ignore,not_desired_behavior
{{#rustdoc_include ../listings/ch21-web-server/listing-21-14/src/lib.rs:here}}
```

</Listing>

Chúng ta đã đưa `std::thread` vào phạm vi trong library crate vì chúng ta đang dùng `thread::JoinHandle` làm kiểu của các phần tử trong vector trong `ThreadPool`.

Khi nhận một kích thước hợp lệ, `ThreadPool` của chúng ta tạo một vector mới có thể chứa `size` phần tử. Hàm `with_capacity` thực hiện cùng tác vụ như `Vec::new` nhưng với một khác biệt quan trọng: nó cấp phát trước không gian trong vector. Vì chúng ta biết cần lưu `size` phần tử trong vector, việc cấp phát này trước hơi hiệu quả hơn dùng `Vec::new`, vốn tự thay đổi kích thước khi các phần tử được chèn.

Khi bạn chạy `cargo check` lần nữa, nó sẽ thành công.

<!-- Old headings. Do not remove or links may break. -->
<a id ="a-worker-struct-responsible-for-sending-code-from-the-threadpool-to-a-thread"></a>

#### Gửi mã từ `ThreadPool` đến một Thread {#sending-code-from-the-threadpool-to-a-thread}

Chúng ta đã để lại một chú thích trong vòng lặp `for` ở Listing 21-14 về việc tạo thread. Ở đây, chúng ta sẽ xem cách thực sự tạo thread. Thư viện chuẩn cung cấp `thread::spawn` như một cách tạo thread, và `thread::spawn` mong nhận một số mã mà thread nên chạy ngay khi thread được tạo. Tuy nhiên, trong trường hợp của chúng ta, chúng ta muốn tạo các thread và để chúng _chờ_ mã mà chúng ta sẽ gửi sau. Cài đặt thread của thư viện chuẩn không bao gồm cách nào để làm điều đó; chúng ta phải cài đặt thủ công.

Chúng ta sẽ cài đặt hành vi này bằng cách đưa vào một cấu trúc dữ liệu mới giữa `ThreadPool` và các thread sẽ quản lý hành vi mới này. Chúng ta sẽ gọi cấu trúc dữ liệu này là _Worker_, một thuật ngữ phổ biến trong các cài đặt pooling. `Worker` nhận mã cần chạy và chạy mã đó trong thread của nó.

Hãy nghĩ đến những người làm việc trong bếp của một nhà hàng: các nhân viên đợi cho đến khi các đơn hàng từ khách đến, rồi họ chịu trách nhiệm nhận các đơn đó và thực hiện chúng.

Thay vì lưu một vector các instance `JoinHandle<()>` trong thread pool, chúng ta sẽ lưu các instance của struct `Worker`. Mỗi `Worker` sẽ lưu một instance `JoinHandle<()>` duy nhất. Sau đó, chúng ta sẽ cài đặt một phương thức trên `Worker` sẽ nhận một closure mã cần chạy và gửi nó đến thread đang chạy sẵn để thực thi. Chúng ta cũng sẽ cho mỗi `Worker` một `id` để chúng ta có thể phân biệt giữa các instance `Worker` khác nhau trong pool khi ghi log hoặc debug.

Đây là quy trình mới sẽ xảy ra khi chúng ta tạo một `ThreadPool`. Chúng ta sẽ cài đặt mã gửi closure đến thread sau khi thiết lập `Worker` theo cách này:

1. Định nghĩa một struct `Worker` chứa một `id` và một `JoinHandle<()>`.
2. Đổi `ThreadPool` để chứa một vector các instance `Worker`.
3. Định nghĩa một hàm `Worker::new` nhận một số `id` và trả về một instance `Worker` chứa `id` và một thread được sinh với một closure rỗng.
4. Trong `ThreadPool::new`, dùng bộ đếm vòng lặp `for` để sinh một `id`, tạo một `Worker` mới với `id` đó, và lưu `Worker` vào vector.

Nếu bạn sẵn sàng cho một thử thách, hãy thử tự cài đặt các thay đổi này trước khi xem mã trong Listing 21-15.

Sẵn sàng chưa? Đây là Listing 21-15 với một cách thực hiện các sửa đổi trên.

<Listing number="21-15" file-name="src/lib.rs" caption="Sửa `ThreadPool` để chứa các instance `Worker` thay vì chứa trực tiếp các thread">

```rust,noplayground
{{#rustdoc_include ../listings/ch21-web-server/listing-21-15/src/lib.rs:here}}
```

</Listing>

Chúng ta đã đổi tên trường trên `ThreadPool` từ `threads` thành `workers` vì giờ nó đang chứa các instance `Worker` thay vì các instance `JoinHandle<()>`. Chúng ta dùng bộ đếm trong vòng lặp `for` làm đối số cho `Worker::new`, và chúng ta lưu mỗi `Worker` mới trong vector tên `workers`.

Mã bên ngoài (như máy chủ của chúng ta trong _src/main.rs_) không cần biết các chi tiết cài đặt về việc dùng một struct `Worker` trong `ThreadPool`, nên chúng ta làm struct `Worker` và hàm `new` của nó là private. Hàm `Worker::new` dùng `id` chúng ta đưa và lưu một instance `JoinHandle<()>` được tạo bằng cách sinh một thread mới dùng một closure rỗng.

> Lưu ý: Nếu hệ điều hành không thể tạo một thread vì không đủ tài nguyên hệ thống, `thread::spawn` sẽ panic. Điều đó sẽ khiến toàn bộ máy chủ của chúng ta panic, dù việc tạo một số thread có thể thành công. Để đơn giản, hành vi này là ổn, nhưng trong một cài đặt thread pool production, bạn có thể muốn dùng [`std::thread::Builder`][builder]<!-- ignore --> và phương thức [`spawn`][builder-spawn]<!-- ignore --> của nó, trả về `Result` thay vào đó.

Mã này sẽ biên dịch và sẽ lưu số lượng instance `Worker` mà chúng ta chỉ định làm đối số cho `ThreadPool::new`. Nhưng chúng ta _vẫn_ chưa xử lý closure mà chúng ta nhận trong `execute`. Hãy xem cách làm điều đó tiếp theo.

#### Gửi yêu cầu đến Thread qua Channel {#sending-requests-to-threads-via-channels}

Vấn đề tiếp theo chúng ta sẽ giải quyết là các closure được đưa cho `thread::spawn` hoàn toàn không làm gì. Hiện tại, chúng ta nhận closure muốn thực thi trong phương thức `execute`. Nhưng chúng ta cần đưa cho `thread::spawn` một closure để chạy khi chúng ta tạo mỗi `Worker` trong quá trình tạo `ThreadPool`.

Chúng ta muốn các struct `Worker` vừa tạo lấy mã cần chạy từ một hàng đợi được `ThreadPool` giữ và gửi mã đó đến thread của nó để chạy.

Các channel chúng ta đã học ở Chương 16—một cách đơn giản để giao tiếp giữa hai thread—sẽ hoàn hảo cho trường hợp sử dụng này. Chúng ta sẽ dùng một channel làm hàng đợi các job, và `execute` sẽ gửi một job từ `ThreadPool` đến các instance `Worker`, chúng sẽ gửi job đến thread của chúng. Đây là kế hoạch:

1. `ThreadPool` sẽ tạo một channel và giữ lấy sender.
2. Mỗi `Worker` sẽ giữ lấy receiver.
3. Chúng ta sẽ tạo một struct `Job` mới sẽ chứa các closure chúng ta muốn gửi xuống channel.
4. Phương thức `execute` sẽ gửi job nó muốn thực thi qua sender.
5. Trong thread của nó, `Worker` sẽ lặp qua receiver của nó và thực thi các closure của bất kỳ job nào nó nhận được.

Hãy bắt đầu bằng cách tạo một channel trong `ThreadPool::new` và giữ sender trong instance `ThreadPool`, như trong Listing 21-16. Struct `Job` hiện chưa chứa gì nhưng sẽ là kiểu phần tử chúng ta gửi xuống channel.

<Listing number="21-16" file-name="src/lib.rs" caption="Sửa `ThreadPool` để lưu sender của một channel truyền các instance `Job`">

```rust,noplayground
{{#rustdoc_include ../listings/ch21-web-server/listing-21-16/src/lib.rs:here}}
```

</Listing>

Trong `ThreadPool::new`, chúng ta tạo channel mới và cho pool giữ sender. Điều này sẽ biên dịch thành công.

Hãy thử truyền một receiver của channel vào mỗi `Worker` khi thread pool tạo channel. Chúng ta biết chúng ta muốn dùng receiver trong thread mà các instance `Worker` sinh ra, nên chúng ta sẽ tham chiếu tham số `receiver` trong closure. Mã trong Listing 21-17 sẽ chưa hoàn toàn biên dịch được.

<Listing number="21-17" file-name="src/lib.rs" caption="Truyền receiver cho mỗi `Worker`">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch21-web-server/listing-21-17/src/lib.rs:here}}
```

</Listing>

Chúng ta đã thực hiện một số thay đổi nhỏ và đơn giản: chúng ta truyền receiver vào `Worker::new`, rồi chúng ta dùng nó bên trong closure.

Khi chúng ta thử kiểm tra mã này, chúng ta nhận lỗi này:

```console
{{#include ../listings/ch21-web-server/listing-21-17/output.txt}}
```

Mã đang cố truyền `receiver` cho nhiều instance `Worker`. Điều này sẽ không hoạt động, như bạn nhớ từ Chương 16: cài đặt channel mà Rust cung cấp là nhiều _producer_, một _consumer_. Điều này nghĩa là chúng ta không thể chỉ clone đầu tiêu thụ của channel để sửa mã này. Chúng ta cũng không muốn gửi một thông điệp nhiều lần đến nhiều consumer; chúng ta muốn một danh sách thông điệp với nhiều instance `Worker` sao cho mỗi thông điệp được xử lý một lần.

Ngoài ra, lấy một job khỏi hàng đợi channel liên quan đến việc thay đổi `receiver`, nên các thread cần một cách an toàn để chia sẻ và sửa đổi `receiver`; nếu không, chúng ta có thể gặp race condition (như đã đề cập ở Chương 16).

Hãy nhớ các con trỏ thông minh an toàn luồng đã thảo luận ở Chương 16: để chia sẻ ownership qua nhiều thread và cho phép các thread thay đổi giá trị, chúng ta cần dùng `Arc<Mutex<T>>`. Kiểu `Arc` sẽ cho phép nhiều instance `Worker` sở hữu receiver, và `Mutex` sẽ đảm bảo chỉ một `Worker` lấy job từ receiver tại một thời điểm. Listing 21-18 cho thấy các thay đổi chúng ta cần thực hiện.

<Listing number="21-18" file-name="src/lib.rs" caption="Chia sẻ receiver giữa các instance `Worker` bằng `Arc` và `Mutex`">

```rust,noplayground
{{#rustdoc_include ../listings/ch21-web-server/listing-21-18/src/lib.rs:here}}
```

</Listing>

Trong `ThreadPool::new`, chúng ta đặt receiver vào một `Arc` và một `Mutex`. Với mỗi `Worker` mới, chúng ta clone `Arc` để tăng số đếm tham chiếu để các instance `Worker` có thể chia sẻ ownership của receiver.

Với những thay đổi này, mã biên dịch được! Chúng ta sắp đến nơi rồi!

#### Cài đặt phương thức `execute` {#implementing-the-execute-method}

Hãy cuối cùng cài đặt phương thức `execute` trên `ThreadPool`. Chúng ta cũng sẽ đổi `Job` từ một struct thành một type alias cho một trait object chứa kiểu closure mà `execute` nhận. Như đã thảo luận trong mục [“Từ đồng nghĩa kiểu và Type Alias”][type-aliases]<!-- ignore --> ở Chương 20, type alias cho phép chúng ta làm các kiểu dài ngắn hơn để dễ dùng. Hãy xem Listing 21-19.

<Listing number="21-19" file-name="src/lib.rs" caption="Tạo một type alias `Job` cho một `Box` chứa mỗi closure rồi gửi job xuống channel">

```rust,noplayground
{{#rustdoc_include ../listings/ch21-web-server/listing-21-19/src/lib.rs:here}}
```

</Listing>

Sau khi tạo một instance `Job` mới dùng closure chúng ta nhận trong `execute`, chúng ta gửi job đó xuống đầu gửi của channel. Chúng ta gọi `unwrap` trên `send` cho trường hợp việc gửi thất bại. Điều này có thể xảy ra nếu, ví dụ, chúng ta dừng tất cả các thread của mình thực thi, nghĩa là đầu nhận đã ngừng nhận thông điệp mới. Hiện giờ, chúng ta không thể dừng các thread của mình thực thi: các thread tiếp tục thực thi miễn là pool còn tồn tại. Lý do chúng ta dùng `unwrap` là chúng ta biết trường hợp thất bại sẽ không xảy ra, nhưng trình biên dịch không biết điều đó.

Nhưng chúng ta chưa xong! Trong `Worker`, closure của chúng ta được truyền cho `thread::spawn` vẫn chỉ _tham chiếu_ đến đầu nhận của channel. Thay vào đó, chúng ta cần closure lặp mãi mãi, hỏi đầu nhận của channel một job và chạy job khi nó nhận được. Hãy thực hiện thay đổi trong Listing 21-20 cho `Worker::new`.

<Listing number="21-20" file-name="src/lib.rs" caption="Nhận và thực thi các job trong thread của instance `Worker`">

```rust,noplayground
{{#rustdoc_include ../listings/ch21-web-server/listing-21-20/src/lib.rs:here}}
```

</Listing>

Ở đây, đầu tiên chúng ta gọi `lock` trên `receiver` để lấy mutex, rồi chúng ta gọi `unwrap` để panic trên bất kỳ lỗi nào. Lấy một lock có thể thất bại nếu mutex ở trạng thái _poisoned_ (bị nhiễm độc), có thể xảy ra nếu một thread khác panic trong khi giữ lock thay vì giải phóng lock. Trong tình huống này, gọi `unwrap` để thread này panic là hành động đúng. Cứ thoải mái đổi `unwrap` này thành `expect` với một thông báo lỗi có ý nghĩa với bạn.

Nếu chúng ta lấy được lock trên mutex, chúng ta gọi `recv` để nhận một `Job` từ channel. Một `unwrap` cuối cùng cũng bỏ qua bất kỳ lỗi nào ở đây, có thể xảy ra nếu thread giữ sender đã tắt, tương tự cách phương thức `send` trả về `Err` nếu receiver tắt.

Lời gọi `recv` chặn, nên nếu chưa có job, thread hiện tại sẽ đợi cho đến khi có job. `Mutex<T>` đảm bảo chỉ một thread `Worker` tại một thời điểm đang cố yêu cầu một job.

Thread pool của chúng ta giờ đã ở trạng thái hoạt động! Hãy `cargo run` và thực hiện một số yêu cầu:

<!-- manual-regeneration
cd listings/ch21-web-server/listing-21-20
cargo run
make some requests to 127.0.0.1:7878
Can't automate because the output depends on making requests
-->

```console
$ cargo run
   Compiling hello v0.1.0 (file:///projects/hello)
warning: field `workers` is never read
 --> src/lib.rs:7:5
  |
6 | pub struct ThreadPool {
  |            ---------- field in this struct
7 |     workers: Vec<Worker>,
  |     ^^^^^^^
  |
  = note: `#[warn(dead_code)]` on by default

warning: fields `id` and `thread` are never read
  --> src/lib.rs:48:5
   |
47 | struct Worker {
   |        ------ fields in this struct
48 |     id: usize,
   |     ^^
49 |     thread: thread::JoinHandle<()>,
   |     ^^^^^^

warning: `hello` (lib) generated 2 warnings
    Finished `dev` profile [unoptimized + debuginfo] target(s) in 4.91s
     Running `target/debug/hello`
Worker 0 got a job; executing.
Worker 2 got a job; executing.
Worker 1 got a job; executing.
Worker 3 got a job; executing.
Worker 0 got a job; executing.
Worker 2 got a job; executing.
Worker 1 got a job; executing.
Worker 3 got a job; executing.
Worker 0 got a job; executing.
Worker 2 got a job; executing.
```

Thành công! Giờ chúng ta có một thread pool thực thi các kết nối bất đồng bộ. Không bao giờ có hơn bốn thread được tạo, nên hệ thống của chúng ta sẽ không bị quá tải nếu máy chủ nhận nhiều yêu cầu. Nếu chúng ta thực hiện một yêu cầu tới _/sleep_, máy chủ sẽ có thể phục vụ các yêu cầu khác bằng cách cho một thread khác chạy chúng.

> Lưu ý: Nếu bạn mở _/sleep_ trong nhiều cửa sổ trình duyệt đồng thời, chúng có thể tải từng cái một cách nhau năm giây. Một số trình duyệt web thực thi nhiều instance của cùng một yêu cầu tuần tự vì lý do caching. Hạn chế này không phải do máy chủ web của chúng ta gây ra.

Đây là thời điểm tốt để dừng lại và cân nhắc mã trong Listing 21-18, 21-19 và 21-20 sẽ khác thế nào nếu chúng ta dùng future thay vì closure cho công việc cần làm. Những kiểu nào sẽ thay đổi? Chữ ký phương thức sẽ khác thế nào, nếu có? Những phần nào của mã sẽ giữ nguyên?

Sau khi học về vòng lặp `while let` ở Chương 17 và Chương 19, bạn có thể thắc mắc vì sao chúng ta không viết mã thread `Worker` như trong Listing 21-21.

<Listing number="21-21" file-name="src/lib.rs" caption="Một cài đặt thay thế của `Worker::new` dùng `while let`">

```rust,ignore,not_desired_behavior
{{#rustdoc_include ../listings/ch21-web-server/listing-21-21/src/lib.rs:here}}
```

</Listing>

Mã này biên dịch và chạy nhưng không cho ra hành vi thread mong muốn: một yêu cầu chậm vẫn sẽ khiến các yêu cầu khác phải đợi để được xử lý. Lý do hơi tinh tế: struct `Mutex` không có phương thức `unlock` công khai vì ownership của lock dựa trên lifetime của `MutexGuard<T>` trong `LockResult<MutexGuard<T>>` mà phương thức `lock` trả về. Tại thời điểm biên dịch, borrow checker khi đó có thể thực thi quy tắc rằng một tài nguyên được bảo vệ bởi một `Mutex` không thể được truy cập trừ khi chúng ta giữ lock. Tuy nhiên, cài đặt này cũng có thể dẫn đến lock bị giữ lâu hơn dự định nếu chúng ta không chú ý đến lifetime của `MutexGuard<T>`.

Mã trong Listing 21-20 dùng `let job = receiver.lock().unwrap().recv().unwrap();` hoạt động vì với `let`, bất kỳ giá trị tạm thời nào được dùng trong biểu thức ở vế phải dấu bằng được drop ngay khi câu lệnh `let` kết thúc. Tuy nhiên, `while let` (và `if let` và `match`) không drop các giá trị tạm thời cho đến cuối khối liên quan. Trong Listing 21-21, lock vẫn bị giữ trong suốt thời gian của lời gọi `job()`, nghĩa là các instance `Worker` khác không thể nhận job.

[type-aliases]: ch20-03-advanced-types.html#type-synonyms-and-type-aliases
[integer-types]: ch03-02-data-types.html#integer-types
[moving-out-of-closures]: ch13-01-closures.html#moving-captured-values-out-of-closures
[builder]: ../std/thread/struct.Builder.html
[builder-spawn]: ../std/thread/struct.Builder.html#method.spawn
