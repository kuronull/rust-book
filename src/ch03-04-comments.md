## Chú thích {#comments}

Mọi lập trình viên đều cố gắng làm cho mã của mình dễ hiểu, nhưng đôi khi cần giải
thích thêm. Trong những trường hợp này, lập trình viên để lại các _chú thích_
trong mã nguồn mà trình biên dịch sẽ bỏ qua nhưng những người đọc mã nguồn có thể
thấy hữu ích.

Đây là một chú thích đơn giản:

```rust
// hello, world
```

Trong Rust, kiểu chú thích theo thông lệ bắt đầu một chú thích bằng hai dấu gạch
chéo, và chú thích kéo dài đến hết dòng. Với các chú thích dài hơn một dòng, bạn
cần thêm `//` vào mỗi dòng, như sau:

```rust
// So we're doing something complicated here, long enough that we need
// multiple lines of comments to do it! Whew! Hopefully, this comment will
// explain what's going on.
```

Chú thích cũng có thể được đặt ở cuối các dòng chứa mã:

<span class="filename">Tên file: src/main.rs</span>

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-24-comments-end-of-line/src/main.rs}}
```

Nhưng bạn sẽ thường thấy chúng được dùng theo định dạng này hơn, với chú thích nằm
trên một dòng riêng phía trên đoạn mã mà nó chú giải:

<span class="filename">Tên file: src/main.rs</span>

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-25-comments-above-line/src/main.rs}}
```

Rust cũng có một loại chú thích khác, chú thích tài liệu (documentation comment),
mà chúng ta sẽ thảo luận trong mục [“Xuất bản Crate lên
Crates.io”][publishing]<!-- ignore --> của Chương 14.

[publishing]: ch14-02-publishing-to-crates-io.html
