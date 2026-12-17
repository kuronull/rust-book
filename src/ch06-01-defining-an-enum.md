## Định nghĩa một enum {#defining-an-enum}

Nếu struct cho bạn cách nhóm các trường và dữ liệu liên quan lại với nhau, như một `Rectangle` với `width` và `height` của nó, thì enum cho bạn cách nói rằng một giá trị là một
trong một tập các giá trị khả dĩ. Ví dụ, chúng ta có thể muốn nói rằng `Rectangle` là một trong một tập các hình khả dĩ bao gồm cả `Circle` và `Triangle`. Để làm vậy, Rust cho
phép chúng ta mã hóa các khả năng này dưới dạng một enum.

Hãy xem một tình huống chúng ta có thể muốn biểu diễn bằng mã và xem vì sao enum hữu ích và phù hợp hơn struct trong trường hợp này. Giả sử chúng ta cần làm việc với địa chỉ IP.
Hiện nay, hai chuẩn chính được dùng cho địa chỉ IP: phiên bản bốn và phiên bản sáu. Vì đây là những khả năng duy nhất cho một địa chỉ IP mà chương trình của chúng ta sẽ gặp,
chúng ta có thể _liệt kê (enumerate)_ tất cả các variant khả dĩ, đó là nguồn gốc cái tên enumeration.

Bất kỳ địa chỉ IP nào cũng có thể là địa chỉ phiên bản bốn hoặc phiên bản sáu, nhưng không phải cả hai cùng lúc. Đặc tính đó của địa chỉ IP làm cho cấu trúc dữ liệu enum phù hợp
vì một giá trị enum chỉ có thể là một trong các variant của nó. Cả địa chỉ phiên bản bốn và phiên bản sáu về cơ bản vẫn là địa chỉ IP, nên chúng nên được coi là cùng một kiểu khi
mã xử lý các tình huống áp dụng cho bất kỳ loại địa chỉ IP nào.

Chúng ta có thể biểu diễn khái niệm này trong mã bằng cách định nghĩa một enumeration `IpAddrKind` và liệt kê các loại có thể có của địa chỉ IP, `V4` và `V6`. Đây là các variant
của enum:

```rust
{{#rustdoc_include ../listings/ch06-enums-and-pattern-matching/no-listing-01-defining-enums/src/main.rs:def}}
```

`IpAddrKind` giờ là một kiểu dữ liệu tùy chỉnh mà chúng ta có thể dùng ở nơi khác trong mã.

### Giá trị enum {#enum-values}

Chúng ta có thể tạo các instance của từng variant trong hai variant của `IpAddrKind` như sau:

```rust
{{#rustdoc_include ../listings/ch06-enums-and-pattern-matching/no-listing-01-defining-enums/src/main.rs:instance}}
```

Lưu ý rằng các variant của enum nằm trong không gian tên của định danh của nó, và chúng ta dùng hai dấu hai chấm để ngăn cách chúng. Điều này hữu ích vì giờ cả hai giá trị
`IpAddrKind::V4` và `IpAddrKind::V6` đều có cùng kiểu: `IpAddrKind`. Sau đó, chẳng hạn, chúng ta có thể định nghĩa một hàm nhận bất kỳ `IpAddrKind` nào:

```rust
{{#rustdoc_include ../listings/ch06-enums-and-pattern-matching/no-listing-01-defining-enums/src/main.rs:fn}}
```

Và chúng ta có thể gọi hàm này với một trong hai variant:

```rust
{{#rustdoc_include ../listings/ch06-enums-and-pattern-matching/no-listing-01-defining-enums/src/main.rs:fn_call}}
```

Dùng enum còn có nhiều lợi thế hơn nữa. Nghĩ thêm về kiểu địa chỉ IP của chúng ta, hiện giờ chúng ta chưa có cách lưu _dữ liệu_ địa chỉ IP thực; chúng ta chỉ biết nó thuộc _loại_
nào. Vì bạn vừa học về struct ở Chương 5, bạn có thể muốn giải quyết vấn đề này bằng struct như trong Listing 6-1.

<Listing number="6-1" caption="Lưu dữ liệu và variant `IpAddrKind` của một địa chỉ IP dùng `struct`">

```rust
{{#rustdoc_include ../listings/ch06-enums-and-pattern-matching/listing-06-01/src/main.rs:here}}
```

</Listing>

Ở đây, chúng ta đã định nghĩa một struct `IpAddr` có hai trường: một trường `kind` có kiểu `IpAddrKind` (enum chúng ta đã định nghĩa trước đó) và một trường `address` kiểu `String`.
Chúng ta có hai instance của struct này. Cái đầu tiên là `home`, và nó có giá trị `IpAddrKind::V4` làm `kind` với dữ liệu địa chỉ liên kết là `127.0.0.1`. Instance thứ hai là
`loopback`. Nó có variant còn lại của `IpAddrKind` làm giá trị `kind`, `V6`, và có địa chỉ `::1` liên kết với nó. Chúng ta đã dùng một struct để gộp các giá trị `kind` và `address`
lại với nhau, nên giờ variant được gắn với giá trị.

Tuy nhiên, biểu diễn cùng khái niệm chỉ bằng một enum thì ngắn gọn hơn: thay vì một enum bên trong một struct, chúng ta có thể đặt dữ liệu trực tiếp vào từng variant của enum. Định
nghĩa mới này của enum `IpAddr` nói rằng cả hai variant `V4` và `V6` sẽ có các giá trị `String` liên kết:

```rust
{{#rustdoc_include ../listings/ch06-enums-and-pattern-matching/no-listing-02-enum-with-data/src/main.rs:here}}
```

Chúng ta gắn dữ liệu trực tiếp vào từng variant của enum, nên không cần struct thêm. Ở đây, cũng dễ thấy hơn một chi tiết khác về cách enum hoạt động: tên của mỗi variant enum mà
chúng ta định nghĩa cũng trở thành một hàm xây dựng một instance của enum. Tức là, `IpAddr::V4()` là một lời gọi hàm nhận một đối số `String` và trả về một instance của kiểu
`IpAddr`. Chúng ta tự động có hàm khởi tạo này được định nghĩa như kết quả của việc định nghĩa enum.

Còn một lợi thế khác của việc dùng enum thay vì struct: mỗi variant có thể có các kiểu và lượng dữ liệu liên kết khác nhau. Địa chỉ IP phiên bản bốn sẽ luôn có bốn thành phần số có
giá trị từ 0 đến 255. Nếu chúng ta muốn lưu địa chỉ `V4` dưới dạng bốn giá trị `u8` nhưng vẫn biểu diễn địa chỉ `V6` dưới dạng một giá trị `String`, chúng ta sẽ không thể làm với
struct. Enum xử lý trường hợp này dễ dàng:

```rust
{{#rustdoc_include ../listings/ch06-enums-and-pattern-matching/no-listing-03-variants-with-different-data/src/main.rs:here}}
```

Chúng ta đã trình bày nhiều cách khác nhau để định nghĩa cấu trúc dữ liệu lưu địa chỉ IP phiên bản bốn và phiên bản sáu. Tuy nhiên, hóa ra việc muốn lưu địa chỉ IP và mã hóa loại của
chúng phổ biến đến mức [thư viện chuẩn có một định nghĩa chúng ta có thể dùng!][IpAddr]<!-- ignore --> Hãy xem thư viện chuẩn định nghĩa `IpAddr` như thế nào. Nó có chính xác enum và
các variant mà chúng ta đã định nghĩa và dùng, nhưng nó nhúng dữ liệu địa chỉ vào bên trong các variant dưới dạng hai struct khác nhau, được định nghĩa khác nhau cho mỗi variant:

```rust
struct Ipv4Addr {
    // --snip--
}

struct Ipv6Addr {
    // --snip--
}

enum IpAddr {
    V4(Ipv4Addr),
    V6(Ipv6Addr),
}
```

Đoạn mã này minh họa rằng bạn có thể đặt bất kỳ loại dữ liệu nào bên trong một variant enum: chẳng hạn chuỗi, kiểu số, hoặc struct. Bạn thậm chí có thể bao gồm một enum khác! Ngoài ra, các
kiểu trong thư viện chuẩn thường không phức tạp hơn nhiều so với những gì bạn có thể tự nghĩ ra.

Lưu ý rằng dù thư viện chuẩn có chứa định nghĩa cho `IpAddr`, chúng ta vẫn có thể tạo và dùng định nghĩa của riêng mình mà không xung đột vì chúng ta chưa đưa định nghĩa của thư viện chuẩn
vào phạm vi của mình. Chúng ta sẽ nói thêm về việc đưa kiểu vào phạm vi ở Chương 7.

Hãy xem một ví dụ khác về enum trong Listing 6-2: enum này có nhiều loại kiểu khác nhau được nhúng trong các variant của nó.

<Listing number="6-2" caption="Một enum `Message` mà mỗi variant lưu số lượng và kiểu giá trị khác nhau">

```rust
{{#rustdoc_include ../listings/ch06-enums-and-pattern-matching/listing-06-02/src/main.rs:here}}
```

</Listing>

Enum này có bốn variant với các kiểu khác nhau:

- `Quit`: Hoàn toàn không có dữ liệu liên kết
- `Move`: Có các trường được đặt tên, như struct
- `Write`: Chứa một `String` đơn
- `ChangeColor`: Chứa ba giá trị `i32`

Định nghĩa một enum với các variant như trong Listing 6-2 tương tự việc định nghĩa các loại struct khác nhau, ngoại trừ enum không dùng từ khóa `struct` và tất cả các variant được nhóm
lại với nhau dưới kiểu `Message`. Các struct sau có thể chứa cùng dữ liệu mà các variant enum trước đó chứa:

```rust
{{#rustdoc_include ../listings/ch06-enums-and-pattern-matching/no-listing-04-structs-similar-to-message-enum/src/main.rs:here}}
```

Nhưng nếu chúng ta dùng các struct khác nhau, mỗi struct có kiểu riêng, chúng ta sẽ không thể dễ dàng định nghĩa một hàm nhận bất kỳ loại thông điệp nào trong số này như chúng ta có thể với
enum `Message` được định nghĩa trong Listing 6-2, vốn là một kiểu đơn.

Có thêm một điểm tương đồng giữa enum và struct: giống như chúng ta có thể định nghĩa phương thức trên struct bằng `impl`, chúng ta cũng có thể định nghĩa phương thức trên enum. Đây là một
phương thức tên `call` mà chúng ta có thể định nghĩa trên enum `Message`:

```rust
{{#rustdoc_include ../listings/ch06-enums-and-pattern-matching/no-listing-05-methods-on-enums/src/main.rs:here}}
```

Thân phương thức sẽ dùng `self` để lấy giá trị mà chúng ta đã gọi phương thức trên đó. Trong ví dụ này, chúng ta đã tạo một biến `m` có giá trị `Message::Write(String::from("hello"))`, và đó
là thứ `self` sẽ là trong thân phương thức `call` khi `m.call()` chạy.

Hãy xem một enum khác trong thư viện chuẩn rất phổ biến và hữu ích: `Option`.

<!-- Old headings. Do not remove or links may break. -->

<a id="the-option-enum-and-its-advantages-over-null-values"></a>

### Enum `Option` {#the-option-enum}

Mục này khám phá một nghiên cứu điển hình về `Option`, là một enum khác được thư viện chuẩn định nghĩa. Kiểu `Option` mã hóa kịch bản rất phổ biến trong đó một giá trị có thể là một thứ gì
đó, hoặc có thể không có gì.

Ví dụ, nếu bạn yêu cầu phần tử đầu tiên trong một danh sách không rỗng, bạn sẽ nhận được một giá trị. Nếu bạn yêu cầu phần tử đầu tiên trong một danh sách rỗng, bạn sẽ không nhận được gì.
Biểu diễn khái niệm này theo hệ thống kiểu nghĩa là trình biên dịch có thể kiểm tra xem bạn đã xử lý tất cả các trường hợp bạn nên xử lý hay chưa; chức năng này có thể ngăn các lỗi cực kỳ
phổ biến ở các ngôn ngữ lập trình khác.

Thiết kế ngôn ngữ lập trình thường được nghĩ theo những tính năng mà bạn bao gồm, nhưng những tính năng bạn loại trừ cũng quan trọng. Rust không có tính năng null mà nhiều ngôn ngữ khác có.
_Null_ là một giá trị có nghĩa là không có giá trị ở đó. Trong các ngôn ngữ có null, biến luôn có thể ở một trong hai trạng thái: null hoặc không null.

Trong bài thuyết trình năm 2009 “Null References: The Billion Dollar Mistake”, Tony Hoare, người phát minh ra null, đã nói như sau:

> Tôi gọi nó là sai lầm tỷ đô của mình. Vào thời điểm đó, tôi đang thiết kế hệ thống kiểu toàn diện đầu tiên cho các tham chiếu trong một ngôn ngữ hướng đối tượng. Mục tiêu của tôi là đảm bảo
> rằng mọi việc sử dụng tham chiếu đều hoàn toàn an toàn, với việc kiểm tra do trình biên dịch tự động thực hiện. Nhưng tôi đã không cưỡng lại được cám dỗ đưa vào một tham chiếu null, đơn giản
> vì nó quá dễ cài đặt. Điều này đã dẫn đến vô số lỗi, lỗ hổng bảo mật và sự cố hệ thống, có lẽ đã gây ra thiệt hại và đau đớn trị giá một tỷ đô la trong bốn mươi năm qua.

Vấn đề với giá trị null là nếu bạn cố dùng một giá trị null như một giá trị không null, bạn sẽ nhận một lỗi nào đó. Vì đặc tính null hoặc không null này có mặt khắp nơi, rất dễ mắc loại lỗi
này.

Tuy nhiên, khái niệm mà null cố biểu đạt vẫn hữu ích: null là một giá trị hiện không hợp lệ hoặc vắng mặt vì lý do nào đó.

Vấn đề thực sự không nằm ở khái niệm mà ở cách cài đặt cụ thể. Vì vậy, Rust không có null, nhưng có một enum có thể mã hóa khái niệm một giá trị có mặt hoặc vắng mặt. Enum này là
`Option<T>`, và nó được [định nghĩa trong thư viện chuẩn][option]<!-- ignore --> như sau:

```rust
enum Option<T> {
    None,
    Some(T),
}
```

Enum `Option<T>` hữu ích đến mức nó thậm chí được đưa vào prelude; bạn không cần đưa nó vào phạm vi một cách tường minh. Các variant của nó cũng được đưa vào prelude: bạn có thể dùng `Some`
và `None` trực tiếp mà không cần tiền tố `Option::`. Enum `Option<T>` vẫn chỉ là một enum thông thường, và `Some(T)` và `None` vẫn là các variant của kiểu `Option<T>`.

Cú pháp `<T>` là một tính năng của Rust mà chúng ta chưa nói đến. Nó là một tham số kiểu generic, và chúng ta sẽ đề cập generic chi tiết hơn ở Chương 10. Hiện giờ, tất cả những gì bạn cần biết
là `<T>` nghĩa là variant `Some` của enum `Option` có thể chứa một mẩu dữ liệu thuộc bất kỳ kiểu nào, và mỗi kiểu cụ thể được dùng thay cho `T` làm cho kiểu `Option<T>` tổng thể trở thành
một kiểu khác. Đây là một số ví dụ về dùng giá trị `Option` để chứa kiểu số và kiểu char:

```rust
{{#rustdoc_include ../listings/ch06-enums-and-pattern-matching/no-listing-06-option-examples/src/main.rs:here}}
```

Kiểu của `some_number` là `Option<i32>`. Kiểu của `some_char` là `Option<char>`, là một kiểu khác. Rust có thể suy ra các kiểu này vì chúng ta đã chỉ định một giá trị bên trong variant
`Some`. Với `absent_number`, Rust yêu cầu chúng ta chú thích kiểu `Option` tổng thể: trình biên dịch không thể suy ra kiểu mà variant `Some` tương ứng sẽ chứa chỉ bằng cách nhìn vào một giá
trị `None`. Ở đây, chúng ta cho Rust biết rằng chúng ta muốn `absent_number` có kiểu `Option<i32>`.

Khi chúng ta có một giá trị `Some`, chúng ta biết một giá trị đang có mặt, và giá trị đó được chứa trong `Some`. Khi chúng ta có một giá trị `None`, theo một nghĩa nào đó nó có nghĩa giống
null: chúng ta không có giá trị hợp lệ. Vậy, tại sao có `Option<T>` lại tốt hơn có null?

Nói ngắn gọn, vì `Option<T>` và `T` (trong đó `T` có thể là bất kỳ kiểu nào) là các kiểu khác nhau, trình biên dịch sẽ không cho chúng ta dùng một giá trị `Option<T>` như thể nó chắc chắn là
một giá trị hợp lệ. Ví dụ, đoạn mã này sẽ không biên dịch được, vì nó đang cố cộng một `i8` với một `Option<i8>`:

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch06-enums-and-pattern-matching/no-listing-07-cant-use-option-directly/src/main.rs:here}}
```

Nếu chạy mã này, chúng ta nhận một thông báo lỗi như sau:

```console
{{#include ../listings/ch06-enums-and-pattern-matching/no-listing-07-cant-use-option-directly/output.txt}}
```

Dữ dội! Thực chất, thông báo lỗi này có nghĩa là Rust không hiểu cách cộng một `i8` với một `Option<i8>`, vì chúng là các kiểu khác nhau. Khi chúng ta có một giá trị của kiểu như `i8` trong
Rust, trình biên dịch sẽ đảm bảo rằng chúng ta luôn có một giá trị hợp lệ. Chúng ta có thể tiến hành một cách tự tin mà không cần kiểm tra null trước khi dùng giá trị đó. Chỉ khi chúng ta có
một `Option<i8>` (hoặc bất kỳ kiểu giá trị nào chúng ta đang làm việc) thì chúng ta mới phải lo lắng về khả năng không có giá trị, và trình biên dịch sẽ đảm bảo chúng ta xử lý trường hợp đó
trước khi dùng giá trị.

Nói cách khác, bạn phải chuyển một `Option<T>` thành một `T` trước khi có thể thực hiện các phép toán của `T` với nó. Nhìn chung, điều này giúp bắt một trong những vấn đề phổ biến nhất của
null: giả định rằng một thứ không phải null trong khi thực ra nó là null.

Loại bỏ rủi ro giả định sai một giá trị không null giúp bạn tự tin hơn vào mã của mình. Để có một giá trị có thể là null, bạn phải chủ động chọn tham gia bằng cách đặt kiểu của giá trị đó là
`Option<T>`. Sau đó, khi dùng giá trị đó, bạn bắt buộc phải xử lý tường minh trường hợp giá trị là null. Ở mọi nơi mà một giá trị có kiểu không phải `Option<T>`, bạn _có thể_ yên tâm giả định
rằng giá trị đó không null. Đây là một quyết định thiết kế có chủ ý của Rust nhằm hạn chế sự phổ biến của null và tăng độ an toàn của mã Rust.

Vậy làm thế nào để lấy giá trị `T` ra khỏi một variant `Some` khi bạn có một giá trị kiểu `Option<T>` để có thể dùng giá trị đó? Enum `Option<T>` có rất nhiều phương thức hữu ích trong nhiều
tình huống khác nhau; bạn có thể xem chúng trong [tài liệu của nó][docs]<!-- ignore -->. Làm quen với các phương thức trên `Option<T>` sẽ cực kỳ hữu ích trong hành trình Rust của bạn.

Nhìn chung, để dùng một giá trị `Option<T>`, bạn muốn có mã xử lý từng variant. Bạn muốn có một đoạn mã chỉ chạy khi bạn có giá trị `Some(T)`, và đoạn mã này được phép dùng `T` bên trong.
Bạn muốn một đoạn mã khác chỉ chạy nếu bạn có giá trị `None`, và đoạn mã đó không có sẵn giá trị `T`. Biểu thức `match` là một cấu trúc luồng điều khiển làm đúng điều này khi dùng với
enum: nó sẽ chạy các đoạn mã khác nhau tùy theo variant nào của enum mà nó có, và đoạn mã đó có thể dùng dữ liệu bên trong giá trị khớp.

[IpAddr]: ../std/net/enum.IpAddr.html
[option]: ../std/option/enum.Option.html
[docs]: ../std/option/enum.Option.html
