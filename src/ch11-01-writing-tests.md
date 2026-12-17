## Cách viết kiểm thử {#how-to-write-tests}

_Kiểm thử (test)_ là các hàm Rust xác minh rằng mã không phải kiểm thử đang hoạt động theo cách mong đợi. Thân của các hàm kiểm thử thường thực hiện ba hành động sau:

- Thiết lập mọi dữ liệu hoặc trạng thái cần thiết.
- Chạy mã bạn muốn kiểm thử.
- Khẳng định (assert) rằng kết quả là những gì bạn mong đợi.

Hãy xem các tính năng Rust cung cấp riêng cho việc viết kiểm thử thực hiện các hành động này, bao gồm thuộc tính `test`, một vài macro và thuộc tính `should_panic`.

<!-- Old headings. Do not remove or links may break. -->

<a id="the-anatomy-of-a-test-function"></a>

### Cấu trúc hàm kiểm thử {#structuring-test-functions}

Ở dạng đơn giản nhất, một kiểm thử trong Rust là một hàm được chú thích bằng thuộc tính `test`. Thuộc tính là metadata về các đoạn mã Rust; một ví dụ là thuộc tính `derive` mà chúng ta đã dùng với struct ở Chương 5. Để biến một hàm thành hàm kiểm thử, hãy thêm `#[test]` vào dòng trước `fn`. Khi bạn chạy kiểm thử bằng lệnh `cargo test`,
Rust xây dựng một file nhị phân test runner chạy các hàm được chú thích và báo cáo xem mỗi hàm kiểm thử đạt hay không đạt.

Mỗi khi chúng ta tạo một dự án thư viện mới bằng Cargo, một module kiểm thử với một hàm kiểm thử bên trong được tự động sinh ra cho chúng ta. Module này cho bạn một khuôn mẫu để viết kiểm thử để bạn không phải tra cứu cấu trúc và cú pháp chính xác mỗi khi bắt đầu một dự án mới. Bạn có thể thêm bao nhiêu hàm kiểm thử và module kiểm thử bổ sung tùy ý!

Chúng ta sẽ khám phá một số khía cạnh về cách kiểm thử hoạt động bằng cách thử nghiệm với kiểm thử mẫu trước khi thực sự kiểm thử bất kỳ mã nào. Sau đó, chúng ta sẽ viết một số kiểm thử thực tế gọi một số mã chúng ta đã viết và khẳng định hành vi của nó là đúng.

Hãy tạo một dự án thư viện mới tên `adder` sẽ cộng hai số:

```console
$ cargo new adder --lib
     Created library `adder` project
$ cd adder
```

Nội dung của file _src/lib.rs_ trong thư viện `adder` của bạn sẽ trông như Listing 11-1.

<Listing number="11-1" file-name="src/lib.rs" caption="Mã được `cargo new` tự động sinh ra">

<!-- manual-regeneration
cd listings/ch11-writing-automated-tests
rm -rf listing-11-01
cargo new listing-11-01 --lib --name adder
cd listing-11-01
echo "$ cargo test" > output.txt
RUSTFLAGS="-A unused_variables -A dead_code" RUST_TEST_THREADS=1 cargo test >> output.txt 2>&1
git diff output.txt # commit any relevant changes; discard irrelevant ones
cd ../../..
-->

```rust,noplayground
{{#rustdoc_include ../listings/ch11-writing-automated-tests/listing-11-01/src/lib.rs}}
```

</Listing>

File bắt đầu bằng một hàm `add` ví dụ để chúng ta có thứ gì đó để kiểm thử.

Hiện giờ, hãy chỉ tập trung vào hàm `it_works`. Lưu ý chú thích `#[test]`: thuộc tính này cho biết đây là một hàm kiểm thử, để test runner biết xử lý hàm này như một kiểm thử. Chúng ta cũng có thể có các hàm không phải kiểm thử trong module `tests` để giúp thiết lập các tình huống chung hoặc thực hiện các thao tác chung, nên chúng ta luôn cần chỉ ra hàm nào là kiểm thử.

Thân hàm ví dụ dùng macro `assert_eq!` để khẳng định rằng `result`, chứa kết quả của việc gọi `add` với 2 và 2, bằng 4. Khẳng định này đóng vai trò là ví dụ cho định dạng của một kiểm thử điển hình. Hãy chạy nó để thấy kiểm thử này đạt.

Lệnh `cargo test` chạy tất cả kiểm thử trong dự án của chúng ta, như trong Listing 11-2.

<Listing number="11-2" caption="Kết quả khi chạy kiểm thử được tự động sinh ra">

```console
{{#include ../listings/ch11-writing-automated-tests/listing-11-01/output.txt}}
```

</Listing>

Cargo đã biên dịch và chạy kiểm thử. Chúng ta thấy dòng `running 1 test`. Dòng tiếp theo cho thấy tên của hàm kiểm thử được sinh ra, gọi là `tests::it_works`, và kết quả của việc chạy kiểm thử đó là `ok`. Phần tóm tắt tổng thể `test result: ok.` nghĩa là tất cả các kiểm thử đều đạt, và phần ghi `1 passed; 0 failed` tổng hợp số kiểm thử đạt hoặc không đạt.

Có thể đánh dấu một kiểm thử là bị bỏ qua (ignored) để nó không chạy trong một trường hợp cụ thể; chúng ta sẽ đề cập điều đó trong mục [“Bỏ qua kiểm thử trừ khi được yêu cầu cụ thể”][ignoring]<!-- ignore --> ở phần sau của chương này. Vì chúng ta chưa làm vậy ở đây, phần tóm tắt cho thấy `0 ignored`. Chúng ta cũng có thể truyền một đối số cho lệnh `cargo test` để chỉ chạy các kiểm thử có tên khớp một chuỗi; việc này được gọi là _lọc (filtering)_, và chúng ta sẽ đề cập trong mục [“Chạy một tập con kiểm thử theo tên”][subset]<!-- ignore -->. Ở đây, chúng ta chưa lọc các kiểm thử đang chạy, nên cuối phần tóm tắt cho thấy `0 filtered out`.

Thống kê `0 measured` dành cho các kiểm thử benchmark đo hiệu năng. Tại thời điểm viết, kiểm thử benchmark chỉ có sẵn trong Rust nightly. Xem [tài liệu về kiểm thử benchmark][bench] để tìm hiểu thêm.

Phần tiếp theo của kết quả kiểm thử bắt đầu từ `Doc-tests adder` dành cho kết quả của mọi kiểm thử tài liệu (documentation test). Chúng ta chưa có kiểm thử tài liệu nào, nhưng Rust có thể biên dịch bất kỳ ví dụ mã nào xuất hiện trong tài liệu API của chúng ta. Tính năng này giúp giữ tài liệu và mã của bạn đồng bộ! Chúng ta sẽ thảo luận cách viết kiểm thử tài liệu trong mục [“Chú thích tài liệu làm kiểm thử”][doc-comments]<!-- ignore --> của Chương 14. Hiện giờ, chúng ta sẽ bỏ qua kết quả `Doc-tests`.

Hãy bắt đầu tùy chỉnh kiểm thử theo nhu cầu của chúng ta. Trước tiên, đổi tên hàm `it_works` thành một tên khác, chẳng hạn `exploration`, như sau:

<span class="filename">Tên file: src/lib.rs</span>

```rust,noplayground
{{#rustdoc_include ../listings/ch11-writing-automated-tests/no-listing-01-changing-test-name/src/lib.rs}}
```

Sau đó, chạy lại `cargo test`. Kết quả giờ hiển thị `exploration` thay vì `it_works`:

```console
{{#include ../listings/ch11-writing-automated-tests/no-listing-01-changing-test-name/output.txt}}
```

Giờ chúng ta sẽ thêm một kiểm thử khác, nhưng lần này chúng ta sẽ tạo một kiểm thử thất bại! Kiểm thử thất bại khi có điều gì đó trong hàm kiểm thử panic. Mỗi kiểm thử được chạy trong một thread mới, và khi thread chính thấy một thread kiểm thử đã chết, kiểm thử được đánh dấu là thất bại. Ở Chương 9, chúng ta đã nói rằng cách đơn giản nhất để panic là gọi macro `panic!`. Hãy nhập kiểm thử mới dưới dạng một hàm tên `another`, để file _src/lib.rs_ của bạn trông như Listing 11-3.

<Listing number="11-3" file-name="src/lib.rs" caption="Thêm kiểm thử thứ hai sẽ thất bại vì chúng ta gọi macro `panic!`">

```rust,panics,noplayground
{{#rustdoc_include ../listings/ch11-writing-automated-tests/listing-11-03/src/lib.rs}}
```

</Listing>

Chạy lại các kiểm thử bằng `cargo test`. Kết quả sẽ trông như Listing 11-4, cho thấy kiểm thử `exploration` của chúng ta đạt và `another` thất bại.

<Listing number="11-4" caption="Kết quả kiểm thử khi một kiểm thử đạt và một kiểm thử thất bại">

```console
{{#include ../listings/ch11-writing-automated-tests/listing-11-03/output.txt}}
```

</Listing>

<!-- manual-regeneration
rg panicked listings/ch11-writing-automated-tests/listing-11-03/output.txt
check the line number of the panic matches the line number in the following paragraph
 -->

Thay vì `ok`, dòng `test tests::another` hiển thị `FAILED`. Hai phần mới xuất hiện giữa các kết quả riêng lẻ và phần tóm tắt: phần đầu tiên hiển thị lý do chi tiết cho từng kiểm thử thất bại. Trong trường hợp này, chúng ta nhận được chi tiết rằng `tests::another` thất bại vì nó panic với thông điệp `Make this test fail` ở dòng 17 trong file _src/lib.rs_. Phần tiếp theo chỉ liệt kê tên của tất cả các kiểm thử thất bại, hữu ích khi có nhiều kiểm thử và nhiều kết quả chi tiết về kiểm thử thất bại. Chúng ta có thể dùng tên của một kiểm thử thất bại để chỉ chạy kiểm thử đó nhằm gỡ lỗi dễ hơn; chúng ta sẽ nói thêm về các cách chạy kiểm thử trong mục [“Điều khiển cách chạy kiểm thử”][controlling-how-tests-are-run]<!-- ignore -->.

Dòng tóm tắt hiển thị ở cuối: nhìn chung, kết quả kiểm thử của chúng ta là `FAILED`. Chúng ta có một kiểm thử đạt và một kiểm thử thất bại.

Giờ bạn đã thấy kết quả kiểm thử trông thế nào trong các tình huống khác nhau, hãy xem một số macro ngoài `panic!` hữu ích trong kiểm thử.

<!-- Old headings. Do not remove or links may break. -->

<a id="checking-results-with-the-assert-macro"></a>

### Kiểm tra kết quả với `assert!` {#checking-results-with-assert}

Macro `assert!`, do thư viện chuẩn cung cấp, hữu ích khi bạn muốn đảm bảo một điều kiện nào đó trong kiểm thử được tính ra `true`. Chúng ta đưa cho macro `assert!` một đối số được tính ra một giá trị Boolean. Nếu giá trị là `true`, không có gì xảy ra và kiểm thử đạt. Nếu giá trị là `false`, macro `assert!` gọi `panic!` để khiến kiểm thử thất bại. Dùng macro `assert!` giúp chúng ta kiểm tra rằng mã của mình đang hoạt động theo cách chúng ta định.

Ở Chương 5, Listing 5-15, chúng ta đã dùng một struct `Rectangle` và một phương thức `can_hold`, được lặp lại ở đây trong Listing 11-5. Hãy đặt mã này vào file _src/lib.rs_, rồi viết một số kiểm thử cho nó bằng macro `assert!`.

<Listing number="11-5" file-name="src/lib.rs" caption="Struct `Rectangle` và phương thức `can_hold` của nó từ Chương 5">

```rust,noplayground
{{#rustdoc_include ../listings/ch11-writing-automated-tests/listing-11-05/src/lib.rs}}
```

</Listing>

Phương thức `can_hold` trả về một Boolean, nghĩa là nó là trường hợp sử dụng hoàn hảo cho macro `assert!`. Trong Listing 11-6, chúng ta viết một kiểm thử thực thi phương thức `can_hold` bằng cách tạo một instance `Rectangle` có chiều rộng 8 và chiều cao 7 và khẳng định rằng nó có thể chứa một instance `Rectangle` khác có chiều rộng 5 và chiều cao 1.

<Listing number="11-6" file-name="src/lib.rs" caption="Một kiểm thử cho `can_hold` kiểm tra xem hình chữ nhật lớn hơn có thực sự chứa được hình chữ nhật nhỏ hơn hay không">

```rust,noplayground
{{#rustdoc_include ../listings/ch11-writing-automated-tests/listing-11-06/src/lib.rs:here}}
```

</Listing>

Hãy lưu ý dòng `use super::*;` bên trong module `tests`. Module `tests` là một module thông thường tuân theo các quy tắc về khả năng hiển thị thông thường mà chúng ta đã đề cập ở Chương 7 trong mục [“Đường dẫn để tham chiếu đến một mục trong cây Module”][paths-for-referring-to-an-item-in-the-module-tree]<!-- ignore -->. Vì module `tests` là một module bên trong, chúng ta cần đưa mã đang được kiểm thử trong module bên ngoài vào phạm vi của module bên trong. Chúng ta dùng glob ở đây, nên bất cứ thứ gì chúng ta định nghĩa trong module bên ngoài đều có sẵn cho module `tests` này.

Chúng ta đã đặt tên kiểm thử là `larger_can_hold_smaller`, và chúng ta đã tạo hai instance `Rectangle` cần thiết. Sau đó, chúng ta gọi macro `assert!` và truyền cho nó kết quả của lời gọi `larger.can_hold(&smaller)`. Biểu thức này được cho là trả về `true`, nên kiểm thử của chúng ta sẽ đạt. Hãy cùng xem!

```console
{{#include ../listings/ch11-writing-automated-tests/listing-11-06/output.txt}}
```

Nó đạt! Hãy thêm một kiểm thử khác, lần này khẳng định rằng một hình chữ nhật nhỏ hơn không thể chứa một hình chữ nhật lớn hơn:

<span class="filename">Tên file: src/lib.rs</span>

```rust,noplayground
{{#rustdoc_include ../listings/ch11-writing-automated-tests/no-listing-02-adding-another-rectangle-test/src/lib.rs:here}}
```

Vì kết quả đúng của hàm `can_hold` trong trường hợp này là `false`, chúng ta cần phủ định kết quả đó trước khi truyền nó cho macro `assert!`. Kết quả là, kiểm thử của chúng ta sẽ đạt nếu `can_hold` trả về `false`:

```console
{{#include ../listings/ch11-writing-automated-tests/no-listing-02-adding-another-rectangle-test/output.txt}}
```

Hai kiểm thử đạt! Giờ hãy xem điều gì xảy ra với kết quả kiểm thử khi chúng ta đưa một lỗi vào mã. Chúng ta sẽ đổi cài đặt của phương thức `can_hold` bằng cách thay dấu lớn hơn (`>`) bằng dấu nhỏ hơn (`<`) khi nó so sánh các chiều rộng:

```rust,not_desired_behavior,noplayground
{{#rustdoc_include ../listings/ch11-writing-automated-tests/no-listing-03-introducing-a-bug/src/lib.rs:here}}
```

Chạy các kiểm thử bây giờ cho kết quả sau:

```console
{{#include ../listings/ch11-writing-automated-tests/no-listing-03-introducing-a-bug/output.txt}}
```

Kiểm thử của chúng ta đã bắt được lỗi! Vì `larger.width` là `8` và `smaller.width` là `5`, phép so sánh chiều rộng trong `can_hold` giờ trả về `false`: 8 không nhỏ hơn 5.

<!-- Old headings. Do not remove or links may break. -->

<a id="testing-equality-with-the-assert_eq-and-assert_ne-macros"></a>

### Kiểm tra sự bằng nhau với `assert_eq!` và `assert_ne!` {#testing-equality-with-assert_eq-and-assert_ne}

Một cách phổ biến để xác minh chức năng là kiểm tra sự bằng nhau giữa kết quả của mã đang được kiểm thử và giá trị bạn mong đợi mã trả về. Bạn có thể làm điều này bằng cách dùng macro `assert!` và truyền cho nó một biểu thức dùng toán tử `==`. Tuy nhiên, đây là phép kiểm thử phổ biến đến mức thư viện chuẩn cung cấp một cặp macro—`assert_eq!` và `assert_ne!`—để thực hiện phép kiểm thử này tiện hơn. Các macro này so sánh hai đối số xem chúng bằng nhau hay không bằng nhau, tương ứng. Chúng cũng sẽ in hai giá trị nếu khẳng định thất bại, giúp dễ thấy _vì sao_ kiểm thử thất bại hơn; ngược lại, macro `assert!` chỉ cho biết nó nhận được giá trị `false` cho biểu thức `==`, mà không in các giá trị dẫn đến giá trị `false`.

Trong Listing 11-7, chúng ta viết một hàm tên `add_two` cộng `2` vào tham số của nó, rồi chúng ta kiểm thử hàm này bằng macro `assert_eq!`.

<Listing number="11-7" file-name="src/lib.rs" caption="Kiểm thử hàm `add_two` bằng macro `assert_eq!`">

```rust,noplayground
{{#rustdoc_include ../listings/ch11-writing-automated-tests/listing-11-07/src/lib.rs}}
```

</Listing>

Hãy kiểm tra xem nó có đạt không!

```console
{{#include ../listings/ch11-writing-automated-tests/listing-11-07/output.txt}}
```

Chúng ta tạo một biến tên `result` chứa kết quả của việc gọi `add_two(2)`. Sau đó, chúng ta truyền `result` và `4` làm các đối số cho macro `assert_eq!`. Dòng kết quả cho kiểm thử này là `test tests::it_adds_two ... ok`, và chữ `ok` cho biết kiểm thử của chúng ta đạt!

Hãy đưa một lỗi vào mã để xem `assert_eq!` trông thế nào khi nó thất bại. Đổi cài đặt của hàm `add_two` để thay vào đó cộng `3`:

```rust,not_desired_behavior,noplayground
{{#rustdoc_include ../listings/ch11-writing-automated-tests/no-listing-04-bug-in-add-two/src/lib.rs:here}}
```

Chạy lại các kiểm thử:

```console
{{#include ../listings/ch11-writing-automated-tests/no-listing-04-bug-in-add-two/output.txt}}
```

Kiểm thử của chúng ta đã bắt được lỗi! Kiểm thử `tests::it_adds_two` thất bại, và thông báo cho chúng ta biết khẳng định thất bại là `left == right` và các giá trị `left` và `right` là gì. Thông báo này giúp chúng ta bắt đầu gỡ lỗi: đối số `left`, nơi chúng ta có kết quả của lời gọi `add_two(2)`, là `5`, nhưng đối số `right` là `4`. Bạn có thể hình dung điều này sẽ đặc biệt hữu ích khi chúng ta có rất nhiều kiểm thử.

Lưu ý rằng trong một số ngôn ngữ và framework kiểm thử, các tham số của hàm khẳng định bằng nhau được gọi là `expected` và `actual`, và thứ tự chúng ta chỉ định các đối số là quan trọng. Tuy nhiên, trong Rust, chúng được gọi là `left` và `right`, và thứ tự chúng ta chỉ định giá trị mong đợi và giá trị mã tạo ra không quan trọng. Chúng ta có thể viết khẳng định trong kiểm thử này là `assert_eq!(4, result)`, điều sẽ cho cùng thông báo thất bại hiển thị `` assertion `left == right` failed ``.

Macro `assert_ne!` sẽ đạt nếu hai giá trị chúng ta đưa cho nó không bằng nhau và sẽ thất bại nếu chúng bằng nhau. Macro này hữu ích nhất trong các trường hợp chúng ta không chắc một giá trị _sẽ_ là gì, nhưng chúng ta biết chắc giá trị đó _không nên_ là gì. Ví dụ, nếu chúng ta đang kiểm thử một hàm được đảm bảo thay đổi đầu vào của nó theo một cách nào đó, nhưng cách đầu vào bị thay đổi phụ thuộc vào ngày trong tuần mà chúng ta chạy kiểm thử, điều tốt nhất để khẳng định có thể là đầu ra của hàm không bằng đầu vào.

Bên dưới bề mặt, các macro `assert_eq!` và `assert_ne!` lần lượt dùng các toán tử `==` và `!=`. Khi các khẳng định thất bại, các macro này in các đối số của chúng bằng định dạng debug, nghĩa là các giá trị được so sánh phải cài đặt các trait `PartialEq` và `Debug`. Tất cả các kiểu nguyên thủy và hầu hết các kiểu của thư viện chuẩn đều cài đặt các trait này. Với các struct và enum bạn tự định nghĩa, bạn sẽ cần cài đặt `PartialEq` để khẳng định sự bằng nhau của các kiểu đó. Bạn cũng sẽ cần cài đặt `Debug` để in các giá trị khi khẳng định thất bại. Vì cả hai trait đều là các trait có thể derive, như đã đề cập trong Listing 5-12 ở Chương 5, việc này thường đơn giản như thêm chú thích `#[derive(PartialEq, Debug)]` vào định nghĩa struct hoặc enum của bạn. Xem Phụ lục C, [“Các Trait có thể derive,”][derivable-traits]<!-- ignore --> để biết thêm chi tiết về các trait này và các trait có thể derive khác.

### Thêm thông báo thất bại tùy chỉnh {#adding-custom-failure-messages}

Bạn cũng có thể thêm một thông báo tùy chỉnh để in cùng thông báo thất bại làm đối số tùy chọn cho các macro `assert!`, `assert_eq!` và `assert_ne!`. Mọi đối số được chỉ định sau các đối số bắt buộc được truyền cho macro `format!` (đã thảo luận ở [“Nối bằng `+` hoặc `format!`”][concatenating]<!--
ignore --> trong Chương 8), nên bạn có thể truyền một chuỗi định dạng chứa các placeholder `{}` và các giá trị để đặt vào những placeholder đó. Thông báo tùy chỉnh hữu ích để ghi lại ý nghĩa của một khẳng định; khi một kiểm thử thất bại, bạn sẽ hiểu rõ hơn vấn đề với mã là gì.

Ví dụ, giả sử chúng ta có một hàm chào mọi người theo tên và chúng ta muốn kiểm thử rằng tên chúng ta truyền vào hàm xuất hiện trong đầu ra:

<span class="filename">Tên file: src/lib.rs</span>

```rust,noplayground
{{#rustdoc_include ../listings/ch11-writing-automated-tests/no-listing-05-greeter/src/lib.rs}}
```

Các yêu cầu cho chương trình này chưa được thống nhất, và chúng ta khá chắc văn bản `Hello` ở đầu lời chào sẽ thay đổi. Chúng ta quyết định không muốn phải cập nhật kiểm thử khi các yêu cầu thay đổi, nên thay vì kiểm tra sự bằng nhau chính xác với giá trị trả về từ hàm `greeting`, chúng ta sẽ chỉ khẳng định rằng đầu ra chứa văn bản của tham số đầu vào.

Giờ hãy đưa một lỗi vào mã này bằng cách đổi `greeting` để loại bỏ `name` để xem thông báo thất bại kiểm thử mặc định trông thế nào:

```rust,not_desired_behavior,noplayground
{{#rustdoc_include ../listings/ch11-writing-automated-tests/no-listing-06-greeter-with-bug/src/lib.rs:here}}
```

Chạy kiểm thử này cho kết quả sau:

```console
{{#include ../listings/ch11-writing-automated-tests/no-listing-06-greeter-with-bug/output.txt}}
```

Kết quả này chỉ cho biết khẳng định thất bại và dòng nào chứa khẳng định. Một thông báo thất bại hữu ích hơn sẽ in giá trị từ hàm `greeting`. Hãy thêm một thông báo thất bại tùy chỉnh gồm một chuỗi định dạng với một placeholder được điền bằng giá trị thực tế chúng ta nhận được từ hàm `greeting`:

```rust,ignore
{{#rustdoc_include ../listings/ch11-writing-automated-tests/no-listing-07-custom-failure-message/src/lib.rs:here}}
```

Giờ khi chạy kiểm thử, chúng ta sẽ nhận một thông báo lỗi nhiều thông tin hơn:

```console
{{#include ../listings/ch11-writing-automated-tests/no-listing-07-custom-failure-message/output.txt}}
```

Chúng ta có thể thấy giá trị chúng ta thực sự nhận được trong kết quả kiểm thử, điều sẽ giúp chúng ta gỡ lỗi những gì đã xảy ra thay vì những gì chúng ta mong đợi xảy ra.

### Kiểm tra panic với `should_panic` {#checking-for-panics-with-should_panic}

Ngoài việc kiểm tra giá trị trả về, điều quan trọng là kiểm tra rằng mã của chúng ta xử lý các điều kiện lỗi như chúng ta mong đợi. Ví dụ, hãy xét kiểu `Guess` mà chúng ta đã tạo ở Chương 9, Listing 9-13. Mã khác dùng `Guess` phụ thuộc vào đảm bảo rằng các instance `Guess` sẽ chỉ chứa các giá trị từ 1 đến 100. Chúng ta có thể viết một kiểm thử đảm bảo rằng việc cố tạo một instance `Guess` với giá trị nằm ngoài khoảng đó sẽ panic.

Chúng ta làm điều này bằng cách thêm thuộc tính `should_panic` vào hàm kiểm thử. Kiểm thử đạt nếu mã bên trong hàm panic; kiểm thử thất bại nếu mã bên trong hàm không panic.

Listing 11-8 cho thấy một kiểm thử kiểm tra rằng các điều kiện lỗi của `Guess::new` xảy ra khi chúng ta mong đợi.

<Listing number="11-8" file-name="src/lib.rs" caption="Kiểm thử rằng một điều kiện sẽ gây ra `panic!`">

```rust,noplayground
{{#rustdoc_include ../listings/ch11-writing-automated-tests/listing-11-08/src/lib.rs}}
```

</Listing>

Chúng ta đặt thuộc tính `#[should_panic]` sau thuộc tính `#[test]` và trước hàm kiểm thử mà nó áp dụng. Hãy xem kết quả khi kiểm thử này đạt:

```console
{{#include ../listings/ch11-writing-automated-tests/listing-11-08/output.txt}}
```

Trông tốt! Giờ hãy đưa một lỗi vào mã bằng cách loại bỏ điều kiện khiến hàm `new` panic nếu giá trị lớn hơn 100:

```rust,not_desired_behavior,noplayground
{{#rustdoc_include ../listings/ch11-writing-automated-tests/no-listing-08-guess-with-bug/src/lib.rs:here}}
```

Khi chạy kiểm thử trong Listing 11-8, nó sẽ thất bại:

```console
{{#include ../listings/ch11-writing-automated-tests/no-listing-08-guess-with-bug/output.txt}}
```

Chúng ta không nhận được thông báo hữu ích lắm trong trường hợp này, nhưng khi nhìn vào hàm kiểm thử, chúng ta thấy nó được chú thích bằng `#[should_panic]`. Thất bại chúng ta nhận được nghĩa là mã trong hàm kiểm thử không gây ra panic.

Các kiểm thử dùng `should_panic` có thể không chính xác. Một kiểm thử `should_panic` sẽ đạt ngay cả khi kiểm thử panic vì lý do khác với lý do chúng ta mong đợi. Để làm các kiểm thử `should_panic` chính xác hơn, chúng ta có thể thêm một tham số tùy chọn `expected` vào thuộc tính `should_panic`. Test harness sẽ đảm bảo rằng thông báo thất bại chứa văn bản được cung cấp. Ví dụ, hãy xét mã đã sửa đổi cho `Guess` trong Listing 11-9 nơi hàm `new` panic với các thông điệp khác nhau tùy theo giá trị quá nhỏ hay quá lớn.

<Listing number="11-9" file-name="src/lib.rs" caption="Kiểm thử một `panic!` với thông điệp panic chứa một chuỗi con được chỉ định">

```rust,noplayground
{{#rustdoc_include ../listings/ch11-writing-automated-tests/listing-11-09/src/lib.rs:here}}
```

</Listing>

Kiểm thử này sẽ đạt vì giá trị chúng ta đặt trong tham số `expected` của thuộc tính `should_panic` là một chuỗi con của thông điệp mà hàm `Guess::new` panic. Chúng ta có thể đã chỉ định toàn bộ thông điệp panic mà chúng ta mong đợi, trong trường hợp này sẽ là `Guess value must be less than or equal to 100, got 200`. Điều bạn chọn chỉ định phụ thuộc vào mức độ thông điệp panic là duy nhất hay động và mức độ chính xác bạn muốn kiểm thử của mình. Trong trường hợp này, một chuỗi con của thông điệp panic là đủ để đảm bảo rằng mã trong hàm kiểm thử thực thi trường hợp `else if value > 100`.

Để xem điều gì xảy ra khi một kiểm thử `should_panic` có thông điệp `expected` thất bại, hãy lại đưa một lỗi vào mã bằng cách hoán đổi thân của các khối `if value < 1` và `else if value > 100`:

```rust,ignore,not_desired_behavior
{{#rustdoc_include ../listings/ch11-writing-automated-tests/no-listing-09-guess-with-panic-msg-bug/src/lib.rs:here}}
```

Lần này khi chạy kiểm thử `should_panic`, nó sẽ thất bại:

```console
{{#include ../listings/ch11-writing-automated-tests/no-listing-09-guess-with-panic-msg-bug/output.txt}}
```

Thông báo thất bại cho biết kiểm thử này quả thực đã panic như chúng ta mong đợi, nhưng thông điệp panic không bao gồm chuỗi mong đợi `less than or equal to 100`. Thông điệp panic mà chúng ta thực sự nhận được trong trường hợp này là `Guess value must be greater than or equal to 1, got 200`. Giờ chúng ta có thể bắt đầu tìm xem lỗi nằm ở đâu!

### Dùng `Result<T, E>` trong kiểm thử {#using-result-in-tests}

Tất cả các kiểm thử của chúng ta cho đến giờ đều panic khi thất bại. Chúng ta cũng có thể viết các kiểm thử dùng `Result<T, E>`! Đây là kiểm thử từ Listing 11-1, được viết lại để dùng `Result<T, E>` và trả về `Err` thay vì panic:

```rust,noplayground
{{#rustdoc_include ../listings/ch11-writing-automated-tests/no-listing-10-result-in-tests/src/lib.rs:here}}
```

Hàm `it_works` giờ có kiểu trả về `Result<(), String>`. Trong thân hàm, thay vì gọi macro `assert_eq!`, chúng ta trả về `Ok(())` khi kiểm thử đạt và một `Err` chứa một `String` khi kiểm thử thất bại.

Viết kiểm thử để chúng trả về `Result<T, E>` cho phép bạn dùng toán tử dấu hỏi chấm trong thân kiểm thử, có thể là một cách tiện lợi để viết các kiểm thử nên thất bại nếu bất kỳ thao tác nào trong chúng trả về variant `Err`.

Bạn không thể dùng chú thích `#[should_panic]` trên các kiểm thử dùng `Result<T, E>`. Để khẳng định một thao tác trả về variant `Err`, _đừng_ dùng toán tử dấu hỏi chấm trên giá trị `Result<T, E>`. Thay vào đó, hãy dùng `assert!(value.is_err())`.

Giờ bạn đã biết nhiều cách viết kiểm thử, hãy xem điều gì đang xảy ra khi chúng ta chạy kiểm thử và khám phá các tùy chọn khác nhau chúng ta có thể dùng với `cargo test`.

[concatenating]: ch08-02-strings.html#concatenating-with--or-format
[bench]: ../unstable-book/library-features/test.html
[ignoring]: ch11-02-running-tests.html#ignoring-tests-unless-specifically-requested
[subset]: ch11-02-running-tests.html#running-a-subset-of-tests-by-name
[controlling-how-tests-are-run]: ch11-02-running-tests.html#controlling-how-tests-are-run
[derivable-traits]: appendix-03-derivable-traits.html
[doc-comments]: ch14-02-publishing-to-crates-io.html#documentation-comments-as-tests
[paths-for-referring-to-an-item-in-the-module-tree]: ch07-03-paths-for-referring-to-an-item-in-the-module-tree.html
