## Tái cấu trúc để cải thiện tính module hóa và xử lý lỗi {#refactoring-to-improve-modularity-and-error-handling}

Để cải thiện chương trình của chúng ta, chúng ta sẽ sửa bốn vấn đề liên quan đến cấu trúc của chương trình và cách nó xử lý các lỗi tiềm ẩn. Thứ nhất, hàm `main` của chúng ta hiện thực hiện hai tác vụ: nó phân tích đối số và đọc file. Khi chương trình lớn lên, số lượng tác vụ riêng biệt mà hàm `main` xử lý sẽ tăng. Khi một hàm có thêm trách nhiệm, nó trở nên khó suy luận hơn, khó kiểm thử hơn, và khó thay đổi hơn mà không làm hỏng một trong các phần của nó. Tốt nhất là tách chức năng để mỗi hàm chịu trách nhiệm cho một tác vụ.

Vấn đề này cũng gắn với vấn đề thứ hai: dù `query` và `file_path` là các biến cấu hình của chương trình, các biến như `contents` được dùng để thực hiện logic của chương trình. `main` càng dài, chúng ta càng cần đưa nhiều biến vào phạm vi; càng có nhiều biến trong phạm vi, càng khó theo dõi mục đích của từng biến. Tốt nhất là nhóm các biến cấu hình vào một cấu trúc để làm rõ mục đích của chúng.

Vấn đề thứ ba là chúng ta đã dùng `expect` để in thông báo lỗi khi đọc file thất bại, nhưng thông báo lỗi chỉ in `Should have been able to read the file`. Đọc một file có thể thất bại theo nhiều cách: ví dụ, file có thể bị thiếu, hoặc chúng ta có thể không có quyền mở nó. Hiện giờ, bất kể tình huống nào, chúng ta sẽ in cùng một thông báo lỗi cho mọi thứ, điều này sẽ không cung cấp cho người dùng bất kỳ thông tin nào!

Thứ tư, chúng ta dùng `expect` để xử lý lỗi, và nếu người dùng chạy chương trình mà không chỉ định đủ đối số, họ sẽ nhận lỗi `index out of bounds` từ Rust mà không giải thích rõ vấn đề. Sẽ tốt nhất nếu tất cả mã xử lý lỗi nằm ở một nơi để những người bảo trì tương lai chỉ có một nơi để tham khảo mã nếu logic xử lý lỗi cần thay đổi. Việc có tất cả mã xử lý lỗi ở một nơi cũng sẽ đảm bảo chúng ta đang in các thông báo có ý nghĩa với người dùng cuối của chúng ta.

Hãy giải quyết bốn vấn đề này bằng cách tái cấu trúc dự án của chúng ta.

<!-- Old headings. Do not remove or links may break. -->

<a id="separation-of-concerns-for-binary-projects"></a>

### Tách các mối quan tâm trong dự án Binary {#separating-concerns-in-binary-projects}

Vấn đề tổ chức về việc giao trách nhiệm cho nhiều tác vụ cho hàm `main` là phổ biến với nhiều dự án binary. Do đó, nhiều lập trình viên Rust thấy hữu ích khi tách các mối quan tâm riêng biệt của một chương trình binary khi hàm `main` bắt đầu lớn. Quá trình này có các bước sau:

- Tách chương trình của bạn thành file _main.rs_ và file _lib.rs_ và chuyển logic của chương trình sang _lib.rs_.
- Miễn là logic phân tích dòng lệnh của bạn còn nhỏ, nó có thể ở lại trong hàm `main`.
- Khi logic phân tích dòng lệnh bắt đầu trở nên phức tạp, hãy tách nó ra khỏi hàm `main` vào các hàm hoặc kiểu khác.

Các trách nhiệm còn lại trong hàm `main` sau quá trình này nên giới hạn ở những điều sau:

- Gọi logic phân tích dòng lệnh với các giá trị đối số
- Thiết lập mọi cấu hình khác
- Gọi hàm `run` trong _lib.rs_
- Xử lý lỗi nếu `run` trả về lỗi

Mẫu này là về việc tách các mối quan tâm: _main.rs_ xử lý việc chạy chương trình và _lib.rs_ xử lý toàn bộ logic của tác vụ đang làm. Vì bạn không thể kiểm thử trực tiếp hàm `main`, cấu trúc này cho phép bạn kiểm thử toàn bộ logic của chương trình bằng cách chuyển nó ra khỏi hàm `main`. Mã còn lại trong hàm `main` sẽ đủ nhỏ để xác minh tính đúng đắn của nó bằng cách đọc nó. Hãy làm lại chương trình của chúng ta theo quy trình này.

#### Tách bộ phân tích đối số {#extracting-the-argument-parser}

Chúng ta sẽ tách chức năng phân tích đối số thành một hàm mà `main` sẽ gọi. Listing 12-5 cho thấy phần đầu mới của hàm `main` gọi một hàm mới `parse_config`, mà chúng ta sẽ định nghĩa trong _src/main.rs_.

<Listing number="12-5" file-name="src/main.rs" caption="Tách hàm `parse_config` từ `main`">

```rust,ignore
{{#rustdoc_include ../listings/ch12-an-io-project/listing-12-05/src/main.rs:here}}
```

</Listing>

Chúng ta vẫn đang thu thập các đối số dòng lệnh vào một vector, nhưng thay vì gán giá trị đối số ở chỉ số 1 cho biến `query` và giá trị đối số ở chỉ số 2 cho biến `file_path` trong hàm `main`, chúng ta truyền toàn bộ vector cho hàm `parse_config`. Hàm `parse_config` khi đó chứa logic xác định đối số nào đi vào biến nào và truyền các giá trị trở lại cho `main`. Chúng ta vẫn tạo các biến `query` và `file_path` trong `main`, nhưng `main` không còn trách nhiệm xác định các đối số dòng lệnh và biến tương ứng như thế nào.

Việc làm lại này có thể có vẻ quá mức cần thiết cho chương trình nhỏ của chúng ta, nhưng chúng ta đang tái cấu trúc theo các bước nhỏ, tăng dần. Sau khi thực hiện thay đổi này, hãy chạy lại chương trình để xác minh việc phân tích đối số vẫn hoạt động. Việc kiểm tra tiến độ thường xuyên là tốt, để giúp xác định nguyên nhân của các vấn đề khi chúng xảy ra.

#### Nhóm các giá trị cấu hình {#grouping-configuration-values}

Chúng ta có thể thực hiện một bước nhỏ khác để cải thiện hàm `parse_config` hơn nữa. Hiện giờ, chúng ta đang trả về một tuple, nhưng sau đó chúng ta lại ngay lập tức tách tuple đó thành các phần riêng lẻ. Đây là dấu hiệu có lẽ chúng ta chưa có abstraction đúng.

Một chỉ báo khác cho thấy còn chỗ để cải thiện là phần `config` của `parse_config`, ngụ ý rằng hai giá trị chúng ta trả về có liên quan và đều là một phần của một giá trị cấu hình. Hiện giờ chúng ta chưa truyền đạt ý nghĩa này trong cấu trúc của dữ liệu ngoài việc nhóm hai giá trị vào một tuple; thay vào đó chúng ta sẽ đặt hai giá trị vào một struct và đặt cho mỗi trường struct một cái tên có ý nghĩa. Làm vậy sẽ giúp những người bảo trì mã này trong tương lai dễ hiểu hơn các giá trị khác nhau liên hệ với nhau thế nào và mục đích của chúng là gì.

Listing 12-6 cho thấy các cải tiến cho hàm `parse_config`.

<Listing number="12-6" file-name="src/main.rs" caption="Tái cấu trúc `parse_config` để trả về một instance của struct `Config`">

```rust,should_panic,noplayground
{{#rustdoc_include ../listings/ch12-an-io-project/listing-12-06/src/main.rs:here}}
```

</Listing>

Chúng ta đã thêm một struct tên `Config` được định nghĩa có các trường tên `query` và `file_path`. Chữ ký của `parse_config` giờ cho biết nó trả về một giá trị `Config`. Trong thân của `parse_config`, nơi trước đây chúng ta trả về các string slice tham chiếu đến các giá trị `String` trong `args`, giờ chúng ta định nghĩa `Config` để chứa các giá trị `String` có ownership. Biến `args` trong `main` là chủ sở hữu của các giá trị đối số và chỉ cho hàm `parse_config` mượn chúng, nghĩa là chúng ta sẽ vi phạm các quy tắc borrowing của Rust nếu `Config` cố nhận ownership của các giá trị trong `args`.

Có nhiều cách chúng ta có thể quản lý dữ liệu `String`; con đường dễ nhất, dù hơi kém hiệu quả, là gọi phương thức `clone` trên các giá trị. Điều này sẽ tạo một bản sao đầy đủ của dữ liệu để instance `Config` sở hữu, tốn nhiều thời gian và bộ nhớ hơn lưu một tham chiếu đến dữ liệu chuỗi. Tuy nhiên, clone dữ liệu cũng làm mã của chúng ta rất đơn giản vì chúng ta không phải quản lý lifetime của các tham chiếu; trong hoàn cảnh này, từ bỏ một chút hiệu năng để có sự đơn giản là một sự đánh đổi đáng giá.

> ### Sự đánh đổi khi dùng `clone`
>
> Có xu hướng ở nhiều Rustacean là tránh dùng `clone` để sửa các vấn đề về ownership vì chi phí lúc chạy của nó. Trong [Chương 13][ch13]<!-- ignore -->, bạn sẽ học cách dùng các phương thức hiệu quả hơn trong loại tình huống này. Nhưng hiện giờ, việc sao chép một vài chuỗi để tiếp tục tiến bộ là ổn vì bạn sẽ chỉ tạo các bản sao này một lần và đường dẫn file cùng chuỗi truy vấn của bạn rất nhỏ. Có một chương trình chạy được hơi kém hiệu quả tốt hơn là cố tối ưu hóa mã quá mức ngay lần đầu. Khi bạn có nhiều kinh nghiệm hơn với Rust, sẽ dễ dàng hơn để bắt đầu với giải pháp hiệu quả nhất, nhưng hiện giờ, hoàn toàn chấp nhận được khi gọi `clone`.

Chúng ta đã cập nhật `main` để nó đặt instance của `Config` do `parse_config` trả về vào một biến tên `config`, và chúng ta đã cập nhật mã trước đây dùng các biến `query` và `file_path` riêng biệt để giờ nó dùng các trường trên struct `Config` thay thế.

Giờ mã của chúng ta truyền đạt rõ ràng hơn rằng `query` và `file_path` có liên quan và mục đích của chúng là cấu hình cách chương trình hoạt động. Bất kỳ mã nào dùng các giá trị này đều biết tìm chúng trong instance `config` ở các trường được đặt tên theo mục đích của chúng.

#### Tạo hàm khởi tạo cho `Config` {#creating-a-constructor-for-config}

Cho đến giờ, chúng ta đã tách logic chịu trách nhiệm phân tích các đối số dòng lệnh khỏi `main` và đặt nó vào hàm `parse_config`. Làm vậy giúp chúng ta thấy rằng các giá trị `query` và `file_path` có liên quan, và mối quan hệ đó nên được truyền đạt trong mã của chúng ta. Sau đó chúng ta thêm một struct `Config` để đặt tên cho mục đích liên quan của `query` và `file_path` và để có thể trả về tên của các giá trị dưới dạng tên trường struct từ hàm `parse_config`.

Vậy, giờ mục đích của hàm `parse_config` là tạo một instance `Config`, chúng ta có thể đổi `parse_config` từ một hàm thông thường thành một hàm tên `new` gắn với struct `Config`. Thực hiện thay đổi này sẽ làm mã theo thông lệ hơn. Chúng ta có thể tạo instance của các kiểu trong thư viện chuẩn, chẳng hạn `String`, bằng cách gọi `String::new`. Tương tự, bằng cách đổi `parse_config` thành một hàm `new` gắn với `Config`, chúng ta sẽ có thể tạo instance của `Config` bằng cách gọi `Config::new`. Listing 12-7 cho thấy các thay đổi chúng ta cần thực hiện.

<Listing number="12-7" file-name="src/main.rs" caption="Đổi `parse_config` thành `Config::new`">

```rust,should_panic,noplayground
{{#rustdoc_include ../listings/ch12-an-io-project/listing-12-07/src/main.rs:here}}
```

</Listing>

Chúng ta đã cập nhật `main` nơi chúng ta gọi `parse_config` để thay vào đó gọi `Config::new`. Chúng ta đã đổi tên `parse_config` thành `new` và chuyển nó vào trong một khối `impl`, gắn hàm `new` với `Config`. Hãy thử biên dịch lại mã này để đảm bảo nó hoạt động.

### Sửa việc xử lý lỗi {#fixing-the-error-handling}

Giờ chúng ta sẽ làm việc sửa xử lý lỗi. Hãy nhớ rằng cố truy cập các giá trị trong vector `args` ở chỉ số 1 hoặc chỉ số 2 sẽ khiến chương trình panic nếu vector chứa ít hơn ba mục. Hãy thử chạy chương trình mà không có đối số nào; nó sẽ trông như sau:

```console
{{#include ../listings/ch12-an-io-project/listing-12-07/output.txt}}
```

Dòng `index out of bounds: the len is 1 but the index is 1` là một thông báo lỗi dành cho lập trình viên. Nó sẽ không giúp người dùng cuối hiểu họ nên làm gì thay thế. Hãy sửa điều đó ngay bây giờ.

#### Cải thiện thông báo lỗi {#improving-the-error-message}

Trong Listing 12-8, chúng ta thêm một bước kiểm tra trong hàm `new` sẽ xác minh rằng slice đủ dài trước khi truy cập chỉ số 1 và chỉ số 2. Nếu slice không đủ dài, chương trình panic và hiển thị thông báo lỗi tốt hơn.

<Listing number="12-8" file-name="src/main.rs" caption="Thêm một bước kiểm tra số lượng đối số">

```rust,ignore
{{#rustdoc_include ../listings/ch12-an-io-project/listing-12-08/src/main.rs:here}}
```

</Listing>

Mã này tương tự [hàm `Guess::new` mà chúng ta đã viết trong Listing 9-13][ch9-custom-types]<!-- ignore -->, nơi chúng ta gọi `panic!` khi đối số `value` nằm ngoài phạm vi các giá trị hợp lệ. Thay vì kiểm tra một phạm vi giá trị ở đây, chúng ta kiểm tra rằng độ dài của `args` ít nhất là `3` và phần còn lại của hàm có thể hoạt động theo giả định rằng điều kiện này đã được thỏa mãn. Nếu `args` có ít hơn ba mục, điều kiện này sẽ là `true`, và chúng ta gọi macro `panic!` để kết thúc chương trình ngay lập tức.

Với vài dòng mã bổ sung này trong `new`, hãy chạy lại chương trình mà không có đối số để xem lỗi giờ trông thế nào:

```console
{{#include ../listings/ch12-an-io-project/listing-12-08/output.txt}}
```

Kết quả này tốt hơn: chúng ta giờ có một thông báo lỗi hợp lý. Tuy nhiên, chúng ta cũng có thông tin thừa mà chúng ta không muốn đưa cho người dùng. Có lẽ kỹ thuật chúng ta đã dùng trong Listing 9-13 không phải là kỹ thuật tốt nhất để dùng ở đây: một lời gọi `panic!` phù hợp với một vấn đề lập trình hơn là một vấn đề sử dụng, [như đã thảo luận ở Chương 9][ch9-error-guidelines]<!-- ignore -->. Thay vào đó, chúng ta sẽ dùng kỹ thuật khác mà bạn đã học ở Chương 9—[trả về một `Result`][ch9-result]<!-- ignore --> cho biết thành công hoặc lỗi.

<!-- Old headings. Do not remove or links may break. -->

<a id="returning-a-result-from-new-instead-of-calling-panic"></a>

#### Trả về `Result` thay vì gọi `panic!` {#returning-a-result-instead-of-calling-panic}

Thay vào đó, chúng ta có thể trả về một giá trị `Result` sẽ chứa một instance `Config` trong trường hợp thành công và sẽ mô tả vấn đề trong trường hợp lỗi. Chúng ta cũng sẽ đổi tên hàm từ `new` thành `build` vì nhiều lập trình viên mong đợi các hàm `new` không bao giờ thất bại. Khi `Config::build` giao tiếp với `main`, chúng ta có thể dùng kiểu `Result` để báo hiệu có vấn đề. Sau đó, chúng ta có thể đổi `main` để chuyển một variant `Err` thành một lỗi thực tế hơn cho người dùng của chúng ta mà không có phần văn bản xung quanh về `thread 'main'` và `RUST_BACKTRACE` mà một lời gọi `panic!` gây ra.

Listing 12-9 cho thấy các thay đổi chúng ta cần thực hiện với giá trị trả về của hàm mà giờ chúng ta gọi là `Config::build` và thân hàm cần thiết để trả về một `Result`. Lưu ý rằng mã này sẽ không biên dịch được cho đến khi chúng ta cũng cập nhật `main`, điều chúng ta sẽ làm trong listing tiếp theo.

<Listing number="12-9" file-name="src/main.rs" caption="Trả về một `Result` từ `Config::build`">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch12-an-io-project/listing-12-09/src/main.rs:here}}
```

</Listing>

Hàm `build` của chúng ta trả về một `Result` với một instance `Config` trong trường hợp thành công và một string literal trong trường hợp lỗi. Các giá trị lỗi của chúng ta sẽ luôn là các string literal có lifetime `'static`.

Chúng ta đã thực hiện hai thay đổi trong thân hàm: thay vì gọi `panic!` khi người dùng không truyền đủ đối số, giờ chúng ta trả về một giá trị `Err`, và chúng ta đã bọc giá trị trả về `Config` trong một `Ok`. Những thay đổi này làm cho hàm phù hợp với chữ ký kiểu mới của nó.

Trả về một giá trị `Err` từ `Config::build` cho phép hàm `main` xử lý giá trị `Result` được trả về từ hàm `build` và thoát tiến trình gọn gàng hơn trong trường hợp lỗi.

<!-- Old headings. Do not remove or links may break. -->

<a id="calling-confignew-and-handling-errors"></a>

#### Gọi `Config::build` và xử lý lỗi {#calling-configbuild-and-handling-errors}

Để xử lý trường hợp lỗi và in một thông báo thân thiện với người dùng, chúng ta cần cập nhật `main` để xử lý `Result` được trả về bởi `Config::build`, như trong Listing 12-10. Chúng ta cũng sẽ lấy trách nhiệm thoát công cụ dòng lệnh với một mã lỗi khác không khỏi `panic!` và thay vào đó tự cài đặt nó. Trạng thái thoát khác không là một quy ước để báo hiệu cho tiến trình đã gọi chương trình của chúng ta rằng chương trình đã thoát với trạng thái lỗi.

<Listing number="12-10" file-name="src/main.rs" caption="Thoát với mã lỗi nếu việc build một `Config` thất bại">

```rust,ignore
{{#rustdoc_include ../listings/ch12-an-io-project/listing-12-10/src/main.rs:here}}
```

</Listing>

Trong listing này, chúng ta đã dùng một phương thức chưa đề cập chi tiết: `unwrap_or_else`, được thư viện chuẩn định nghĩa trên `Result<T, E>`. Dùng `unwrap_or_else` cho phép chúng ta định nghĩa một số xử lý lỗi tùy chỉnh, không phải `panic!`. Nếu `Result` là giá trị `Ok`, hành vi của phương thức này tương tự `unwrap`: nó trả về giá trị bên trong mà `Ok` đang bọc. Tuy nhiên, nếu giá trị là giá trị `Err`, phương thức này gọi mã trong closure, là một hàm ẩn danh mà chúng ta định nghĩa và truyền làm đối số cho `unwrap_or_else`. Chúng ta sẽ đề cập closure chi tiết hơn ở [Chương 13][ch13]<!-- ignore -->. Hiện giờ, bạn chỉ cần biết rằng `unwrap_or_else` sẽ truyền giá trị bên trong của `Err`, trong trường hợp này là chuỗi tĩnh `"not enough arguments"` mà chúng ta đã thêm trong Listing 12-9, cho closure của chúng ta trong đối số `err` xuất hiện giữa các dấu gạch đứng. Mã trong closure sau đó có thể dùng giá trị `err` khi nó chạy.

Chúng ta đã thêm một dòng `use` mới để đưa `process` từ thư viện chuẩn vào phạm vi. Mã trong closure sẽ được chạy trong trường hợp lỗi chỉ có hai dòng: chúng ta in giá trị `err` rồi gọi `process::exit`. Hàm `process::exit` sẽ dừng chương trình ngay lập tức và trả về số được truyền làm mã trạng thái thoát. Điều này tương tự việc xử lý dựa trên `panic!` mà chúng ta đã dùng trong Listing 12-8, nhưng chúng ta không còn nhận tất cả đầu ra thừa nữa. Hãy thử:

```console
{{#include ../listings/ch12-an-io-project/listing-12-10/output.txt}}
```

Tuyệt! Kết quả này thân thiện hơn nhiều với người dùng của chúng ta.

<!-- Old headings. Do not remove or links may break. -->

<a id="extracting-logic-from-the-main-function"></a>

### Tách logic khỏi `main` {#extracting-logic-from-main}

Giờ chúng ta đã hoàn thành việc tái cấu trúc phần phân tích cấu hình, hãy chuyển sang logic của chương trình. Như chúng ta đã nói trong [“Tách các mối quan tâm trong dự án Binary”](#separation-of-concerns-for-binary-projects)<!-- ignore -->, chúng ta sẽ tách một hàm tên `run` sẽ chứa tất cả logic hiện có trong hàm `main` không liên quan đến việc thiết lập cấu hình hoặc xử lý lỗi. Khi xong, hàm `main` sẽ ngắn gọn và dễ xác minh bằng cách kiểm tra, và chúng ta sẽ có thể viết kiểm thử cho tất cả logic còn lại.

Listing 12-11 cho thấy cải tiến nhỏ, tăng dần của việc tách một hàm `run`.

<Listing number="12-11" file-name="src/main.rs" caption="Tách một hàm `run` chứa phần còn lại của logic chương trình">

```rust,ignore
{{#rustdoc_include ../listings/ch12-an-io-project/listing-12-11/src/main.rs:here}}
```

</Listing>

Hàm `run` giờ chứa tất cả logic còn lại từ `main`, bắt đầu từ việc đọc file. Hàm `run` nhận instance `Config` làm đối số.

<!-- Old headings. Do not remove or links may break. -->

<a id="returning-errors-from-the-run-function"></a>

#### Trả về lỗi từ `run` {#returning-errors-from-run}

Với logic chương trình còn lại được tách vào hàm `run`, chúng ta có thể cải thiện việc xử lý lỗi, như chúng ta đã làm với `Config::build` trong Listing 12-9. Thay vì cho phép chương trình panic bằng cách gọi `expect`, hàm `run` sẽ trả về một `Result<T, E>` khi có gì đó sai. Điều này sẽ cho phép chúng ta củng cố thêm logic xung quanh việc xử lý lỗi vào `main` theo cách thân thiện với người dùng. Listing 12-12 cho thấy các thay đổi chúng ta cần thực hiện với chữ ký và thân của `run`.

<Listing number="12-12" file-name="src/main.rs" caption="Đổi hàm `run` để trả về `Result`">

```rust,ignore
{{#rustdoc_include ../listings/ch12-an-io-project/listing-12-12/src/main.rs:here}}
```

</Listing>

Chúng ta đã thực hiện ba thay đổi đáng kể ở đây. Thứ nhất, chúng ta đổi kiểu trả về của hàm `run` thành `Result<(), Box<dyn Error>>`. Hàm này trước đây trả về kiểu unit, `()`, và chúng ta giữ nó làm giá trị trả về trong trường hợp `Ok`.

Với kiểu lỗi, chúng ta dùng trait object `Box<dyn Error>` (và chúng ta đã đưa `std::error::Error` vào phạm vi bằng câu lệnh `use` ở đầu). Chúng ta sẽ đề cập trait object ở [Chương 18][ch18]<!-- ignore -->. Hiện giờ, chỉ cần biết rằng `Box<dyn Error>` nghĩa là hàm sẽ trả về một kiểu cài đặt trait `Error`, nhưng chúng ta không phải chỉ định kiểu cụ thể nào mà giá trị trả về sẽ là. Điều này cho chúng ta sự linh hoạt để trả về các giá trị lỗi có thể thuộc các kiểu khác nhau trong các trường hợp lỗi khác nhau. Từ khóa `dyn` là viết tắt của _dynamic_ (động).

Thứ hai, chúng ta đã loại bỏ lời gọi `expect` để dùng toán tử `?`, như chúng ta đã nói ở [Chương 9][ch9-question-mark]<!-- ignore -->. Thay vì `panic!` khi có lỗi, `?` sẽ trả giá trị lỗi từ hàm hiện tại cho bên gọi xử lý.

Thứ ba, hàm `run` giờ trả về một giá trị `Ok` trong trường hợp thành công. Chúng ta đã khai báo kiểu thành công của hàm `run` là `()` trong chữ ký, nghĩa là chúng ta cần bọc giá trị kiểu unit trong giá trị `Ok`. Cú pháp `Ok(())` này lúc đầu có thể trông hơi lạ. Nhưng dùng `()` như thế này là cách theo thông lệ để cho biết chúng ta đang gọi `run` chỉ vì tác dụng phụ của nó; nó không trả về giá trị chúng ta cần.

Khi chạy mã này, nó sẽ biên dịch được nhưng sẽ hiển thị một cảnh báo:

```console
{{#include ../listings/ch12-an-io-project/listing-12-12/output.txt}}
```

Rust cho chúng ta biết mã của chúng ta đã bỏ qua giá trị `Result` và giá trị `Result` có thể cho biết một lỗi đã xảy ra. Nhưng chúng ta không kiểm tra xem có lỗi hay không, và trình biên dịch nhắc chúng ta rằng có lẽ chúng ta định có mã xử lý lỗi ở đây! Hãy sửa vấn đề đó ngay bây giờ.

#### Xử lý lỗi do `run` trả về trong `main` {#handling-errors-returned-from-run-in-main}

Chúng ta sẽ kiểm tra lỗi và xử lý chúng bằng một kỹ thuật tương tự kỹ thuật chúng ta đã dùng với `Config::build` trong Listing 12-10, nhưng có một chút khác biệt:

<span class="filename">Tên file: src/main.rs</span>

```rust,ignore
{{#rustdoc_include ../listings/ch12-an-io-project/no-listing-01-handling-errors-in-main/src/main.rs:here}}
```

Chúng ta dùng `if let` thay vì `unwrap_or_else` để kiểm tra xem `run` có trả về một giá trị `Err` hay không và gọi `process::exit(1)` nếu có. Hàm `run` không trả về một giá trị mà chúng ta muốn `unwrap` theo cùng cách như `Config::build` trả về instance `Config`. Vì `run` trả về `()` trong trường hợp thành công, chúng ta chỉ quan tâm đến việc phát hiện lỗi, nên chúng ta không cần `unwrap_or_else` để trả về giá trị đã unwrap, vốn chỉ là `()`.

Thân của `if let` và các hàm `unwrap_or_else` giống nhau trong cả hai trường hợp: chúng ta in lỗi và thoát.

### Tách mã thành một Library Crate {#splitting-code-into-a-library-crate}

Dự án `minigrep` của chúng ta đang trông ổn cho đến giờ! Giờ chúng ta sẽ tách file _src/main.rs_ và đặt một số mã vào file _src/lib.rs_. Nhờ vậy, chúng ta có thể kiểm thử mã và có một file _src/main.rs_ với ít trách nhiệm hơn.

Hãy định nghĩa mã chịu trách nhiệm tìm kiếm văn bản trong _src/lib.rs_ thay vì trong _src/main.rs_, điều này sẽ cho phép chúng ta (hoặc bất kỳ ai khác dùng thư viện `minigrep` của chúng ta) gọi hàm tìm kiếm từ nhiều ngữ cảnh hơn là file nhị phân `minigrep` của chúng ta.

Trước tiên, hãy định nghĩa chữ ký hàm `search` trong _src/lib.rs_ như trong Listing 12-13, với phần thân gọi macro `unimplemented!`. Chúng ta sẽ giải thích chữ ký chi tiết hơn khi điền phần cài đặt.

<Listing number="12-13" file-name="src/lib.rs" caption="Định nghĩa hàm `search` trong *src/lib.rs*">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch12-an-io-project/listing-12-13/src/lib.rs}}
```

</Listing>

Chúng ta đã dùng từ khóa `pub` trên định nghĩa hàm để chỉ định `search` là một phần của API công khai của library crate của chúng ta. Giờ chúng ta có một library crate mà chúng ta có thể dùng từ binary crate của chúng ta và có thể kiểm thử!

Giờ chúng ta cần đưa mã được định nghĩa trong _src/lib.rs_ vào phạm vi của binary crate trong _src/main.rs_ và gọi nó, như trong Listing 12-14.

<Listing number="12-14" file-name="src/main.rs" caption="Dùng hàm `search` của library crate `minigrep` trong *src/main.rs*">

```rust,ignore
{{#rustdoc_include ../listings/ch12-an-io-project/listing-12-14/src/main.rs:here}}
```

</Listing>

Chúng ta thêm một dòng `use minigrep::search` để đưa hàm `search` từ library crate vào phạm vi của binary crate. Sau đó, trong hàm `run`, thay vì in ra nội dung của file, chúng ta gọi hàm `search` và truyền giá trị `config.query` và `contents` làm đối số. Sau đó, `run` sẽ dùng vòng lặp `for` để in từng dòng được `search` trả về khớp với truy vấn. Đây cũng là thời điểm tốt để loại bỏ các lời gọi `println!` trong hàm `main` hiển thị truy vấn và đường dẫn file để chương trình của chúng ta chỉ in kết quả tìm kiếm (nếu không có lỗi xảy ra).

Lưu ý rằng hàm search sẽ thu thập tất cả kết quả vào một vector mà nó trả về trước khi bất kỳ việc in nào xảy ra. Cài đặt này có thể chậm hiển thị kết quả khi tìm kiếm các file lớn, vì kết quả không được in khi chúng được tìm thấy; chúng ta sẽ thảo luận một cách khả dĩ để sửa điều này bằng iterator ở Chương 13.

Phù! Đó là rất nhiều công việc, nhưng chúng ta đã chuẩn bị tốt cho thành công trong tương lai. Giờ việc xử lý lỗi dễ dàng hơn nhiều, và chúng ta đã làm cho mã module hóa hơn. Hầu hết mọi công việc của chúng ta từ đây sẽ được thực hiện trong _src/lib.rs_.

Hãy tận dụng tính module hóa mới có này bằng cách làm một việc vốn khó với mã cũ nhưng dễ với mã mới: chúng ta sẽ viết một số kiểm thử!

[ch13]: ch13-00-functional-features.html
[ch9-custom-types]: ch09-03-to-panic-or-not-to-panic.html#creating-custom-types-for-validation
[ch9-error-guidelines]: ch09-03-to-panic-or-not-to-panic.html#guidelines-for-error-handling
[ch9-result]: ch09-02-recoverable-errors-with-result.html
[ch18]: ch18-00-oop.html
[ch9-question-mark]: ch09-02-recoverable-errors-with-result.html#a-shortcut-for-propagating-errors-the--operator
