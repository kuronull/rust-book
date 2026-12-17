## Biến và tính khả biến {#variables-and-mutability}

Như đã đề cập trong mục [“Lưu giá trị bằng
biến”][storing-values-with-variables]<!-- ignore -->, theo mặc định, biến là bất
biến (immutable). Đây là một trong nhiều cú hích mà Rust dành cho bạn để viết mã
theo cách tận dụng được sự an toàn và khả năng đồng thời dễ dàng mà Rust mang
lại. Tuy nhiên, bạn vẫn có tùy chọn làm cho biến khả biến (mutable). Hãy khám phá
cách thức và lý do Rust khuyến khích bạn ưu tiên tính bất biến, và vì sao đôi khi
bạn có thể muốn không dùng nó.

Khi một biến là bất biến, một khi giá trị đã được gắn với một cái tên, bạn không
thể thay đổi giá trị đó. Để minh họa điều này, hãy tạo một dự án mới tên
_variables_ trong thư mục _projects_ bằng cách dùng `cargo new variables`.

Sau đó, trong thư mục _variables_ mới của bạn, hãy mở _src/main.rs_ và thay mã
của nó bằng đoạn mã sau, đoạn mã này chưa biên dịch được:

<span class="filename">Tên file: src/main.rs</span>

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-01-variables-are-immutable/src/main.rs}}
```

Hãy lưu và chạy chương trình bằng `cargo run`. Bạn sẽ nhận được một thông báo lỗi
về lỗi bất biến, như trong kết quả này:

```console
{{#include ../listings/ch03-common-programming-concepts/no-listing-01-variables-are-immutable/output.txt}}
```

Ví dụ này cho thấy trình biên dịch giúp bạn tìm lỗi trong chương trình như thế
nào. Lỗi biên dịch có thể gây bực bội, nhưng thực ra chúng chỉ có nghĩa là chương
trình của bạn chưa làm điều bạn muốn một cách an toàn; chúng _không_ có nghĩa là
bạn không phải là một lập trình viên giỏi! Các Rustacean giàu kinh nghiệm vẫn gặp
lỗi biên dịch.

Bạn nhận được thông báo lỗi `` cannot assign twice to immutable variable `x` ``
vì bạn đã cố gán giá trị thứ hai cho biến bất biến `x`.

Việc chúng ta nhận được lỗi lúc biên dịch khi cố thay đổi một giá trị được chỉ
định là bất biến là rất quan trọng, vì chính tình huống này có thể dẫn đến lỗi.
Nếu một phần của mã hoạt động dựa trên giả định rằng một giá trị sẽ không bao giờ
thay đổi, còn một phần khác của mã lại thay đổi giá trị đó, thì có thể phần mã đầu
tiên sẽ không làm đúng điều nó được thiết kế để làm. Nguyên nhân của loại lỗi này
có thể khó lần ra sau đó, đặc biệt khi đoạn mã thứ hai chỉ _thỉnh thoảng_ thay đổi
giá trị. Trình biên dịch Rust đảm bảo rằng khi bạn nói một giá trị sẽ không thay
đổi, thì nó thực sự sẽ không thay đổi, nên bạn không phải tự theo dõi điều đó. Nhờ
vậy mã của bạn dễ suy luận hơn.

Nhưng tính khả biến có thể rất hữu ích và có thể giúp viết mã tiện hơn. Mặc dù
biến mặc định là bất biến, bạn có thể làm chúng khả biến bằng cách thêm `mut` phía
trước tên biến như bạn đã làm ở [Chương 2][storing-values-with-variables]<!--
ignore -->. Thêm `mut` cũng truyền đạt ý định đến những người đọc mã trong tương
lai bằng cách cho thấy các phần khác của mã sẽ thay đổi giá trị của biến này.

Ví dụ, hãy đổi _src/main.rs_ thành như sau:

<span class="filename">Tên file: src/main.rs</span>

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-02-adding-mut/src/main.rs}}
```

Khi chạy chương trình bây giờ, chúng ta nhận được:

```console
{{#include ../listings/ch03-common-programming-concepts/no-listing-02-adding-mut/output.txt}}
```

Chúng ta được phép đổi giá trị gắn với `x` từ `5` thành `6` khi dùng `mut`. Cuối
cùng, việc quyết định có dùng tính khả biến hay không là tùy bạn và phụ thuộc vào
điều bạn cho là rõ ràng nhất trong tình huống cụ thể đó.

<!-- Old headings. Do not remove or links may break. -->
<a id="constants"></a>

### Khai báo hằng số {#declaring-constants}

Giống như biến bất biến, _hằng số (constant)_ là các giá trị được gắn với một cái
tên và không được phép thay đổi, nhưng có một vài điểm khác biệt giữa hằng số và
biến.

Thứ nhất, bạn không được phép dùng `mut` với hằng số. Hằng số không chỉ mặc định
là bất biến—chúng luôn luôn bất biến. Bạn khai báo hằng số bằng từ khóa `const`
thay vì từ khóa `let`, và kiểu của giá trị _phải_ được chú thích. Chúng ta sẽ đề
cập đến kiểu và chú thích kiểu ở mục tiếp theo, [“Kiểu dữ liệu”][data-types]<!--
ignore -->, nên đừng lo về chi tiết ngay bây giờ. Chỉ cần biết rằng bạn luôn phải
chú thích kiểu.

Hằng số có thể được khai báo trong bất kỳ phạm vi nào, kể cả phạm vi toàn cục, điều
này khiến chúng hữu ích cho các giá trị mà nhiều phần của mã cần biết.

Điểm khác biệt cuối cùng là hằng số chỉ có thể được gán một biểu thức hằng, chứ
không phải kết quả của một giá trị chỉ có thể được tính lúc chạy (runtime).

Đây là một ví dụ về khai báo hằng số:

```rust
const THREE_HOURS_IN_SECONDS: u32 = 60 * 60 * 3;
```

Tên của hằng số là `THREE_HOURS_IN_SECONDS`, và giá trị của nó được đặt bằng
kết quả của phép nhân 60 (số giây trong một phút) với 60 (số phút trong một giờ)
với 3 (số giờ mà chúng ta muốn đếm trong chương trình này). Quy ước đặt tên hằng
số của Rust là dùng toàn bộ chữ in hoa với dấu gạch dưới giữa các từ. Trình biên
dịch có thể đánh giá một tập hạn chế các phép toán tại thời điểm biên dịch, cho
phép chúng ta chọn viết giá trị này theo cách dễ hiểu và dễ kiểm tra hơn, thay vì
đặt hằng số này bằng giá trị 10,800. Xem [mục về đánh giá hằng số trong Rust
Reference][const-eval] để biết thêm thông tin về những phép toán nào có thể dùng
khi khai báo hằng số.

Hằng số có hiệu lực trong suốt thời gian chương trình chạy, trong phạm vi mà chúng
được khai báo. Thuộc tính này khiến hằng số hữu ích cho các giá trị trong miền ứng
dụng của bạn mà nhiều phần của chương trình có thể cần biết, chẳng hạn như số điểm
tối đa mà bất kỳ người chơi nào của một trò chơi được phép đạt, hoặc tốc độ ánh
sáng.

Đặt tên cho các giá trị được viết cứng (hardcode) dùng xuyên suốt chương trình
dưới dạng hằng số rất hữu ích để truyền đạt ý nghĩa của giá trị đó cho những người
bảo trì mã trong tương lai. Nó cũng giúp chỉ có một nơi duy nhất trong mã mà bạn
cần sửa nếu giá trị được hardcode cần cập nhật sau này.

### Shadowing {#shadowing}

Như bạn đã thấy trong hướng dẫn trò chơi đoán số ở [Chương
2][comparing-the-guess-to-the-secret-number]<!-- ignore -->, bạn có thể khai báo
một biến mới cùng tên với một biến trước đó. Các Rustacean nói rằng biến đầu tiên
bị biến thứ hai _che khuất (shadow)_, nghĩa là biến thứ hai là thứ mà trình biên
dịch sẽ thấy khi bạn dùng tên biến đó. Trên thực tế, biến thứ hai che khuất biến
thứ nhất, lấy mọi lần dùng tên biến về phía nó cho đến khi chính nó bị che khuất
hoặc phạm vi kết thúc. Chúng ta có thể shadow một biến bằng cách dùng cùng tên
biến và lặp lại từ khóa `let` như sau:

<span class="filename">Tên file: src/main.rs</span>

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-03-shadowing/src/main.rs}}
```

Chương trình này đầu tiên gắn `x` với giá trị `5`. Sau đó, nó tạo một biến `x` mới
bằng cách lặp lại `let x =`, lấy giá trị ban đầu và cộng thêm `1` để giá trị của
`x` là `6`. Tiếp theo, trong một phạm vi bên trong được tạo bằng dấu ngoặc nhọn,
câu lệnh `let` thứ ba cũng shadow `x` và tạo một biến mới, nhân giá trị trước đó
với `2` để `x` có giá trị `12`. Khi phạm vi đó kết thúc, việc shadow bên trong chấm
dứt và `x` trở về là `6`. Khi chạy chương trình này, nó sẽ xuất ra như sau:

```console
{{#include ../listings/ch03-common-programming-concepts/no-listing-03-shadowing/output.txt}}
```

Shadowing khác với việc đánh dấu một biến là `mut` vì chúng ta sẽ nhận lỗi lúc
biên dịch nếu vô tình cố gán lại biến này mà không dùng từ khóa `let`. Bằng cách
dùng `let`, chúng ta có thể thực hiện một vài phép biến đổi trên một giá trị nhưng
vẫn để biến là bất biến sau khi các phép biến đổi đó hoàn tất.

Điểm khác nhau còn lại giữa `mut` và shadowing là vì chúng ta thực chất đang tạo
một biến mới khi dùng lại từ khóa `let`, chúng ta có thể đổi kiểu của giá trị
nhưng vẫn tái sử dụng cùng một tên. Ví dụ, giả sử chương trình của chúng ta yêu
cầu người dùng cho biết họ muốn bao nhiêu khoảng trắng giữa một số văn bản bằng
cách nhập các ký tự dấu cách, và sau đó chúng ta muốn lưu đầu vào đó dưới dạng số:

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-04-shadowing-can-change-types/src/main.rs:here}}
```

Biến `spaces` đầu tiên là kiểu chuỗi, và biến `spaces` thứ hai là kiểu số. Do đó
shadowing giúp chúng ta khỏi phải nghĩ ra các tên khác nhau, chẳng hạn `spaces_str`
và `spaces_num`; thay vào đó, chúng ta có thể tái sử dụng cái tên đơn giản hơn là
`spaces`. Tuy nhiên, nếu cố dùng `mut` cho việc này, như trình bày ở đây, chúng ta
sẽ nhận lỗi lúc biên dịch:

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-05-mut-cant-change-types/src/main.rs:here}}
```

Lỗi cho biết chúng ta không được phép thay đổi kiểu của một biến:

```console
{{#include ../listings/ch03-common-programming-concepts/no-listing-05-mut-cant-change-types/output.txt}}
```

Giờ chúng ta đã khám phá cách biến hoạt động, hãy xem thêm các kiểu dữ liệu mà
chúng có thể có.

[comparing-the-guess-to-the-secret-number]: ch02-00-guessing-game-tutorial.html#comparing-the-guess-to-the-secret-number
[data-types]: ch03-02-data-types.html#data-types
[storing-values-with-variables]: ch02-00-guessing-game-tutorial.html#storing-values-with-variables
[const-eval]: ../reference/const_eval.html
