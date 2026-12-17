## Dùng Thread để chạy mã đồng thời {#using-threads-to-run-code-simultaneously}

Trong hầu hết các hệ điều hành hiện nay, mã của một chương trình được thực thi chạy trong một _tiến trình (process)_, và hệ điều hành sẽ quản lý nhiều tiến trình cùng lúc. Trong một chương trình, bạn cũng có thể có các phần độc lập chạy đồng thời. Các tính năng chạy các phần độc lập này được gọi là _thread_. Ví dụ, một web server có thể có nhiều thread để nó có thể phản hồi nhiều hơn một yêu cầu cùng lúc.

Chia tính toán trong chương trình của bạn thành nhiều thread để chạy nhiều tác vụ cùng lúc có thể cải thiện hiệu năng, nhưng nó cũng thêm độ phức tạp. Vì các thread có thể chạy đồng thời, không có đảm bảo vốn có nào về thứ tự mà các phần mã của bạn trên các thread khác nhau sẽ chạy. Điều này có thể dẫn đến các vấn đề, chẳng hạn:

- Race condition, trong đó các thread đang truy cập dữ liệu hoặc tài nguyên theo thứ tự không nhất quán
- Deadlock, trong đó hai thread đang chờ nhau, ngăn cả hai thread tiếp tục
- Các lỗi chỉ xảy ra trong một số tình huống nhất định và khó tái tạo và sửa một cách đáng tin cậy

Rust cố gắng giảm nhẹ các tác động tiêu cực của việc dùng thread, nhưng lập trình trong ngữ cảnh đa luồng vẫn cần suy nghĩ cẩn thận và đòi hỏi một cấu trúc mã khác với cấu trúc trong các chương trình chạy trong một thread đơn.

Các ngôn ngữ lập trình cài đặt thread theo một vài cách khác nhau, và nhiều hệ điều hành cung cấp một API mà ngôn ngữ lập trình có thể gọi để tạo thread mới. Thư viện chuẩn của Rust dùng mô hình cài đặt thread _1:1_, theo đó một chương trình dùng một thread hệ điều hành cho mỗi thread ngôn ngữ. Có các crate cài đặt các mô hình threading khác đưa ra các đánh đổi khác với mô hình 1:1. (Hệ thống async của Rust, mà chúng ta sẽ thấy ở chương tiếp theo, cũng cung cấp một cách tiếp cận khác cho đồng thời.)

### Tạo một Thread mới với `spawn` {#creating-a-new-thread-with-spawn}

Để tạo một thread mới, chúng ta gọi hàm `thread::spawn` và truyền cho nó một closure (chúng ta đã nói về closure ở Chương 13) chứa mã chúng ta muốn chạy trong thread mới. Ví dụ trong Listing 16-1 in một số văn bản từ thread chính và văn bản khác từ một thread mới.

<Listing number="16-1" file-name="src/main.rs" caption="Tạo một thread mới để in một thứ trong khi thread chính in thứ khác">

```rust
{{#rustdoc_include ../listings/ch16-fearless-concurrency/listing-16-01/src/main.rs}}
```

</Listing>

Lưu ý rằng khi thread chính của một chương trình Rust hoàn thành, tất cả các thread được tạo ra đều bị tắt, dù chúng đã chạy xong hay chưa. Kết quả từ chương trình này có thể hơi khác mỗi lần, nhưng nó sẽ trông tương tự như sau:

<!-- Not extracting output because changes to this output aren't significant;
the changes are likely to be due to the threads running differently rather than
changes in the compiler -->

```text
hi number 1 from the main thread!
hi number 1 from the spawned thread!
hi number 2 from the main thread!
hi number 2 from the spawned thread!
hi number 3 from the main thread!
hi number 3 from the spawned thread!
hi number 4 from the main thread!
hi number 4 from the spawned thread!
hi number 5 from the spawned thread!
```

Các lời gọi `thread::sleep` buộc một thread dừng thực thi trong một khoảng thời gian ngắn, cho phép một thread khác chạy. Các thread có thể sẽ thay phiên nhau, nhưng điều đó không được đảm bảo: nó phụ thuộc vào cách hệ điều hành của bạn lập lịch các thread. Trong lần chạy này, thread chính in trước, dù câu lệnh in từ thread được tạo ra xuất hiện trước trong mã. Và dù chúng ta bảo thread được tạo ra in cho đến khi `i` là `9`, nó chỉ đến được `5` trước khi thread chính tắt.

Nếu bạn chạy mã này và chỉ thấy kết quả từ thread chính, hoặc không thấy sự chồng chéo nào, hãy thử tăng các số trong các range để tạo thêm cơ hội cho hệ điều hành chuyển đổi giữa các thread.

<!-- Old headings. Do not remove or links may break. -->

<a id="waiting-for-all-threads-to-finish-using-join-handles"></a>

### Chờ tất cả Thread kết thúc {#waiting-for-all-threads-to-finish}

Mã trong Listing 16-1 không chỉ dừng thread được tạo ra sớm hầu hết thời gian do thread chính kết thúc, mà vì không có đảm bảo về thứ tự các thread chạy, chúng ta cũng không thể đảm bảo thread được tạo ra sẽ được chạy hay không!

Chúng ta có thể sửa vấn đề thread được tạo ra không chạy hoặc kết thúc sớm bằng cách lưu giá trị trả về của `thread::spawn` vào một biến. Kiểu trả về của `thread::spawn` là `JoinHandle<T>`. `JoinHandle<T>` là một giá trị có ownership mà khi chúng ta gọi phương thức `join` trên nó, sẽ chờ thread của nó kết thúc. Listing 16-2 cho thấy cách dùng `JoinHandle<T>` của thread chúng ta đã tạo trong Listing 16-1 và cách gọi `join` để đảm bảo thread được tạo ra kết thúc trước khi `main` thoát.

<Listing number="16-2" file-name="src/main.rs" caption="Lưu một `JoinHandle<T>` từ `thread::spawn` để đảm bảo thread được chạy đến khi hoàn thành">

```rust
{{#rustdoc_include ../listings/ch16-fearless-concurrency/listing-16-02/src/main.rs}}
```

</Listing>

Gọi `join` trên handle chặn (block) thread đang chạy hiện tại cho đến khi thread được biểu diễn bởi handle kết thúc. _Chặn (Blocking)_ một thread nghĩa là thread đó bị ngăn thực hiện công việc hoặc thoát. Vì chúng ta đã đặt lời gọi `join` sau vòng lặp `for` của thread chính, chạy Listing 16-2 sẽ tạo ra kết quả tương tự như sau:

<!-- Not extracting output because changes to this output aren't significant;
the changes are likely to be due to the threads running differently rather than
changes in the compiler -->

```text
hi number 1 from the main thread!
hi number 2 from the main thread!
hi number 1 from the spawned thread!
hi number 3 from the main thread!
hi number 2 from the spawned thread!
hi number 4 from the main thread!
hi number 3 from the spawned thread!
hi number 4 from the spawned thread!
hi number 5 from the spawned thread!
hi number 6 from the spawned thread!
hi number 7 from the spawned thread!
hi number 8 from the spawned thread!
hi number 9 from the spawned thread!
```

Hai thread tiếp tục thay phiên nhau, nhưng thread chính chờ vì lời gọi `handle.join()` và không kết thúc cho đến khi thread được tạo ra hoàn thành.

Nhưng hãy xem điều gì xảy ra khi chúng ta thay vào đó chuyển `handle.join()` lên trước vòng lặp `for` trong `main`, như sau:

<Listing file-name="src/main.rs">

```rust
{{#rustdoc_include ../listings/ch16-fearless-concurrency/no-listing-01-join-too-early/src/main.rs}}
```

</Listing>

Thread chính sẽ chờ thread được tạo ra kết thúc rồi chạy vòng lặp `for` của nó, nên kết quả sẽ không còn xen kẽ nữa, như trình bày ở đây:

<!-- Not extracting output because changes to this output aren't significant;
the changes are likely to be due to the threads running differently rather than
changes in the compiler -->

```text
hi number 1 from the spawned thread!
hi number 2 from the spawned thread!
hi number 3 from the spawned thread!
hi number 4 from the spawned thread!
hi number 5 from the spawned thread!
hi number 6 from the spawned thread!
hi number 7 from the spawned thread!
hi number 8 from the spawned thread!
hi number 9 from the spawned thread!
hi number 1 from the main thread!
hi number 2 from the main thread!
hi number 3 from the main thread!
hi number 4 from the main thread!
```

Những chi tiết nhỏ, chẳng hạn nơi `join` được gọi, có thể ảnh hưởng đến việc các thread của bạn có chạy cùng lúc hay không.

### Dùng closure `move` với Thread {#using-move-closures-with-threads}

Chúng ta sẽ thường dùng từ khóa `move` với các closure được truyền cho `thread::spawn` vì closure khi đó sẽ nhận ownership của các giá trị nó dùng từ môi trường, do đó chuyển ownership của các giá trị đó từ một thread sang thread khác. Trong [“Nắm bắt tham chiếu hoặc chuyển Ownership”][capture]<!-- ignore --> ở Chương 13, chúng ta đã thảo luận `move` trong ngữ cảnh của closure. Giờ chúng ta sẽ tập trung hơn vào sự tương tác giữa `move` và `thread::spawn`.

Lưu ý trong Listing 16-1 rằng closure chúng ta truyền cho `thread::spawn` không nhận đối số nào: chúng ta không dùng bất kỳ dữ liệu nào từ thread chính trong mã của thread được tạo ra. Để dùng dữ liệu từ thread chính trong thread được tạo ra, closure của thread được tạo ra phải nắm bắt các giá trị nó cần. Listing 16-3 cho thấy một nỗ lực tạo một vector trong thread chính và dùng nó trong thread được tạo ra. Tuy nhiên, điều này sẽ chưa hoạt động, như bạn sẽ thấy ngay sau đây.

<Listing number="16-3" file-name="src/main.rs" caption="Cố dùng một vector được tạo bởi thread chính trong một thread khác">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch16-fearless-concurrency/listing-16-03/src/main.rs}}
```

</Listing>

Closure dùng `v`, nên nó sẽ nắm bắt `v` và biến nó thành một phần của môi trường của closure. Vì `thread::spawn` chạy closure này trong một thread mới, chúng ta lẽ ra có thể truy cập `v` bên trong thread mới đó. Nhưng khi biên dịch ví dụ này, chúng ta nhận lỗi sau:

```console
{{#include ../listings/ch16-fearless-concurrency/listing-16-03/output.txt}}
```

Rust _suy ra_ cách nắm bắt `v`, và vì `println!` chỉ cần một tham chiếu đến `v`, closure cố mượn `v`. Tuy nhiên, có một vấn đề: Rust không thể biết thread được tạo ra sẽ chạy bao lâu, nên nó không biết tham chiếu đến `v` có luôn hợp lệ hay không.

Listing 16-4 cung cấp một kịch bản có nhiều khả năng có một tham chiếu đến `v` không hợp lệ hơn.

<Listing number="16-4" file-name="src/main.rs" caption="Một thread với một closure cố nắm bắt một tham chiếu đến `v` từ một thread chính drop `v`">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch16-fearless-concurrency/listing-16-04/src/main.rs}}
```

</Listing>

Nếu Rust cho phép chúng ta chạy mã này, có khả năng thread được tạo ra sẽ ngay lập tức bị đặt vào nền mà không chạy gì cả. Thread được tạo ra có một tham chiếu đến `v` bên trong, nhưng thread chính ngay lập tức drop `v`, dùng hàm `drop` chúng ta đã thảo luận ở Chương 15. Sau đó, khi thread được tạo ra bắt đầu thực thi, `v` không còn hợp lệ, nên một tham chiếu đến nó cũng không hợp lệ. Ôi không!

Để sửa lỗi trình biên dịch trong Listing 16-3, chúng ta có thể làm theo lời khuyên của thông báo lỗi:

<!-- manual-regeneration
after automatic regeneration, look at listings/ch16-fearless-concurrency/listing-16-03/output.txt and copy the relevant part
-->

```text
help: to force the closure to take ownership of `v` (and any other referenced variables), use the `move` keyword
  |
6 |     let handle = thread::spawn(move || {
  |                                ++++
```

Bằng cách thêm từ khóa `move` trước closure, chúng ta buộc closure nhận ownership của các giá trị nó đang dùng thay vì cho phép Rust suy ra rằng nó nên mượn các giá trị. Sửa đổi Listing 16-3 được trình bày trong Listing 16-5 sẽ biên dịch và chạy như chúng ta định.

<Listing number="16-5" file-name="src/main.rs" caption="Dùng từ khóa `move` để buộc một closure nhận ownership của các giá trị nó dùng">

```rust
{{#rustdoc_include ../listings/ch16-fearless-concurrency/listing-16-05/src/main.rs}}
```

</Listing>

Chúng ta có thể bị cám dỗ thử điều tương tự để sửa mã trong Listing 16-4 nơi thread chính gọi `drop` bằng cách dùng một closure `move`. Tuy nhiên, cách sửa này sẽ không hoạt động vì điều Listing 16-4 đang cố làm bị cấm vì một lý do khác. Nếu chúng ta thêm `move` vào closure, chúng ta sẽ move `v` vào môi trường của closure, và chúng ta không còn có thể gọi `drop` trên nó trong thread chính. Chúng ta sẽ nhận lỗi trình biên dịch này thay thế:

```console
{{#include ../listings/ch16-fearless-concurrency/output-only-01-move-drop/output.txt}}
```

Các quy tắc ownership của Rust đã cứu chúng ta một lần nữa! Chúng ta nhận lỗi từ mã trong Listing 16-3 vì Rust đang bảo thủ và chỉ mượn `v` cho thread, nghĩa là thread chính về lý thuyết có thể vô hiệu hóa tham chiếu của thread được tạo ra. Bằng cách bảo Rust move ownership của `v` sang thread được tạo ra, chúng ta đang đảm bảo với Rust rằng thread chính sẽ không dùng `v` nữa. Nếu chúng ta đổi Listing 16-4 theo cùng cách, chúng ta sau đó đang vi phạm các quy tắc ownership khi cố dùng `v` trong thread chính. Từ khóa `move` ghi đè mặc định bảo thủ về việc mượn của Rust; nó không cho phép chúng ta vi phạm các quy tắc ownership.

Giờ chúng ta đã đề cập thread là gì và các phương thức do API thread cung cấp, hãy xem một số tình huống trong đó chúng ta có thể dùng thread.

[capture]: ch13-01-closures.html#capturing-references-or-moving-ownership
