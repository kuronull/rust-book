## Tùy chỉnh bản build bằng Release Profile {#customizing-builds-with-release-profiles}

Trong Rust, _release profile_ là các profile được định nghĩa sẵn, có thể tùy chỉnh, với các cấu hình khác nhau cho phép lập trình viên kiểm soát nhiều hơn các tùy chọn khác nhau để biên dịch mã. Mỗi profile được cấu hình độc lập với các profile khác.

Cargo có hai profile chính: profile `dev` mà Cargo dùng khi bạn chạy `cargo build`, và profile `release` mà Cargo dùng khi bạn chạy `cargo build --release`. Profile `dev` được định nghĩa với các giá trị mặc định tốt cho phát triển, và profile `release` có các giá trị mặc định tốt cho các bản build phát hành.

Những tên profile này có thể quen thuộc từ kết quả của các bản build của bạn:

<!-- manual-regeneration
anywhere, run:
cargo build
cargo build --release
and ensure output below is accurate
-->

```console
$ cargo build
    Finished `dev` profile [unoptimized + debuginfo] target(s) in 0.00s
$ cargo build --release
    Finished `release` profile [optimized] target(s) in 0.32s
```

`dev` và `release` là các profile khác nhau này được trình biên dịch dùng.

Cargo có các thiết lập mặc định cho mỗi profile áp dụng khi bạn chưa thêm tường minh bất kỳ section `[profile.*]` nào trong file _Cargo.toml_ của dự án. Bằng cách thêm các section `[profile.*]` cho bất kỳ profile nào bạn muốn tùy chỉnh, bạn ghi đè bất kỳ tập con nào của các thiết lập mặc định. Ví dụ, đây là các giá trị mặc định cho thiết lập `opt-level` của các profile `dev` và `release`:

<span class="filename">Tên file: Cargo.toml</span>

```toml
[profile.dev]
opt-level = 0

[profile.release]
opt-level = 3
```

Thiết lập `opt-level` kiểm soát số lượng tối ưu hóa mà Rust sẽ áp dụng cho mã của bạn, với phạm vi từ 0 đến 3. Áp dụng nhiều tối ưu hóa hơn kéo dài thời gian biên dịch, nên nếu bạn đang phát triển và biên dịch mã thường xuyên, bạn sẽ muốn ít tối ưu hóa hơn để biên dịch nhanh hơn ngay cả khi mã kết quả chạy chậm hơn. Do đó `opt-level` mặc định cho `dev` là `0`. Khi bạn sẵn sàng phát hành mã, tốt nhất là dành nhiều thời gian biên dịch hơn. Bạn chỉ biên dịch ở chế độ release một lần, nhưng bạn sẽ chạy chương trình đã biên dịch nhiều lần, nên chế độ release đánh đổi thời gian biên dịch dài hơn lấy mã chạy nhanh hơn. Đó là lý do `opt-level` mặc định cho profile `release` là `3`.

Bạn có thể ghi đè một thiết lập mặc định bằng cách thêm một giá trị khác cho nó trong _Cargo.toml_. Ví dụ, nếu chúng ta muốn dùng mức tối ưu hóa 1 trong profile phát triển, chúng ta có thể thêm hai dòng này vào file _Cargo.toml_ của dự án:

<span class="filename">Tên file: Cargo.toml</span>

```toml
[profile.dev]
opt-level = 1
```

Mã này ghi đè thiết lập mặc định `0`. Giờ khi chúng ta chạy `cargo build`, Cargo sẽ dùng các giá trị mặc định cho profile `dev` cộng với tùy chỉnh của chúng ta cho `opt-level`. Vì chúng ta đặt `opt-level` là `1`, Cargo sẽ áp dụng nhiều tối ưu hóa hơn mặc định, nhưng không nhiều như trong bản build release.

Để xem danh sách đầy đủ các tùy chọn cấu hình và giá trị mặc định cho mỗi profile, hãy xem [tài liệu của Cargo](https://doc.rust-lang.org/cargo/reference/profiles.html).
