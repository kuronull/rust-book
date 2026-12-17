## `RefCell<T>` và mẫu thiết kế Interior Mutability {#refcell-and-the-interior-mutability-pattern}

_Interior mutability_ (khả biến bên trong) là một mẫu thiết kế trong Rust cho phép bạn thay đổi dữ liệu ngay cả khi có các tham chiếu bất biến đến dữ liệu đó; thông thường, hành động này bị các quy tắc borrowing cấm. Để thay đổi dữ liệu, mẫu này dùng mã `unsafe` bên trong một cấu trúc dữ liệu để bẻ cong các quy tắc thông thường của Rust chi phối việc thay đổi và borrowing. Mã unsafe cho trình biên dịch biết rằng chúng ta đang tự kiểm tra các quy tắc thay vì dựa vào trình biên dịch kiểm tra chúng cho chúng ta; chúng ta sẽ thảo luận thêm về mã unsafe ở Chương 20.

Chúng ta chỉ có thể dùng các kiểu dùng mẫu interior mutability khi chúng ta có thể đảm bảo rằng các quy tắc borrowing sẽ được tuân theo lúc chạy, dù trình biên dịch không thể đảm bảo điều đó. Mã `unsafe` liên quan sau đó được bọc trong một API an toàn, và kiểu bên ngoài vẫn bất biến.

Hãy khám phá khái niệm này bằng cách xem kiểu `RefCell<T>` tuân theo mẫu interior mutability.

<!-- Old headings. Do not remove or links may break. -->

<a id="enforcing-borrowing-rules-at-runtime-with-refcellt"></a>

### Thực thi quy tắc Borrowing lúc chạy {#enforcing-borrowing-rules-at-runtime}

Không giống `Rc<T>`, kiểu `RefCell<T>` biểu diễn ownership đơn trên dữ liệu nó chứa. Vậy, điều gì làm `RefCell<T>` khác một kiểu như `Box<T>`? Hãy nhớ các quy tắc borrowing bạn đã học ở Chương 4:

- Tại bất kỳ thời điểm nào, bạn có thể có _hoặc_ một tham chiếu khả biến _hoặc_ bất kỳ số lượng tham chiếu bất biến nào (nhưng không phải cả hai).
- Tham chiếu phải luôn hợp lệ.

Với tham chiếu và `Box<T>`, các bất biến của quy tắc borrowing được thực thi tại thời điểm biên dịch. Với `RefCell<T>`, các bất biến này được thực thi _lúc chạy_. Với tham chiếu, nếu bạn phá vỡ các quy tắc này, bạn sẽ nhận lỗi trình biên dịch. Với `RefCell<T>`, nếu bạn phá vỡ các quy tắc này, chương trình của bạn sẽ panic và thoát.

Ưu điểm của việc kiểm tra các quy tắc borrowing lúc biên dịch là lỗi sẽ được bắt sớm hơn trong quá trình phát triển, và không có tác động đến hiệu năng lúc chạy vì tất cả phân tích đã hoàn tất trước. Vì những lý do đó, kiểm tra các quy tắc borrowing lúc biên dịch là lựa chọn tốt nhất trong phần lớn các trường hợp, đó là lý do đây là mặc định của Rust.

Ưu điểm của việc kiểm tra các quy tắc borrowing lúc chạy thay vì vậy là một số kịch bản an toàn bộ nhớ nhất định được cho phép, nơi chúng sẽ bị các bước kiểm tra lúc biên dịch cấm. Phân tích tĩnh, như trình biên dịch Rust, vốn bảo thủ. Một số thuộc tính của mã không thể phát hiện bằng cách phân tích mã: ví dụ nổi tiếng nhất là Bài toán Dừng (Halting Problem), nằm ngoài phạm vi của cuốn sách này nhưng là một chủ đề thú vị để nghiên cứu.

Vì một số phân tích là bất khả thi, nếu trình biên dịch Rust không thể chắc chắn mã tuân thủ các quy tắc ownership, nó có thể từ chối một chương trình đúng; theo cách này, nó bảo thủ. Nếu Rust chấp nhận một chương trình sai, người dùng sẽ không thể tin các đảm bảo mà Rust đưa ra. Tuy nhiên, nếu Rust từ chối một chương trình đúng, lập trình viên sẽ bất tiện, nhưng không có điều gì thảm khốc có thể xảy ra. Kiểu `RefCell<T>` hữu ích khi bạn chắc chắn mã của mình tuân theo các quy tắc borrowing nhưng trình biên dịch không thể hiểu và đảm bảo điều đó.

Tương tự `Rc<T>`, `RefCell<T>` chỉ dùng trong các tình huống đơn luồng và sẽ cho bạn lỗi lúc biên dịch nếu bạn cố dùng nó trong ngữ cảnh đa luồng. Chúng ta sẽ nói về cách có chức năng của `RefCell<T>` trong một chương trình đa luồng ở Chương 16.

Đây là phần tóm tắt các lý do để chọn `Box<T>`, `Rc<T>` hoặc `RefCell<T>`:

- `Rc<T>` cho phép nhiều owner của cùng dữ liệu; `Box<T>` và `RefCell<T>` có owner đơn.
- `Box<T>` cho phép các borrow bất biến hoặc khả biến được kiểm tra lúc biên dịch; `Rc<T>` chỉ cho phép các borrow bất biến được kiểm tra lúc biên dịch; `RefCell<T>` cho phép các borrow bất biến hoặc khả biến được kiểm tra lúc chạy.
- Vì `RefCell<T>` cho phép các borrow khả biến được kiểm tra lúc chạy, bạn có thể thay đổi giá trị bên trong `RefCell<T>` ngay cả khi `RefCell<T>` là bất biến.

Thay đổi giá trị bên trong một giá trị bất biến là mẫu interior mutability. Hãy xem một tình huống trong đó interior mutability hữu ích và xem xét nó khả thi thế nào.

<!-- Old headings. Do not remove or links may break. -->

<a id="interior-mutability-a-mutable-borrow-to-an-immutable-value"></a>

### Dùng Interior Mutability {#using-interior-mutability}

Một hệ quả của các quy tắc borrowing là khi bạn có một giá trị bất biến, bạn không thể mượn nó dưới dạng khả biến. Ví dụ, mã này sẽ không biên dịch được:

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch15-smart-pointers/no-listing-01-cant-borrow-immutable-as-mutable/src/main.rs}}
```

Nếu cố biên dịch mã này, bạn sẽ nhận lỗi sau:

```console
{{#include ../listings/ch15-smart-pointers/no-listing-01-cant-borrow-immutable-as-mutable/output.txt}}
```

Tuy nhiên, có những tình huống sẽ hữu ích khi một giá trị tự thay đổi trong các phương thức của nó nhưng có vẻ bất biến với mã khác. Mã bên ngoài các phương thức của giá trị sẽ không thể thay đổi giá trị. Dùng `RefCell<T>` là một cách để có khả năng interior mutability, nhưng `RefCell<T>` không lách hoàn toàn các quy tắc borrowing: borrow checker trong trình biên dịch cho phép interior mutability này, và các quy tắc borrowing được kiểm tra lúc chạy thay thế. Nếu bạn vi phạm các quy tắc, bạn sẽ nhận một `panic!` thay vì lỗi trình biên dịch.

Hãy làm qua một ví dụ thực tế nơi chúng ta có thể dùng `RefCell<T>` để thay đổi một giá trị bất biến và xem vì sao điều đó hữu ích.

<!-- Old headings. Do not remove or links may break. -->

<a id="a-use-case-for-interior-mutability-mock-objects"></a>

#### Kiểm thử với Mock Object {#testing-with-mock-objects}

Đôi khi trong quá trình kiểm thử, lập trình viên sẽ dùng một kiểu thay cho kiểu khác, để quan sát hành vi cụ thể và khẳng định rằng nó được cài đặt đúng. Kiểu thế chỗ này được gọi là _test double_. Hãy nghĩ về nó theo nghĩa người đóng thế (stunt double) trong làm phim, nơi một người bước vào và thay thế một diễn viên để thực hiện một cảnh đặc biệt khó. Test double thế chỗ cho các kiểu khác khi chúng ta chạy kiểm thử. _Mock object_ là các loại test double cụ thể ghi lại những gì xảy ra trong một kiểm thử để bạn có thể khẳng định rằng các hành động đúng đã diễn ra.

Rust không có đối tượng theo nghĩa giống các ngôn ngữ khác có đối tượng, và Rust không có chức năng mock object tích hợp sẵn trong thư viện chuẩn như một số ngôn ngữ khác. Tuy nhiên, bạn chắc chắn có thể tạo một struct phục vụ cùng mục đích như một mock object.

Đây là kịch bản chúng ta sẽ kiểm thử: chúng ta sẽ tạo một thư viện theo dõi một giá trị so với một giá trị tối đa và gửi thông điệp dựa trên việc giá trị hiện tại gần giá trị tối đa đến đâu. Thư viện này có thể được dùng để theo dõi hạn ngạch của người dùng về số lượng lời gọi API họ được phép thực hiện, chẳng hạn.

Thư viện của chúng ta sẽ chỉ cung cấp chức năng theo dõi một giá trị gần tối đa đến đâu và các thông điệp nên là gì vào những thời điểm nào. Các ứng dụng dùng thư viện của chúng ta sẽ được mong đợi cung cấp cơ chế gửi thông điệp: ứng dụng có thể hiển thị thông điệp trực tiếp cho người dùng, gửi email, gửi tin nhắn văn bản, hoặc làm điều gì khác. Thư viện không cần biết chi tiết đó. Tất cả những gì nó cần là một thứ cài đặt một trait chúng ta sẽ cung cấp, gọi là `Messenger`. Listing 15-20 cho thấy mã thư viện.

<Listing number="15-20" file-name="src/lib.rs" caption="Một thư viện để theo dõi một giá trị gần giá trị tối đa đến đâu và cảnh báo khi giá trị ở các mức nhất định">

```rust,noplayground
{{#rustdoc_include ../listings/ch15-smart-pointers/listing-15-20/src/lib.rs}}
```

</Listing>

Một phần quan trọng của mã này là trait `Messenger` có một phương thức gọi là `send` nhận một tham chiếu bất biến đến `self` và văn bản của thông điệp. Trait này là giao diện mà mock object của chúng ta cần cài đặt để mock có thể được dùng theo cùng cách như một đối tượng thực. Phần quan trọng khác là chúng ta muốn kiểm thử hành vi của phương thức `set_value` trên `LimitTracker`. Chúng ta có thể đổi những gì chúng ta truyền cho tham số `value`, nhưng `set_value` không trả về gì để chúng ta khẳng định. Chúng ta muốn có thể nói rằng nếu chúng ta tạo một `LimitTracker` với một thứ cài đặt trait `Messenger` và một giá trị cụ thể cho `max`, messenger được bảo gửi các thông điệp phù hợp khi chúng ta truyền các số khác nhau cho `value`.

Chúng ta cần một mock object mà, thay vì gửi email hay tin nhắn văn bản khi chúng ta gọi `send`, sẽ chỉ theo dõi các thông điệp nó được bảo gửi. Chúng ta có thể tạo một instance mới của mock object, tạo một `LimitTracker` dùng mock object, gọi phương thức `set_value` trên `LimitTracker`, rồi kiểm tra rằng mock object có các thông điệp chúng ta mong đợi. Listing 15-21 cho thấy một nỗ lực cài đặt một mock object để làm đúng việc đó, nhưng borrow checker sẽ không cho phép.

<Listing number="15-21" file-name="src/lib.rs" caption="Một nỗ lực cài đặt `MockMessenger` mà borrow checker không cho phép">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch15-smart-pointers/listing-15-21/src/lib.rs:here}}
```

</Listing>

Mã kiểm thử này định nghĩa một struct `MockMessenger` có trường `sent_messages` với một `Vec` các giá trị `String` để theo dõi các thông điệp nó được bảo gửi. Chúng ta cũng định nghĩa một hàm liên kết `new` để tiện tạo các giá trị `MockMessenger` mới bắt đầu với danh sách thông điệp rỗng. Sau đó chúng ta cài đặt trait `Messenger` cho `MockMessenger` để có thể đưa một `MockMessenger` cho một `LimitTracker`. Trong định nghĩa của phương thức `send`, chúng ta lấy thông điệp được truyền vào làm tham số và lưu nó vào danh sách `sent_messages` của `MockMessenger`.

Trong kiểm thử, chúng ta đang kiểm thử điều xảy ra khi `LimitTracker` được bảo đặt `value` là một thứ lớn hơn 75 phần trăm giá trị `max`. Trước tiên, chúng ta tạo một `MockMessenger` mới, sẽ bắt đầu với danh sách thông điệp rỗng. Sau đó, chúng ta tạo một `LimitTracker` mới và đưa cho nó một tham chiếu đến `MockMessenger` mới và giá trị `max` là `100`. Chúng ta gọi phương thức `set_value` trên `LimitTracker` với giá trị `80`, lớn hơn 75 phần trăm của 100. Sau đó, chúng ta khẳng định rằng danh sách thông điệp mà `MockMessenger` đang theo dõi giờ nên có một thông điệp trong đó.

Tuy nhiên, có một vấn đề với kiểm thử này, như trình bày ở đây:

```console
{{#include ../listings/ch15-smart-pointers/listing-15-21/output.txt}}
```

Chúng ta không thể sửa `MockMessenger` để theo dõi các thông điệp, vì phương thức `send` nhận một tham chiếu bất biến đến `self`. Chúng ta cũng không thể làm theo gợi ý từ văn bản lỗi là dùng `&mut self` ở cả phương thức `impl` và định nghĩa trait. Chúng ta không muốn đổi trait `Messenger` chỉ vì mục đích kiểm thử. Thay vào đó, chúng ta cần tìm một cách để làm mã kiểm thử hoạt động đúng với thiết kế hiện có của chúng ta.

Đây là tình huống mà interior mutability có thể giúp! Chúng ta sẽ lưu `sent_messages` bên trong một `RefCell<T>`, và khi đó phương thức `send` sẽ có thể sửa `sent_messages` để lưu các thông điệp chúng ta đã thấy. Listing 15-22 cho thấy điều đó trông thế nào.

<Listing number="15-22" file-name="src/lib.rs" caption="Dùng `RefCell<T>` để thay đổi một giá trị bên trong trong khi giá trị bên ngoài được coi là bất biến">

```rust,noplayground
{{#rustdoc_include ../listings/ch15-smart-pointers/listing-15-22/src/lib.rs:here}}
```

</Listing>

Trường `sent_messages` giờ có kiểu `RefCell<Vec<String>>` thay vì `Vec<String>`. Trong hàm `new`, chúng ta tạo một instance `RefCell<Vec<String>>` mới bọc quanh vector rỗng.

Với phần cài đặt phương thức `send`, tham số đầu tiên vẫn là một borrow bất biến của `self`, khớp với định nghĩa trait. Chúng ta gọi `borrow_mut` trên `RefCell<Vec<String>>` trong `self.sent_messages` để có một tham chiếu khả biến đến giá trị bên trong `RefCell<Vec<String>>`, là vector. Sau đó, chúng ta có thể gọi `push` trên tham chiếu khả biến đến vector để theo dõi các thông điệp được gửi trong quá trình kiểm thử.

Thay đổi cuối cùng chúng ta phải thực hiện là trong khẳng định: để xem có bao nhiêu phần tử trong vector bên trong, chúng ta gọi `borrow` trên `RefCell<Vec<String>>` để có một tham chiếu bất biến đến vector.

Giờ bạn đã thấy cách dùng `RefCell<T>`, hãy đào sâu xem nó hoạt động thế nào!

<!-- Old headings. Do not remove or links may break. -->

<a id="keeping-track-of-borrows-at-runtime-with-refcellt"></a>

#### Theo dõi Borrow lúc chạy {#tracking-borrows-at-runtime}

Khi tạo các tham chiếu bất biến và khả biến, chúng ta lần lượt dùng cú pháp `&` và `&mut`. Với `RefCell<T>`, chúng ta dùng các phương thức `borrow` và `borrow_mut`, là một phần của API an toàn thuộc về `RefCell<T>`. Phương thức `borrow` trả về kiểu con trỏ thông minh `Ref<T>`, và `borrow_mut` trả về kiểu con trỏ thông minh `RefMut<T>`. Cả hai kiểu đều cài đặt `Deref`, nên chúng ta có thể đối xử với chúng như tham chiếu thông thường.

`RefCell<T>` theo dõi có bao nhiêu con trỏ thông minh `Ref<T>` và `RefMut<T>` hiện đang hoạt động. Mỗi lần chúng ta gọi `borrow`, `RefCell<T>` tăng số đếm của nó về số borrow bất biến đang hoạt động. Khi một giá trị `Ref<T>` đi ra khỏi phạm vi, số đếm borrow bất biến giảm 1. Giống như các quy tắc borrowing lúc biên dịch, `RefCell<T>` cho phép chúng ta có nhiều borrow bất biến hoặc một borrow khả biến tại bất kỳ thời điểm nào.

Nếu chúng ta cố vi phạm các quy tắc này, thay vì nhận lỗi trình biên dịch như với tham chiếu, cài đặt của `RefCell<T>` sẽ panic lúc chạy. Listing 15-23 cho thấy một sửa đổi của cài đặt `send` trong Listing 15-22. Chúng ta đang cố ý cố tạo hai borrow khả biến hoạt động trong cùng một phạm vi để minh họa rằng `RefCell<T>` ngăn chúng ta làm điều này lúc chạy.

<Listing number="15-23" file-name="src/lib.rs" caption="Tạo hai tham chiếu khả biến trong cùng một phạm vi để thấy `RefCell<T>` sẽ panic">

```rust,ignore,panics
{{#rustdoc_include ../listings/ch15-smart-pointers/listing-15-23/src/lib.rs:here}}
```

</Listing>

Chúng ta tạo một biến `one_borrow` cho con trỏ thông minh `RefMut<T>` được trả về từ `borrow_mut`. Sau đó, chúng ta tạo một borrow khả biến khác theo cùng cách trong biến `two_borrow`. Điều này tạo hai tham chiếu khả biến trong cùng một phạm vi, điều không được phép. Khi chúng ta chạy các kiểm thử cho thư viện, mã trong Listing 15-23 sẽ biên dịch không có lỗi nào, nhưng kiểm thử sẽ thất bại:

```console
{{#include ../listings/ch15-smart-pointers/listing-15-23/output.txt}}
```

Lưu ý rằng mã đã panic với thông điệp `already borrowed: BorrowMutError`. Đây là cách `RefCell<T>` xử lý các vi phạm quy tắc borrowing lúc chạy.

Chọn bắt lỗi borrowing lúc chạy thay vì lúc biên dịch, như chúng ta đã làm ở đây, nghĩa là bạn có thể phát hiện sai sót trong mã của mình muộn hơn trong quá trình phát triển: có thể không cho đến khi mã của bạn được triển khai lên production. Ngoài ra, mã của bạn sẽ chịu một hình phạt nhỏ về hiệu năng lúc chạy do việc theo dõi các borrow lúc chạy thay vì lúc biên dịch. Tuy nhiên, dùng `RefCell<T>` giúp có thể viết một mock object có thể tự sửa đổi để theo dõi các thông điệp nó đã thấy trong khi bạn đang dùng nó trong một ngữ cảnh chỉ cho phép các giá trị bất biến. Bạn có thể dùng `RefCell<T>` bất chấp các đánh đổi của nó để có thêm chức năng so với tham chiếu thông thường.

<!-- Old headings. Do not remove or links may break. -->

<a id="having-multiple-owners-of-mutable-data-by-combining-rc-t-and-ref-cell-t"></a>
<a id="allowing-multiple-owners-of-mutable-data-with-rct-and-refcellt"></a>

### Cho phép nhiều Owner của dữ liệu khả biến {#allowing-multiple-owners-of-mutable-data}

Một cách phổ biến để dùng `RefCell<T>` là kết hợp với `Rc<T>`. Hãy nhớ rằng `Rc<T>` cho phép bạn có nhiều owner của một số dữ liệu, nhưng nó chỉ cho truy cập bất biến vào dữ liệu đó. Nếu bạn có một `Rc<T>` chứa một `RefCell<T>`, bạn có thể có một giá trị có thể có nhiều owner _và_ bạn có thể thay đổi!

Ví dụ, hãy nhớ ví dụ cons list trong Listing 15-18 nơi chúng ta dùng `Rc<T>` để cho phép nhiều danh sách chia sẻ ownership của một danh sách khác. Vì `Rc<T>` chỉ chứa các giá trị bất biến, chúng ta không thể đổi bất kỳ giá trị nào trong danh sách sau khi đã tạo chúng. Hãy thêm `RefCell<T>` vì khả năng thay đổi giá trị trong các danh sách. Listing 15-24 cho thấy rằng bằng cách dùng `RefCell<T>` trong định nghĩa `Cons`, chúng ta có thể sửa giá trị được lưu trong tất cả các danh sách.

<Listing number="15-24" file-name="src/main.rs" caption="Dùng `Rc<RefCell<i32>>` để tạo một `List` mà chúng ta có thể thay đổi">

```rust
{{#rustdoc_include ../listings/ch15-smart-pointers/listing-15-24/src/main.rs}}
```

</Listing>

Chúng ta tạo một giá trị là một instance của `Rc<RefCell<i32>>` và lưu nó trong một biến tên `value` để chúng ta có thể truy cập nó trực tiếp sau. Sau đó, chúng ta tạo một `List` trong `a` với một variant `Cons` chứa `value`. Chúng ta cần clone `value` để cả `a` và `value` đều có ownership của giá trị bên trong `5` thay vì chuyển ownership từ `value` sang `a` hoặc để `a` mượn từ `value`.

Chúng ta bọc danh sách `a` trong một `Rc<T>` để khi chúng ta tạo các danh sách `b` và `c`, chúng đều có thể tham chiếu đến `a`, đó là điều chúng ta đã làm trong Listing 15-18.

Sau khi chúng ta đã tạo các danh sách trong `a`, `b` và `c`, chúng ta muốn cộng 10 vào giá trị trong `value`. Chúng ta làm điều này bằng cách gọi `borrow_mut` trên `value`, dùng tính năng tham chiếu tự động mà chúng ta đã thảo luận trong [“Toán tử `->` đâu rồi?”][wheres-the---operator]<!-- ignore --> ở Chương 5 để giải tham chiếu `Rc<T>` thành giá trị `RefCell<T>` bên trong. Phương thức `borrow_mut` trả về một con trỏ thông minh `RefMut<T>`, và chúng ta dùng toán tử giải tham chiếu trên nó và đổi giá trị bên trong.

Khi chúng ta in `a`, `b` và `c`, chúng ta có thể thấy tất cả đều có giá trị đã sửa là `15` thay vì `5`:

```console
{{#include ../listings/ch15-smart-pointers/listing-15-24/output.txt}}
```

Kỹ thuật này khá gọn! Bằng cách dùng `RefCell<T>`, chúng ta có một giá trị `List` bất biến ở bên ngoài. Nhưng chúng ta có thể dùng các phương thức trên `RefCell<T>` cung cấp quyền truy cập vào interior mutability của nó để chúng ta có thể sửa dữ liệu khi cần. Các bước kiểm tra lúc chạy các quy tắc borrowing bảo vệ chúng ta khỏi data race, và đôi khi đáng đánh đổi một chút tốc độ để có sự linh hoạt này trong các cấu trúc dữ liệu của chúng ta. Lưu ý rằng `RefCell<T>` không hoạt động với mã đa luồng! `Mutex<T>` là phiên bản an toàn luồng của `RefCell<T>`, và chúng ta sẽ thảo luận `Mutex<T>` ở Chương 16.

[wheres-the---operator]: ch05-03-method-syntax.html#wheres-the---operator
