# Enum và khớp mẫu (Pattern Matching) {#enums-and-pattern-matching}

Trong chương này, chúng ta sẽ xem xét các enumeration, còn gọi là _enum_. Enum cho phép bạn định nghĩa một kiểu bằng cách liệt kê các variant khả dĩ của nó. Đầu tiên
chúng ta sẽ định nghĩa và dùng một enum để cho thấy một enum có thể mã hóa ý nghĩa cùng với dữ liệu như thế nào. Tiếp theo, chúng ta sẽ khám phá một enum đặc biệt hữu ích,
gọi là `Option`, biểu diễn rằng một giá trị có thể là một thứ gì đó hoặc không có gì. Sau đó, chúng ta sẽ xem việc khớp mẫu trong biểu thức `match` giúp dễ dàng chạy các
đoạn mã khác nhau cho các giá trị khác nhau của một enum như thế nào. Cuối cùng, chúng ta sẽ đề cập cấu trúc `if let` là một thành ngữ tiện lợi và ngắn gọn khác để xử lý
enum trong mã của bạn.
