## Tắt máy êm và dọn dẹp {#graceful-shutdown-and-cleanup}

Mã trong Listing 21-20 đang phản hồi các yêu cầu bất đồng bộ thông qua việc dùng một thread pool, như chúng ta dự định. Chúng ta nhận một số cảnh báo về các trường `workers`, `id` và `thread` mà chúng ta không dùng trực tiếp, nhắc chúng ta rằng chúng ta chưa dọn dẹp gì cả. Khi chúng ta dùng cách kém tao nhã hơn là <kbd>ctrl</kbd>-<kbd>C</kbd> để dừng thread chính, tất cả các thread khác cũng bị dừng ngay lập tức, dù chúng đang ở giữa việc phục vụ một yêu cầu.

Do đó, tiếp theo chúng ta sẽ cài đặt trait `Drop` để gọi `join` trên từng thread trong pool để chúng có thể hoàn thành các yêu cầu đang xử lý trước khi đóng. Sau đó, chúng ta sẽ cài đặt một cách để bảo các thread rằng chúng nên ngừng nhận yêu cầu mới và tắt. Để xem mã này hoạt động, chúng ta sẽ sửa máy chủ để chỉ nhận hai yêu cầu trước khi tắt thread pool một cách êm.

Một điều cần lưu ý khi chúng ta tiến hành: không điều nào trong số này ảnh hưởng đến các phần mã xử lý việc thực thi các closure, nên mọi thứ ở đây sẽ giống nhau nếu chúng ta dùng một thread pool cho một async runtime.

### Cài đặt trait `Drop` trên `ThreadPool` {#implementing-the-drop-trait-on-threadpool}

Hãy bắt đầu với việc cài đặt `Drop` trên thread pool của chúng ta. Khi pool bị drop, tất cả các thread của chúng ta nên join để đảm bảo chúng hoàn thành công việc. Listing 21-22 cho thấy nỗ lực đầu tiên cài đặt `Drop`; mã này chưa hoàn toàn hoạt động.

<Listing number="21-22" file-name="src/lib.rs" caption="Join từng thread khi thread pool ra khỏi phạm vi">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch21-web-server/listing-21-22/src/lib.rs:here}}
```

</Listing>

Đầu tiên, chúng ta lặp qua từng `workers` của thread pool. Chúng ta dùng `&mut` cho việc này vì `self` là một tham chiếu khả biến, và chúng ta cũng cần có thể thay đổi `worker`. Với mỗi `worker`, chúng ta in một thông báo nói rằng instance `Worker` cụ thể này đang tắt, rồi chúng ta gọi `join` trên thread của instance `Worker` đó. Nếu lời gọi `join` thất bại, chúng ta dùng `unwrap` để khiến Rust panic và đi vào một lần tắt không êm.

Đây là lỗi chúng ta nhận khi biên dịch mã này:

```console
{{#include ../listings/ch21-web-server/listing-21-22/output.txt}}
```

Lỗi cho chúng ta biết chúng ta không thể gọi `join` vì chúng ta chỉ có một mượn khả biến của mỗi `worker` và `join` lấy ownership của đối số của nó. Để giải quyết vấn đề này, chúng ta cần di chuyển thread ra khỏi instance `Worker` sở hữu `thread` để `join` có thể tiêu thụ thread. Một cách để làm điều này là theo cùng cách tiếp cận chúng ta đã dùng trong Listing 18-15. Nếu `Worker` chứa một `Option<thread::JoinHandle<()>>`, chúng ta có thể gọi phương thức `take` trên `Option` để di chuyển giá trị ra khỏi variant `Some` và để lại một variant `None` ở vị trí của nó. Nói cách khác, một `Worker` đang chạy sẽ có variant `Some` trong `thread`, và khi chúng ta muốn dọn dẹp một `Worker`, chúng ta sẽ thay `Some` bằng `None` để `Worker` không có thread để chạy.

Tuy nhiên, _lần duy nhất_ điều này xuất hiện sẽ là khi drop `Worker`. Đổi lại, chúng ta sẽ phải xử lý một `Option<thread::JoinHandle<()>>` ở bất cứ nơi nào chúng ta truy cập `worker.thread`. Rust thành ngữ dùng `Option` khá nhiều, nhưng khi bạn thấy mình bọc thứ mà bạn biết luôn hiện diện trong một `Option` như một cách lách như thế này, đó là ý hay để tìm các cách tiếp cận thay thế làm mã của bạn sạch hơn và ít dễ lỗi hơn.

Trong trường hợp này, một lựa chọn tốt hơn tồn tại: phương thức `Vec::drain`. Nó chấp nhận một tham số khoảng để chỉ định các phần tử cần xóa khỏi vector và trả về một iterator của các phần tử đó. Truyền cú pháp khoảng `..` sẽ xóa *mọi* giá trị khỏi vector.

Vậy, chúng ta cần cập nhật cài đặt `drop` của `ThreadPool` như thế này:

<Listing file-name="src/lib.rs">

```rust
{{#rustdoc_include ../listings/ch21-web-server/no-listing-04-update-drop-definition/src/lib.rs:here}}
```

</Listing>

Điều này giải quyết lỗi trình biên dịch và không đòi hỏi bất kỳ thay đổi nào khác với mã của chúng ta. Lưu ý rằng, vì drop có thể được gọi khi đang panic, `unwrap` cũng có thể panic và gây ra một double panic, làm chương trình crash ngay lập tức và kết thúc bất kỳ việc dọn dẹp nào đang diễn ra. Điều này ổn cho một chương trình ví dụ, nhưng không được khuyến nghị cho mã production.

### Báo hiệu cho các Thread ngừng lắng nghe job {#signaling-to-the-threads-to-stop-listening-for-jobs}

Với tất cả các thay đổi chúng ta đã thực hiện, mã của chúng ta biên dịch mà không có cảnh báo nào. Tuy nhiên, tin xấu là mã này chưa hoạt động theo cách chúng ta muốn. Chìa khóa là logic trong các closure được chạy bởi các thread của các instance `Worker`: hiện giờ, chúng ta gọi `join`, nhưng điều đó sẽ không tắt các thread, vì chúng `loop` mãi mãi để tìm job. Nếu chúng ta cố drop `ThreadPool` với cài đặt `drop` hiện tại, thread chính sẽ bị chặn mãi mãi, đợi thread đầu tiên kết thúc.

Để sửa vấn đề này, chúng ta sẽ cần một thay đổi trong cài đặt `drop` của `ThreadPool` rồi một thay đổi trong vòng lặp của `Worker`.

Đầu tiên, chúng ta sẽ đổi cài đặt `drop` của `ThreadPool` để drop tường minh `sender` trước khi đợi các thread kết thúc. Listing 21-23 cho thấy các thay đổi với `ThreadPool` để drop tường minh `sender`. Không như với thread, ở đây chúng ta _cần_ dùng một `Option` để có thể di chuyển `sender` ra khỏi `ThreadPool` bằng `Option::take`.

<Listing number="21-23" file-name="src/lib.rs" caption="Drop tường minh `sender` trước khi join các thread `Worker`">

```rust,noplayground,not_desired_behavior
{{#rustdoc_include ../listings/ch21-web-server/listing-21-23/src/lib.rs:here}}
```

</Listing>

Drop `sender` đóng channel, cho biết sẽ không còn thông điệp nào được gửi. Khi điều đó xảy ra, tất cả các lời gọi `recv` mà các instance `Worker` thực hiện trong vòng lặp vô hạn sẽ trả về một lỗi. Trong Listing 21-24, chúng ta đổi vòng lặp của `Worker` để thoát vòng lặp một cách êm trong trường hợp đó, nghĩa là các thread sẽ kết thúc khi cài đặt `drop` của `ThreadPool` gọi `join` trên chúng.

<Listing number="21-24" file-name="src/lib.rs" caption="Thoát tường minh khỏi vòng lặp khi `recv` trả về một lỗi">

```rust,noplayground
{{#rustdoc_include ../listings/ch21-web-server/listing-21-24/src/lib.rs:here}}
```

</Listing>

Để xem mã này hoạt động, hãy sửa `main` để chỉ nhận hai yêu cầu trước khi tắt máy chủ một cách êm, như trong Listing 21-25.

<Listing number="21-25" file-name="src/main.rs" caption="Tắt máy chủ sau khi phục vụ hai yêu cầu bằng cách thoát khỏi vòng lặp">

```rust,ignore
{{#rustdoc_include ../listings/ch21-web-server/listing-21-25/src/main.rs:here}}
```

</Listing>

Bạn sẽ không muốn một máy chủ web thực tế tắt sau khi chỉ phục vụ hai yêu cầu. Mã này chỉ minh họa rằng việc tắt êm và dọn dẹp đang hoạt động tốt.

Phương thức `take` được định nghĩa trong trait `Iterator` và giới hạn việc lặp tối đa ở hai phần tử đầu. `ThreadPool` sẽ ra khỏi phạm vi ở cuối `main`, và cài đặt `drop` sẽ chạy.

Khởi động máy chủ bằng `cargo run` và thực hiện ba yêu cầu. Yêu cầu thứ ba sẽ lỗi, và trong terminal của bạn, bạn sẽ thấy đầu ra tương tự thế này:

<!-- manual-regeneration
cd listings/ch21-web-server/listing-21-25
cargo run
curl http://127.0.0.1:7878
curl http://127.0.0.1:7878
curl http://127.0.0.1:7878
third request will error because server will have shut down
copy output below
Can't automate because the output depends on making requests
-->

```console
$ cargo run
   Compiling hello v0.1.0 (file:///projects/hello)
    Finished `dev` profile [unoptimized + debuginfo] target(s) in 0.41s
     Running `target/debug/hello`
Worker 0 got a job; executing.
Shutting down.
Shutting down worker 0
Worker 3 got a job; executing.
Worker 1 disconnected; shutting down.
Worker 2 disconnected; shutting down.
Worker 3 disconnected; shutting down.
Worker 0 disconnected; shutting down.
Shutting down worker 1
Shutting down worker 2
Shutting down worker 3
```

Bạn có thể thấy thứ tự ID `Worker` và các thông báo được in khác nhau. Chúng ta có thể thấy mã này hoạt động thế nào từ các thông báo: các instance `Worker` 0 và 3 nhận hai yêu cầu đầu tiên. Máy chủ ngừng nhận kết nối sau kết nối thứ hai, và cài đặt `Drop` trên `ThreadPool` bắt đầu thực thi trước khi `Worker 3` thậm chí bắt đầu job của nó. Drop `sender` ngắt kết nối tất cả các instance `Worker` và bảo chúng tắt. Mỗi instance `Worker` in một thông báo khi chúng ngắt kết nối, rồi thread pool gọi `join` để đợi từng thread `Worker` kết thúc.

Lưu ý một khía cạnh thú vị của lần thực thi cụ thể này: `ThreadPool` đã drop `sender`, và trước khi bất kỳ `Worker` nào nhận lỗi, chúng ta đã cố join `Worker 0`. `Worker 0` chưa nhận lỗi từ `recv`, nên thread chính bị chặn, đợi `Worker 0` kết thúc. Trong lúc đó, `Worker 3` nhận một job rồi tất cả các thread nhận một lỗi. Khi `Worker 0` kết thúc, thread chính đợi các instance `Worker` còn lại kết thúc. Tại thời điểm đó, tất cả chúng đã thoát khỏi vòng lặp và dừng.

Chúc mừng! Giờ chúng ta đã hoàn thành dự án của mình; chúng ta có một máy chủ web cơ bản dùng một thread pool để phản hồi bất đồng bộ. Chúng ta có thể thực hiện việc tắt máy chủ một cách êm, dọn dẹp tất cả các thread trong pool.

Đây là toàn bộ mã để tham khảo:

<Listing file-name="src/main.rs">

```rust,ignore
{{#rustdoc_include ../listings/ch21-web-server/no-listing-07-final-code/src/main.rs}}
```

</Listing>

<Listing file-name="src/lib.rs">

```rust,noplayground
{{#rustdoc_include ../listings/ch21-web-server/no-listing-07-final-code/src/lib.rs}}
```

</Listing>

Chúng ta có thể làm nhiều hơn ở đây! Nếu bạn muốn tiếp tục cải tiến dự án này, đây là một số ý tưởng:

- Thêm nhiều tài liệu hơn cho `ThreadPool` và các phương thức công khai của nó.
- Thêm các bài kiểm thử cho chức năng của thư viện.
- Đổi các lời gọi `unwrap` thành xử lý lỗi vững chắc hơn.
- Dùng `ThreadPool` để thực hiện một tác vụ nào đó ngoài việc phục vụ các yêu cầu web.
- Tìm một crate thread pool trên [crates.io](https://crates.io/) và cài đặt một máy chủ web tương tự dùng crate đó. Sau đó, so sánh API và độ vững chắc của nó với thread pool chúng ta đã cài đặt.

## Tóm tắt {#summary}

Làm tốt lắm! Bạn đã đi đến cuối cuốn sách! Chúng tôi muốn cảm ơn bạn đã cùng chúng tôi tham gia chuyến tham quan Rust này. Giờ bạn đã sẵn sàng cài đặt các dự án Rust của riêng mình và giúp đỡ các dự án của người khác. Hãy nhớ rằng có một cộng đồng thân thiện gồm các Rustacean khác sẵn lòng giúp bạn với bất kỳ thách thức nào bạn gặp trên hành trình Rust của mình.
