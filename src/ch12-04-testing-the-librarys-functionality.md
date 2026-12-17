<!-- Old headings. Do not remove or links may break. -->
<a id="developing-the-librarys-functionality-with-test-driven-development"></a>

## Thêm chức năng bằng phát triển hướng kiểm thử (TDD) {#adding-functionality-with-test-driven-development}

Giờ chúng ta đã có logic tìm kiếm trong _src/lib.rs_ tách biệt khỏi hàm `main`, việc viết kiểm thử cho chức năng cốt lõi của mã dễ hơn nhiều. Chúng ta có thể gọi trực tiếp các hàm với nhiều đối số khác nhau và kiểm tra các giá trị trả về mà không phải gọi file nhị phân của chúng ta từ dòng lệnh.

Trong mục này, chúng ta sẽ thêm logic tìm kiếm vào chương trình `minigrep` bằng quy trình phát triển hướng kiểm thử (test-driven development - TDD) với các bước sau:

1. Viết một kiểm thử thất bại và chạy nó để đảm bảo nó thất bại vì lý do bạn mong đợi.
2. Viết hoặc sửa vừa đủ mã để làm kiểm thử mới đạt.
3. Tái cấu trúc mã bạn vừa thêm hoặc thay đổi và đảm bảo các kiểm thử tiếp tục đạt.
4. Lặp lại từ bước 1!

Dù chỉ là một trong nhiều cách để viết phần mềm, TDD có thể giúp định hướng thiết kế mã. Viết kiểm thử trước khi viết mã làm kiểm thử đạt giúp duy trì độ bao phủ kiểm thử cao trong suốt quá trình.

Chúng ta sẽ dẫn dắt bằng kiểm thử việc cài đặt chức năng sẽ thực sự tìm chuỗi truy vấn trong nội dung file và tạo ra danh sách các dòng khớp với truy vấn. Chúng ta sẽ thêm chức năng này trong một hàm gọi là `search`.

### Viết một kiểm thử thất bại {#writing-a-failing-test}

Trong _src/lib.rs_, chúng ta sẽ thêm một module `tests` với một hàm kiểm thử, như chúng ta đã làm ở [Chương 11][ch11-anatomy]<!-- ignore -->. Hàm kiểm thử chỉ định hành vi chúng ta muốn hàm `search` có: nó sẽ nhận một truy vấn và văn bản để tìm kiếm, và nó sẽ chỉ trả về các dòng từ văn bản chứa truy vấn. Listing 12-15 cho thấy kiểm thử này.

<Listing number="12-15" file-name="src/lib.rs" caption="Tạo một kiểm thử thất bại cho hàm `search` cho chức năng mà chúng ta mong có">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch12-an-io-project/listing-12-15/src/lib.rs:here}}
```

</Listing>

Kiểm thử này tìm chuỗi `"duct"`. Văn bản chúng ta đang tìm kiếm có ba dòng, chỉ một dòng chứa `"duct"` (lưu ý rằng dấu gạch chéo ngược sau dấu nháy kép mở bảo Rust không đặt ký tự xuống dòng ở đầu nội dung của string literal này). Chúng ta khẳng định rằng giá trị trả về từ hàm `search` chỉ chứa dòng mà chúng ta mong đợi.

Nếu chạy kiểm thử này, hiện giờ nó sẽ thất bại vì macro `unimplemented!` panic với thông điệp “not implemented”. Theo các nguyên tắc TDD, chúng ta sẽ thực hiện một bước nhỏ là thêm vừa đủ mã để kiểm thử không panic khi gọi hàm bằng cách định nghĩa hàm `search` luôn trả về một vector rỗng, như trong Listing 12-16. Sau đó, kiểm thử sẽ biên dịch được và thất bại vì một vector rỗng không khớp với một vector chứa dòng `"safe, fast, productive."`.

<Listing number="12-16" file-name="src/lib.rs" caption="Định nghĩa vừa đủ hàm `search` để gọi nó sẽ không panic">

```rust,noplayground
{{#rustdoc_include ../listings/ch12-an-io-project/listing-12-16/src/lib.rs:here}}
```

</Listing>

Giờ hãy thảo luận vì sao chúng ta cần định nghĩa một lifetime tường minh `'a` trong chữ ký của `search` và dùng lifetime đó với đối số `contents` và giá trị trả về. Hãy nhớ ở [Chương 10][ch10-lifetimes]<!-- ignore --> rằng các tham số lifetime chỉ định lifetime của đối số nào được kết nối với lifetime của giá trị trả về. Trong trường hợp này, chúng ta cho biết vector trả về nên chứa các string slice tham chiếu đến các slice của đối số `contents` (thay vì đối số `query`).

Nói cách khác, chúng ta nói với Rust rằng dữ liệu do hàm `search` trả về sẽ sống bằng dữ liệu được truyền vào hàm `search` trong đối số `contents`. Điều này quan trọng! Dữ liệu được tham chiếu _bởi_ một slice cần hợp lệ để tham chiếu hợp lệ; nếu trình biên dịch giả định chúng ta đang tạo string slice của `query` thay vì `contents`, nó sẽ kiểm tra an toàn không chính xác.

Nếu chúng ta quên các chú thích lifetime và cố biên dịch hàm này, chúng ta sẽ nhận lỗi này:

```console
{{#include ../listings/ch12-an-io-project/output-only-02-missing-lifetimes/output.txt}}
```

Rust không thể biết chúng ta cần tham số nào trong hai tham số cho đầu ra, nên chúng ta cần nói tường minh cho nó. Lưu ý rằng văn bản trợ giúp gợi ý chỉ định cùng tham số lifetime cho tất cả các tham số và kiểu đầu ra, điều này là không đúng! Vì `contents` là tham số chứa toàn bộ văn bản của chúng ta và chúng ta muốn trả về các phần của văn bản đó khớp, chúng ta biết `contents` là tham số duy nhất nên được kết nối với giá trị trả về bằng cú pháp lifetime.

Các ngôn ngữ lập trình khác không yêu cầu bạn kết nối đối số với giá trị trả về trong chữ ký, nhưng thực hành này sẽ dễ dần theo thời gian. Bạn có thể muốn so sánh ví dụ này với các ví dụ trong mục [“Kiểm tra tính hợp lệ của tham chiếu với Lifetime”][validating-references-with-lifetimes]<!-- ignore --> ở Chương 10.

### Viết mã để vượt qua kiểm thử {#writing-code-to-pass-the-test}

Hiện giờ, kiểm thử của chúng ta đang thất bại vì chúng ta luôn trả về một vector rỗng. Để sửa điều đó và cài đặt `search`, chương trình của chúng ta cần làm theo các bước sau:

1. Lặp qua từng dòng của nội dung.
2. Kiểm tra xem dòng có chứa chuỗi truy vấn của chúng ta không.
3. Nếu có, thêm nó vào danh sách các giá trị chúng ta đang trả về.
4. Nếu không, không làm gì.
5. Trả về danh sách các kết quả khớp.

Hãy làm qua từng bước, bắt đầu bằng việc lặp qua các dòng.

#### Lặp qua các dòng bằng phương thức `lines` {#iterating-through-lines-with-the-lines-method}

Rust có một phương thức hữu ích để xử lý việc lặp từng dòng của chuỗi, được đặt tên tiện lợi là `lines`, hoạt động như trong Listing 12-17. Lưu ý rằng mã này chưa biên dịch được.

<Listing number="12-17" file-name="src/lib.rs" caption="Lặp qua từng dòng trong `contents`">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch12-an-io-project/listing-12-17/src/lib.rs:here}}
```

</Listing>

Phương thức `lines` trả về một iterator. Chúng ta sẽ nói về iterator sâu ở [Chương 13][ch13-iterators]<!-- ignore -->. Nhưng hãy nhớ rằng bạn đã thấy cách dùng iterator này trong [Listing 3-5][ch3-iter]<!-- ignore -->, nơi chúng ta dùng vòng lặp `for` với một iterator để chạy một số mã trên từng phần tử trong một collection.

#### Tìm truy vấn trong từng dòng {#searching-each-line-for-the-query}

Tiếp theo, chúng ta sẽ kiểm tra xem dòng hiện tại có chứa chuỗi truy vấn của chúng ta không. May mắn là chuỗi có một phương thức hữu ích tên `contains` làm điều này cho chúng ta! Hãy thêm một lời gọi phương thức `contains` trong hàm `search`, như trong Listing 12-18. Lưu ý rằng mã này vẫn chưa biên dịch được.

<Listing number="12-18" file-name="src/lib.rs" caption="Thêm chức năng để xem dòng có chứa chuỗi trong `query` không">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch12-an-io-project/listing-12-18/src/lib.rs:here}}
```

</Listing>

Hiện giờ, chúng ta đang xây dựng dần chức năng. Để mã biên dịch được, chúng ta cần trả về một giá trị từ thân hàm như chúng ta đã nói trong chữ ký hàm.

#### Lưu các dòng khớp {#storing-matching-lines}

Để hoàn thành hàm này, chúng ta cần một cách lưu các dòng khớp mà chúng ta muốn trả về. Cho việc đó, chúng ta có thể tạo một vector khả biến trước vòng lặp `for` và gọi phương thức `push` để lưu một `line` vào vector. Sau vòng lặp `for`, chúng ta trả về vector, như trong Listing 12-19.

<Listing number="12-19" file-name="src/lib.rs" caption="Lưu các dòng khớp để chúng ta có thể trả về chúng">

```rust,ignore
{{#rustdoc_include ../listings/ch12-an-io-project/listing-12-19/src/lib.rs:here}}
```

</Listing>

Giờ hàm `search` sẽ chỉ trả về các dòng chứa `query`, và kiểm thử của chúng ta sẽ đạt. Hãy chạy kiểm thử:

```console
{{#include ../listings/ch12-an-io-project/listing-12-19/output.txt}}
```

Kiểm thử của chúng ta đã đạt, nên chúng ta biết nó hoạt động!

Đến đây, chúng ta có thể cân nhắc các cơ hội tái cấu trúc cài đặt của hàm search trong khi giữ cho các kiểm thử đạt để duy trì cùng chức năng. Mã trong hàm search không tệ lắm, nhưng nó không tận dụng một số tính năng hữu ích của iterator. Chúng ta sẽ quay lại ví dụ này ở [Chương 13][ch13-iterators]<!-- ignore -->, nơi chúng ta sẽ khám phá iterator chi tiết, và xem cách cải thiện nó.

Giờ toàn bộ chương trình sẽ hoạt động! Hãy thử, đầu tiên với một từ sẽ trả về chính xác một dòng từ bài thơ của Emily Dickinson: _frog_.

```console
{{#include ../listings/ch12-an-io-project/no-listing-02-using-search-in-run/output.txt}}
```

Tuyệt! Giờ hãy thử một từ sẽ khớp nhiều dòng, như _body_:

```console
{{#include ../listings/ch12-an-io-project/output-only-03-multiple-matches/output.txt}}
```

Và cuối cùng, hãy đảm bảo rằng chúng ta không nhận dòng nào khi tìm một từ không có ở đâu trong bài thơ, chẳng hạn _monomorphization_:

```console
{{#include ../listings/ch12-an-io-project/output-only-04-no-matches/output.txt}}
```

Xuất sắc! Chúng ta đã xây dựng phiên bản mini của riêng mình của một công cụ cổ điển và học được nhiều về cách cấu trúc ứng dụng. Chúng ta cũng đã học một chút về đầu vào và đầu ra file, lifetime, kiểm thử và phân tích dòng lệnh.

Để hoàn thiện dự án này, chúng ta sẽ trình bày ngắn gọn cách làm việc với biến môi trường và cách in ra standard error, cả hai đều hữu ích khi bạn viết các chương trình dòng lệnh.

[validating-references-with-lifetimes]: ch10-03-lifetime-syntax.html#validating-references-with-lifetimes
[ch11-anatomy]: ch11-01-writing-tests.html#the-anatomy-of-a-test-function
[ch10-lifetimes]: ch10-03-lifetime-syntax.html
[ch3-iter]: ch03-05-control-flow.html#looping-through-a-collection-with-for
[ch13-iterators]: ch13-02-iterators.html
