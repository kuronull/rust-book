<!-- Old headings. Do not remove or links may break. -->

<a id="the-match-control-flow-operator"></a>

## Cấu trúc luồng điều khiển `match` {#the-match-control-flow-construct}

Rust có một cấu trúc luồng điều khiển cực kỳ mạnh mẽ gọi là `match` cho phép bạn so sánh một giá trị với một loạt pattern rồi thực thi mã dựa trên pattern nào khớp. Pattern có thể được tạo
thành từ các giá trị literal, tên biến, ký tự đại diện (wildcard), và nhiều thứ khác; [Chương 19][ch19-00-patterns]<!-- ignore --> đề cập tất cả các loại pattern khác nhau và chúng làm
gì. Sức mạnh của `match` đến từ khả năng biểu đạt của các pattern và việc trình biên dịch xác nhận rằng tất cả các trường hợp khả dĩ đều được xử lý.

Hãy hình dung một biểu thức `match` giống như một máy phân loại đồng xu: những đồng xu trượt xuống một đường ray có các lỗ kích thước khác nhau dọc theo nó, và mỗi đồng xu rơi qua lỗ đầu
tiên mà nó gặp và vừa với nó. Tương tự, các giá trị đi qua từng pattern trong một `match`, và tại pattern đầu tiên mà giá trị “vừa”, giá trị rơi vào khối mã liên kết để được dùng trong quá
trình thực thi.

Nói đến đồng xu, hãy dùng chúng làm ví dụ cho `match`! Chúng ta có thể viết một hàm nhận một đồng xu Mỹ chưa biết và, theo cách tương tự như máy đếm, xác định đó là đồng xu nào và trả về giá trị
của nó tính bằng cent, như trong Listing 6-3.

<Listing number="6-3" caption="Một enum và một biểu thức `match` có các variant của enum làm pattern">

```rust
{{#rustdoc_include ../listings/ch06-enums-and-pattern-matching/listing-06-03/src/main.rs:here}}
```

</Listing>

Hãy phân tích `match` trong hàm `value_in_cents`. Đầu tiên, chúng ta liệt kê từ khóa `match` theo sau là một biểu thức, trong trường hợp này là giá trị `coin`. Điều này có vẻ rất giống một biểu thức
điều kiện dùng với `if`, nhưng có một khác biệt lớn: với `if`, điều kiện cần được tính ra một giá trị Boolean, còn ở đây nó có thể là bất kỳ kiểu nào. Kiểu của `coin` trong ví dụ này là enum `Coin` mà
chúng ta đã định nghĩa ở dòng đầu tiên.

Tiếp theo là các nhánh của `match`. Một nhánh có hai phần: một pattern và một đoạn mã. Nhánh đầu tiên ở đây có pattern là giá trị `Coin::Penny` rồi đến toán tử `=>` ngăn cách pattern và đoạn mã sẽ
chạy. Đoạn mã trong trường hợp này chỉ là giá trị `1`. Mỗi nhánh được ngăn cách với nhánh tiếp theo bằng dấu phẩy.

Khi biểu thức `match` thực thi, nó so sánh giá trị kết quả với pattern của từng nhánh, theo thứ tự. Nếu một pattern khớp với giá trị, đoạn mã gắn với pattern đó được thực thi. Nếu pattern đó không khớp với
giá trị, việc thực thi tiếp tục sang nhánh tiếp theo, giống như trong máy phân loại đồng xu. Chúng ta có thể có bao nhiêu nhánh tùy ý: trong Listing 6-3, `match` của chúng ta có bốn nhánh.

Đoạn mã gắn với mỗi nhánh là một biểu thức, và giá trị kết quả của biểu thức trong nhánh khớp là giá trị được trả về cho toàn bộ biểu thức `match`.

Chúng ta thường không dùng dấu ngoặc nhọn nếu mã của nhánh match ngắn, như trong Listing 6-3 nơi mỗi nhánh chỉ trả về một giá trị. Nếu bạn muốn chạy nhiều dòng mã trong một nhánh match, bạn phải dùng dấu
ngoặc nhọn, và khi đó dấu phẩy theo sau nhánh là tùy chọn. Ví dụ, đoạn mã sau in “Lucky penny!” mỗi khi phương thức được gọi với `Coin::Penny`, nhưng nó vẫn trả về giá trị cuối cùng của khối, `1`:

```rust
{{#rustdoc_include ../listings/ch06-enums-and-pattern-matching/no-listing-08-match-arm-multiple-lines/src/main.rs:here}}
```

### Pattern gắn kết với giá trị {#patterns-that-bind-to-values}

Một tính năng hữu ích khác của các nhánh match là chúng có thể gắn kết (bind) với các phần của giá trị khớp pattern. Đây là cách chúng ta có thể trích xuất giá trị ra khỏi các variant enum.

Ví dụ, hãy đổi một trong các variant enum của chúng ta để chứa dữ liệu bên trong. Từ năm 1999 đến 2008, Hoa Kỳ đúc đồng quarter với thiết kế khác nhau cho mỗi trong 50 tiểu bang ở một mặt. Không đồng xu
nào khác có thiết kế tiểu bang, nên chỉ quarter có giá trị bổ sung này. Chúng ta có thể thêm thông tin này vào `enum` của mình bằng cách đổi variant `Quarter` để bao gồm một giá trị `UsState` được lưu bên
trong, như chúng ta đã làm trong Listing 6-4.

<Listing number="6-4" caption="Một enum `Coin` trong đó variant `Quarter` cũng chứa một giá trị `UsState`">

```rust
{{#rustdoc_include ../listings/ch06-enums-and-pattern-matching/listing-06-04/src/main.rs:here}}
```

</Listing>

Hãy tưởng tượng một người bạn đang cố sưu tập đủ 50 đồng quarter tiểu bang. Trong khi chúng ta phân loại tiền lẻ theo loại đồng xu, chúng ta cũng sẽ xướng tên tiểu bang gắn với mỗi đồng quarter để nếu đó là
đồng mà bạn của chúng ta chưa có, họ có thể thêm nó vào bộ sưu tập.

Trong biểu thức match cho mã này, chúng ta thêm một biến tên `state` vào pattern khớp với các giá trị của variant `Coin::Quarter`. Khi một `Coin::Quarter` khớp, biến `state` sẽ gắn với giá trị tiểu bang của đồng
quarter đó. Sau đó, chúng ta có thể dùng `state` trong mã của nhánh đó, như sau:

```rust
{{#rustdoc_include ../listings/ch06-enums-and-pattern-matching/no-listing-09-variable-in-pattern/src/main.rs:here}}
```

Nếu chúng ta gọi `value_in_cents(Coin::Quarter(UsState::Alaska))`, `coin` sẽ là `Coin::Quarter(UsState::Alaska)`. Khi so sánh giá trị đó với từng nhánh match, không nhánh nào khớp cho đến khi chúng ta đến
`Coin::Quarter(state)`. Tại thời điểm đó, binding cho `state` sẽ là giá trị `UsState::Alaska`. Sau đó, chúng ta có thể dùng binding đó trong biểu thức `println!`, nhờ vậy lấy được giá trị tiểu bang bên trong ra
khỏi variant `Quarter` của enum `Coin`.

<!-- Old headings. Do not remove or links may break. -->

<a id="matching-with-optiont"></a>

### Pattern `match` với `Option<T>` {#the-option-match-pattern}


Ở mục trước, chúng ta muốn lấy giá trị `T` bên trong ra khỏi trường hợp `Some` khi dùng `Option<T>`; chúng ta cũng có thể xử lý `Option<T>` bằng `match`, như chúng ta đã làm với enum `Coin`! Thay vì so sánh
đồng xu, chúng ta sẽ so sánh các variant của `Option<T>`, nhưng cách biểu thức `match` hoạt động vẫn như cũ.

Giả sử chúng ta muốn viết một hàm nhận một `Option<i32>` và, nếu có một giá trị bên trong, cộng 1 vào giá trị đó. Nếu không có giá trị bên trong, hàm nên trả về giá trị `None` và không cố thực hiện bất kỳ phép
toán nào.

Hàm này rất dễ viết, nhờ có `match`, và sẽ trông như Listing 6-5.

<Listing number="6-5" caption="Một hàm dùng biểu thức `match` trên một `Option<i32>`">

```rust
{{#rustdoc_include ../listings/ch06-enums-and-pattern-matching/listing-06-05/src/main.rs:here}}
```

</Listing>

Hãy xem xét kỹ hơn lần thực thi đầu tiên của `plus_one`. Khi chúng ta gọi `plus_one(five)`, biến `x` trong thân `plus_one` sẽ có giá trị `Some(5)`. Sau đó chúng ta so sánh nó với từng nhánh match:

```rust,ignore
{{#rustdoc_include ../listings/ch06-enums-and-pattern-matching/listing-06-05/src/main.rs:first_arm}}
```

Giá trị `Some(5)` không khớp với pattern `None`, nên chúng ta tiếp tục sang nhánh tiếp theo:

```rust,ignore
{{#rustdoc_include ../listings/ch06-enums-and-pattern-matching/listing-06-05/src/main.rs:second_arm}}
```

`Some(5)` có khớp với `Some(i)` không? Có! Chúng ta có cùng variant. `i` gắn với giá trị chứa trong `Some`, nên `i` nhận giá trị `5`. Sau đó mã trong nhánh match được thực thi, nên chúng ta cộng 1 vào giá trị
của `i` và tạo một giá trị `Some` mới với tổng `6` bên trong.

Bây giờ hãy xét lần gọi `plus_one` thứ hai trong Listing 6-5, trong đó `x` là `None`. Chúng ta đi vào `match` và so sánh với nhánh đầu tiên:

```rust,ignore
{{#rustdoc_include ../listings/ch06-enums-and-pattern-matching/listing-06-05/src/main.rs:first_arm}}
```

Nó khớp! Không có giá trị nào để cộng, nên chương trình dừng lại và trả về giá trị `None` ở bên phải `=>`. Vì nhánh đầu tiên khớp, không nhánh nào khác được so sánh.

Kết hợp `match` và enum hữu ích trong nhiều tình huống. Bạn sẽ thấy mẫu này rất nhiều trong mã Rust: `match` với một enum, gắn một biến với dữ liệu bên trong, rồi thực thi mã dựa trên nó. Lúc đầu hơi khó, nhưng
một khi đã quen, bạn sẽ ước gì có nó ở mọi ngôn ngữ. Nó luôn là món được người dùng yêu thích.

### Match phải đầy đủ {#matches-are-exhaustive}

Có một khía cạnh khác của `match` mà chúng ta cần thảo luận: pattern của các nhánh phải bao phủ mọi khả năng. Hãy xét phiên bản này của hàm `plus_one`, có một lỗi và sẽ không biên dịch được:

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch06-enums-and-pattern-matching/no-listing-10-non-exhaustive-match/src/main.rs:here}}
```

Chúng ta đã không xử lý trường hợp `None`, nên đoạn mã này sẽ gây ra lỗi. May mắn là đây là loại lỗi mà Rust biết cách bắt. Nếu cố biên dịch đoạn mã này, chúng ta sẽ nhận lỗi sau:

```console
{{#include ../listings/ch06-enums-and-pattern-matching/no-listing-10-non-exhaustive-match/output.txt}}
```

Rust biết rằng chúng ta chưa bao phủ mọi trường hợp khả dĩ và thậm chí biết pattern nào chúng ta đã quên! Match trong Rust là _đầy đủ (exhaustive)_: chúng ta phải vét cạn mọi khả năng cuối cùng thì mã mới hợp
lệ. Đặc biệt trong trường hợp `Option<T>`, khi Rust ngăn chúng ta quên xử lý tường minh trường hợp `None`, nó bảo vệ chúng ta khỏi việc giả định rằng chúng ta có một giá trị trong khi có thể là null, nhờ vậy làm
cho sai lầm tỷ đô đã thảo luận trước đó trở nên bất khả thi.

### Pattern bắt tất cả và placeholder `_` {#catch-all-patterns-and-the-_-placeholder}

Dùng enum, chúng ta cũng có thể thực hiện các hành động đặc biệt cho một vài giá trị cụ thể, nhưng với mọi giá trị khác thì thực hiện một hành động mặc định. Hãy tưởng tượng chúng ta đang cài đặt một trò chơi
trong đó, nếu bạn tung được 3 trên xúc xắc, người chơi của bạn không di chuyển mà thay vào đó nhận được một chiếc mũ mới lộng lẫy. Nếu bạn tung được 7, người chơi của bạn mất một chiếc mũ lộng lẫy. Với mọi giá
trị khác, người chơi di chuyển số ô đó trên bàn cờ. Đây là một `match` cài đặt logic đó, với kết quả tung xúc xắc được viết cứng thay vì là giá trị ngẫu nhiên, và toàn bộ logic khác được biểu diễn bằng các hàm
không có thân vì cài đặt chúng nằm ngoài phạm vi của ví dụ này:

```rust
{{#rustdoc_include ../listings/ch06-enums-and-pattern-matching/no-listing-15-binding-catchall/src/main.rs:here}}
```

Với hai nhánh đầu tiên, các pattern là các giá trị literal `3` và `7`. Với nhánh cuối cùng bao phủ mọi giá trị khả dĩ khác, pattern là biến mà chúng ta chọn đặt tên là `other`. Mã chạy cho nhánh `other` dùng biến
bằng cách truyền nó cho hàm `move_player`.

Mã này biên dịch được, dù chúng ta chưa liệt kê tất cả các giá trị mà một `u8` có thể có, vì pattern cuối cùng sẽ khớp với mọi giá trị không được liệt kê cụ thể. Pattern bắt tất cả này đáp ứng yêu cầu rằng
`match` phải đầy đủ. Lưu ý rằng chúng ta phải đặt nhánh bắt tất cả ở cuối vì các pattern được đánh giá theo thứ tự. Nếu chúng ta đặt nhánh bắt tất cả sớm hơn, các nhánh khác sẽ không bao giờ chạy, nên Rust sẽ
cảnh báo chúng ta nếu thêm nhánh sau một nhánh bắt tất cả!

Rust cũng có một pattern chúng ta có thể dùng khi muốn bắt tất cả nhưng không muốn _dùng_ giá trị trong pattern bắt tất cả: `_` là một pattern đặc biệt khớp với bất kỳ giá trị nào và không gắn với giá trị
đó. Điều này cho Rust biết chúng ta sẽ không dùng giá trị, nên Rust sẽ không cảnh báo về biến không dùng.

Hãy đổi luật chơi: Bây giờ, nếu bạn tung bất kỳ giá trị nào khác 3 hoặc 7, bạn phải tung lại. Chúng ta không còn cần dùng giá trị bắt tất cả nữa, nên có thể đổi mã để dùng `_` thay vì biến tên `other`:

```rust
{{#rustdoc_include ../listings/ch06-enums-and-pattern-matching/no-listing-16-underscore-catchall/src/main.rs:here}}
```

Ví dụ này cũng đáp ứng yêu cầu về tính đầy đủ vì chúng ta đang bỏ qua tường minh tất cả các giá trị khác ở nhánh cuối; chúng ta không quên gì cả.

Cuối cùng, chúng ta sẽ đổi luật chơi thêm một lần nữa để không có gì khác xảy ra trong lượt của bạn nếu bạn tung bất kỳ giá trị nào khác 3 hoặc 7. Chúng ta có thể biểu diễn điều đó bằng cách dùng giá trị unit
(kiểu tuple rỗng mà chúng ta đã đề cập ở mục [“Kiểu Tuple”][tuples]<!-- ignore -->) làm đoạn mã đi cùng với nhánh `_`:

```rust
{{#rustdoc_include ../listings/ch06-enums-and-pattern-matching/no-listing-17-underscore-unit/src/main.rs:here}}
```

Ở đây, chúng ta nói tường minh với Rust rằng chúng ta sẽ không dùng bất kỳ giá trị nào khác không khớp với pattern ở các nhánh trước, và chúng ta không muốn chạy bất kỳ mã nào trong trường hợp này.

Còn nhiều điều về pattern và khớp mẫu mà chúng ta sẽ đề cập ở [Chương 19][ch19-00-patterns]<!-- ignore -->. Hiện giờ, chúng ta sẽ chuyển sang cú pháp `if let`, có thể hữu ích trong những tình huống mà biểu
thức `match` hơi dài dòng.

[tuples]: ch03-02-data-types.html#the-tuple-type
[ch19-00-patterns]: ch19-00-patterns.html
