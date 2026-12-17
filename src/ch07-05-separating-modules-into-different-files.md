## Tách Module ra các file riêng {#separating-modules-into-different-files}

Cho đến giờ, tất cả các ví dụ trong chương này định nghĩa nhiều module trong một file. Khi module lớn lên, bạn có thể muốn chuyển định nghĩa của chúng sang một file riêng để mã dễ điều hướng hơn.

Ví dụ, hãy bắt đầu từ mã trong Listing 7-17 có nhiều module nhà hàng. Chúng ta sẽ tách các module ra file thay vì để tất cả module được định nghĩa trong file crate root. Trong trường hợp này, file crate root là
_src/lib.rs_, nhưng quy trình này cũng áp dụng được với binary crate có file crate root là _src/main.rs_.

Trước tiên, chúng ta sẽ tách module `front_of_house` ra file riêng của nó. Hãy xóa mã bên trong dấu ngoặc nhọn của module `front_of_house`, chỉ để lại phần khai báo `mod front_of_house;`, để _src/lib.rs_ chứa mã
trong Listing 7-21. Lưu ý rằng mã này sẽ không biên dịch được cho đến khi chúng ta tạo file _src/front_of_house.rs_ ở Listing 7-22.

<Listing number="7-21" file-name="src/lib.rs" caption="Khai báo module `front_of_house` có phần thân nằm trong *src/front_of_house.rs*">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch07-managing-growing-projects/listing-07-21-and-22/src/lib.rs}}
```

</Listing>

Tiếp theo, hãy đặt mã vốn nằm trong dấu ngoặc nhọn vào một file mới tên _src/front_of_house.rs_, như trong Listing 7-22. Trình biên dịch biết tìm trong file này vì nó đã gặp khai báo module trong crate root với tên
`front_of_house`.

<Listing number="7-22" file-name="src/front_of_house.rs" caption="Các định nghĩa bên trong module `front_of_house` trong *src/front_of_house.rs*">

```rust,ignore
{{#rustdoc_include ../listings/ch07-managing-growing-projects/listing-07-21-and-22/src/front_of_house.rs}}
```

</Listing>

Lưu ý rằng bạn chỉ cần nạp một file bằng khai báo `mod` _một lần_ trong cây module của bạn. Một khi trình biên dịch biết file là một phần của dự án (và biết mã nằm ở đâu trong cây module nhờ vị trí bạn đã đặt câu lệnh
`mod`), các file khác trong dự án của bạn nên tham chiếu đến mã của file đã nạp bằng một đường dẫn đến nơi nó được khai báo, như đã đề cập ở mục [“Đường dẫn để tham chiếu đến một mục trong cây
Module”][paths]<!-- ignore -->. Nói cách khác, `mod` _không_ phải là một thao tác “include” mà bạn có thể đã thấy ở các ngôn ngữ lập trình khác.

Tiếp theo, chúng ta sẽ tách module `hosting` ra file riêng của nó. Quy trình hơi khác vì `hosting` là module con của `front_of_house`, không phải của module gốc. Chúng ta sẽ đặt file cho `hosting` trong một thư mục mới
được đặt tên theo các tổ tiên của nó trong cây module, trong trường hợp này là _src/front_of_house_.

Để bắt đầu chuyển `hosting`, chúng ta đổi _src/front_of_house.rs_ để chỉ chứa phần khai báo module `hosting`:

<Listing file-name="src/front_of_house.rs">

```rust,ignore
{{#rustdoc_include ../listings/ch07-managing-growing-projects/no-listing-02-extracting-hosting/src/front_of_house.rs}}
```

</Listing>

Sau đó, chúng ta tạo thư mục _src/front_of_house_ và một file _hosting.rs_ để chứa các định nghĩa trong module `hosting`:

<Listing file-name="src/front_of_house/hosting.rs">

```rust,ignore
{{#rustdoc_include ../listings/ch07-managing-growing-projects/no-listing-02-extracting-hosting/src/front_of_house/hosting.rs}}
```

</Listing>

Nếu thay vào đó chúng ta đặt _hosting.rs_ trong thư mục _src_, trình biên dịch sẽ mong đợi mã _hosting.rs_ nằm trong một module `hosting` được khai báo trong crate root và không được khai báo là con của module
`front_of_house`. Các quy tắc của trình biên dịch về việc kiểm tra file nào cho mã của module nào khiến các thư mục và file khớp sát hơn với cây module.

> ### Đường dẫn file thay thế
>
> Cho đến giờ chúng ta đã đề cập các đường dẫn file theo thông lệ nhất mà trình biên dịch Rust dùng, nhưng Rust cũng hỗ trợ một kiểu đường dẫn file cũ hơn. Với một module tên `front_of_house` được khai báo trong
> crate root, trình biên dịch sẽ tìm mã của module trong:
>
> - _src/front_of_house.rs_ (những gì chúng ta đã đề cập)
> - _src/front_of_house/mod.rs_ (kiểu cũ hơn, đường dẫn vẫn được hỗ trợ)
>
> Với một module tên `hosting` là submodule của `front_of_house`, trình biên dịch sẽ tìm mã của module trong:
>
> - _src/front_of_house/hosting.rs_ (những gì chúng ta đã đề cập)
> - _src/front_of_house/hosting/mod.rs_ (kiểu cũ hơn, đường dẫn vẫn được hỗ trợ)
>
> Nếu bạn dùng cả hai kiểu cho cùng một module, bạn sẽ nhận lỗi trình biên dịch. Dùng kết hợp cả hai kiểu cho các module khác nhau trong cùng một dự án được cho phép nhưng có thể gây khó hiểu cho những người điều
> hướng dự án của bạn.
>
> Nhược điểm chính của kiểu dùng các file tên _mod.rs_ là dự án của bạn có thể có nhiều file tên _mod.rs_, điều này có thể gây nhầm lẫn khi bạn mở chúng cùng lúc trong trình soạn thảo.

Chúng ta đã chuyển mã của từng module sang một file riêng, và cây module vẫn giữ nguyên. Các lời gọi hàm trong `eat_at_restaurant` sẽ hoạt động mà không cần sửa đổi, dù các định nghĩa nằm trong các file khác nhau. Kỹ
thuật này cho phép bạn chuyển module sang file mới khi chúng lớn lên.

Lưu ý rằng câu lệnh `pub use crate::front_of_house::hosting` trong _src/lib.rs_ cũng không thay đổi, và `use` cũng không có tác động nào đến việc file nào được biên dịch như một phần của crate. Từ khóa `mod` khai báo
module, và Rust tìm trong một file có cùng tên với module để lấy mã thuộc về module đó.

## Tóm tắt {#summary}

Rust cho phép bạn chia một package thành nhiều crate và một crate thành các module để bạn có thể tham chiếu các mục được định nghĩa trong một module từ một module khác. Bạn có thể làm điều này bằng cách chỉ định đường
dẫn tuyệt đối hoặc tương đối. Các đường dẫn này có thể được đưa vào phạm vi bằng câu lệnh `use` để bạn có thể dùng đường dẫn ngắn hơn cho nhiều lần dùng mục đó trong phạm vi. Mã module mặc định là private, nhưng bạn có
thể làm các định nghĩa trở nên public bằng cách thêm từ khóa `pub`.

Trong chương tiếp theo, chúng ta sẽ xem một số cấu trúc dữ liệu collection trong thư viện chuẩn mà bạn có thể dùng trong mã được tổ chức gọn gàng của mình.

[paths]: ch07-03-paths-for-referring-to-an-item-in-the-module-tree.html
