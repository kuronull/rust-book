## Kiểm tra tính hợp lệ của tham chiếu với Lifetime {#validating-references-with-lifetimes}

Lifetime là một loại generic khác mà chúng ta đã dùng. Thay vì đảm bảo một kiểu có hành vi chúng ta muốn, lifetime đảm bảo rằng các tham chiếu hợp lệ chừng nào chúng ta cần chúng như vậy.

Một chi tiết chúng ta chưa thảo luận ở mục [“Tham chiếu và việc mượn (Borrowing)”][references-and-borrowing]<!-- ignore --> trong Chương 4 là mọi tham chiếu trong Rust đều có một lifetime, là phạm vi mà tham chiếu đó hợp lệ. Hầu hết thời gian, lifetime là ngầm định và được suy luận, giống như hầu hết thời gian, kiểu được suy luận. Chúng ta chỉ
bắt buộc chú thích kiểu khi có nhiều kiểu khả dĩ. Tương tự, chúng ta phải chú thích lifetime khi lifetime của các tham chiếu có thể liên hệ với nhau theo một vài cách khác nhau. Rust yêu cầu chúng ta chú thích các mối quan hệ bằng các tham số lifetime generic để đảm bảo các tham chiếu thực tế được dùng lúc chạy chắc chắn hợp lệ.

Việc chú thích lifetime thậm chí không phải là một khái niệm mà hầu hết các ngôn ngữ lập trình khác có, nên điều này sẽ cảm thấy xa lạ. Dù chúng ta sẽ không đề cập lifetime một cách đầy đủ trong chương này, chúng ta sẽ thảo luận các cách phổ biến bạn có thể gặp cú pháp lifetime để bạn có thể làm quen với khái niệm.

<!-- Old headings. Do not remove or links may break. -->

<a id="preventing-dangling-references-with-lifetimes"></a>

### Tham chiếu treo (Dangling Reference) {#dangling-references}

Mục đích chính của lifetime là ngăn chặn tham chiếu treo, mà nếu được phép tồn tại, sẽ khiến chương trình tham chiếu đến dữ liệu khác với dữ liệu nó định tham chiếu. Hãy xét chương trình trong Listing 10-16, có một phạm vi ngoài và một phạm vi trong.

<Listing number="10-16" caption="Một nỗ lực dùng một tham chiếu mà giá trị của nó đã đi ra khỏi phạm vi">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/listing-10-16/src/main.rs}}
```

</Listing>

> Lưu ý: Các ví dụ trong Listing 10-16, 10-17 và 10-23 khai báo biến mà không cho chúng giá trị ban đầu, nên tên biến tồn tại trong phạm vi ngoài. Thoạt nhìn, điều này có vẻ mâu thuẫn với việc Rust không có giá trị null. Tuy nhiên, nếu chúng ta cố dùng một biến trước khi cho nó giá trị, chúng ta sẽ nhận lỗi lúc biên dịch, điều cho
> thấy Rust thực sự không cho phép giá trị null.

Phạm vi ngoài khai báo một biến tên `r` không có giá trị ban đầu, và phạm vi trong khai báo một biến tên `x` với giá trị ban đầu là `5`. Bên trong phạm vi trong, chúng ta cố đặt giá trị của `r` là một tham chiếu đến `x`. Sau đó, phạm vi trong kết thúc, và chúng ta cố in giá trị trong `r`. Mã này sẽ không biên dịch được, vì giá trị mà `r` đang
tham chiếu đã đi ra khỏi phạm vi trước khi chúng ta cố dùng nó. Đây là thông báo lỗi:

```console
{{#include ../listings/ch10-generic-types-traits-and-lifetimes/listing-10-16/output.txt}}
```

Thông báo lỗi nói rằng biến `x` “does not live long enough” (không sống đủ lâu). Lý do là `x` sẽ ra khỏi phạm vi khi phạm vi trong kết thúc ở dòng 7. Nhưng `r` vẫn hợp lệ với phạm vi ngoài; vì phạm vi của nó lớn hơn, chúng ta nói rằng nó “sống lâu hơn”. Nếu Rust cho phép mã này hoạt động, `r` sẽ tham chiếu đến bộ nhớ đã bị giải phóng
khi `x` đi ra khỏi phạm vi, và mọi thứ chúng ta cố làm với `r` sẽ không hoạt động đúng. Vậy, Rust xác định mã này không hợp lệ bằng cách nào? Nó dùng một borrow checker.

### Borrow Checker {#the-borrow-checker}

Trình biên dịch Rust có một _borrow checker_ so sánh các phạm vi để xác định liệu tất cả các borrow có hợp lệ hay không. Listing 10-17 cho thấy cùng mã như Listing 10-16 nhưng với các chú thích cho thấy lifetime của các biến.

<Listing number="10-17" caption="Chú thích lifetime của `r` và `x`, lần lượt được đặt tên là `'a` và `'b`">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/listing-10-17/src/main.rs}}
```

</Listing>

Ở đây, chúng ta đã chú thích lifetime của `r` bằng `'a` và lifetime của `x` bằng `'b`. Như bạn thấy, khối `'b` bên trong nhỏ hơn nhiều so với khối lifetime `'a` bên ngoài. Tại thời điểm biên dịch, Rust so sánh kích thước của hai lifetime và thấy rằng `r` có lifetime `'a` nhưng nó tham chiếu đến bộ nhớ có lifetime `'b`. Chương trình bị từ chối vì `'b`
ngắn hơn `'a`: đối tượng của tham chiếu không sống lâu bằng tham chiếu.

Listing 10-18 sửa mã để nó không có tham chiếu treo và biên dịch không có lỗi nào.

<Listing number="10-18" caption="Một tham chiếu hợp lệ vì dữ liệu có lifetime dài hơn tham chiếu">

```rust
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/listing-10-18/src/main.rs}}
```

</Listing>

Ở đây, `x` có lifetime `'b`, trong trường hợp này lớn hơn `'a`. Điều này có nghĩa là `r` có thể tham chiếu `x` vì Rust biết rằng tham chiếu trong `r` sẽ luôn hợp lệ chừng nào `x` còn hợp lệ.

Giờ bạn đã biết lifetime của tham chiếu nằm ở đâu và cách Rust phân tích lifetime để đảm bảo tham chiếu luôn hợp lệ, hãy khám phá lifetime generic trong tham số hàm và giá trị trả về.

### Lifetime Generic trong hàm {#generic-lifetimes-in-functions}

Chúng ta sẽ viết một hàm trả về string slice dài hơn trong hai string slice. Hàm này sẽ nhận hai string slice và trả về một string slice duy nhất. Sau khi chúng ta cài đặt hàm `longest`, mã trong Listing 10-19 sẽ in `The longest string is abcd`.

<Listing number="10-19" file-name="src/main.rs" caption="Một hàm `main` gọi hàm `longest` để tìm string slice dài hơn trong hai string slice">

```rust,ignore
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/listing-10-19/src/main.rs}}
```

</Listing>

Lưu ý rằng chúng ta muốn hàm nhận string slice, là tham chiếu, thay vì chuỗi, vì chúng ta không muốn hàm `longest` nhận ownership của các tham số của nó. Xem [“String Slice làm tham số”][string-slices-as-parameters]<!-- ignore --> ở Chương 4 để có thêm thảo luận về lý do các tham số chúng ta dùng trong Listing 10-19 là những cái chúng ta muốn.

Nếu chúng ta cố cài đặt hàm `longest` như trong Listing 10-20, nó sẽ không biên dịch được.

<Listing number="10-20" file-name="src/main.rs" caption="Một cài đặt của hàm `longest` trả về string slice dài hơn trong hai string slice nhưng chưa biên dịch được">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/listing-10-20/src/main.rs:here}}
```

</Listing>

Thay vào đó, chúng ta nhận lỗi sau nói về lifetime:

```console
{{#include ../listings/ch10-generic-types-traits-and-lifetimes/listing-10-20/output.txt}}
```

Văn bản trợ giúp tiết lộ rằng kiểu trả về cần một tham số lifetime generic vì Rust không thể biết tham chiếu được trả về tham chiếu đến `x` hay `y`. Thực ra, chúng ta cũng không biết, vì khối `if` trong thân hàm này trả về một tham chiếu đến `x` và khối `else` trả về một tham chiếu đến `y`!

Khi chúng ta định nghĩa hàm này, chúng ta không biết các giá trị cụ thể sẽ được truyền vào hàm, nên chúng ta không biết trường hợp `if` hay trường hợp `else` sẽ thực thi. Chúng ta cũng không biết lifetime cụ thể của các tham chiếu sẽ được truyền vào, nên chúng ta không thể xem các phạm vi như đã làm trong Listing 10-17 và 10-18 để xác
định liệu tham chiếu chúng ta trả về có luôn hợp lệ hay không. Borrow checker cũng không thể xác định điều này, vì nó không biết lifetime của `x` và `y` liên hệ thế nào với lifetime của giá trị trả về. Để sửa lỗi này, chúng ta sẽ thêm các tham số lifetime generic định nghĩa mối quan hệ giữa các tham chiếu để borrow checker có thể thực hiện
phân tích của nó.

### Cú pháp chú thích Lifetime {#lifetime-annotation-syntax}

Chú thích lifetime không thay đổi việc bất kỳ tham chiếu nào sống bao lâu. Thay vào đó, chúng mô tả mối quan hệ giữa lifetime của nhiều tham chiếu với nhau mà không ảnh hưởng đến lifetime. Giống như hàm có thể chấp nhận bất kỳ kiểu nào khi chữ ký chỉ định một tham số kiểu generic, hàm có thể chấp nhận các tham chiếu với bất kỳ lifetime nào bằng
cách chỉ định một tham số lifetime generic.

Chú thích lifetime có cú pháp hơi khác thường: tên của các tham số lifetime phải bắt đầu bằng dấu nháy đơn (`'`) và thường viết thường hoàn toàn và rất ngắn, giống kiểu generic. Hầu hết mọi người dùng tên `'a` cho chú thích lifetime đầu tiên. Chúng ta đặt các chú thích tham số lifetime sau `&` của một tham chiếu, dùng một dấu cách để ngăn cách
chú thích với kiểu của tham chiếu.

Đây là một số ví dụ—một tham chiếu đến `i32` không có tham số lifetime, một tham chiếu đến `i32` có tham số lifetime tên `'a`, và một tham chiếu khả biến đến `i32` cũng có lifetime `'a`:

```rust,ignore
&i32        // a reference
&'a i32     // a reference with an explicit lifetime
&'a mut i32 // a mutable reference with an explicit lifetime
```

Một chú thích lifetime đứng riêng không có nhiều ý nghĩa, vì các chú thích có mục đích cho Rust biết các tham số lifetime generic của nhiều tham chiếu liên hệ với nhau thế nào. Hãy xem các chú thích lifetime liên hệ với nhau thế nào trong ngữ cảnh của hàm `longest`.

<!-- Old headings. Do not remove or links may break. -->

<a id="lifetime-annotations-in-function-signatures"></a>

### Trong chữ ký hàm {#in-function-signatures}

Để dùng chú thích lifetime trong chữ ký hàm, chúng ta cần khai báo các tham số lifetime generic bên trong dấu ngoặc nhọn góc giữa tên hàm và danh sách tham số, giống như chúng ta đã làm với các tham số kiểu generic.

Chúng ta muốn chữ ký biểu diễn ràng buộc sau: tham chiếu được trả về sẽ hợp lệ chừng nào cả hai tham số còn hợp lệ. Đây là mối quan hệ giữa lifetime của các tham số và giá trị trả về. Chúng ta sẽ đặt tên lifetime là `'a` rồi thêm nó vào mỗi tham chiếu, như trong Listing 10-21.

<Listing number="10-21" file-name="src/main.rs" caption="Định nghĩa hàm `longest` chỉ định rằng tất cả các tham chiếu trong chữ ký phải có cùng lifetime `'a`">

```rust
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/listing-10-21/src/main.rs:here}}
```

</Listing>

Mã này sẽ biên dịch được và cho ra kết quả chúng ta muốn khi dùng với hàm `main` trong Listing 10-19.

Chữ ký hàm giờ cho Rust biết rằng với một lifetime `'a` nào đó, hàm nhận hai tham số, cả hai đều là string slice sống ít nhất bằng lifetime `'a`. Chữ ký hàm cũng cho Rust biết rằng string slice được trả về từ hàm sẽ sống ít nhất bằng lifetime `'a`. Trong thực tế, điều đó nghĩa là lifetime của tham chiếu do hàm `longest` trả về bằng lifetime
nhỏ hơn trong các lifetime của các giá trị được tham chiếu bởi các đối số của hàm. Các mối quan hệ này là những gì chúng ta muốn Rust dùng khi phân tích mã này.

Hãy nhớ, khi chúng ta chỉ định các tham số lifetime trong chữ ký hàm này, chúng ta không thay đổi lifetime của bất kỳ giá trị nào được truyền vào hoặc trả về. Thay vào đó, chúng ta chỉ định rằng borrow checker nên từ chối bất kỳ giá trị nào không tuân thủ các ràng buộc này. Lưu ý rằng hàm `longest` không cần biết chính xác `x` và `y` sẽ sống bao lâu, chỉ
cần biết rằng có một phạm vi nào đó có thể thay thế cho `'a` sẽ thỏa mãn chữ ký này.

Khi chú thích lifetime trong hàm, các chú thích nằm trong chữ ký hàm, không phải trong thân hàm. Các chú thích lifetime trở thành một phần của hợp đồng của hàm, giống như các kiểu trong chữ ký. Việc chữ ký hàm chứa hợp đồng lifetime nghĩa là phân tích mà trình biên dịch Rust thực hiện có thể đơn giản hơn. Nếu có vấn đề với cách một hàm được chú thích hoặc
cách nó được gọi, lỗi trình biên dịch có thể chỉ vào phần mã của chúng ta và các ràng buộc chính xác hơn. Ngược lại, nếu trình biên dịch Rust suy luận nhiều hơn về ý định của chúng ta về mối quan hệ lifetime, trình biên dịch có thể chỉ có thể chỉ vào một chỗ dùng mã của chúng ta cách xa nhiều bước so với nguyên nhân của vấn đề.

Khi chúng ta truyền các tham chiếu cụ thể vào `longest`, lifetime cụ thể được thay cho `'a` là phần của phạm vi của `x` chồng lên phạm vi của `y`. Nói cách khác, lifetime generic `'a` sẽ nhận lifetime cụ thể bằng lifetime nhỏ hơn trong các lifetime của `x` và `y`. Vì chúng ta đã chú thích tham chiếu được trả về bằng cùng tham số lifetime `'a`, tham
chiếu được trả về cũng sẽ hợp lệ trong khoảng thời gian bằng lifetime nhỏ hơn trong các lifetime của `x` và `y`.

Hãy xem các chú thích lifetime hạn chế hàm `longest` thế nào bằng cách truyền vào các tham chiếu có lifetime cụ thể khác nhau. Listing 10-22 là một ví dụ đơn giản.

<Listing number="10-22" file-name="src/main.rs" caption="Dùng hàm `longest` với các tham chiếu đến các giá trị `String` có lifetime cụ thể khác nhau">

```rust
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/listing-10-22/src/main.rs:here}}
```

</Listing>

Trong ví dụ này, `string1` hợp lệ cho đến hết phạm vi ngoài, `string2` hợp lệ cho đến hết phạm vi trong, và `result` tham chiếu đến một thứ hợp lệ cho đến hết phạm vi trong. Hãy chạy mã này và bạn sẽ thấy borrow checker chấp thuận; nó sẽ biên dịch và in `The longest string is long string is long`.

Tiếp theo, hãy thử một ví dụ cho thấy lifetime của tham chiếu trong `result` phải là lifetime nhỏ hơn trong hai đối số. Chúng ta sẽ chuyển khai báo của biến `result` ra ngoài phạm vi trong nhưng để việc gán giá trị cho biến `result` ở bên trong phạm vi với `string2`. Sau đó, chúng ta sẽ chuyển `println!` dùng `result` ra ngoài phạm vi trong, sau khi
phạm vi trong đã kết thúc. Mã trong Listing 10-23 sẽ không biên dịch được.

<Listing number="10-23" file-name="src/main.rs" caption="Cố dùng `result` sau khi `string2` đã đi ra khỏi phạm vi">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/listing-10-23/src/main.rs:here}}
```

</Listing>

Khi cố biên dịch mã này, chúng ta nhận lỗi này:

```console
{{#include ../listings/ch10-generic-types-traits-and-lifetimes/listing-10-23/output.txt}}
```

Lỗi cho thấy rằng để `result` hợp lệ cho câu lệnh `println!`, `string2` sẽ cần hợp lệ cho đến hết phạm vi ngoài. Rust biết điều này vì chúng ta đã chú thích lifetime của các tham số hàm và giá trị trả về bằng cùng tham số lifetime `'a`.

Là con người, chúng ta có thể nhìn mã này và thấy rằng `string1` dài hơn `string2`, và do đó `result` sẽ chứa một tham chiếu đến `string1`. Vì `string1` chưa đi ra khỏi phạm vi, một tham chiếu đến `string1` vẫn sẽ hợp lệ cho câu lệnh `println!`. Tuy nhiên, trình biên dịch không thể thấy rằng tham chiếu hợp lệ trong trường hợp này. Chúng ta đã nói với
Rust rằng lifetime của tham chiếu do hàm `longest` trả về bằng lifetime nhỏ hơn trong các lifetime của các tham chiếu được truyền vào. Do đó, borrow checker không cho phép mã trong Listing 10-23 vì có thể có tham chiếu không hợp lệ.

Hãy thử thiết kế thêm các thí nghiệm thay đổi giá trị và lifetime của các tham chiếu được truyền vào hàm `longest` và cách tham chiếu được trả về được dùng. Hãy đưa ra giả thuyết về việc thí nghiệm của bạn có qua được borrow checker hay không trước khi biên dịch; sau đó, kiểm tra xem bạn có đúng không!

<!-- Old headings. Do not remove or links may break. -->

<a id="thinking-in-terms-of-lifetimes"></a>

### Các mối quan hệ {#relationships}

Cách bạn cần chỉ định các tham số lifetime phụ thuộc vào việc hàm của bạn đang làm gì. Ví dụ, nếu chúng ta đổi cài đặt của hàm `longest` để luôn trả về tham số đầu tiên thay vì string slice dài nhất, chúng ta sẽ không cần chỉ định lifetime trên tham số `y`. Mã sau sẽ biên dịch được:

<Listing file-name="src/main.rs">

```rust
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/no-listing-08-only-one-reference-with-lifetime/src/main.rs:here}}
```

</Listing>

Chúng ta đã chỉ định một tham số lifetime `'a` cho tham số `x` và kiểu trả về, nhưng không cho tham số `y`, vì lifetime của `y` không có mối quan hệ nào với lifetime của `x` hay giá trị trả về.

Khi trả về một tham chiếu từ một hàm, tham số lifetime cho kiểu trả về cần khớp với tham số lifetime của một trong các tham số. Nếu tham chiếu được trả về _không_ tham chiếu đến một trong các tham số, nó phải tham chiếu đến một giá trị được tạo trong hàm này. Tuy nhiên, đây sẽ là một tham chiếu treo vì giá trị sẽ đi ra khỏi phạm vi ở cuối hàm. Hãy xét
cài đặt `longest` thử nghiệm này sẽ không biên dịch được:

<Listing file-name="src/main.rs">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/no-listing-09-unrelated-lifetime/src/main.rs:here}}
```

</Listing>

Ở đây, dù chúng ta đã chỉ định một tham số lifetime `'a` cho kiểu trả về, cài đặt này sẽ không biên dịch được vì lifetime của giá trị trả về hoàn toàn không liên quan đến lifetime của các tham số. Đây là thông báo lỗi chúng ta nhận được:

```console
{{#include ../listings/ch10-generic-types-traits-and-lifetimes/no-listing-09-unrelated-lifetime/output.txt}}
```

Vấn đề là `result` đi ra khỏi phạm vi và bị dọn dẹp ở cuối hàm `longest`. Chúng ta cũng đang cố trả về một tham chiếu đến `result` từ hàm. Không có cách nào chúng ta có thể chỉ định các tham số lifetime sẽ thay đổi tham chiếu treo, và Rust sẽ không cho chúng ta tạo một tham chiếu treo. Trong trường hợp này, cách sửa tốt nhất sẽ là trả về một kiểu dữ
liệu có ownership thay vì một tham chiếu để hàm gọi khi đó chịu trách nhiệm dọn dẹp giá trị.

Cuối cùng, cú pháp lifetime là về việc kết nối lifetime của các tham số và giá trị trả về khác nhau của hàm. Khi chúng được kết nối, Rust có đủ thông tin để cho phép các thao tác an toàn bộ nhớ và không cho phép các thao tác sẽ tạo ra con trỏ treo hoặc vi phạm an toàn bộ nhớ theo cách khác.

<!-- Old headings. Do not remove or links may break. -->

<a id="lifetime-annotations-in-struct-definitions"></a>

### Trong định nghĩa struct {#in-struct-definitions}

Cho đến giờ, các struct chúng ta đã định nghĩa đều chứa các kiểu có ownership. Chúng ta có thể định nghĩa struct để chứa tham chiếu, nhưng trong trường hợp đó, chúng ta sẽ cần thêm một chú thích lifetime trên mọi tham chiếu trong định nghĩa của struct. Listing 10-24 có một struct tên `ImportantExcerpt` chứa một string slice.

<Listing number="10-24" file-name="src/main.rs" caption="Một struct chứa một tham chiếu, đòi hỏi một chú thích lifetime">

```rust
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/listing-10-24/src/main.rs}}
```

</Listing>

Struct này có một trường duy nhất `part` chứa một string slice, là một tham chiếu. Như với các kiểu dữ liệu generic, chúng ta khai báo tên của tham số lifetime generic bên trong dấu ngoặc nhọn góc sau tên struct để chúng ta có thể dùng tham số lifetime trong thân định nghĩa struct. Chú thích này nghĩa là một instance của `ImportantExcerpt` không thể sống
lâu hơn tham chiếu mà nó chứa trong trường `part`.

Hàm `main` ở đây tạo một instance của struct `ImportantExcerpt` chứa một tham chiếu đến câu đầu tiên của `String` do biến `novel` sở hữu. Dữ liệu trong `novel` tồn tại trước khi instance `ImportantExcerpt` được tạo. Ngoài ra, `novel` không đi ra khỏi phạm vi cho đến sau khi `ImportantExcerpt` đi ra khỏi phạm vi, nên tham chiếu trong instance
`ImportantExcerpt` hợp lệ.

### Lược bỏ Lifetime (Lifetime Elision) {#lifetime-elision}

Bạn đã học rằng mọi tham chiếu đều có lifetime và bạn cần chỉ định các tham số lifetime cho các hàm hoặc struct dùng tham chiếu. Tuy nhiên, chúng ta có một hàm trong Listing 4-9, được trình bày lại trong Listing 10-25, biên dịch được mà không có chú thích lifetime.

<Listing number="10-25" file-name="src/lib.rs" caption="Một hàm chúng ta đã định nghĩa trong Listing 4-9 biên dịch được mà không có chú thích lifetime, dù tham số và kiểu trả về là tham chiếu">

```rust
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/listing-10-25/src/main.rs:here}}
```

</Listing>

Lý do hàm này biên dịch được mà không có chú thích lifetime là do lịch sử: trong các phiên bản đầu (trước 1.0) của Rust, mã này sẽ không biên dịch được, vì mọi tham chiếu cần một lifetime tường minh. Vào thời điểm đó, chữ ký hàm sẽ được viết như sau:

```rust,ignore
fn first_word<'a>(s: &'a str) -> &'a str {
```

Sau khi viết rất nhiều mã Rust, nhóm Rust nhận thấy rằng các lập trình viên Rust đang nhập đi nhập lại các chú thích lifetime giống nhau trong những tình huống cụ thể. Những tình huống này có thể dự đoán được và tuân theo một vài mẫu xác định. Các nhà phát triển đã lập trình các mẫu này vào mã của trình biên dịch để borrow checker có thể suy ra lifetime
trong những tình huống này và không cần các chú thích tường minh.

Phần lịch sử này của Rust có liên quan vì có thể sẽ xuất hiện thêm các mẫu xác định và được thêm vào trình biên dịch. Trong tương lai, thậm chí có thể cần ít chú thích lifetime hơn nữa.

Các mẫu được lập trình vào phân tích tham chiếu của Rust được gọi là _quy tắc lược bỏ lifetime (lifetime elision rules)_. Đây không phải là quy tắc cho lập trình viên tuân theo; chúng là một tập các trường hợp cụ thể mà trình biên dịch sẽ xem xét, và nếu mã của bạn khớp các trường hợp này, bạn không cần viết lifetime một cách tường minh.

Các quy tắc lược bỏ không cung cấp suy luận đầy đủ. Nếu vẫn còn sự mơ hồ về lifetime của các tham chiếu sau khi Rust áp dụng các quy tắc, trình biên dịch sẽ không đoán lifetime của các tham chiếu còn lại nên là gì. Thay vì đoán, trình biên dịch sẽ cho bạn một lỗi mà bạn có thể giải quyết bằng cách thêm các chú thích lifetime.

Lifetime trên tham số hàm hoặc phương thức được gọi là _lifetime đầu vào (input lifetime)_, và lifetime trên giá trị trả về được gọi là _lifetime đầu ra (output lifetime)_.

Trình biên dịch dùng ba quy tắc để xác định lifetime của các tham chiếu khi không có chú thích tường minh. Quy tắc đầu tiên áp dụng cho lifetime đầu vào, và quy tắc thứ hai và thứ ba áp dụng cho lifetime đầu ra. Nếu trình biên dịch đến cuối ba quy tắc và vẫn còn các tham chiếu mà nó không thể xác định lifetime, trình biên dịch sẽ dừng với một lỗi.
Các quy tắc này áp dụng cho các định nghĩa `fn` cũng như các khối `impl`.

Quy tắc thứ nhất là trình biên dịch gán một tham số lifetime cho mỗi tham số là tham chiếu. Nói cách khác, một hàm có một tham số nhận một tham số lifetime: `fn foo<'a>(x: &'a i32)`; một hàm có hai tham số nhận hai tham số lifetime riêng biệt: `fn foo<'a, 'b>(x: &'a i32, y: &'b i32)`; và cứ thế.

Quy tắc thứ hai là, nếu có đúng một tham số lifetime đầu vào, lifetime đó được gán cho tất cả các tham số lifetime đầu ra: `fn foo<'a>(x: &'a i32) -> &'a i32`.

Quy tắc thứ ba là, nếu có nhiều tham số lifetime đầu vào, nhưng một trong số đó là `&self` hoặc `&mut self` vì đây là một phương thức, lifetime của `self` được gán cho tất cả các tham số lifetime đầu ra. Quy tắc thứ ba này làm cho phương thức dễ đọc và viết hơn nhiều vì cần ít ký hiệu hơn.

Hãy giả vờ chúng ta là trình biên dịch. Chúng ta sẽ áp dụng các quy tắc này để xác định lifetime của các tham chiếu trong chữ ký của hàm `first_word` trong Listing 10-25. Chữ ký bắt đầu không có lifetime nào gắn với các tham chiếu:

```rust,ignore
fn first_word(s: &str) -> &str {
```

Sau đó, trình biên dịch áp dụng quy tắc thứ nhất, chỉ định rằng mỗi tham số nhận lifetime riêng của nó. Chúng ta sẽ gọi nó là `'a` như thường lệ, nên giờ chữ ký là:

```rust,ignore
fn first_word<'a>(s: &'a str) -> &str {
```

Quy tắc thứ hai áp dụng vì có đúng một lifetime đầu vào. Quy tắc thứ hai chỉ định rằng lifetime của một tham số đầu vào được gán cho lifetime đầu ra, nên chữ ký giờ là:

```rust,ignore
fn first_word<'a>(s: &'a str) -> &'a str {
```

Giờ tất cả các tham chiếu trong chữ ký hàm này đều có lifetime, và trình biên dịch có thể tiếp tục phân tích mà không cần lập trình viên chú thích lifetime trong chữ ký hàm này.

Hãy xem một ví dụ khác, lần này dùng hàm `longest` vốn không có tham số lifetime khi chúng ta bắt đầu làm việc với nó trong Listing 10-20:

```rust,ignore
fn longest(x: &str, y: &str) -> &str {
```

Hãy áp dụng quy tắc thứ nhất: mỗi tham số nhận lifetime riêng của nó. Lần này chúng ta có hai tham số thay vì một, nên chúng ta có hai lifetime:

```rust,ignore
fn longest<'a, 'b>(x: &'a str, y: &'b str) -> &str {
```

Bạn có thể thấy quy tắc thứ hai không áp dụng, vì có nhiều hơn một lifetime đầu vào. Quy tắc thứ ba cũng không áp dụng, vì `longest` là một hàm chứ không phải phương thức, nên không tham số nào là `self`. Sau khi làm qua cả ba quy tắc, chúng ta vẫn chưa xác định được lifetime của kiểu trả về là gì. Đây là lý do chúng ta nhận lỗi khi cố biên dịch mã
trong Listing 10-20: trình biên dịch đã làm qua các quy tắc lược bỏ lifetime nhưng vẫn không thể xác định tất cả lifetime của các tham chiếu trong chữ ký.

Vì quy tắc thứ ba thực sự chỉ áp dụng trong chữ ký phương thức, chúng ta sẽ xem lifetime trong ngữ cảnh đó tiếp theo để thấy vì sao quy tắc thứ ba nghĩa là chúng ta không phải chú thích lifetime trong chữ ký phương thức thường xuyên.

<!-- Old headings. Do not remove or links may break. -->

<a id="lifetime-annotations-in-method-definitions"></a>

### Trong định nghĩa phương thức {#in-method-definitions}

Khi chúng ta cài đặt phương thức trên một struct có lifetime, chúng ta dùng cùng cú pháp như của các tham số kiểu generic, như trong Listing 10-11. Nơi chúng ta khai báo và dùng các tham số lifetime phụ thuộc vào việc chúng liên quan đến các trường struct hay các tham số phương thức và giá trị trả về.

Tên lifetime cho các trường struct luôn cần được khai báo sau từ khóa `impl` và rồi được dùng sau tên struct vì các lifetime đó là một phần của kiểu của struct.

Trong chữ ký phương thức bên trong khối `impl`, các tham chiếu có thể gắn với lifetime của các tham chiếu trong các trường của struct, hoặc chúng có thể độc lập. Ngoài ra, các quy tắc lược bỏ lifetime thường làm cho các chú thích lifetime không cần thiết trong chữ ký phương thức. Hãy xem một số ví dụ dùng struct tên `ImportantExcerpt` mà chúng ta đã định nghĩa trong
Listing 10-24.

Đầu tiên, chúng ta sẽ dùng một phương thức tên `level` có tham số duy nhất là một tham chiếu đến `self` và giá trị trả về là một `i32`, không phải tham chiếu đến thứ gì:

```rust
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/no-listing-10-lifetimes-on-methods/src/main.rs:1st}}
```

Khai báo tham số lifetime sau `impl` và việc dùng nó sau tên kiểu là bắt buộc, nhưng vì quy tắc lược bỏ thứ nhất, chúng ta không bắt buộc phải chú thích lifetime của tham chiếu đến `self`.

Đây là một ví dụ nơi quy tắc lược bỏ lifetime thứ ba áp dụng:

```rust
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/no-listing-10-lifetimes-on-methods/src/main.rs:3rd}}
```

Có hai lifetime đầu vào, nên Rust áp dụng quy tắc lược bỏ lifetime thứ nhất và cho cả `&self` và `announcement` lifetime riêng của chúng. Sau đó, vì một trong các tham số là `&self`, kiểu trả về nhận lifetime của `&self`, và tất cả lifetime đã được tính đến.

### Lifetime `'static` {#the-static-lifetime}

Một lifetime đặc biệt chúng ta cần thảo luận là `'static`, cho biết tham chiếu bị ảnh hưởng _có thể_ sống trong toàn bộ thời gian chạy của chương trình. Mọi string literal đều có lifetime `'static`, mà chúng ta có thể chú thích như sau:

```rust
let s: &'static str = "I have a static lifetime.";
```

Văn bản của chuỗi này được lưu trực tiếp trong file nhị phân của chương trình, luôn luôn có sẵn. Do đó, lifetime của mọi string literal là `'static`.

Bạn có thể thấy các gợi ý trong thông báo lỗi để dùng lifetime `'static`. Nhưng trước khi chỉ định `'static` làm lifetime cho một tham chiếu, hãy nghĩ xem tham chiếu bạn có thực sự sống trong toàn bộ vòng đời chương trình của bạn hay không, và bạn có muốn như vậy hay không. Hầu hết thời gian, một thông báo lỗi gợi ý lifetime `'static` là kết quả của việc
cố tạo một tham chiếu treo hoặc sự không khớp của các lifetime có sẵn. Trong những trường hợp như vậy, giải pháp là sửa các vấn đề đó, chứ không phải chỉ định lifetime `'static`.

<!-- Old headings. Do not remove or links may break. -->

<a id="generic-type-parameters-trait-bounds-and-lifetimes-together"></a>

## Tham số kiểu Generic, Trait Bound và Lifetime {#generic-type-parameters-trait-bounds-and-lifetimes}

Hãy xem nhanh cú pháp chỉ định tham số kiểu generic, trait bound và lifetime tất cả trong một hàm!

```rust
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/no-listing-11-generics-traits-and-lifetimes/src/main.rs:here}}
```

Đây là hàm `longest` từ Listing 10-21 trả về string slice dài hơn trong hai string slice. Nhưng giờ nó có một tham số bổ sung tên `ann` thuộc kiểu generic `T`, có thể được điền bởi bất kỳ kiểu nào cài đặt trait `Display` như được chỉ định bởi mệnh đề `where`. Tham số bổ sung này sẽ được in bằng `{}`, đó là lý do trait bound `Display` là cần thiết. Vì lifetime là một
loại generic, các khai báo của tham số lifetime `'a` và tham số kiểu generic `T` nằm trong cùng một danh sách bên trong dấu ngoặc nhọn góc sau tên hàm.

## Tóm tắt {#summary}

Chúng ta đã đề cập rất nhiều trong chương này! Giờ bạn đã biết về tham số kiểu generic, trait và trait bound, và tham số lifetime generic, bạn đã sẵn sàng viết mã không lặp lại hoạt động trong nhiều tình huống khác nhau. Tham số kiểu generic cho phép bạn áp dụng mã cho các kiểu khác nhau. Trait và trait bound đảm bảo rằng dù các kiểu là generic, chúng sẽ
có hành vi mà mã cần. Bạn đã học cách dùng chú thích lifetime để đảm bảo mã linh hoạt này sẽ không có tham chiếu treo nào. Và toàn bộ phân tích này diễn ra tại thời điểm biên dịch, không ảnh hưởng đến hiệu năng lúc chạy!

Tin hay không, còn nhiều điều để học về các chủ đề chúng ta đã thảo luận trong chương này: Chương 18 thảo luận trait object, là một cách khác để dùng trait. Cũng có những kịch bản phức tạp hơn liên quan đến chú thích lifetime mà bạn chỉ cần trong những kịch bản rất nâng cao; cho những trường hợp đó, bạn nên đọc [Rust Reference][reference]. Nhưng tiếp theo,
bạn sẽ học cách viết kiểm thử trong Rust để bạn có thể đảm bảo mã của mình hoạt động như mong muốn.

[references-and-borrowing]: ch04-02-references-and-borrowing.html#references-and-borrowing
[string-slices-as-parameters]: ch04-03-slices.html#string-slices-as-parameters
[reference]: ../reference/trait-bounds.html
