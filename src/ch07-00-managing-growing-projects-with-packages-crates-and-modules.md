<!-- Old headings. Do not remove or links may break. -->

<a id="managing-growing-projects-with-packages-crates-and-modules"></a>

# Package, Crate và Module {#packages-crates-and-modules}

Khi bạn viết các chương trình lớn, việc tổ chức mã sẽ ngày càng quan trọng. Bằng cách nhóm các chức năng liên quan và tách mã có các tính năng riêng biệt, bạn sẽ làm rõ nơi tìm mã cài đặt một tính năng cụ thể
và nơi cần đến để thay đổi cách một tính năng hoạt động.

Các chương trình chúng ta đã viết cho đến giờ nằm trong một module trong một file. Khi một dự án lớn lên, bạn nên tổ chức mã bằng cách chia nó thành nhiều module rồi nhiều file. Một package có thể chứa nhiều binary
crate và tùy chọn một library crate. Khi một package lớn lên, bạn có thể tách các phần thành các crate riêng trở thành dependency bên ngoài. Chương này đề cập tất cả các kỹ thuật đó. Với các dự án rất lớn gồm một tập
các package liên quan lẫn nhau cùng phát triển, Cargo cung cấp workspace, mà chúng ta sẽ đề cập trong [“Cargo Workspace”][workspaces]<!-- ignore --> ở Chương 14.

Chúng ta cũng sẽ thảo luận về việc đóng gói (encapsulate) các chi tiết cài đặt, cho phép bạn tái sử dụng mã ở mức cao hơn: một khi bạn đã cài đặt một thao tác, mã khác có thể gọi mã của bạn thông qua giao diện công
khai mà không cần biết phần cài đặt hoạt động thế nào. Cách bạn viết mã xác định phần nào là public để mã khác dùng và phần nào là chi tiết cài đặt private mà bạn có quyền thay đổi. Đây là một cách khác để hạn chế
lượng chi tiết bạn phải ghi nhớ trong đầu.

Một khái niệm liên quan là phạm vi (scope): ngữ cảnh lồng nhau nơi mã được viết có một tập các tên được định nghĩa là “trong phạm vi”. Khi đọc, viết và biên dịch mã, lập trình viên và trình biên dịch cần biết một tên
cụ thể tại một vị trí cụ thể tham chiếu đến một biến, hàm, struct, enum, module, hằng số hay mục nào khác, và mục đó có nghĩa là gì. Bạn có thể tạo các phạm vi và thay đổi những tên nào ở trong hay ngoài phạm vi. Bạn
không thể có hai mục cùng tên trong cùng một phạm vi; có các công cụ để giải quyết xung đột tên.

Rust có một số tính năng cho phép bạn quản lý việc tổ chức mã, bao gồm chi tiết nào được phơi bày, chi tiết nào là private, và những tên nào nằm trong mỗi phạm vi trong chương trình. Những tính năng này, đôi khi được
gọi chung là _hệ thống module (module system)_, bao gồm:

* **Package**: Một tính năng của Cargo cho phép bạn build, kiểm thử và chia sẻ crate
* **Crate**: Một cây các module tạo ra một thư viện hoặc file thực thi
* **Module và use**: Cho phép bạn kiểm soát việc tổ chức, phạm vi và tính riêng tư của các đường dẫn
* **Đường dẫn (Path)**: Một cách đặt tên cho một mục, chẳng hạn struct, hàm hoặc module

Trong chương này, chúng ta sẽ đề cập tất cả các tính năng đó, thảo luận cách chúng tương tác, và giải thích cách dùng chúng để quản lý phạm vi. Đến cuối chương, bạn sẽ hiểu vững chắc về hệ thống module và có thể làm
việc với phạm vi như một chuyên gia!

[workspaces]: ch14-03-cargo-workspaces.html
