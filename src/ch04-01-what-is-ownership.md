## Ownership là gì? {#what-is-ownership}

_Ownership_ là một tập quy tắc chi phối cách một chương trình Rust quản lý bộ nhớ.
Mọi chương trình đều phải quản lý cách chúng sử dụng bộ nhớ của máy tính khi chạy. Một
số ngôn ngữ có garbage collection, định kỳ tìm kiếm bộ nhớ không còn được dùng khi
chương trình chạy; ở các ngôn ngữ khác, lập trình viên phải cấp phát và giải phóng bộ
nhớ một cách tường minh. Rust dùng cách tiếp cận thứ ba: bộ nhớ được quản lý thông qua
một hệ thống ownership với một tập quy tắc mà trình biên dịch kiểm tra. Nếu bất kỳ quy
tắc nào bị vi phạm, chương trình sẽ không biên dịch được. Không tính năng nào của
ownership làm chậm chương trình của bạn khi nó đang chạy.

Vì ownership là một khái niệm mới với nhiều lập trình viên, nên cần một chút thời gian
để làm quen. Tin tốt là bạn càng có nhiều kinh nghiệm với Rust và các quy tắc của hệ
thống ownership, bạn sẽ càng thấy dễ dàng phát triển mã an toàn và hiệu quả một cách tự
nhiên. Hãy kiên trì!

Khi hiểu ownership, bạn sẽ có một nền tảng vững chắc để hiểu các tính năng làm nên sự
độc đáo của Rust. Trong chương này, bạn sẽ học ownership bằng cách làm qua một số ví dụ
tập trung vào một cấu trúc dữ liệu rất phổ biến: chuỗi (string).

> ### Stack và Heap
>
> Nhiều ngôn ngữ lập trình không yêu cầu bạn nghĩ về stack và heap thường xuyên. Nhưng
> trong một ngôn ngữ lập trình hệ thống như Rust, việc một giá trị nằm trên stack hay
> heap ảnh hưởng đến cách ngôn ngữ hoạt động và lý do bạn phải đưa ra một số quyết
> định nhất định. Các phần của ownership sẽ được mô tả liên quan đến stack và heap ở
> phần sau của chương này, nên đây là một giải thích ngắn để chuẩn bị.
>
> Cả stack và heap đều là các phần của bộ nhớ có sẵn cho mã của bạn dùng lúc chạy,
> nhưng chúng được cấu trúc theo những cách khác nhau. Stack lưu các giá trị theo thứ tự
> nó nhận được và xóa các giá trị theo thứ tự ngược lại. Điều này được gọi là _vào sau,
> ra trước (last in, first out - LIFO)_. Hãy hình dung một chồng đĩa: khi bạn thêm đĩa,
> bạn đặt chúng lên đỉnh chồng, và khi cần một cái đĩa, bạn lấy một cái từ trên đỉnh.
> Thêm hoặc lấy đĩa từ giữa hay đáy sẽ không hiệu quả! Việc thêm dữ liệu được gọi là
> _đẩy lên stack (pushing onto the stack)_, và việc xóa dữ liệu được gọi là _lấy ra khỏi
> stack (popping off the stack)_. Mọi dữ liệu lưu trên stack đều phải có kích thước đã
> biết và cố định. Dữ liệu có kích thước không biết tại thời điểm biên dịch hoặc có kích
> thước có thể thay đổi phải được lưu trên heap.
>
> Heap kém tổ chức hơn: khi bạn đặt dữ liệu lên heap, bạn yêu cầu một lượng không gian
> nhất định. Bộ cấp phát bộ nhớ (memory allocator) tìm một chỗ trống trong heap đủ lớn,
> đánh dấu nó là đang được dùng, và trả về một _con trỏ (pointer)_, là địa chỉ của vị trí
> đó. Quá trình này được gọi là _cấp phát trên heap (allocating on the heap)_ và đôi khi
> được viết tắt là _cấp phát (allocating)_ (việc đẩy giá trị lên stack không được coi là
> cấp phát). Vì con trỏ trỏ tới heap có kích thước đã biết và cố định, bạn có thể lưu con
> trỏ trên stack, nhưng khi muốn có dữ liệu thực, bạn phải lần theo con trỏ. Hãy hình
> dung việc được xếp chỗ ngồi tại một nhà hàng. Khi bước vào, bạn nói số người trong
> nhóm, và người đón khách tìm một bàn trống đủ chỗ cho mọi người rồi dẫn bạn đến đó.
> Nếu ai đó trong nhóm đến muộn, họ có thể hỏi bạn đã được xếp ngồi ở đâu để tìm bạn.
>
> Đẩy lên stack nhanh hơn cấp phát trên heap vì bộ cấp phát không bao giờ phải tìm chỗ
> để lưu dữ liệu mới; vị trí đó luôn ở đỉnh stack. So sánh ra, cấp phát không gian trên
> heap đòi hỏi nhiều công việc hơn vì bộ cấp phát trước hết phải tìm một không gian đủ
> lớn để chứa dữ liệu, rồi thực hiện việc ghi sổ để chuẩn bị cho lần cấp phát tiếp theo.
>
> Truy cập dữ liệu trong heap nhìn chung chậm hơn truy cập dữ liệu trên stack vì bạn
> phải lần theo con trỏ để đến đó. Các bộ xử lý hiện đại nhanh hơn nếu chúng nhảy
> lòng vòng trong bộ nhớ ít hơn. Tiếp tục phép so sánh, hãy xét một nhân viên phục vụ
> trong nhà hàng đang nhận món từ nhiều bàn. Hiệu quả nhất là lấy hết các món của một
> bàn trước khi chuyển sang bàn tiếp theo. Nhận món từ bàn A, rồi từ bàn B, rồi lại từ
> bàn A, rồi lại từ bàn B sẽ là một quá trình chậm hơn nhiều. Tương tự, một bộ xử lý
> thường làm việc tốt hơn nếu nó làm việc với dữ liệu gần các dữ liệu khác (như trên
> stack) thay vì ở xa hơn (như có thể xảy ra trên heap).
>
> Khi mã của bạn gọi một hàm, các giá trị được truyền vào hàm (bao gồm, có thể, các con
> trỏ tới dữ liệu trên heap) và các biến cục bộ của hàm được đẩy lên stack. Khi hàm kết
> thúc, các giá trị đó được lấy ra khỏi stack.
>
> Theo dõi phần nào của mã đang dùng dữ liệu nào trên heap, giảm thiểu lượng dữ liệu
> trùng lặp trên heap, và dọn dẹp dữ liệu không dùng trên heap để bạn không hết không
> gian đều là những vấn đề mà ownership giải quyết. Khi hiểu ownership, bạn sẽ không
> cần nghĩ về stack và heap thường xuyên nữa. Nhưng biết rằng mục đích chính của
> ownership là quản lý dữ liệu heap có thể giúp giải thích tại sao nó hoạt động theo
> cách như vậy.

### Các quy tắc của Ownership {#ownership-rules}

Trước tiên, hãy xem các quy tắc của ownership. Hãy ghi nhớ những quy tắc này khi chúng
ta làm qua các ví dụ minh họa chúng:

- Mỗi giá trị trong Rust có một _chủ sở hữu (owner)_.
- Tại một thời điểm chỉ có thể có một owner.
- Khi owner ra khỏi phạm vi (scope), giá trị sẽ bị hủy (drop).

### Phạm vi của biến {#variable-scope}

Giờ chúng ta đã qua phần cú pháp cơ bản của Rust, chúng ta sẽ không đưa toàn bộ mã `fn
main() {` vào các ví dụ nữa, vì vậy nếu bạn làm theo, hãy nhớ tự đặt các ví dụ sau vào
bên trong một hàm `main`. Nhờ đó, các ví dụ của chúng ta sẽ ngắn gọn hơn một chút, cho
phép chúng ta tập trung vào các chi tiết thực sự thay vì mã khuôn mẫu.

Là ví dụ đầu tiên về ownership, chúng ta sẽ xem phạm vi của một số biến. Một _phạm vi
(scope)_ là khoảng trong chương trình mà một mục có hiệu lực. Hãy xét biến sau:

```rust
let s = "hello";
```

Biến `s` tham chiếu đến một string literal, trong đó giá trị của chuỗi được viết cứng
vào văn bản của chương trình. Biến có hiệu lực từ điểm nó được khai báo cho đến hết phạm
vi hiện tại. Listing 4-1 cho thấy một chương trình với các chú thích đánh dấu nơi biến `s`
có hiệu lực.

<Listing number="4-1" caption="Một biến và phạm vi mà nó có hiệu lực">

```rust
{{#rustdoc_include ../listings/ch04-understanding-ownership/listing-04-01/src/main.rs:here}}
```

</Listing>

Nói cách khác, có hai thời điểm quan trọng ở đây:

- Khi `s` đi _vào_ phạm vi, nó có hiệu lực.
- Nó vẫn có hiệu lực cho đến khi nó đi _ra khỏi_ phạm vi.

Đến đây, mối quan hệ giữa phạm vi và thời điểm biến có hiệu lực tương tự như ở các ngôn
ngữ lập trình khác. Giờ chúng ta sẽ xây dựng tiếp trên sự hiểu biết này bằng cách giới
thiệu kiểu `String`.

### Kiểu `String` {#the-string-type}

Để minh họa các quy tắc của ownership, chúng ta cần một kiểu dữ liệu phức tạp hơn những
kiểu đã đề cập trong mục [“Kiểu dữ liệu”][data-types]<!-- ignore --> của Chương 3. Các
kiểu đã đề cập trước đó có kích thước đã biết, có thể được lưu trên stack và lấy ra khỏi
stack khi phạm vi của chúng kết thúc, và có thể được sao chép nhanh chóng và đơn giản để
tạo một thể hiện mới độc lập nếu một phần khác của mã cần dùng cùng giá trị trong một
phạm vi khác. Nhưng chúng ta muốn xem dữ liệu được lưu trên heap và khám phá cách Rust
biết khi nào dọn dẹp dữ liệu đó, và kiểu `String` là một ví dụ tuyệt vời.

Chúng ta sẽ tập trung vào các phần của `String` liên quan đến ownership. Những khía cạnh
này cũng áp dụng cho các kiểu dữ liệu phức tạp khác, dù do thư viện chuẩn cung cấp hay do
bạn tạo ra. Chúng ta sẽ thảo luận các khía cạnh không liên quan đến ownership của
`String` trong [Chương 8][ch8]<!-- ignore -->.

Chúng ta đã thấy string literal, trong đó một giá trị chuỗi được viết cứng vào chương
trình. String literal rất tiện, nhưng chúng không phù hợp với mọi tình huống mà chúng ta
có thể muốn dùng văn bản. Một lý do là chúng bất biến. Lý do khác là không phải mọi giá
trị chuỗi đều có thể được biết khi chúng ta viết mã: Chẳng hạn, nếu chúng ta muốn nhận đầu
vào từ người dùng và lưu nó thì sao? Chính cho những tình huống này mà Rust có kiểu
`String`. Kiểu này quản lý dữ liệu được cấp phát trên heap và do đó có thể lưu một lượng
văn bản mà chúng ta không biết tại thời điểm biên dịch. Bạn có thể tạo một `String` từ
một string literal bằng hàm `from`, như sau:

```rust
let s = String::from("hello");
```

Toán tử hai dấu hai chấm `::` cho phép chúng ta đặt hàm `from` cụ thể này vào không gian
tên của kiểu `String` thay vì dùng một cái tên nào đó như `string_from`. Chúng ta sẽ thảo
luận thêm về cú pháp này trong mục [“Phương thức”][methods]<!-- ignore --> của Chương
5, và khi nói về không gian tên với module trong [“Đường dẫn để tham chiếu đến một mục
trong cây Module”][paths-module-tree]<!-- ignore --> ở Chương 7.

Loại chuỗi này _có thể_ bị thay đổi:

```rust
{{#rustdoc_include ../listings/ch04-understanding-ownership/no-listing-01-can-mutate-string/src/main.rs:here}}
```

Vậy sự khác biệt ở đây là gì? Tại sao `String` có thể bị thay đổi còn literal thì không?
Sự khác biệt nằm ở cách hai kiểu này xử lý bộ nhớ.

### Bộ nhớ và cấp phát {#memory-and-allocation}

Trong trường hợp string literal, chúng ta biết nội dung tại thời điểm biên dịch, nên văn
bản được viết cứng thẳng vào file thực thi cuối cùng. Đó là lý do string literal nhanh và
hiệu quả. Nhưng những đặc tính này chỉ đến từ tính bất biến của string literal. Đáng tiếc
là chúng ta không thể đặt một khối bộ nhớ vào file nhị phân cho mỗi đoạn văn bản có kích
thước không biết tại thời điểm biên dịch và kích thước có thể thay đổi trong khi chạy
chương trình.

Với kiểu `String`, để hỗ trợ một đoạn văn bản khả biến và có thể mở rộng, chúng ta cần
cấp phát một lượng bộ nhớ trên heap, không biết tại thời điểm biên dịch, để chứa nội
dung. Điều này có nghĩa là:

- Bộ nhớ phải được yêu cầu từ bộ cấp phát bộ nhớ lúc chạy.
- Chúng ta cần một cách để trả bộ nhớ này lại cho bộ cấp phát khi dùng xong `String`.

Phần đầu tiên do chúng ta làm: khi chúng ta gọi `String::from`, phần cài đặt của nó yêu
cầu bộ nhớ nó cần. Điều này khá phổ biến ở mọi ngôn ngữ lập trình.

Tuy nhiên, phần thứ hai thì khác. Ở các ngôn ngữ có _garbage collector (GC)_, GC theo dõi
và dọn dẹp bộ nhớ không còn được dùng, và chúng ta không cần nghĩ về nó. Ở hầu hết các
ngôn ngữ không có GC, trách nhiệm của chúng ta là nhận biết khi nào bộ nhớ không còn được
dùng và gọi mã để giải phóng nó một cách tường minh, giống như khi chúng ta yêu cầu nó.
Làm việc này đúng cách từ trước đến nay là một bài toán lập trình khó. Nếu quên, chúng ta
sẽ lãng phí bộ nhớ. Nếu làm quá sớm, chúng ta sẽ có một biến không hợp lệ. Nếu làm hai
lần, đó cũng là một lỗi. Chúng ta cần ghép đúng một `allocate` với đúng một `free`.

Rust đi theo một con đường khác: bộ nhớ được tự động trả lại khi biến sở hữu nó đi ra
khỏi phạm vi. Đây là một phiên bản của ví dụ phạm vi từ Listing 4-1 dùng `String` thay
vì string literal:

```rust
{{#rustdoc_include ../listings/ch04-understanding-ownership/no-listing-02-string-scope/src/main.rs:here}}
```

Có một điểm tự nhiên mà tại đó chúng ta có thể trả bộ nhớ mà `String` cần cho bộ cấp
phát: khi `s` đi ra khỏi phạm vi. Khi một biến đi ra khỏi phạm vi, Rust gọi một hàm đặc
biệt cho chúng ta. Hàm này được gọi là `drop`, và đó là nơi tác giả của `String` có thể
đặt mã để trả lại bộ nhớ. Rust gọi `drop` tự động tại dấu ngoặc nhọn đóng.

> Lưu ý: Trong C++, mẫu thiết kế giải phóng tài nguyên ở cuối vòng đời của một mục này
> đôi khi được gọi là _Resource Acquisition Is Initialization (RAII)_. Hàm `drop` trong
> Rust sẽ quen thuộc với bạn nếu bạn đã dùng các mẫu RAII.

Mẫu này có tác động sâu sắc đến cách mã Rust được viết. Bây giờ nó có vẻ đơn giản, nhưng
hành vi của mã có thể không như mong đợi trong những tình huống phức tạp hơn khi chúng ta
muốn có nhiều biến dùng dữ liệu mà chúng ta đã cấp phát trên heap. Hãy khám phá một số
tình huống đó ngay bây giờ.

<!-- Old headings. Do not remove or links may break. -->

<a id="ways-variables-and-data-interact-move"></a>

#### Biến và dữ liệu tương tác bằng Move {#variables-and-data-interacting-with-move}

Nhiều biến có thể tương tác với cùng một dữ liệu theo những cách khác nhau trong Rust.
Listing 4-2 cho thấy một ví dụ dùng số nguyên.

<Listing number="4-2" caption="Gán giá trị số nguyên của biến `x` cho `y`">

```rust
{{#rustdoc_include ../listings/ch04-understanding-ownership/listing-04-02/src/main.rs:here}}
```

</Listing>

Chúng ta có thể đoán được nó đang làm gì: “Gắn giá trị `5` với `x`; sau đó, tạo một bản
sao của giá trị trong `x` và gắn nó với `y`.” Giờ chúng ta có hai biến, `x` và `y`, và cả
hai đều bằng `5`. Đây đúng là điều đang xảy ra, vì số nguyên là các giá trị đơn giản với
kích thước đã biết và cố định, và hai giá trị `5` này được đẩy lên stack.

Bây giờ hãy xem phiên bản `String`:

```rust
{{#rustdoc_include ../listings/ch04-understanding-ownership/no-listing-03-string-move/src/main.rs:here}}
```

Trông rất giống nhau, nên chúng ta có thể cho rằng cách nó hoạt động cũng sẽ giống: tức
là dòng thứ hai sẽ tạo một bản sao của giá trị trong `s1` và gắn nó với `s2`. Nhưng điều
này không hoàn toàn xảy ra như vậy.

Hãy xem Hình 4-1 để thấy điều gì đang xảy ra với `String` ở bên dưới. Một `String` được
tạo thành từ ba phần, hiển thị ở bên trái: một con trỏ tới vùng nhớ chứa nội dung của
chuỗi, một độ dài (length) và một dung lượng (capacity). Nhóm dữ liệu này được lưu trên
stack. Bên phải là vùng nhớ trên heap chứa nội dung.

<img alt="Hai bảng: bảng thứ nhất chứa biểu diễn của s1 trên stack, gồm độ dài (5),
dung lượng (5), và một con trỏ tới giá trị đầu tiên trong bảng thứ hai. Bảng thứ hai chứa
biểu diễn của dữ liệu chuỗi trên heap, từng byte một." src="img/trpl04-01.svg"
class="center" style="width: 50%;" />

<span class="caption">Hình 4-1: Biểu diễn trong bộ nhớ của một `String` chứa giá trị
`"hello"` được gắn với `s1`</span>

Độ dài là lượng bộ nhớ, tính bằng byte, mà nội dung của `String` hiện đang dùng. Dung
lượng là tổng lượng bộ nhớ, tính bằng byte, mà `String` đã nhận từ bộ cấp phát. Sự khác
biệt giữa độ dài và dung lượng có ý nghĩa, nhưng không phải trong ngữ cảnh này, nên hiện
giờ có thể bỏ qua dung lượng.

Khi chúng ta gán `s1` cho `s2`, dữ liệu `String` được sao chép, nghĩa là chúng ta sao chép
con trỏ, độ dài và dung lượng nằm trên stack. Chúng ta không sao chép dữ liệu trên heap
mà con trỏ tham chiếu đến. Nói cách khác, biểu diễn dữ liệu trong bộ nhớ trông như Hình
4-2.

<img alt="Ba bảng: các bảng s1 và s2 biểu diễn lần lượt các chuỗi đó trên stack, và cả
hai đều trỏ đến cùng một dữ liệu chuỗi trên heap." src="img/trpl04-02.svg" class="center"
style="width: 50%;" />

<span class="caption">Hình 4-2: Biểu diễn trong bộ nhớ của biến `s2` có bản sao của con
trỏ, độ dài và dung lượng của `s1`</span>

Biểu diễn này _không_ giống Hình 4-3, đó là hình dạng của bộ nhớ nếu Rust sao chép cả dữ
liệu heap. Nếu Rust làm vậy, thao tác `s2 = s1` có thể rất tốn kém về hiệu năng lúc chạy
nếu dữ liệu trên heap lớn.

<img alt="Bốn bảng: hai bảng biểu diễn dữ liệu stack của s1 và s2, và mỗi bảng trỏ đến
bản sao dữ liệu chuỗi riêng của nó trên heap." src="img/trpl04-03.svg" class="center"
style="width: 50%;" />

<span class="caption">Hình 4-3: Một khả năng khác về việc `s2 = s1` có thể làm nếu Rust
sao chép cả dữ liệu heap</span>

Trước đó, chúng ta đã nói rằng khi một biến đi ra khỏi phạm vi, Rust tự động gọi hàm
`drop` và dọn dẹp bộ nhớ heap của biến đó. Nhưng Hình 4-2 cho thấy cả hai con trỏ dữ liệu
đều trỏ đến cùng một vị trí. Đây là một vấn đề: khi `s2` và `s1` đi ra khỏi phạm vi, cả
hai sẽ cố giải phóng cùng một vùng nhớ. Đây được gọi là lỗi _double free_ và là một trong
những lỗi an toàn bộ nhớ mà chúng ta đã đề cập trước đó. Giải phóng bộ nhớ hai lần có thể
dẫn đến hỏng bộ nhớ, điều có thể dẫn đến các lỗ hổng bảo mật.

Để đảm bảo an toàn bộ nhớ, sau dòng `let s2 = s1;`, Rust coi `s1` là không còn hợp lệ.
Do đó, Rust không cần giải phóng gì khi `s1` đi ra khỏi phạm vi. Hãy xem điều gì xảy ra
khi bạn thử dùng `s1` sau khi `s2` được tạo; nó sẽ không hoạt động:

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch04-understanding-ownership/no-listing-04-cant-use-after-move/src/main.rs:here}}
```

Bạn sẽ nhận một lỗi như thế này vì Rust ngăn bạn dùng tham chiếu đã bị vô hiệu hóa:

```console
{{#include ../listings/ch04-understanding-ownership/no-listing-04-cant-use-after-move/output.txt}}
```

Nếu bạn từng nghe các thuật ngữ _sao chép nông (shallow copy)_ và _sao chép sâu (deep
copy)_ khi làm việc với các ngôn ngữ khác, khái niệm sao chép con trỏ, độ dài và dung
lượng mà không sao chép dữ liệu nghe có vẻ như tạo một bản sao nông. Nhưng vì Rust cũng
vô hiệu hóa biến đầu tiên, thay vì được gọi là sao chép nông, nó được gọi là _move_ (di
chuyển). Trong ví dụ này, chúng ta sẽ nói `s1` đã bị _move_ vào `s2`. Vậy, điều thực sự
xảy ra được trình bày trong Hình 4-4.

<img alt="Ba bảng: các bảng s1 và s2 biểu diễn lần lượt các chuỗi đó trên stack, và cả
hai đều trỏ đến cùng một dữ liệu chuỗi trên heap. Bảng s1 bị làm mờ vì s1 không còn hợp
lệ; chỉ s2 có thể được dùng để truy cập dữ liệu heap." src="img/trpl04-04.svg"
class="center" style="width: 50%;" />

<span class="caption">Hình 4-4: Biểu diễn trong bộ nhớ sau khi `s1` bị vô hiệu hóa</span>

Vậy là giải quyết được vấn đề của chúng ta! Chỉ với `s2` hợp lệ, khi nó đi ra khỏi phạm
vi thì chỉ mình nó giải phóng bộ nhớ, và thế là xong.

Ngoài ra, có một lựa chọn thiết kế được ngụ ý ở đây: Rust sẽ không bao giờ tự động tạo
các bản sao “sâu” của dữ liệu của bạn. Do đó, bất kỳ việc sao chép _tự động_ nào cũng có
thể được giả định là rẻ về hiệu năng lúc chạy.

#### Phạm vi và phép gán {#scope-and-assignment}

Điều ngược lại cũng đúng với mối quan hệ giữa phạm vi, ownership và việc bộ nhớ được giải
phóng thông qua hàm `drop`. Khi bạn gán một giá trị hoàn toàn mới cho một biến đã tồn
tại, Rust sẽ gọi `drop` và giải phóng bộ nhớ của giá trị gốc ngay lập tức. Hãy xét đoạn
mã này, chẳng hạn:

```rust
{{#rustdoc_include ../listings/ch04-understanding-ownership/no-listing-04b-replacement-drop/src/main.rs:here}}
```

Ban đầu chúng ta khai báo một biến `s` và gắn nó với một `String` có giá trị `"hello"`.
Sau đó, chúng ta ngay lập tức tạo một `String` mới với giá trị `"ahoy"` và gán nó cho
`s`. Lúc này, không còn gì tham chiếu đến giá trị gốc trên heap. Hình 4-5 minh họa dữ
liệu stack và heap lúc này:

<img alt="Một bảng biểu diễn giá trị chuỗi trên stack, trỏ đến phần dữ liệu chuỗi thứ
hai (ahoy) trên heap, với dữ liệu chuỗi gốc (hello) bị làm mờ vì không còn truy cập được
nữa." src="img/trpl04-05.svg" class="center" style="width: 50%;" />

<span class="caption">Hình 4-5: Biểu diễn trong bộ nhớ sau khi giá trị ban đầu bị thay thế
hoàn toàn</span>

Do đó chuỗi gốc ngay lập tức đi ra khỏi phạm vi. Rust sẽ chạy hàm `drop` trên nó và bộ nhớ
của nó sẽ được giải phóng ngay. Khi chúng ta in giá trị ở cuối, nó sẽ là `"ahoy, world!"`.

<!-- Old headings. Do not remove or links may break. -->

<a id="ways-variables-and-data-interact-clone"></a>

#### Biến và dữ liệu tương tác bằng Clone {#variables-and-data-interacting-with-clone}

Nếu chúng ta _thực sự_ muốn sao chép sâu dữ liệu heap của `String`, không chỉ dữ liệu
stack, chúng ta có thể dùng một phương thức phổ biến tên `clone`. Chúng ta sẽ thảo luận
cú pháp phương thức ở Chương 5, nhưng vì phương thức là một tính năng phổ biến ở nhiều
ngôn ngữ lập trình, có lẽ bạn đã từng thấy chúng.

Đây là một ví dụ về phương thức `clone` trong thực tế:

```rust
{{#rustdoc_include ../listings/ch04-understanding-ownership/no-listing-05-clone/src/main.rs:here}}
```

Mã này chạy tốt và tạo ra một cách tường minh hành vi được thể hiện trong Hình 4-3, nơi dữ
liệu heap _được_ sao chép.

Khi bạn thấy một lời gọi `clone`, bạn biết rằng một đoạn mã tùy ý đang được thực thi và
đoạn mã đó có thể tốn kém. Đó là một dấu hiệu trực quan cho thấy có điều gì đó khác biệt
đang diễn ra.

#### Dữ liệu chỉ có trên stack: Copy {#stack-only-data-copy}

Có một nếp nhăn khác mà chúng ta chưa nói đến. Đoạn mã dùng số nguyên này—một phần của nó
đã được trình bày trong Listing 4-2—chạy được và hợp lệ:

```rust
{{#rustdoc_include ../listings/ch04-understanding-ownership/no-listing-06-copy/src/main.rs:here}}
```

Nhưng đoạn mã này có vẻ mâu thuẫn với những gì chúng ta vừa học: Chúng ta không gọi
`clone`, nhưng `x` vẫn hợp lệ và không bị move vào `y`.

Lý do là các kiểu như số nguyên có kích thước đã biết tại thời điểm biên dịch được lưu
hoàn toàn trên stack, nên việc tạo bản sao của các giá trị thực rất nhanh. Điều đó có
nghĩa là không có lý do gì chúng ta muốn ngăn `x` còn hợp lệ sau khi tạo biến `y`. Nói
cách khác, ở đây không có sự khác biệt giữa sao chép sâu và nông, nên gọi `clone` sẽ không
làm gì khác với việc sao chép nông thông thường, và chúng ta có thể bỏ nó đi.

Rust có một chú thích đặc biệt gọi là trait `Copy` mà chúng ta có thể đặt trên các kiểu
được lưu trên stack, như số nguyên (chúng ta sẽ nói thêm về trait ở [Chương
10][traits]<!-- ignore -->). Nếu một kiểu cài đặt trait `Copy`, các biến dùng nó không bị
move, mà thay vào đó được sao chép một cách đơn giản, khiến chúng vẫn hợp lệ sau khi gán
cho biến khác.

Rust sẽ không cho phép chúng ta chú thích một kiểu bằng `Copy` nếu kiểu đó, hoặc bất kỳ
phần nào của nó, đã cài đặt trait `Drop`. Nếu kiểu cần một điều gì đó đặc biệt xảy ra khi
giá trị đi ra khỏi phạm vi và chúng ta thêm chú thích `Copy` cho kiểu đó, chúng ta sẽ nhận
lỗi lúc biên dịch. Để tìm hiểu cách thêm chú thích `Copy` vào kiểu của bạn để cài đặt
trait, xem [“Các Trait có thể derive”][derivable-traits]<!-- ignore --> ở Phụ lục C.

Vậy những kiểu nào cài đặt trait `Copy`? Bạn có thể kiểm tra tài liệu của kiểu đó để chắc
chắn, nhưng theo quy tắc chung, bất kỳ nhóm giá trị vô hướng đơn giản nào cũng có thể cài
đặt `Copy`, và không thứ gì đòi hỏi cấp phát hoặc là một dạng tài nguyên nào đó có thể cài
đặt `Copy`. Đây là một số kiểu cài đặt `Copy`:

- Tất cả các kiểu số nguyên, như `u32`.
- Kiểu Boolean, `bool`, với các giá trị `true` và `false`.
- Tất cả các kiểu dấu phẩy động, như `f64`.
- Kiểu ký tự, `char`.
- Tuple, nếu chúng chỉ chứa các kiểu cũng cài đặt `Copy`. Ví dụ, `(i32, i32)` cài đặt
  `Copy`, nhưng `(i32, String)` thì không.

### Ownership và hàm {#ownership-and-functions}

Cơ chế truyền một giá trị vào hàm tương tự như khi gán một giá trị cho biến. Truyền một
biến vào hàm sẽ move hoặc copy, giống như phép gán. Listing 4-3 có một ví dụ với một số
chú thích cho thấy nơi các biến đi vào và ra khỏi phạm vi.

<Listing number="4-3" file-name="src/main.rs" caption="Các hàm với ownership và phạm vi được chú thích">

```rust
{{#rustdoc_include ../listings/ch04-understanding-ownership/listing-04-03/src/main.rs}}
```

</Listing>

Nếu chúng ta cố dùng `s` sau lời gọi `takes_ownership`, Rust sẽ báo lỗi lúc biên dịch. Các
bước kiểm tra tĩnh này bảo vệ chúng ta khỏi sai sót. Hãy thử thêm mã vào `main` dùng `s`
và `x` để xem bạn có thể dùng chúng ở đâu và các quy tắc ownership ngăn bạn làm vậy ở
đâu.

### Giá trị trả về và phạm vi {#return-values-and-scope}

Việc trả về giá trị cũng có thể chuyển ownership. Listing 4-4 cho thấy một ví dụ về một
hàm trả về một giá trị nào đó, với các chú thích tương tự như trong Listing 4-3.

<Listing number="4-4" file-name="src/main.rs" caption="Chuyển ownership của các giá trị trả về">

```rust
{{#rustdoc_include ../listings/ch04-understanding-ownership/listing-04-04/src/main.rs}}
```

</Listing>

Ownership của một biến luôn theo cùng một mẫu: gán một giá trị cho biến khác sẽ move nó.
Khi một biến chứa dữ liệu trên heap đi ra khỏi phạm vi, giá trị sẽ được dọn dẹp bởi `drop`
trừ khi ownership của dữ liệu đã được move sang biến khác.

Dù cách này hoạt động, việc nhận ownership rồi trả lại ownership với mọi hàm hơi tẻ nhạt.
Nếu chúng ta muốn cho một hàm dùng một giá trị nhưng không nhận ownership thì sao? Thật
khó chịu khi bất cứ thứ gì chúng ta truyền vào cũng cần được truyền trả lại nếu chúng ta
muốn dùng lại nó, ngoài bất kỳ dữ liệu nào là kết quả từ thân hàm mà chúng ta cũng có thể
muốn trả về.

Rust cho phép chúng ta trả về nhiều giá trị bằng tuple, như trong Listing 4-5.

<Listing number="4-5" file-name="src/main.rs" caption="Trả lại ownership của các tham số">

```rust
{{#rustdoc_include ../listings/ch04-understanding-ownership/listing-04-05/src/main.rs}}
```

</Listing>

Nhưng như vậy là quá rườm rà và tốn nhiều công sức cho một khái niệm vốn nên phổ biến. May
mắn cho chúng ta, Rust có một tính năng để dùng một giá trị mà không chuyển ownership:
tham chiếu (reference).

[data-types]: ch03-02-data-types.html#data-types
[ch8]: ch08-02-strings.html
[traits]: ch10-02-traits.html
[derivable-traits]: appendix-03-derivable-traits.html
[methods]: ch05-03-method-syntax.html#methods
[paths-module-tree]: ch07-03-paths-for-referring-to-an-item-in-the-module-tree.html
