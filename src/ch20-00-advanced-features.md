# Tính năng nâng cao {#advanced-features}

Đến giờ, bạn đã học những phần được dùng phổ biến nhất của ngôn ngữ lập trình Rust. Trước khi chúng ta làm thêm một dự án, ở Chương 21, chúng ta sẽ xem một vài khía cạnh của ngôn ngữ mà bạn có thể thỉnh thoảng gặp nhưng có thể không dùng hằng ngày. Bạn có thể dùng chương này làm tài liệu tham khảo khi gặp bất kỳ điều gì chưa biết. Các tính năng được đề cập ở đây hữu ích trong những tình huống rất cụ thể. Dù bạn có thể không thường xuyên dùng đến chúng, chúng tôi muốn đảm bảo bạn nắm được tất cả các tính năng mà Rust cung cấp.

Trong chương này, chúng ta sẽ đề cập:

- Unsafe Rust: Cách từ bỏ một số đảm bảo của Rust và nhận trách nhiệm tự duy trì các đảm bảo đó
- Trait nâng cao: Associated type, tham số kiểu mặc định, cú pháp đầy đủ điều kiện (fully qualified syntax), supertrait và mẫu newtype liên quan đến trait
- Kiểu nâng cao: Thêm về mẫu newtype, bí danh kiểu (type alias), kiểu never và kiểu có kích thước động
- Hàm và closure nâng cao: Con trỏ hàm và trả về closure
- Macro: Các cách định nghĩa mã định nghĩa thêm mã tại thời điểm biên dịch

Đó là một bộ sưu tập các tính năng của Rust với thứ gì đó cho mọi người! Bắt đầu thôi!
