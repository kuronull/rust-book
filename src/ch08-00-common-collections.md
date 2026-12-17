# Các collection phổ biến {#common-collections}

Thư viện chuẩn của Rust bao gồm một số cấu trúc dữ liệu rất hữu ích gọi là _collection_. Hầu hết các kiểu dữ liệu khác đại diện cho một giá trị cụ thể, nhưng collection có thể chứa nhiều giá trị. Không giống các kiểu
array và tuple tích hợp sẵn, dữ liệu mà các collection này trỏ tới được lưu trên heap, nghĩa là lượng dữ liệu không cần biết tại thời điểm biên dịch và có thể tăng hoặc giảm khi chương trình chạy. Mỗi loại collection có
khả năng và chi phí khác nhau, và việc chọn loại phù hợp cho tình huống hiện tại là một kỹ năng bạn sẽ phát triển theo thời gian. Trong chương này, chúng ta sẽ thảo luận ba collection được dùng rất thường xuyên trong
các chương trình Rust:

- _Vector_ cho phép bạn lưu một số lượng giá trị thay đổi được nằm cạnh nhau.
- _String_ là một collection các ký tự. Chúng ta đã đề cập kiểu `String` trước đó, nhưng trong chương này, chúng ta sẽ nói về nó một cách chuyên sâu.
- _Hash map_ cho phép bạn liên kết một giá trị với một khóa cụ thể. Đây là một cài đặt cụ thể của cấu trúc dữ liệu tổng quát hơn gọi là _map_.

Để tìm hiểu về các loại collection khác do thư viện chuẩn cung cấp, hãy xem [tài liệu][collections].

Chúng ta sẽ thảo luận cách tạo và cập nhật vector, string và hash map, cũng như điều gì làm mỗi loại trở nên đặc biệt.

[collections]: ../std/collections/index.html
