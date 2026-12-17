<!-- Old headings. Do not remove or links may break. -->

<a id="closures-anonymous-functions-that-can-capture-their-environment"></a>
<a id="closures-anonymous-functions-that-capture-their-environment"></a>

## Closure {#closures}

Closure của Rust là các hàm ẩn danh mà bạn có thể lưu trong một biến hoặc truyền làm đối số cho các hàm khác. Bạn có thể tạo closure ở một nơi rồi gọi closure ở nơi khác để đánh giá nó trong một ngữ cảnh khác. Không giống hàm, closure có thể nắm bắt (capture) giá trị từ phạm vi mà chúng được định nghĩa. Chúng ta sẽ minh họa cách các tính năng closure này cho phép tái sử dụng mã và tùy chỉnh hành vi.

<!-- Old headings. Do not remove or links may break. -->

<a id="creating-an-abstraction-of-behavior-with-closures"></a>
<a id="refactoring-using-functions"></a>
<a id="refactoring-with-closures-to-store-code"></a>
<a id="capturing-the-environment-with-closures"></a>

### Nắm bắt môi trường {#capturing-the-environment}

Trước tiên chúng ta sẽ xem xét cách dùng closure để nắm bắt các giá trị từ môi trường chúng được định nghĩa để dùng sau. Đây là kịch bản: thỉnh thoảng, công ty áo thun của chúng ta tặng một chiếc áo độc quyền, phiên bản giới hạn cho ai đó trong danh sách gửi thư của chúng ta như một chương trình khuyến mãi. Những người trong danh sách gửi thư có thể tùy chọn thêm màu yêu thích của họ vào hồ sơ. Nếu người được chọn nhận áo miễn phí có đặt màu yêu thích, họ nhận áo màu đó. Nếu người đó chưa chỉ định màu yêu thích, họ nhận màu mà công ty hiện có nhiều nhất.

Có nhiều cách để cài đặt điều này. Với ví dụ này, chúng ta sẽ dùng một enum tên `ShirtColor` có các variant `Red` và `Blue` (giới hạn số màu có sẵn cho đơn giản). Chúng ta biểu diễn kho hàng của công ty bằng một struct `Inventory` có một trường tên `shirts` chứa một `Vec<ShirtColor>` biểu diễn các màu áo hiện còn trong kho. Phương thức `giveaway` được định nghĩa trên `Inventory` nhận tùy chọn màu áo ưa thích của người thắng áo miễn phí, và nó trả về màu áo mà người đó sẽ nhận. Thiết lập này được trình bày trong Listing 13-1.

<Listing number="13-1" file-name="src/main.rs" caption="Tình huống tặng áo của công ty áo thun">

```rust,noplayground
{{#rustdoc_include ../listings/ch13-functional-features/listing-13-01/src/main.rs}}
```

</Listing>

`store` được định nghĩa trong `main` còn hai áo xanh dương và một áo đỏ để phân phát cho chương trình khuyến mãi phiên bản giới hạn này. Chúng ta gọi phương thức `giveaway` cho một người dùng thích áo đỏ và một người dùng không có sở thích nào.

Một lần nữa, mã này có thể được cài đặt theo nhiều cách, và ở đây, để tập trung vào closure, chúng ta bám vào các khái niệm bạn đã học, ngoại trừ thân của phương thức `giveaway` dùng một closure. Trong phương thức `giveaway`, chúng ta nhận sở thích của người dùng làm tham số kiểu `Option<ShirtColor>` và gọi phương thức `unwrap_or_else` trên `user_preference`. [Phương thức `unwrap_or_else` trên `Option<T>`][unwrap-or-else]<!-- ignore --> được thư viện chuẩn định nghĩa. Nó nhận một đối số: một closure không có đối số nào trả về một giá trị `T` (cùng kiểu được lưu trong variant `Some` của `Option<T>`, trong trường hợp này là `ShirtColor`). Nếu `Option<T>` là variant `Some`, `unwrap_or_else` trả về giá trị bên trong `Some`. Nếu `Option<T>` là variant `None`, `unwrap_or_else` gọi closure và trả về giá trị do closure trả về.

Chúng ta chỉ định biểu thức closure `|| self.most_stocked()` làm đối số cho `unwrap_or_else`. Đây là một closure tự nó không nhận tham số nào (nếu closure có tham số, chúng sẽ xuất hiện giữa hai dấu gạch đứng). Thân của closure gọi `self.most_stocked()`. Chúng ta đang định nghĩa closure ở đây, và phần cài đặt của `unwrap_or_else` sẽ đánh giá closure sau nếu kết quả cần đến.

Chạy mã này in ra như sau:

```console
{{#include ../listings/ch13-functional-features/listing-13-01/output.txt}}
```

Một khía cạnh thú vị ở đây là chúng ta đã truyền một closure gọi `self.most_stocked()` trên instance `Inventory` hiện tại. Thư viện chuẩn không cần biết gì về các kiểu `Inventory` hay `ShirtColor` mà chúng ta đã định nghĩa, hay logic chúng ta muốn dùng trong kịch bản này. Closure nắm bắt một tham chiếu bất biến đến instance `Inventory` `self` và truyền nó cùng với mã chúng ta chỉ định cho phương thức `unwrap_or_else`. Ngược lại, hàm không thể nắm bắt môi trường của chúng theo cách này.

<!-- Old headings. Do not remove or links may break. -->

<a id="closure-type-inference-and-annotation"></a>

### Suy luận và chú thích kiểu của Closure {#inferring-and-annotating-closure-types}

Có thêm những khác biệt giữa hàm và closure. Closure thường không yêu cầu bạn chú thích kiểu của các tham số hoặc giá trị trả về như các hàm `fn`. Chú thích kiểu là bắt buộc trên hàm vì các kiểu là một phần của giao diện tường minh được phơi bày cho người dùng của bạn. Định nghĩa giao diện này một cách cứng nhắc là quan trọng để đảm bảo mọi người đồng ý về loại giá trị mà một hàm dùng và trả về. Ngược lại, closure không được dùng trong một giao diện được phơi bày như thế này: chúng được lưu trong biến, và được dùng mà không đặt tên và phơi bày chúng cho người dùng thư viện của chúng ta.

Closure thường ngắn và chỉ liên quan trong một ngữ cảnh hẹp thay vì trong bất kỳ kịch bản tùy ý nào. Trong những ngữ cảnh hạn chế này, trình biên dịch có thể suy ra kiểu của các tham số và kiểu trả về, tương tự cách nó có thể suy ra kiểu của hầu hết các biến (có những trường hợp hiếm mà trình biên dịch cũng cần chú thích kiểu của closure).

Như với biến, chúng ta có thể thêm chú thích kiểu nếu muốn tăng tính tường minh và rõ ràng với cái giá là dài dòng hơn mức cần thiết. Chú thích kiểu cho closure sẽ trông giống định nghĩa trong Listing 13-2. Trong ví dụ này, chúng ta định nghĩa một closure và lưu nó trong một biến thay vì định nghĩa closure tại chỗ chúng ta truyền nó làm đối số, như chúng ta đã làm trong Listing 13-1.

<Listing number="13-2" file-name="src/main.rs" caption="Thêm chú thích kiểu tùy chọn cho các kiểu tham số và giá trị trả về trong closure">

```rust
{{#rustdoc_include ../listings/ch13-functional-features/listing-13-02/src/main.rs:here}}
```

</Listing>

Với chú thích kiểu được thêm vào, cú pháp của closure trông giống cú pháp của hàm hơn. Ở đây, chúng ta định nghĩa một hàm cộng 1 vào tham số của nó và một closure có cùng hành vi, để so sánh. Chúng ta đã thêm một số dấu cách để căn các phần liên quan. Điều này minh họa cú pháp closure tương tự cú pháp hàm ngoại trừ việc dùng dấu gạch đứng và lượng cú pháp là tùy chọn:

```rust,ignore
fn  add_one_v1   (x: u32) -> u32 { x + 1 }
let add_one_v2 = |x: u32| -> u32 { x + 1 };
let add_one_v3 = |x|             { x + 1 };
let add_one_v4 = |x|               x + 1  ;
```

Dòng đầu tiên cho thấy định nghĩa hàm và dòng thứ hai cho thấy định nghĩa closure được chú thích đầy đủ. Ở dòng thứ ba, chúng ta loại bỏ các chú thích kiểu khỏi định nghĩa closure. Ở dòng thứ tư, chúng ta loại bỏ dấu ngoặc nhọn, vốn là tùy chọn vì thân closure chỉ có một biểu thức. Đây đều là các định nghĩa hợp lệ sẽ tạo ra cùng hành vi khi chúng được gọi. Các dòng `add_one_v3` và `add_one_v4` yêu cầu các closure phải được đánh giá để biên dịch được vì các kiểu sẽ được suy ra từ cách dùng của chúng. Điều này tương tự `let v = Vec::new();` cần chú thích kiểu hoặc các giá trị thuộc một kiểu nào đó được chèn vào `Vec` để Rust có thể suy ra kiểu.

Với các định nghĩa closure, trình biên dịch sẽ suy ra một kiểu cụ thể cho mỗi tham số của chúng và cho giá trị trả về của chúng. Ví dụ, Listing 13-3 cho thấy định nghĩa của một closure ngắn chỉ trả về giá trị nó nhận làm tham số. Closure này không hữu ích lắm ngoại trừ cho mục đích của ví dụ này. Lưu ý rằng chúng ta chưa thêm bất kỳ chú thích kiểu nào vào định nghĩa. Vì không có chú thích kiểu, chúng ta có thể gọi closure với bất kỳ kiểu nào, điều chúng ta đã làm ở đây với `String` lần đầu tiên. Nếu sau đó chúng ta cố gọi `example_closure` với một số nguyên, chúng ta sẽ nhận lỗi.

<Listing number="13-3" file-name="src/main.rs" caption="Cố gọi một closure có kiểu được suy ra với hai kiểu khác nhau">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch13-functional-features/listing-13-03/src/main.rs:here}}
```

</Listing>

Trình biên dịch cho chúng ta lỗi này:

```console
{{#include ../listings/ch13-functional-features/listing-13-03/output.txt}}
```

Lần đầu tiên chúng ta gọi `example_closure` với giá trị `String`, trình biên dịch suy ra kiểu của `x` và kiểu trả về của closure là `String`. Các kiểu đó sau đó bị khóa vào closure trong `example_closure`, và chúng ta nhận lỗi kiểu khi lần tiếp theo cố dùng một kiểu khác với cùng closure.

### Nắm bắt tham chiếu hoặc chuyển Ownership {#capturing-references-or-moving-ownership}

Closure có thể nắm bắt giá trị từ môi trường của chúng theo ba cách, ánh xạ trực tiếp đến ba cách một hàm có thể nhận một tham số: mượn bất biến, mượn khả biến, và nhận ownership. Closure sẽ quyết định dùng cách nào trong số này dựa trên điều thân hàm làm với các giá trị được nắm bắt.

Trong Listing 13-4, chúng ta định nghĩa một closure nắm bắt một tham chiếu bất biến đến vector tên `list` vì nó chỉ cần một tham chiếu bất biến để in giá trị.

<Listing number="13-4" file-name="src/main.rs" caption="Định nghĩa và gọi một closure nắm bắt một tham chiếu bất biến">

```rust
{{#rustdoc_include ../listings/ch13-functional-features/listing-13-04/src/main.rs}}
```

</Listing>

Ví dụ này cũng minh họa rằng một biến có thể gắn với một định nghĩa closure, và chúng ta có thể gọi closure sau đó bằng cách dùng tên biến và dấu ngoặc đơn như thể tên biến là tên hàm.

Vì chúng ta có thể có nhiều tham chiếu bất biến đến `list` cùng lúc, `list` vẫn có thể truy cập từ mã trước định nghĩa closure, sau định nghĩa closure nhưng trước khi closure được gọi, và sau khi closure được gọi. Mã này biên dịch, chạy và in ra:

```console
{{#include ../listings/ch13-functional-features/listing-13-04/output.txt}}
```

Tiếp theo, trong Listing 13-5, chúng ta đổi thân closure để nó thêm một phần tử vào vector `list`. Closure giờ nắm bắt một tham chiếu khả biến.

<Listing number="13-5" file-name="src/main.rs" caption="Định nghĩa và gọi một closure nắm bắt một tham chiếu khả biến">

```rust
{{#rustdoc_include ../listings/ch13-functional-features/listing-13-05/src/main.rs}}
```

</Listing>

Mã này biên dịch, chạy và in ra:

```console
{{#include ../listings/ch13-functional-features/listing-13-05/output.txt}}
```

Lưu ý rằng không còn `println!` nào giữa định nghĩa và lời gọi của closure `borrows_mutably`: khi `borrows_mutably` được định nghĩa, nó nắm bắt một tham chiếu khả biến đến `list`. Chúng ta không dùng lại closure sau khi closure được gọi, nên borrow khả biến kết thúc. Giữa định nghĩa closure và lời gọi closure, một borrow bất biến để in là không được phép, vì không có borrow nào khác được phép khi có một borrow khả biến. Hãy thử thêm một `println!` ở đó để xem bạn nhận thông báo lỗi nào!

Nếu bạn muốn buộc closure nhận ownership của các giá trị nó dùng trong môi trường dù thân của closure không thực sự cần ownership, bạn có thể dùng từ khóa `move` trước danh sách tham số.

Kỹ thuật này chủ yếu hữu ích khi truyền một closure cho một thread mới để chuyển dữ liệu sao cho nó thuộc sở hữu của thread mới. Chúng ta sẽ thảo luận chi tiết thread và lý do bạn muốn dùng chúng ở Chương 16 khi nói về đồng thời, nhưng hiện giờ, hãy khám phá ngắn gọn việc tạo một thread mới bằng một closure cần từ khóa `move`. Listing 13-6 cho thấy Listing 13-4 được sửa để in vector trong một thread mới thay vì trong thread chính.

<Listing number="13-6" file-name="src/main.rs" caption="Dùng `move` để buộc closure cho thread nhận ownership của `list`">

```rust
{{#rustdoc_include ../listings/ch13-functional-features/listing-13-06/src/main.rs}}
```

</Listing>

Chúng ta tạo một thread mới, đưa cho thread một closure để chạy làm đối số. Thân closure in danh sách ra. Trong Listing 13-4, closure chỉ nắm bắt `list` bằng một tham chiếu bất biến vì đó là mức truy cập `list` ít nhất cần thiết để in nó. Trong ví dụ này, dù thân closure vẫn chỉ cần một tham chiếu bất biến, chúng ta cần chỉ định rằng `list` nên được move vào closure bằng cách đặt từ khóa `move` ở đầu định nghĩa closure. Nếu thread chính thực hiện thêm các thao tác trước khi gọi `join` trên thread mới, thread mới có thể kết thúc trước khi phần còn lại của thread chính kết thúc, hoặc thread chính có thể kết thúc trước. Nếu thread chính giữ ownership của `list` nhưng kết thúc trước thread mới và drop `list`, tham chiếu bất biến trong thread sẽ không hợp lệ. Do đó, trình biên dịch yêu cầu `list` được move vào closure đưa cho thread mới để tham chiếu sẽ hợp lệ. Hãy thử bỏ từ khóa `move` hoặc dùng `list` trong thread chính sau khi closure được định nghĩa để xem bạn nhận lỗi trình biên dịch nào!

<!-- Old headings. Do not remove or links may break. -->

<a id="storing-closures-using-generic-parameters-and-the-fn-traits"></a>
<a id="limitations-of-the-cacher-implementation"></a>
<a id="moving-captured-values-out-of-the-closure-and-the-fn-traits"></a>
<a id="moving-captured-values-out-of-closures-and-the-fn-traits"></a>

### Chuyển giá trị đã nắm bắt ra khỏi Closure {#moving-captured-values-out-of-closures}

Một khi closure đã nắm bắt một tham chiếu hoặc nắm bắt ownership của một giá trị từ môi trường nơi closure được định nghĩa (do đó ảnh hưởng đến thứ gì, nếu có, được move _vào_ closure), mã trong thân closure xác định điều gì xảy ra với các tham chiếu hoặc giá trị khi closure được đánh giá sau đó (do đó ảnh hưởng đến thứ gì, nếu có, được move _ra khỏi_ closure).

Thân closure có thể làm bất kỳ điều nào sau đây: move một giá trị đã nắm bắt ra khỏi closure, thay đổi giá trị đã nắm bắt, không move cũng không thay đổi giá trị, hoặc ngay từ đầu không nắm bắt gì từ môi trường.

Cách closure nắm bắt và xử lý các giá trị từ môi trường ảnh hưởng đến những trait nào mà closure cài đặt, và trait là cách hàm và struct có thể chỉ định loại closure nào chúng có thể dùng. Closure sẽ tự động cài đặt một, hai hoặc cả ba trait `Fn` này, theo cách cộng dồn, tùy thuộc vào cách thân closure xử lý các giá trị:

* `FnOnce` áp dụng cho các closure có thể được gọi một lần. Mọi closure đều cài đặt ít nhất trait này vì mọi closure đều có thể được gọi. Một closure move các giá trị đã nắm bắt ra khỏi thân của nó sẽ chỉ cài đặt `FnOnce` và không cài đặt trait `Fn` nào khác vì nó chỉ có thể được gọi một lần.
* `FnMut` áp dụng cho các closure không move các giá trị đã nắm bắt ra khỏi thân của chúng nhưng có thể thay đổi các giá trị đã nắm bắt. Các closure này có thể được gọi nhiều hơn một lần.
* `Fn` áp dụng cho các closure không move các giá trị đã nắm bắt ra khỏi thân của chúng và không thay đổi các giá trị đã nắm bắt, cũng như các closure không nắm bắt gì từ môi trường của chúng. Các closure này có thể được gọi nhiều hơn một lần mà không thay đổi môi trường của chúng, điều quan trọng trong các trường hợp như gọi một closure nhiều lần đồng thời.

Hãy xem định nghĩa của phương thức `unwrap_or_else` trên `Option<T>` mà chúng ta đã dùng trong Listing 13-1:

```rust,ignore
impl<T> Option<T> {
    pub fn unwrap_or_else<F>(self, f: F) -> T
    where
        F: FnOnce() -> T
    {
        match self {
            Some(x) => x,
            None => f(),
        }
    }
}
```

Hãy nhớ rằng `T` là kiểu generic biểu diễn kiểu của giá trị trong variant `Some` của một `Option`. Kiểu `T` đó cũng là kiểu trả về của hàm `unwrap_or_else`: mã gọi `unwrap_or_else` trên một `Option<String>`, chẳng hạn, sẽ nhận một `String`.

Tiếp theo, hãy lưu ý rằng hàm `unwrap_or_else` có thêm tham số kiểu generic `F`. Kiểu `F` là kiểu của tham số tên `f`, là closure chúng ta cung cấp khi gọi `unwrap_or_else`.

Trait bound được chỉ định trên kiểu generic `F` là `FnOnce() -> T`, nghĩa là `F` phải có thể được gọi một lần, không nhận đối số nào, và trả về một `T`. Dùng `FnOnce` trong trait bound biểu diễn ràng buộc rằng `unwrap_or_else` sẽ không gọi `f` nhiều hơn một lần. Trong thân của `unwrap_or_else`, chúng ta có thể thấy rằng nếu `Option` là `Some`, `f` sẽ không được gọi. Nếu `Option` là `None`, `f` sẽ được gọi một lần. Vì mọi closure đều cài đặt `FnOnce`, `unwrap_or_else` chấp nhận cả ba loại closure và linh hoạt nhất có thể.

> Lưu ý: Nếu điều chúng ta muốn làm không đòi hỏi nắm bắt một giá trị từ môi trường, chúng ta có thể dùng tên của một hàm thay vì một closure ở nơi chúng ta cần thứ gì đó cài đặt một trong các trait `Fn`. Ví dụ, trên một giá trị `Option<Vec<T>>`, chúng ta có thể gọi `unwrap_or_else(Vec::new)` để nhận một vector mới, rỗng nếu giá trị là `None`. Trình biên dịch tự động cài đặt trait `Fn` nào áp dụng được cho một định nghĩa hàm.

Giờ hãy xem phương thức thư viện chuẩn `sort_by_key`, được định nghĩa trên slice, để xem nó khác `unwrap_or_else` thế nào và vì sao `sort_by_key` dùng `FnMut` thay vì `FnOnce` cho trait bound. Closure nhận một đối số dưới dạng một tham chiếu đến phần tử hiện tại trong slice đang được xét, và nó trả về một giá trị kiểu `K` có thể được sắp thứ tự. Hàm này hữu ích khi bạn muốn sắp xếp một slice theo một thuộc tính cụ thể của mỗi phần tử. Trong Listing 13-7, chúng ta có một danh sách các instance `Rectangle`, và chúng ta dùng `sort_by_key` để sắp xếp chúng theo thuộc tính `width` từ thấp đến cao.

<Listing number="13-7" file-name="src/main.rs" caption="Dùng `sort_by_key` để sắp xếp các hình chữ nhật theo chiều rộng">

```rust
{{#rustdoc_include ../listings/ch13-functional-features/listing-13-07/src/main.rs}}
```

</Listing>

Mã này in ra:

```console
{{#include ../listings/ch13-functional-features/listing-13-07/output.txt}}
```

Lý do `sort_by_key` được định nghĩa để nhận một closure `FnMut` là nó gọi closure nhiều lần: một lần cho mỗi phần tử trong slice. Closure `|r| r.width` không nắm bắt, thay đổi hay move bất cứ thứ gì ra khỏi môi trường của nó, nên nó đáp ứng các yêu cầu trait bound.

Ngược lại, Listing 13-8 cho thấy một ví dụ về closure chỉ cài đặt trait `FnOnce`, vì nó move một giá trị ra khỏi môi trường. Trình biên dịch sẽ không cho chúng ta dùng closure này với `sort_by_key`.

<Listing number="13-8" file-name="src/main.rs" caption="Cố dùng một closure `FnOnce` với `sort_by_key`">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch13-functional-features/listing-13-08/src/main.rs}}
```

</Listing>

Đây là một cách giả tạo, rối rắm (và không hoạt động) để cố đếm số lần `sort_by_key` gọi closure khi sắp xếp `list`. Mã này cố đếm bằng cách push `value`—một `String` từ môi trường của closure—vào vector `sort_operations`. Closure nắm bắt `value` rồi move `value` ra khỏi closure bằng cách chuyển ownership của `value` sang vector `sort_operations`. Closure này có thể được gọi một lần; cố gọi nó lần thứ hai sẽ không hoạt động, vì `value` sẽ không còn trong môi trường để được push vào `sort_operations` lần nữa! Do đó, closure này chỉ cài đặt `FnOnce`. Khi cố biên dịch mã này, chúng ta nhận lỗi này rằng `value` không thể được move ra khỏi closure vì closure phải cài đặt `FnMut`:

```console
{{#include ../listings/ch13-functional-features/listing-13-08/output.txt}}
```

Lỗi chỉ vào dòng trong thân closure move `value` ra khỏi môi trường. Để sửa điều này, chúng ta cần đổi thân closure để nó không move giá trị ra khỏi môi trường. Giữ một biến đếm trong môi trường và tăng giá trị của nó trong thân closure là cách đơn giản hơn để đếm số lần closure được gọi. Closure trong Listing 13-9 hoạt động với `sort_by_key` vì nó chỉ nắm bắt một tham chiếu khả biến đến biến đếm `num_sort_operations` và do đó có thể được gọi nhiều hơn một lần.

<Listing number="13-9" file-name="src/main.rs" caption="Dùng một closure `FnMut` với `sort_by_key` là được phép.">

```rust
{{#rustdoc_include ../listings/ch13-functional-features/listing-13-09/src/main.rs}}
```

</Listing>

Các trait `Fn` quan trọng khi định nghĩa hoặc dùng các hàm hoặc kiểu có dùng closure. Ở mục tiếp theo, chúng ta sẽ thảo luận iterator. Nhiều phương thức iterator nhận đối số closure, nên hãy ghi nhớ các chi tiết về closure này khi chúng ta tiếp tục!

[unwrap-or-else]: ../std/option/enum.Option.html#method.unwrap_or_else
