## Đường dẫn để tham chiếu đến một mục trong cây Module {#paths-for-referring-to-an-item-in-the-module-tree}

Để chỉ cho Rust biết nơi tìm một mục trong cây module, chúng ta dùng một đường dẫn theo cách giống như khi dùng đường dẫn để điều hướng hệ thống file. Để gọi một hàm, chúng ta cần biết đường dẫn của nó.

Một đường dẫn có thể có hai dạng:

- _Đường dẫn tuyệt đối (absolute path)_ là đường dẫn đầy đủ bắt đầu từ một crate root; với mã từ một crate bên ngoài, đường dẫn tuyệt đối bắt đầu bằng tên crate, và với mã từ crate hiện tại, nó bắt đầu bằng literal
  `crate`.
- _Đường dẫn tương đối (relative path)_ bắt đầu từ module hiện tại và dùng `self`, `super`, hoặc một định danh trong module hiện tại.

Cả đường dẫn tuyệt đối và tương đối đều theo sau bởi một hoặc nhiều định danh ngăn cách bằng dấu hai chấm kép (`::`).

Quay lại Listing 7-1, giả sử chúng ta muốn gọi hàm `add_to_waitlist`. Điều này giống như hỏi: Đường dẫn của hàm `add_to_waitlist` là gì? Listing 7-3 chứa Listing 7-1 với một số module và hàm được lược bỏ.

Chúng ta sẽ trình bày hai cách gọi hàm `add_to_waitlist` từ một hàm mới, `eat_at_restaurant`, được định nghĩa trong crate root. Các đường dẫn này đúng, nhưng còn một vấn đề khác sẽ ngăn ví dụ này biên dịch được
như hiện tại. Chúng ta sẽ giải thích lý do ngay sau đây.

Hàm `eat_at_restaurant` là một phần của API công khai của library crate chúng ta, nên chúng ta đánh dấu nó bằng từ khóa `pub`. Trong mục [“Phơi bày đường dẫn với từ khóa `pub`”][pub]<!-- ignore -->, chúng ta sẽ đi
vào chi tiết hơn về `pub`.

<Listing number="7-3" file-name="src/lib.rs" caption="Gọi hàm `add_to_waitlist` bằng đường dẫn tuyệt đối và tương đối">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch07-managing-growing-projects/listing-07-03/src/lib.rs}}
```

</Listing>

Lần đầu tiên chúng ta gọi hàm `add_to_waitlist` trong `eat_at_restaurant`, chúng ta dùng đường dẫn tuyệt đối. Hàm `add_to_waitlist` được định nghĩa trong cùng crate với `eat_at_restaurant`, nghĩa là chúng ta có thể dùng
từ khóa `crate` để bắt đầu một đường dẫn tuyệt đối. Sau đó chúng ta bao gồm từng module kế tiếp cho đến khi đến được `add_to_waitlist`. Bạn có thể hình dung một hệ thống file có cùng cấu trúc: chúng ta sẽ chỉ định
đường dẫn `/front_of_house/hosting/add_to_waitlist` để chạy chương trình `add_to_waitlist`; dùng tên `crate` để bắt đầu từ crate root giống như dùng `/` để bắt đầu từ gốc hệ thống file trong shell của bạn.

Lần thứ hai chúng ta gọi `add_to_waitlist` trong `eat_at_restaurant`, chúng ta dùng đường dẫn tương đối. Đường dẫn bắt đầu bằng `front_of_house`, tên của module được định nghĩa ở cùng cấp của cây module với
`eat_at_restaurant`. Ở đây tương đương trong hệ thống file sẽ là dùng đường dẫn `front_of_house/hosting/add_to_waitlist`. Bắt đầu bằng tên module nghĩa là đường dẫn là tương đối.

Việc chọn dùng đường dẫn tương đối hay tuyệt đối là một quyết định bạn sẽ đưa ra dựa trên dự án của mình, và nó phụ thuộc vào việc bạn có nhiều khả năng di chuyển mã định nghĩa mục riêng biệt hay cùng với mã dùng mục
đó. Ví dụ, nếu chúng ta chuyển module `front_of_house` và hàm `eat_at_restaurant` vào một module tên `customer_experience`, chúng ta sẽ cần cập nhật đường dẫn tuyệt đối đến `add_to_waitlist`, nhưng đường dẫn tương đối
vẫn hợp lệ. Tuy nhiên, nếu chúng ta chuyển riêng hàm `eat_at_restaurant` vào một module tên `dining`, đường dẫn tuyệt đối trong lời gọi `add_to_waitlist` sẽ giữ nguyên, nhưng đường dẫn tương đối sẽ cần được cập nhật. Sở
thích chung của chúng tôi là chỉ định đường dẫn tuyệt đối vì nhiều khả năng chúng ta sẽ muốn di chuyển các định nghĩa mã và các lời gọi mục độc lập với nhau.

Hãy thử biên dịch Listing 7-3 và tìm hiểu vì sao nó chưa biên dịch được! Các lỗi chúng ta nhận được được trình bày trong Listing 7-4.

<Listing number="7-4" caption="Lỗi trình biên dịch khi build mã trong Listing 7-3">

```console
{{#include ../listings/ch07-managing-growing-projects/listing-07-03/output.txt}}
```

</Listing>

Các thông báo lỗi nói rằng module `hosting` là private. Nói cách khác, chúng ta có các đường dẫn đúng cho module `hosting` và hàm `add_to_waitlist`, nhưng Rust sẽ không cho chúng ta dùng chúng vì nó không có quyền truy cập
vào các phần private. Trong Rust, mọi mục (hàm, phương thức, struct, enum, module và hằng số) mặc định là private đối với các module cha. Nếu bạn muốn làm một mục như hàm hoặc struct trở nên private, bạn đặt nó vào một
module.

Các mục trong module cha không thể dùng các mục private bên trong module con, nhưng các mục trong module con có thể dùng các mục trong các module tổ tiên của chúng. Điều này là do module con bọc và ẩn chi tiết cài đặt
của chúng, nhưng module con có thể thấy ngữ cảnh mà chúng được định nghĩa. Tiếp tục với phép ẩn dụ của chúng ta, hãy hình dung các quy tắc về tính riêng tư giống như văn phòng phía sau của một nhà hàng: những gì diễn ra
trong đó là riêng tư đối với khách hàng của nhà hàng, nhưng các quản lý văn phòng có thể thấy và làm mọi thứ trong nhà hàng mà họ điều hành.

Rust chọn cho hệ thống module hoạt động theo cách này để việc ẩn chi tiết cài đặt bên trong là mặc định. Nhờ vậy, bạn biết phần nào của mã bên trong có thể thay đổi mà không làm hỏng mã bên ngoài. Tuy nhiên, Rust cho bạn
tùy chọn phơi bày các phần bên trong của mã module con cho các module tổ tiên bên ngoài bằng cách dùng từ khóa `pub` để làm một mục trở nên public.

### Phơi bày đường dẫn với từ khóa `pub` {#exposing-paths-with-the-pub-keyword}

Hãy quay lại lỗi trong Listing 7-4 cho chúng ta biết module `hosting` là private. Chúng ta muốn hàm `eat_at_restaurant` trong module cha có quyền truy cập vào hàm `add_to_waitlist` trong module con, nên chúng ta đánh dấu
module `hosting` bằng từ khóa `pub`, như trong Listing 7-5.

<Listing number="7-5" file-name="src/lib.rs" caption="Khai báo module `hosting` là `pub` để dùng nó từ `eat_at_restaurant`">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch07-managing-growing-projects/listing-07-05/src/lib.rs:here}}
```

</Listing>

Đáng tiếc, mã trong Listing 7-5 vẫn gây ra lỗi trình biên dịch, như trong Listing 7-6.

<Listing number="7-6" caption="Lỗi trình biên dịch khi build mã trong Listing 7-5">

```console
{{#include ../listings/ch07-managing-growing-projects/listing-07-05/output.txt}}
```

</Listing>

Chuyện gì đã xảy ra? Thêm từ khóa `pub` trước `mod hosting` làm module trở nên public. Với thay đổi này, nếu chúng ta có thể truy cập `front_of_house`, chúng ta có thể truy cập `hosting`. Nhưng _nội dung_ của `hosting`
vẫn là private; làm module public không làm nội dung của nó public. Từ khóa `pub` trên một module chỉ cho phép mã trong các module tổ tiên của nó tham chiếu đến nó, không phải truy cập mã bên trong nó. Vì module là các
vật chứa, chúng ta không thể làm được nhiều nếu chỉ làm module public; chúng ta cần đi xa hơn và chọn làm một hoặc nhiều mục trong module cũng trở nên public.

Các lỗi trong Listing 7-6 nói rằng hàm `add_to_waitlist` là private. Các quy tắc về tính riêng tư áp dụng cho struct, enum, hàm và phương thức cũng như module.

Hãy làm hàm `add_to_waitlist` cũng public bằng cách thêm từ khóa `pub` trước định nghĩa của nó, như trong Listing 7-7.

<Listing number="7-7" file-name="src/lib.rs" caption="Thêm từ khóa `pub` vào `mod hosting` và `fn add_to_waitlist` cho phép chúng ta gọi hàm từ `eat_at_restaurant`.">

```rust,noplayground,test_harness
{{#rustdoc_include ../listings/ch07-managing-growing-projects/listing-07-07/src/lib.rs:here}}
```

</Listing>

Bây giờ mã sẽ biên dịch được! Để thấy vì sao thêm từ khóa `pub` cho phép chúng ta dùng các đường dẫn này trong `eat_at_restaurant` theo các quy tắc về tính riêng tư, hãy xem đường dẫn tuyệt đối và tương đối.

Trong đường dẫn tuyệt đối, chúng ta bắt đầu bằng `crate`, gốc của cây module của crate. Module `front_of_house` được định nghĩa trong crate root. Dù `front_of_house` không public, vì hàm `eat_at_restaurant` được định
nghĩa trong cùng module với `front_of_house` (tức là `eat_at_restaurant` và `front_of_house` là anh em), chúng ta có thể tham chiếu đến `front_of_house` từ `eat_at_restaurant`. Tiếp theo là module `hosting` được đánh dấu
`pub`. Chúng ta có thể truy cập module cha của `hosting`, nên chúng ta có thể truy cập `hosting`. Cuối cùng, hàm `add_to_waitlist` được đánh dấu `pub`, và chúng ta có thể truy cập module cha của nó, nên lời gọi hàm này hoạt
động!

Trong đường dẫn tương đối, logic giống như đường dẫn tuyệt đối ngoại trừ bước đầu tiên: thay vì bắt đầu từ crate root, đường dẫn bắt đầu từ `front_of_house`. Module `front_of_house` được định nghĩa trong cùng module với
`eat_at_restaurant`, nên đường dẫn tương đối bắt đầu từ module nơi `eat_at_restaurant` được định nghĩa hoạt động được. Sau đó, vì `hosting` và `add_to_waitlist` được đánh dấu `pub`, phần còn lại của đường dẫn hoạt động,
và lời gọi hàm này hợp lệ!

Nếu bạn định chia sẻ library crate của mình để các dự án khác có thể dùng mã của bạn, API công khai của bạn là hợp đồng giữa bạn với người dùng crate của bạn, xác định cách họ có thể tương tác với mã của bạn. Có nhiều cân
nhắc về việc quản lý các thay đổi đối với API công khai của bạn để giúp mọi người dễ phụ thuộc vào crate của bạn hơn. Những cân nhắc này nằm ngoài phạm vi của cuốn sách này; nếu bạn quan tâm đến chủ đề này, hãy xem [Rust API
Guidelines][api-guidelines].

> #### Thực hành tốt nhất cho các Package có cả Binary và Library
>
> Chúng ta đã đề cập rằng một package có thể chứa cả binary crate root _src/main.rs_ lẫn library crate root _src/lib.rs_, và cả hai crate sẽ mặc định có tên package. Thông thường, các package theo mẫu này chứa cả
> library lẫn binary crate sẽ chỉ có vừa đủ mã trong binary crate để khởi động một file thực thi gọi mã được định nghĩa trong library crate. Điều này cho phép các dự án khác hưởng lợi từ nhiều chức năng nhất mà package
> cung cấp vì mã của library crate có thể được chia sẻ.
>
> Cây module nên được định nghĩa trong _src/lib.rs_. Sau đó, bất kỳ mục public nào cũng có thể được dùng trong binary crate bằng cách bắt đầu đường dẫn bằng tên package. Binary crate trở thành người dùng của library crate
> giống như một crate hoàn toàn bên ngoài sẽ dùng library crate: nó chỉ có thể dùng API công khai. Điều này giúp bạn thiết kế một API tốt; bạn không chỉ là tác giả mà còn là một client!
>
> Trong [Chương 12][ch12]<!-- ignore -->, chúng ta sẽ minh họa cách thực hành tổ chức này với một chương trình dòng lệnh chứa cả binary crate và library crate.

### Bắt đầu đường dẫn tương đối bằng `super` {#starting-relative-paths-with-super}

Chúng ta có thể xây dựng các đường dẫn tương đối bắt đầu ở module cha, thay vì module hiện tại hay crate root, bằng cách dùng `super` ở đầu đường dẫn. Điều này giống như bắt đầu một đường dẫn hệ thống file bằng cú pháp `..`
có nghĩa là đi đến thư mục cha. Dùng `super` cho phép chúng ta tham chiếu đến một mục mà chúng ta biết nằm trong module cha, điều này có thể giúp việc sắp xếp lại cây module dễ hơn khi module có liên hệ chặt chẽ với module cha
nhưng module cha có thể một ngày nào đó được chuyển đến nơi khác trong cây module.

Hãy xét mã trong Listing 7-8 mô hình hóa tình huống một đầu bếp sửa một đơn hàng sai và đích thân mang nó ra cho khách. Hàm `fix_incorrect_order` được định nghĩa trong module `back_of_house` gọi hàm `deliver_order` được định
nghĩa trong module cha bằng cách chỉ định đường dẫn đến `deliver_order`, bắt đầu bằng `super`.

<Listing number="7-8" file-name="src/lib.rs" caption="Gọi một hàm bằng đường dẫn tương đối bắt đầu bằng `super`">

```rust,noplayground,test_harness
{{#rustdoc_include ../listings/ch07-managing-growing-projects/listing-07-08/src/lib.rs}}
```

</Listing>

Hàm `fix_incorrect_order` nằm trong module `back_of_house`, nên chúng ta có thể dùng `super` để đi đến module cha của `back_of_house`, trong trường hợp này là `crate`, gốc. Từ đó, chúng ta tìm `deliver_order` và thấy nó.
Thành công! Chúng ta nghĩ module `back_of_house` và hàm `deliver_order` nhiều khả năng sẽ giữ nguyên mối quan hệ với nhau và được di chuyển cùng nhau nếu chúng ta quyết định tổ chức lại cây module của crate. Do đó, chúng ta
dùng `super` để sẽ có ít nơi cần cập nhật mã hơn trong tương lai nếu mã này được chuyển sang một module khác.

### Làm struct và enum trở nên public {#making-structs-and-enums-public}

Chúng ta cũng có thể dùng `pub` để chỉ định struct và enum là public, nhưng có một vài chi tiết bổ sung khi dùng `pub` với struct và enum. Nếu chúng ta dùng `pub` trước định nghĩa struct, chúng ta làm struct public, nhưng các
trường của struct vẫn là private. Chúng ta có thể làm từng trường public hay không theo từng trường hợp. Trong Listing 7-9, chúng ta đã định nghĩa một struct public `back_of_house::Breakfast` với một trường public `toast` nhưng
một trường private `seasonal_fruit`. Điều này mô hình hóa trường hợp trong nhà hàng nơi khách hàng có thể chọn loại bánh mì đi kèm bữa ăn, nhưng đầu bếp quyết định loại trái cây nào đi kèm bữa ăn dựa trên những gì đang vào
mùa và còn trong kho. Trái cây có sẵn thay đổi nhanh chóng, nên khách hàng không thể chọn trái cây hoặc thậm chí thấy mình sẽ nhận được trái cây nào.

<Listing number="7-9" file-name="src/lib.rs" caption="Một struct với một số trường public và một số trường private">

```rust,noplayground
{{#rustdoc_include ../listings/ch07-managing-growing-projects/listing-07-09/src/lib.rs}}
```

</Listing>

Vì trường `toast` trong struct `back_of_house::Breakfast` là public, trong `eat_at_restaurant` chúng ta có thể ghi và đọc trường `toast` bằng ký hiệu dấu chấm. Lưu ý rằng chúng ta không thể dùng trường `seasonal_fruit` trong
`eat_at_restaurant`, vì `seasonal_fruit` là private. Hãy thử bỏ chú thích dòng sửa giá trị trường `seasonal_fruit` để xem bạn nhận được lỗi gì!

Ngoài ra, lưu ý rằng vì `back_of_house::Breakfast` có một trường private, struct cần cung cấp một hàm liên kết public xây dựng một instance của `Breakfast` (chúng ta đặt tên là `summer` ở đây). Nếu `Breakfast` không có hàm
như vậy, chúng ta sẽ không thể tạo một instance của `Breakfast` trong `eat_at_restaurant`, vì chúng ta không thể đặt giá trị của trường private `seasonal_fruit` trong `eat_at_restaurant`.

Ngược lại, nếu chúng ta làm một enum public, tất cả các variant của nó sẽ public. Chúng ta chỉ cần `pub` trước từ khóa `enum`, như trong Listing 7-10.

<Listing number="7-10" file-name="src/lib.rs" caption="Chỉ định một enum là public làm tất cả các variant của nó public.">

```rust,noplayground
{{#rustdoc_include ../listings/ch07-managing-growing-projects/listing-07-10/src/lib.rs}}
```

</Listing>

Vì chúng ta đã làm enum `Appetizer` public, chúng ta có thể dùng các variant `Soup` và `Salad` trong `eat_at_restaurant`.

Enum không hữu ích lắm trừ khi các variant của chúng là public; sẽ phiền phức nếu phải chú thích tất cả các variant enum bằng `pub` trong mọi trường hợp, nên mặc định cho variant enum là public. Struct thường hữu ích mà không
cần các trường của chúng public, nên các trường struct tuân theo quy tắc chung là mọi thứ mặc định là private trừ khi được chú thích bằng `pub`.

Còn một tình huống nữa liên quan đến `pub` mà chúng ta chưa đề cập, đó là tính năng cuối cùng của hệ thống module: từ khóa `use`. Chúng ta sẽ đề cập `use` riêng trước, rồi sau đó chúng ta sẽ cho thấy cách kết hợp `pub` và `use`.

[pub]: ch07-03-paths-for-referring-to-an-item-in-the-module-tree.html#exposing-paths-with-the-pub-keyword
[api-guidelines]: https://rust-lang.github.io/api-guidelines/
[ch12]: ch12-00-an-io-project.html
