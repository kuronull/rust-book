## Chạy mã khi dọn dẹp với Trait `Drop` {#running-code-on-cleanup-with-the-drop-trait}

Trait thứ hai quan trọng với mẫu con trỏ thông minh là `Drop`, cho phép bạn tùy chỉnh điều xảy ra khi một giá trị sắp đi ra khỏi phạm vi. Bạn có thể cung cấp một cài đặt cho trait `Drop` trên bất kỳ kiểu nào, và mã đó có thể được dùng để giải phóng tài nguyên như file hoặc kết nối mạng.

Chúng ta giới thiệu `Drop` trong ngữ cảnh con trỏ thông minh vì chức năng của trait `Drop` hầu như luôn được dùng khi cài đặt một con trỏ thông minh. Ví dụ, khi một `Box<T>` bị drop, nó sẽ giải phóng không gian trên heap mà box trỏ tới.

Trong một số ngôn ngữ, với một số kiểu, lập trình viên phải gọi mã để giải phóng bộ nhớ hoặc tài nguyên mỗi khi họ dùng xong một instance của các kiểu đó. Ví dụ bao gồm file handle, socket và lock. Nếu lập trình viên quên, hệ thống có thể bị quá tải và crash. Trong Rust, bạn có thể chỉ định rằng một đoạn mã cụ thể được chạy bất cứ khi nào một giá trị đi ra khỏi phạm vi, và trình biên dịch sẽ tự động chèn mã này. Kết quả là, bạn không cần cẩn thận đặt mã dọn dẹp ở mọi nơi trong chương trình mà một instance của một kiểu cụ thể được dùng xong—bạn vẫn sẽ không làm rò rỉ tài nguyên!

Bạn chỉ định mã chạy khi một giá trị đi ra khỏi phạm vi bằng cách cài đặt trait `Drop`. Trait `Drop` yêu cầu bạn cài đặt một phương thức tên `drop` nhận một tham chiếu khả biến đến `self`. Để thấy khi nào Rust gọi `drop`, hiện giờ hãy cài đặt `drop` với các câu lệnh `println!`.

Listing 15-14 cho thấy một struct `CustomSmartPointer` có chức năng tùy chỉnh duy nhất là nó sẽ in `Dropping CustomSmartPointer!` khi instance đi ra khỏi phạm vi, để cho thấy khi nào Rust chạy phương thức `drop`.

<Listing number="15-14" file-name="src/main.rs" caption="Một struct `CustomSmartPointer` cài đặt trait `Drop` nơi chúng ta sẽ đặt mã dọn dẹp">

```rust
{{#rustdoc_include ../listings/ch15-smart-pointers/listing-15-14/src/main.rs}}
```

</Listing>

Trait `Drop` nằm trong prelude, nên chúng ta không cần đưa nó vào phạm vi. Chúng ta cài đặt trait `Drop` trên `CustomSmartPointer` và cung cấp một cài đặt cho phương thức `drop` gọi `println!`. Thân của phương thức `drop` là nơi bạn sẽ đặt bất kỳ logic nào bạn muốn chạy khi một instance của kiểu của bạn đi ra khỏi phạm vi. Chúng ta đang in một số văn bản ở đây để minh họa trực quan khi nào Rust sẽ gọi `drop`.

Trong `main`, chúng ta tạo hai instance của `CustomSmartPointer` rồi in `CustomSmartPointers created`. Ở cuối `main`, các instance `CustomSmartPointer` của chúng ta sẽ đi ra khỏi phạm vi, và Rust sẽ gọi mã chúng ta đặt trong phương thức `drop`, in thông điệp cuối cùng của chúng ta. Lưu ý rằng chúng ta không cần gọi phương thức `drop` một cách tường minh.

Khi chạy chương trình này, chúng ta sẽ thấy kết quả sau:

```console
{{#include ../listings/ch15-smart-pointers/listing-15-14/output.txt}}
```

Rust tự động gọi `drop` cho chúng ta khi các instance của chúng ta đi ra khỏi phạm vi, gọi mã chúng ta đã chỉ định. Các biến bị drop theo thứ tự ngược lại với thứ tự tạo ra chúng, nên `d` bị drop trước `c`. Mục đích của ví dụ này là cho bạn một hướng dẫn trực quan về cách phương thức `drop` hoạt động; thường bạn sẽ chỉ định mã dọn dẹp mà kiểu của bạn cần chạy thay vì một thông điệp in ra.

<!-- Old headings. Do not remove or links may break. -->

<a id="dropping-a-value-early-with-std-mem-drop"></a>

Đáng tiếc là không dễ để vô hiệu hóa chức năng `drop` tự động. Vô hiệu hóa `drop` thường không cần thiết; toàn bộ ý nghĩa của trait `Drop` là nó được lo liệu tự động. Tuy nhiên, thỉnh thoảng bạn có thể muốn dọn dẹp một giá trị sớm. Một ví dụ là khi dùng con trỏ thông minh quản lý lock: bạn có thể muốn buộc phương thức `drop` giải phóng lock chạy để mã khác trong cùng phạm vi có thể lấy lock. Rust không cho phép bạn gọi thủ công phương thức `drop` của trait `Drop`; thay vào đó, bạn phải gọi hàm `std::mem::drop` do thư viện chuẩn cung cấp nếu bạn muốn buộc một giá trị bị drop trước cuối phạm vi của nó.

Cố gọi thủ công phương thức `drop` của trait `Drop` bằng cách sửa hàm `main` từ Listing 15-14 sẽ không hoạt động, như trong Listing 15-15.

<Listing number="15-15" file-name="src/main.rs" caption="Cố gọi thủ công phương thức `drop` từ trait `Drop` để dọn dẹp sớm">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch15-smart-pointers/listing-15-15/src/main.rs:here}}
```

</Listing>

Khi cố biên dịch mã này, chúng ta sẽ nhận lỗi này:

```console
{{#include ../listings/ch15-smart-pointers/listing-15-15/output.txt}}
```

Thông báo lỗi này nói rằng chúng ta không được phép gọi `drop` một cách tường minh. Thông báo lỗi dùng thuật ngữ _destructor_ (hàm hủy), là thuật ngữ lập trình chung cho một hàm dọn dẹp một instance. _Destructor_ tương tự _constructor_ (hàm khởi tạo), tạo ra một instance. Hàm `drop` trong Rust là một destructor cụ thể.

Rust không cho phép chúng ta gọi `drop` một cách tường minh, vì Rust vẫn sẽ tự động gọi `drop` trên giá trị ở cuối `main`. Điều này sẽ gây ra lỗi double free vì Rust sẽ cố dọn dẹp cùng một giá trị hai lần.

Chúng ta không thể vô hiệu hóa việc chèn `drop` tự động khi một giá trị đi ra khỏi phạm vi, và chúng ta không thể gọi phương thức `drop` một cách tường minh. Vì vậy, nếu cần buộc một giá trị được dọn dẹp sớm, chúng ta dùng hàm `std::mem::drop`.

Hàm `std::mem::drop` khác với phương thức `drop` trong trait `Drop`. Chúng ta gọi nó bằng cách truyền làm đối số giá trị chúng ta muốn buộc drop. Hàm nằm trong prelude, nên chúng ta có thể sửa `main` trong Listing 15-15 để gọi hàm `drop`, như trong Listing 15-16.

<Listing number="15-16" file-name="src/main.rs" caption="Gọi `std::mem::drop` để drop tường minh một giá trị trước khi nó đi ra khỏi phạm vi">

```rust
{{#rustdoc_include ../listings/ch15-smart-pointers/listing-15-16/src/main.rs:here}}
```

</Listing>

Chạy mã này sẽ in ra như sau:

```console
{{#include ../listings/ch15-smart-pointers/listing-15-16/output.txt}}
```

Văn bản ``Dropping CustomSmartPointer with data `some data`!`` được in giữa văn bản `CustomSmartPointer created` và `CustomSmartPointer dropped before the end of main`, cho thấy mã của phương thức `drop` được gọi để drop `c` tại điểm đó.

Bạn có thể dùng mã được chỉ định trong một cài đặt trait `Drop` theo nhiều cách để làm việc dọn dẹp tiện lợi và an toàn: ví dụ, bạn có thể dùng nó để tạo bộ cấp phát bộ nhớ của riêng bạn! Với trait `Drop` và hệ thống ownership của Rust, bạn không phải nhớ dọn dẹp, vì Rust làm điều đó tự động.

Bạn cũng không phải lo về các vấn đề phát sinh từ việc vô tình dọn dẹp các giá trị vẫn đang được dùng: hệ thống ownership đảm bảo các tham chiếu luôn hợp lệ cũng đảm bảo `drop` chỉ được gọi một lần khi giá trị không còn được dùng.

Giờ chúng ta đã xem xét `Box<T>` và một số đặc điểm của con trỏ thông minh, hãy xem một vài con trỏ thông minh khác được định nghĩa trong thư viện chuẩn.
