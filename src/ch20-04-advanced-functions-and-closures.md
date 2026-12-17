## Hàm và Closure nâng cao {#advanced-functions-and-closures}

Mục này khám phá một số tính năng nâng cao liên quan đến hàm và closure, bao gồm con trỏ hàm và trả về closure.

### Con trỏ hàm {#function-pointers}

Chúng ta đã nói về cách truyền closure cho hàm; bạn cũng có thể truyền các hàm thông thường cho hàm! Kỹ thuật này hữu ích khi bạn muốn truyền một hàm bạn đã định nghĩa thay vì định nghĩa một closure mới. Hàm được ép thành kiểu `fn` (với chữ _f_ thường), không nên nhầm với trait closure `Fn`. Kiểu `fn` được gọi là _con trỏ hàm (function pointer)_. Truyền hàm bằng con trỏ hàm sẽ cho phép bạn dùng hàm làm đối số cho các hàm khác.

Cú pháp chỉ định một tham số là con trỏ hàm tương tự cú pháp của closure, như trong Listing 20-28, nơi chúng ta đã định nghĩa một hàm `add_one` cộng 1 vào tham số của nó. Hàm `do_twice` nhận hai tham số: một con trỏ hàm đến bất kỳ hàm nào nhận một tham số `i32` và trả về một `i32`, và một giá trị `i32`. Hàm `do_twice` gọi hàm `f` hai lần, truyền cho nó giá trị `arg`, rồi cộng hai kết quả lời gọi hàm lại với nhau. Hàm `main` gọi `do_twice` với các đối số `add_one` và `5`.

<Listing number="20-28" file-name="src/main.rs" caption="Dùng kiểu `fn` để nhận một con trỏ hàm làm đối số">

```rust
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-28/src/main.rs}}
```

</Listing>

Mã này in `The answer is: 12`. Chúng ta chỉ định rằng tham số `f` trong `do_twice` là một `fn` nhận một tham số kiểu `i32` và trả về một `i32`. Sau đó chúng ta có thể gọi `f` trong thân của `do_twice`. Trong `main`, chúng ta có thể truyền tên hàm `add_one` làm đối số đầu tiên cho `do_twice`.

Không như closure, `fn` là một kiểu thay vì một trait, nên chúng ta chỉ định `fn` trực tiếp làm kiểu tham số thay vì khai báo một tham số kiểu generic với một trong các trait `Fn` làm trait bound.

Con trỏ hàm cài đặt cả ba trait closure (`Fn`, `FnMut` và `FnOnce`), nghĩa là bạn luôn có thể truyền một con trỏ hàm làm đối số cho một hàm mong đợi một closure. Tốt nhất là viết các hàm dùng một kiểu generic và một trong các trait closure để các hàm của bạn có thể chấp nhận cả hàm lẫn closure.

Nói vậy, một ví dụ về nơi bạn muốn chỉ chấp nhận `fn` và không chấp nhận closure là khi giao tiếp với mã bên ngoài không có closure: các hàm C có thể chấp nhận hàm làm đối số, nhưng C không có closure.

Làm ví dụ về nơi bạn có thể dùng một closure được định nghĩa tại chỗ hoặc một hàm có tên, hãy xem một cách dùng phương thức `map` do trait `Iterator` trong thư viện chuẩn cung cấp. Để dùng phương thức `map` biến một vector các số thành một vector các chuỗi, chúng ta có thể dùng một closure, như trong Listing 20-29.

<Listing number="20-29" caption="Dùng một closure với phương thức `map` để chuyển số thành chuỗi">

```rust
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-29/src/main.rs:here}}
```

</Listing>

Hoặc chúng ta có thể đặt tên một hàm làm đối số cho `map` thay vì closure. Listing 20-30 cho thấy điều này sẽ trông như thế nào.

<Listing number="20-30" caption="Dùng hàm `String::to_string` với phương thức `map` để chuyển số thành chuỗi">

```rust
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-30/src/main.rs:here}}
```

</Listing>

Lưu ý rằng chúng ta phải dùng cú pháp đầy đủ điều kiện mà chúng ta đã nói trong mục [“Trait nâng cao”][advanced-traits]<!-- ignore --> vì có nhiều hàm tên `to_string` có sẵn.

Ở đây, chúng ta đang dùng hàm `to_string` được định nghĩa trong trait `ToString`, mà thư viện chuẩn đã cài đặt cho bất kỳ kiểu nào cài đặt `Display`.

Hãy nhớ từ mục [“Giá trị enum”][enum-values]<!-- ignore --> ở Chương 6 rằng tên của mỗi variant enum mà chúng ta định nghĩa cũng trở thành một hàm khởi tạo. Chúng ta có thể dùng các hàm khởi tạo này làm con trỏ hàm cài đặt các trait closure, nghĩa là chúng ta có thể chỉ định các hàm khởi tạo làm đối số cho các phương thức nhận closure, như trong Listing 20-31.

<Listing number="20-31" caption="Dùng một bộ khởi tạo enum với phương thức `map` để tạo các instance `Status` từ các số">

```rust
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-31/src/main.rs:here}}
```

</Listing>

Ở đây, chúng ta tạo các instance `Status::Value` dùng từng giá trị `u32` trong khoảng mà `map` được gọi trên đó bằng cách dùng hàm khởi tạo của `Status::Value`. Một số người thích phong cách này và một số người thích dùng closure. Chúng biên dịch thành cùng một mã, nên hãy dùng phong cách nào rõ ràng hơn với bạn.

### Trả về Closure {#returning-closures}

Closure được biểu diễn bằng trait, nghĩa là bạn không thể trả về closure trực tiếp. Trong hầu hết trường hợp bạn có thể muốn trả về một trait, bạn có thể thay vào đó dùng kiểu cụ thể cài đặt trait làm giá trị trả về của hàm. Tuy nhiên, bạn thường không thể làm vậy với closure vì chúng không có một kiểu cụ thể có thể trả về; bạn không được phép dùng con trỏ hàm `fn` làm kiểu trả về nếu closure nắm bắt bất kỳ giá trị nào từ phạm vi của nó, chẳng hạn.

Thay vào đó, bạn thường sẽ dùng cú pháp `impl Trait` mà chúng ta đã học ở Chương 10. Bạn có thể trả về bất kỳ kiểu hàm nào, dùng `Fn`, `FnOnce` và `FnMut`. Ví dụ, mã trong Listing 20-32 sẽ biên dịch tốt.

<Listing number="20-32" caption="Trả về một closure từ một hàm dùng cú pháp `impl Trait`">

```rust
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-32/src/lib.rs}}
```

</Listing>

Tuy nhiên, như chúng ta đã lưu ý trong mục [“Suy luận và chú thích kiểu Closure”][closure-types]<!-- ignore --> ở Chương 13, mỗi closure cũng là một kiểu riêng biệt của chính nó. Nếu bạn cần làm việc với nhiều hàm có cùng chữ ký nhưng cài đặt khác nhau, bạn sẽ cần dùng một trait object cho chúng. Hãy xét điều xảy ra nếu bạn viết mã như trong Listing 20-33.

<Listing file-name="src/main.rs" number="20-33" caption="Tạo một `Vec<T>` các closure được định nghĩa bởi các hàm trả về kiểu `impl Fn`">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-33/src/main.rs}}
```

</Listing>

Ở đây chúng ta có hai hàm, `returns_closure` và `returns_initialized_closure`, cả hai đều trả về `impl Fn(i32) -> i32`. Lưu ý rằng các closure mà chúng trả về là khác nhau, dù chúng cài đặt cùng một kiểu. Nếu chúng ta cố biên dịch điều này, Rust cho chúng ta biết nó sẽ không hoạt động:

```text
{{#include ../listings/ch20-advanced-features/listing-20-33/output.txt}}
```

Thông báo lỗi cho chúng ta biết rằng bất cứ khi nào chúng ta trả về một `impl Trait`, Rust tạo một _kiểu mờ (opaque type)_ duy nhất, một kiểu mà chúng ta không thể thấy chi tiết những gì Rust xây dựng cho chúng ta, cũng không thể đoán kiểu Rust sẽ sinh ra để tự viết. Vì vậy, dù các hàm này trả về các closure cài đặt cùng một trait, `Fn(i32) -> i32`, các kiểu mờ mà Rust sinh ra cho mỗi hàm là khác nhau. (Điều này tương tự cách Rust tạo các kiểu cụ thể khác nhau cho các khối async khác nhau ngay cả khi chúng có cùng kiểu đầu ra, như chúng ta đã thấy trong [“Kiểu `Pin` và trait `Unpin`”][future-types]<!-- ignore --> ở Chương 17.) Chúng ta đã thấy một giải pháp cho vấn đề này vài lần: chúng ta có thể dùng một trait object, như trong Listing 20-34.

<Listing number="20-34" caption="Tạo một `Vec<T>` các closure được định nghĩa bởi các hàm trả về `Box<dyn Fn>` để chúng có cùng kiểu">

```rust
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-34/src/main.rs:here}}
```

</Listing>

Mã này sẽ biên dịch tốt. Để biết thêm về trait object, hãy tham khảo mục [“Dùng Trait Object để trừu tượng hóa hành vi chung”][trait-objects]<!-- ignore --> ở Chương 18.

Tiếp theo, hãy xem macro!

[advanced-traits]: ch20-02-advanced-traits.html#advanced-traits
[enum-values]: ch06-01-defining-an-enum.html#enum-values
[closure-types]: ch13-01-closures.html#closure-type-inference-and-annotation
[future-types]: ch17-03-more-futures.html
[trait-objects]: ch18-02-trait-objects.html
