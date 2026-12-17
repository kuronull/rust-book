## Refutability: Pattern có thể khớp thất bại hay không {#refutability-whether-a-pattern-might-fail-to-match}

Pattern có hai dạng: refutable và irrefutable. Các pattern sẽ khớp với mọi giá trị khả dĩ được truyền vào là _irrefutable_ (không thể bác bỏ). Một ví dụ là `x` trong câu lệnh `let x = 5;` vì `x` khớp với mọi thứ và do đó không thể thất bại khi khớp. Các pattern có thể khớp thất bại với một số giá trị khả dĩ là _refutable_ (có thể bác bỏ). Một ví dụ là `Some(x)` trong biểu thức `if let Some(x) = a_value` vì nếu giá trị trong biến `a_value` là `None` thay vì `Some`, pattern `Some(x)` sẽ không khớp.

Tham số hàm, câu lệnh `let` và vòng lặp `for` chỉ có thể chấp nhận pattern irrefutable vì chương trình không thể làm gì có ý nghĩa khi các giá trị không khớp. Các biểu thức `if let` và `while let` và câu lệnh `let...else` chấp nhận cả pattern refutable và irrefutable, nhưng trình biên dịch cảnh báo về pattern irrefutable vì, theo định nghĩa, chúng được dự định để xử lý thất bại có thể xảy ra: chức năng của một điều kiện nằm ở khả năng hoạt động khác nhau tùy thuộc thành công hay thất bại.

Nhìn chung, bạn không cần lo về sự phân biệt giữa pattern refutable và irrefutable; tuy nhiên, bạn cần quen với khái niệm refutability để có thể phản hồi khi bạn thấy nó trong một thông báo lỗi. Trong những trường hợp đó, bạn sẽ cần đổi pattern hoặc cấu trúc bạn đang dùng pattern với nó, tùy thuộc vào hành vi dự định của mã.

Hãy xem một ví dụ về điều xảy ra khi chúng ta cố dùng một pattern refutable ở nơi Rust yêu cầu một pattern irrefutable và ngược lại. Listing 19-8 cho thấy một câu lệnh `let`, nhưng với pattern, chúng ta đã chỉ định `Some(x)`, một pattern refutable. Như bạn có thể mong đợi, mã này sẽ không biên dịch được.

<Listing number="19-8" caption="Cố dùng một pattern refutable với `let`">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch19-patterns-and-matching/listing-19-08/src/main.rs:here}}
```

</Listing>

Nếu `some_option_value` là một giá trị `None`, nó sẽ không khớp với pattern `Some(x)`, nghĩa là pattern là refutable. Tuy nhiên, câu lệnh `let` chỉ có thể chấp nhận một pattern irrefutable vì không có gì hợp lệ mà mã có thể làm với một giá trị `None`. Tại thời điểm biên dịch, Rust sẽ phàn nàn rằng chúng ta đã cố dùng một pattern refutable ở nơi cần một pattern irrefutable:

```console
{{#include ../listings/ch19-patterns-and-matching/listing-19-08/output.txt}}
```

Vì chúng ta không bao phủ (và không thể bao phủ!) mọi giá trị hợp lệ bằng pattern `Some(x)`, Rust đưa ra lỗi trình biên dịch một cách chính đáng.

Nếu chúng ta có một pattern refutable ở nơi cần một pattern irrefutable, chúng ta có thể sửa bằng cách đổi mã dùng pattern: thay vì dùng `let`, chúng ta có thể dùng `let...else`. Khi đó, nếu pattern không khớp, mã trong dấu ngoặc nhọn sẽ xử lý giá trị. Listing 19-9 cho thấy cách sửa mã trong Listing 19-8.

<Listing number="19-9" caption="Dùng `let...else` và một khối với pattern refutable thay vì `let`">

```rust
{{#rustdoc_include ../listings/ch19-patterns-and-matching/listing-19-09/src/main.rs:here}}
```

</Listing>

Chúng ta đã cho mã một lối thoát! Mã này hoàn toàn hợp lệ, dù nó nghĩa là chúng ta không thể dùng một pattern irrefutable mà không nhận cảnh báo. Nếu chúng ta đưa cho `let...else` một pattern sẽ luôn khớp, chẳng hạn `x`, như trong Listing 19-10, trình biên dịch sẽ đưa ra cảnh báo.

<Listing number="19-10" caption="Cố dùng một pattern irrefutable với `let...else`">

```rust
{{#rustdoc_include ../listings/ch19-patterns-and-matching/listing-19-10/src/main.rs:here}}
```

</Listing>

Rust phàn nàn rằng dùng `let...else` với một pattern irrefutable là vô nghĩa vì `else` sẽ không bao giờ đạt tới:

```console
{{#include ../listings/ch19-patterns-and-matching/listing-19-10/output.txt}}
```

Vì lý do này, các nhánh match phải dùng pattern refutable, ngoại trừ nhánh cuối, nên khớp mọi giá trị còn lại bằng một pattern irrefutable. Rust cho phép chúng ta dùng một pattern irrefutable trong một `match` chỉ có một nhánh, nhưng cú pháp này không đặc biệt hữu ích và có thể được thay bằng một câu lệnh `let` đơn giản hơn.

Giờ bạn đã biết nơi dùng pattern và sự khác biệt giữa pattern refutable và irrefutable, hãy đề cập tất cả cú pháp chúng ta có thể dùng để tạo pattern.
