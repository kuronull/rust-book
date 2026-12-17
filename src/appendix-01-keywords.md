## Phụ lục A: Từ khóa {#appendix-a-keywords}

Các danh sách sau chứa các từ khóa được ngôn ngữ Rust dành riêng cho việc sử dụng hiện tại hoặc tương lai. Do đó, chúng không thể được dùng làm định danh (identifier) (trừ khi dùng dưới dạng định danh thô, như chúng ta thảo luận trong mục [“Định danh thô”][raw-identifiers]<!-- ignore -->). _Định danh_ là tên của hàm, biến, tham số, trường struct, module, crate, hằng số, macro, giá trị static, thuộc tính, kiểu, trait hoặc lifetime.

[raw-identifiers]: #raw-identifiers

### Từ khóa đang được sử dụng {#keywords-currently-in-use}

Sau đây là danh sách các từ khóa đang được sử dụng, kèm mô tả chức năng của chúng.

- **`as`**: Thực hiện ép kiểu nguyên thủy, phân biệt trait cụ thể chứa một mục, hoặc đổi tên các mục trong câu lệnh `use`.
- **`async`**: Trả về một `Future` thay vì chặn thread hiện tại.
- **`await`**: Tạm dừng thực thi cho đến khi kết quả của một `Future` sẵn sàng.
- **`break`**: Thoát khỏi một vòng lặp ngay lập tức.
- **`const`**: Định nghĩa các mục hằng số hoặc con trỏ thô hằng số.
- **`continue`**: Tiếp tục sang lần lặp tiếp theo của vòng lặp.
- **`crate`**: Trong một đường dẫn module, chỉ gốc của crate.
- **`dyn`**: Điều phối động (dynamic dispatch) đến một trait object.
- **`else`**: Nhánh dự phòng cho các cấu trúc điều khiển luồng `if` và `if let`.
- **`enum`**: Định nghĩa một enum.
- **`extern`**: Liên kết một hàm hoặc biến bên ngoài.
- **`false`**: Literal boolean sai.
- **`fn`**: Định nghĩa một hàm hoặc kiểu con trỏ hàm.
- **`for`**: Lặp qua các phần tử từ một iterator, cài đặt một trait, hoặc chỉ định một lifetime bậc cao (higher ranked).
- **`if`**: Rẽ nhánh dựa trên kết quả của một biểu thức điều kiện.
- **`impl`**: Cài đặt chức năng nội tại hoặc chức năng của trait.
- **`in`**: Một phần của cú pháp vòng lặp `for`.
- **`let`**: Gắn (bind) một biến.
- **`loop`**: Lặp vô điều kiện.
- **`match`**: Khớp một giá trị với các pattern.
- **`mod`**: Định nghĩa một module.
- **`move`**: Làm một closure lấy ownership của tất cả các giá trị nó nắm bắt.
- **`mut`**: Chỉ tính khả biến trong tham chiếu, con trỏ thô hoặc binding pattern.
- **`pub`**: Chỉ khả năng hiển thị công khai trong các trường struct, khối `impl` hoặc module.
- **`ref`**: Gắn theo tham chiếu.
- **`return`**: Trả về từ hàm.
- **`Self`**: Một bí danh kiểu cho kiểu mà chúng ta đang định nghĩa hoặc cài đặt.
- **`self`**: Chủ thể của phương thức hoặc module hiện tại.
- **`static`**: Biến toàn cục hoặc lifetime kéo dài suốt thời gian thực thi chương trình.
- **`struct`**: Định nghĩa một struct.
- **`super`**: Module cha của module hiện tại.
- **`trait`**: Định nghĩa một trait.
- **`true`**: Literal boolean đúng.
- **`type`**: Định nghĩa một bí danh kiểu hoặc associated type.
- **`union`**: Định nghĩa một [union][union]<!-- ignore -->; chỉ là từ khóa khi được dùng trong khai báo union.
- **`unsafe`**: Chỉ mã, hàm, trait hoặc cài đặt unsafe.
- **`use`**: Đưa các ký hiệu vào phạm vi.
- **`where`**: Chỉ các mệnh đề ràng buộc một kiểu.
- **`while`**: Lặp có điều kiện dựa trên kết quả của một biểu thức.

[union]: ../reference/items/unions.html

### Từ khóa dành riêng cho tương lai {#keywords-reserved-for-future-use}

Các từ khóa sau chưa có chức năng nào nhưng được Rust dành riêng cho việc sử dụng tiềm năng trong tương lai:

- `abstract`
- `become`
- `box`
- `do`
- `final`
- `gen`
- `macro`
- `override`
- `priv`
- `try`
- `typeof`
- `unsized`
- `virtual`
- `yield`

### Định danh thô {#raw-identifiers}

_Định danh thô (raw identifier)_ là cú pháp cho phép bạn dùng từ khóa ở nơi chúng thường không được phép. Bạn dùng một định danh thô bằng cách thêm tiền tố `r#` vào một từ khóa.

Ví dụ, `match` là một từ khóa. Nếu bạn thử biên dịch hàm sau dùng `match` làm tên:

<span class="filename">Tên file: src/main.rs</span>

```rust,ignore,does_not_compile
fn match(needle: &str, haystack: &str) -> bool {
    haystack.contains(needle)
}
```

bạn sẽ nhận lỗi này:

```text
error: expected identifier, found keyword `match`
 --> src/main.rs:4:4
  |
4 | fn match(needle: &str, haystack: &str) -> bool {
  |    ^^^^^ expected identifier, found keyword
```

Lỗi cho thấy bạn không thể dùng từ khóa `match` làm định danh của hàm. Để dùng `match` làm tên hàm, bạn cần dùng cú pháp định danh thô, như thế này:

<span class="filename">Tên file: src/main.rs</span>

```rust
fn r#match(needle: &str, haystack: &str) -> bool {
    haystack.contains(needle)
}

fn main() {
    assert!(r#match("foo", "foobar"));
}
```

Mã này sẽ biên dịch không có lỗi. Lưu ý tiền tố `r#` trên tên hàm trong định nghĩa của nó cũng như ở nơi hàm được gọi trong `main`.

Định danh thô cho phép bạn dùng bất kỳ từ nào bạn chọn làm định danh, ngay cả khi từ đó tình cờ là một từ khóa dành riêng. Điều này cho chúng ta nhiều tự do hơn để chọn tên định danh, cũng như cho phép chúng ta tích hợp với các chương trình được viết bằng một ngôn ngữ nơi các từ này không phải là từ khóa. Ngoài ra, định danh thô cho phép bạn dùng các thư viện được viết ở một edition Rust khác với edition crate của bạn dùng. Ví dụ, `try` không phải là từ khóa ở edition 2015 nhưng là từ khóa ở các edition 2018, 2021 và 2024. Nếu bạn phụ thuộc vào một thư viện được viết bằng edition 2015 và có một hàm `try`, bạn sẽ cần dùng cú pháp định danh thô, `r#try` trong trường hợp này, để gọi hàm đó từ mã của bạn ở các edition sau. Xem [Phụ lục E][appendix-e]<!-- ignore --> để biết thêm thông tin về edition.

[appendix-e]: appendix-05-editions.html
