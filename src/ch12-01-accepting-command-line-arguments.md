## Nhận đối số dòng lệnh {#accepting-command-line-arguments}

Hãy tạo một dự án mới bằng `cargo new`, như mọi khi. Chúng ta sẽ gọi dự án là `minigrep` để phân biệt nó với công cụ `grep` mà bạn có thể đã có sẵn trên hệ thống:

```console
$ cargo new minigrep
     Created binary (application) `minigrep` project
$ cd minigrep
```

Tác vụ đầu tiên là làm cho `minigrep` nhận hai đối số dòng lệnh của nó: đường dẫn file và một chuỗi để tìm kiếm. Tức là, chúng ta muốn có thể chạy chương trình của mình bằng `cargo run`, hai dấu gạch ngang để cho biết các đối số theo sau dành cho chương trình của chúng ta chứ không phải cho `cargo`, một chuỗi để tìm kiếm, và một đường dẫn đến file để tìm trong đó, như sau:

```console
$ cargo run -- searchstring example-filename.txt
```

Hiện giờ, chương trình do `cargo new` sinh ra không thể xử lý các đối số chúng ta đưa cho nó. Một số thư viện có sẵn trên [crates.io](https://crates.io/) có thể giúp viết chương trình nhận đối số dòng lệnh, nhưng vì bạn mới học khái niệm này, hãy tự cài đặt khả năng này.

### Đọc giá trị đối số {#reading-the-argument-values}

Để cho phép `minigrep` đọc giá trị của các đối số dòng lệnh chúng ta truyền cho nó, chúng ta sẽ cần hàm `std::env::args` do thư viện chuẩn của Rust cung cấp. Hàm này trả về một iterator của các đối số dòng lệnh được truyền cho `minigrep`. Chúng ta sẽ đề cập iterator đầy đủ ở [Chương 13][ch13]<!-- ignore -->. Hiện giờ, bạn chỉ cần biết hai chi tiết về iterator: iterator tạo ra một chuỗi các giá trị, và chúng ta có thể gọi phương thức `collect` trên một iterator để biến nó thành một collection, chẳng hạn một vector, chứa tất cả các phần tử mà iterator tạo ra.

Mã trong Listing 12-1 cho phép chương trình `minigrep` của bạn đọc mọi đối số dòng lệnh được truyền cho nó rồi thu thập các giá trị vào một vector.

<Listing number="12-1" file-name="src/main.rs" caption="Thu thập các đối số dòng lệnh vào một vector và in chúng ra">

```rust
{{#rustdoc_include ../listings/ch12-an-io-project/listing-12-01/src/main.rs}}
```

</Listing>

Đầu tiên, chúng ta đưa module `std::env` vào phạm vi bằng câu lệnh `use` để có thể dùng hàm `args` của nó. Lưu ý rằng hàm `std::env::args` được lồng trong hai cấp module. Như chúng ta đã thảo luận ở [Chương 7][ch7-idiomatic-use]<!-- ignore -->, trong các trường hợp hàm mong muốn được lồng trong nhiều hơn một module, chúng ta đã chọn đưa module cha vào phạm vi thay vì hàm. Bằng cách đó, chúng ta có thể dễ dàng dùng các hàm khác từ `std::env`. Nó cũng ít mơ hồ hơn so với việc thêm `use std::env::args` rồi gọi hàm chỉ bằng `args`, vì `args` có thể dễ bị nhầm với một hàm được định nghĩa trong module hiện tại.

> ### Hàm `args` và Unicode không hợp lệ
>
> Lưu ý rằng `std::env::args` sẽ panic nếu bất kỳ đối số nào chứa Unicode không hợp lệ. Nếu chương trình của bạn cần chấp nhận các đối số chứa Unicode không hợp lệ, hãy dùng `std::env::args_os` thay thế. Hàm đó trả về một iterator tạo ra các giá trị `OsString` thay vì các giá trị `String`. Chúng ta đã chọn dùng `std::env::args` ở đây cho đơn giản vì các giá trị `OsString` khác nhau tùy nền tảng và phức tạp hơn để làm việc so với các giá trị `String`.

Ở dòng đầu tiên của `main`, chúng ta gọi `env::args`, và chúng ta dùng ngay `collect` để biến iterator thành một vector chứa tất cả các giá trị mà iterator tạo ra. Chúng ta có thể dùng hàm `collect` để tạo nhiều loại collection, nên chúng ta chú thích tường minh kiểu của `args` để chỉ định rằng chúng ta muốn một vector các chuỗi. Dù bạn rất hiếm khi cần chú thích kiểu trong Rust, `collect` là một hàm bạn thường cần chú thích vì Rust không thể suy ra loại collection bạn muốn.

Cuối cùng, chúng ta in vector bằng macro debug. Hãy thử chạy mã trước tiên không có đối số rồi với hai đối số:

```console
{{#include ../listings/ch12-an-io-project/listing-12-01/output.txt}}
```

```console
{{#include ../listings/ch12-an-io-project/output-only-01-with-args/output.txt}}
```

Lưu ý rằng giá trị đầu tiên trong vector là `"target/debug/minigrep"`, là tên của file nhị phân của chúng ta. Điều này khớp với hành vi của danh sách đối số trong C, cho phép các chương trình dùng tên mà chúng được gọi trong quá trình thực thi. Thường tiện khi có quyền truy cập tên chương trình trong trường hợp bạn muốn in nó trong các thông báo hoặc thay đổi hành vi của chương trình dựa trên bí danh dòng lệnh nào được dùng để gọi chương trình. Nhưng với mục đích của chương này, chúng ta sẽ bỏ qua nó và chỉ lưu hai đối số chúng ta cần.

### Lưu giá trị đối số vào biến {#saving-the-argument-values-in-variables}

Chương trình hiện có thể truy cập các giá trị được chỉ định làm đối số dòng lệnh. Giờ chúng ta cần lưu giá trị của hai đối số vào các biến để chúng ta có thể dùng các giá trị đó trong phần còn lại của chương trình. Chúng ta làm điều đó trong Listing 12-2.

<Listing number="12-2" file-name="src/main.rs" caption="Tạo các biến để chứa đối số truy vấn và đối số đường dẫn file">

```rust,should_panic,noplayground
{{#rustdoc_include ../listings/ch12-an-io-project/listing-12-02/src/main.rs}}
```

</Listing>

Như chúng ta đã thấy khi in vector, tên chương trình chiếm giá trị đầu tiên trong vector tại `args[0]`, nên chúng ta bắt đầu các đối số từ chỉ số 1. Đối số đầu tiên mà `minigrep` nhận là chuỗi chúng ta đang tìm kiếm, nên chúng ta đặt một tham chiếu đến đối số đầu tiên vào biến `query`. Đối số thứ hai sẽ là đường dẫn file, nên chúng ta đặt một tham chiếu đến đối số thứ hai vào biến `file_path`.

Chúng ta tạm thời in giá trị của các biến này để chứng minh mã đang hoạt động như chúng ta định. Hãy chạy lại chương trình này với các đối số `test` và `sample.txt`:

```console
{{#include ../listings/ch12-an-io-project/listing-12-02/output.txt}}
```

Tuyệt, chương trình đang hoạt động! Giá trị của các đối số chúng ta cần đang được lưu vào đúng biến. Sau này chúng ta sẽ thêm một số xử lý lỗi để đối phó với một số tình huống sai sót tiềm ẩn, chẳng hạn khi người dùng không cung cấp đối số nào; hiện giờ, chúng ta sẽ bỏ qua tình huống đó và làm việc thêm khả năng đọc file thay thế.

[ch13]: ch13-00-functional-features.html
[ch7-idiomatic-use]: ch07-04-bringing-paths-into-scope-with-the-use-keyword.html#creating-idiomatic-use-paths
