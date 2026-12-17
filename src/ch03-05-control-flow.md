## Luồng điều khiển {#control-flow}

Khả năng chạy một đoạn mã tùy thuộc vào việc một điều kiện có `true` hay không và
khả năng chạy lặp đi lặp lại một đoạn mã khi một điều kiện là `true` là những khối
xây dựng cơ bản trong hầu hết các ngôn ngữ lập trình. Các cấu trúc phổ biến nhất cho
phép bạn điều khiển luồng thực thi của mã Rust là biểu thức `if` và vòng lặp.

### Biểu thức `if` {#if-expressions}

Biểu thức `if` cho phép bạn rẽ nhánh mã tùy theo các điều kiện. Bạn đưa ra một điều
kiện rồi nói, “Nếu điều kiện này được thỏa mãn, hãy chạy khối mã này. Nếu điều kiện
không được thỏa mãn, đừng chạy khối mã này.”

Hãy tạo một dự án mới tên _branches_ trong thư mục _projects_ của bạn để khám phá
biểu thức `if`. Trong file _src/main.rs_, hãy nhập như sau:

<span class="filename">Tên file: src/main.rs</span>

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-26-if-true/src/main.rs}}
```

Mọi biểu thức `if` đều bắt đầu bằng từ khóa `if`, theo sau là một điều kiện. Trong
trường hợp này, điều kiện kiểm tra xem biến `number` có giá trị nhỏ hơn 5 hay không.
Chúng ta đặt khối mã sẽ thực thi nếu điều kiện là `true` ngay sau điều kiện, bên trong
dấu ngoặc nhọn. Các khối mã gắn với điều kiện trong biểu thức `if` đôi khi được gọi
là _nhánh (arm)_, giống như các nhánh trong biểu thức `match` mà chúng ta đã thảo luận
ở mục [“So sánh dự đoán với số bí mật”][comparing-the-guess-to-the-secret-number]<!--
ignore --> của Chương 2.

Tùy chọn, chúng ta cũng có thể thêm một biểu thức `else`, mà ở đây chúng ta chọn làm,
để cho chương trình một khối mã thay thế để thực thi nếu điều kiện được tính ra
`false`. Nếu bạn không cung cấp biểu thức `else` và điều kiện là `false`, chương trình
sẽ chỉ bỏ qua khối `if` và chuyển sang đoạn mã tiếp theo.

Hãy thử chạy mã này; bạn sẽ thấy kết quả sau:

```console
{{#include ../listings/ch03-common-programming-concepts/no-listing-26-if-true/output.txt}}
```

Hãy thử đổi giá trị của `number` thành một giá trị khiến điều kiện là `false` để xem
điều gì xảy ra:

```rust,ignore
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-27-if-false/src/main.rs:here}}
```

Chạy lại chương trình và xem kết quả:

```console
{{#include ../listings/ch03-common-programming-concepts/no-listing-27-if-false/output.txt}}
```

Cũng đáng lưu ý rằng điều kiện trong đoạn mã này _phải_ là một `bool`. Nếu điều kiện
không phải là `bool`, chúng ta sẽ nhận lỗi. Ví dụ, hãy thử chạy đoạn mã sau:

<span class="filename">Tên file: src/main.rs</span>

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-28-if-condition-must-be-bool/src/main.rs}}
```

Lần này điều kiện `if` được tính ra giá trị `3`, và Rust báo lỗi:

```console
{{#include ../listings/ch03-common-programming-concepts/no-listing-28-if-condition-must-be-bool/output.txt}}
```

Lỗi cho biết Rust mong đợi một `bool` nhưng nhận được một số nguyên. Không giống các
ngôn ngữ như Ruby và JavaScript, Rust sẽ không tự động cố chuyển các kiểu không phải
Boolean sang Boolean. Bạn phải tường minh và luôn cung cấp cho `if` một Boolean làm
điều kiện. Chẳng hạn, nếu chúng ta muốn khối mã `if` chỉ chạy khi một số khác `0`,
chúng ta có thể đổi biểu thức `if` thành như sau:

<span class="filename">Tên file: src/main.rs</span>

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-29-if-not-equal-0/src/main.rs}}
```

Chạy mã này sẽ in `number was something other than zero`.

#### Xử lý nhiều điều kiện với `else if` {#handling-multiple-conditions-with-else-if}

Bạn có thể dùng nhiều điều kiện bằng cách kết hợp `if` và `else` trong một biểu thức
`else if`. Ví dụ:

<span class="filename">Tên file: src/main.rs</span>

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-30-else-if/src/main.rs}}
```

Chương trình này có bốn đường đi khả dĩ. Sau khi chạy nó, bạn sẽ thấy kết quả sau:

```console
{{#include ../listings/ch03-common-programming-concepts/no-listing-30-else-if/output.txt}}
```

Khi chương trình này thực thi, nó kiểm tra lần lượt từng biểu thức `if` và thực thi
thân đầu tiên mà điều kiện được tính ra `true`. Lưu ý rằng dù 6 chia hết cho 2, chúng
ta không thấy kết quả `number is divisible by 2`, cũng không thấy dòng chữ `number is
not divisible by 4, 3, or 2` từ khối `else`. Đó là vì Rust chỉ thực thi khối của điều
kiện `true` đầu tiên, và một khi tìm thấy một khối, nó thậm chí không kiểm tra phần
còn lại.

Dùng quá nhiều biểu thức `else if` có thể làm mã rối, nên nếu bạn có nhiều hơn một,
bạn có thể muốn tái cấu trúc mã. Chương 6 mô tả một cấu trúc rẽ nhánh mạnh mẽ của Rust
tên là `match` cho các trường hợp này.

#### Dùng `if` trong câu lệnh `let` {#using-if-in-a-let-statement}

Vì `if` là một biểu thức, chúng ta có thể dùng nó ở vế phải của câu lệnh `let` để gán
kết quả cho một biến, như trong Listing 3-2.

<Listing number="3-2" file-name="src/main.rs" caption="Gán kết quả của một biểu thức `if` cho một biến">

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/listing-03-02/src/main.rs}}
```

</Listing>

Biến `number` sẽ được gắn với một giá trị dựa trên kết quả của biểu thức `if`. Hãy
chạy mã này để xem điều gì xảy ra:

```console
{{#include ../listings/ch03-common-programming-concepts/listing-03-02/output.txt}}
```

Hãy nhớ rằng các khối mã được tính ra biểu thức cuối cùng trong chúng, và bản thân các
số cũng là biểu thức. Trong trường hợp này, giá trị của toàn bộ biểu thức `if` phụ
thuộc vào khối mã nào được thực thi. Điều này nghĩa là các giá trị có khả năng là kết
quả từ mỗi nhánh của `if` phải cùng kiểu; trong Listing 3-2, kết quả của cả nhánh `if`
và nhánh `else` đều là số nguyên `i32`. Nếu các kiểu không khớp, như trong ví dụ sau,
chúng ta sẽ nhận lỗi:

<span class="filename">Tên file: src/main.rs</span>

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-31-arms-must-return-same-type/src/main.rs}}
```

Khi cố biên dịch mã này, chúng ta sẽ nhận lỗi. Các nhánh `if` và `else` có kiểu giá trị
không tương thích, và Rust chỉ ra chính xác nơi tìm thấy vấn đề trong chương trình:

```console
{{#include ../listings/ch03-common-programming-concepts/no-listing-31-arms-must-return-same-type/output.txt}}
```

Biểu thức trong khối `if` được tính ra một số nguyên, còn biểu thức trong khối `else`
được tính ra một chuỗi. Điều này không hoạt động, vì biến phải có một kiểu duy nhất, và
Rust cần biết chắc chắn tại thời điểm biên dịch biến `number` có kiểu gì. Biết kiểu của
`number` cho phép trình biên dịch xác minh kiểu đó hợp lệ ở mọi nơi chúng ta dùng
`number`. Rust sẽ không thể làm vậy nếu kiểu của `number` chỉ được xác định lúc chạy;
trình biên dịch sẽ phức tạp hơn và đưa ra ít đảm bảo hơn về mã nếu nó phải theo dõi
nhiều kiểu giả định cho bất kỳ biến nào.

### Lặp lại với vòng lặp {#repetition-with-loops}

Việc thực thi một khối mã nhiều lần thường rất hữu ích. Cho tác vụ này, Rust cung cấp
một số _vòng lặp (loop)_, sẽ chạy qua đoạn mã bên trong thân vòng lặp đến hết rồi bắt
đầu lại ngay từ đầu. Để thử nghiệm với vòng lặp, hãy tạo một dự án mới tên _loops_.

Rust có ba loại vòng lặp: `loop`, `while` và `for`. Hãy thử từng loại.

#### Lặp mã với `loop` {#repeating-code-with-loop}

Từ khóa `loop` bảo Rust thực thi một khối mã lặp đi lặp lại mãi mãi hoặc cho đến khi
bạn nói rõ cho nó dừng.

Ví dụ, hãy đổi file _src/main.rs_ trong thư mục _loops_ của bạn để trông như sau:

<span class="filename">Tên file: src/main.rs</span>

```rust,ignore
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-32-loop/src/main.rs}}
```

Khi chạy chương trình này, chúng ta sẽ thấy `again!` được in ra liên tục cho đến khi
chúng ta dừng chương trình thủ công. Hầu hết terminal hỗ trợ phím tắt
<kbd>ctrl</kbd>-<kbd>C</kbd> để ngắt một chương trình bị kẹt trong vòng lặp liên tục.
Hãy thử:

<!-- manual-regeneration
cd listings/ch03-common-programming-concepts/no-listing-32-loop
cargo run
CTRL-C
-->

```console
$ cargo run
   Compiling loops v0.1.0 (file:///projects/loops)
    Finished `dev` profile [unoptimized + debuginfo] target(s) in 0.08s
     Running `target/debug/loops`
again!
again!
again!
again!
^Cagain!
```

Ký hiệu `^C` biểu thị nơi bạn nhấn <kbd>ctrl</kbd>-<kbd>C</kbd>.

Bạn có thể thấy hoặc không thấy từ `again!` được in sau `^C`, tùy thuộc vào việc mã đang
ở đâu trong vòng lặp khi nó nhận tín hiệu ngắt.

May mắn là Rust cũng cung cấp một cách để thoát khỏi vòng lặp bằng mã. Bạn có thể đặt
từ khóa `break` trong vòng lặp để cho chương trình biết khi nào dừng thực thi vòng lặp.
Hãy nhớ rằng chúng ta đã làm điều này trong trò chơi đoán số ở mục [“Thoát sau khi đoán
đúng”][quitting-after-a-correct-guess]<!-- ignore --> của Chương 2 để thoát chương trình
khi người dùng thắng bằng cách đoán đúng số.

Chúng ta cũng đã dùng `continue` trong trò chơi đoán số, trong một vòng lặp nó bảo chương
trình bỏ qua mọi mã còn lại trong lần lặp hiện tại của vòng lặp và chuyển sang lần lặp
tiếp theo.

#### Trả về giá trị từ vòng lặp {#returning-values-from-loops}

Một trong những công dụng của `loop` là thử lại một thao tác mà bạn biết có thể thất bại,
chẳng hạn kiểm tra xem một thread đã hoàn thành công việc chưa. Bạn cũng có thể cần
truyền kết quả của thao tác đó ra khỏi vòng lặp cho phần còn lại của mã. Để làm điều
này, bạn có thể thêm giá trị muốn trả về sau biểu thức `break` dùng để dừng vòng lặp;
giá trị đó sẽ được trả ra khỏi vòng lặp để bạn có thể dùng, như trình bày ở đây:

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-33-return-value-from-loop/src/main.rs}}
```

Trước vòng lặp, chúng ta khai báo một biến tên `counter` và khởi tạo nó bằng `0`. Sau
đó, chúng ta khai báo một biến tên `result` để giữ giá trị trả về từ vòng lặp. Ở mỗi lần
lặp, chúng ta cộng `1` vào biến `counter`, rồi kiểm tra xem `counter` có bằng `10` hay
không. Khi bằng, chúng ta dùng từ khóa `break` với giá trị `counter * 2`. Sau vòng lặp,
chúng ta dùng dấu chấm phẩy để kết thúc câu lệnh gán giá trị cho `result`. Cuối cùng,
chúng ta in giá trị trong `result`, trong trường hợp này là `20`.

Bạn cũng có thể `return` từ bên trong một vòng lặp. Trong khi `break` chỉ thoát vòng lặp
hiện tại, `return` luôn thoát hàm hiện tại.

<!-- Old headings. Do not remove or links may break. -->
<a id="loop-labels-to-disambiguate-between-multiple-loops"></a>

#### Phân biệt bằng nhãn vòng lặp {#disambiguating-with-loop-labels}

Nếu bạn có các vòng lặp lồng nhau, `break` và `continue` áp dụng cho vòng lặp trong cùng
tại điểm đó. Bạn có thể tùy chọn chỉ định một _nhãn vòng lặp (loop label)_ trên một vòng
lặp mà sau đó bạn có thể dùng với `break` hoặc `continue` để chỉ định rằng các từ khóa đó
áp dụng cho vòng lặp được gắn nhãn thay vì vòng lặp trong cùng. Nhãn vòng lặp phải bắt
đầu bằng một dấu nháy đơn. Đây là ví dụ với hai vòng lặp lồng nhau:

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-32-5-loop-labels/src/main.rs}}
```

Vòng lặp ngoài có nhãn `'counting_up`, và nó sẽ đếm lên từ 0 đến 2. Vòng lặp trong không
có nhãn đếm xuống từ 10 đến 9. `break` đầu tiên không chỉ định nhãn sẽ chỉ thoát vòng lặp
trong. Câu lệnh `break 'counting_up;` sẽ thoát vòng lặp ngoài. Đoạn mã này in ra:

```console
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-32-5-loop-labels/output.txt}}
```

<!-- Old headings. Do not remove or links may break. -->
<a id="conditional-loops-with-while"></a>

#### Đơn giản hóa vòng lặp có điều kiện với while {#streamlining-conditional-loops-with-while}

Một chương trình thường cần đánh giá một điều kiện trong vòng lặp. Trong khi điều kiện là
`true`, vòng lặp chạy. Khi điều kiện không còn là `true`, chương trình gọi `break`, dừng
vòng lặp. Có thể cài đặt hành vi như vậy bằng cách kết hợp `loop`, `if`, `else` và
`break`; bạn có thể thử ngay trong một chương trình nếu muốn. Tuy nhiên, mẫu này phổ biến
đến mức Rust có sẵn một cấu trúc ngôn ngữ cho nó, gọi là vòng lặp `while`. Trong Listing
3-3, chúng ta dùng `while` để lặp chương trình ba lần, đếm ngược mỗi lần, rồi sau vòng lặp,
in một thông điệp và thoát.

<Listing number="3-3" file-name="src/main.rs" caption="Dùng vòng lặp `while` để chạy mã trong khi một điều kiện được tính ra `true`">

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/listing-03-03/src/main.rs}}
```

</Listing>

Cấu trúc này loại bỏ rất nhiều tầng lồng nhau vốn cần thiết nếu bạn dùng `loop`, `if`,
`else` và `break`, và nó rõ ràng hơn. Trong khi một điều kiện được tính ra `true`, mã
chạy; ngược lại, nó thoát vòng lặp.

#### Duyệt qua một collection với `for` {#looping-through-a-collection-with-for}

Bạn có thể chọn dùng cấu trúc `while` để lặp qua các phần tử của một collection, chẳng
hạn một array. Ví dụ, vòng lặp trong Listing 3-4 in từng phần tử trong array `a`.

<Listing number="3-4" file-name="src/main.rs" caption="Duyệt qua từng phần tử của một collection bằng vòng lặp `while`">

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/listing-03-04/src/main.rs}}
```

</Listing>

Ở đây, mã đếm tăng dần qua các phần tử trong array. Nó bắt đầu ở chỉ số `0` rồi lặp cho
đến khi đạt chỉ số cuối cùng trong array (tức là khi `index < 5` không còn là `true`).
Chạy mã này sẽ in mọi phần tử trong array:

```console
{{#include ../listings/ch03-common-programming-concepts/listing-03-04/output.txt}}
```

Cả năm giá trị của array đều xuất hiện trong terminal, như mong đợi. Dù `index` sẽ đạt
giá trị `5` ở một thời điểm nào đó, vòng lặp dừng thực thi trước khi cố lấy giá trị thứ
sáu từ array.

Tuy nhiên, cách tiếp cận này dễ gây lỗi; chúng ta có thể làm chương trình panic nếu giá
trị chỉ số hoặc điều kiện kiểm tra sai. Ví dụ, nếu bạn đổi định nghĩa của array `a` thành
bốn phần tử nhưng quên cập nhật điều kiện thành `while index < 4`, mã sẽ panic. Nó cũng
chậm, vì trình biên dịch thêm mã lúc chạy để thực hiện kiểm tra điều kiện xem chỉ số có
nằm trong giới hạn của array hay không ở mỗi lần lặp.

Là một giải pháp thay thế ngắn gọn hơn, bạn có thể dùng vòng lặp `for` và thực thi một
đoạn mã cho mỗi phần tử trong collection. Vòng lặp `for` trông giống mã trong Listing 3-5.

<Listing number="3-5" file-name="src/main.rs" caption="Duyệt qua từng phần tử của một collection bằng vòng lặp `for`">

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/listing-03-05/src/main.rs}}
```

</Listing>

Khi chạy mã này, chúng ta sẽ thấy cùng kết quả như trong Listing 3-4. Quan trọng hơn, giờ
chúng ta đã tăng độ an toàn của mã và loại bỏ khả năng có lỗi do đi quá phần cuối của
array hoặc không đi đủ xa và bỏ sót một số phần tử. Mã máy được tạo từ vòng lặp `for`
cũng có thể hiệu quả hơn vì chỉ số không cần được so sánh với độ dài array ở mỗi lần lặp.

Dùng vòng lặp `for`, bạn không cần nhớ sửa bất kỳ mã nào khác nếu bạn đổi số giá trị
trong array, như bạn sẽ phải làm với phương pháp dùng trong Listing 3-4.

Sự an toàn và ngắn gọn của vòng lặp `for` khiến chúng là cấu trúc vòng lặp được dùng phổ
biến nhất trong Rust. Ngay cả trong những tình huống bạn muốn chạy một đoạn mã một số
lần nhất định, như trong ví dụ đếm ngược dùng vòng lặp `while` ở Listing 3-3, hầu hết
Rustacean sẽ dùng vòng lặp `for`. Cách làm là dùng một `Range`, do thư viện chuẩn cung
cấp, sinh ra tất cả các số theo thứ tự bắt đầu từ một số và kết thúc trước một số khác.

Đây là hình dạng của ví dụ đếm ngược khi dùng vòng lặp `for` và một phương thức khác mà
chúng ta chưa nói đến, `rev`, để đảo ngược range:

<span class="filename">Tên file: src/main.rs</span>

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-34-for-range/src/main.rs}}
```

Đoạn mã này đẹp hơn một chút, phải không?

## Tóm tắt {#summary}

Bạn đã làm được! Đây là một chương khá dài: bạn đã học về biến, kiểu dữ liệu vô hướng và
phức hợp, hàm, chú thích, biểu thức `if` và vòng lặp! Để thực hành các khái niệm đã thảo
luận trong chương này, hãy thử xây dựng các chương trình làm những việc sau:

- Chuyển đổi nhiệt độ giữa độ Fahrenheit và độ Celsius.
- Sinh số Fibonacci thứ *n*.
- In lời bài hát mừng Giáng sinh “The Twelve Days of Christmas,” tận dụng sự lặp lại
  trong bài hát.

Khi bạn sẵn sàng đi tiếp, chúng ta sẽ nói về một khái niệm trong Rust mà thường _không_
tồn tại ở các ngôn ngữ lập trình khác: ownership.

[comparing-the-guess-to-the-secret-number]: ch02-00-guessing-game-tutorial.html#comparing-the-guess-to-the-secret-number
[quitting-after-a-correct-guess]: ch02-00-guessing-game-tutorial.html#quitting-after-a-correct-guess
