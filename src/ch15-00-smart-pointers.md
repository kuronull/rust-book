# Con trỏ thông minh (Smart Pointer) {#smart-pointers}

Con trỏ (pointer) là một khái niệm chung cho một biến chứa một địa chỉ trong bộ nhớ. Địa chỉ này tham chiếu đến, hay “trỏ tới”, một dữ liệu nào đó khác. Loại con trỏ phổ biến nhất trong Rust là tham chiếu, mà bạn đã học ở Chương 4. Tham chiếu được biểu thị bằng ký hiệu `&` và mượn giá trị chúng trỏ tới. Chúng không có khả năng đặc biệt nào ngoài việc tham chiếu đến dữ liệu, và chúng không có chi phí phụ.

Mặt khác, _con trỏ thông minh (smart pointer)_ là các cấu trúc dữ liệu hoạt động giống con trỏ nhưng cũng có thêm metadata và khả năng bổ sung. Khái niệm con trỏ thông minh không phải riêng của Rust: con trỏ thông minh bắt nguồn từ C++ và cũng tồn tại trong các ngôn ngữ khác. Rust có nhiều con trỏ thông minh được định nghĩa trong thư viện chuẩn cung cấp chức năng vượt quá những gì tham chiếu cung cấp. Để khám phá khái niệm chung, chúng ta sẽ xem một vài ví dụ khác nhau về con trỏ thông minh, bao gồm một kiểu con trỏ thông minh _đếm tham chiếu (reference counting)_. Con trỏ này cho phép dữ liệu có nhiều owner bằng cách theo dõi số lượng owner và, khi không còn owner nào, dọn dẹp dữ liệu.

Trong Rust, với khái niệm ownership và borrowing, có một sự khác biệt bổ sung giữa tham chiếu và con trỏ thông minh: trong khi tham chiếu chỉ mượn dữ liệu, trong nhiều trường hợp con trỏ thông minh _sở hữu_ dữ liệu chúng trỏ tới.

Con trỏ thông minh thường được cài đặt bằng struct. Không giống struct thông thường, con trỏ thông minh cài đặt các trait `Deref` và `Drop`. Trait `Deref` cho phép một instance của struct con trỏ thông minh hoạt động như một tham chiếu để bạn có thể viết mã hoạt động với cả tham chiếu hoặc con trỏ thông minh. Trait `Drop` cho phép bạn tùy chỉnh mã được chạy khi một instance của con trỏ thông minh đi ra khỏi phạm vi. Trong chương này, chúng ta sẽ thảo luận cả hai trait này và minh họa vì sao chúng quan trọng với con trỏ thông minh.

Vì mẫu con trỏ thông minh là một mẫu thiết kế chung được dùng thường xuyên trong Rust, chương này sẽ không đề cập mọi con trỏ thông minh hiện có. Nhiều thư viện có con trỏ thông minh riêng, và bạn thậm chí có thể tự viết. Chúng ta sẽ đề cập các con trỏ thông minh phổ biến nhất trong thư viện chuẩn:

- `Box<T>`, để cấp phát giá trị trên heap
- `Rc<T>`, một kiểu đếm tham chiếu cho phép nhiều ownership
- `Ref<T>` và `RefMut<T>`, được truy cập thông qua `RefCell<T>`, một kiểu thực thi các quy tắc borrowing lúc chạy thay vì lúc biên dịch

Ngoài ra, chúng ta sẽ đề cập mẫu _interior mutability_ (khả biến bên trong) trong đó một kiểu bất biến phơi bày một API để thay đổi một giá trị bên trong. Chúng ta cũng sẽ thảo luận về vòng tham chiếu: chúng có thể gây rò rỉ bộ nhớ thế nào và cách ngăn chặn chúng.

Hãy bắt đầu thôi!
