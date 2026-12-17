<!-- Old headings. Do not remove or links may break. -->

<a id="defining-modules-to-control-scope-and-privacy"></a>

## Kiểm soát phạm vi và tính riêng tư bằng Module {#control-scope-and-privacy-with-modules}

Trong mục này, chúng ta sẽ nói về module và các phần khác của hệ thống module, cụ thể là _đường dẫn (path)_, cho phép bạn đặt tên các mục; từ khóa `use` đưa một đường dẫn vào phạm vi; và từ khóa `pub` để làm cho các
mục trở nên public. Chúng ta cũng sẽ thảo luận từ khóa `as`, package bên ngoài và toán tử glob.

### Bảng tóm tắt về Module {#modules-cheat-sheet}

Trước khi đi vào chi tiết của module và đường dẫn, ở đây chúng tôi cung cấp một tham chiếu nhanh về cách module, đường dẫn, từ khóa `use` và từ khóa `pub` hoạt động trong trình biên dịch, và cách hầu hết lập trình
viên tổ chức mã của họ. Chúng ta sẽ đi qua các ví dụ cho từng quy tắc này xuyên suốt chương, nhưng đây là nơi tuyệt vời để tham chiếu như một lời nhắc về cách module hoạt động.

- **Bắt đầu từ crate root**: Khi biên dịch một crate, trình biên dịch trước tiên tìm trong file crate root (thường là _src/lib.rs_ cho library crate và _src/main.rs_ cho binary crate) để tìm mã cần biên dịch.
- **Khai báo module**: Trong file crate root, bạn có thể khai báo module mới; giả sử bạn khai báo module “garden” bằng `mod garden;`. Trình biên dịch sẽ tìm mã của module ở những nơi sau:
  - Nội tuyến (inline), trong dấu ngoặc nhọn thay thế dấu chấm phẩy theo sau `mod garden`
  - Trong file _src/garden.rs_
  - Trong file _src/garden/mod.rs_
- **Khai báo submodule**: Trong bất kỳ file nào khác crate root, bạn có thể khai báo submodule. Ví dụ, bạn có thể khai báo `mod vegetables;` trong _src/garden.rs_. Trình biên dịch sẽ tìm mã của submodule trong thư
  mục được đặt theo tên module cha ở những nơi sau:
  - Nội tuyến, ngay sau `mod vegetables`, trong dấu ngoặc nhọn thay vì dấu chấm phẩy
  - Trong file _src/garden/vegetables.rs_
  - Trong file _src/garden/vegetables/mod.rs_
- **Đường dẫn đến mã trong module**: Khi một module là một phần của crate, bạn có thể tham chiếu đến mã trong module đó từ bất kỳ đâu khác trong cùng crate, miễn là các quy tắc về tính riêng tư cho phép, bằng cách
  dùng đường dẫn đến mã. Ví dụ, một kiểu `Asparagus` trong module garden vegetables sẽ được tìm thấy tại `crate::garden::vegetables::Asparagus`.
- **Private và public**: Mã trong một module mặc định là private đối với các module cha của nó. Để làm một module thành public, hãy khai báo nó bằng `pub mod` thay vì `mod`. Để làm các mục bên trong một module public
  cũng trở nên public, hãy dùng `pub` trước phần khai báo của chúng.
- **Từ khóa `use`**: Trong một phạm vi, từ khóa `use` tạo các lối tắt đến các mục để giảm lặp lại các đường dẫn dài. Trong bất kỳ phạm vi nào có thể tham chiếu đến `crate::garden::vegetables::Asparagus`, bạn có thể
  tạo một lối tắt bằng `use crate::garden::vegetables::Asparagus;`, và từ đó trở đi bạn chỉ cần viết `Asparagus` để dùng kiểu đó trong phạm vi.

Ở đây, chúng ta tạo một binary crate tên `backyard` minh họa các quy tắc này. Thư mục của crate, cũng tên là _backyard_, chứa các file và thư mục sau:

```text
backyard
├── Cargo.lock
├── Cargo.toml
└── src
    ├── garden
    │   └── vegetables.rs
    ├── garden.rs
    └── main.rs
```

File crate root trong trường hợp này là _src/main.rs_, và nó chứa:

<Listing file-name="src/main.rs">

```rust,noplayground,ignore
{{#rustdoc_include ../listings/ch07-managing-growing-projects/quick-reference-example/src/main.rs}}
```

</Listing>

Dòng `pub mod garden;` bảo trình biên dịch bao gồm mã mà nó tìm thấy trong _src/garden.rs_, là:

<Listing file-name="src/garden.rs">

```rust,noplayground,ignore
{{#rustdoc_include ../listings/ch07-managing-growing-projects/quick-reference-example/src/garden.rs}}
```

</Listing>

Ở đây, `pub mod vegetables;` nghĩa là mã trong _src/garden/vegetables.rs_ cũng được bao gồm. Mã đó là:

```rust,noplayground,ignore
{{#rustdoc_include ../listings/ch07-managing-growing-projects/quick-reference-example/src/garden/vegetables.rs}}
```

Bây giờ hãy đi vào chi tiết của các quy tắc này và minh họa chúng trong thực tế!

### Nhóm mã liên quan trong Module {#grouping-related-code-in-modules}

_Module_ cho phép chúng ta tổ chức mã trong một crate để dễ đọc và dễ tái sử dụng. Module cũng cho phép chúng ta kiểm soát _tính riêng tư (privacy)_ của các mục vì mã trong một module mặc định là private. Các mục
private là chi tiết cài đặt nội bộ không có sẵn để dùng bên ngoài. Chúng ta có thể chọn làm module và các mục bên trong chúng trở nên public, điều này phơi bày chúng để cho phép mã bên ngoài dùng và phụ thuộc vào
chúng.

Ví dụ, hãy viết một library crate cung cấp chức năng của một nhà hàng. Chúng ta sẽ định nghĩa chữ ký của các hàm nhưng để thân của chúng trống để tập trung vào việc tổ chức mã thay vì cài đặt một nhà hàng.

Trong ngành nhà hàng, một số khu vực của nhà hàng được gọi là front of house (khu vực phía trước) và những khu vực khác là back of house (khu vực phía sau). _Front of house_ là nơi có khách hàng; nó bao gồm nơi
các lễ tân xếp chỗ ngồi cho khách, nhân viên phục vụ nhận món và thanh toán, và bartender pha đồ uống. _Back of house_ là nơi các đầu bếp và phụ bếp làm việc trong bếp, nhân viên rửa bát dọn dẹp, và quản lý làm công
việc hành chính.

Để cấu trúc crate của chúng ta theo cách này, chúng ta có thể tổ chức các hàm của nó thành các module lồng nhau. Hãy tạo một thư viện mới tên `restaurant` bằng cách chạy `cargo new restaurant --lib`. Sau đó, nhập mã
trong Listing 7-1 vào _src/lib.rs_ để định nghĩa một số module và chữ ký hàm; mã này là phần front of house.

<Listing number="7-1" file-name="src/lib.rs" caption="Một module `front_of_house` chứa các module khác mà các module đó lại chứa các hàm">

```rust,noplayground
{{#rustdoc_include ../listings/ch07-managing-growing-projects/listing-07-01/src/lib.rs}}
```

</Listing>

Chúng ta định nghĩa một module bằng từ khóa `mod` theo sau là tên của module (trong trường hợp này là `front_of_house`). Thân của module sau đó nằm trong dấu ngoặc nhọn. Bên trong module, chúng ta có thể đặt các module
khác, như trong trường hợp này với các module `hosting` và `serving`. Module cũng có thể chứa định nghĩa của các mục khác, chẳng hạn struct, enum, hằng số, trait, và như trong Listing 7-1, hàm.

Bằng cách dùng module, chúng ta có thể nhóm các định nghĩa liên quan lại với nhau và nêu rõ lý do chúng liên quan. Lập trình viên dùng mã này có thể điều hướng mã dựa trên các nhóm thay vì phải đọc qua tất cả các định
nghĩa, giúp dễ tìm các định nghĩa liên quan đến họ hơn. Lập trình viên thêm chức năng mới vào mã này sẽ biết nơi đặt mã để giữ chương trình được tổ chức.

Trước đó, chúng ta đã đề cập rằng _src/main.rs_ và _src/lib.rs_ được gọi là _crate root_. Lý do cho cái tên đó là nội dung của một trong hai file này tạo thành một module tên `crate` ở gốc của cấu trúc module của
crate, được gọi là _cây module (module tree)_.

Listing 7-2 cho thấy cây module cho cấu trúc trong Listing 7-1.

<Listing number="7-2" caption="Cây module cho mã trong Listing 7-1">

```text
crate
 └── front_of_house
     ├── hosting
     │   ├── add_to_waitlist
     │   └── seat_at_table
     └── serving
         ├── take_order
         ├── serve_order
         └── take_payment
```

</Listing>

Cây này cho thấy một số module lồng bên trong các module khác như thế nào; ví dụ, `hosting` lồng bên trong `front_of_house`. Cây cũng cho thấy một số module là _anh em (sibling)_, nghĩa là chúng được định nghĩa trong
cùng một module; `hosting` và `serving` là anh em được định nghĩa trong `front_of_house`. Nếu module A được chứa bên trong module B, chúng ta nói rằng module A là _con (child)_ của module B và module B là _cha
(parent)_ của module A. Lưu ý rằng toàn bộ cây module có gốc dưới module ngầm định tên `crate`.

Cây module có thể làm bạn nhớ đến cây thư mục của hệ thống file trên máy tính; đây là một phép so sánh rất thích hợp! Giống như thư mục trong hệ thống file, bạn dùng module để tổ chức mã. Và giống như file trong một
thư mục, chúng ta cần một cách để tìm các module của mình.
