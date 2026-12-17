<!-- Old headings. Do not remove or links may break. -->

<a id="extensible-concurrency-with-the-sync-and-send-traits"></a>
<a id="extensible-concurrency-with-the-send-and-sync-traits"></a>

## Đồng thời có thể mở rộng với `Send` và `Sync` {#extensible-concurrency-with-send-and-sync}

Thú vị là hầu như mọi tính năng đồng thời chúng ta đã nói đến cho đến giờ trong chương này đều là một phần của thư viện chuẩn, không phải ngôn ngữ. Các lựa chọn của bạn để xử lý đồng thời không bị giới hạn ở ngôn ngữ hay thư viện chuẩn; bạn có thể viết các tính năng đồng thời của riêng mình hoặc dùng những tính năng do người khác viết.

Tuy nhiên, trong số các khái niệm đồng thời chính được nhúng trong ngôn ngữ thay vì thư viện chuẩn là các trait `std::marker` `Send` và `Sync`.

<!-- Old headings. Do not remove or links may break. -->

<a id="allowing-transference-of-ownership-between-threads-with-send"></a>

### Chuyển Ownership giữa các Thread {#transferring-ownership-between-threads}

Marker trait `Send` cho biết ownership của các giá trị của kiểu cài đặt `Send` có thể được chuyển giữa các thread. Hầu hết mọi kiểu Rust đều cài đặt `Send`, nhưng có một số ngoại lệ, bao gồm `Rc<T>`: nó không thể cài đặt `Send` vì nếu bạn clone một giá trị `Rc<T>` và cố chuyển ownership của bản clone sang một thread khác, cả hai thread có thể cập nhật số đếm tham chiếu cùng lúc. Vì lý do này, `Rc<T>` được cài đặt để dùng trong các tình huống đơn luồng nơi bạn không muốn trả hình phạt hiệu năng cho an toàn luồng.

Do đó, hệ thống kiểu và trait bound của Rust đảm bảo rằng bạn không bao giờ có thể vô tình gửi một giá trị `Rc<T>` qua các thread một cách không an toàn. Khi chúng ta cố làm điều này trong Listing 16-14, chúng ta nhận lỗi `` the trait `Send` is not implemented for `Rc<Mutex<i32>>` ``. Khi chúng ta chuyển sang `Arc<T>`, vốn cài đặt `Send`, mã biên dịch được.

Bất kỳ kiểu nào được tạo hoàn toàn từ các kiểu `Send` cũng tự động được đánh dấu là `Send`. Hầu hết các kiểu nguyên thủy đều là `Send`, ngoài con trỏ thô (raw pointer), mà chúng ta sẽ thảo luận ở Chương 20.

<!-- Old headings. Do not remove or links may break. -->

<a id="allowing-access-from-multiple-threads-with-sync"></a>

### Truy cập từ nhiều Thread {#accessing-from-multiple-threads}

Marker trait `Sync` cho biết việc kiểu cài đặt `Sync` được tham chiếu từ nhiều thread là an toàn. Nói cách khác, bất kỳ kiểu `T` nào cài đặt `Sync` nếu `&T` (một tham chiếu bất biến đến `T`) cài đặt `Send`, nghĩa là tham chiếu có thể được gửi an toàn sang thread khác. Tương tự `Send`, các kiểu nguyên thủy đều cài đặt `Sync`, và các kiểu được tạo hoàn toàn từ các kiểu cài đặt `Sync` cũng cài đặt `Sync`.

Con trỏ thông minh `Rc<T>` cũng không cài đặt `Sync` vì cùng lý do nó không cài đặt `Send`. Kiểu `RefCell<T>` (mà chúng ta đã nói ở Chương 15) và họ các kiểu `Cell<T>` liên quan không cài đặt `Sync`. Cài đặt kiểm tra borrow mà `RefCell<T>` thực hiện lúc chạy không an toàn luồng. Con trỏ thông minh `Mutex<T>` cài đặt `Sync` và có thể được dùng để chia sẻ truy cập với nhiều thread, như bạn đã thấy trong [“Truy cập chia sẻ vào `Mutex<T>`”][shared-access]<!-- ignore -->.

### Cài đặt `Send` và `Sync` thủ công là Unsafe {#implementing-send-and-sync-manually-is-unsafe}

Vì các kiểu được tạo hoàn toàn từ các kiểu khác cài đặt các trait `Send` và `Sync` cũng tự động cài đặt `Send` và `Sync`, chúng ta không phải cài đặt các trait đó thủ công. Là các marker trait, chúng thậm chí không có phương thức nào để cài đặt. Chúng chỉ hữu ích để thực thi các bất biến liên quan đến đồng thời.

Cài đặt thủ công các trait này liên quan đến việc cài đặt mã Rust unsafe. Chúng ta sẽ nói về việc dùng mã Rust unsafe ở Chương 20; hiện giờ, thông tin quan trọng là xây dựng các kiểu đồng thời mới không được tạo từ các phần `Send` và `Sync` đòi hỏi suy nghĩ cẩn thận để duy trì các đảm bảo an toàn. [“The Rustonomicon”][nomicon] có thêm thông tin về các đảm bảo này và cách duy trì chúng.

## Tóm tắt {#summary}

Đây không phải lần cuối bạn thấy đồng thời trong cuốn sách này: chương tiếp theo tập trung vào lập trình async, và dự án ở Chương 21 sẽ dùng các khái niệm trong chương này trong một tình huống thực tế hơn so với các ví dụ nhỏ hơn đã thảo luận ở đây.

Như đã đề cập trước đó, vì rất ít cách Rust xử lý đồng thời là một phần của ngôn ngữ, nhiều giải pháp đồng thời được cài đặt dưới dạng crate. Chúng phát triển nhanh hơn thư viện chuẩn, nên hãy nhớ tìm kiếm trực tuyến các crate hiện hành, tiên tiến nhất để dùng trong các tình huống đa luồng.

Thư viện chuẩn của Rust cung cấp channel cho truyền thông điệp và các kiểu con trỏ thông minh, chẳng hạn `Mutex<T>` và `Arc<T>`, an toàn để dùng trong các ngữ cảnh đồng thời. Hệ thống kiểu và borrow checker đảm bảo rằng mã dùng các giải pháp này sẽ không gặp data race hoặc tham chiếu không hợp lệ. Một khi bạn làm mã của mình biên dịch được, bạn có thể yên tâm rằng nó sẽ chạy êm trên nhiều thread mà không có các loại lỗi khó truy tìm phổ biến ở các ngôn ngữ khác. Lập trình đồng thời không còn là một khái niệm đáng sợ: hãy tiến lên và làm cho chương trình của bạn đồng thời, không sợ hãi!

[shared-access]: ch16-03-shared-state.html#shared-access-to-mutext
[nomicon]: ../nomicon/index.html
