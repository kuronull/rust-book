## Phụ lục B: Toán tử và ký hiệu {#appendix-b-operators-and-symbols}

Phụ lục này chứa một bảng thuật ngữ về cú pháp của Rust, bao gồm các toán tử và những ký hiệu khác xuất hiện riêng lẻ hoặc trong ngữ cảnh của đường dẫn, generic, trait bound, macro, thuộc tính, chú thích, tuple và dấu ngoặc.

### Toán tử {#operators}

Bảng B-1 chứa các toán tử trong Rust, một ví dụ về cách toán tử xuất hiện trong ngữ cảnh, một giải thích ngắn, và liệu toán tử đó có thể nạp chồng được hay không. Nếu một toán tử có thể nạp chồng, trait liên quan để nạp chồng toán tử đó được liệt kê.

<span class="caption">Bảng B-1: Toán tử</span>

| Toán tử                   | Ví dụ                                                   | Giải thích                                                            | Nạp chồng được? |
| ------------------------- | ------------------------------------------------------- | --------------------------------------------------------------------- | -------------- |
| `!`                       | `ident!(...)`, `ident!{...}`, `ident![...]`             | Mở rộng macro                                                         |                |
| `!`                       | `!expr`                                                 | Phần bù theo bit hoặc logic                                           | `Not`          |
| `!=`                      | `expr != expr`                                          | So sánh khác nhau                                                     | `PartialEq`    |
| `%`                       | `expr % expr`                                           | Phần dư số học                                                        | `Rem`          |
| `%=`                      | `var %= expr`                                           | Phần dư số học và gán                                                 | `RemAssign`    |
| `&`                       | `&expr`, `&mut expr`                                    | Mượn (borrow)                                                         |                |
| `&`                       | `&type`, `&mut type`, `&'a type`, `&'a mut type`        | Kiểu con trỏ mượn                                                     |                |
| `&`                       | `expr & expr`                                           | AND theo bit                                                          | `BitAnd`       |
| `&=`                      | `var &= expr`                                           | AND theo bit và gán                                                   | `BitAndAssign` |
| `&&`                      | `expr && expr`                                          | AND logic ngắn mạch                                                   |                |
| `*`                       | `expr * expr`                                           | Phép nhân số học                                                      | `Mul`          |
| `*=`                      | `var *= expr`                                           | Phép nhân số học và gán                                               | `MulAssign`    |
| `*`                       | `*expr`                                                 | Giải tham chiếu                                                       | `Deref`        |
| `*`                       | `*const type`, `*mut type`                              | Con trỏ thô                                                           |                |
| `+`                       | `trait + trait`, `'a + trait`                           | Ràng buộc kiểu kết hợp                                                |                |
| `+`                       | `expr + expr`                                           | Phép cộng số học                                                      | `Add`          |
| `+=`                      | `var += expr`                                           | Phép cộng số học và gán                                               | `AddAssign`    |
| `,`                       | `expr, expr`                                            | Dấu phân cách đối số và phần tử                                       |                |
| `-`                       | `- expr`                                                | Phủ định số học                                                       | `Neg`          |
| `-`                       | `expr - expr`                                           | Phép trừ số học                                                       | `Sub`          |
| `-=`                      | `var -= expr`                                           | Phép trừ số học và gán                                                | `SubAssign`    |
| `->`                      | `fn(...) -> type`, <code>&vert;...&vert; -> type</code> | Kiểu trả về của hàm và closure                                        |                |
| `.`                       | `expr.ident`                                            | Truy cập trường                                                       |                |
| `.`                       | `expr.ident(expr, ...)`                                 | Gọi phương thức                                                       |                |
| `.`                       | `expr.0`, `expr.1`, v.v.                                | Đánh chỉ số tuple                                                     |                |
| `..`                      | `..`, `expr..`, `..expr`, `expr..expr`                  | Literal khoảng loại trừ vế phải                                       | `PartialOrd`   |
| `..=`                     | `..=expr`, `expr..=expr`                                | Literal khoảng bao gồm vế phải                                        | `PartialOrd`   |
| `..`                      | `..expr`                                                | Cú pháp cập nhật struct literal                                       |                |
| `..`                      | `variant(x, ..)`, `struct_type { x, .. }`               | Binding pattern “và phần còn lại”                                     |                |
| `...`                     | `expr...expr`                                           | (Đã lỗi thời, dùng `..=` thay thế) Trong pattern: pattern khoảng bao gồm |             |
| `/`                       | `expr / expr`                                           | Phép chia số học                                                      | `Div`          |
| `/=`                      | `var /= expr`                                           | Phép chia số học và gán                                               | `DivAssign`    |
| `:`                       | `pat: type`, `ident: type`                              | Ràng buộc                                                             |                |
| `:`                       | `ident: expr`                                           | Bộ khởi tạo trường struct                                             |                |
| `:`                       | `'a: loop {...}`                                        | Nhãn vòng lặp                                                         |                |
| `;`                       | `expr;`                                                 | Dấu kết thúc câu lệnh và mục                                          |                |
| `;`                       | `[...; len]`                                            | Một phần của cú pháp mảng kích thước cố định                          |                |
| `<<`                      | `expr << expr`                                          | Dịch trái                                                             | `Shl`          |
| `<<=`                     | `var <<= expr`                                          | Dịch trái và gán                                                      | `ShlAssign`    |
| `<`                       | `expr < expr`                                           | So sánh nhỏ hơn                                                       | `PartialOrd`   |
| `<=`                      | `expr <= expr`                                          | So sánh nhỏ hơn hoặc bằng                                             | `PartialOrd`   |
| `=`                       | `var = expr`, `ident = type`                            | Gán/tương đương                                                       |                |
| `==`                      | `expr == expr`                                          | So sánh bằng                                                          | `PartialEq`    |
| `=>`                      | `pat => expr`                                           | Một phần của cú pháp nhánh match                                      |                |
| `>`                       | `expr > expr`                                           | So sánh lớn hơn                                                       | `PartialOrd`   |
| `>=`                      | `expr >= expr`                                          | So sánh lớn hơn hoặc bằng                                             | `PartialOrd`   |
| `>>`                      | `expr >> expr`                                          | Dịch phải                                                             | `Shr`          |
| `>>=`                     | `var >>= expr`                                          | Dịch phải và gán                                                      | `ShrAssign`    |
| `@`                       | `ident @ pat`                                           | Binding pattern                                                       |                |
| `^`                       | `expr ^ expr`                                           | XOR theo bit                                                          | `BitXor`       |
| `^=`                      | `var ^= expr`                                           | XOR theo bit và gán                                                   | `BitXorAssign` |
| <code>&vert;</code>       | <code>pat &vert; pat</code>                             | Các lựa chọn pattern                                                  |                |
| <code>&vert;</code>       | <code>expr &vert; expr</code>                           | OR theo bit                                                           | `BitOr`        |
| <code>&vert;=</code>      | <code>var &vert;= expr</code>                           | OR theo bit và gán                                                    | `BitOrAssign`  |
| <code>&vert;&vert;</code> | <code>expr &vert;&vert; expr</code>                     | OR logic ngắn mạch                                                    |                |
| `?`                       | `expr?`                                                 | Lan truyền lỗi                                                        |                |

### Ký hiệu không phải toán tử {#non-operator-symbols}

Các bảng sau chứa tất cả các ký hiệu không hoạt động như toán tử; tức là, chúng không hoạt động như một lời gọi hàm hay phương thức.

Bảng B-2 cho thấy các ký hiệu xuất hiện riêng lẻ và hợp lệ ở nhiều vị trí.

<span class="caption">Bảng B-2: Cú pháp đứng riêng</span>

| Ký hiệu                                                                | Giải thích                                                             |
| ---------------------------------------------------------------------- | ---------------------------------------------------------------------- |
| `'ident`                                                               | Lifetime có tên hoặc nhãn vòng lặp                                     |
| Chữ số ngay sau là `u8`, `i32`, `f64`, `usize`, v.v.                   | Literal số thuộc kiểu cụ thể                                           |
| `"..."`                                                                | String literal                                                         |
| `r"..."`, `r#"..."#`, `r##"..."##`, v.v.                               | Raw string literal; các ký tự escape không được xử lý                  |
| `b"..."`                                                               | Byte string literal; tạo một mảng byte thay vì một chuỗi               |
| `br"..."`, `br#"..."#`, `br##"..."##`, v.v.                            | Raw byte string literal; kết hợp của raw và byte string literal        |
| `'...'`                                                                | Literal ký tự                                                          |
| `b'...'`                                                               | Literal byte ASCII                                                     |
| <code>&vert;...&vert; expr</code>                                      | Closure                                                                |
| `!`                                                                    | Kiểu bottom luôn rỗng cho các hàm phân kỳ                              |
| `_`                                                                    | Binding pattern “bị bỏ qua”; cũng dùng để làm literal số nguyên dễ đọc |

Bảng B-3 cho thấy các ký hiệu xuất hiện trong ngữ cảnh một đường dẫn qua hệ thống phân cấp module đến một mục.

<span class="caption">Bảng B-3: Cú pháp liên quan đến đường dẫn</span>

| Ký hiệu                                 | Giải thích                                                                                                   |
| --------------------------------------- | -------------------------------------------------------------------------------------------------------------|
| `ident::ident`                          | Đường dẫn namespace                                                                                          |
| `::path`                                | Đường dẫn tương đối so với gốc crate (tức là một đường dẫn tuyệt đối tường minh)                             |
| `self::path`                            | Đường dẫn tương đối so với module hiện tại (tức là một đường dẫn tương đối tường minh)                       |
| `super::path`                           | Đường dẫn tương đối so với cha của module hiện tại                                                           |
| `type::ident`, `<type as trait>::ident` | Hằng số, hàm và kiểu liên kết                                                                                |
| `<type>::...`                           | Mục liên kết cho một kiểu không thể gọi tên trực tiếp (ví dụ, `<&T>::...`, `<[T]>::...`, v.v.)               |
| `trait::method(...)`                    | Phân biệt một lời gọi phương thức bằng cách gọi tên trait định nghĩa nó                                      |
| `type::method(...)`                     | Phân biệt một lời gọi phương thức bằng cách gọi tên kiểu mà nó được định nghĩa cho                           |
| `<type as trait>::method(...)`          | Phân biệt một lời gọi phương thức bằng cách gọi tên trait và kiểu                                            |

Bảng B-4 cho thấy các ký hiệu xuất hiện trong ngữ cảnh dùng tham số kiểu generic.

<span class="caption">Bảng B-4: Generic</span>

| Ký hiệu                        | Giải thích                                                                                                                                          |
| ------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------- |
| `path<...>`                    | Chỉ định các tham số cho một kiểu generic trong một kiểu (ví dụ, `Vec<u8>`)                                                                         |
| `path::<...>`, `method::<...>` | Chỉ định các tham số cho một kiểu generic, hàm hoặc phương thức trong một biểu thức; thường được gọi là _turbofish_ (ví dụ, `"42".parse::<i32>()`)  |
| `fn ident<...> ...`            | Định nghĩa hàm generic                                                                                                                              |
| `struct ident<...> ...`        | Định nghĩa struct generic                                                                                                                           |
| `enum ident<...> ...`          | Định nghĩa enum generic                                                                                                                             |
| `impl<...> ...`                | Định nghĩa cài đặt generic                                                                                                                          |
| `for<...> type`                | Ràng buộc lifetime bậc cao                                                                                                                          |
| `type<ident=type>`             | Một kiểu generic nơi một hoặc nhiều associated type có phép gán cụ thể (ví dụ, `Iterator<Item=T>`)                                                  |

Bảng B-5 cho thấy các ký hiệu xuất hiện trong ngữ cảnh ràng buộc tham số kiểu generic bằng trait bound.

<span class="caption">Bảng B-5: Ràng buộc Trait Bound</span>

| Ký hiệu                       | Giải thích                                                                                                                                 |
| ----------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------ |
| `T: U`                        | Tham số generic `T` bị ràng buộc với các kiểu cài đặt `U`                                                                                  |
| `T: 'a`                       | Kiểu generic `T` phải sống lâu hơn lifetime `'a` (nghĩa là kiểu không thể chứa bắc cầu bất kỳ tham chiếu nào có lifetime ngắn hơn `'a`)    |
| `T: 'static`                  | Kiểu generic `T` không chứa tham chiếu mượn nào ngoài những tham chiếu `'static`                                                          |
| `'b: 'a`                      | Lifetime generic `'b` phải sống lâu hơn lifetime `'a`                                                                                      |
| `T: ?Sized`                   | Cho phép tham số kiểu generic là một kiểu có kích thước động                                                                               |
| `'a + trait`, `trait + trait` | Ràng buộc kiểu kết hợp                                                                                                                     |

Bảng B-6 cho thấy các ký hiệu xuất hiện trong ngữ cảnh gọi hoặc định nghĩa macro và chỉ định thuộc tính trên một mục.

<span class="caption">Bảng B-6: Macro và thuộc tính</span>

| Ký hiệu                                     | Giải thích            |
| ------------------------------------------- | --------------------- |
| `#[meta]`                                   | Thuộc tính ngoài      |
| `#![meta]`                                  | Thuộc tính trong      |
| `$ident`                                    | Thay thế macro        |
| `$ident:kind`                               | Metavariable của macro |
| `$(...)...`                                 | Lặp lại macro         |
| `ident!(...)`, `ident!{...}`, `ident![...]` | Gọi macro             |

Bảng B-7 cho thấy các ký hiệu tạo chú thích.

<span class="caption">Bảng B-7: Chú thích</span>

| Ký hiệu    | Giải thích                       |
| ---------- | -------------------------------- |
| `//`       | Chú thích dòng                   |
| `//!`      | Doc comment dòng trong           |
| `///`      | Doc comment dòng ngoài           |
| `/*...*/`  | Chú thích khối                   |
| `/*!...*/` | Doc comment khối trong           |
| `/**...*/` | Doc comment khối ngoài           |

Bảng B-8 cho thấy các ngữ cảnh dùng dấu ngoặc đơn.

<span class="caption">Bảng B-8: Dấu ngoặc đơn</span>

| Ký hiệu                  | Giải thích                                                                                  |
| ------------------------ | ------------------------------------------------------------------------------------------- |
| `()`                     | Tuple rỗng (còn gọi là unit), cả literal và kiểu                                            |
| `(expr)`                 | Biểu thức trong ngoặc                                                                       |
| `(expr,)`                | Biểu thức tuple một phần tử                                                                 |
| `(type,)`                | Kiểu tuple một phần tử                                                                      |
| `(expr, ...)`            | Biểu thức tuple                                                                             |
| `(type, ...)`            | Kiểu tuple                                                                                  |
| `expr(expr, ...)`        | Biểu thức gọi hàm; cũng dùng để khởi tạo `struct` tuple và variant `enum` tuple             |

Bảng B-9 cho thấy các ngữ cảnh dùng dấu ngoặc nhọn.

<span class="caption">Bảng B-9: Dấu ngoặc nhọn</span>

| Ngữ cảnh     | Giải thích        |
| ------------ | ----------------- |
| `{...}`      | Biểu thức khối    |
| `Type {...}` | Struct literal    |

Bảng B-10 cho thấy các ngữ cảnh dùng dấu ngoặc vuông.

<span class="caption">Bảng B-10: Dấu ngoặc vuông</span>

| Ngữ cảnh                                           | Giải thích                                                                                                                    |
| -------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------- |
| `[...]`                                            | Literal mảng                                                                                                                  |
| `[expr; len]`                                      | Literal mảng chứa `len` bản sao của `expr`                                                                                    |
| `[type; len]`                                      | Kiểu mảng chứa `len` instance của `type`                                                                                      |
| `expr[expr]`                                       | Đánh chỉ số tập hợp; có thể nạp chồng (`Index`, `IndexMut`)                                                                   |
| `expr[..]`, `expr[a..]`, `expr[..b]`, `expr[a..b]` | Đánh chỉ số tập hợp giả làm cắt slice tập hợp, dùng `Range`, `RangeFrom`, `RangeTo` hoặc `RangeFull` làm “chỉ số”             |
