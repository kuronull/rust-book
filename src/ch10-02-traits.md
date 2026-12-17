<!-- Old headings. Do not remove or links may break. -->

<a id="traits-defining-shared-behavior"></a>

## Định nghĩa hành vi chung với Trait {#defining-shared-behavior-with-traits}

Một _trait_ định nghĩa chức năng mà một kiểu cụ thể có và có thể chia sẻ với các kiểu khác. Chúng ta có thể dùng trait để định nghĩa hành vi chung theo cách trừu tượng. Chúng ta có thể dùng _trait bound_ để chỉ định rằng một kiểu generic có thể là bất kỳ kiểu nào có một hành vi nhất định.

> Lưu ý: Trait tương tự một tính năng thường được gọi là _interface_ ở các ngôn ngữ khác, dù có một số khác biệt.

### Định nghĩa một Trait {#defining-a-trait}

Hành vi của một kiểu gồm các phương thức mà chúng ta có thể gọi trên kiểu đó. Các kiểu khác nhau chia sẻ cùng hành vi nếu chúng ta có thể gọi cùng các phương thức trên tất cả các kiểu đó. Định nghĩa trait là một cách nhóm các chữ ký phương thức lại với nhau để định nghĩa một tập hành vi cần thiết để hoàn thành một mục đích nào đó.

Ví dụ, giả sử chúng ta có nhiều struct chứa nhiều loại và lượng văn bản khác nhau: một struct `NewsArticle` chứa một bản tin được đăng tại một địa điểm cụ thể và một `SocialPost` có thể có tối đa 280 ký tự cùng với metadata cho biết đó là bài đăng mới, bài đăng lại, hay một câu trả lời cho bài đăng khác.

Chúng ta muốn tạo một library crate tổng hợp media tên `aggregator` có thể hiển thị bản tóm tắt của dữ liệu có thể được lưu trong một instance `NewsArticle` hoặc `SocialPost`. Để làm vậy, chúng ta cần một bản tóm tắt từ mỗi kiểu, và chúng ta sẽ yêu cầu bản tóm tắt đó bằng cách gọi phương thức `summarize` trên một instance. Listing 10-12 cho thấy
định nghĩa của một trait `Summary` public biểu diễn hành vi này.

<Listing number="10-12" file-name="src/lib.rs" caption="Một trait `Summary` gồm hành vi được cung cấp bởi phương thức `summarize`">

```rust,noplayground
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/listing-10-12/src/lib.rs}}
```

</Listing>

Ở đây, chúng ta khai báo một trait bằng từ khóa `trait` rồi đến tên của trait, trong trường hợp này là `Summary`. Chúng ta cũng khai báo trait là `pub` để các crate phụ thuộc vào crate này cũng có thể dùng trait này, như chúng ta sẽ thấy trong một vài ví dụ. Bên trong dấu ngoặc nhọn, chúng ta khai báo các chữ ký phương thức mô tả
hành vi của các kiểu cài đặt trait này, trong trường hợp này là `fn summarize(&self) -> String`.

Sau chữ ký phương thức, thay vì cung cấp phần cài đặt trong dấu ngoặc nhọn, chúng ta dùng dấu chấm phẩy. Mỗi kiểu cài đặt trait này phải cung cấp hành vi tùy chỉnh riêng của nó cho thân phương thức. Trình biên dịch sẽ đảm bảo rằng bất kỳ kiểu nào có trait `Summary` đều có phương thức `summarize` được định nghĩa với đúng chữ ký này.

Một trait có thể có nhiều phương thức trong thân của nó: các chữ ký phương thức được liệt kê mỗi dòng một cái, và mỗi dòng kết thúc bằng dấu chấm phẩy.

### Cài đặt một Trait trên một kiểu {#implementing-a-trait-on-a-type}

Giờ chúng ta đã định nghĩa các chữ ký mong muốn của các phương thức của trait `Summary`, chúng ta có thể cài đặt nó trên các kiểu trong trình tổng hợp media của chúng ta. Listing 10-13 cho thấy một cài đặt của trait `Summary` trên struct `NewsArticle` dùng tiêu đề, tác giả và địa điểm để tạo giá trị trả về của `summarize`. Với struct
`SocialPost`, chúng ta định nghĩa `summarize` là tên người dùng theo sau là toàn bộ văn bản của bài đăng, giả định rằng nội dung bài đăng đã được giới hạn ở 280 ký tự.

<Listing number="10-13" file-name="src/lib.rs" caption="Cài đặt trait `Summary` trên các kiểu `NewsArticle` và `SocialPost`">

```rust,noplayground
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/listing-10-13/src/lib.rs:here}}
```

</Listing>

Cài đặt một trait trên một kiểu tương tự cài đặt các phương thức thông thường. Điểm khác biệt là sau `impl`, chúng ta đặt tên trait muốn cài đặt, rồi dùng từ khóa `for`, rồi chỉ định tên kiểu muốn cài đặt trait cho. Trong khối `impl`, chúng ta đặt các chữ ký phương thức mà định nghĩa trait đã định nghĩa. Thay vì thêm dấu chấm phẩy sau mỗi
chữ ký, chúng ta dùng dấu ngoặc nhọn và điền thân phương thức bằng hành vi cụ thể mà chúng ta muốn các phương thức của trait có cho kiểu cụ thể đó.

Giờ thư viện đã cài đặt trait `Summary` trên `NewsArticle` và `SocialPost`, người dùng crate có thể gọi các phương thức trait trên các instance của `NewsArticle` và `SocialPost` theo cùng cách chúng ta gọi các phương thức thông thường. Điểm khác biệt duy nhất là người dùng phải đưa trait vào phạm vi cũng như các kiểu. Đây là một ví dụ về
cách một binary crate có thể dùng library crate `aggregator` của chúng ta:

```rust,ignore
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/no-listing-01-calling-trait-method/src/main.rs}}
```

Mã này in ra `1 new post: horse_ebooks: of course, as you probably already know, people`.

Các crate khác phụ thuộc vào crate `aggregator` cũng có thể đưa trait `Summary` vào phạm vi để cài đặt `Summary` trên các kiểu của riêng chúng. Một hạn chế cần lưu ý là chúng ta chỉ có thể cài đặt một trait trên một kiểu nếu trait hoặc kiểu, hoặc cả hai, là cục bộ của crate của chúng ta. Ví dụ, chúng ta có thể cài đặt các trait của thư
viện chuẩn như `Display` trên một kiểu tùy chỉnh như `SocialPost` như một phần chức năng của crate `aggregator` vì kiểu `SocialPost` là cục bộ của crate `aggregator`. Chúng ta cũng có thể cài đặt `Summary` trên `Vec<T>` trong crate `aggregator` vì trait `Summary` là cục bộ của crate `aggregator`.

Nhưng chúng ta không thể cài đặt trait bên ngoài trên kiểu bên ngoài. Ví dụ, chúng ta không thể cài đặt trait `Display` trên `Vec<T>` trong crate `aggregator`, vì `Display` và `Vec<T>` đều được định nghĩa trong thư viện chuẩn và không cục bộ của crate `aggregator`. Hạn chế này là một phần của một thuộc tính gọi là _coherence_, và cụ thể hơn
là _orphan rule_ (quy tắc mồ côi), được đặt tên như vậy vì kiểu cha không có mặt. Quy tắc này đảm bảo rằng mã của người khác không thể làm hỏng mã của bạn và ngược lại. Nếu không có quy tắc này, hai crate có thể cài đặt cùng một trait cho cùng một kiểu, và Rust sẽ không biết nên dùng cài đặt nào.

<!-- Old headings. Do not remove or links may break. -->

<a id="default-implementations"></a>

### Dùng cài đặt mặc định {#using-default-implementations}

Đôi khi hữu ích khi có hành vi mặc định cho một số hoặc tất cả các phương thức trong một trait thay vì yêu cầu cài đặt cho mọi phương thức trên mọi kiểu. Khi đó, khi chúng ta cài đặt trait trên một kiểu cụ thể, chúng ta có thể giữ hoặc ghi đè hành vi mặc định của từng phương thức.

Trong Listing 10-14, chúng ta chỉ định một chuỗi mặc định cho phương thức `summarize` của trait `Summary` thay vì chỉ định nghĩa chữ ký phương thức, như chúng ta đã làm trong Listing 10-12.

<Listing number="10-14" file-name="src/lib.rs" caption="Định nghĩa trait `Summary` với một cài đặt mặc định của phương thức `summarize`">

```rust,noplayground
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/listing-10-14/src/lib.rs:here}}
```

</Listing>

Để dùng cài đặt mặc định để tóm tắt các instance của `NewsArticle`, chúng ta chỉ định một khối `impl` rỗng với `impl Summary for NewsArticle {}`.

Dù chúng ta không còn định nghĩa phương thức `summarize` trực tiếp trên `NewsArticle`, chúng ta đã cung cấp một cài đặt mặc định và chỉ định rằng `NewsArticle` cài đặt trait `Summary`. Kết quả là, chúng ta vẫn có thể gọi phương thức `summarize` trên một instance của `NewsArticle`, như sau:

```rust,ignore
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/no-listing-02-calling-default-impl/src/main.rs:here}}
```

Mã này in ra `New article available! (Read more...)`.

Việc tạo một cài đặt mặc định không đòi hỏi chúng ta thay đổi gì về cài đặt `Summary` trên `SocialPost` trong Listing 10-13. Lý do là cú pháp để ghi đè một cài đặt mặc định giống với cú pháp để cài đặt một phương thức trait không có cài đặt mặc định.

Các cài đặt mặc định có thể gọi các phương thức khác trong cùng trait, ngay cả khi các phương thức khác đó không có cài đặt mặc định. Theo cách này, một trait có thể cung cấp nhiều chức năng hữu ích và chỉ yêu cầu bên cài đặt chỉ định một phần nhỏ của nó. Ví dụ, chúng ta có thể định nghĩa trait `Summary` có một phương thức `summarize_author`
mà cài đặt của nó là bắt buộc, rồi định nghĩa một phương thức `summarize` có cài đặt mặc định gọi phương thức `summarize_author`:

```rust,noplayground
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/no-listing-03-default-impl-calls-other-methods/src/lib.rs:here}}
```

Để dùng phiên bản `Summary` này, chúng ta chỉ cần định nghĩa `summarize_author` khi cài đặt trait trên một kiểu:

```rust,ignore
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/no-listing-03-default-impl-calls-other-methods/src/lib.rs:impl}}
```

Sau khi chúng ta định nghĩa `summarize_author`, chúng ta có thể gọi `summarize` trên các instance của struct `SocialPost`, và cài đặt mặc định của `summarize` sẽ gọi định nghĩa của `summarize_author` mà chúng ta đã cung cấp. Vì chúng ta đã cài đặt `summarize_author`, trait `Summary` đã cho chúng ta hành vi của phương thức `summarize` mà không
đòi hỏi chúng ta viết thêm mã nào. Đây là hình dạng của nó:

```rust,ignore
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/no-listing-03-default-impl-calls-other-methods/src/main.rs:here}}
```

Mã này in ra `1 new post: (Read more from @horse_ebooks...)`.

Lưu ý rằng không thể gọi cài đặt mặc định từ một cài đặt ghi đè của chính phương thức đó.

<!-- Old headings. Do not remove or links may break. -->

<a id="traits-as-parameters"></a>

### Dùng Trait làm tham số {#using-traits-as-parameters}

Giờ bạn đã biết cách định nghĩa và cài đặt trait, chúng ta có thể khám phá cách dùng trait để định nghĩa các hàm chấp nhận nhiều kiểu khác nhau. Chúng ta sẽ dùng trait `Summary` mà chúng ta đã cài đặt trên các kiểu `NewsArticle` và `SocialPost` trong Listing 10-13 để định nghĩa một hàm `notify` gọi phương thức `summarize` trên tham số `item`
của nó, thuộc một kiểu nào đó cài đặt trait `Summary`. Để làm vậy, chúng ta dùng cú pháp `impl Trait`, như sau:

```rust,ignore
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/no-listing-04-traits-as-parameters/src/lib.rs:here}}
```

Thay vì một kiểu cụ thể cho tham số `item`, chúng ta chỉ định từ khóa `impl` và tên trait. Tham số này chấp nhận bất kỳ kiểu nào cài đặt trait được chỉ định. Trong thân của `notify`, chúng ta có thể gọi bất kỳ phương thức nào trên `item` đến từ trait `Summary`, chẳng hạn `summarize`. Chúng ta có thể gọi `notify` và truyền vào bất kỳ instance
nào của `NewsArticle` hoặc `SocialPost`. Mã gọi hàm với bất kỳ kiểu nào khác, chẳng hạn `String` hoặc `i32`, sẽ không biên dịch được, vì những kiểu đó không cài đặt `Summary`.

<!-- Old headings. Do not remove or links may break. -->

<a id="fixing-the-largest-function-with-trait-bounds"></a>

#### Cú pháp Trait Bound {#trait-bound-syntax}

Cú pháp `impl Trait` hoạt động cho các trường hợp đơn giản nhưng thực ra là đường cú pháp cho một dạng dài hơn được gọi là _trait bound_; nó trông như sau:

```rust,ignore
pub fn notify<T: Summary>(item: &T) {
    println!("Breaking news! {}", item.summarize());
}
```

Dạng dài hơn này tương đương với ví dụ ở mục trước nhưng dài dòng hơn. Chúng ta đặt trait bound cùng với khai báo tham số kiểu generic sau dấu hai chấm và bên trong dấu ngoặc nhọn góc.

Cú pháp `impl Trait` tiện lợi và giúp mã ngắn gọn hơn trong các trường hợp đơn giản, trong khi cú pháp trait bound đầy đủ hơn có thể biểu diễn nhiều sự phức tạp hơn trong các trường hợp khác. Ví dụ, chúng ta có thể có hai tham số cài đặt `Summary`. Làm vậy với cú pháp `impl Trait` trông như sau:

```rust,ignore
pub fn notify(item1: &impl Summary, item2: &impl Summary) {
```

Dùng `impl Trait` là phù hợp nếu chúng ta muốn hàm này cho phép `item1` và `item2` có kiểu khác nhau (miễn là cả hai kiểu đều cài đặt `Summary`). Tuy nhiên, nếu chúng ta muốn buộc cả hai tham số có cùng kiểu, chúng ta phải dùng trait bound, như sau:

```rust,ignore
pub fn notify<T: Summary>(item1: &T, item2: &T) {
```

Kiểu generic `T` được chỉ định làm kiểu của các tham số `item1` và `item2` ràng buộc hàm sao cho kiểu cụ thể của giá trị được truyền làm đối số cho `item1` và `item2` phải giống nhau.

<!-- Old headings. Do not remove or links may break. -->

<a id="specifying-multiple-trait-bounds-with-the--syntax"></a>

#### Nhiều Trait Bound với cú pháp `+` {#multiple-trait-bounds-with-the--syntax}

Chúng ta cũng có thể chỉ định nhiều hơn một trait bound. Giả sử chúng ta muốn `notify` dùng định dạng hiển thị cũng như `summarize` trên `item`: chúng ta chỉ định trong định nghĩa `notify` rằng `item` phải cài đặt cả `Display` và `Summary`. Chúng ta có thể làm vậy bằng cú pháp `+`:

```rust,ignore
pub fn notify(item: &(impl Summary + Display)) {
```

Cú pháp `+` cũng hợp lệ với trait bound trên kiểu generic:

```rust,ignore
pub fn notify<T: Summary + Display>(item: &T) {
```

Với hai trait bound được chỉ định, thân của `notify` có thể gọi `summarize` và dùng `{}` để định dạng `item`.

#### Trait Bound rõ ràng hơn với mệnh đề `where` {#clearer-trait-bounds-with-where-clauses}

Dùng quá nhiều trait bound có những mặt hạn chế của nó. Mỗi generic có trait bound riêng, nên các hàm có nhiều tham số kiểu generic có thể chứa rất nhiều thông tin trait bound giữa tên hàm và danh sách tham số của nó, làm chữ ký hàm khó đọc. Vì lý do này, Rust có cú pháp thay thế để chỉ định trait bound bên trong một mệnh đề `where` sau
chữ ký hàm. Vì vậy, thay vì viết:

```rust,ignore
fn some_function<T: Display + Clone, U: Clone + Debug>(t: &T, u: &U) -> i32 {
```

chúng ta có thể dùng mệnh đề `where`, như sau:

```rust,ignore
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/no-listing-07-where-clause/src/lib.rs:here}}
```

Chữ ký của hàm này ít lộn xộn hơn: tên hàm, danh sách tham số và kiểu trả về nằm gần nhau, tương tự một hàm không có nhiều trait bound.

### Trả về các kiểu cài đặt Trait {#returning-types-that-implement-traits}

Chúng ta cũng có thể dùng cú pháp `impl Trait` ở vị trí trả về để trả về một giá trị thuộc một kiểu nào đó cài đặt một trait, như trình bày ở đây:

```rust,ignore
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/no-listing-05-returning-impl-trait/src/lib.rs:here}}
```

Bằng cách dùng `impl Summary` cho kiểu trả về, chúng ta chỉ định rằng hàm `returns_summarizable` trả về một kiểu nào đó cài đặt trait `Summary` mà không nêu tên kiểu cụ thể. Trong trường hợp này, `returns_summarizable` trả về một `SocialPost`, nhưng mã gọi hàm này không cần biết điều đó.

Khả năng chỉ định kiểu trả về chỉ bằng trait mà nó cài đặt đặc biệt hữu ích trong ngữ cảnh của closure và iterator, mà chúng ta đề cập ở Chương 13. Closure và iterator tạo ra các kiểu chỉ trình biên dịch biết hoặc các kiểu rất dài để chỉ định. Cú pháp `impl Trait` cho phép bạn chỉ định ngắn gọn rằng một hàm trả về một kiểu nào đó cài đặt trait
`Iterator` mà không cần viết ra một kiểu rất dài.

Tuy nhiên, bạn chỉ có thể dùng `impl Trait` nếu bạn trả về một kiểu duy nhất. Ví dụ, mã này trả về `NewsArticle` hoặc `SocialPost` với kiểu trả về được chỉ định là `impl Summary` sẽ không hoạt động:

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/no-listing-06-impl-trait-returns-one-type/src/lib.rs:here}}
```

Trả về `NewsArticle` hoặc `SocialPost` không được phép do các hạn chế xung quanh cách cú pháp `impl Trait` được cài đặt trong trình biên dịch. Chúng ta sẽ đề cập cách viết hàm có hành vi này trong mục [“Dùng Trait Object để trừu tượng hóa hành vi chung”][trait-objects]<!-- ignore --> của Chương 18.

### Dùng Trait Bound để cài đặt phương thức có điều kiện {#using-trait-bounds-to-conditionally-implement-methods}

Bằng cách dùng trait bound với một khối `impl` dùng các tham số kiểu generic, chúng ta có thể cài đặt phương thức có điều kiện cho các kiểu cài đặt các trait được chỉ định. Ví dụ, kiểu `Pair<T>` trong Listing 10-15 luôn cài đặt hàm `new` để trả về một instance mới của `Pair<T>` (hãy nhớ từ mục [“Cú pháp phương thức”][methods]<!-- ignore -->
ở Chương 5 rằng `Self` là một bí danh cho kiểu của khối `impl`, trong trường hợp này là `Pair<T>`). Nhưng trong khối `impl` tiếp theo, `Pair<T>` chỉ cài đặt phương thức `cmp_display` nếu kiểu bên trong `T` của nó cài đặt trait `PartialOrd` cho phép so sánh _và_ trait `Display` cho phép in.

<Listing number="10-15" file-name="src/lib.rs" caption="Cài đặt phương thức có điều kiện trên một kiểu generic tùy theo trait bound">

```rust,noplayground
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/listing-10-15/src/lib.rs}}
```

</Listing>

Chúng ta cũng có thể cài đặt có điều kiện một trait cho bất kỳ kiểu nào cài đặt một trait khác. Các cài đặt của một trait trên bất kỳ kiểu nào thỏa mãn các trait bound được gọi là _blanket implementation_ và được dùng rộng rãi trong thư viện chuẩn của Rust. Ví dụ, thư viện chuẩn cài đặt trait `ToString` trên bất kỳ kiểu nào cài đặt trait
`Display`. Khối `impl` trong thư viện chuẩn trông tương tự mã này:

```rust,ignore
impl<T: Display> ToString for T {
    // --snip--
}
```

Vì thư viện chuẩn có blanket implementation này, chúng ta có thể gọi phương thức `to_string` được định nghĩa bởi trait `ToString` trên bất kỳ kiểu nào cài đặt trait `Display`. Ví dụ, chúng ta có thể biến số nguyên thành các giá trị `String` tương ứng như sau vì số nguyên cài đặt `Display`:

```rust
let s = 3.to_string();
```

Blanket implementation xuất hiện trong tài liệu của trait ở mục “Implementors”.

Trait và trait bound cho phép chúng ta viết mã dùng các tham số kiểu generic để giảm trùng lặp nhưng cũng chỉ định cho trình biên dịch rằng chúng ta muốn kiểu generic có hành vi cụ thể. Trình biên dịch sau đó có thể dùng thông tin trait bound để kiểm tra rằng tất cả các kiểu cụ thể được dùng với mã của chúng ta cung cấp đúng hành vi. Trong các
ngôn ngữ định kiểu động, chúng ta sẽ nhận lỗi lúc chạy nếu gọi một phương thức trên một kiểu không định nghĩa phương thức đó. Nhưng Rust chuyển các lỗi này sang thời điểm biên dịch để chúng ta buộc phải sửa vấn đề trước khi mã thậm chí có thể chạy. Ngoài ra, chúng ta không phải viết mã kiểm tra hành vi lúc chạy, vì chúng ta đã kiểm tra lúc
biên dịch. Làm vậy cải thiện hiệu năng mà không phải từ bỏ tính linh hoạt của generic.

[trait-objects]: ch18-02-trait-objects.html#using-trait-objects-to-abstract-over-shared-behavior
[methods]: ch05-03-method-syntax.html#method-syntax
