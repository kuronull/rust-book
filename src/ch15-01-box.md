## Dùng `Box<T>` để trỏ đến dữ liệu trên Heap {#using-box-to-point-to-data-on-the-heap}

Con trỏ thông minh đơn giản nhất là box, có kiểu được viết là `Box<T>`. _Box_ cho phép bạn lưu dữ liệu trên heap thay vì stack. Thứ còn lại trên stack là con trỏ tới dữ liệu heap. Hãy xem lại Chương 4 để ôn lại sự khác biệt giữa stack và heap.

Box không có chi phí hiệu năng, ngoài việc lưu dữ liệu của chúng trên heap thay vì trên stack. Nhưng chúng cũng không có nhiều khả năng bổ sung. Bạn sẽ dùng chúng thường xuyên nhất trong các tình huống sau:

- Khi bạn có một kiểu có kích thước không thể biết tại thời điểm biên dịch, và bạn muốn dùng một giá trị của kiểu đó trong một ngữ cảnh yêu cầu kích thước chính xác
- Khi bạn có một lượng lớn dữ liệu, và bạn muốn chuyển ownership nhưng đảm bảo dữ liệu sẽ không bị sao chép khi làm vậy
- Khi bạn muốn sở hữu một giá trị, và bạn chỉ quan tâm nó là một kiểu cài đặt một trait cụ thể thay vì là một kiểu cụ thể

Chúng ta sẽ minh họa tình huống đầu tiên trong [“Cho phép kiểu đệ quy với Box”](#enabling-recursive-types-with-boxes)<!-- ignore -->. Trong trường hợp thứ hai, chuyển ownership của một lượng lớn dữ liệu có thể mất nhiều thời gian vì dữ liệu bị sao chép quanh trên stack. Để cải thiện hiệu năng trong tình huống này, chúng ta có thể lưu lượng lớn dữ liệu trên heap trong một box. Khi đó, chỉ lượng nhỏ dữ liệu con trỏ được sao chép quanh trên stack, trong khi dữ liệu mà nó tham chiếu ở yên một chỗ trên heap. Trường hợp thứ ba được gọi là _trait object_, và [“Dùng Trait Object để trừu tượng hóa hành vi chung”][trait-objects]<!-- ignore --> ở Chương 18 dành riêng cho chủ đề đó. Vì vậy, những gì bạn học ở đây bạn sẽ áp dụng lại trong mục đó!

<!-- Old headings. Do not remove or links may break. -->

<a id="using-boxt-to-store-data-on-the-heap"></a>

### Lưu dữ liệu trên Heap {#storing-data-on-the-heap}

Trước khi thảo luận trường hợp sử dụng lưu trữ heap của `Box<T>`, chúng ta sẽ đề cập cú pháp và cách tương tác với các giá trị được lưu trong một `Box<T>`.

Listing 15-1 cho thấy cách dùng một box để lưu một giá trị `i32` trên heap.

<Listing number="15-1" file-name="src/main.rs" caption="Lưu một giá trị `i32` trên heap bằng một box">

```rust
{{#rustdoc_include ../listings/ch15-smart-pointers/listing-15-01/src/main.rs}}
```

</Listing>

Chúng ta định nghĩa biến `b` có giá trị là một `Box` trỏ đến giá trị `5`, được cấp phát trên heap. Chương trình này sẽ in `b = 5`; trong trường hợp này, chúng ta có thể truy cập dữ liệu trong box tương tự cách chúng ta làm nếu dữ liệu này nằm trên stack. Giống như bất kỳ giá trị có ownership nào, khi một box đi ra khỏi phạm vi, như `b` làm ở cuối `main`, nó sẽ bị giải phóng. Việc giải phóng diễn ra cho cả box (được lưu trên stack) và dữ liệu mà nó trỏ tới (được lưu trên heap).

Đặt một giá trị đơn lên heap không hữu ích lắm, nên bạn sẽ không dùng box riêng lẻ theo cách này thường xuyên. Có các giá trị như một `i32` đơn trên stack, nơi chúng được lưu theo mặc định, phù hợp hơn trong phần lớn các tình huống. Hãy xem một trường hợp mà box cho phép chúng ta định nghĩa các kiểu mà chúng ta sẽ không được phép định nghĩa nếu không có box.

### Cho phép kiểu đệ quy với Box {#enabling-recursive-types-with-boxes}

Một giá trị của _kiểu đệ quy (recursive type)_ có thể có một giá trị khác cùng kiểu là một phần của chính nó. Kiểu đệ quy đặt ra một vấn đề vì Rust cần biết tại thời điểm biên dịch một kiểu chiếm bao nhiêu không gian. Tuy nhiên, việc lồng nhau của các giá trị của kiểu đệ quy về lý thuyết có thể tiếp tục vô hạn, nên Rust không thể biết giá trị cần bao nhiêu không gian. Vì box có kích thước đã biết, chúng ta có thể cho phép kiểu đệ quy bằng cách chèn một box vào định nghĩa kiểu đệ quy.

Là ví dụ về một kiểu đệ quy, hãy khám phá cons list. Đây là một kiểu dữ liệu thường thấy trong các ngôn ngữ lập trình hàm. Kiểu cons list chúng ta sẽ định nghĩa đơn giản ngoại trừ phần đệ quy; do đó, các khái niệm trong ví dụ chúng ta sẽ làm việc sẽ hữu ích bất cứ khi nào bạn gặp các tình huống phức tạp hơn liên quan đến kiểu đệ quy.

<!-- Old headings. Do not remove or links may break. -->

<a id="more-information-about-the-cons-list"></a>

#### Tìm hiểu Cons List {#understanding-the-cons-list}

_Cons list_ là một cấu trúc dữ liệu đến từ ngôn ngữ lập trình Lisp và các phương ngữ của nó, được tạo thành từ các cặp lồng nhau, và là phiên bản Lisp của danh sách liên kết (linked list). Tên của nó đến từ hàm `cons` (viết tắt của _construct function_ - hàm xây dựng) trong Lisp xây dựng một cặp mới từ hai đối số của nó. Bằng cách gọi `cons` trên một cặp gồm một giá trị và một cặp khác, chúng ta có thể xây dựng các cons list được tạo từ các cặp đệ quy.

Ví dụ, đây là một biểu diễn mã giả của một cons list chứa danh sách `1, 2, 3` với mỗi cặp trong dấu ngoặc đơn:

```text
(1, (2, (3, Nil)))
```

Mỗi phần tử trong một cons list chứa hai thành phần: giá trị của phần tử hiện tại và của phần tử tiếp theo. Phần tử cuối cùng trong danh sách chỉ chứa một giá trị gọi là `Nil` mà không có phần tử tiếp theo. Một cons list được tạo ra bằng cách gọi đệ quy hàm `cons`. Tên chuẩn để chỉ trường hợp cơ sở của đệ quy là `Nil`. Lưu ý rằng điều này không giống khái niệm “null” hay “nil” đã thảo luận ở Chương 6, là một giá trị không hợp lệ hoặc vắng mặt.

Cons list không phải là một cấu trúc dữ liệu thường dùng trong Rust. Hầu hết thời gian khi bạn có một danh sách các phần tử trong Rust, `Vec<T>` là lựa chọn tốt hơn để dùng. Các kiểu dữ liệu đệ quy khác, phức tạp hơn _có_ hữu ích trong nhiều tình huống, nhưng bằng cách bắt đầu với cons list trong chương này, chúng ta có thể khám phá box cho phép chúng ta định nghĩa một kiểu dữ liệu đệ quy thế nào mà không bị phân tâm nhiều.

Listing 15-2 chứa định nghĩa enum cho một cons list. Lưu ý rằng mã này chưa biên dịch được, vì kiểu `List` không có kích thước đã biết, điều chúng ta sẽ minh họa.

<Listing number="15-2" file-name="src/main.rs" caption="Lần thử đầu tiên định nghĩa một enum để biểu diễn cấu trúc dữ liệu cons list các giá trị `i32`">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch15-smart-pointers/listing-15-02/src/main.rs:here}}
```

</Listing>

> Lưu ý: Chúng ta đang cài đặt một cons list chỉ chứa các giá trị `i32` cho mục đích của ví dụ này. Chúng ta có thể đã cài đặt nó bằng generic, như đã thảo luận ở Chương 10, để định nghĩa một kiểu cons list có thể lưu các giá trị thuộc bất kỳ kiểu nào.

Dùng kiểu `List` để lưu danh sách `1, 2, 3` sẽ trông như mã trong Listing 15-3.

<Listing number="15-3" file-name="src/main.rs" caption="Dùng enum `List` để lưu danh sách `1, 2, 3`">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch15-smart-pointers/listing-15-03/src/main.rs:here}}
```

</Listing>

Giá trị `Cons` đầu tiên chứa `1` và một giá trị `List` khác. Giá trị `List` này là một giá trị `Cons` khác chứa `2` và một giá trị `List` khác. Giá trị `List` này là thêm một giá trị `Cons` nữa chứa `3` và một giá trị `List`, cuối cùng là `Nil`, variant không đệ quy báo hiệu cuối danh sách.

Nếu cố biên dịch mã trong Listing 15-3, chúng ta nhận lỗi trong Listing 15-4.

<Listing number="15-4" caption="Lỗi chúng ta nhận khi cố định nghĩa một enum đệ quy">

```console
{{#include ../listings/ch15-smart-pointers/listing-15-03/output.txt}}
```

</Listing>

Lỗi cho thấy kiểu này “has infinite size” (có kích thước vô hạn). Lý do là chúng ta đã định nghĩa `List` với một variant đệ quy: nó chứa trực tiếp một giá trị khác của chính nó. Kết quả là, Rust không thể xác định cần bao nhiêu không gian để lưu một giá trị `List`. Hãy phân tích vì sao chúng ta nhận lỗi này. Đầu tiên, chúng ta sẽ xem Rust quyết định cần bao nhiêu không gian để lưu một giá trị của kiểu không đệ quy như thế nào.

#### Tính kích thước của kiểu không đệ quy {#computing-the-size-of-a-non-recursive-type}

Hãy nhớ enum `Message` chúng ta đã định nghĩa trong Listing 6-2 khi thảo luận định nghĩa enum ở Chương 6:

```rust
{{#rustdoc_include ../listings/ch06-enums-and-pattern-matching/listing-06-02/src/main.rs:here}}
```

Để xác định cần cấp phát bao nhiêu không gian cho một giá trị `Message`, Rust đi qua từng variant để xem variant nào cần nhiều không gian nhất. Rust thấy rằng `Message::Quit` không cần không gian nào, `Message::Move` cần đủ không gian để lưu hai giá trị `i32`, và cứ thế. Vì chỉ một variant sẽ được dùng, lượng không gian lớn nhất mà một giá trị `Message` sẽ cần là không gian nó cần để lưu variant lớn nhất trong các variant của nó.

Hãy đối chiếu điều này với những gì xảy ra khi Rust cố xác định một kiểu đệ quy như enum `List` trong Listing 15-2 cần bao nhiêu không gian. Trình biên dịch bắt đầu bằng cách xem variant `Cons`, chứa một giá trị kiểu `i32` và một giá trị kiểu `List`. Do đó, `Cons` cần một lượng không gian bằng kích thước của một `i32` cộng kích thước của một `List`. Để xác định kiểu `List` cần bao nhiêu bộ nhớ, trình biên dịch xem các variant, bắt đầu với variant `Cons`. Variant `Cons` chứa một giá trị kiểu `i32` và một giá trị kiểu `List`, và quá trình này tiếp tục vô hạn, như trong Hình 15-1.

<img alt="Một cons list vô hạn: một hình chữ nhật có nhãn 'Cons' được chia thành hai hình chữ nhật nhỏ hơn. Hình chữ nhật nhỏ đầu tiên giữ nhãn 'i32', và hình chữ nhật nhỏ thứ hai giữ nhãn 'Cons' và một phiên bản nhỏ hơn của hình chữ nhật 'Cons' bên ngoài. Các hình chữ nhật 'Cons' tiếp tục chứa các phiên bản ngày càng nhỏ hơn của chính chúng cho đến khi hình chữ nhật nhỏ nhất có kích thước vừa phải giữ một ký hiệu vô cực, cho biết sự lặp lại này tiếp diễn mãi mãi." src="img/trpl15-01.svg" class="center" style="width: 50%;" />

<span class="caption">Hình 15-1: Một `List` vô hạn gồm các variant `Cons` vô hạn</span>

<!-- Old headings. Do not remove or links may break. -->

<a id="using-boxt-to-get-a-recursive-type-with-a-known-size"></a>

#### Có được kiểu đệ quy với kích thước đã biết {#getting-a-recursive-type-with-a-known-size}

Vì Rust không thể xác định cần cấp phát bao nhiêu không gian cho các kiểu được định nghĩa đệ quy, trình biên dịch đưa ra lỗi với gợi ý hữu ích này:

<!-- manual-regeneration
after doing automatic regeneration, look at listings/ch15-smart-pointers/listing-15-03/output.txt and copy the relevant line
-->

```text
help: insert some indirection (e.g., a `Box`, `Rc`, or `&`) to break the cycle
  |
2 |     Cons(i32, Box<List>),
  |               ++++    +
```

Trong gợi ý này, _indirection_ (gián tiếp) nghĩa là thay vì lưu trực tiếp một giá trị, chúng ta nên đổi cấu trúc dữ liệu để lưu giá trị gián tiếp bằng cách lưu một con trỏ tới giá trị thay thế.

Vì `Box<T>` là một con trỏ, Rust luôn biết một `Box<T>` cần bao nhiêu không gian: kích thước của một con trỏ không thay đổi dựa trên lượng dữ liệu nó trỏ tới. Điều này nghĩa là chúng ta có thể đặt một `Box<T>` bên trong variant `Cons` thay vì trực tiếp một giá trị `List` khác. `Box<T>` sẽ trỏ đến giá trị `List` tiếp theo sẽ nằm trên heap thay vì bên trong variant `Cons`. Về mặt khái niệm, chúng ta vẫn có một danh sách, được tạo bằng các danh sách chứa các danh sách khác, nhưng cài đặt này giờ giống việc đặt các phần tử cạnh nhau hơn là bên trong nhau.

Chúng ta có thể đổi định nghĩa của enum `List` trong Listing 15-2 và cách dùng `List` trong Listing 15-3 thành mã trong Listing 15-5, sẽ biên dịch được.

<Listing number="15-5" file-name="src/main.rs" caption="Định nghĩa `List` dùng `Box<T>` để có kích thước đã biết">

```rust
{{#rustdoc_include ../listings/ch15-smart-pointers/listing-15-05/src/main.rs}}
```

</Listing>

Variant `Cons` cần kích thước của một `i32` cộng không gian để lưu dữ liệu con trỏ của box. Variant `Nil` không lưu giá trị nào, nên nó cần ít không gian trên stack hơn variant `Cons`. Giờ chúng ta biết rằng bất kỳ giá trị `List` nào sẽ chiếm kích thước của một `i32` cộng kích thước dữ liệu con trỏ của một box. Bằng cách dùng box, chúng ta đã phá vỡ chuỗi đệ quy vô hạn, nên trình biên dịch có thể xác định kích thước cần để lưu một giá trị `List`. Hình 15-2 cho thấy variant `Cons` giờ trông thế nào.

<img alt="Một hình chữ nhật có nhãn 'Cons' được chia thành hai hình chữ nhật nhỏ hơn. Hình chữ nhật nhỏ đầu tiên giữ nhãn 'i32', và hình chữ nhật nhỏ thứ hai giữ nhãn 'Box' với một hình chữ nhật bên trong chứa nhãn 'usize', biểu diễn kích thước hữu hạn của con trỏ của box." src="img/trpl15-02.svg" class="center" />

<span class="caption">Hình 15-2: Một `List` không có kích thước vô hạn, vì `Cons` chứa một `Box`</span>

Box chỉ cung cấp sự gián tiếp và cấp phát heap; chúng không có bất kỳ khả năng đặc biệt nào khác, như những khả năng chúng ta sẽ thấy ở các kiểu con trỏ thông minh khác. Chúng cũng không có chi phí hiệu năng mà các khả năng đặc biệt đó gây ra, nên chúng có thể hữu ích trong các trường hợp như cons list nơi sự gián tiếp là tính năng duy nhất chúng ta cần. Chúng ta sẽ xem thêm các trường hợp sử dụng box ở Chương 18.

Kiểu `Box<T>` là một con trỏ thông minh vì nó cài đặt trait `Deref`, cho phép các giá trị `Box<T>` được đối xử như tham chiếu. Khi một giá trị `Box<T>` đi ra khỏi phạm vi, dữ liệu heap mà box đang trỏ tới cũng được dọn dẹp nhờ cài đặt trait `Drop`. Hai trait này sẽ còn quan trọng hơn với chức năng do các kiểu con trỏ thông minh khác mà chúng ta sẽ thảo luận trong phần còn lại của chương này cung cấp. Hãy khám phá hai trait này chi tiết hơn.

[trait-objects]: ch18-02-trait-objects.html#using-trait-objects-to-abstract-over-shared-behavior
