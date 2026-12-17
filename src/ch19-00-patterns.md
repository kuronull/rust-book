# Pattern và việc khớp mẫu {#patterns-and-matching}

Pattern là một cú pháp đặc biệt trong Rust để khớp với cấu trúc của các kiểu, cả phức tạp lẫn đơn giản. Dùng pattern kết hợp với biểu thức `match` và các cấu trúc khác cho bạn nhiều quyền kiểm soát hơn đối với luồng điều khiển của chương trình. Một pattern bao gồm một số kết hợp của những thứ sau:

- Literal
- Array, enum, struct hoặc tuple được destructure
- Biến
- Wildcard
- Placeholder

Một số ví dụ pattern bao gồm `x`, `(a, 3)` và `Some(Color::Red)`. Trong các ngữ cảnh mà pattern hợp lệ, các thành phần này mô tả hình dạng của dữ liệu. Chương trình của chúng ta sau đó khớp các giá trị với các pattern để xác định liệu nó có hình dạng dữ liệu đúng để tiếp tục chạy một đoạn mã cụ thể hay không.

Để dùng một pattern, chúng ta so sánh nó với một giá trị nào đó. Nếu pattern khớp với giá trị, chúng ta dùng các phần của giá trị trong mã. Hãy nhớ các biểu thức `match` ở Chương 6 dùng pattern, chẳng hạn ví dụ máy phân loại đồng xu. Nếu giá trị vừa với hình dạng của pattern, chúng ta có thể dùng các mảnh có tên. Nếu không, mã gắn với pattern sẽ không chạy.

Chương này là một tài liệu tham khảo về mọi thứ liên quan đến pattern. Chúng ta sẽ đề cập các nơi hợp lệ để dùng pattern, sự khác biệt giữa pattern refutable và irrefutable, và các loại cú pháp pattern khác nhau mà bạn có thể gặp. Đến cuối chương, bạn sẽ biết cách dùng pattern để biểu đạt nhiều khái niệm một cách rõ ràng.
