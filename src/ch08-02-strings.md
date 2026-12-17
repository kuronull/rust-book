## Lưu văn bản mã hóa UTF-8 với String {#storing-utf-8-encoded-text-with-strings}

Chúng ta đã nói về chuỗi ở Chương 4, nhưng giờ chúng ta sẽ xem xét chúng sâu hơn. Các Rustacean mới thường bị vướng ở chuỗi vì sự kết hợp của ba lý do: xu hướng phơi bày các lỗi có thể xảy ra của Rust, chuỗi là một cấu trúc dữ
liệu phức tạp hơn nhiều lập trình viên nghĩ, và UTF-8. Những yếu tố này kết hợp theo cách có vẻ khó khăn khi bạn đến từ các ngôn ngữ lập trình khác.

Chúng ta thảo luận về chuỗi trong ngữ cảnh của collection vì chuỗi được cài đặt như một collection các byte, cộng với một số phương thức cung cấp chức năng hữu ích khi các byte đó được diễn giải thành văn bản. Trong mục này,
chúng ta sẽ nói về các thao tác trên `String` mà mọi kiểu collection đều có, chẳng hạn tạo, cập nhật và đọc. Chúng ta cũng sẽ thảo luận những điểm mà `String` khác với các collection khác, cụ thể là việc đánh chỉ mục vào
`String` phức tạp như thế nào do sự khác biệt giữa cách con người và máy tính diễn giải dữ liệu `String`.

<!-- Old headings. Do not remove or links may break. -->

<a id="what-is-a-string"></a>

### Định nghĩa chuỗi {#defining-strings}

Trước tiên chúng ta sẽ định nghĩa điều chúng ta muốn nói bằng thuật ngữ _chuỗi (string)_. Rust chỉ có một kiểu chuỗi trong ngôn ngữ lõi, đó là string slice `str`, thường thấy ở dạng được mượn của nó, `&str`. Ở Chương
4, chúng ta đã nói về string slice, là các tham chiếu đến một số dữ liệu chuỗi mã hóa UTF-8 được lưu ở nơi khác. Chẳng hạn, string literal được lưu trong file nhị phân của chương trình và do đó là string slice.

Kiểu `String`, được cung cấp bởi thư viện chuẩn của Rust thay vì được viết sẵn vào ngôn ngữ lõi, là một kiểu chuỗi mã hóa UTF-8 có thể mở rộng, khả biến, có ownership. Khi các Rustacean nhắc đến “chuỗi” trong Rust, họ có thể
đang đề cập đến kiểu `String` hoặc kiểu string slice `&str`, chứ không chỉ một trong hai kiểu đó. Dù mục này chủ yếu nói về `String`, cả hai kiểu đều được dùng nhiều trong thư viện chuẩn của Rust, và cả `String` lẫn string slice
đều mã hóa UTF-8.

### Tạo một String mới {#creating-a-new-string}

Nhiều thao tác giống nhau có sẵn với `Vec<T>` cũng có sẵn với `String` vì `String` thực ra được cài đặt như một lớp bọc quanh một vector các byte với một số đảm bảo, hạn chế và khả năng bổ sung. Một ví dụ về hàm hoạt động
giống nhau với `Vec<T>` và `String` là hàm `new` để tạo một instance, như trong Listing 8-11.

<Listing number="8-11" caption="Tạo một `String` mới, rỗng">

```rust
{{#rustdoc_include ../listings/ch08-common-collections/listing-08-11/src/main.rs:here}}
```

</Listing>

Dòng này tạo một chuỗi mới, rỗng, tên `s`, mà sau đó chúng ta có thể nạp dữ liệu vào. Thường chúng ta sẽ có một số dữ liệu ban đầu mà chúng ta muốn bắt đầu chuỗi. Cho việc đó, chúng ta dùng phương thức `to_string`, có sẵn
trên bất kỳ kiểu nào cài đặt trait `Display`, như string literal. Listing 8-12 cho thấy hai ví dụ.

<Listing number="8-12" caption="Dùng phương thức `to_string` để tạo một `String` từ một string literal">

```rust
{{#rustdoc_include ../listings/ch08-common-collections/listing-08-12/src/main.rs:here}}
```

</Listing>

Mã này tạo một chuỗi chứa `initial contents`.

Chúng ta cũng có thể dùng hàm `String::from` để tạo một `String` từ một string literal. Mã trong Listing 8-13 tương đương với mã trong Listing 8-12 dùng `to_string`.

<Listing number="8-13" caption="Dùng hàm `String::from` để tạo một `String` từ một string literal">

```rust
{{#rustdoc_include ../listings/ch08-common-collections/listing-08-13/src/main.rs:here}}
```

</Listing>

Vì chuỗi được dùng cho rất nhiều việc, chúng ta có thể dùng nhiều API generic khác nhau cho chuỗi, mang lại cho chúng ta nhiều lựa chọn. Một số có vẻ thừa, nhưng chúng đều có chỗ đứng của mình! Trong trường hợp này,
`String::from` và `to_string` làm cùng một việc, nên bạn chọn cái nào là vấn đề phong cách và khả năng đọc.

Hãy nhớ rằng chuỗi được mã hóa UTF-8, nên chúng ta có thể đưa bất kỳ dữ liệu nào được mã hóa đúng vào trong chúng, như trong Listing 8-14.

<Listing number="8-14" caption="Lưu lời chào bằng nhiều ngôn ngữ khác nhau trong các chuỗi">

```rust
{{#rustdoc_include ../listings/ch08-common-collections/listing-08-14/src/main.rs:here}}
```

</Listing>

Tất cả đều là các giá trị `String` hợp lệ.

### Cập nhật một String {#updating-a-string}

Một `String` có thể tăng kích thước và nội dung của nó có thể thay đổi, giống như nội dung của một `Vec<T>`, nếu bạn push thêm dữ liệu vào nó. Ngoài ra, bạn có thể tiện lợi dùng toán tử `+` hoặc macro `format!` để nối các giá
trị `String`.

<!-- Old headings. Do not remove or links may break. -->

<a id="appending-to-a-string-with-push_str-and-push"></a>

#### Nối thêm bằng `push_str` hoặc `push` {#appending-with-push_str-or-push}

Chúng ta có thể làm một `String` lớn lên bằng cách dùng phương thức `push_str` để nối thêm một string slice, như trong Listing 8-15.

<Listing number="8-15" caption="Nối một string slice vào một `String` dùng phương thức `push_str`">

```rust
{{#rustdoc_include ../listings/ch08-common-collections/listing-08-15/src/main.rs:here}}
```

</Listing>

Sau hai dòng này, `s` sẽ chứa `foobar`. Phương thức `push_str` nhận một string slice vì chúng ta không nhất thiết muốn nhận ownership của tham số. Ví dụ, trong mã ở Listing 8-16, chúng ta muốn có thể dùng `s2` sau khi nối
nội dung của nó vào `s1`.

<Listing number="8-16" caption="Dùng một string slice sau khi nối nội dung của nó vào một `String`">

```rust
{{#rustdoc_include ../listings/ch08-common-collections/listing-08-16/src/main.rs:here}}
```

</Listing>

Nếu phương thức `push_str` nhận ownership của `s2`, chúng ta sẽ không thể in giá trị của nó ở dòng cuối. Tuy nhiên, mã này hoạt động như chúng ta mong đợi!

Phương thức `push` nhận một ký tự đơn làm tham số và thêm nó vào `String`. Listing 8-17 thêm chữ _l_ vào một `String` bằng phương thức `push`.

<Listing number="8-17" caption="Thêm một ký tự vào giá trị `String` bằng `push`">

```rust
{{#rustdoc_include ../listings/ch08-common-collections/listing-08-17/src/main.rs:here}}
```

</Listing>

Kết quả là `s` sẽ chứa `lol`.

<!-- Old headings. Do not remove or links may break. -->

<a id="concatenation-with-the--operator-or-the-format-macro"></a>

#### Nối bằng `+` hoặc `format!` {#concatenating-with--or-format}

Thường bạn sẽ muốn kết hợp hai chuỗi có sẵn. Một cách để làm vậy là dùng toán tử `+`, như trong Listing 8-18.

<Listing number="8-18" caption="Dùng toán tử `+` để kết hợp hai giá trị `String` thành một giá trị `String` mới">

```rust
{{#rustdoc_include ../listings/ch08-common-collections/listing-08-18/src/main.rs:here}}
```

</Listing>

Chuỗi `s3` sẽ chứa `Hello, world!`. Lý do `s1` không còn hợp lệ sau phép cộng, và lý do chúng ta dùng một tham chiếu đến `s2`, liên quan đến chữ ký của phương thức được gọi khi chúng ta dùng toán tử `+`. Toán tử `+` dùng
phương thức `add`, có chữ ký trông giống như sau:

```rust,ignore
fn add(self, s: &str) -> String {
```

Trong thư viện chuẩn, bạn sẽ thấy `add` được định nghĩa bằng generic và associated type. Ở đây, chúng ta đã thay thế bằng các kiểu cụ thể, đó là điều xảy ra khi chúng ta gọi phương thức này với các giá trị `String`. Chúng ta sẽ
thảo luận generic ở Chương 10. Chữ ký này cho chúng ta những manh mối cần thiết để hiểu những chỗ khó của toán tử `+`.

Thứ nhất, `s2` có một `&`, nghĩa là chúng ta đang cộng một tham chiếu của chuỗi thứ hai vào chuỗi thứ nhất. Điều này là do tham số `s` trong hàm `add`: chúng ta chỉ có thể cộng một string slice vào một `String`; chúng ta không
thể cộng hai giá trị `String` với nhau. Nhưng khoan—kiểu của `&s2` là `&String`, không phải `&str`, như được chỉ định ở tham số thứ hai của `add`. Vậy tại sao Listing 8-18 lại biên dịch được?

Lý do chúng ta có thể dùng `&s2` trong lời gọi `add` là trình biên dịch có thể ép kiểu (coerce) đối số `&String` thành `&str`. Khi chúng ta gọi phương thức `add`, Rust dùng deref coercion, ở đây biến `&s2` thành `&s2[..]`. Chúng
ta sẽ thảo luận deref coercion sâu hơn ở Chương 15. Vì `add` không nhận ownership của tham số `s`, `s2` vẫn sẽ là một `String` hợp lệ sau thao tác này.

Thứ hai, chúng ta có thể thấy trong chữ ký rằng `add` nhận ownership của `self` vì `self` _không_ có `&`. Điều này nghĩa là `s1` trong Listing 8-18 sẽ bị move vào lời gọi `add` và sẽ không còn hợp lệ sau đó. Vì vậy, dù `let s3 =
s1 + &s2;` trông như sẽ sao chép cả hai chuỗi và tạo một chuỗi mới, câu lệnh này thực ra nhận ownership của `s1`, nối một bản sao nội dung của `s2`, rồi trả lại ownership của kết quả. Nói cách khác, nó trông như đang tạo
nhiều bản sao, nhưng không phải vậy; phần cài đặt hiệu quả hơn việc sao chép.

Nếu chúng ta cần nối nhiều chuỗi, hành vi của toán tử `+` trở nên cồng kềnh:

```rust
{{#rustdoc_include ../listings/ch08-common-collections/no-listing-01-concat-multiple-strings/src/main.rs:here}}
```

Đến đây, `s` sẽ là `tic-tac-toe`. Với tất cả các ký tự `+` và `"`, khó thấy điều gì đang diễn ra. Để kết hợp chuỗi theo những cách phức tạp hơn, chúng ta có thể dùng macro `format!` thay thế:

```rust
{{#rustdoc_include ../listings/ch08-common-collections/no-listing-02-format/src/main.rs:here}}
```

Mã này cũng đặt `s` thành `tic-tac-toe`. Macro `format!` hoạt động giống `println!`, nhưng thay vì in đầu ra ra màn hình, nó trả về một `String` chứa nội dung. Phiên bản mã dùng `format!` dễ đọc hơn nhiều, và mã được macro
`format!` sinh ra dùng tham chiếu nên lời gọi này không nhận ownership của bất kỳ tham số nào.

### Đánh chỉ mục vào String {#indexing-into-strings}

Trong nhiều ngôn ngữ lập trình khác, truy cập từng ký tự riêng lẻ trong một chuỗi bằng cách tham chiếu chúng theo chỉ số là thao tác hợp lệ và phổ biến. Tuy nhiên, nếu bạn cố truy cập các phần của một `String` bằng cú pháp
đánh chỉ mục trong Rust, bạn sẽ nhận một lỗi. Hãy xét mã không hợp lệ trong Listing 8-19.

<Listing number="8-19" caption="Cố dùng cú pháp đánh chỉ mục với một `String`">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch08-common-collections/listing-08-19/src/main.rs:here}}
```

</Listing>

Mã này sẽ gây ra lỗi sau:

```console
{{#include ../listings/ch08-common-collections/listing-08-19/output.txt}}
```

Lỗi đã nói lên tất cả: chuỗi Rust không hỗ trợ đánh chỉ mục. Nhưng tại sao không? Để trả lời câu hỏi đó, chúng ta cần thảo luận cách Rust lưu chuỗi trong bộ nhớ.

#### Biểu diễn bên trong {#internal-representation}

`String` là một lớp bọc quanh `Vec<u8>`. Hãy xem một số chuỗi ví dụ mã hóa UTF-8 đúng từ Listing 8-14. Đầu tiên, chuỗi này:

```rust
{{#rustdoc_include ../listings/ch08-common-collections/listing-08-14/src/main.rs:spanish}}
```

Trong trường hợp này, `len` sẽ là `4`, nghĩa là vector lưu chuỗi `"Hola"` dài 4 byte. Mỗi chữ cái này chiếm 1 byte khi mã hóa trong UTF-8. Tuy nhiên, dòng tiếp theo có thể làm bạn ngạc nhiên (lưu ý rằng chuỗi này bắt đầu bằng
chữ Cyrillic hoa _Ze_, không phải số 3):

```rust
{{#rustdoc_include ../listings/ch08-common-collections/listing-08-14/src/main.rs:russian}}
```

Nếu được hỏi chuỗi dài bao nhiêu, bạn có thể nói 12. Thực tế, câu trả lời của Rust là 24: đó là số byte cần để mã hóa “Здравствуйте” trong UTF-8, vì mỗi giá trị vô hướng Unicode trong chuỗi đó chiếm 2 byte lưu trữ. Do đó, một
chỉ số vào các byte của chuỗi sẽ không phải lúc nào cũng tương ứng với một giá trị vô hướng Unicode hợp lệ. Để minh họa, hãy xét mã Rust không hợp lệ này:

```rust,ignore,does_not_compile
let hello = "Здравствуйте";
let answer = &hello[0];
```

Bạn đã biết rằng `answer` sẽ không phải là `З`, chữ cái đầu tiên. Khi mã hóa trong UTF-8, byte đầu tiên của `З` là `208` và byte thứ hai là `151`, nên có vẻ `answer` thực ra nên là `208`, nhưng `208` không phải là một ký tự hợp lệ khi
đứng riêng. Trả về `208` có lẽ không phải điều người dùng muốn nếu họ hỏi chữ cái đầu tiên của chuỗi này; tuy nhiên, đó là dữ liệu duy nhất mà Rust có tại chỉ số byte 0. Người dùng nhìn chung không muốn giá trị byte được trả
về, ngay cả khi chuỗi chỉ chứa chữ cái Latin: nếu `&"hi"[0]` là mã hợp lệ trả về giá trị byte, nó sẽ trả về `104`, không phải `h`.

Câu trả lời, vậy, là để tránh trả về một giá trị bất ngờ và gây ra lỗi có thể không được phát hiện ngay, Rust hoàn toàn không biên dịch mã này và ngăn chặn những hiểu lầm sớm trong quá trình phát triển.

<!-- Old headings. Do not remove or links may break. -->

<a id="bytes-and-scalar-values-and-grapheme-clusters-oh-my"></a>

#### Byte, giá trị vô hướng và cụm grapheme {#bytes-scalar-values-and-grapheme-clusters}

Một điểm khác về UTF-8 là thực ra có ba cách liên quan để nhìn chuỗi từ góc nhìn của Rust: dưới dạng byte, giá trị vô hướng (scalar value), và cụm grapheme (grapheme cluster) (thứ gần nhất với những gì chúng ta gọi là _chữ
cái_).

Nếu chúng ta nhìn từ tiếng Hindi “नमस्ते” viết bằng chữ Devanagari, nó được lưu dưới dạng một vector các giá trị `u8` trông như sau:

```text
[224, 164, 168, 224, 164, 174, 224, 164, 184, 224, 165, 141, 224, 164, 164,
224, 165, 135]
```

Đó là 18 byte và là cách máy tính cuối cùng lưu dữ liệu này. Nếu chúng ta nhìn chúng dưới dạng giá trị vô hướng Unicode, vốn là kiểu `char` của Rust, các byte đó trông như sau:

```text
['न', 'म', 'स', '्', 'त', 'े']
```

Có sáu giá trị `char` ở đây, nhưng giá trị thứ tư và thứ sáu không phải chữ cái: chúng là các dấu phụ không có nghĩa khi đứng riêng. Cuối cùng, nếu chúng ta nhìn chúng dưới dạng cụm grapheme, chúng ta sẽ nhận được thứ mà một người gọi
là bốn chữ cái tạo nên từ tiếng Hindi:

```text
["न", "म", "स्", "ते"]
```

Rust cung cấp các cách khác nhau để diễn giải dữ liệu chuỗi thô mà máy tính lưu, để mỗi chương trình có thể chọn cách diễn giải nó cần, bất kể ngôn ngữ con người của dữ liệu là gì.

Một lý do cuối cùng khiến Rust không cho phép chúng ta đánh chỉ mục vào `String` để lấy một ký tự là các thao tác đánh chỉ mục được mong đợi luôn mất thời gian hằng số (O(1)). Nhưng không thể đảm bảo hiệu năng đó với `String`, vì
Rust sẽ phải duyệt qua nội dung từ đầu đến chỉ số để xác định có bao nhiêu ký tự hợp lệ.

### Cắt lát (Slice) String {#slicing-strings}

Đánh chỉ mục vào một chuỗi thường là ý tưởng tồi vì không rõ kiểu trả về của thao tác đánh chỉ mục chuỗi nên là gì: một giá trị byte, một ký tự, một cụm grapheme, hay một string slice. Do đó, nếu bạn thực sự cần dùng chỉ số để
tạo string slice, Rust yêu cầu bạn cụ thể hơn.

Thay vì đánh chỉ mục bằng `[]` với một số đơn, bạn có thể dùng `[]` với một range để tạo một string slice chứa các byte cụ thể:

```rust
let hello = "Здравствуйте";

let s = &hello[0..4];
```

Ở đây, `s` sẽ là một `&str` chứa 4 byte đầu tiên của chuỗi. Trước đó, chúng ta đã đề cập rằng mỗi ký tự này chiếm 2 byte, nghĩa là `s` sẽ là `Зд`.

Nếu chúng ta cố cắt lát chỉ một phần các byte của một ký tự bằng thứ gì đó như `&hello[0..1]`, Rust sẽ panic lúc chạy theo cùng cách như khi truy cập một chỉ số không hợp lệ trong vector:

```console
{{#include ../listings/ch08-common-collections/output-only-01-not-char-boundary/output.txt}}
```

Bạn nên thận trọng khi tạo string slice bằng range, vì làm vậy có thể làm crash chương trình của bạn.

<!-- Old headings. Do not remove or links may break. -->

<a id="methods-for-iterating-over-strings"></a>

### Duyệt qua String {#iterating-over-strings}

Cách tốt nhất để thao tác trên các phần của chuỗi là tường minh về việc bạn muốn ký tự hay byte. Với các giá trị vô hướng Unicode riêng lẻ, hãy dùng phương thức `chars`. Gọi `chars` trên “Зд” tách ra và trả về hai giá trị kiểu `char`,
và bạn có thể lặp qua kết quả để truy cập từng phần tử:

```rust
for c in "Зд".chars() {
    println!("{c}");
}
```

Mã này sẽ in ra như sau:

```text
З
д
```

Ngoài ra, phương thức `bytes` trả về từng byte thô, có thể phù hợp với miền của bạn:

```rust
for b in "Зд".bytes() {
    println!("{b}");
}
```

Mã này sẽ in ra 4 byte tạo nên chuỗi này:

```text
208
151
208
180
```

Nhưng hãy nhớ rằng các giá trị vô hướng Unicode hợp lệ có thể gồm hơn 1 byte.

Lấy các cụm grapheme từ chuỗi, như với chữ Devanagari, là phức tạp, nên chức năng này không được thư viện chuẩn cung cấp. Có sẵn các crate trên [crates.io](https://crates.io/)<!-- ignore --> nếu đây là chức năng bạn cần.

<!-- Old headings. Do not remove or links may break. -->

<a id="strings-are-not-so-simple"></a>

### Xử lý sự phức tạp của chuỗi {#handling-the-complexities-of-strings}

Tóm lại, chuỗi rất phức tạp. Các ngôn ngữ lập trình khác nhau đưa ra những lựa chọn khác nhau về cách trình bày sự phức tạp này cho lập trình viên. Rust đã chọn làm cho việc xử lý đúng dữ liệu `String` là hành vi mặc định cho mọi
chương trình Rust, nghĩa là lập trình viên phải suy nghĩ nhiều hơn về việc xử lý dữ liệu UTF-8 ngay từ đầu. Sự đánh đổi này phơi bày nhiều sự phức tạp của chuỗi hơn so với thể hiện ở các ngôn ngữ lập trình khác, nhưng nó ngăn bạn khỏi
việc phải xử lý các lỗi liên quan đến ký tự không phải ASCII ở giai đoạn sau trong vòng đời phát triển.

Tin tốt là thư viện chuẩn cung cấp nhiều chức năng xây dựng trên các kiểu `String` và `&str` để giúp xử lý đúng các tình huống phức tạp này. Hãy nhớ xem tài liệu cho các phương thức hữu ích như `contains` để tìm kiếm trong một
chuỗi và `replace` để thay thế các phần của một chuỗi bằng một chuỗi khác.

Hãy chuyển sang thứ gì đó ít phức tạp hơn một chút: hash map!
