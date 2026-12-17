## Đặc trưng của các ngôn ngữ hướng đối tượng {#characteristics-of-object-oriented-languages}

Không có sự đồng thuận trong cộng đồng lập trình về những tính năng nào một ngôn ngữ phải có để được coi là hướng đối tượng. Rust chịu ảnh hưởng của nhiều mô hình lập trình, bao gồm OOP; ví dụ, chúng ta đã khám phá các tính năng đến từ lập trình hàm ở Chương 13. Có thể nói, các ngôn ngữ OOP có chung một số đặc trưng—cụ thể là đối tượng, tính đóng gói (encapsulation) và tính kế thừa (inheritance). Hãy xem mỗi đặc trưng đó có nghĩa là gì và Rust có hỗ trợ nó không.

### Đối tượng chứa dữ liệu và hành vi {#objects-contain-data-and-behavior}

Cuốn sách _Design Patterns: Elements of Reusable Object-Oriented Software_ của Erich Gamma, Richard Helm, Ralph Johnson và John Vlissides (Addison-Wesley, 1994), thường được gọi thân mật là cuốn _The Gang of Four_, là một danh mục các mẫu thiết kế hướng đối tượng. Nó định nghĩa OOP như sau:

> Các chương trình hướng đối tượng được tạo thành từ các đối tượng. Một **đối tượng** đóng gói cả dữ liệu và các thủ tục thao tác trên dữ liệu đó. Các thủ tục thường được gọi là **phương thức (method)** hoặc **thao tác (operation)**.

Theo định nghĩa này, Rust là hướng đối tượng: struct và enum có dữ liệu, và các khối `impl` cung cấp phương thức trên struct và enum. Dù struct và enum có phương thức không được _gọi_ là đối tượng, chúng cung cấp cùng chức năng, theo định nghĩa đối tượng của Gang of Four.

### Đóng gói che giấu chi tiết cài đặt {#encapsulation-that-hides-implementation-details}

Một khía cạnh khác thường gắn với OOP là ý tưởng về _đóng gói (encapsulation)_, nghĩa là các chi tiết cài đặt của một đối tượng không thể truy cập được từ mã dùng đối tượng đó. Do đó, cách duy nhất để tương tác với một đối tượng là thông qua API công khai của nó; mã dùng đối tượng không nên có thể với vào bên trong đối tượng và thay đổi dữ liệu hoặc hành vi trực tiếp. Điều này cho phép lập trình viên thay đổi và tái cấu trúc phần bên trong của một đối tượng mà không cần đổi mã dùng đối tượng.

Chúng ta đã thảo luận cách kiểm soát tính đóng gói ở Chương 7: chúng ta có thể dùng từ khóa `pub` để quyết định module, kiểu, hàm và phương thức nào trong mã nên là public, và theo mặc định mọi thứ khác là private. Ví dụ, chúng ta có thể định nghĩa một struct `AveragedCollection` có một trường chứa một vector các giá trị `i32`. Struct cũng có thể có một trường chứa giá trị trung bình của các giá trị trong vector, nghĩa là giá trị trung bình không phải được tính theo yêu cầu mỗi khi ai đó cần nó. Nói cách khác, `AveragedCollection` sẽ cache giá trị trung bình đã tính cho chúng ta. Listing 18-1 có định nghĩa của struct `AveragedCollection`.

<Listing number="18-1" file-name="src/lib.rs" caption="Một struct `AveragedCollection` duy trì một danh sách các số nguyên và giá trị trung bình của các phần tử trong collection">

```rust,noplayground
{{#rustdoc_include ../listings/ch18-oop/listing-18-01/src/lib.rs}}
```

</Listing>

Struct được đánh dấu `pub` để mã khác có thể dùng nó, nhưng các trường bên trong struct vẫn là private. Điều này quan trọng trong trường hợp này vì chúng ta muốn đảm bảo rằng bất cứ khi nào một giá trị được thêm vào hoặc xóa khỏi danh sách, giá trị trung bình cũng được cập nhật. Chúng ta làm điều này bằng cách cài đặt các phương thức `add`, `remove` và `average` trên struct, như trong Listing 18-2.

<Listing number="18-2" file-name="src/lib.rs" caption="Cài đặt các phương thức public `add`, `remove` và `average` trên `AveragedCollection`">

```rust,noplayground
{{#rustdoc_include ../listings/ch18-oop/listing-18-02/src/lib.rs:here}}
```

</Listing>

Các phương thức public `add`, `remove` và `average` là cách duy nhất để truy cập hoặc sửa đổi dữ liệu trong một instance của `AveragedCollection`. Khi một phần tử được thêm vào `list` bằng phương thức `add` hoặc bị xóa bằng phương thức `remove`, các cài đặt của từng cái gọi phương thức private `update_average` xử lý việc cập nhật cả trường `average`.

Chúng ta để các trường `list` và `average` là private để không có cách nào cho mã bên ngoài thêm hoặc xóa phần tử vào hoặc khỏi trường `list` trực tiếp; nếu không, trường `average` có thể bị lệch đồng bộ khi `list` thay đổi. Phương thức `average` trả về giá trị trong trường `average`, cho phép mã bên ngoài đọc giá trị `average` nhưng không sửa đổi nó.

Vì chúng ta đã đóng gói các chi tiết cài đặt của struct `AveragedCollection`, chúng ta có thể dễ dàng thay đổi các khía cạnh, chẳng hạn cấu trúc dữ liệu, trong tương lai. Ví dụ, chúng ta có thể dùng một `HashSet<i32>` thay vì `Vec<i32>` cho trường `list`. Miễn là chữ ký của các phương thức public `add`, `remove` và `average` giữ nguyên, mã dùng `AveragedCollection` không cần thay đổi. Nếu chúng ta làm `list` public thay vì vậy, điều này không nhất thiết đúng: `HashSet<i32>` và `Vec<i32>` có các phương thức khác nhau để thêm và xóa phần tử, nên mã bên ngoài nhiều khả năng sẽ phải thay đổi nếu nó sửa đổi `list` trực tiếp.

Nếu đóng gói là một khía cạnh bắt buộc để một ngôn ngữ được coi là hướng đối tượng, thì Rust đáp ứng yêu cầu đó. Tùy chọn dùng `pub` hay không cho các phần khác nhau của mã cho phép đóng gói các chi tiết cài đặt.

### Kế thừa như một hệ thống kiểu và như chia sẻ mã {#inheritance-as-a-type-system-and-as-code-sharing}

_Kế thừa (Inheritance)_ là một cơ chế theo đó một đối tượng có thể thừa hưởng các phần tử từ định nghĩa của một đối tượng khác, do đó có được dữ liệu và hành vi của đối tượng cha mà bạn không phải định nghĩa chúng lại.

Nếu một ngôn ngữ phải có kế thừa để là hướng đối tượng, thì Rust không phải là một ngôn ngữ như vậy. Không có cách nào để định nghĩa một struct kế thừa các trường và cài đặt phương thức của struct cha mà không dùng macro.

Tuy nhiên, nếu bạn quen có kế thừa trong bộ công cụ lập trình của mình, bạn có thể dùng các giải pháp khác trong Rust, tùy thuộc vào lý do bạn tìm đến kế thừa ngay từ đầu.

Bạn sẽ chọn kế thừa vì hai lý do chính. Một là để tái sử dụng mã: bạn có thể cài đặt một hành vi cụ thể cho một kiểu, và kế thừa cho phép bạn tái sử dụng cài đặt đó cho một kiểu khác. Bạn có thể làm điều này theo cách hạn chế trong mã Rust bằng các cài đặt phương thức trait mặc định, mà bạn đã thấy trong Listing 10-14 khi chúng ta thêm một cài đặt mặc định của phương thức `summarize` trên trait `Summary`. Bất kỳ kiểu nào cài đặt trait `Summary` sẽ có phương thức `summarize` sẵn mà không cần thêm mã. Điều này tương tự việc một lớp cha có một cài đặt của một phương thức và một lớp con kế thừa cũng có cài đặt của phương thức đó. Chúng ta cũng có thể ghi đè cài đặt mặc định của phương thức `summarize` khi cài đặt trait `Summary`, tương tự việc một lớp con ghi đè cài đặt của một phương thức được kế thừa từ lớp cha.

Lý do khác để dùng kế thừa liên quan đến hệ thống kiểu: để cho phép một kiểu con được dùng ở cùng những nơi với kiểu cha. Điều này cũng được gọi là _đa hình (polymorphism)_, nghĩa là bạn có thể thay thế nhiều đối tượng cho nhau lúc chạy nếu chúng có chung một số đặc trưng.

> ### Đa hình
>
> Với nhiều người, đa hình đồng nghĩa với kế thừa. Nhưng nó thực ra là một khái niệm tổng quát hơn đề cập đến mã có thể làm việc với dữ liệu thuộc nhiều kiểu. Với kế thừa, những kiểu đó nhìn chung là các lớp con.
>
> Rust thay vào đó dùng generic để trừu tượng hóa trên các kiểu khả dĩ khác nhau và trait bound để áp đặt các ràng buộc về những gì các kiểu đó phải cung cấp. Điều này đôi khi được gọi là _đa hình tham số có giới hạn (bounded parametric polymorphism)_.

Rust đã chọn một tập đánh đổi khác bằng cách không cung cấp kế thừa. Kế thừa thường có nguy cơ chia sẻ nhiều mã hơn mức cần thiết. Các lớp con không phải lúc nào cũng nên chia sẻ tất cả đặc trưng của lớp cha nhưng sẽ làm vậy với kế thừa. Điều này có thể làm thiết kế của chương trình kém linh hoạt. Nó cũng đưa ra khả năng gọi các phương thức trên lớp con không có ý nghĩa hoặc gây lỗi vì các phương thức đó không áp dụng cho lớp con. Ngoài ra, một số ngôn ngữ chỉ cho phép _đơn kế thừa (single inheritance)_ (nghĩa là một lớp con chỉ có thể kế thừa từ một lớp), hạn chế thêm tính linh hoạt của thiết kế chương trình.

Vì những lý do này, Rust dùng cách tiếp cận khác là dùng trait object thay vì kế thừa để đạt được đa hình lúc chạy. Hãy xem trait object hoạt động thế nào.
