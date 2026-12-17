<!-- Old headings. Do not remove or links may break. -->

<a id="using-message-passing-to-transfer-data-between-threads"></a>

## Truyền dữ liệu giữa các Thread bằng truyền thông điệp {#transfer-data-between-threads-with-message-passing}

Một cách tiếp cận ngày càng phổ biến để đảm bảo đồng thời an toàn là truyền thông điệp (message passing), nơi các thread hoặc actor giao tiếp bằng cách gửi cho nhau các thông điệp chứa dữ liệu. Đây là ý tưởng trong một khẩu hiệu từ [tài liệu ngôn ngữ Go](https://golang.org/doc/effective_go.html#concurrency): “Đừng giao tiếp bằng cách chia sẻ bộ nhớ; thay vào đó, hãy chia sẻ bộ nhớ bằng cách giao tiếp.”

Để thực hiện đồng thời gửi thông điệp, thư viện chuẩn của Rust cung cấp một cài đặt của channel. _Channel_ là một khái niệm lập trình chung mà qua đó dữ liệu được gửi từ một thread sang thread khác.

Bạn có thể hình dung một channel trong lập trình giống như một dòng nước có hướng, chẳng hạn một con suối hay một con sông. Nếu bạn thả một thứ như con vịt cao su xuống sông, nó sẽ trôi xuôi dòng đến cuối đường thủy.

Một channel có hai nửa: bộ phát (transmitter) và bộ nhận (receiver). Nửa bộ phát là vị trí thượng nguồn nơi bạn thả con vịt cao su xuống sông, và nửa bộ nhận là nơi con vịt cao su dừng lại ở hạ nguồn. Một phần mã của bạn gọi các phương thức trên bộ phát với dữ liệu bạn muốn gửi, và một phần khác kiểm tra đầu nhận để tìm các thông điệp đến. Một channel được gọi là _đóng (closed)_ nếu nửa bộ phát hoặc nửa bộ nhận bị drop.

Ở đây, chúng ta sẽ làm việc hướng tới một chương trình có một thread để sinh các giá trị và gửi chúng xuống một channel, và một thread khác sẽ nhận các giá trị và in chúng ra. Chúng ta sẽ gửi các giá trị đơn giản giữa các thread bằng channel để minh họa tính năng. Khi bạn đã quen với kỹ thuật này, bạn có thể dùng channel cho bất kỳ thread nào cần giao tiếp với nhau, chẳng hạn một hệ thống chat hoặc một hệ thống nơi nhiều thread thực hiện các phần của một phép tính và gửi các phần đó đến một thread tổng hợp kết quả.

Đầu tiên, trong Listing 16-6, chúng ta sẽ tạo một channel nhưng chưa làm gì với nó. Lưu ý rằng mã này chưa biên dịch được vì Rust không thể biết chúng ta muốn gửi loại giá trị nào qua channel.

<Listing number="16-6" file-name="src/main.rs" caption="Tạo một channel và gán hai nửa cho `tx` và `rx`">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch16-fearless-concurrency/listing-16-06/src/main.rs}}
```

</Listing>

Chúng ta tạo một channel mới bằng hàm `mpsc::channel`; `mpsc` là viết tắt của _multiple producer, single consumer_ (nhiều bên sản xuất, một bên tiêu thụ). Nói ngắn gọn, cách thư viện chuẩn của Rust cài đặt channel nghĩa là một channel có thể có nhiều đầu _gửi_ tạo ra giá trị nhưng chỉ một đầu _nhận_ tiêu thụ các giá trị đó. Hãy hình dung nhiều dòng suối chảy cùng vào một con sông lớn: mọi thứ được gửi xuống bất kỳ dòng suối nào cuối cùng sẽ nằm trong một con sông ở cuối. Hiện giờ chúng ta sẽ bắt đầu với một bên sản xuất đơn, nhưng chúng ta sẽ thêm nhiều bên sản xuất khi ví dụ này hoạt động.

Hàm `mpsc::channel` trả về một tuple, phần tử đầu tiên là đầu gửi—bộ phát—và phần tử thứ hai là đầu nhận—bộ nhận. Các chữ viết tắt `tx` và `rx` theo truyền thống được dùng trong nhiều lĩnh vực lần lượt cho _transmitter_ và _receiver_, nên chúng ta đặt tên các biến như vậy để chỉ từng đầu. Chúng ta đang dùng một câu lệnh `let` với một pattern destructure các tuple; chúng ta sẽ thảo luận việc dùng pattern trong các câu lệnh `let` và destructuring ở Chương 19. Hiện giờ, hãy biết rằng dùng câu lệnh `let` theo cách này là cách tiện lợi để trích xuất các phần của tuple do `mpsc::channel` trả về.

Hãy chuyển đầu phát vào một thread được tạo ra và cho nó gửi một chuỗi để thread được tạo ra giao tiếp với thread chính, như trong Listing 16-7. Điều này giống như thả một con vịt cao su xuống sông ở thượng nguồn hoặc gửi một tin nhắn chat từ một thread sang thread khác.

<Listing number="16-7" file-name="src/main.rs" caption='Chuyển `tx` sang một thread được tạo ra và gửi `"hi"`'>

```rust
{{#rustdoc_include ../listings/ch16-fearless-concurrency/listing-16-07/src/main.rs}}
```

</Listing>

Một lần nữa, chúng ta đang dùng `thread::spawn` để tạo một thread mới rồi dùng `move` để chuyển `tx` vào closure để thread được tạo ra sở hữu `tx`. Thread được tạo ra cần sở hữu bộ phát để có thể gửi thông điệp qua channel.

Bộ phát có một phương thức `send` nhận giá trị chúng ta muốn gửi. Phương thức `send` trả về một kiểu `Result<T, E>`, nên nếu bộ nhận đã bị drop và không có nơi nào để gửi một giá trị, thao tác gửi sẽ trả về một lỗi. Trong ví dụ này, chúng ta đang gọi `unwrap` để panic trong trường hợp có lỗi. Nhưng trong một ứng dụng thực, chúng ta sẽ xử lý nó đúng cách: hãy quay lại Chương 9 để ôn lại các chiến lược xử lý lỗi đúng cách.

Trong Listing 16-8, chúng ta sẽ lấy giá trị từ bộ nhận trong thread chính. Điều này giống như vớt con vịt cao su khỏi nước ở cuối sông hoặc nhận một tin nhắn chat.

<Listing number="16-8" file-name="src/main.rs" caption='Nhận giá trị `"hi"` trong thread chính và in nó ra'>

```rust
{{#rustdoc_include ../listings/ch16-fearless-concurrency/listing-16-08/src/main.rs}}
```

</Listing>

Bộ nhận có hai phương thức hữu ích: `recv` và `try_recv`. Chúng ta đang dùng `recv`, viết tắt của _receive_, sẽ chặn việc thực thi của thread chính và chờ cho đến khi một giá trị được gửi xuống channel. Khi một giá trị được gửi, `recv` sẽ trả về nó trong một `Result<T, E>`. Khi bộ phát đóng, `recv` sẽ trả về một lỗi để báo hiệu sẽ không còn giá trị nào đến nữa.

Phương thức `try_recv` không chặn, mà thay vào đó sẽ trả về một `Result<T, E>` ngay lập tức: một giá trị `Ok` chứa một thông điệp nếu có sẵn và một giá trị `Err` nếu lần này không có thông điệp nào. Dùng `try_recv` hữu ích nếu thread này có công việc khác phải làm trong khi chờ thông điệp: chúng ta có thể viết một vòng lặp gọi `try_recv` thỉnh thoảng, xử lý một thông điệp nếu có sẵn, và nếu không thì làm việc khác một lúc cho đến khi kiểm tra lại.

Chúng ta đã dùng `recv` trong ví dụ này cho đơn giản; chúng ta không có công việc nào khác cho thread chính làm ngoài việc chờ thông điệp, nên chặn thread chính là phù hợp.

Khi chạy mã trong Listing 16-8, chúng ta sẽ thấy giá trị được in từ thread chính:

<!-- Not extracting output because changes to this output aren't significant;
the changes are likely to be due to the threads running differently rather than
changes in the compiler -->

```text
Got: hi
```

Hoàn hảo!

<!-- Old headings. Do not remove or links may break. -->

<a id="channels-and-ownership-transference"></a>

### Chuyển Ownership qua Channel {#transferring-ownership-through-channels}

Các quy tắc ownership đóng vai trò thiết yếu trong việc gửi thông điệp vì chúng giúp bạn viết mã đồng thời an toàn. Ngăn chặn lỗi trong lập trình đồng thời là ưu điểm của việc nghĩ về ownership xuyên suốt các chương trình Rust của bạn. Hãy làm một thí nghiệm để cho thấy channel và ownership phối hợp ngăn chặn vấn đề như thế nào: chúng ta sẽ cố dùng một giá trị `val` trong thread được tạo ra _sau khi_ chúng ta đã gửi nó xuống channel. Hãy thử biên dịch mã trong Listing 16-9 để xem vì sao mã này không được phép.

<Listing number="16-9" file-name="src/main.rs" caption="Cố dùng `val` sau khi chúng ta đã gửi nó xuống channel">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch16-fearless-concurrency/listing-16-09/src/main.rs}}
```

</Listing>

Ở đây, chúng ta cố in `val` sau khi đã gửi nó xuống channel qua `tx.send`. Cho phép điều này sẽ là một ý tưởng tồi: một khi giá trị đã được gửi sang thread khác, thread đó có thể sửa hoặc drop nó trước khi chúng ta cố dùng lại giá trị. Có thể, các sửa đổi của thread kia có thể gây ra lỗi hoặc kết quả không mong đợi do dữ liệu không nhất quán hoặc không tồn tại. Tuy nhiên, Rust cho chúng ta một lỗi nếu cố biên dịch mã trong Listing 16-9:

```console
{{#include ../listings/ch16-fearless-concurrency/listing-16-09/output.txt}}
```

Sai lầm về đồng thời của chúng ta đã gây ra một lỗi lúc biên dịch. Hàm `send` nhận ownership của tham số của nó, và khi giá trị được move, bộ nhận nhận ownership của nó. Điều này ngăn chúng ta vô tình dùng lại giá trị sau khi gửi nó; hệ thống ownership kiểm tra rằng mọi thứ đều ổn.

<!-- Old headings. Do not remove or links may break. -->

<a id="sending-multiple-values-and-seeing-the-receiver-waiting"></a>

### Gửi nhiều giá trị {#sending-multiple-values}

Mã trong Listing 16-8 biên dịch và chạy, nhưng nó không cho chúng ta thấy rõ ràng rằng hai thread riêng biệt đang nói chuyện với nhau qua channel.

Trong Listing 16-10, chúng ta đã thực hiện một số sửa đổi sẽ chứng minh mã trong Listing 16-8 đang chạy đồng thời: thread được tạo ra giờ sẽ gửi nhiều thông điệp và tạm dừng một giây giữa mỗi thông điệp.

<Listing number="16-10" file-name="src/main.rs" caption="Gửi nhiều thông điệp và tạm dừng giữa mỗi thông điệp">

```rust,noplayground
{{#rustdoc_include ../listings/ch16-fearless-concurrency/listing-16-10/src/main.rs}}
```

</Listing>

Lần này, thread được tạo ra có một vector các chuỗi mà chúng ta muốn gửi sang thread chính. Chúng ta lặp qua chúng, gửi từng cái riêng lẻ, và tạm dừng giữa mỗi cái bằng cách gọi hàm `thread::sleep` với giá trị `Duration` là một giây.

Trong thread chính, chúng ta không còn gọi hàm `recv` một cách tường minh nữa: thay vào đó, chúng ta đang đối xử `rx` như một iterator. Với mỗi giá trị nhận được, chúng ta in nó ra. Khi channel đóng, việc lặp sẽ kết thúc.

Khi chạy mã trong Listing 16-10, bạn sẽ thấy kết quả sau với khoảng dừng một giây giữa mỗi dòng:

<!-- Not extracting output because changes to this output aren't significant;
the changes are likely to be due to the threads running differently rather than
changes in the compiler -->

```text
Got: hi
Got: from
Got: the
Got: thread
```

Vì chúng ta không có bất kỳ mã nào tạm dừng hoặc làm trễ trong vòng lặp `for` ở thread chính, chúng ta có thể biết rằng thread chính đang chờ nhận các giá trị từ thread được tạo ra.

<!-- Old headings. Do not remove or links may break. -->

<a id="creating-multiple-producers-by-cloning-the-transmitter"></a>

### Tạo nhiều bên sản xuất {#creating-multiple-producers}

Trước đó chúng ta đã đề cập `mpsc` là từ viết tắt của _multiple producer, single consumer_. Hãy dùng `mpsc` và mở rộng mã trong Listing 16-10 để tạo nhiều thread cùng gửi giá trị đến cùng một bộ nhận. Chúng ta có thể làm vậy bằng cách clone bộ phát, như trong Listing 16-11.

<Listing number="16-11" file-name="src/main.rs" caption="Gửi nhiều thông điệp từ nhiều bên sản xuất">

```rust,noplayground
{{#rustdoc_include ../listings/ch16-fearless-concurrency/listing-16-11/src/main.rs:here}}
```

</Listing>

Lần này, trước khi tạo thread đầu tiên, chúng ta gọi `clone` trên bộ phát. Điều này sẽ cho chúng ta một bộ phát mới mà chúng ta có thể truyền cho thread được tạo ra đầu tiên. Chúng ta truyền bộ phát gốc cho thread được tạo ra thứ hai. Điều này cho chúng ta hai thread, mỗi thread gửi các thông điệp khác nhau đến một bộ nhận.

Khi chạy mã, kết quả của bạn sẽ trông giống như sau:

<!-- Not extracting output because changes to this output aren't significant;
the changes are likely to be due to the threads running differently rather than
changes in the compiler -->

```text
Got: hi
Got: more
Got: from
Got: messages
Got: for
Got: the
Got: thread
Got: you
```

Bạn có thể thấy các giá trị theo thứ tự khác, tùy theo hệ thống của bạn. Đây là điều làm đồng thời vừa thú vị vừa khó. Nếu bạn thử nghiệm với `thread::sleep`, đưa cho nó các giá trị khác nhau trong các thread khác nhau, mỗi lần chạy sẽ không xác định hơn và tạo ra kết quả khác nhau mỗi lần.

Giờ chúng ta đã xem channel hoạt động thế nào, hãy xem một phương pháp đồng thời khác.
