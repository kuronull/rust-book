# Dự án cuối: Xây dựng máy chủ web đa luồng {#final-project-building-a-multithreaded-web-server}

Đó là một hành trình dài, nhưng chúng ta đã đến cuối cuốn sách. Trong chương này, chúng ta sẽ cùng nhau xây dựng thêm một dự án để minh họa một số khái niệm đã đề cập trong các chương cuối, cũng như ôn lại một số bài học trước đó.

Cho dự án cuối của chúng ta, chúng ta sẽ làm một máy chủ web nói “Hello!” và trông giống Hình 21-1 trong trình duyệt web.

Đây là kế hoạch của chúng ta để xây dựng máy chủ web:

1. Tìm hiểu một chút về TCP và HTTP.
2. Lắng nghe các kết nối TCP trên một socket.
3. Phân tích một số ít yêu cầu HTTP.
4. Tạo một phản hồi HTTP đúng chuẩn.
5. Cải thiện thông lượng của máy chủ bằng một thread pool.

<img alt="Ảnh chụp màn hình một trình duyệt web truy cập địa chỉ 127.0.0.1:8080 hiển thị một trang web với nội dung văn bản “Hello! Hi from Rust”" src="img/trpl21-01.png" class="center" style="width: 50%;" />

<span class="caption">Hình 21-1: Dự án chung cuối cùng của chúng ta</span>

Trước khi bắt đầu, chúng ta nên đề cập hai chi tiết. Thứ nhất, phương pháp chúng ta dùng sẽ không phải là cách tốt nhất để xây dựng một máy chủ web bằng Rust. Các thành viên cộng đồng đã xuất bản nhiều crate sẵn sàng cho production trên [crates.io](https://crates.io/) cung cấp các cài đặt máy chủ web và thread pool đầy đủ hơn những gì chúng ta sẽ xây dựng. Tuy nhiên, ý định của chúng ta trong chương này là giúp bạn học, không phải đi đường tắt. Vì Rust là một ngôn ngữ lập trình hệ thống, chúng ta có thể chọn mức trừu tượng mình muốn làm việc và có thể đi xuống mức thấp hơn mức có thể hoặc thực tế trong các ngôn ngữ khác.

Thứ hai, chúng ta sẽ không dùng async và await ở đây. Xây dựng một thread pool đã là một thử thách đủ lớn rồi, không cần thêm việc xây dựng một async runtime! Tuy nhiên, chúng ta sẽ lưu ý cách async và await có thể áp dụng cho một số vấn đề tương tự mà chúng ta sẽ thấy trong chương này. Cuối cùng, như chúng ta đã lưu ý ở Chương 17, nhiều async runtime dùng thread pool để quản lý công việc của chúng.

Do đó chúng ta sẽ viết thủ công máy chủ HTTP cơ bản và thread pool để bạn có thể học các ý tưởng và kỹ thuật chung đằng sau các crate bạn có thể dùng trong tương lai.
