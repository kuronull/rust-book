<!-- Old headings. Do not remove or links may break. -->

<a id="comparing-performance-loops-vs-iterators"></a>

## Hiệu năng: vòng lặp so với Iterator {#performance-in-loops-vs-iterators}

Để xác định nên dùng vòng lặp hay iterator, bạn cần biết cài đặt nào nhanh hơn: phiên bản của hàm `search` với vòng lặp `for` tường minh hay phiên bản với iterator.

Chúng ta đã chạy một benchmark bằng cách nạp toàn bộ nội dung của _The Adventures of Sherlock Holmes_ của Sir Arthur Conan Doyle vào một `String` và tìm từ _the_ trong nội dung. Đây là kết quả của benchmark trên phiên bản `search` dùng vòng lặp `for` và phiên bản dùng iterator:

```text
test bench_search_for  ... bench:  19,620,300 ns/iter (+/- 915,700)
test bench_search_iter ... bench:  19,234,900 ns/iter (+/- 657,200)
```

Hai cài đặt có hiệu năng tương tự nhau! Chúng ta sẽ không giải thích mã benchmark ở đây vì mục đích không phải là chứng minh hai phiên bản tương đương mà là có cảm nhận chung về cách hai cài đặt này so sánh về mặt hiệu năng.

Để có một benchmark toàn diện hơn, bạn nên kiểm tra bằng nhiều văn bản có kích thước khác nhau làm `contents`, các từ khác nhau và các từ có độ dài khác nhau làm `query`, và đủ loại biến thể khác. Điểm mấu chốt là: iterator, dù là một abstraction cấp cao, được biên dịch xuống mã gần như giống mã bạn viết ở mức thấp hơn bằng tay. Iterator là một trong những _zero-cost abstraction_ của Rust, nghĩa là việc dùng abstraction không áp đặt thêm chi phí lúc chạy. Điều này tương tự cách Bjarne Stroustrup, nhà thiết kế và cài đặt gốc của C++, định nghĩa zero-overhead trong bài phát biểu chính ETAPS 2012 “Foundations of C++” của ông:

> Nhìn chung, các cài đặt C++ tuân theo nguyên tắc zero-overhead: những gì bạn không dùng, bạn không phải trả. Và hơn nữa: những gì bạn dùng, bạn không thể viết tay tốt hơn.

Trong nhiều trường hợp, mã Rust dùng iterator được biên dịch thành cùng mã assembly mà bạn sẽ viết bằng tay. Các tối ưu hóa như loop unrolling và loại bỏ kiểm tra giới hạn khi truy cập array được áp dụng và làm mã kết quả cực kỳ hiệu quả. Giờ bạn đã biết điều này, bạn có thể dùng iterator và closure mà không sợ hãi! Chúng làm mã có vẻ ở mức cao hơn nhưng không áp đặt hình phạt hiệu năng lúc chạy khi làm vậy.

## Tóm tắt {#summary}

Closure và iterator là các tính năng Rust lấy cảm hứng từ ý tưởng của các ngôn ngữ lập trình hàm. Chúng đóng góp vào khả năng của Rust trong việc biểu đạt rõ ràng các ý tưởng cấp cao với hiệu năng ở mức thấp. Các cài đặt của closure và iterator sao cho hiệu năng lúc chạy không bị ảnh hưởng. Đây là một phần mục tiêu của Rust là nỗ lực cung cấp các zero-cost abstraction.

Giờ chúng ta đã cải thiện khả năng biểu đạt của dự án I/O, hãy xem thêm một số tính năng của `cargo` sẽ giúp chúng ta chia sẻ dự án với thế giới.
