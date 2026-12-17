## Phụ lục E: Edition {#appendix-e-editions}

Ở Chương 1, bạn đã thấy `cargo new` thêm một chút metadata về edition vào file _Cargo.toml_ của bạn. Phụ lục này nói về ý nghĩa của điều đó!

Ngôn ngữ và trình biên dịch Rust có chu kỳ phát hành sáu tuần, nghĩa là người dùng nhận được một dòng chảy liên tục các tính năng mới. Các ngôn ngữ lập trình khác phát hành các thay đổi lớn hơn ít thường xuyên hơn; Rust phát hành các bản cập nhật nhỏ hơn thường xuyên hơn. Sau một thời gian, tất cả những thay đổi nhỏ này cộng dồn lại. Nhưng từ bản phát hành này sang bản khác, có thể khó nhìn lại và nói, “Chà, giữa Rust 1.10 và Rust 1.31, Rust đã thay đổi rất nhiều!”

Cứ khoảng ba năm, nhóm Rust tạo ra một _edition_ Rust mới. Mỗi edition tập hợp các tính năng đã được đưa vào thành một gói rõ ràng với tài liệu và công cụ được cập nhật đầy đủ. Các edition mới được phát hành như một phần của quy trình phát hành sáu tuần thông thường.

Edition phục vụ các mục đích khác nhau cho những người khác nhau:

- Với những người dùng Rust tích cực, một edition mới tập hợp các thay đổi gia tăng thành một gói dễ hiểu.
- Với những người chưa dùng, một edition mới báo hiệu rằng một số tiến bộ lớn đã được đưa vào, có thể khiến Rust đáng để xem xét lại.
- Với những người phát triển Rust, một edition mới cung cấp một điểm tập hợp cho toàn bộ dự án.

Tại thời điểm viết, có bốn edition Rust: Rust 2015, Rust 2018, Rust 2021 và Rust 2024. Cuốn sách này được viết theo các thành ngữ của edition Rust 2024.

Khóa `edition` trong _Cargo.toml_ cho biết trình biên dịch nên dùng edition nào cho mã của bạn. Nếu khóa không tồn tại, Rust dùng `2015` làm giá trị edition vì lý do tương thích ngược.

Mỗi dự án có thể chọn dùng một edition khác với edition 2015 mặc định. Edition có thể chứa các thay đổi không tương thích, chẳng hạn bao gồm một từ khóa mới xung đột với các định danh trong mã. Tuy nhiên, trừ khi bạn chọn dùng các thay đổi đó, mã của bạn sẽ tiếp tục biên dịch ngay cả khi bạn nâng cấp phiên bản trình biên dịch Rust bạn dùng.

Tất cả các phiên bản trình biên dịch Rust hỗ trợ bất kỳ edition nào tồn tại trước bản phát hành của trình biên dịch đó, và chúng có thể liên kết các crate của bất kỳ edition được hỗ trợ nào với nhau. Thay đổi edition chỉ ảnh hưởng cách trình biên dịch ban đầu phân tích mã. Do đó, nếu bạn đang dùng Rust 2015 và một trong các dependency của bạn dùng Rust 2018, dự án của bạn sẽ biên dịch và có thể dùng dependency đó. Tình huống ngược lại, nơi dự án của bạn dùng Rust 2018 và một dependency dùng Rust 2015, cũng hoạt động.

Nói rõ: hầu hết các tính năng sẽ có sẵn trên tất cả các edition. Các nhà phát triển dùng bất kỳ edition Rust nào sẽ tiếp tục thấy các cải tiến khi các bản phát hành stable mới được tạo ra. Tuy nhiên, trong một số trường hợp, chủ yếu khi các từ khóa mới được thêm vào, một số tính năng mới có thể chỉ có sẵn ở các edition sau. Bạn sẽ cần chuyển edition nếu muốn tận dụng các tính năng như vậy.

Để biết thêm chi tiết, xem [_The Rust Edition Guide_][edition-guide]. Đây là một cuốn sách hoàn chỉnh liệt kê các khác biệt giữa các edition và giải thích cách tự động nâng cấp mã của bạn lên một edition mới qua `cargo fix`.

[edition-guide]: https://doc.rust-lang.org/stable/edition-guide
