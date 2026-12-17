## Mở rộng Cargo bằng lệnh tùy chỉnh {#extending-cargo-with-custom-commands}

Cargo được thiết kế để bạn có thể mở rộng nó bằng các lệnh con mới mà không phải sửa đổi nó. Nếu một file nhị phân trong `$PATH` của bạn có tên `cargo-something`, bạn có thể chạy nó như thể nó là một lệnh con của Cargo bằng cách chạy `cargo something`. Các lệnh tùy chỉnh như thế này cũng được liệt kê khi bạn chạy `cargo --list`. Có thể dùng `cargo install` để cài đặt các phần mở rộng rồi chạy chúng giống như các công cụ Cargo tích hợp sẵn là một lợi ích cực kỳ tiện lợi trong thiết kế của Cargo!

## Tóm tắt {#summary}

Chia sẻ mã bằng Cargo và [crates.io](https://crates.io/)<!-- ignore --> là một phần làm cho hệ sinh thái Rust hữu ích cho nhiều tác vụ khác nhau. Thư viện chuẩn của Rust nhỏ và ổn định, nhưng các crate dễ chia sẻ, dùng và cải thiện theo một dòng thời gian khác với của ngôn ngữ. Đừng ngại chia sẻ mã hữu ích với bạn trên [crates.io](https://crates.io/)<!-- ignore -->; nhiều khả năng nó cũng sẽ hữu ích với người khác!
