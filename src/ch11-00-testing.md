# Viết kiểm thử tự động {#writing-automated-tests}

Trong bài luận năm 1972 “The Humble Programmer”, Edsger W. Dijkstra nói rằng “kiểm thử chương trình có thể là một cách rất hiệu quả để cho thấy sự hiện diện của lỗi, nhưng hoàn toàn không đủ để cho thấy sự vắng mặt của chúng.” Điều đó không có nghĩa là chúng ta không nên cố kiểm thử nhiều nhất có thể!

_Tính đúng đắn (correctness)_ trong chương trình của chúng ta là mức độ mà mã của chúng ta làm đúng điều chúng ta định làm. Rust được thiết kế với mức độ quan tâm cao đến tính đúng đắn của chương trình, nhưng tính đúng đắn rất phức tạp và không dễ chứng minh. Hệ thống kiểu của Rust gánh một phần lớn gánh nặng này, nhưng hệ thống kiểu không thể bắt hết mọi thứ. Vì vậy, Rust bao gồm hỗ trợ viết kiểm thử phần mềm tự động.

Giả sử chúng ta viết một hàm `add_two` cộng 2 vào bất kỳ số nào được truyền cho nó. Chữ ký của hàm này chấp nhận một số nguyên làm tham số và trả về một số nguyên làm kết quả. Khi chúng ta cài đặt và biên dịch hàm đó, Rust thực hiện tất cả việc kiểm tra kiểu và kiểm tra borrow mà bạn đã học cho đến giờ để đảm bảo rằng, chẳng hạn, chúng ta không truyền một giá trị `String` hay một tham chiếu không hợp lệ vào hàm này. Nhưng Rust _không thể_ kiểm tra rằng hàm này sẽ làm chính xác điều chúng ta định làm, tức là trả về tham số cộng 2 thay vì, chẳng hạn, tham số cộng 10 hay tham số trừ 50! Đó là lúc kiểm thử xuất hiện.

Chúng ta có thể viết các bài kiểm thử khẳng định (assert), ví dụ, rằng khi chúng ta truyền `3` vào hàm `add_two`, giá trị trả về là `5`. Chúng ta có thể chạy các bài kiểm thử này bất cứ khi nào thay đổi mã để đảm bảo mọi hành vi đúng hiện có không thay đổi.

Kiểm thử là một kỹ năng phức tạp: dù chúng ta không thể đề cập mọi chi tiết về cách viết kiểm thử tốt trong một chương, trong chương này chúng ta sẽ thảo luận cơ chế của các tiện ích kiểm thử của Rust. Chúng ta sẽ nói về các chú thích (annotation) và macro có sẵn khi viết kiểm thử, hành vi mặc định và các tùy chọn được cung cấp để chạy kiểm thử, và cách tổ chức kiểm thử thành unit test và integration test.
