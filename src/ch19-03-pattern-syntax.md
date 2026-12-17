## Cú pháp Pattern {#pattern-syntax}

Trong mục này, chúng ta tập hợp tất cả cú pháp hợp lệ trong pattern và thảo luận vì sao và khi nào bạn có thể muốn dùng từng loại.

### Khớp Literal {#matching-literals}

Như bạn đã thấy ở Chương 6, bạn có thể khớp pattern trực tiếp với literal. Đoạn mã sau cho một số ví dụ:

```rust
{{#rustdoc_include ../listings/ch19-patterns-and-matching/no-listing-01-literals/src/main.rs:here}}
```

Mã này in `one` vì giá trị trong `x` là `1`. Cú pháp này hữu ích khi bạn muốn mã của mình thực hiện một hành động nếu nó nhận một giá trị cụ thể nhất định.

### Khớp biến có tên {#matching-named-variables}

Biến có tên là các pattern irrefutable khớp với bất kỳ giá trị nào, và chúng ta đã dùng chúng nhiều lần trong cuốn sách này. Tuy nhiên, có một điểm phức tạp khi bạn dùng biến có tên trong các biểu thức `match`, `if let` hoặc `while let`. Vì mỗi loại biểu thức này bắt đầu một phạm vi mới, các biến được khai báo như một phần của pattern bên trong các biểu thức này sẽ che khuất các biến cùng tên bên ngoài các cấu trúc, như trường hợp với mọi biến. Trong Listing 19-11, chúng ta khai báo một biến tên `x` với giá trị `Some(5)` và một biến `y` với giá trị `10`. Sau đó chúng ta tạo một biểu thức `match` trên giá trị `x`. Hãy nhìn các pattern trong các nhánh match và `println!` ở cuối, và thử đoán mã sẽ in ra gì trước khi chạy mã này hoặc đọc tiếp.

<Listing number="19-11" file-name="src/main.rs" caption="Một biểu thức `match` với một nhánh đưa vào một biến mới che khuất biến `y` hiện có">

```rust
{{#rustdoc_include ../listings/ch19-patterns-and-matching/listing-19-11/src/main.rs:here}}
```

</Listing>

Hãy đi qua điều xảy ra khi biểu thức `match` chạy. Pattern trong nhánh match đầu tiên không khớp với giá trị đã định nghĩa của `x`, nên mã tiếp tục.

Pattern trong nhánh match thứ hai đưa vào một biến mới tên `y` sẽ khớp với bất kỳ giá trị nào bên trong một giá trị `Some`. Vì chúng ta đang ở trong một phạm vi mới bên trong biểu thức `match`, đây là một biến `y` mới, không phải `y` chúng ta đã khai báo ở đầu với giá trị `10`. Binding `y` mới này sẽ khớp với bất kỳ giá trị nào bên trong một `Some`, đó là những gì chúng ta có trong `x`. Do đó, `y` mới này gắn với giá trị bên trong của `Some` trong `x`. Giá trị đó là `5`, nên biểu thức của nhánh đó thực thi và in `Matched, y = 5`.

Nếu `x` là một giá trị `None` thay vì `Some(5)`, các pattern trong hai nhánh đầu sẽ không khớp, nên giá trị sẽ khớp với dấu gạch dưới. Chúng ta không đưa biến `x` vào trong pattern của nhánh gạch dưới, nên `x` trong biểu thức vẫn là `x` bên ngoài chưa bị che khuất. Trong trường hợp giả định này, `match` sẽ in `Default case, x = None`.

Khi biểu thức `match` xong, phạm vi của nó kết thúc, và phạm vi của `y` bên trong cũng vậy. `println!` cuối cùng tạo ra `at the end: x = Some(5), y = 10`.

Để tạo một biểu thức `match` so sánh các giá trị của `x` và `y` bên ngoài, thay vì đưa vào một biến mới che khuất biến `y` hiện có, chúng ta cần dùng một điều kiện match guard thay thế. Chúng ta sẽ nói về match guard ở phần sau trong mục [“Thêm điều kiện bằng Match Guard”](#adding-conditionals-with-match-guards)<!-- ignore -->.

<!-- Old headings. Do not remove or links may break. -->
<a id="multiple-patterns"></a>

### Khớp nhiều Pattern {#matching-multiple-patterns}

Trong các biểu thức `match`, bạn có thể khớp nhiều pattern bằng cú pháp `|`, là toán tử _hoặc_ của pattern. Ví dụ, trong đoạn mã sau, chúng ta khớp giá trị của `x` với các nhánh match, nhánh đầu tiên có một tùy chọn _hoặc_, nghĩa là nếu giá trị của `x` khớp với một trong hai giá trị trong nhánh đó, mã của nhánh đó sẽ chạy:


```rust
{{#rustdoc_include ../listings/ch19-patterns-and-matching/no-listing-02-multiple-patterns/src/main.rs:here}}
```

Mã này in `one or two`.

### Khớp khoảng giá trị với `..=` {#matching-ranges-of-values-with-}

Cú pháp `..=` cho phép chúng ta khớp với một khoảng giá trị bao gồm cả hai đầu. Trong đoạn mã sau, khi một pattern khớp với bất kỳ giá trị nào trong khoảng đã cho, nhánh đó sẽ thực thi:

```rust
{{#rustdoc_include ../listings/ch19-patterns-and-matching/no-listing-03-ranges/src/main.rs:here}}
```

Nếu `x` là `1`, `2`, `3`, `4` hoặc `5`, nhánh đầu tiên sẽ khớp. Cú pháp này tiện hơn cho nhiều giá trị match so với dùng toán tử `|` để biểu đạt cùng ý; nếu chúng ta dùng `|`, chúng ta sẽ phải chỉ định `1 | 2 | 3 | 4 | 5`. Chỉ định một khoảng ngắn hơn nhiều, đặc biệt nếu chúng ta muốn khớp, chẳng hạn, bất kỳ số nào giữa 1 và 1.000!

Trình biên dịch kiểm tra khoảng không rỗng tại thời điểm biên dịch, và vì các kiểu duy nhất mà Rust có thể biết một khoảng có rỗng hay không là `char` và các giá trị số, khoảng chỉ được phép với các giá trị số hoặc `char`.

Đây là một ví dụ dùng các khoảng giá trị `char`:

```rust
{{#rustdoc_include ../listings/ch19-patterns-and-matching/no-listing-04-ranges-of-char/src/main.rs:here}}
```

Rust có thể biết `'c'` nằm trong khoảng của pattern đầu tiên và in `early ASCII letter`.

### Destructure để tách các giá trị {#destructuring-to-break-apart-values}

Chúng ta cũng có thể dùng pattern để destructure struct, enum và tuple để dùng các phần khác nhau của các giá trị này. Hãy đi qua từng giá trị.

<!-- Old headings. Do not remove or links may break. -->

<a id="destructuring-structs"></a>

#### Struct {#structs}

Listing 19-12 cho thấy một struct `Point` với hai trường, `x` và `y`, mà chúng ta có thể tách ra bằng một pattern với câu lệnh `let`.

<Listing number="19-12" file-name="src/main.rs" caption="Destructure các trường của một struct thành các biến riêng biệt">

```rust
{{#rustdoc_include ../listings/ch19-patterns-and-matching/listing-19-12/src/main.rs}}
```

</Listing>

Mã này tạo các biến `a` và `b` khớp với các giá trị của các trường `x` và `y` của struct `p`. Ví dụ này cho thấy tên của các biến trong pattern không nhất thiết phải khớp với tên trường của struct. Tuy nhiên, thường đặt tên biến khớp với tên trường để dễ nhớ hơn biến nào đến từ trường nào. Vì cách dùng phổ biến này, và vì viết `let Point { x: x, y: y } = p;` chứa nhiều sự lặp lại, Rust có một cách viết tắt cho các pattern khớp trường struct: bạn chỉ cần liệt kê tên của trường struct, và các biến được tạo từ pattern sẽ có cùng tên. Listing 19-13 hoạt động theo cùng cách như mã trong Listing 19-12, nhưng các biến được tạo trong pattern `let` là `x` và `y` thay vì `a` và `b`.

<Listing number="19-13" file-name="src/main.rs" caption="Destructure các trường struct bằng cách viết tắt trường struct">

```rust
{{#rustdoc_include ../listings/ch19-patterns-and-matching/listing-19-13/src/main.rs}}
```

</Listing>

Mã này tạo các biến `x` và `y` khớp với các trường `x` và `y` của biến `p`. Kết quả là các biến `x` và `y` chứa các giá trị từ struct `p`.

Chúng ta cũng có thể destructure với các giá trị literal như một phần của pattern struct thay vì tạo biến cho tất cả các trường. Làm vậy cho phép chúng ta kiểm tra một số trường với các giá trị cụ thể trong khi tạo biến để destructure các trường khác.

Trong Listing 19-14, chúng ta có một biểu thức `match` tách các giá trị `Point` thành ba trường hợp: các điểm nằm trực tiếp trên trục `x` (đúng khi `y = 0`), trên trục `y` (`x = 0`), hoặc không nằm trên trục nào.

<Listing number="19-14" file-name="src/main.rs" caption="Destructure và khớp các giá trị literal trong một pattern">

```rust
{{#rustdoc_include ../listings/ch19-patterns-and-matching/listing-19-14/src/main.rs:here}}
```

</Listing>

Nhánh đầu tiên sẽ khớp với bất kỳ điểm nào nằm trên trục `x` bằng cách chỉ định rằng trường `y` khớp nếu giá trị của nó khớp với literal `0`. Pattern vẫn tạo một biến `x` mà chúng ta có thể dùng trong mã của nhánh này.

Tương tự, nhánh thứ hai khớp với bất kỳ điểm nào trên trục `y` bằng cách chỉ định rằng trường `x` khớp nếu giá trị của nó là `0` và tạo một biến `y` cho giá trị của trường `y`. Nhánh thứ ba không chỉ định literal nào, nên nó khớp với bất kỳ `Point` nào khác và tạo biến cho cả hai trường `x` và `y`.

Trong ví dụ này, giá trị `p` khớp với nhánh thứ hai nhờ `x` chứa `0`, nên mã này sẽ in `On the y axis at 7`.

Hãy nhớ rằng biểu thức `match` ngừng kiểm tra các nhánh khi nó tìm thấy pattern khớp đầu tiên, nên dù `Point { x: 0, y: 0 }` nằm trên cả trục `x` và trục `y`, mã này sẽ chỉ in `On the x axis at 0`.

<!-- Old headings. Do not remove or links may break. -->

<a id="destructuring-enums"></a>

#### Enum {#enums}

Chúng ta đã destructure enum trong cuốn sách này (ví dụ, Listing 6-5 ở Chương 6), nhưng chúng ta chưa thảo luận tường minh rằng pattern để destructure một enum tương ứng với cách dữ liệu được lưu trong enum được định nghĩa. Ví dụ, trong Listing 19-15, chúng ta dùng enum `Message` từ Listing 6-2 và viết một `match` với các pattern sẽ destructure từng giá trị bên trong.

<Listing number="19-15" file-name="src/main.rs" caption="Destructure các variant enum chứa các loại giá trị khác nhau">

```rust
{{#rustdoc_include ../listings/ch19-patterns-and-matching/listing-19-15/src/main.rs}}
```

</Listing>

Mã này sẽ in `Change color to red 0, green 160, and blue 255`. Hãy thử đổi giá trị của `msg` để thấy mã từ các nhánh khác chạy.

Với các variant enum không có dữ liệu, như `Message::Quit`, chúng ta không thể destructure giá trị thêm nữa. Chúng ta chỉ có thể khớp trên giá trị literal `Message::Quit`, và không có biến nào trong pattern đó.

Với các variant enum giống struct, chẳng hạn `Message::Move`, chúng ta có thể dùng một pattern tương tự pattern chúng ta chỉ định để khớp struct. Sau tên variant, chúng ta đặt dấu ngoặc nhọn rồi liệt kê các trường với các biến để chúng ta tách các phần ra dùng trong mã của nhánh này. Ở đây chúng ta dùng dạng viết tắt như đã làm trong Listing 19-13.

Với các variant enum giống tuple, như `Message::Write` chứa một tuple một phần tử và `Message::ChangeColor` chứa một tuple ba phần tử, pattern tương tự pattern chúng ta chỉ định để khớp tuple. Số biến trong pattern phải khớp với số phần tử trong variant chúng ta đang khớp.

<!-- Old headings. Do not remove or links may break. -->

<a id="destructuring-nested-structs-and-enums"></a>

#### Struct và Enum lồng nhau {#nested-structs-and-enums}

Cho đến giờ, các ví dụ của chúng ta đều khớp struct hoặc enum sâu một cấp, nhưng việc khớp cũng có thể hoạt động trên các phần tử lồng nhau! Ví dụ, chúng ta có thể tái cấu trúc mã trong Listing 19-15 để hỗ trợ màu RGB và HSV trong thông điệp `ChangeColor`, như trong Listing 19-16.

<Listing number="19-16" caption="Khớp trên các enum lồng nhau">

```rust
{{#rustdoc_include ../listings/ch19-patterns-and-matching/listing-19-16/src/main.rs}}
```

</Listing>

Pattern của nhánh đầu tiên trong biểu thức `match` khớp với một variant enum `Message::ChangeColor` chứa một variant `Color::Rgb`; sau đó, pattern gắn với ba giá trị `i32` bên trong. Pattern của nhánh thứ hai cũng khớp với một variant enum `Message::ChangeColor`, nhưng enum bên trong khớp `Color::Hsv` thay thế. Chúng ta có thể chỉ định các điều kiện phức tạp này trong một biểu thức `match`, dù có hai enum liên quan.

<!-- Old headings. Do not remove or links may break. -->

<a id="destructuring-structs-and-tuples"></a>

#### Struct và Tuple {#structs-and-tuples}

Chúng ta có thể trộn, khớp và lồng các pattern destructure theo những cách còn phức tạp hơn. Ví dụ sau cho thấy một destructure phức tạp nơi chúng ta lồng struct và tuple bên trong một tuple và destructure tất cả các giá trị nguyên thủy ra:

```rust
{{#rustdoc_include ../listings/ch19-patterns-and-matching/no-listing-05-destructuring-structs-and-tuples/src/main.rs:here}}
```

Mã này cho phép chúng ta tách các kiểu phức tạp thành các phần thành phần của chúng để chúng ta có thể dùng các giá trị chúng ta quan tâm riêng biệt.

Destructure bằng pattern là một cách tiện lợi để dùng các mẩu giá trị, chẳng hạn giá trị từ mỗi trường trong một struct, riêng biệt với nhau.

### Bỏ qua giá trị trong một Pattern {#ignoring-values-in-a-pattern}

Bạn đã thấy rằng đôi khi hữu ích khi bỏ qua giá trị trong một pattern, chẳng hạn ở nhánh cuối của một `match`, để có một nhánh bắt tất cả mà thực sự không làm gì nhưng tính đến tất cả các giá trị khả dĩ còn lại. Có một vài cách để bỏ qua toàn bộ giá trị hoặc các phần của giá trị trong một pattern: dùng pattern `_` (mà bạn đã thấy), dùng pattern `_` bên trong một pattern khác, dùng một tên bắt đầu bằng dấu gạch dưới, hoặc dùng `..` để bỏ qua các phần còn lại của một giá trị. Hãy khám phá cách thức và lý do dùng từng pattern này.

<!-- Old headings. Do not remove or links may break. -->

<a id="ignoring-an-entire-value-with-_"></a>

#### Toàn bộ giá trị với `_` {#an-entire-value-with-_}

Chúng ta đã dùng dấu gạch dưới như một pattern wildcard sẽ khớp với bất kỳ giá trị nào nhưng không gắn với giá trị. Điều này đặc biệt hữu ích làm nhánh cuối trong một biểu thức `match`, nhưng chúng ta cũng có thể dùng nó trong bất kỳ pattern nào, bao gồm tham số hàm, như trong Listing 19-17.

<Listing number="19-17" file-name="src/main.rs" caption="Dùng `_` trong chữ ký hàm">

```rust
{{#rustdoc_include ../listings/ch19-patterns-and-matching/listing-19-17/src/main.rs}}
```

</Listing>

Mã này sẽ hoàn toàn bỏ qua giá trị `3` được truyền làm đối số đầu tiên, và sẽ in `This code only uses the y parameter: 4`.

Trong hầu hết các trường hợp khi bạn không còn cần một tham số hàm cụ thể, bạn sẽ đổi chữ ký để nó không bao gồm tham số không dùng. Bỏ qua một tham số hàm có thể đặc biệt hữu ích trong các trường hợp, chẳng hạn, khi bạn đang cài đặt một trait mà bạn cần một chữ ký kiểu nhất định nhưng thân hàm trong cài đặt của bạn không cần một trong các tham số. Khi đó bạn tránh nhận cảnh báo trình biên dịch về tham số hàm không dùng, như bạn sẽ nhận nếu dùng một tên.

<!-- Old headings. Do not remove or links may break. -->

<a id="ignoring-parts-of-a-value-with-a-nested-_"></a>

#### Các phần của giá trị với `_` lồng nhau {#parts-of-a-value-with-a-nested-_}

Chúng ta cũng có thể dùng `_` bên trong một pattern khác để chỉ bỏ qua một phần của giá trị, ví dụ, khi chúng ta muốn kiểm tra chỉ một phần của giá trị nhưng không dùng các phần khác trong mã tương ứng chúng ta muốn chạy. Listing 19-18 cho thấy mã chịu trách nhiệm quản lý giá trị của một cài đặt. Các yêu cầu nghiệp vụ là người dùng không được phép ghi đè một tùy chỉnh hiện có của một cài đặt nhưng có thể bỏ đặt cài đặt và cho nó một giá trị nếu hiện nó chưa được đặt.

<Listing number="19-18" caption="Dùng dấu gạch dưới trong các pattern khớp variant `Some` khi chúng ta không cần dùng giá trị bên trong `Some`">

```rust
{{#rustdoc_include ../listings/ch19-patterns-and-matching/listing-19-18/src/main.rs:here}}
```

</Listing>

Mã này sẽ in `Can't overwrite an existing customized value` rồi `setting is Some(5)`. Trong nhánh match đầu tiên, chúng ta không cần khớp hoặc dùng các giá trị bên trong cả hai variant `Some`, nhưng chúng ta cần kiểm tra trường hợp `setting_value` và `new_setting_value` đều là variant `Some`. Trong trường hợp đó, chúng ta in lý do không đổi `setting_value`, và nó không bị đổi.

Trong tất cả các trường hợp khác (nếu `setting_value` hoặc `new_setting_value` là `None`) được biểu đạt bởi pattern `_` trong nhánh thứ hai, chúng ta muốn cho phép `new_setting_value` trở thành `setting_value`.

Chúng ta cũng có thể dùng dấu gạch dưới ở nhiều nơi trong một pattern để bỏ qua các giá trị cụ thể. Listing 19-19 cho thấy một ví dụ bỏ qua giá trị thứ hai và thứ tư trong một tuple năm phần tử.

<Listing number="19-19" caption="Bỏ qua nhiều phần của một tuple">

```rust
{{#rustdoc_include ../listings/ch19-patterns-and-matching/listing-19-19/src/main.rs:here}}
```

</Listing>

Mã này sẽ in `Some numbers: 2, 8, 32`, và các giá trị `4` và `16` sẽ bị bỏ qua.

<!-- Old headings. Do not remove or links may break. -->

<a id="ignoring-an-unused-variable-by-starting-its-name-with-_"></a>

#### Biến không dùng bằng cách bắt đầu tên bằng `_` {#an-unused-variable-by-starting-its-name-with-_}

Nếu bạn tạo một biến nhưng không dùng nó ở đâu, Rust thường sẽ đưa ra cảnh báo vì một biến không dùng có thể là một lỗi. Tuy nhiên, đôi khi hữu ích khi có thể tạo một biến bạn chưa dùng, chẳng hạn khi bạn đang làm prototype hoặc mới bắt đầu một dự án. Trong tình huống này, bạn có thể bảo Rust không cảnh báo về biến không dùng bằng cách bắt đầu tên biến bằng dấu gạch dưới. Trong Listing 19-20, chúng ta tạo hai biến không dùng, nhưng khi biên dịch mã này, chúng ta chỉ nhận một cảnh báo về một trong hai.

<Listing number="19-20" file-name="src/main.rs" caption="Bắt đầu tên biến bằng dấu gạch dưới để tránh nhận cảnh báo biến không dùng">

```rust
{{#rustdoc_include ../listings/ch19-patterns-and-matching/listing-19-20/src/main.rs}}
```

</Listing>

Ở đây, chúng ta nhận một cảnh báo về việc không dùng biến `y`, nhưng chúng ta không nhận cảnh báo về việc không dùng `_x`.

Lưu ý rằng có một sự khác biệt tinh tế giữa chỉ dùng `_` và dùng một tên bắt đầu bằng dấu gạch dưới. Cú pháp `_x` vẫn gắn giá trị với biến, trong khi `_` hoàn toàn không gắn. Để cho thấy một trường hợp sự phân biệt này quan trọng, Listing 19-21 sẽ cho chúng ta một lỗi.

<Listing number="19-21" caption="Một biến không dùng bắt đầu bằng dấu gạch dưới vẫn gắn giá trị, có thể nhận ownership của giá trị.">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch19-patterns-and-matching/listing-19-21/src/main.rs:here}}
```

</Listing>

Chúng ta sẽ nhận một lỗi vì giá trị `s` vẫn sẽ bị move vào `_s`, điều ngăn chúng ta dùng lại `s`. Tuy nhiên, dùng dấu gạch dưới đứng riêng không bao giờ gắn với giá trị. Listing 19-22 sẽ biên dịch không có lỗi nào vì `s` không bị move vào `_`.

<Listing number="19-22" caption="Dùng dấu gạch dưới không gắn giá trị.">

```rust
{{#rustdoc_include ../listings/ch19-patterns-and-matching/listing-19-22/src/main.rs:here}}
```

</Listing>

Mã này hoạt động tốt vì chúng ta không bao giờ gắn `s` với bất cứ thứ gì; nó không bị move.

<a id="ignoring-remaining-parts-of-a-value-with-"></a>

#### Các phần còn lại của giá trị với `..` {#remaining-parts-of-a-value-with-}

Với các giá trị có nhiều phần, chúng ta có thể dùng cú pháp `..` để dùng các phần cụ thể và bỏ qua phần còn lại, tránh việc phải liệt kê dấu gạch dưới cho mỗi giá trị bị bỏ qua. Pattern `..` bỏ qua bất kỳ phần nào của một giá trị mà chúng ta chưa khớp tường minh trong phần còn lại của pattern. Trong Listing 19-23, chúng ta có một struct `Point` chứa một tọa độ trong không gian ba chiều. Trong biểu thức `match`, chúng ta muốn chỉ thao tác trên tọa độ `x` và bỏ qua các giá trị trong các trường `y` và `z`.

<Listing number="19-23" caption="Bỏ qua tất cả các trường của một `Point` ngoại trừ `x` bằng cách dùng `..`">

```rust
{{#rustdoc_include ../listings/ch19-patterns-and-matching/listing-19-23/src/main.rs:here}}
```

</Listing>

Chúng ta liệt kê giá trị `x` rồi chỉ cần thêm pattern `..`. Điều này nhanh hơn việc phải liệt kê `y: _` và `z: _`, đặc biệt khi chúng ta làm việc với các struct có nhiều trường trong các tình huống chỉ một hoặc hai trường là liên quan.

Cú pháp `..` sẽ mở rộng thành bao nhiêu giá trị tùy cần. Listing 19-24 cho thấy cách dùng `..` với một tuple.

<Listing number="19-24" file-name="src/main.rs" caption="Chỉ khớp giá trị đầu tiên và cuối cùng trong một tuple và bỏ qua tất cả các giá trị khác">

```rust
{{#rustdoc_include ../listings/ch19-patterns-and-matching/listing-19-24/src/main.rs}}
```

</Listing>

Trong mã này, giá trị đầu tiên và cuối cùng được khớp với `first` và `last`. `..` sẽ khớp và bỏ qua mọi thứ ở giữa.

Tuy nhiên, việc dùng `..` phải không mơ hồ. Nếu không rõ giá trị nào được dự định để khớp và giá trị nào nên bị bỏ qua, Rust sẽ cho chúng ta một lỗi. Listing 19-25 cho thấy một ví dụ dùng `..` mơ hồ, nên nó sẽ không biên dịch được.

<Listing number="19-25" file-name="src/main.rs" caption="Một nỗ lực dùng `..` theo cách mơ hồ">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch19-patterns-and-matching/listing-19-25/src/main.rs}}
```

</Listing>

Khi biên dịch ví dụ này, chúng ta nhận lỗi này:

```console
{{#include ../listings/ch19-patterns-and-matching/listing-19-25/output.txt}}
```

Rust không thể xác định cần bỏ qua bao nhiêu giá trị trong tuple trước khi khớp một giá trị với `second` rồi bao nhiêu giá trị nữa cần bỏ qua sau đó. Mã này có thể có nghĩa là chúng ta muốn bỏ qua `2`, gắn `second` với `4`, rồi bỏ qua `8`, `16` và `32`; hoặc chúng ta muốn bỏ qua `2` và `4`, gắn `second` với `8`, rồi bỏ qua `16` và `32`; và cứ thế. Tên biến `second` không có ý nghĩa đặc biệt với Rust, nên chúng ta nhận lỗi trình biên dịch vì dùng `..` ở hai nơi như thế này là mơ hồ.

<!-- Old headings. Do not remove or links may break. -->

<a id="extra-conditionals-with-match-guards"></a>

### Thêm điều kiện bằng Match Guard {#adding-conditionals-with-match-guards}

_Match guard_ là một điều kiện `if` bổ sung, được chỉ định sau pattern trong một nhánh `match`, cũng phải khớp để nhánh đó được chọn. Match guard hữu ích để biểu đạt các ý tưởng phức tạp hơn mức một mình pattern cho phép. Tuy nhiên, lưu ý rằng chúng chỉ có sẵn trong các biểu thức `match`, không phải biểu thức `if let` hay `while let`.

Điều kiện có thể dùng các biến được tạo trong pattern. Listing 19-26 cho thấy một `match` nơi nhánh đầu tiên có pattern `Some(x)` và cũng có một match guard `if x % 2 == 0` (sẽ là `true` nếu số là số chẵn).

<Listing number="19-26" caption="Thêm một match guard vào một pattern">

```rust
{{#rustdoc_include ../listings/ch19-patterns-and-matching/listing-19-26/src/main.rs:here}}
```

</Listing>

Ví dụ này sẽ in `The number 4 is even`. Khi `num` được so sánh với pattern trong nhánh đầu tiên, nó khớp vì `Some(4)` khớp với `Some(x)`. Sau đó, match guard kiểm tra xem phần dư của phép chia `x` cho 2 có bằng 0 không, và vì nó bằng, nhánh đầu tiên được chọn.

Nếu `num` là `Some(5)` thay vì vậy, match guard trong nhánh đầu tiên sẽ là `false` vì phần dư của 5 chia 2 là 1, không bằng 0. Rust khi đó sẽ chuyển sang nhánh thứ hai, sẽ khớp vì nhánh thứ hai không có match guard và do đó khớp với bất kỳ variant `Some` nào.

Không có cách nào để biểu đạt điều kiện `if x % 2 == 0` trong một pattern, nên match guard cho chúng ta khả năng biểu đạt logic này. Nhược điểm của khả năng biểu đạt bổ sung này là trình biên dịch không cố kiểm tra tính đầy đủ khi các biểu thức match guard liên quan.

Khi thảo luận Listing 19-11, chúng ta đã đề cập rằng chúng ta có thể dùng match guard để giải quyết vấn đề che khuất pattern. Hãy nhớ rằng chúng ta đã tạo một biến mới bên trong pattern trong biểu thức `match` thay vì dùng biến bên ngoài `match`. Biến mới đó nghĩa là chúng ta không thể kiểm tra với giá trị của biến bên ngoài. Listing 19-27 cho thấy cách chúng ta có thể dùng match guard để sửa vấn đề này.

<Listing number="19-27" file-name="src/main.rs" caption="Dùng match guard để kiểm tra sự bằng nhau với một biến bên ngoài">

```rust
{{#rustdoc_include ../listings/ch19-patterns-and-matching/listing-19-27/src/main.rs}}
```

</Listing>

Mã này giờ sẽ in `Default case, x = Some(5)`. Pattern trong nhánh match thứ hai không đưa vào một biến `y` mới che khuất `y` bên ngoài, nghĩa là chúng ta có thể dùng `y` bên ngoài trong match guard. Thay vì chỉ định pattern là `Some(y)`, sẽ che khuất `y` bên ngoài, chúng ta chỉ định `Some(n)`. Điều này tạo một biến mới `n` không che khuất gì vì không có biến `n` bên ngoài `match`.

Match guard `if n == y` không phải là một pattern và do đó không đưa vào biến mới. `y` này _là_ `y` bên ngoài thay vì một `y` mới che khuất nó, và chúng ta có thể tìm một giá trị có cùng giá trị với `y` bên ngoài bằng cách so sánh `n` với `y`.

Bạn cũng có thể dùng toán tử _hoặc_ `|` trong một match guard để chỉ định nhiều pattern; điều kiện match guard sẽ áp dụng cho tất cả các pattern. Listing 19-28 cho thấy độ ưu tiên khi kết hợp một pattern dùng `|` với một match guard. Phần quan trọng của ví dụ này là match guard `if y` áp dụng cho `4`, `5` _và_ `6`, dù có thể trông như `if y` chỉ áp dụng cho `6`.

<Listing number="19-28" caption="Kết hợp nhiều pattern với một match guard">

```rust
{{#rustdoc_include ../listings/ch19-patterns-and-matching/listing-19-28/src/main.rs:here}}
```

</Listing>

Điều kiện match nêu rằng nhánh chỉ khớp nếu giá trị của `x` bằng `4`, `5` hoặc `6` _và_ nếu `y` là `true`. Khi mã này chạy, pattern của nhánh đầu tiên khớp vì `x` là `4`, nhưng match guard `if y` là `false`, nên nhánh đầu tiên không được chọn. Mã chuyển sang nhánh thứ hai, nhánh này khớp, và chương trình này in `no`. Lý do là điều kiện `if` áp dụng cho toàn bộ pattern `4 | 5 | 6`, không chỉ giá trị cuối `6`. Nói cách khác, độ ưu tiên của một match guard so với một pattern hoạt động như thế này:

```text
(4 | 5 | 6) if y => ...
```

thay vì như thế này:

```text
4 | 5 | (6 if y) => ...
```

Sau khi chạy mã, hành vi về độ ưu tiên là hiển nhiên: nếu match guard chỉ áp dụng cho giá trị cuối trong danh sách các giá trị được chỉ định bằng toán tử `|`, nhánh đã khớp, và chương trình đã in `yes`.

<!-- Old headings. Do not remove or links may break. -->

<a id="-bindings"></a>

### Dùng binding `@` {#using--bindings}

Toán tử _at_ `@` cho phép chúng ta tạo một biến chứa một giá trị đồng thời với việc kiểm tra giá trị đó theo một pattern. Trong Listing 19-29, chúng ta muốn kiểm tra rằng trường `id` của một `Message::Hello` nằm trong khoảng `3..=7`. Chúng ta cũng muốn gắn giá trị với biến `id` để có thể dùng nó trong mã gắn với nhánh.

<Listing number="19-29" caption="Dùng `@` để gắn với một giá trị trong một pattern đồng thời kiểm tra nó">

```rust
{{#rustdoc_include ../listings/ch19-patterns-and-matching/listing-19-29/src/main.rs:here}}
```

</Listing>

Ví dụ này sẽ in `Found an id in range: 5`. Bằng cách chỉ định `id @` trước khoảng `3..=7`, chúng ta đang nắm bắt bất kỳ giá trị nào khớp với khoảng vào một biến tên `id` đồng thời kiểm tra rằng giá trị khớp với pattern khoảng.

Trong nhánh thứ hai, nơi chúng ta chỉ có một khoảng được chỉ định trong pattern, mã gắn với nhánh không có một biến chứa giá trị thực của trường `id`. Giá trị của trường `id` có thể là 10, 11 hoặc 12, nhưng mã đi cùng pattern đó không biết đó là giá trị nào. Mã pattern không thể dùng giá trị từ trường `id` vì chúng ta chưa lưu giá trị `id` vào một biến.

Trong nhánh cuối, nơi chúng ta đã chỉ định một biến không có khoảng, chúng ta có giá trị sẵn để dùng trong mã của nhánh trong một biến tên `id`. Lý do là chúng ta đã dùng cú pháp viết tắt trường struct. Nhưng chúng ta chưa áp dụng bất kỳ phép kiểm tra nào lên giá trị trong trường `id` ở nhánh này, như đã làm với hai nhánh đầu: bất kỳ giá trị nào cũng sẽ khớp với pattern này.

Dùng `@` cho phép chúng ta kiểm tra một giá trị và lưu nó vào một biến trong một pattern.

## Tóm tắt {#summary}

Pattern của Rust rất hữu ích trong việc phân biệt các loại dữ liệu khác nhau. Khi dùng trong các biểu thức `match`, Rust đảm bảo các pattern của bạn bao phủ mọi giá trị khả dĩ, nếu không chương trình của bạn sẽ không biên dịch được. Pattern trong các câu lệnh `let` và tham số hàm làm các cấu trúc đó hữu ích hơn, cho phép destructure các giá trị thành các phần nhỏ hơn và gán các phần đó cho biến. Chúng ta có thể tạo các pattern đơn giản hoặc phức tạp để phù hợp nhu cầu.

Tiếp theo, cho chương áp chót của cuốn sách, chúng ta sẽ xem một số khía cạnh nâng cao của nhiều tính năng của Rust.
