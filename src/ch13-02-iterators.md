## Xử lý một chuỗi phần tử với Iterator {#processing-a-series-of-items-with-iterators}

Mẫu iterator cho phép bạn thực hiện một tác vụ nào đó trên một dãy phần tử lần lượt. Iterator chịu trách nhiệm về logic lặp qua từng phần tử và xác định khi nào dãy kết thúc. Khi bạn dùng iterator, bạn không phải tự cài đặt lại logic đó.

Trong Rust, iterator là _lười (lazy)_, nghĩa là chúng không có tác dụng gì cho đến khi bạn gọi các phương thức tiêu thụ iterator để dùng hết nó. Ví dụ, mã trong Listing 13-10 tạo một iterator trên các phần tử trong vector `v1` bằng cách gọi phương thức `iter` được định nghĩa trên `Vec<T>`. Bản thân mã này không làm gì hữu ích.

<Listing number="13-10" file-name="src/main.rs" caption="Tạo một iterator">

```rust
{{#rustdoc_include ../listings/ch13-functional-features/listing-13-10/src/main.rs:here}}
```

</Listing>

Iterator được lưu trong biến `v1_iter`. Một khi chúng ta đã tạo một iterator, chúng ta có thể dùng nó theo nhiều cách. Trong Listing 3-5, chúng ta đã lặp qua một array bằng vòng lặp `for` để thực thi một số mã trên từng phần tử của nó. Bên dưới, việc này ngầm tạo ra rồi tiêu thụ một iterator, nhưng chúng ta đã lướt qua cách chính xác nó hoạt động cho đến giờ.

Trong ví dụ ở Listing 13-11, chúng ta tách việc tạo iterator khỏi việc dùng iterator trong vòng lặp `for`. Khi vòng lặp `for` được gọi dùng iterator trong `v1_iter`, mỗi phần tử trong iterator được dùng trong một lần lặp của vòng lặp, in ra từng giá trị.

<Listing number="13-11" file-name="src/main.rs" caption="Dùng một iterator trong vòng lặp `for`">

```rust
{{#rustdoc_include ../listings/ch13-functional-features/listing-13-11/src/main.rs:here}}
```

</Listing>

Trong các ngôn ngữ không có iterator do thư viện chuẩn cung cấp, bạn có thể sẽ viết cùng chức năng này bằng cách bắt đầu một biến ở chỉ số 0, dùng biến đó để đánh chỉ mục vào vector để lấy một giá trị, và tăng giá trị biến trong một vòng lặp cho đến khi nó đạt tổng số phần tử trong vector.

Iterator xử lý tất cả logic đó cho bạn, giảm mã lặp lại mà bạn có thể làm sai. Iterator cho bạn nhiều linh hoạt hơn để dùng cùng logic với nhiều loại dãy khác nhau, không chỉ các cấu trúc dữ liệu mà bạn có thể đánh chỉ mục vào, như vector. Hãy xem iterator làm điều đó thế nào.

### Trait `Iterator` và phương thức `next` {#the-iterator-trait-and-the-next-method}

Mọi iterator đều cài đặt một trait tên `Iterator` được định nghĩa trong thư viện chuẩn. Định nghĩa của trait trông như sau:

```rust
pub trait Iterator {
    type Item;

    fn next(&mut self) -> Option<Self::Item>;

    // methods with default implementations elided
}
```

Lưu ý rằng định nghĩa này dùng một số cú pháp mới: `type Item` và `Self::Item`, định nghĩa một associated type (kiểu liên kết) với trait này. Chúng ta sẽ nói về associated type sâu ở Chương 20. Hiện giờ, tất cả những gì bạn cần biết là mã này nói rằng việc cài đặt trait `Iterator` đòi hỏi bạn cũng phải định nghĩa một kiểu `Item`, và kiểu `Item` này được dùng trong kiểu trả về của phương thức `next`. Nói cách khác, kiểu `Item` sẽ là kiểu được trả về từ iterator.

Trait `Iterator` chỉ yêu cầu bên cài đặt định nghĩa một phương thức: phương thức `next`, trả về một phần tử của iterator tại một thời điểm, được bọc trong `Some`, và, khi việc lặp kết thúc, trả về `None`.

Chúng ta có thể gọi phương thức `next` trên iterator trực tiếp; Listing 13-12 minh họa những giá trị nào được trả về từ các lời gọi `next` lặp lại trên iterator được tạo từ vector.

<Listing number="13-12" file-name="src/lib.rs" caption="Gọi phương thức `next` trên một iterator">

```rust,noplayground
{{#rustdoc_include ../listings/ch13-functional-features/listing-13-12/src/lib.rs:here}}
```

</Listing>

Lưu ý rằng chúng ta cần làm `v1_iter` khả biến: gọi phương thức `next` trên một iterator thay đổi trạng thái nội bộ mà iterator dùng để theo dõi nó đang ở đâu trong dãy. Nói cách khác, mã này _tiêu thụ (consume)_, hay dùng hết, iterator. Mỗi lời gọi `next` ăn hết một phần tử từ iterator. Chúng ta không cần làm `v1_iter` khả biến khi dùng vòng lặp `for`, vì vòng lặp đã nhận ownership của `v1_iter` và làm nó khả biến ngầm.

Cũng lưu ý rằng các giá trị chúng ta nhận từ các lời gọi `next` là các tham chiếu bất biến đến các giá trị trong vector. Phương thức `iter` tạo ra một iterator trên các tham chiếu bất biến. Nếu chúng ta muốn tạo một iterator nhận ownership của `v1` và trả về các giá trị có ownership, chúng ta có thể gọi `into_iter` thay vì `iter`. Tương tự, nếu chúng ta muốn lặp qua các tham chiếu khả biến, chúng ta có thể gọi `iter_mut` thay vì `iter`.

### Các phương thức tiêu thụ Iterator {#methods-that-consume-the-iterator}

Trait `Iterator` có một số phương thức khác nhau với các cài đặt mặc định do thư viện chuẩn cung cấp; bạn có thể tìm hiểu về các phương thức này bằng cách xem tài liệu API thư viện chuẩn cho trait `Iterator`. Một số phương thức này gọi phương thức `next` trong định nghĩa của chúng, đó là lý do bạn bắt buộc phải cài đặt phương thức `next` khi cài đặt trait `Iterator`.

Các phương thức gọi `next` được gọi là _consuming adapter_ (bộ điều hợp tiêu thụ) vì gọi chúng dùng hết iterator. Một ví dụ là phương thức `sum`, nhận ownership của iterator và lặp qua các phần tử bằng cách gọi `next` liên tục, do đó tiêu thụ iterator. Khi lặp qua, nó cộng từng phần tử vào một tổng đang chạy và trả về tổng khi việc lặp hoàn tất. Listing 13-13 có một kiểm thử minh họa việc dùng phương thức `sum`.

<Listing number="13-13" file-name="src/lib.rs" caption="Gọi phương thức `sum` để lấy tổng của tất cả phần tử trong iterator">

```rust,noplayground
{{#rustdoc_include ../listings/ch13-functional-features/listing-13-13/src/lib.rs:here}}
```

</Listing>

Chúng ta không được phép dùng `v1_iter` sau lời gọi `sum`, vì `sum` nhận ownership của iterator mà chúng ta gọi nó trên đó.

### Các phương thức tạo ra Iterator khác {#methods-that-produce-other-iterators}

_Iterator adapter_ (bộ điều hợp iterator) là các phương thức được định nghĩa trên trait `Iterator` không tiêu thụ iterator. Thay vào đó, chúng tạo ra các iterator khác bằng cách thay đổi một số khía cạnh của iterator gốc.

Listing 13-14 cho thấy một ví dụ gọi phương thức iterator adapter `map`, nhận một closure để gọi trên từng phần tử khi các phần tử được lặp qua. Phương thức `map` trả về một iterator mới tạo ra các phần tử đã sửa đổi. Closure ở đây tạo một iterator mới trong đó mỗi phần tử từ vector sẽ được tăng thêm 1.

<Listing number="13-14" file-name="src/main.rs" caption="Gọi iterator adapter `map` để tạo một iterator mới">

```rust,not_desired_behavior
{{#rustdoc_include ../listings/ch13-functional-features/listing-13-14/src/main.rs:here}}
```

</Listing>

Tuy nhiên, mã này tạo ra một cảnh báo:

```console
{{#include ../listings/ch13-functional-features/listing-13-14/output.txt}}
```

Mã trong Listing 13-14 không làm gì cả; closure chúng ta đã chỉ định không bao giờ được gọi. Cảnh báo nhắc chúng ta vì sao: iterator adapter là lười, và chúng ta cần tiêu thụ iterator ở đây.

Để sửa cảnh báo này và tiêu thụ iterator, chúng ta sẽ dùng phương thức `collect`, mà chúng ta đã dùng với `env::args` trong Listing 12-1. Phương thức này tiêu thụ iterator và thu thập các giá trị kết quả vào một kiểu dữ liệu collection.

Trong Listing 13-15, chúng ta thu thập kết quả của việc lặp qua iterator được trả về từ lời gọi `map` vào một vector. Vector này cuối cùng sẽ chứa từng phần tử từ vector gốc, được tăng thêm 1.

<Listing number="13-15" file-name="src/main.rs" caption="Gọi phương thức `map` để tạo một iterator mới, rồi gọi phương thức `collect` để tiêu thụ iterator mới và tạo một vector">

```rust
{{#rustdoc_include ../listings/ch13-functional-features/listing-13-15/src/main.rs:here}}
```

</Listing>

Vì `map` nhận một closure, chúng ta có thể chỉ định bất kỳ thao tác nào chúng ta muốn thực hiện trên từng phần tử. Đây là một ví dụ tuyệt vời về việc closure cho phép bạn tùy chỉnh một số hành vi trong khi tái sử dụng hành vi lặp mà trait `Iterator` cung cấp.

Bạn có thể nối chuỗi nhiều lời gọi iterator adapter để thực hiện các hành động phức tạp theo cách dễ đọc. Nhưng vì mọi iterator đều lười, bạn phải gọi một trong các phương thức consuming adapter để nhận kết quả từ các lời gọi iterator adapter.

<!-- Old headings. Do not remove or links may break. -->

<a id="using-closures-that-capture-their-environment"></a>

### Closure nắm bắt môi trường của chúng {#closures-that-capture-their-environment}

Nhiều iterator adapter nhận closure làm đối số, và thường các closure chúng ta chỉ định làm đối số cho iterator adapter sẽ là các closure nắm bắt môi trường của chúng.

Với ví dụ này, chúng ta sẽ dùng phương thức `filter` nhận một closure. Closure nhận một phần tử từ iterator và trả về một `bool`. Nếu closure trả về `true`, giá trị sẽ được bao gồm trong iterator do `filter` tạo ra. Nếu closure trả về `false`, giá trị sẽ không được bao gồm.

Trong Listing 13-16, chúng ta dùng `filter` với một closure nắm bắt biến `shoe_size` từ môi trường của nó để lặp qua một collection các instance struct `Shoe`. Nó sẽ chỉ trả về những đôi giày có kích cỡ được chỉ định.

<Listing number="13-16" file-name="src/lib.rs" caption="Dùng phương thức `filter` với một closure nắm bắt `shoe_size`">

```rust,noplayground
{{#rustdoc_include ../listings/ch13-functional-features/listing-13-16/src/lib.rs}}
```

</Listing>

Hàm `shoes_in_size` nhận ownership của một vector giày và một kích cỡ giày làm tham số. Nó trả về một vector chỉ chứa giày có kích cỡ được chỉ định.

Trong thân của `shoes_in_size`, chúng ta gọi `into_iter` để tạo một iterator nhận ownership của vector. Sau đó, chúng ta gọi `filter` để điều hợp iterator đó thành một iterator mới chỉ chứa các phần tử mà closure trả về `true`.

Closure nắm bắt tham số `shoe_size` từ môi trường và so sánh giá trị với kích cỡ của từng đôi giày, chỉ giữ lại giày có kích cỡ được chỉ định. Cuối cùng, gọi `collect` gom các giá trị do iterator đã điều hợp trả về vào một vector được hàm trả về.

Kiểm thử cho thấy khi chúng ta gọi `shoes_in_size`, chúng ta chỉ nhận lại những đôi giày có cùng kích cỡ với giá trị chúng ta đã chỉ định.
