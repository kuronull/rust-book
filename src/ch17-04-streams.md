<!-- Old headings. Do not remove or links may break. -->

<a id="streams"></a>

## Stream: Các Future theo chuỗi {#streams-futures-in-sequence}

Hãy nhớ cách chúng ta đã dùng bộ nhận của channel async trước đó trong chương này ở mục [“Truyền thông điệp”][17-02-messages]<!-- ignore -->. Phương thức async `recv` tạo ra một chuỗi các phần tử theo thời gian. Đây là một thể hiện của một mẫu tổng quát hơn nhiều được gọi là _stream_. Nhiều khái niệm được biểu diễn một cách tự nhiên dưới dạng stream: các phần tử trở nên có sẵn trong một hàng đợi, các khối dữ liệu được kéo dần từ hệ thống file khi toàn bộ tập dữ liệu quá lớn so với bộ nhớ của máy tính, hoặc dữ liệu đến qua mạng theo thời gian. Vì stream là future, chúng ta có thể dùng chúng với bất kỳ loại future nào khác và kết hợp chúng theo những cách thú vị. Ví dụ, chúng ta có thể gom các sự kiện thành lô để tránh kích hoạt quá nhiều lời gọi mạng, đặt timeout trên các chuỗi thao tác chạy lâu, hoặc điều tiết các sự kiện giao diện người dùng để tránh làm việc không cần thiết.

Chúng ta đã thấy một chuỗi các phần tử ở Chương 13, khi chúng ta xem trait Iterator trong mục [“Trait `Iterator` và phương thức `next`”][iterator-trait]<!-- ignore -->, nhưng có hai khác biệt giữa iterator và bộ nhận channel async. Khác biệt đầu tiên là thời gian: iterator là đồng bộ, trong khi bộ nhận channel là bất đồng bộ. Khác biệt thứ hai là API. Khi làm việc trực tiếp với `Iterator`, chúng ta gọi phương thức đồng bộ `next` của nó. Với stream `trpl::Receiver` nói riêng, chúng ta đã gọi một phương thức bất đồng bộ `recv` thay thế. Ngoài ra, các API này cảm giác rất giống nhau, và sự tương đồng đó không phải ngẫu nhiên. Stream giống như một dạng lặp bất đồng bộ. Tuy nhiên, trong khi `trpl::Receiver` đặc biệt chờ nhận thông điệp, API stream đa dụng rộng hơn nhiều: nó cung cấp phần tử tiếp theo theo cách `Iterator` làm, nhưng bất đồng bộ.

Sự tương đồng giữa iterator và stream trong Rust nghĩa là chúng ta thực sự có thể tạo một stream từ bất kỳ iterator nào. Như với iterator, chúng ta có thể làm việc với một stream bằng cách gọi phương thức `next` của nó rồi chờ đầu ra, như trong Listing 17-21, chưa biên dịch được.

<Listing number="17-21" caption="Tạo một stream từ một iterator và in các giá trị của nó" file-name="src/main.rs">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch17-async-await/listing-17-21/src/main.rs:stream}}
```

</Listing>

Chúng ta bắt đầu với một array các số, mà chúng ta chuyển thành một iterator rồi gọi `map` trên nó để nhân đôi tất cả các giá trị. Sau đó chúng ta chuyển iterator thành một stream bằng hàm `trpl::stream_from_iter`. Tiếp theo, chúng ta lặp qua các phần tử trong stream khi chúng đến bằng vòng lặp `while let`.

Đáng tiếc là khi cố chạy mã, nó không biên dịch được mà thay vào đó báo rằng không có phương thức `next` nào:

<!-- manual-regeneration
cd listings/ch17-async-await/listing-17-21
cargo build
copy only the error output
-->

```text
error[E0599]: no method named `next` found for struct `tokio_stream::iter::Iter` in the current scope
  --> src/main.rs:10:40
   |
10 |         while let Some(value) = stream.next().await {
   |                                        ^^^^
   |
   = help: items from traits can only be used if the trait is in scope
help: the following traits which provide `next` are implemented but not in scope; perhaps you want to import one of them
   |
1  + use crate::trpl::StreamExt;
   |
1  + use futures_util::stream::stream::StreamExt;
   |
1  + use std::iter::Iterator;
   |
1  + use std::str::pattern::Searcher;
   |
help: there is a method `try_next` with a similar name
   |
10 |         while let Some(value) = stream.try_next().await {
   |                                        ~~~~~~~~
```

Như kết quả này giải thích, lý do của lỗi trình biên dịch là chúng ta cần trait đúng nằm trong phạm vi để có thể dùng phương thức `next`. Với thảo luận cho đến giờ, bạn có thể hợp lý mong đợi trait đó là `Stream`, nhưng thực ra nó là `StreamExt`. Viết tắt của _extension_ (mở rộng), `Ext` là một mẫu phổ biến trong cộng đồng Rust để mở rộng một trait bằng một trait khác.

Trait `Stream` định nghĩa một giao diện cấp thấp thực chất kết hợp các trait `Iterator` và `Future`. `StreamExt` cung cấp một tập API cấp cao hơn trên nền `Stream`, bao gồm phương thức `next` cũng như các phương thức tiện ích khác tương tự những phương thức do trait `Iterator` cung cấp. `Stream` và `StreamExt` chưa phải là một phần của thư viện chuẩn của Rust, nhưng hầu hết các crate trong hệ sinh thái dùng các định nghĩa tương tự.

Cách sửa lỗi trình biên dịch là thêm câu lệnh `use` cho `trpl::StreamExt`, như trong Listing 17-22.

<Listing number="17-22" caption="Dùng thành công một iterator làm nền tảng cho một stream" file-name="src/main.rs">

```rust
{{#rustdoc_include ../listings/ch17-async-await/listing-17-22/src/main.rs:all}}
```

</Listing>

Với tất cả những mảnh ghép đó được đặt lại với nhau, mã này hoạt động theo cách chúng ta muốn! Hơn nữa, giờ chúng ta có `StreamExt` trong phạm vi, chúng ta có thể dùng tất cả các phương thức tiện ích của nó, giống như với iterator.

[17-02-messages]: ch17-02-concurrency-with-async.html#message-passing
[iterator-trait]: ch13-02-iterators.html#the-iterator-trait-and-the-next-method
