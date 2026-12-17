<!-- Old headings. Do not remove or links may break. -->

<a id="using-trait-objects-that-allow-for-values-of-different-types"></a>

## Dùng Trait Object để trừu tượng hóa hành vi chung {#using-trait-objects-to-abstract-over-shared-behavior}

Ở Chương 8, chúng ta đã đề cập rằng một hạn chế của vector là chúng chỉ có thể lưu các phần tử thuộc một kiểu. Chúng ta đã tạo một cách giải quyết trong Listing 8-9 nơi chúng ta định nghĩa một enum `SpreadsheetCell` có các variant để chứa số nguyên, số thực và văn bản. Điều này nghĩa là chúng ta có thể lưu các loại dữ liệu khác nhau trong mỗi ô và vẫn có một vector biểu diễn một hàng các ô. Đây là một giải pháp hoàn toàn tốt khi các phần tử có thể thay thế cho nhau của chúng ta là một tập cố định các kiểu mà chúng ta biết khi mã được biên dịch.

Tuy nhiên, đôi khi chúng ta muốn người dùng thư viện của chúng ta có thể mở rộng tập các kiểu hợp lệ trong một tình huống cụ thể. Để cho thấy chúng ta có thể đạt được điều này thế nào, chúng ta sẽ tạo một công cụ giao diện đồ họa người dùng (GUI) làm ví dụ, lặp qua một danh sách các phần tử, gọi phương thức `draw` trên từng cái để vẽ nó lên màn hình—một kỹ thuật phổ biến cho các công cụ GUI. Chúng ta sẽ tạo một library crate tên `gui` chứa cấu trúc của một thư viện GUI. Crate này có thể bao gồm một số kiểu để mọi người dùng, chẳng hạn `Button` hoặc `TextField`. Ngoài ra, người dùng `gui` sẽ muốn tạo các kiểu riêng có thể được vẽ: ví dụ, một lập trình viên có thể thêm một `Image`, và người khác có thể thêm một `SelectBox`.

Tại thời điểm viết thư viện, chúng ta không thể biết và định nghĩa tất cả các kiểu mà các lập trình viên khác có thể muốn tạo. Nhưng chúng ta biết rằng `gui` cần theo dõi nhiều giá trị thuộc các kiểu khác nhau, và nó cần gọi phương thức `draw` trên từng giá trị có kiểu khác nhau này. Nó không cần biết chính xác điều gì sẽ xảy ra khi chúng ta gọi phương thức `draw`, chỉ cần biết giá trị sẽ có phương thức đó để chúng ta gọi.

Để làm điều này trong một ngôn ngữ có kế thừa, chúng ta có thể định nghĩa một lớp tên `Component` có một phương thức tên `draw`. Các lớp khác, chẳng hạn `Button`, `Image` và `SelectBox`, sẽ kế thừa từ `Component` và do đó kế thừa phương thức `draw`. Mỗi lớp có thể ghi đè phương thức `draw` để định nghĩa hành vi tùy chỉnh của chúng, nhưng framework có thể đối xử với tất cả các kiểu như thể chúng là các instance `Component` và gọi `draw` trên chúng. Nhưng vì Rust không có kế thừa, chúng ta cần một cách khác để cấu trúc thư viện `gui` để cho phép người dùng tạo các kiểu mới tương thích với thư viện.

### Định nghĩa một Trait cho hành vi chung {#defining-a-trait-for-common-behavior}

Để cài đặt hành vi chúng ta muốn `gui` có, chúng ta sẽ định nghĩa một trait tên `Draw` có một phương thức tên `draw`. Sau đó, chúng ta có thể định nghĩa một vector nhận một trait object. _Trait object_ trỏ đến cả một instance của một kiểu cài đặt trait được chỉ định của chúng ta và một bảng dùng để tra cứu các phương thức trait trên kiểu đó lúc chạy. Chúng ta tạo một trait object bằng cách chỉ định một loại con trỏ nào đó, chẳng hạn một tham chiếu hoặc con trỏ thông minh `Box<T>`, rồi từ khóa `dyn`, rồi chỉ định trait liên quan. (Chúng ta sẽ nói về lý do trait object phải dùng con trỏ trong [“Kiểu có kích thước động và trait `Sized`”][dynamically-sized]<!-- ignore --> ở Chương 20.) Chúng ta có thể dùng trait object thay cho một kiểu generic hoặc kiểu cụ thể. Bất cứ nơi nào chúng ta dùng một trait object, hệ thống kiểu của Rust sẽ đảm bảo tại thời điểm biên dịch rằng bất kỳ giá trị nào được dùng trong ngữ cảnh đó sẽ cài đặt trait của trait object. Do đó, chúng ta không cần biết tất cả các kiểu khả dĩ tại thời điểm biên dịch.

Chúng ta đã đề cập rằng, trong Rust, chúng ta tránh gọi struct và enum là “đối tượng” để phân biệt chúng với đối tượng của các ngôn ngữ khác. Trong một struct hoặc enum, dữ liệu trong các trường struct và hành vi trong các khối `impl` được tách biệt, trong khi ở các ngôn ngữ khác, dữ liệu và hành vi được kết hợp thành một khái niệm thường được gán nhãn là đối tượng. Trait object khác đối tượng ở các ngôn ngữ khác ở chỗ chúng ta không thể thêm dữ liệu vào một trait object. Trait object không hữu ích tổng quát như đối tượng ở các ngôn ngữ khác: mục đích cụ thể của chúng là cho phép trừu tượng hóa trên hành vi chung.

Listing 18-3 cho thấy cách định nghĩa một trait tên `Draw` với một phương thức tên `draw`.

<Listing number="18-3" file-name="src/lib.rs" caption="Định nghĩa trait `Draw`">

```rust,noplayground
{{#rustdoc_include ../listings/ch18-oop/listing-18-03/src/lib.rs}}
```

</Listing>

Cú pháp này hẳn quen thuộc từ các thảo luận của chúng ta về cách định nghĩa trait ở Chương 10. Tiếp theo là một số cú pháp mới: Listing 18-4 định nghĩa một struct tên `Screen` chứa một vector tên `components`. Vector này có kiểu `Box<dyn Draw>`, là một trait object; nó là vật thế chỗ cho bất kỳ kiểu nào bên trong một `Box` cài đặt trait `Draw`.

<Listing number="18-4" file-name="src/lib.rs" caption="Định nghĩa struct `Screen` với một trường `components` chứa một vector các trait object cài đặt trait `Draw`">

```rust,noplayground
{{#rustdoc_include ../listings/ch18-oop/listing-18-04/src/lib.rs:here}}
```

</Listing>

Trên struct `Screen`, chúng ta sẽ định nghĩa một phương thức tên `run` sẽ gọi phương thức `draw` trên từng `components` của nó, như trong Listing 18-5.

<Listing number="18-5" file-name="src/lib.rs" caption="Một phương thức `run` trên `Screen` gọi phương thức `draw` trên từng component">

```rust,noplayground
{{#rustdoc_include ../listings/ch18-oop/listing-18-05/src/lib.rs:here}}
```

</Listing>

Cách này hoạt động khác với việc định nghĩa một struct dùng một tham số kiểu generic với trait bound. Một tham số kiểu generic chỉ có thể được thay thế bằng một kiểu cụ thể tại một thời điểm, trong khi trait object cho phép nhiều kiểu cụ thể thế chỗ cho trait object lúc chạy. Ví dụ, chúng ta có thể đã định nghĩa struct `Screen` bằng một kiểu generic và một trait bound, như trong Listing 18-6.

<Listing number="18-6" file-name="src/lib.rs" caption="Một cài đặt thay thế của struct `Screen` và phương thức `run` của nó dùng generic và trait bound">

```rust,noplayground
{{#rustdoc_include ../listings/ch18-oop/listing-18-06/src/lib.rs:here}}
```

</Listing>

Điều này giới hạn chúng ta ở một instance `Screen` có một danh sách các component đều có kiểu `Button` hoặc đều có kiểu `TextField`. Nếu bạn sẽ chỉ có các collection đồng nhất, dùng generic và trait bound là ưu tiên hơn vì các định nghĩa sẽ được monomorphize tại thời điểm biên dịch để dùng các kiểu cụ thể.

Mặt khác, với phương pháp dùng trait object, một instance `Screen` có thể chứa một `Vec<T>` chứa một `Box<Button>` cũng như một `Box<TextField>`. Hãy xem cách này hoạt động thế nào, rồi chúng ta sẽ nói về các hệ quả hiệu năng lúc chạy.

### Cài đặt Trait {#implementing-the-trait}

Giờ chúng ta sẽ thêm một số kiểu cài đặt trait `Draw`. Chúng ta sẽ cung cấp kiểu `Button`. Một lần nữa, thực sự cài đặt một thư viện GUI nằm ngoài phạm vi của cuốn sách này, nên phương thức `draw` sẽ không có bất kỳ cài đặt hữu ích nào trong thân của nó. Để hình dung cài đặt có thể trông thế nào, một struct `Button` có thể có các trường cho `width`, `height` và `label`, như trong Listing 18-7.

<Listing number="18-7" file-name="src/lib.rs" caption="Một struct `Button` cài đặt trait `Draw`">

```rust,noplayground
{{#rustdoc_include ../listings/ch18-oop/listing-18-07/src/lib.rs:here}}
```

</Listing>

Các trường `width`, `height` và `label` trên `Button` sẽ khác với các trường trên các component khác; ví dụ, một kiểu `TextField` có thể có cùng các trường đó cộng thêm một trường `placeholder`. Mỗi kiểu chúng ta muốn vẽ lên màn hình sẽ cài đặt trait `Draw` nhưng sẽ dùng mã khác nhau trong phương thức `draw` để định nghĩa cách vẽ kiểu cụ thể đó, như `Button` có ở đây (không có mã GUI thực, như đã đề cập). Chẳng hạn, kiểu `Button` có thể có một khối `impl` bổ sung chứa các phương thức liên quan đến điều xảy ra khi người dùng nhấp vào nút. Loại phương thức này sẽ không áp dụng cho các kiểu như `TextField`.

Nếu ai đó dùng thư viện của chúng ta quyết định cài đặt một struct `SelectBox` có các trường `width`, `height` và `options`, họ cũng sẽ cài đặt trait `Draw` trên kiểu `SelectBox`, như trong Listing 18-8.

<Listing number="18-8" file-name="src/main.rs" caption="Một crate khác dùng `gui` và cài đặt trait `Draw` trên một struct `SelectBox`">

```rust,ignore
{{#rustdoc_include ../listings/ch18-oop/listing-18-08/src/main.rs:here}}
```

</Listing>

Người dùng thư viện của chúng ta giờ có thể viết hàm `main` của họ để tạo một instance `Screen`. Vào instance `Screen`, họ có thể thêm một `SelectBox` và một `Button` bằng cách đặt từng cái vào một `Box<T>` để trở thành một trait object. Sau đó họ có thể gọi phương thức `run` trên instance `Screen`, sẽ gọi `draw` trên từng component. Listing 18-9 cho thấy cài đặt này.

<Listing number="18-9" file-name="src/main.rs" caption="Dùng trait object để lưu các giá trị thuộc các kiểu khác nhau cài đặt cùng một trait">

```rust,ignore
{{#rustdoc_include ../listings/ch18-oop/listing-18-09/src/main.rs:here}}
```

</Listing>

Khi chúng ta viết thư viện, chúng ta không biết rằng ai đó có thể thêm kiểu `SelectBox`, nhưng cài đặt `Screen` của chúng ta đã có thể hoạt động trên kiểu mới và vẽ nó vì `SelectBox` cài đặt trait `Draw`, nghĩa là nó cài đặt phương thức `draw`.

Khái niệm này—chỉ quan tâm đến các thông điệp mà một giá trị phản hồi thay vì kiểu cụ thể của giá trị—tương tự khái niệm _duck typing_ trong các ngôn ngữ định kiểu động: nếu nó đi như vịt và kêu như vịt thì nó hẳn là vịt! Trong cài đặt `run` trên `Screen` ở Listing 18-5, `run` không cần biết kiểu cụ thể của mỗi component là gì. Nó không kiểm tra xem một component là instance của `Button` hay `SelectBox`, nó chỉ gọi phương thức `draw` trên component. Bằng cách chỉ định `Box<dyn Draw>` làm kiểu của các giá trị trong vector `components`, chúng ta đã định nghĩa `Screen` cần các giá trị mà chúng ta có thể gọi phương thức `draw` trên chúng.

Ưu điểm của việc dùng trait object và hệ thống kiểu của Rust để viết mã tương tự mã dùng duck typing là chúng ta không bao giờ phải kiểm tra xem một giá trị có cài đặt một phương thức cụ thể lúc chạy hay không hoặc lo lắng về việc nhận lỗi nếu một giá trị không cài đặt một phương thức nhưng chúng ta vẫn gọi nó. Rust sẽ không biên dịch mã của chúng ta nếu các giá trị không cài đặt các trait mà trait object cần.

Ví dụ, Listing 18-10 cho thấy điều gì xảy ra nếu chúng ta cố tạo một `Screen` với một `String` làm component.

<Listing number="18-10" file-name="src/main.rs" caption="Cố dùng một kiểu không cài đặt trait của trait object">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch18-oop/listing-18-10/src/main.rs}}
```

</Listing>

Chúng ta sẽ nhận lỗi này vì `String` không cài đặt trait `Draw`:

```console
{{#include ../listings/ch18-oop/listing-18-10/output.txt}}
```

Lỗi này cho chúng ta biết rằng hoặc chúng ta đang truyền cho `Screen` một thứ chúng ta không định truyền và do đó nên truyền một kiểu khác, hoặc chúng ta nên cài đặt `Draw` trên `String` để `Screen` có thể gọi `draw` trên nó.

<!-- Old headings. Do not remove or links may break. -->

<a id="trait-objects-perform-dynamic-dispatch"></a>

### Thực hiện Dynamic Dispatch {#performing-dynamic-dispatch}

Hãy nhớ trong [“Hiệu năng của mã dùng generic”][performance-of-code-using-generics]<!-- ignore --> ở Chương 10 thảo luận của chúng ta về quá trình monomorphization mà trình biên dịch thực hiện trên generic: trình biên dịch tạo các cài đặt không generic của hàm và phương thức cho mỗi kiểu cụ thể mà chúng ta dùng thay cho một tham số kiểu generic. Mã kết quả từ monomorphization đang thực hiện _static dispatch_ (điều phối tĩnh), tức là khi trình biên dịch biết phương thức bạn đang gọi là gì tại thời điểm biên dịch. Điều này đối lập với _dynamic dispatch_ (điều phối động), tức là khi trình biên dịch không thể biết tại thời điểm biên dịch bạn đang gọi phương thức nào. Trong các trường hợp dynamic dispatch, trình biên dịch phát ra mã mà lúc chạy sẽ biết gọi phương thức nào.

Khi chúng ta dùng trait object, Rust phải dùng dynamic dispatch. Trình biên dịch không biết tất cả các kiểu có thể được dùng với mã đang dùng trait object, nên nó không biết gọi phương thức nào được cài đặt trên kiểu nào. Thay vào đó, lúc chạy, Rust dùng các con trỏ bên trong trait object để biết gọi phương thức nào. Việc tra cứu này gây ra chi phí lúc chạy không xảy ra với static dispatch. Dynamic dispatch cũng ngăn trình biên dịch chọn inline mã của một phương thức, điều này đến lượt nó ngăn một số tối ưu hóa, và Rust có một số quy tắc về nơi bạn có thể và không thể dùng dynamic dispatch, gọi là _dyn compatibility_. Những quy tắc đó nằm ngoài phạm vi thảo luận này, nhưng bạn có thể đọc thêm về chúng [trong reference][dyn-compatibility]<!-- ignore -->. Tuy nhiên, chúng ta đã có thêm sự linh hoạt trong mã chúng ta đã viết ở Listing 18-5 và có thể hỗ trợ trong Listing 18-9, nên đó là một sự đánh đổi cần cân nhắc.

[performance-of-code-using-generics]: ch10-01-syntax.html#performance-of-code-using-generics
[dynamically-sized]: ch20-03-advanced-types.html#dynamically-sized-types-and-the-sized-trait
[dyn-compatibility]: https://doc.rust-lang.org/reference/items/traits.html#dyn-compatibility
