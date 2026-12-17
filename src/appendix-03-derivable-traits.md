## Phụ lục C: Các Trait có thể Derive {#appendix-c-derivable-traits}

Ở nhiều nơi trong cuốn sách, chúng ta đã thảo luận thuộc tính `derive`, mà bạn có thể áp dụng cho định nghĩa struct hoặc enum. Thuộc tính `derive` sinh mã sẽ cài đặt một trait với cài đặt mặc định riêng của nó trên kiểu bạn đã chú thích bằng cú pháp `derive`.

Trong phụ lục này, chúng tôi cung cấp một tham chiếu về tất cả các trait trong thư viện chuẩn mà bạn có thể dùng với `derive`. Mỗi mục đề cập:

- Những toán tử và phương thức nào sẽ được bật khi derive trait này
- Cài đặt của trait do `derive` cung cấp làm gì
- Việc cài đặt trait biểu thị điều gì về kiểu
- Các điều kiện mà bạn được phép hoặc không được phép cài đặt trait
- Ví dụ về các thao tác đòi hỏi trait

Nếu bạn muốn hành vi khác với hành vi do thuộc tính `derive` cung cấp, hãy tham khảo [tài liệu thư viện chuẩn](../std/index.html)<!-- ignore --> của từng trait để biết chi tiết về cách cài đặt chúng thủ công.

Các trait được liệt kê ở đây là những trait duy nhất do thư viện chuẩn định nghĩa có thể được cài đặt trên các kiểu của bạn bằng `derive`. Các trait khác được định nghĩa trong thư viện chuẩn không có hành vi mặc định hợp lý, nên tùy bạn cài đặt chúng theo cách hợp lý cho những gì bạn đang cố đạt được.

Một ví dụ về trait không thể derive là `Display`, xử lý việc định dạng cho người dùng cuối. Bạn luôn nên cân nhắc cách phù hợp để hiển thị một kiểu cho người dùng cuối. Những phần nào của kiểu nên được phép cho người dùng cuối thấy? Những phần nào họ thấy liên quan? Định dạng dữ liệu nào sẽ liên quan nhất với họ? Trình biên dịch Rust không có hiểu biết này, nên nó không thể cung cấp hành vi mặc định phù hợp cho bạn.

Danh sách các trait có thể derive được cung cấp trong phụ lục này không đầy đủ: các thư viện có thể cài đặt `derive` cho trait của riêng chúng, làm cho danh sách các trait bạn có thể dùng `derive` thực sự mở. Cài đặt `derive` liên quan đến việc dùng một macro thủ tục, được đề cập trong mục [“Macro `derive` tùy chỉnh”][custom-derive-macros]<!-- ignore --> ở Chương 20.

### `Debug` cho đầu ra của lập trình viên {#debug-for-programmer-output}

Trait `Debug` bật định dạng debug trong các chuỗi định dạng, mà bạn chỉ ra bằng cách thêm `:?` trong các chỗ giữ chỗ `{}`.

Trait `Debug` cho phép bạn in các instance của một kiểu cho mục đích gỡ lỗi, để bạn và các lập trình viên khác dùng kiểu của bạn có thể kiểm tra một instance tại một thời điểm cụ thể trong quá trình thực thi chương trình.

Trait `Debug` là bắt buộc, chẳng hạn, khi dùng macro `assert_eq!`. Macro này in giá trị của các instance được đưa làm đối số nếu khẳng định bằng nhau thất bại để lập trình viên có thể thấy vì sao hai instance không bằng nhau.

### `PartialEq` và `Eq` cho so sánh bằng {#partialeq-and-eq-for-equality-comparisons}

Trait `PartialEq` cho phép bạn so sánh các instance của một kiểu để kiểm tra sự bằng nhau và bật việc dùng các toán tử `==` và `!=`.

Derive `PartialEq` cài đặt phương thức `eq`. Khi `PartialEq` được derive trên struct, hai instance bằng nhau chỉ khi _tất cả_ các trường bằng nhau, và các instance không bằng nhau nếu _bất kỳ_ trường nào không bằng nhau. Khi derive trên enum, mỗi variant bằng chính nó và không bằng các variant khác.

Trait `PartialEq` là bắt buộc, chẳng hạn, với việc dùng macro `assert_eq!`, cần có khả năng so sánh hai instance của một kiểu về sự bằng nhau.

Trait `Eq` không có phương thức. Mục đích của nó là báo hiệu rằng với mọi giá trị của kiểu được chú thích, giá trị đó bằng chính nó. Trait `Eq` chỉ có thể được áp dụng cho các kiểu cũng cài đặt `PartialEq`, dù không phải mọi kiểu cài đặt `PartialEq` đều có thể cài đặt `Eq`. Một ví dụ là các kiểu số dấu phẩy động: cài đặt của số dấu phẩy động quy định rằng hai instance của giá trị not-a-number (`NaN`) không bằng nhau.

Một ví dụ về khi `Eq` là bắt buộc là cho các khóa trong một `HashMap<K, V>` để `HashMap<K, V>` có thể biết hai khóa có giống nhau không.

### `PartialOrd` và `Ord` cho so sánh thứ tự {#partialord-and-ord-for-ordering-comparisons}

Trait `PartialOrd` cho phép bạn so sánh các instance của một kiểu cho mục đích sắp xếp. Một kiểu cài đặt `PartialOrd` có thể được dùng với các toán tử `<`, `>`, `<=` và `>=`. Bạn chỉ có thể áp dụng trait `PartialOrd` cho các kiểu cũng cài đặt `PartialEq`.

Derive `PartialOrd` cài đặt phương thức `partial_cmp`, trả về một `Option<Ordering>` sẽ là `None` khi các giá trị được đưa không tạo ra một thứ tự. Một ví dụ về giá trị không tạo ra thứ tự, dù hầu hết các giá trị của kiểu đó có thể được so sánh, là giá trị dấu phẩy động `NaN`. Gọi `partial_cmp` với bất kỳ số dấu phẩy động nào và giá trị dấu phẩy động `NaN` sẽ trả về `None`.

Khi derive trên struct, `PartialOrd` so sánh hai instance bằng cách so sánh giá trị trong mỗi trường theo thứ tự các trường xuất hiện trong định nghĩa struct. Khi derive trên enum, các variant của enum được khai báo sớm hơn trong định nghĩa enum được coi là nhỏ hơn các variant được liệt kê sau.

Trait `PartialOrd` là bắt buộc, chẳng hạn, cho phương thức `gen_range` từ crate `rand` sinh một giá trị ngẫu nhiên trong khoảng được chỉ định bởi một biểu thức khoảng.

Trait `Ord` cho phép bạn biết rằng với hai giá trị bất kỳ của kiểu được chú thích, một thứ tự hợp lệ sẽ tồn tại. Trait `Ord` cài đặt phương thức `cmp`, trả về một `Ordering` thay vì một `Option<Ordering>` vì một thứ tự hợp lệ luôn khả thi. Bạn chỉ có thể áp dụng trait `Ord` cho các kiểu cũng cài đặt `PartialOrd` và `Eq` (và `Eq` đòi hỏi `PartialEq`). Khi derive trên struct và enum, `cmp` hoạt động giống cách cài đặt derive của `partial_cmp` với `PartialOrd`.

Một ví dụ về khi `Ord` là bắt buộc là khi lưu các giá trị trong một `BTreeSet<T>`, một cấu trúc dữ liệu lưu dữ liệu dựa trên thứ tự sắp xếp của các giá trị.

### `Clone` và `Copy` để nhân đôi giá trị {#clone-and-copy-for-duplicating-values}

Trait `Clone` cho phép bạn tạo tường minh một bản sao sâu của một giá trị, và quá trình nhân đôi có thể liên quan đến việc chạy mã tùy ý và sao chép dữ liệu heap. Xem mục [“Biến và dữ liệu tương tác với Clone”][variables-and-data-interacting-with-clone]<!-- ignore --> ở Chương 4 để biết thêm thông tin về `Clone`.

Derive `Clone` cài đặt phương thức `clone`, khi được cài đặt cho toàn bộ kiểu, gọi `clone` trên từng phần của kiểu. Điều này nghĩa là tất cả các trường hoặc giá trị trong kiểu cũng phải cài đặt `Clone` để derive `Clone`.

Một ví dụ về khi `Clone` là bắt buộc là khi gọi phương thức `to_vec` trên một slice. Slice không sở hữu các instance kiểu mà nó chứa, nhưng vector được trả về từ `to_vec` sẽ cần sở hữu các instance của nó, nên `to_vec` gọi `clone` trên từng phần tử. Do đó, kiểu được lưu trong slice phải cài đặt `Clone`.

Trait `Copy` cho phép bạn nhân đôi một giá trị chỉ bằng cách sao chép các bit được lưu trên stack; không cần mã tùy ý. Xem mục [“Dữ liệu chỉ trên Stack: Copy”][stack-only-data-copy]<!-- ignore --> ở Chương 4 để biết thêm thông tin về `Copy`.

Trait `Copy` không định nghĩa phương thức nào để ngăn lập trình viên nạp chồng các phương thức đó và vi phạm giả định rằng không có mã tùy ý nào đang chạy. Nhờ vậy, mọi lập trình viên có thể giả định rằng sao chép một giá trị sẽ rất nhanh.

Bạn có thể derive `Copy` trên bất kỳ kiểu nào mà tất cả các phần của nó cài đặt `Copy`. Một kiểu cài đặt `Copy` cũng phải cài đặt `Clone` vì một kiểu cài đặt `Copy` có một cài đặt `Clone` tầm thường thực hiện cùng tác vụ như `Copy`.

Trait `Copy` hiếm khi bắt buộc; các kiểu cài đặt `Copy` có sẵn các tối ưu hóa, nghĩa là bạn không phải gọi `clone`, làm mã súc tích hơn.

Mọi thứ khả thi với `Copy` bạn cũng có thể đạt được với `Clone`, nhưng mã có thể chậm hơn hoặc phải dùng `clone` ở một số nơi.

### `Hash` để ánh xạ một giá trị sang giá trị có kích thước cố định {#hash-for-mapping-a-value-to-a-value-of-fixed-size}

Trait `Hash` cho phép bạn lấy một instance của một kiểu có kích thước tùy ý và ánh xạ instance đó sang một giá trị có kích thước cố định bằng một hàm băm. Derive `Hash` cài đặt phương thức `hash`. Cài đặt derive của phương thức `hash` kết hợp kết quả của việc gọi `hash` trên từng phần của kiểu, nghĩa là tất cả các trường hoặc giá trị cũng phải cài đặt `Hash` để derive `Hash`.

Một ví dụ về khi `Hash` là bắt buộc là khi lưu các khóa trong một `HashMap<K, V>` để lưu dữ liệu hiệu quả.

### `Default` cho giá trị mặc định {#default-for-default-values}

Trait `Default` cho phép bạn tạo một giá trị mặc định cho một kiểu. Derive `Default` cài đặt hàm `default`. Cài đặt derive của hàm `default` gọi hàm `default` trên từng phần của kiểu, nghĩa là tất cả các trường hoặc giá trị trong kiểu cũng phải cài đặt `Default` để derive `Default`.

Hàm `Default::default` thường được dùng kết hợp với cú pháp cập nhật struct đã thảo luận trong mục [“Tạo instance từ instance khác bằng cú pháp cập nhật Struct”][creating-instances-from-other-instances-with-struct-update-syntax]<!-- ignore --> ở Chương 5. Bạn có thể tùy chỉnh một vài trường của một struct rồi đặt và dùng một giá trị mặc định cho các trường còn lại bằng cách dùng `..Default::default()`.

Trait `Default` là bắt buộc khi bạn dùng phương thức `unwrap_or_default` trên các instance `Option<T>`, chẳng hạn. Nếu `Option<T>` là `None`, phương thức `unwrap_or_default` sẽ trả về kết quả của `Default::default` cho kiểu `T` được lưu trong `Option<T>`.

[creating-instances-from-other-instances-with-struct-update-syntax]: ch05-01-defining-structs.html#creating-instances-from-other-instances-with-struct-update-syntax
[stack-only-data-copy]: ch04-01-what-is-ownership.html#stack-only-data-copy
[variables-and-data-interacting-with-clone]: ch04-01-what-is-ownership.html#variables-and-data-interacting-with-clone
[custom-derive-macros]: ch20-05-macros.html#custom-derive-macros
