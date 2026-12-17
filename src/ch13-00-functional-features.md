# Tính năng ngôn ngữ hàm: Iterator và Closure {#functional-language-features-iterators-and-closures}

Thiết kế của Rust lấy cảm hứng từ nhiều ngôn ngữ và kỹ thuật hiện có, và một ảnh hưởng đáng kể là _lập trình hàm (functional programming)_. Lập trình theo phong cách hàm thường bao gồm việc dùng hàm như giá trị bằng cách truyền chúng làm đối số, trả về chúng từ các hàm khác, gán chúng cho biến để thực thi sau, và cứ thế.

Trong chương này, chúng ta sẽ không tranh luận về việc lập trình hàm là gì hay không là gì mà thay vào đó sẽ thảo luận một số tính năng của Rust tương tự các tính năng trong nhiều ngôn ngữ thường được gọi là ngôn ngữ hàm.

Cụ thể hơn, chúng ta sẽ đề cập:

- _Closure_, một cấu trúc giống hàm mà bạn có thể lưu trong một biến
- _Iterator_, một cách xử lý một chuỗi các phần tử
- Cách dùng closure và iterator để cải thiện dự án I/O ở Chương 12
- Hiệu năng của closure và iterator (tiết lộ trước: chúng nhanh hơn bạn nghĩ!)

Chúng ta đã đề cập một số tính năng khác của Rust, chẳng hạn khớp mẫu và enum, cũng chịu ảnh hưởng của phong cách hàm. Vì việc thành thạo closure và iterator là một phần quan trọng của việc viết mã Rust nhanh, theo thông lệ, chúng ta sẽ dành toàn bộ chương này cho chúng.
