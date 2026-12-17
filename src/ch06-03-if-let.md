## Luồng điều khiển ngắn gọn với `if let` và `let...else` {#concise-control-flow-with-if-let-and-letelse}

Cú pháp `if let` cho phép bạn kết hợp `if` và `let` thành một cách ít dài dòng hơn để xử lý các giá trị khớp một pattern trong khi bỏ qua phần còn lại. Hãy xét chương trình trong Listing 6-6 khớp một giá trị
`Option<u8>` trong biến `config_max` nhưng chỉ muốn thực thi mã nếu giá trị là variant `Some`.

<Listing number="6-6" caption="Một `match` chỉ quan tâm đến việc thực thi mã khi giá trị là `Some`">

```rust
{{#rustdoc_include ../listings/ch06-enums-and-pattern-matching/listing-06-06/src/main.rs:here}}
```

</Listing>

Nếu giá trị là `Some`, chúng ta in ra giá trị trong variant `Some` bằng cách gắn giá trị đó với biến `max` trong pattern. Chúng ta không muốn làm gì với giá trị `None`. Để thỏa mãn biểu thức `match`, chúng ta phải
thêm `_ => ()` sau khi chỉ xử lý một variant, đó là đoạn mã khuôn mẫu phiền phức phải thêm vào.

Thay vào đó, chúng ta có thể viết điều này ngắn hơn bằng `if let`. Đoạn mã sau hoạt động giống như `match` trong Listing 6-6:

```rust
{{#rustdoc_include ../listings/ch06-enums-and-pattern-matching/no-listing-12-if-let/src/main.rs:here}}
```

Cú pháp `if let` nhận một pattern và một biểu thức ngăn cách bằng dấu bằng. Nó hoạt động giống như một `match`, trong đó biểu thức được đưa cho `match` và pattern là nhánh đầu tiên của nó. Trong trường hợp này,
pattern là `Some(max)`, và `max` gắn với giá trị bên trong `Some`. Sau đó chúng ta có thể dùng `max` trong thân khối `if let` theo cách giống như chúng ta đã dùng `max` trong nhánh `match` tương ứng. Mã trong khối
`if let` chỉ chạy nếu giá trị khớp pattern.

Dùng `if let` nghĩa là gõ ít hơn, thụt lề ít hơn và ít mã khuôn mẫu hơn. Tuy nhiên, bạn mất đi việc kiểm tra tính đầy đủ mà `match` bắt buộc, vốn đảm bảo rằng bạn không quên xử lý trường hợp nào. Lựa chọn giữa
`match` và `if let` phụ thuộc vào việc bạn đang làm gì trong tình huống cụ thể của mình và việc có được sự ngắn gọn có phải là một sự đánh đổi phù hợp cho việc mất kiểm tra tính đầy đủ hay không.

Nói cách khác, bạn có thể coi `if let` là đường cú pháp (syntax sugar) cho một `match` chạy mã khi giá trị khớp một pattern rồi bỏ qua tất cả các giá trị khác.

Chúng ta có thể thêm một `else` vào `if let`. Khối mã đi cùng `else` giống với khối mã sẽ đi cùng trường hợp `_` trong biểu thức `match` tương đương với `if let` và `else`. Hãy nhớ định nghĩa enum `Coin` trong
Listing 6-4, trong đó variant `Quarter` cũng chứa một giá trị `UsState`. Nếu chúng ta muốn đếm tất cả các đồng xu không phải quarter mà chúng ta thấy đồng thời thông báo tiểu bang của các đồng quarter, chúng ta có
thể làm điều đó bằng biểu thức `match`, như sau:

```rust
{{#rustdoc_include ../listings/ch06-enums-and-pattern-matching/no-listing-13-count-and-announce-match/src/main.rs:here}}
```

Hoặc chúng ta có thể dùng biểu thức `if let` và `else`, như sau:

```rust
{{#rustdoc_include ../listings/ch06-enums-and-pattern-matching/no-listing-14-count-and-announce-if-let-else/src/main.rs:here}}
```

## Bám theo “đường vui vẻ” (Happy Path) với `let...else` {#staying-on-the-happy-path-with-letelse}

Mẫu phổ biến là thực hiện một phép tính nào đó khi có giá trị và trả về một giá trị mặc định trong trường hợp ngược lại. Tiếp tục với ví dụ về đồng xu có giá trị `UsState`, nếu chúng ta muốn nói điều gì đó hài
hước tùy theo tiểu bang trên đồng quarter lâu đời đến đâu, chúng ta có thể đưa vào một phương thức trên `UsState` để kiểm tra tuổi của một tiểu bang, như sau:

```rust
{{#rustdoc_include ../listings/ch06-enums-and-pattern-matching/listing-06-07/src/main.rs:state}}
```

Sau đó, chúng ta có thể dùng `if let` để khớp loại đồng xu, đưa vào một biến `state` trong thân của điều kiện, như trong Listing 6-7.

<Listing number="6-7" caption="Kiểm tra xem một tiểu bang có tồn tại vào năm 1900 không bằng cách dùng các điều kiện lồng bên trong một `if let`">

```rust
{{#rustdoc_include ../listings/ch06-enums-and-pattern-matching/listing-06-07/src/main.rs:describe}}
```

</Listing>

Cách đó hoàn thành được công việc, nhưng nó đẩy công việc vào thân của câu lệnh `if let`, và nếu công việc cần làm phức tạp hơn, có thể khó theo dõi chính xác các nhánh cấp cao nhất liên hệ với nhau thế nào. Chúng
ta cũng có thể tận dụng việc biểu thức tạo ra một giá trị để hoặc tạo ra `state` từ `if let` hoặc return sớm, như trong Listing 6-8. (Bạn cũng có thể làm điều tương tự với `match`.)

<Listing number="6-8" caption="Dùng `if let` để tạo ra một giá trị hoặc return sớm">

```rust
{{#rustdoc_include ../listings/ch06-enums-and-pattern-matching/listing-06-08/src/main.rs:describe}}
```

</Listing>

Tuy nhiên, cách này theo kiểu riêng của nó cũng hơi khó theo dõi! Một nhánh của `if let` tạo ra một giá trị, còn nhánh kia return hoàn toàn khỏi hàm.

Để làm cho mẫu phổ biến này được biểu diễn đẹp hơn, Rust có `let...else`. Cú pháp `let...else` nhận một pattern ở bên trái và một biểu thức ở bên phải, rất giống `if let`, nhưng nó không có nhánh `if`, chỉ có nhánh
`else`. Nếu pattern khớp, nó sẽ gắn giá trị từ pattern vào phạm vi bên ngoài. Nếu pattern _không_ khớp, chương trình sẽ chảy vào nhánh `else`, nhánh này phải return khỏi hàm.

Trong Listing 6-9, bạn có thể thấy Listing 6-8 trông thế nào khi dùng `let...else` thay cho `if let`.

<Listing number="6-9" caption="Dùng `let...else` để làm rõ luồng chạy qua hàm">

```rust
{{#rustdoc_include ../listings/ch06-enums-and-pattern-matching/listing-06-09/src/main.rs:describe}}
```

</Listing>

Hãy để ý rằng cách này giữ chương trình trên “đường vui vẻ” trong thân chính của hàm, mà không có luồng điều khiển khác biệt đáng kể cho hai nhánh như cách `if let` làm.

Nếu bạn gặp tình huống chương trình có logic quá dài dòng để biểu diễn bằng `match`, hãy nhớ rằng `if let` và `let...else` cũng nằm trong bộ công cụ Rust của bạn.

## Tóm tắt {#summary}

Giờ chúng ta đã đề cập cách dùng enum để tạo các kiểu tùy chỉnh có thể là một trong một tập các giá trị được liệt kê. Chúng ta đã cho thấy kiểu `Option<T>` của thư viện chuẩn giúp bạn dùng hệ thống kiểu để ngăn chặn
lỗi như thế nào. Khi các giá trị enum có dữ liệu bên trong, bạn có thể dùng `match` hoặc `if let` để trích xuất và dùng các giá trị đó, tùy theo số trường hợp bạn cần xử lý.

Các chương trình Rust của bạn giờ có thể biểu đạt các khái niệm trong miền của bạn bằng struct và enum. Việc tạo các kiểu tùy chỉnh để dùng trong API của bạn đảm bảo an toàn kiểu: trình biên dịch sẽ bảo đảm các hàm của
bạn chỉ nhận các giá trị thuộc kiểu mà mỗi hàm mong đợi.

Để cung cấp cho người dùng của bạn một API được tổ chức tốt, dễ dùng và chỉ phơi bày chính xác những gì người dùng cần, bây giờ hãy chuyển sang module của Rust.
