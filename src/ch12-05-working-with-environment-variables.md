## Làm việc với biến môi trường {#working-with-environment-variables}

Chúng ta sẽ cải thiện file nhị phân `minigrep` bằng cách thêm một tính năng bổ sung: một tùy chọn tìm kiếm không phân biệt hoa thường mà người dùng có thể bật thông qua một biến môi trường. Chúng ta có thể làm tính năng này thành một tùy chọn dòng lệnh và yêu cầu người dùng nhập nó mỗi lần họ muốn nó áp dụng, nhưng bằng cách thay vào đó làm nó thành biến môi trường, chúng ta cho phép người dùng đặt biến môi trường một lần và có tất cả các tìm kiếm của họ không phân biệt hoa thường trong phiên terminal đó.

<!-- Old headings. Do not remove or links may break. -->
<a id="writing-a-failing-test-for-the-case-insensitive-search-function"></a>

### Viết kiểm thử thất bại cho tìm kiếm không phân biệt hoa thường {#writing-a-failing-test-for-case-insensitive-search}

Trước tiên chúng ta thêm một hàm `search_case_insensitive` mới vào thư viện `minigrep` sẽ được gọi khi biến môi trường có giá trị. Chúng ta sẽ tiếp tục theo quy trình TDD, nên bước đầu tiên lại là viết một kiểm thử thất bại. Chúng ta sẽ thêm một kiểm thử mới cho hàm `search_case_insensitive` mới và đổi tên kiểm thử cũ từ `one_result` thành `case_sensitive` để làm rõ sự khác biệt giữa hai kiểm thử, như trong Listing 12-20.

<Listing number="12-20" file-name="src/lib.rs" caption="Thêm một kiểm thử thất bại mới cho hàm không phân biệt hoa thường mà chúng ta sắp thêm">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch12-an-io-project/listing-12-20/src/lib.rs:here}}
```

</Listing>

Lưu ý rằng chúng ta cũng đã sửa `contents` của kiểm thử cũ. Chúng ta đã thêm một dòng mới với văn bản `"Duct tape."` dùng chữ _D_ hoa mà không nên khớp với truy vấn `"duct"` khi chúng ta tìm kiếm theo cách phân biệt hoa thường. Thay đổi kiểm thử cũ theo cách này giúp đảm bảo rằng chúng ta không vô tình làm hỏng chức năng tìm kiếm phân biệt hoa thường mà chúng ta đã cài đặt. Kiểm thử này giờ sẽ đạt và nên tiếp tục đạt khi chúng ta làm việc với tìm kiếm không phân biệt hoa thường.

Kiểm thử mới cho tìm kiếm _không_ phân biệt hoa thường dùng `"rUsT"` làm truy vấn. Trong hàm `search_case_insensitive` mà chúng ta sắp thêm, truy vấn `"rUsT"` nên khớp với dòng chứa `"Rust:"` với chữ _R_ hoa và khớp với dòng `"Trust me."` dù cả hai có kiểu hoa thường khác với truy vấn. Đây là kiểm thử thất bại của chúng ta, và nó sẽ không biên dịch được vì chúng ta chưa định nghĩa hàm `search_case_insensitive`. Hãy thoải mái thêm một cài đặt khung luôn trả về vector rỗng, tương tự cách chúng ta đã làm với hàm `search` trong Listing 12-16 để thấy kiểm thử biên dịch và thất bại.

### Cài đặt hàm `search_case_insensitive` {#implementing-the-search_case_insensitive-function}

Hàm `search_case_insensitive`, trình bày trong Listing 12-21, sẽ gần như giống hàm `search`. Điểm khác biệt duy nhất là chúng ta sẽ chuyển `query` và từng `line` thành chữ thường để bất kể kiểu hoa thường của các đối số đầu vào, chúng sẽ cùng kiểu khi chúng ta kiểm tra xem dòng có chứa truy vấn không.

<Listing number="12-21" file-name="src/lib.rs" caption="Định nghĩa hàm `search_case_insensitive` để chuyển truy vấn và dòng thành chữ thường trước khi so sánh chúng">

```rust,noplayground
{{#rustdoc_include ../listings/ch12-an-io-project/listing-12-21/src/lib.rs:here}}
```

</Listing>

Đầu tiên, chúng ta chuyển chuỗi `query` thành chữ thường và lưu nó vào một biến mới cùng tên, che khuất (shadow) `query` gốc. Gọi `to_lowercase` trên truy vấn là cần thiết để dù truy vấn của người dùng là `"rust"`, `"RUST"`, `"Rust"` hay `"rUsT"`, chúng ta sẽ coi truy vấn như thể nó là `"rust"` và không phân biệt hoa thường. Dù `to_lowercase` sẽ xử lý Unicode cơ bản, nó sẽ không chính xác 100 phần trăm. Nếu chúng ta đang viết một ứng dụng thực, chúng ta sẽ muốn làm thêm một chút ở đây, nhưng mục này nói về biến môi trường, không phải Unicode, nên chúng ta sẽ để nguyên ở đây.

Lưu ý rằng `query` giờ là một `String` thay vì string slice vì gọi `to_lowercase` tạo dữ liệu mới thay vì tham chiếu dữ liệu hiện có. Chẳng hạn truy vấn là `"rUsT"`: string slice đó không chứa chữ `u` hay `t` thường để chúng ta dùng, nên chúng ta phải cấp phát một `String` mới chứa `"rust"`. Khi chúng ta truyền `query` làm đối số cho phương thức `contains` bây giờ, chúng ta cần thêm dấu và vì chữ ký của `contains` được định nghĩa để nhận một string slice.

Tiếp theo, chúng ta thêm một lời gọi `to_lowercase` trên mỗi `line` để chuyển tất cả ký tự thành chữ thường. Giờ chúng ta đã chuyển `line` và `query` thành chữ thường, chúng ta sẽ tìm thấy các kết quả khớp bất kể kiểu hoa thường của truy vấn là gì.

Hãy xem cài đặt này có vượt qua các kiểm thử không:

```console
{{#include ../listings/ch12-an-io-project/listing-12-21/output.txt}}
```

Tuyệt! Chúng đã đạt. Giờ hãy gọi hàm `search_case_insensitive` mới từ hàm `run`. Trước tiên, chúng ta sẽ thêm một tùy chọn cấu hình vào struct `Config` để chuyển đổi giữa tìm kiếm phân biệt và không phân biệt hoa thường. Thêm trường này sẽ gây ra lỗi trình biên dịch vì chúng ta chưa khởi tạo trường này ở đâu:

<span class="filename">Tên file: src/main.rs</span>

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch12-an-io-project/listing-12-22/src/main.rs:here}}
```

Chúng ta đã thêm trường `ignore_case` chứa một Boolean. Tiếp theo, chúng ta cần hàm `run` kiểm tra giá trị của trường `ignore_case` và dùng nó để quyết định gọi hàm `search` hay hàm `search_case_insensitive`, như trong Listing 12-22. Mã này vẫn chưa biên dịch được.

<Listing number="12-22" file-name="src/main.rs" caption="Gọi `search` hoặc `search_case_insensitive` dựa trên giá trị trong `config.ignore_case`">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch12-an-io-project/listing-12-22/src/main.rs:there}}
```

</Listing>

Cuối cùng, chúng ta cần kiểm tra biến môi trường. Các hàm để làm việc với biến môi trường nằm trong module `env` của thư viện chuẩn, vốn đã nằm trong phạm vi ở đầu _src/main.rs_. Chúng ta sẽ dùng hàm `var` từ module `env` để kiểm tra xem có giá trị nào được đặt cho biến môi trường tên `IGNORE_CASE` không, như trong Listing 12-23.

<Listing number="12-23" file-name="src/main.rs" caption="Kiểm tra bất kỳ giá trị nào trong biến môi trường tên `IGNORE_CASE`">

```rust,ignore,noplayground
{{#rustdoc_include ../listings/ch12-an-io-project/listing-12-23/src/main.rs:here}}
```

</Listing>

Ở đây, chúng ta tạo một biến mới, `ignore_case`. Để đặt giá trị của nó, chúng ta gọi hàm `env::var` và truyền cho nó tên của biến môi trường `IGNORE_CASE`. Hàm `env::var` trả về một `Result` sẽ là variant `Ok` thành công chứa giá trị của biến môi trường nếu biến môi trường được đặt thành bất kỳ giá trị nào. Nó sẽ trả về variant `Err` nếu biến môi trường không được đặt.

Chúng ta đang dùng phương thức `is_ok` trên `Result` để kiểm tra xem biến môi trường có được đặt không, nghĩa là chương trình nên thực hiện tìm kiếm không phân biệt hoa thường. Nếu biến môi trường `IGNORE_CASE` không được đặt thành bất cứ thứ gì, `is_ok` sẽ trả về `false` và chương trình sẽ thực hiện tìm kiếm phân biệt hoa thường. Chúng ta không quan tâm đến _giá trị_ của biến môi trường, chỉ quan tâm nó được đặt hay không, nên chúng ta kiểm tra `is_ok` thay vì dùng `unwrap`, `expect`, hay bất kỳ phương thức nào khác chúng ta đã thấy trên `Result`.

Chúng ta truyền giá trị trong biến `ignore_case` cho instance `Config` để hàm `run` có thể đọc giá trị đó và quyết định gọi `search_case_insensitive` hay `search`, như chúng ta đã cài đặt trong Listing 12-22.

Hãy thử! Trước tiên, chúng ta sẽ chạy chương trình mà không đặt biến môi trường và với truy vấn `to`, nên khớp bất kỳ dòng nào chứa từ _to_ ở dạng toàn chữ thường:

```console
{{#include ../listings/ch12-an-io-project/listing-12-23/output.txt}}
```

Có vẻ vẫn hoạt động! Giờ hãy chạy chương trình với `IGNORE_CASE` được đặt thành `1` nhưng với cùng truy vấn `to`:

```console
$ IGNORE_CASE=1 cargo run -- to poem.txt
```

Nếu bạn đang dùng PowerShell, bạn sẽ cần đặt biến môi trường và chạy chương trình bằng các lệnh riêng biệt:

```console
PS> $Env:IGNORE_CASE=1; cargo run -- to poem.txt
```

Việc này sẽ làm `IGNORE_CASE` được giữ lại trong phần còn lại của phiên shell của bạn. Nó có thể được bỏ đặt bằng cmdlet `Remove-Item`:

```console
PS> Remove-Item Env:IGNORE_CASE
```

Chúng ta sẽ nhận được các dòng chứa _to_ có thể có chữ hoa:

<!-- manual-regeneration
cd listings/ch12-an-io-project/listing-12-23
IGNORE_CASE=1 cargo run -- to poem.txt
can't extract because of the environment variable
-->

```console
Are you nobody, too?
How dreary to be somebody!
To tell your name the livelong day
To an admiring bog!
```

Tuyệt vời, chúng ta cũng nhận được các dòng chứa _To_! Chương trình `minigrep` của chúng ta giờ có thể thực hiện tìm kiếm không phân biệt hoa thường được điều khiển bởi một biến môi trường. Giờ bạn đã biết cách quản lý các tùy chọn được đặt bằng đối số dòng lệnh hoặc biến môi trường.

Một số chương trình cho phép đối số _và_ biến môi trường cho cùng một cấu hình. Trong những trường hợp đó, các chương trình quyết định cái này hay cái kia được ưu tiên. Là một bài tập khác cho riêng bạn, hãy thử điều khiển việc phân biệt hoa thường thông qua một đối số dòng lệnh hoặc một biến môi trường. Hãy quyết định xem đối số dòng lệnh hay biến môi trường nên được ưu tiên nếu chương trình được chạy với một cái đặt là phân biệt hoa thường và một cái đặt là bỏ qua hoa thường.

Module `std::env` chứa nhiều tính năng hữu ích khác để xử lý biến môi trường: hãy xem tài liệu của nó để biết những gì có sẵn.
