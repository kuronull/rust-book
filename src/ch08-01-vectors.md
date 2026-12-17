## Lưu danh sách giá trị với Vector {#storing-lists-of-values-with-vectors}

Kiểu collection đầu tiên chúng ta sẽ xem là `Vec<T>`, còn gọi là vector. Vector cho phép bạn lưu nhiều hơn một giá trị trong một cấu trúc dữ liệu đơn đặt tất cả các giá trị cạnh nhau trong bộ nhớ. Vector chỉ có thể lưu
các giá trị cùng kiểu. Chúng hữu ích khi bạn có một danh sách các mục, chẳng hạn các dòng văn bản trong một file hoặc giá của các mặt hàng trong giỏ hàng.

### Tạo một Vector mới {#creating-a-new-vector}

Để tạo một vector mới, rỗng, chúng ta gọi hàm `Vec::new`, như trong Listing 8-1.

<Listing number="8-1" caption="Tạo một vector mới, rỗng, để chứa các giá trị kiểu `i32`">

```rust
{{#rustdoc_include ../listings/ch08-common-collections/listing-08-01/src/main.rs:here}}
```

</Listing>

Lưu ý rằng chúng ta thêm một chú thích kiểu ở đây. Vì chúng ta không chèn giá trị nào vào vector này, Rust không biết chúng ta định lưu loại phần tử nào. Đây là một điểm quan trọng. Vector được cài đặt bằng generic; chúng ta
sẽ đề cập cách dùng generic với các kiểu của riêng bạn ở Chương 10. Hiện giờ, hãy biết rằng kiểu `Vec<T>` do thư viện chuẩn cung cấp có thể chứa bất kỳ kiểu nào. Khi chúng ta tạo một vector để chứa một kiểu cụ thể, chúng ta có
thể chỉ định kiểu trong dấu ngoặc nhọn góc. Trong Listing 8-1, chúng ta đã cho Rust biết rằng `Vec<T>` trong `v` sẽ chứa các phần tử kiểu `i32`.

Thường thì bạn sẽ tạo một `Vec<T>` với các giá trị ban đầu, và Rust sẽ suy ra kiểu giá trị bạn muốn lưu, nên bạn hiếm khi cần chú thích kiểu này. Rust tiện lợi cung cấp macro `vec!`, sẽ tạo một vector mới chứa các giá trị
bạn đưa cho nó. Listing 8-2 tạo một `Vec<i32>` mới chứa các giá trị `1`, `2` và `3`. Kiểu số nguyên là `i32` vì đó là kiểu số nguyên mặc định, như chúng ta đã thảo luận ở mục [“Kiểu dữ liệu”][data-types]<!-- ignore -->
của Chương 3.

<Listing number="8-2" caption="Tạo một vector mới chứa các giá trị">

```rust
{{#rustdoc_include ../listings/ch08-common-collections/listing-08-02/src/main.rs:here}}
```

</Listing>

Vì chúng ta đã đưa các giá trị `i32` ban đầu, Rust có thể suy ra rằng kiểu của `v` là `Vec<i32>`, và chú thích kiểu là không cần thiết. Tiếp theo, chúng ta sẽ xem cách sửa đổi một vector.

### Cập nhật một Vector {#updating-a-vector}

Để tạo một vector rồi thêm phần tử vào nó, chúng ta có thể dùng phương thức `push`, như trong Listing 8-3.

<Listing number="8-3" caption="Dùng phương thức `push` để thêm giá trị vào một vector">

```rust
{{#rustdoc_include ../listings/ch08-common-collections/listing-08-03/src/main.rs:here}}
```

</Listing>

Như với mọi biến, nếu chúng ta muốn có thể thay đổi giá trị của nó, chúng ta cần làm nó khả biến bằng từ khóa `mut`, như đã thảo luận ở Chương 3. Các số chúng ta đặt vào bên trong đều có kiểu `i32`, và Rust suy ra điều này
từ dữ liệu, nên chúng ta không cần chú thích `Vec<i32>`.

### Đọc các phần tử của Vector {#reading-elements-of-vectors}

Có hai cách để tham chiếu đến một giá trị được lưu trong vector: thông qua đánh chỉ mục hoặc dùng phương thức `get`. Trong các ví dụ sau, chúng ta đã chú thích kiểu của các giá trị được trả về từ các hàm này để rõ ràng hơn.

Listing 8-4 cho thấy cả hai phương pháp truy cập một giá trị trong vector, với cú pháp đánh chỉ mục và phương thức `get`.

<Listing number="8-4" caption="Dùng cú pháp đánh chỉ mục và dùng phương thức `get` để truy cập một mục trong vector">

```rust
{{#rustdoc_include ../listings/ch08-common-collections/listing-08-04/src/main.rs:here}}
```

</Listing>

Hãy lưu ý một vài chi tiết ở đây. Chúng ta dùng giá trị chỉ số `2` để lấy phần tử thứ ba vì vector được đánh chỉ số bằng số, bắt đầu từ không. Dùng `&` và `[]` cho chúng ta một tham chiếu đến phần tử tại giá trị chỉ số đó.
Khi chúng ta dùng phương thức `get` với chỉ số được truyền làm đối số, chúng ta nhận một `Option<&T>` mà chúng ta có thể dùng với `match`.

Rust cung cấp hai cách này để tham chiếu một phần tử để bạn có thể chọn cách chương trình hoạt động khi bạn cố dùng giá trị chỉ số nằm ngoài phạm vi các phần tử hiện có. Ví dụ, hãy xem điều gì xảy ra khi chúng ta có một
vector năm phần tử rồi cố truy cập một phần tử tại chỉ số 100 bằng mỗi kỹ thuật, như trong Listing 8-5.

<Listing number="8-5" caption="Cố truy cập phần tử tại chỉ số 100 trong một vector chứa năm phần tử">

```rust,should_panic,panics
{{#rustdoc_include ../listings/ch08-common-collections/listing-08-05/src/main.rs:here}}
```

</Listing>

Khi chạy mã này, phương pháp `[]` đầu tiên sẽ khiến chương trình panic vì nó tham chiếu đến một phần tử không tồn tại. Phương pháp này tốt nhất khi bạn muốn chương trình crash nếu có nỗ lực truy cập một phần tử vượt quá
phần cuối của vector.

Khi phương thức `get` được truyền một chỉ số nằm ngoài vector, nó trả về `None` mà không panic. Bạn sẽ dùng phương pháp này nếu việc truy cập một phần tử vượt quá phạm vi của vector có thể thỉnh thoảng xảy ra trong các
trường hợp bình thường. Mã của bạn khi đó sẽ có logic để xử lý việc có `Some(&element)` hoặc `None`, như đã thảo luận ở Chương 6. Ví dụ, chỉ số có thể đến từ một người nhập một số. Nếu họ vô tình nhập một số quá lớn và
chương trình nhận giá trị `None`, bạn có thể cho người dùng biết có bao nhiêu mục trong vector hiện tại và cho họ cơ hội khác để nhập một giá trị hợp lệ. Điều đó sẽ thân thiện với người dùng hơn việc làm crash chương trình
vì một lỗi đánh máy!

Khi chương trình có một tham chiếu hợp lệ, borrow checker thực thi các quy tắc ownership và borrowing (đã đề cập ở Chương 4) để đảm bảo tham chiếu này và mọi tham chiếu khác đến nội dung của vector vẫn hợp lệ. Hãy nhớ quy
tắc nói rằng bạn không thể có tham chiếu khả biến và bất biến trong cùng một phạm vi. Quy tắc đó áp dụng trong Listing 8-6, nơi chúng ta giữ một tham chiếu bất biến đến phần tử đầu tiên trong vector và cố thêm một phần tử
vào cuối. Chương trình này sẽ không chạy được nếu chúng ta cũng cố tham chiếu đến phần tử đó ở phần sau của hàm.

<Listing number="8-6" caption="Cố thêm một phần tử vào vector trong khi giữ một tham chiếu đến một mục">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch08-common-collections/listing-08-06/src/main.rs:here}}
```

</Listing>

Biên dịch mã này sẽ gây ra lỗi sau:

```console
{{#include ../listings/ch08-common-collections/listing-08-06/output.txt}}
```

Mã trong Listing 8-6 có vẻ như nên chạy được: Tại sao một tham chiếu đến phần tử đầu tiên lại quan tâm đến các thay đổi ở cuối vector? Lỗi này là do cách vector hoạt động: vì vector đặt các giá trị cạnh nhau trong bộ nhớ, thêm
một phần tử mới vào cuối vector có thể đòi hỏi cấp phát bộ nhớ mới và sao chép các phần tử cũ sang không gian mới, nếu không đủ chỗ để đặt tất cả các phần tử cạnh nhau tại nơi vector hiện đang được lưu. Trong trường hợp đó,
tham chiếu đến phần tử đầu tiên sẽ trỏ đến bộ nhớ đã bị giải phóng. Các quy tắc borrowing ngăn chương trình rơi vào tình huống đó.

> Lưu ý: Để biết thêm về chi tiết cài đặt của kiểu `Vec<T>`, xem [“The Rustonomicon”][nomicon].

### Duyệt qua các giá trị trong Vector {#iterating-over-the-values-in-a-vector}

Để truy cập lần lượt từng phần tử trong vector, chúng ta sẽ lặp qua tất cả các phần tử thay vì dùng chỉ số để truy cập từng phần tử một. Listing 8-7 cho thấy cách dùng vòng lặp `for` để lấy tham chiếu bất biến đến từng phần
tử trong một vector các giá trị `i32` và in chúng ra.

<Listing number="8-7" caption="In từng phần tử trong vector bằng cách lặp qua các phần tử dùng vòng lặp `for`">

```rust
{{#rustdoc_include ../listings/ch08-common-collections/listing-08-07/src/main.rs:here}}
```

</Listing>

Chúng ta cũng có thể lặp qua các tham chiếu khả biến đến từng phần tử trong một vector khả biến để thực hiện thay đổi cho tất cả các phần tử. Vòng lặp `for` trong Listing 8-8 sẽ cộng `50` vào mỗi phần tử.

<Listing number="8-8" caption="Lặp qua các tham chiếu khả biến đến các phần tử trong một vector">

```rust
{{#rustdoc_include ../listings/ch08-common-collections/listing-08-08/src/main.rs:here}}
```

</Listing>

Để thay đổi giá trị mà tham chiếu khả biến tham chiếu đến, chúng ta phải dùng toán tử giải tham chiếu `*` để đến giá trị trong `i` trước khi có thể dùng toán tử `+=`. Chúng ta sẽ nói thêm về toán tử giải tham chiếu trong mục
[“Lần theo tham chiếu đến giá trị”][deref]<!-- ignore --> của Chương 15.

Việc lặp qua một vector, dù bất biến hay khả biến, là an toàn nhờ các quy tắc của borrow checker. Nếu chúng ta cố chèn hoặc xóa các mục trong thân vòng lặp `for` ở Listing 8-7 và Listing 8-8, chúng ta sẽ nhận một lỗi trình
biên dịch tương tự lỗi nhận được với mã trong Listing 8-6. Tham chiếu đến vector mà vòng lặp `for` giữ ngăn việc sửa đổi đồng thời toàn bộ vector.

### Dùng Enum để lưu nhiều kiểu {#using-an-enum-to-store-multiple-types}

Vector chỉ có thể lưu các giá trị cùng kiểu. Điều này có thể bất tiện; chắc chắn có những trường hợp cần lưu một danh sách các mục thuộc các kiểu khác nhau. May mắn là các variant của một enum được định nghĩa dưới cùng một
kiểu enum, nên khi chúng ta cần một kiểu đại diện cho các phần tử thuộc các kiểu khác nhau, chúng ta có thể định nghĩa và dùng một enum!

Ví dụ, giả sử chúng ta muốn lấy các giá trị từ một hàng trong bảng tính, trong đó một số cột của hàng chứa số nguyên, một số chứa số dấu phẩy động, và một số chứa chuỗi. Chúng ta có thể định nghĩa một enum có các variant chứa
các kiểu giá trị khác nhau, và tất cả các variant enum sẽ được coi là cùng một kiểu: kiểu của enum. Sau đó, chúng ta có thể tạo một vector để chứa enum đó và do đó, cuối cùng, chứa các kiểu khác nhau. Chúng ta đã minh họa
điều này trong Listing 8-9.

<Listing number="8-9" caption="Định nghĩa một enum để lưu các giá trị thuộc các kiểu khác nhau trong một vector">

```rust
{{#rustdoc_include ../listings/ch08-common-collections/listing-08-09/src/main.rs:here}}
```

</Listing>

Rust cần biết những kiểu nào sẽ có trong vector tại thời điểm biên dịch để nó biết chính xác lượng bộ nhớ trên heap cần để lưu mỗi phần tử. Chúng ta cũng phải tường minh về những kiểu nào được phép trong vector này. Nếu Rust
cho phép một vector chứa bất kỳ kiểu nào, sẽ có khả năng một hoặc nhiều kiểu gây lỗi với các thao tác thực hiện trên các phần tử của vector. Dùng một enum cộng với biểu thức `match` nghĩa là Rust sẽ đảm bảo tại thời điểm
biên dịch rằng mọi trường hợp khả dĩ đều được xử lý, như đã thảo luận ở Chương 6.

Nếu bạn không biết tập đầy đủ các kiểu mà một chương trình sẽ nhận lúc chạy để lưu trong vector, kỹ thuật enum sẽ không hoạt động. Thay vào đó, bạn có thể dùng trait object, mà chúng ta sẽ đề cập ở Chương 18.

Giờ chúng ta đã thảo luận một số cách phổ biến nhất để dùng vector, hãy nhớ xem lại [tài liệu API][vec-api]<!-- ignore --> cho tất cả các phương thức hữu ích được thư viện chuẩn định nghĩa trên `Vec<T>`. Ví dụ, ngoài `push`,
phương thức `pop` xóa và trả về phần tử cuối cùng.

### Drop một Vector sẽ drop các phần tử của nó {#dropping-a-vector-drops-its-elements}

Như mọi `struct` khác, một vector được giải phóng khi nó đi ra khỏi phạm vi, như được chú thích trong Listing 8-10.

<Listing number="8-10" caption="Cho thấy nơi vector và các phần tử của nó bị drop">

```rust
{{#rustdoc_include ../listings/ch08-common-collections/listing-08-10/src/main.rs:here}}
```

</Listing>

Khi vector bị drop, tất cả nội dung của nó cũng bị drop, nghĩa là các số nguyên nó chứa sẽ được dọn dẹp. Borrow checker đảm bảo rằng mọi tham chiếu đến nội dung của vector chỉ được dùng khi bản thân vector còn hợp lệ.

Hãy chuyển sang kiểu collection tiếp theo: `String`!

[data-types]: ch03-02-data-types.html#data-types
[nomicon]: ../nomicon/vec/vec.html
[vec-api]: ../std/vec/struct.Vec.html
[deref]: ch15-02-deref.html#following-the-pointer-to-the-value-with-the-dereference-operator
