# Dùng struct để cấu trúc dữ liệu liên quan {#using-structs-to-structure-related-data}

Một _struct_, hay _structure_, là một kiểu dữ liệu tùy chỉnh cho phép bạn đóng gói và đặt tên cho nhiều giá trị liên
quan tạo thành một nhóm có ý nghĩa. Nếu bạn quen thuộc với một ngôn ngữ hướng đối tượng, struct giống như các thuộc
tính dữ liệu của một đối tượng. Trong chương này, chúng ta sẽ so sánh và đối chiếu tuple với struct để xây dựng trên
những gì bạn đã biết và chứng minh khi nào struct là cách tốt hơn để nhóm dữ liệu.

Chúng ta sẽ trình bày cách định nghĩa và khởi tạo struct. Chúng ta sẽ thảo luận cách định nghĩa các hàm liên kết
(associated function), đặc biệt là loại hàm liên kết gọi là _phương thức (method)_, để chỉ định hành vi gắn với một kiểu
struct. Struct và enum (được thảo luận ở Chương 6) là các khối xây dựng để tạo các kiểu mới trong miền của chương trình
của bạn nhằm tận dụng đầy đủ khả năng kiểm tra kiểu lúc biên dịch của Rust.
