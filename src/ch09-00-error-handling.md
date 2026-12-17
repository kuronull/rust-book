# Xử lý lỗi {#error-handling}

Lỗi là một phần tất yếu của phần mềm, vì vậy Rust có một số tính năng để xử lý các tình huống có điều gì đó sai. Trong nhiều trường hợp, Rust yêu cầu bạn thừa nhận khả năng xảy ra lỗi và thực hiện một hành động nào đó trước khi mã của
bạn biên dịch được. Yêu cầu này làm chương trình của bạn vững chắc hơn bằng cách đảm bảo rằng bạn sẽ phát hiện lỗi và xử lý chúng một cách thích hợp trước khi triển khai mã lên môi trường production!

Rust nhóm lỗi thành hai loại chính: lỗi có thể phục hồi và lỗi không thể phục hồi. Với một _lỗi có thể phục hồi (recoverable error)_, chẳng hạn lỗi _không tìm thấy file_, nhiều khả năng chúng ta chỉ muốn báo cáo vấn đề cho người dùng và thử
lại thao tác. _Lỗi không thể phục hồi (unrecoverable error)_ luôn là triệu chứng của lỗi (bug), chẳng hạn cố truy cập một vị trí vượt quá phần cuối của array, và do đó chúng ta muốn dừng chương trình ngay lập tức.

Hầu hết các ngôn ngữ không phân biệt giữa hai loại lỗi này và xử lý cả hai theo cùng một cách, dùng các cơ chế như exception. Rust không có exception. Thay vào đó, nó có kiểu `Result<T, E>` cho lỗi có thể phục hồi và macro `panic!` dừng việc thực
thi khi chương trình gặp lỗi không thể phục hồi. Chương này đề cập việc gọi `panic!` trước rồi nói về việc trả về các giá trị `Result<T, E>`. Ngoài ra, chúng ta sẽ khám phá những cân nhắc khi quyết định nên cố phục hồi sau lỗi hay dừng thực thi.
