## Trait nâng cao {#advanced-traits}

Chúng ta lần đầu đề cập trait trong mục [“Định nghĩa hành vi chung với Trait”][traits]<!-- ignore --> ở Chương 10, nhưng chúng ta chưa thảo luận các chi tiết nâng cao hơn. Giờ bạn đã biết nhiều hơn về Rust, chúng ta có thể đi vào chi tiết cụ thể.

<!-- Old headings. Do not remove or links may break. -->

<a id="specifying-placeholder-types-in-trait-definitions-with-associated-types"></a>
<a id="associated-types"></a>

### Định nghĩa Trait với Associated Type {#defining-traits-with-associated-types}

_Associated type_ (kiểu liên kết) kết nối một chỗ giữ chỗ kiểu với một trait để các định nghĩa phương thức của trait có thể dùng các kiểu giữ chỗ này trong chữ ký của chúng. Bên cài đặt một trait sẽ chỉ định kiểu cụ thể được dùng thay cho kiểu giữ chỗ cho cài đặt cụ thể đó. Nhờ vậy, chúng ta có thể định nghĩa một trait dùng một số kiểu mà không cần biết chính xác các kiểu đó là gì cho đến khi trait được cài đặt.

Chúng ta đã mô tả hầu hết các tính năng nâng cao trong chương này là hiếm khi cần. Associated type nằm ở đâu đó giữa: chúng được dùng hiếm hơn các tính năng được giải thích ở phần còn lại của cuốn sách nhưng phổ biến hơn nhiều tính năng khác được thảo luận trong chương này.

Một ví dụ về trait có associated type là trait `Iterator` mà thư viện chuẩn cung cấp. Associated type có tên `Item` và đại diện cho kiểu của các giá trị mà kiểu cài đặt trait `Iterator` đang lặp qua. Định nghĩa của trait `Iterator` như trong Listing 20-13.

<Listing number="20-13" caption="Định nghĩa của trait `Iterator` có associated type `Item`">

```rust,noplayground
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-13/src/lib.rs}}
```

</Listing>

Kiểu `Item` là một chỗ giữ chỗ, và định nghĩa của phương thức `next` cho thấy nó sẽ trả về các giá trị kiểu `Option<Self::Item>`. Bên cài đặt trait `Iterator` sẽ chỉ định kiểu cụ thể cho `Item`, và phương thức `next` sẽ trả về một `Option` chứa một giá trị của kiểu cụ thể đó.

Associated type có vẻ là một khái niệm tương tự generic, ở chỗ generic cho phép chúng ta định nghĩa một hàm mà không chỉ định các kiểu nó có thể xử lý. Để xem xét sự khác biệt giữa hai khái niệm, chúng ta sẽ xem một cài đặt của trait `Iterator` trên một kiểu tên `Counter` chỉ định kiểu `Item` là `u32`:

<Listing file-name="src/lib.rs">

```rust,ignore
{{#rustdoc_include ../listings/ch20-advanced-features/no-listing-22-iterator-on-counter/src/lib.rs:ch19}}
```

</Listing>

Cú pháp này có vẻ tương đương với cú pháp của generic. Vậy, tại sao không chỉ định nghĩa trait `Iterator` bằng generic, như trong Listing 20-14?

<Listing number="20-14" caption="Một định nghĩa giả định của trait `Iterator` dùng generic">

```rust,noplayground
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-14/src/lib.rs}}
```

</Listing>

Sự khác biệt là khi dùng generic, như trong Listing 20-14, chúng ta phải chú thích các kiểu trong mỗi cài đặt; vì chúng ta cũng có thể cài đặt `Iterator<String> for Counter` hoặc bất kỳ kiểu nào khác, chúng ta có thể có nhiều cài đặt của `Iterator` cho `Counter`. Nói cách khác, khi một trait có một tham số generic, nó có thể được cài đặt cho một kiểu nhiều lần, đổi các kiểu cụ thể của các tham số kiểu generic mỗi lần. Khi chúng ta dùng phương thức `next` trên `Counter`, chúng ta sẽ phải cung cấp chú thích kiểu để chỉ ra cài đặt `Iterator` nào chúng ta muốn dùng.

Với associated type, chúng ta không cần chú thích kiểu, vì chúng ta không thể cài đặt một trait trên một kiểu nhiều lần. Trong Listing 20-13 với định nghĩa dùng associated type, chúng ta có thể chọn kiểu của `Item` sẽ là gì chỉ một lần vì chỉ có thể có một `impl Iterator for Counter`. Chúng ta không phải chỉ định rằng chúng ta muốn một iterator các giá trị `u32` ở mọi nơi chúng ta gọi `next` trên `Counter`.

Associated type cũng trở thành một phần của hợp đồng của trait: bên cài đặt trait phải cung cấp một kiểu để thế chỗ cho chỗ giữ chỗ associated type. Associated type thường có một cái tên mô tả cách kiểu sẽ được dùng, và ghi lại associated type trong tài liệu API là một thực hành tốt.

<!-- Old headings. Do not remove or links may break. -->

<a id="default-generic-type-parameters-and-operator-overloading"></a>

### Dùng tham số Generic mặc định và nạp chồng toán tử {#using-default-generic-parameters-and-operator-overloading}

Khi chúng ta dùng tham số kiểu generic, chúng ta có thể chỉ định một kiểu cụ thể mặc định cho kiểu generic. Điều này loại bỏ nhu cầu bên cài đặt trait phải chỉ định một kiểu cụ thể nếu kiểu mặc định hoạt động tốt. Bạn chỉ định một kiểu mặc định khi khai báo một kiểu generic bằng cú pháp `<PlaceholderType=ConcreteType>`.

Một ví dụ tuyệt vời về tình huống kỹ thuật này hữu ích là với _nạp chồng toán tử (operator overloading)_, trong đó bạn tùy chỉnh hành vi của một toán tử (chẳng hạn `+`) trong các tình huống cụ thể.

Rust không cho phép bạn tạo toán tử của riêng mình hoặc nạp chồng các toán tử tùy ý. Nhưng bạn có thể nạp chồng các thao tác và trait tương ứng được liệt kê trong `std::ops` bằng cách cài đặt các trait gắn với toán tử. Ví dụ, trong Listing 20-15, chúng ta nạp chồng toán tử `+` để cộng hai instance `Point` với nhau. Chúng ta làm điều này bằng cách cài đặt trait `Add` trên một struct `Point`.

<Listing number="20-15" file-name="src/main.rs" caption="Cài đặt trait `Add` để nạp chồng toán tử `+` cho các instance `Point`">

```rust
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-15/src/main.rs}}
```

</Listing>

Phương thức `add` cộng các giá trị `x` của hai instance `Point` và các giá trị `y` của hai instance `Point` để tạo một `Point` mới. Trait `Add` có một associated type tên `Output` xác định kiểu được trả về từ phương thức `add`.

Kiểu generic mặc định trong mã này nằm trong trait `Add`. Đây là định nghĩa của nó:

```rust
trait Add<Rhs=Self> {
    type Output;

    fn add(self, rhs: Rhs) -> Self::Output;
}
```

Mã này nhìn chung hẳn quen thuộc: một trait với một phương thức và một associated type. Phần mới là `Rhs=Self`: cú pháp này được gọi là _tham số kiểu mặc định (default type parameters)_. Tham số kiểu generic `Rhs` (viết tắt của “right-hand side” - vế phải) định nghĩa kiểu của tham số `rhs` trong phương thức `add`. Nếu chúng ta không chỉ định một kiểu cụ thể cho `Rhs` khi cài đặt trait `Add`, kiểu của `Rhs` sẽ mặc định là `Self`, sẽ là kiểu chúng ta đang cài đặt `Add` trên đó.

Khi chúng ta cài đặt `Add` cho `Point`, chúng ta đã dùng mặc định cho `Rhs` vì chúng ta muốn cộng hai instance `Point`. Hãy xem một ví dụ về cài đặt trait `Add` nơi chúng ta muốn tùy chỉnh kiểu `Rhs` thay vì dùng mặc định.

Chúng ta có hai struct, `Millimeters` và `Meters`, chứa các giá trị với các đơn vị khác nhau. Việc bọc mỏng một kiểu có sẵn trong một struct khác này được gọi là _mẫu newtype_, mà chúng ta mô tả chi tiết hơn trong mục [“Cài đặt Trait bên ngoài với mẫu Newtype”][newtype]<!-- ignore -->. Chúng ta muốn cộng các giá trị tính bằng milimét với các giá trị tính bằng mét và để cài đặt của `Add` thực hiện việc chuyển đổi đúng. Chúng ta có thể cài đặt `Add` cho `Millimeters` với `Meters` làm `Rhs`, như trong Listing 20-16.

<Listing number="20-16" file-name="src/lib.rs" caption="Cài đặt trait `Add` trên `Millimeters` để cộng `Millimeters` và `Meters`">

```rust,noplayground
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-16/src/lib.rs}}
```

</Listing>

Để cộng `Millimeters` và `Meters`, chúng ta chỉ định `impl Add<Meters>` để đặt giá trị của tham số kiểu `Rhs` thay vì dùng mặc định là `Self`.

Bạn sẽ dùng tham số kiểu mặc định theo hai cách chính:

1. Để mở rộng một kiểu mà không làm hỏng mã hiện có
2. Để cho phép tùy chỉnh trong các trường hợp cụ thể mà hầu hết người dùng sẽ không cần

Trait `Add` của thư viện chuẩn là ví dụ cho mục đích thứ hai: thường bạn sẽ cộng hai kiểu giống nhau, nhưng trait `Add` cung cấp khả năng tùy chỉnh vượt quá điều đó. Dùng một tham số kiểu mặc định trong định nghĩa trait `Add` nghĩa là bạn không phải chỉ định tham số bổ sung hầu hết thời gian. Nói cách khác, một chút mã khuôn mẫu cài đặt là không cần thiết, làm cho trait dễ dùng hơn.

Mục đích đầu tiên tương tự mục đích thứ hai nhưng ngược lại: nếu bạn muốn thêm một tham số kiểu vào một trait có sẵn, bạn có thể cho nó một giá trị mặc định để cho phép mở rộng chức năng của trait mà không làm hỏng mã cài đặt hiện có.

<!-- Old headings. Do not remove or links may break. -->

<a id="fully-qualified-syntax-for-disambiguation-calling-methods-with-the-same-name"></a>
<a id="disambiguating-between-methods-with-the-same-name"></a>

### Phân biệt giữa các phương thức cùng tên {#disambiguating-between-identically-named-methods}

Không có gì trong Rust ngăn một trait có một phương thức cùng tên với phương thức của trait khác, cũng không ngăn bạn cài đặt cả hai trait trên một kiểu. Cũng có thể cài đặt một phương thức trực tiếp trên kiểu cùng tên với các phương thức từ trait.

Khi gọi các phương thức cùng tên, bạn sẽ cần cho Rust biết bạn muốn dùng cái nào. Hãy xét mã trong Listing 20-17 nơi chúng ta đã định nghĩa hai trait, `Pilot` và `Wizard`, đều có một phương thức gọi là `fly`. Sau đó chúng ta cài đặt cả hai trait trên một kiểu `Human` vốn đã có một phương thức tên `fly` được cài đặt trên nó. Mỗi phương thức `fly` làm một việc khác nhau.

<Listing number="20-17" file-name="src/main.rs" caption="Hai trait được định nghĩa có phương thức `fly` và được cài đặt trên kiểu `Human`, và một phương thức `fly` được cài đặt trực tiếp trên `Human`.">

```rust
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-17/src/main.rs:here}}
```

</Listing>

Khi chúng ta gọi `fly` trên một instance của `Human`, trình biên dịch mặc định gọi phương thức được cài đặt trực tiếp trên kiểu, như trong Listing 20-18.

<Listing number="20-18" file-name="src/main.rs" caption="Gọi `fly` trên một instance của `Human`">

```rust
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-18/src/main.rs:here}}
```

</Listing>

Chạy mã này sẽ in `*waving arms furiously*`, cho thấy Rust đã gọi phương thức `fly` được cài đặt trực tiếp trên `Human`.

Để gọi các phương thức `fly` từ trait `Pilot` hoặc trait `Wizard`, chúng ta cần dùng cú pháp tường minh hơn để chỉ định chúng ta muốn nói phương thức `fly` nào. Listing 20-19 minh họa cú pháp này.

<Listing number="20-19" file-name="src/main.rs" caption="Chỉ định phương thức `fly` của trait nào chúng ta muốn gọi">

```rust
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-19/src/main.rs:here}}
```

</Listing>

Chỉ định tên trait trước tên phương thức làm rõ cho Rust cài đặt `fly` nào chúng ta muốn gọi. Chúng ta cũng có thể viết `Human::fly(&person)`, tương đương với `person.fly()` mà chúng ta đã dùng trong Listing 20-19, nhưng cách này hơi dài hơn để viết nếu chúng ta không cần phân biệt.

Chạy mã này in ra như sau:

```console
{{#include ../listings/ch20-advanced-features/listing-20-19/output.txt}}
```

Vì phương thức `fly` nhận một tham số `self`, nếu chúng ta có hai _kiểu_ cùng cài đặt một _trait_, Rust có thể xác định cài đặt nào của trait cần dùng dựa trên kiểu của `self`.

Tuy nhiên, các hàm liên kết không phải phương thức không có tham số `self`. Khi có nhiều kiểu hoặc trait định nghĩa các hàm không phải phương thức với cùng tên hàm, Rust không phải lúc nào cũng biết bạn muốn nói kiểu nào trừ khi bạn dùng cú pháp đầy đủ điều kiện (fully qualified syntax). Ví dụ, trong Listing 20-20, chúng ta tạo một trait cho một trại động vật muốn đặt tên tất cả chó con là Spot. Chúng ta tạo một trait `Animal` với một hàm liên kết không phải phương thức `baby_name`. Trait `Animal` được cài đặt cho struct `Dog`, trên đó chúng ta cũng cung cấp trực tiếp một hàm liên kết không phải phương thức `baby_name`.

<Listing number="20-20" file-name="src/main.rs" caption="Một trait với một hàm liên kết và một kiểu với một hàm liên kết cùng tên cũng cài đặt trait">

```rust
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-20/src/main.rs}}
```

</Listing>

Chúng ta cài đặt mã để đặt tên tất cả chó con là Spot trong hàm liên kết `baby_name` được định nghĩa trên `Dog`. Kiểu `Dog` cũng cài đặt trait `Animal`, mô tả các đặc điểm mà tất cả động vật có. Chó con được gọi là puppy, và điều đó được biểu đạt trong cài đặt của trait `Animal` trên `Dog` trong hàm `baby_name` gắn với trait `Animal`.

Trong `main`, chúng ta gọi hàm `Dog::baby_name`, gọi hàm liên kết được định nghĩa trực tiếp trên `Dog`. Mã này in ra như sau:

```console
{{#include ../listings/ch20-advanced-features/listing-20-20/output.txt}}
```

Kết quả này không phải điều chúng ta muốn. Chúng ta muốn gọi hàm `baby_name` là một phần của trait `Animal` mà chúng ta đã cài đặt trên `Dog` để mã in `A baby dog is called a puppy`. Kỹ thuật chỉ định tên trait mà chúng ta đã dùng trong Listing 20-19 không giúp ở đây; nếu chúng ta đổi `main` thành mã trong Listing 20-21, chúng ta sẽ nhận một lỗi biên dịch.

<Listing number="20-21" file-name="src/main.rs" caption="Cố gọi hàm `baby_name` từ trait `Animal`, nhưng Rust không biết dùng cài đặt nào">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-21/src/main.rs:here}}
```

</Listing>

Vì `Animal::baby_name` không có tham số `self`, và có thể có các kiểu khác cài đặt trait `Animal`, Rust không thể xác định chúng ta muốn cài đặt nào của `Animal::baby_name`. Chúng ta sẽ nhận lỗi trình biên dịch này:

```console
{{#include ../listings/ch20-advanced-features/listing-20-21/output.txt}}
```

Để phân biệt và cho Rust biết rằng chúng ta muốn dùng cài đặt của `Animal` cho `Dog` thay vì cài đặt của `Animal` cho một kiểu khác, chúng ta cần dùng cú pháp đầy đủ điều kiện. Listing 20-22 minh họa cách dùng cú pháp đầy đủ điều kiện.

<Listing number="20-22" file-name="src/main.rs" caption="Dùng cú pháp đầy đủ điều kiện để chỉ định rằng chúng ta muốn gọi hàm `baby_name` từ trait `Animal` như được cài đặt trên `Dog`">

```rust
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-22/src/main.rs:here}}
```

</Listing>

Chúng ta đang cung cấp cho Rust một chú thích kiểu trong dấu ngoặc nhọn góc, cho biết chúng ta muốn gọi phương thức `baby_name` từ trait `Animal` như được cài đặt trên `Dog` bằng cách nói rằng chúng ta muốn đối xử kiểu `Dog` như một `Animal` cho lời gọi hàm này. Mã này giờ sẽ in điều chúng ta muốn:

```console
{{#include ../listings/ch20-advanced-features/listing-20-22/output.txt}}
```

Nhìn chung, cú pháp đầy đủ điều kiện được định nghĩa như sau:

```rust,ignore
<Type as Trait>::function(receiver_if_method, next_arg, ...);
```

Với các hàm liên kết không phải phương thức, sẽ không có `receiver`: chỉ có danh sách các đối số khác. Bạn có thể dùng cú pháp đầy đủ điều kiện ở mọi nơi bạn gọi hàm hoặc phương thức. Tuy nhiên, bạn được phép bỏ qua bất kỳ phần nào của cú pháp này mà Rust có thể xác định từ thông tin khác trong chương trình. Bạn chỉ cần dùng cú pháp dài dòng hơn này trong các trường hợp có nhiều cài đặt dùng cùng tên và Rust cần giúp để xác định cài đặt nào bạn muốn gọi.

<!-- Old headings. Do not remove or links may break. -->

<a id="using-supertraits-to-require-one-traits-functionality-within-another-trait"></a>

### Dùng Supertrait {#using-supertraits}

Đôi khi bạn có thể viết một định nghĩa trait phụ thuộc vào một trait khác: để một kiểu cài đặt trait đầu tiên, bạn muốn yêu cầu kiểu đó cũng cài đặt trait thứ hai. Bạn làm điều này để định nghĩa trait của bạn có thể dùng các mục liên kết của trait thứ hai. Trait mà định nghĩa trait của bạn đang dựa vào được gọi là _supertrait_ của trait của bạn.

Ví dụ, giả sử chúng ta muốn tạo một trait `OutlinePrint` với một phương thức `outline_print` sẽ in một giá trị cho trước được định dạng sao cho nó được đóng khung bằng dấu hoa thị. Tức là, với một struct `Point` cài đặt trait `Display` của thư viện chuẩn để cho ra `(x, y)`, khi chúng ta gọi `outline_print` trên một instance `Point` có `1` cho `x` và `3` cho `y`, nó nên in ra như sau:

```text
**********
*        *
* (1, 3) *
*        *
**********
```

Trong cài đặt của phương thức `outline_print`, chúng ta muốn dùng chức năng của trait `Display`. Do đó, chúng ta cần chỉ định rằng trait `OutlinePrint` sẽ chỉ hoạt động với các kiểu cũng cài đặt `Display` và cung cấp chức năng mà `OutlinePrint` cần. Chúng ta có thể làm điều đó trong định nghĩa trait bằng cách chỉ định `OutlinePrint: Display`. Kỹ thuật này tương tự việc thêm một trait bound vào trait. Listing 20-23 cho thấy một cài đặt của trait `OutlinePrint`.

<Listing number="20-23" file-name="src/main.rs" caption="Cài đặt trait `OutlinePrint` đòi hỏi chức năng từ `Display`">

```rust
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-23/src/main.rs:here}}
```

</Listing>

Vì chúng ta đã chỉ định rằng `OutlinePrint` đòi hỏi trait `Display`, chúng ta có thể dùng hàm `to_string` được tự động cài đặt cho bất kỳ kiểu nào cài đặt `Display`. Nếu chúng ta cố dùng `to_string` mà không thêm dấu hai chấm và chỉ định trait `Display` sau tên trait, chúng ta sẽ nhận một lỗi nói rằng không tìm thấy phương thức nào tên `to_string` cho kiểu `&Self` trong phạm vi hiện tại.

Hãy xem điều xảy ra khi chúng ta cố cài đặt `OutlinePrint` trên một kiểu không cài đặt `Display`, chẳng hạn struct `Point`:

<Listing file-name="src/main.rs">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch20-advanced-features/no-listing-02-impl-outlineprint-for-point/src/main.rs:here}}
```

</Listing>

Chúng ta nhận một lỗi nói rằng `Display` là bắt buộc nhưng chưa được cài đặt:

```console
{{#include ../listings/ch20-advanced-features/no-listing-02-impl-outlineprint-for-point/output.txt}}
```

Để sửa điều này, chúng ta cài đặt `Display` trên `Point` và thỏa mãn ràng buộc mà `OutlinePrint` yêu cầu, như sau:

<Listing file-name="src/main.rs">

```rust
{{#rustdoc_include ../listings/ch20-advanced-features/no-listing-03-impl-display-for-point/src/main.rs:here}}
```

</Listing>

Khi đó, cài đặt trait `OutlinePrint` trên `Point` sẽ biên dịch thành công, và chúng ta có thể gọi `outline_print` trên một instance `Point` để hiển thị nó trong một khung dấu hoa thị.

<!-- Old headings. Do not remove or links may break. -->

<a id="using-the-newtype-pattern-to-implement-external-traits-on-external-types"></a>
<a id="using-the-newtype-pattern-to-implement-external-traits"></a>

### Cài đặt Trait bên ngoài với mẫu Newtype {#implementing-external-traits-with-the-newtype-pattern}

Trong mục [“Cài đặt một Trait trên một kiểu”][implementing-a-trait-on-a-type]<!-- ignore --> ở Chương 10, chúng ta đã đề cập orphan rule nói rằng chúng ta chỉ được phép cài đặt một trait trên một kiểu nếu trait hoặc kiểu, hoặc cả hai, là cục bộ của crate của chúng ta. Có thể lách hạn chế này bằng mẫu newtype, liên quan đến việc tạo một kiểu mới trong một tuple struct. (Chúng ta đã đề cập tuple struct trong mục [“Tạo các kiểu khác nhau bằng tuple struct”][tuple-structs]<!-- ignore --> ở Chương 5.) Tuple struct sẽ có một trường và là một lớp bọc mỏng quanh kiểu mà chúng ta muốn cài đặt một trait. Khi đó, kiểu bọc là cục bộ của crate của chúng ta, và chúng ta có thể cài đặt trait trên lớp bọc. _Newtype_ là một thuật ngữ bắt nguồn từ ngôn ngữ lập trình Haskell. Không có hình phạt hiệu năng lúc chạy khi dùng mẫu này, và kiểu bọc bị lược bỏ tại thời điểm biên dịch.

Làm ví dụ, giả sử chúng ta muốn cài đặt `Display` trên `Vec<T>`, điều mà orphan rule ngăn chúng ta làm trực tiếp vì trait `Display` và kiểu `Vec<T>` được định nghĩa bên ngoài crate của chúng ta. Chúng ta có thể tạo một struct `Wrapper` chứa một instance của `Vec<T>`; khi đó, chúng ta có thể cài đặt `Display` trên `Wrapper` và dùng giá trị `Vec<T>`, như trong Listing 20-24.

<Listing number="20-24" file-name="src/main.rs" caption="Tạo một kiểu `Wrapper` quanh `Vec<String>` để cài đặt `Display`">

```rust
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-24/src/main.rs}}
```

</Listing>

Cài đặt của `Display` dùng `self.0` để truy cập `Vec<T>` bên trong vì `Wrapper` là một tuple struct và `Vec<T>` là phần tử ở chỉ số 0 trong tuple. Khi đó, chúng ta có thể dùng chức năng của trait `Display` trên `Wrapper`.

Nhược điểm của việc dùng kỹ thuật này là `Wrapper` là một kiểu mới, nên nó không có các phương thức của giá trị mà nó đang giữ. Chúng ta sẽ phải cài đặt tất cả các phương thức của `Vec<T>` trực tiếp trên `Wrapper` sao cho các phương thức ủy quyền cho `self.0`, điều này sẽ cho phép chúng ta đối xử với `Wrapper` chính xác như một `Vec<T>`. Nếu chúng ta muốn kiểu mới có mọi phương thức mà kiểu bên trong có, cài đặt trait `Deref` trên `Wrapper` để trả về kiểu bên trong sẽ là một giải pháp (chúng ta đã thảo luận việc cài đặt trait `Deref` trong mục [“Xem con trỏ thông minh như tham chiếu thông thường”][smart-pointer-deref]<!-- ignore --> ở Chương 15). Nếu chúng ta không muốn kiểu `Wrapper` có tất cả các phương thức của kiểu bên trong—ví dụ, để hạn chế hành vi của kiểu `Wrapper`—chúng ta sẽ phải cài đặt thủ công chỉ những phương thức chúng ta muốn.

Mẫu newtype này cũng hữu ích ngay cả khi không liên quan đến trait. Hãy chuyển trọng tâm và xem một số cách nâng cao để tương tác với hệ thống kiểu của Rust.

[newtype]: ch20-02-advanced-traits.html#implementing-external-traits-with-the-newtype-pattern
[implementing-a-trait-on-a-type]: ch10-02-traits.html#implementing-a-trait-on-a-type
[traits]: ch10-02-traits.html
[smart-pointer-deref]: ch15-02-deref.html#treating-smart-pointers-like-regular-references
[tuple-structs]: ch05-01-defining-structs.html#creating-different-types-with-tuple-structs
