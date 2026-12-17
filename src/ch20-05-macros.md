## Macro {#macros}

Chúng ta đã dùng các macro như `println!` xuyên suốt cuốn sách này, nhưng chúng ta chưa khám phá đầy đủ macro là gì và hoạt động ra sao. Thuật ngữ _macro_ chỉ một họ các tính năng trong Rust—macro khai báo (declarative macro) với `macro_rules!` và ba loại macro thủ tục (procedural macro):

- Macro `#[derive]` tùy chỉnh chỉ định mã được thêm bằng thuộc tính `derive` dùng trên struct và enum
- Macro giống thuộc tính (attribute-like) định nghĩa các thuộc tính tùy chỉnh dùng được trên bất kỳ mục nào
- Macro giống hàm (function-like) trông như lời gọi hàm nhưng thao tác trên các token được chỉ định làm đối số của nó

Chúng ta sẽ nói về từng loại lần lượt, nhưng trước tiên, hãy xem vì sao chúng ta thậm chí cần macro khi đã có hàm.

### Sự khác biệt giữa Macro và Hàm {#the-difference-between-macros-and-functions}

Về cơ bản, macro là một cách viết mã mà viết ra mã khác, được gọi là _metaprogramming_ (siêu lập trình). Trong Phụ lục C, chúng ta thảo luận thuộc tính `derive`, sinh ra một cài đặt của nhiều trait khác nhau cho bạn. Chúng ta cũng đã dùng các macro `println!` và `vec!` xuyên suốt cuốn sách. Tất cả các macro này _mở rộng_ để tạo ra nhiều mã hơn mã bạn đã viết thủ công.

Metaprogramming hữu ích để giảm lượng mã bạn phải viết và bảo trì, đó cũng là một trong những vai trò của hàm. Tuy nhiên, macro có một số khả năng bổ sung mà hàm không có.

Chữ ký hàm phải khai báo số lượng và kiểu của các tham số mà hàm có. Ngược lại, macro có thể nhận một số lượng tham số thay đổi: chúng ta có thể gọi `println!("hello")` với một đối số hoặc `println!("hello {}", name)` với hai đối số. Ngoài ra, macro được mở rộng trước khi trình biên dịch diễn giải ý nghĩa của mã, nên một macro có thể, chẳng hạn, cài đặt một trait trên một kiểu cho trước. Hàm thì không thể, vì nó được gọi lúc chạy và một trait cần được cài đặt tại thời điểm biên dịch.

Nhược điểm của việc cài đặt một macro thay vì một hàm là định nghĩa macro phức tạp hơn định nghĩa hàm vì bạn đang viết mã Rust mà viết mã Rust. Do sự gián tiếp này, định nghĩa macro nhìn chung khó đọc, khó hiểu và khó bảo trì hơn định nghĩa hàm.

Một khác biệt quan trọng khác giữa macro và hàm là bạn phải định nghĩa macro hoặc đưa chúng vào phạm vi _trước khi_ bạn gọi chúng trong một file, trái với hàm mà bạn có thể định nghĩa ở bất kỳ đâu và gọi ở bất kỳ đâu.

<!-- Old headings. Do not remove or links may break. -->

<a id="declarative-macros-with-macro_rules-for-general-metaprogramming"></a>

### Macro khai báo cho siêu lập trình tổng quát {#declarative-macros-for-general-metaprogramming}

Dạng macro được dùng rộng rãi nhất trong Rust là _macro khai báo (declarative macro)_. Chúng đôi khi cũng được gọi là “macro theo ví dụ (macros by example),” “macro `macro_rules!`,” hoặc đơn giản là “macro.” Về cốt lõi, macro khai báo cho phép bạn viết một thứ tương tự biểu thức `match` của Rust. Như đã thảo luận ở Chương 6, biểu thức `match` là các cấu trúc điều khiển nhận một biểu thức, so sánh giá trị kết quả của biểu thức với các pattern, rồi chạy mã gắn với pattern khớp. Macro cũng so sánh một giá trị với các pattern gắn với mã cụ thể: trong tình huống này, giá trị là mã nguồn Rust nguyên văn được truyền cho macro; các pattern được so sánh với cấu trúc của mã nguồn đó; và mã gắn với mỗi pattern, khi khớp, thay thế mã được truyền cho macro. Tất cả điều này xảy ra trong quá trình biên dịch.

Để định nghĩa một macro, bạn dùng cấu trúc `macro_rules!`. Hãy khám phá cách dùng `macro_rules!` bằng cách xem macro `vec!` được định nghĩa thế nào. Chương 8 đã đề cập cách chúng ta có thể dùng macro `vec!` để tạo một vector mới với các giá trị cụ thể. Ví dụ, macro sau tạo một vector mới chứa ba số nguyên:

```rust
let v: Vec<u32> = vec![1, 2, 3];
```

Chúng ta cũng có thể dùng macro `vec!` để tạo một vector hai số nguyên hoặc một vector năm string slice. Chúng ta sẽ không thể dùng một hàm để làm điều tương tự vì chúng ta sẽ không biết trước số lượng hay kiểu của các giá trị.

Listing 20-35 cho thấy một định nghĩa hơi đơn giản hóa của macro `vec!`.

<Listing number="20-35" file-name="src/lib.rs" caption="Một phiên bản đơn giản hóa của định nghĩa macro `vec!`">

```rust,noplayground
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-35/src/lib.rs}}
```

</Listing>

> Lưu ý: Định nghĩa thực tế của macro `vec!` trong thư viện chuẩn bao gồm mã để cấp phát trước đúng lượng bộ nhớ. Mã đó là một tối ưu hóa mà chúng ta không bao gồm ở đây, để làm ví dụ đơn giản hơn.

Chú thích `#[macro_export]` cho biết macro này nên được làm cho có sẵn bất cứ khi nào crate nơi macro được định nghĩa được đưa vào phạm vi. Không có chú thích này, macro không thể được đưa vào phạm vi.

Sau đó chúng ta bắt đầu định nghĩa macro với `macro_rules!` và tên của macro chúng ta đang định nghĩa _không có_ dấu chấm than. Tên, trong trường hợp này là `vec`, được theo sau bởi dấu ngoặc nhọn biểu thị thân của định nghĩa macro.

Cấu trúc trong thân `vec!` tương tự cấu trúc của một biểu thức `match`. Ở đây chúng ta có một nhánh với pattern `( $( $x:expr ),* )`, theo sau là `=>` và khối mã gắn với pattern này. Nếu pattern khớp, khối mã gắn kèm sẽ được phát ra. Vì đây là pattern duy nhất trong macro này, chỉ có một cách hợp lệ để khớp; bất kỳ pattern nào khác sẽ dẫn đến lỗi. Các macro phức tạp hơn sẽ có nhiều hơn một nhánh.

Cú pháp pattern hợp lệ trong định nghĩa macro khác với cú pháp pattern đã đề cập ở Chương 19 vì pattern macro được khớp với cấu trúc mã Rust thay vì giá trị. Hãy đi qua ý nghĩa của các phần pattern trong Listing 20-29; để biết cú pháp pattern macro đầy đủ, xem [Rust Reference][ref].

Đầu tiên, chúng ta dùng một cặp dấu ngoặc đơn để bao toàn bộ pattern. Chúng ta dùng dấu đô la (`$`) để khai báo một biến trong hệ thống macro sẽ chứa mã Rust khớp với pattern. Dấu đô la làm rõ đây là một biến macro chứ không phải một biến Rust thông thường. Tiếp theo là một cặp dấu ngoặc đơn bắt các giá trị khớp với pattern trong dấu ngoặc để dùng trong mã thay thế. Trong `$()` là `$x:expr`, khớp với bất kỳ biểu thức Rust nào và đặt cho biểu thức tên `$x`.

Dấu phẩy theo sau `$()` cho biết một ký tự phân cách dấu phẩy nguyên văn phải xuất hiện giữa mỗi instance của mã khớp với mã trong `$()`. Dấu `*` chỉ định rằng pattern khớp với không hoặc nhiều lần bất cứ thứ gì đứng trước `*`.

Khi chúng ta gọi macro này với `vec![1, 2, 3];`, pattern `$x` khớp ba lần với ba biểu thức `1`, `2` và `3`.

Bây giờ hãy xem pattern trong thân của mã gắn với nhánh này: `temp_vec.push()` trong `$()*` được sinh ra cho mỗi phần khớp với `$()` trong pattern không hoặc nhiều lần tùy theo pattern khớp bao nhiêu lần. `$x` được thay bằng từng biểu thức khớp. Khi chúng ta gọi macro này với `vec![1, 2, 3];`, mã được sinh ra thay thế lời gọi macro này sẽ như sau:

```rust,ignore
{
    let mut temp_vec = Vec::new();
    temp_vec.push(1);
    temp_vec.push(2);
    temp_vec.push(3);
    temp_vec
}
```

Chúng ta đã định nghĩa một macro có thể nhận bất kỳ số lượng đối số thuộc bất kỳ kiểu nào và có thể sinh mã để tạo một vector chứa các phần tử được chỉ định.

Để tìm hiểu thêm về cách viết macro, hãy tham khảo tài liệu trực tuyến hoặc các nguồn khác, chẳng hạn [“The Little Book of Rust Macros”][tlborm] do Daniel Keep khởi xướng và Lukas Wirth tiếp tục.

### Macro thủ tục để sinh mã từ thuộc tính {#procedural-macros-for-generating-code-from-attributes}

Dạng macro thứ hai là macro thủ tục (procedural macro), hoạt động giống một hàm hơn (và là một loại thủ tục). _Macro thủ tục_ chấp nhận một số mã làm đầu vào, thao tác trên mã đó, và tạo ra một số mã làm đầu ra thay vì khớp với các pattern và thay mã bằng mã khác như macro khai báo. Ba loại macro thủ tục là `derive` tùy chỉnh, giống thuộc tính và giống hàm, và tất cả hoạt động theo cách tương tự.

Khi tạo macro thủ tục, các định nghĩa phải nằm trong crate riêng của chúng với một kiểu crate đặc biệt. Điều này là vì những lý do kỹ thuật phức tạp mà chúng tôi hy vọng sẽ loại bỏ trong tương lai. Trong Listing 20-36, chúng ta cho thấy cách định nghĩa một macro thủ tục, nơi `some_attribute` là một chỗ giữ chỗ để dùng một loại macro cụ thể.

<Listing number="20-36" file-name="src/lib.rs" caption="Một ví dụ định nghĩa một macro thủ tục">

```rust,ignore
use proc_macro::TokenStream;

#[some_attribute]
pub fn some_name(input: TokenStream) -> TokenStream {
}
```

</Listing>

Hàm định nghĩa một macro thủ tục nhận một `TokenStream` làm đầu vào và tạo ra một `TokenStream` làm đầu ra. Kiểu `TokenStream` được định nghĩa bởi crate `proc_macro` đi kèm với Rust và biểu diễn một chuỗi các token. Đây là cốt lõi của macro: mã nguồn mà macro đang thao tác tạo nên `TokenStream` đầu vào, và mã mà macro tạo ra là `TokenStream` đầu ra. Hàm cũng có một thuộc tính gắn vào nó chỉ định loại macro thủ tục nào chúng ta đang tạo. Chúng ta có thể có nhiều loại macro thủ tục trong cùng một crate.

Hãy xem các loại macro thủ tục khác nhau. Chúng ta sẽ bắt đầu với macro `derive` tùy chỉnh rồi giải thích những khác biệt nhỏ làm cho các dạng khác khác đi.

<!-- Old headings. Do not remove or links may break. -->

<a id="how-to-write-a-custom-derive-macro"></a>

### Macro `derive` tùy chỉnh {#custom-derive-macros}

Hãy tạo một crate tên `hello_macro` định nghĩa một trait tên `HelloMacro` với một hàm liên kết tên `hello_macro`. Thay vì bắt người dùng cài đặt trait `HelloMacro` cho từng kiểu của họ, chúng ta sẽ cung cấp một macro thủ tục để người dùng có thể chú thích kiểu của họ bằng `#[derive(HelloMacro)]` để có một cài đặt mặc định của hàm `hello_macro`. Cài đặt mặc định sẽ in `Hello, Macro! My name is TypeName!` với `TypeName` là tên của kiểu mà trait này được định nghĩa trên đó. Nói cách khác, chúng ta sẽ viết một crate cho phép một lập trình viên khác viết mã như Listing 20-37 dùng crate của chúng ta.

<Listing number="20-37" file-name="src/main.rs" caption="Mã mà người dùng crate của chúng ta sẽ có thể viết khi dùng macro thủ tục của chúng ta">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-37/src/main.rs}}
```

</Listing>

Mã này sẽ in `Hello, Macro! My name is Pancakes!` khi chúng ta hoàn tất. Bước đầu tiên là tạo một library crate mới, như sau:

```console
$ cargo new hello_macro --lib
```

Tiếp theo, trong Listing 20-38, chúng ta sẽ định nghĩa trait `HelloMacro` và hàm liên kết của nó.

<Listing file-name="src/lib.rs" number="20-38" caption="Một trait đơn giản mà chúng ta sẽ dùng với macro `derive`">

```rust,noplayground
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-38/hello_macro/src/lib.rs}}
```

</Listing>

Chúng ta có một trait và hàm của nó. Đến đây, người dùng crate của chúng ta có thể cài đặt trait để đạt chức năng mong muốn, như trong Listing 20-39.

<Listing number="20-39" file-name="src/main.rs" caption="Nó sẽ trông thế nào nếu người dùng viết một cài đặt thủ công của trait `HelloMacro`">

```rust,ignore
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-39/pancakes/src/main.rs}}
```

</Listing>

Tuy nhiên, họ sẽ cần viết khối cài đặt cho từng kiểu họ muốn dùng với `hello_macro`; chúng ta muốn giúp họ khỏi phải làm công việc này.

Ngoài ra, chúng ta chưa thể cung cấp cho hàm `hello_macro` một cài đặt mặc định in tên của kiểu mà trait được cài đặt trên đó: Rust không có khả năng phản chiếu (reflection), nên nó không thể tra cứu tên của kiểu lúc chạy. Chúng ta cần một macro để sinh mã tại thời điểm biên dịch.

Bước tiếp theo là định nghĩa macro thủ tục. Tại thời điểm viết, macro thủ tục cần nằm trong crate riêng của chúng. Cuối cùng, hạn chế này có thể được dỡ bỏ. Quy ước để cấu trúc crate và crate macro như sau: với một crate tên `foo`, một crate macro thủ tục `derive` tùy chỉnh được gọi là `foo_derive`. Hãy bắt đầu một crate mới tên `hello_macro_derive` bên trong dự án `hello_macro` của chúng ta:

```console
$ cargo new hello_macro_derive --lib
```

Hai crate của chúng ta liên quan chặt chẽ, nên chúng ta tạo crate macro thủ tục trong thư mục của crate `hello_macro`. Nếu chúng ta đổi định nghĩa trait trong `hello_macro`, chúng ta cũng sẽ phải đổi cài đặt của macro thủ tục trong `hello_macro_derive`. Hai crate sẽ cần được xuất bản riêng, và các lập trình viên dùng các crate này sẽ cần thêm cả hai làm dependency và đưa cả hai vào phạm vi. Thay vào đó, chúng ta có thể để crate `hello_macro` dùng `hello_macro_derive` làm dependency và re-export mã macro thủ tục. Tuy nhiên, cách chúng ta cấu trúc dự án làm cho lập trình viên có thể dùng `hello_macro` ngay cả khi họ không muốn chức năng `derive`.

Chúng ta cần khai báo crate `hello_macro_derive` là một crate macro thủ tục. Chúng ta cũng sẽ cần chức năng từ các crate `syn` và `quote`, như bạn sẽ thấy ngay sau đây, nên chúng ta cần thêm chúng làm dependency. Thêm đoạn sau vào file _Cargo.toml_ của `hello_macro_derive`:

<Listing file-name="hello_macro_derive/Cargo.toml">

```toml
{{#include ../listings/ch20-advanced-features/listing-20-40/hello_macro/hello_macro_derive/Cargo.toml:6:12}}
```

</Listing>

Để bắt đầu định nghĩa macro thủ tục, hãy đặt mã trong Listing 20-40 vào file _src/lib.rs_ của crate `hello_macro_derive`. Lưu ý rằng mã này sẽ không biên dịch cho đến khi chúng ta thêm định nghĩa cho hàm `impl_hello_macro`.

<Listing number="20-40" file-name="hello_macro_derive/src/lib.rs" caption="Mã mà hầu hết các crate macro thủ tục sẽ cần để xử lý mã Rust">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-40/hello_macro/hello_macro_derive/src/lib.rs}}
```

</Listing>

Lưu ý rằng chúng ta đã tách mã thành hàm `hello_macro_derive`, chịu trách nhiệm phân tích `TokenStream`, và hàm `impl_hello_macro`, chịu trách nhiệm biến đổi cây cú pháp: điều này làm việc viết một macro thủ tục tiện hơn. Mã trong hàm ngoài (`hello_macro_derive` trong trường hợp này) sẽ giống nhau cho hầu hết mọi crate macro thủ tục bạn thấy hoặc tạo. Mã bạn chỉ định trong thân của hàm trong (`impl_hello_macro` trong trường hợp này) sẽ khác nhau tùy mục đích của macro thủ tục của bạn.

Chúng ta đã giới thiệu ba crate mới: `proc_macro`, [`syn`][syn]<!-- ignore --> và [`quote`][quote]<!-- ignore -->. Crate `proc_macro` đi kèm với Rust, nên chúng ta không cần thêm nó vào dependency trong _Cargo.toml_. Crate `proc_macro` là API của trình biên dịch cho phép chúng ta đọc và thao tác mã Rust từ mã của chúng ta.

Crate `syn` phân tích mã Rust từ một chuỗi thành một cấu trúc dữ liệu mà chúng ta có thể thực hiện các thao tác trên đó. Crate `quote` biến các cấu trúc dữ liệu `syn` trở lại thành mã Rust. Các crate này làm việc phân tích bất kỳ loại mã Rust nào chúng ta có thể muốn xử lý đơn giản hơn nhiều: viết một trình phân tích đầy đủ cho mã Rust không phải là việc đơn giản.

Hàm `hello_macro_derive` sẽ được gọi khi người dùng thư viện của chúng ta chỉ định `#[derive(HelloMacro)]` trên một kiểu. Điều này khả thi vì chúng ta đã chú thích hàm `hello_macro_derive` ở đây bằng `proc_macro_derive` và chỉ định tên `HelloMacro`, khớp với tên trait của chúng ta; đây là quy ước mà hầu hết macro thủ tục tuân theo.

Hàm `hello_macro_derive` trước hết chuyển `input` từ một `TokenStream` thành một cấu trúc dữ liệu mà sau đó chúng ta có thể diễn giải và thực hiện các thao tác. Đây là nơi `syn` vào cuộc. Hàm `parse` trong `syn` nhận một `TokenStream` và trả về một struct `DeriveInput` biểu diễn mã Rust đã phân tích. Listing 20-41 cho thấy các phần liên quan của struct `DeriveInput` chúng ta nhận được từ việc phân tích chuỗi `struct Pancakes;`.

<Listing number="20-41" caption="Instance `DeriveInput` chúng ta nhận được khi phân tích mã có thuộc tính của macro trong Listing 20-37">

```rust,ignore
DeriveInput {
    // --snip--

    ident: Ident {
        ident: "Pancakes",
        span: #0 bytes(95..103)
    },
    data: Struct(
        DataStruct {
            struct_token: Struct,
            fields: Unit,
            semi_token: Some(
                Semi
            )
        }
    )
}
```

</Listing>

Các trường của struct này cho thấy mã Rust chúng ta đã phân tích là một unit struct với `ident` (_identifier_, nghĩa là tên) là `Pancakes`. Có thêm nhiều trường trên struct này để mô tả mọi loại mã Rust; hãy xem [tài liệu `syn` cho `DeriveInput`][syn-docs] để biết thêm thông tin.

Chẳng bao lâu chúng ta sẽ định nghĩa hàm `impl_hello_macro`, nơi chúng ta sẽ xây dựng mã Rust mới mà chúng ta muốn đưa vào. Nhưng trước khi làm vậy, lưu ý rằng đầu ra của macro `derive` của chúng ta cũng là một `TokenStream`. `TokenStream` được trả về được thêm vào mã mà người dùng crate của chúng ta viết, nên khi họ biên dịch crate của họ, họ sẽ có chức năng bổ sung mà chúng ta cung cấp trong `TokenStream` đã được sửa đổi.

Bạn có thể đã nhận thấy rằng chúng ta đang gọi `unwrap` để khiến hàm `hello_macro_derive` panic nếu lời gọi hàm `syn::parse` thất bại ở đây. Việc macro thủ tục của chúng ta panic khi có lỗi là cần thiết vì các hàm `proc_macro_derive` phải trả về `TokenStream` thay vì `Result` để tuân theo API macro thủ tục. Chúng ta đã đơn giản hóa ví dụ này bằng cách dùng `unwrap`; trong mã production, bạn nên cung cấp các thông báo lỗi cụ thể hơn về điều gì đã sai bằng cách dùng `panic!` hoặc `expect`.

Giờ chúng ta đã có mã để biến mã Rust được chú thích từ một `TokenStream` thành một instance `DeriveInput`, hãy sinh mã cài đặt trait `HelloMacro` trên kiểu được chú thích, như trong Listing 20-42.

<Listing number="20-42" file-name="hello_macro_derive/src/lib.rs" caption="Cài đặt trait `HelloMacro` dùng mã Rust đã phân tích">

```rust,ignore
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-42/hello_macro/hello_macro_derive/src/lib.rs:here}}
```

</Listing>

Chúng ta lấy một instance struct `Ident` chứa tên (identifier) của kiểu được chú thích bằng `ast.ident`. Struct trong Listing 20-41 cho thấy khi chúng ta chạy hàm `impl_hello_macro` trên mã trong Listing 20-37, `ident` chúng ta nhận được sẽ có trường `ident` với giá trị `"Pancakes"`. Do đó, biến `name` trong Listing 20-42 sẽ chứa một instance struct `Ident` mà, khi in ra, sẽ là chuỗi `"Pancakes"`, tên của struct trong Listing 20-37.

Macro `quote!` cho phép chúng ta định nghĩa mã Rust mà chúng ta muốn trả về. Trình biên dịch mong đợi một thứ khác với kết quả trực tiếp của việc thực thi macro `quote!`, nên chúng ta cần chuyển nó thành một `TokenStream`. Chúng ta làm điều này bằng cách gọi phương thức `into`, tiêu thụ biểu diễn trung gian này và trả về một giá trị thuộc kiểu `TokenStream` bắt buộc.

Macro `quote!` cũng cung cấp một số cơ chế tạo khuôn mẫu rất hay: chúng ta có thể nhập `#name`, và `quote!` sẽ thay nó bằng giá trị trong biến `name`. Bạn thậm chí có thể làm một số sự lặp lại tương tự cách macro thông thường hoạt động. Xem [tài liệu của crate `quote`][quote-docs] để có phần giới thiệu kỹ lưỡng.

Chúng ta muốn macro thủ tục của mình sinh một cài đặt của trait `HelloMacro` cho kiểu mà người dùng đã chú thích, mà chúng ta có thể lấy bằng cách dùng `#name`. Cài đặt trait có một hàm `hello_macro`, mà thân của nó chứa chức năng chúng ta muốn cung cấp: in `Hello, Macro! My name is` rồi đến tên của kiểu được chú thích.

Macro `stringify!` dùng ở đây được tích hợp sẵn trong Rust. Nó nhận một biểu thức Rust, chẳng hạn `1 + 2`, và tại thời điểm biên dịch biến biểu thức thành một string literal, chẳng hạn `"1 + 2"`. Điều này khác với `format!` hoặc `println!`, là các macro đánh giá biểu thức rồi biến kết quả thành một `String`. Có khả năng đầu vào `#name` là một biểu thức cần in nguyên văn, nên chúng ta dùng `stringify!`. Dùng `stringify!` cũng tiết kiệm một lần cấp phát bằng cách chuyển `#name` thành một string literal tại thời điểm biên dịch.

Đến đây, `cargo build` nên hoàn tất thành công trong cả `hello_macro` và `hello_macro_derive`. Hãy nối các crate này với mã trong Listing 20-37 để xem macro thủ tục hoạt động! Tạo một dự án binary mới trong thư mục _projects_ của bạn bằng `cargo new pancakes`. Chúng ta cần thêm `hello_macro` và `hello_macro_derive` làm dependency trong _Cargo.toml_ của crate `pancakes`. Nếu bạn đang xuất bản các phiên bản `hello_macro` và `hello_macro_derive` của mình lên [crates.io](https://crates.io/)<!-- ignore -->, chúng sẽ là dependency thông thường; nếu không, bạn có thể chỉ định chúng là dependency `path` như sau:

```toml
{{#include ../listings/ch20-advanced-features/no-listing-21-pancakes/pancakes/Cargo.toml:6:8}}
```

Đặt mã trong Listing 20-37 vào _src/main.rs_, và chạy `cargo run`: nó sẽ in `Hello, Macro! My name is Pancakes!`. Cài đặt của trait `HelloMacro` từ macro thủ tục đã được đưa vào mà crate `pancakes` không cần cài đặt nó; `#[derive(HelloMacro)]` đã thêm cài đặt trait.

Tiếp theo, hãy khám phá các loại macro thủ tục khác khác với macro `derive` tùy chỉnh như thế nào.

### Macro giống thuộc tính {#attribute-like-macros}

Macro giống thuộc tính (attribute-like) tương tự macro `derive` tùy chỉnh, nhưng thay vì sinh mã cho thuộc tính `derive`, chúng cho phép bạn tạo các thuộc tính mới. Chúng cũng linh hoạt hơn: `derive` chỉ hoạt động với struct và enum; thuộc tính có thể được áp dụng cho các mục khác nữa, chẳng hạn hàm. Đây là một ví dụ dùng macro giống thuộc tính. Giả sử bạn có một thuộc tính tên `route` chú thích các hàm khi dùng một web application framework:

```rust,ignore
#[route(GET, "/")]
fn index() {
```

Thuộc tính `#[route]` này sẽ được framework định nghĩa như một macro thủ tục. Chữ ký của hàm định nghĩa macro sẽ trông như thế này:

```rust,ignore
#[proc_macro_attribute]
pub fn route(attr: TokenStream, item: TokenStream) -> TokenStream {
```

Ở đây, chúng ta có hai tham số kiểu `TokenStream`. Tham số đầu là cho nội dung của thuộc tính: phần `GET, "/"`. Tham số thứ hai là thân của mục mà thuộc tính gắn vào: trong trường hợp này, `fn index() {}` và phần còn lại của thân hàm.

Ngoài ra, macro giống thuộc tính hoạt động theo cùng cách như macro `derive` tùy chỉnh: bạn tạo một crate với kiểu crate `proc-macro` và cài đặt một hàm sinh mã bạn muốn!

### Macro giống hàm {#function-like-macros}

Macro giống hàm (function-like) định nghĩa các macro trông như lời gọi hàm. Tương tự macro `macro_rules!`, chúng linh hoạt hơn hàm; ví dụ, chúng có thể nhận số lượng đối số không xác định. Tuy nhiên, macro `macro_rules!` chỉ có thể được định nghĩa bằng cú pháp giống match mà chúng ta đã thảo luận trong mục [“Macro khai báo cho siêu lập trình tổng quát”][decl]<!-- ignore --> ở trên. Macro giống hàm nhận một tham số `TokenStream`, và định nghĩa của chúng thao tác `TokenStream` đó bằng mã Rust như hai loại macro thủ tục kia. Một ví dụ về macro giống hàm là macro `sql!` có thể được gọi như sau:

```rust,ignore
let sql = sql!(SELECT * FROM posts WHERE id=1);
```

Macro này sẽ phân tích câu lệnh SQL bên trong nó và kiểm tra rằng nó đúng cú pháp, một xử lý phức tạp hơn nhiều so với những gì macro `macro_rules!` có thể làm. Macro `sql!` sẽ được định nghĩa như thế này:

```rust,ignore
#[proc_macro]
pub fn sql(input: TokenStream) -> TokenStream {
```

Định nghĩa này tương tự chữ ký của macro `derive` tùy chỉnh: chúng ta nhận các token nằm trong dấu ngoặc đơn và trả về mã chúng ta muốn sinh ra.

## Tóm tắt {#summary}

Phù! Giờ bạn có một số tính năng Rust trong hộp công cụ mà bạn có thể sẽ không dùng thường xuyên, nhưng bạn sẽ biết chúng có sẵn trong những hoàn cảnh rất đặc thù. Chúng ta đã giới thiệu nhiều chủ đề phức tạp để khi bạn gặp chúng trong các gợi ý của thông báo lỗi hoặc trong mã của người khác, bạn có thể nhận ra các khái niệm và cú pháp này. Hãy dùng chương này làm tài liệu tham khảo để dẫn bạn đến các giải pháp.

Tiếp theo, chúng ta sẽ đưa mọi thứ đã thảo luận xuyên suốt cuốn sách vào thực hành và làm thêm một dự án!

[ref]: ../reference/macros-by-example.html
[tlborm]: https://veykril.github.io/tlborm/
[syn]: https://crates.io/crates/syn
[quote]: https://crates.io/crates/quote
[syn-docs]: https://docs.rs/syn/2.0/syn/struct.DeriveInput.html
[quote-docs]: https://docs.rs/quote
[decl]: #declarative-macros-with-macro_rules-for-general-metaprogramming
