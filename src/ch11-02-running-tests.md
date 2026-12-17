## Điều khiển cách chạy kiểm thử {#controlling-how-tests-are-run}

Giống như `cargo run` biên dịch mã của bạn rồi chạy file nhị phân kết quả, `cargo test` biên dịch mã của bạn ở chế độ kiểm thử và chạy file nhị phân kiểm thử kết quả. Hành vi mặc định của file nhị phân do `cargo test` tạo ra là chạy tất cả các kiểm thử song song và thu giữ đầu ra được tạo trong quá trình chạy kiểm thử, ngăn đầu ra được hiển thị và giúp dễ đọc đầu ra liên quan đến kết quả kiểm thử hơn. Tuy nhiên, bạn có thể chỉ định các tùy chọn dòng lệnh để thay đổi hành vi mặc định này.

Một số tùy chọn dòng lệnh dành cho `cargo test`, và một số dành cho file nhị phân kiểm thử kết quả. Để phân tách hai loại đối số này, bạn liệt kê các đối số dành cho `cargo test` theo sau là dấu phân cách `--` rồi đến các đối số dành cho file nhị phân kiểm thử. Chạy `cargo test --help` hiển thị các tùy chọn bạn có thể dùng với `cargo test`, và chạy `cargo test -- --help` hiển thị các tùy chọn bạn có thể dùng sau dấu phân cách. Các tùy chọn này cũng được ghi lại trong [mục “Tests” của _The `rustc` Book_][tests].

[tests]: https://doc.rust-lang.org/rustc/tests/index.html

### Chạy kiểm thử song song hoặc tuần tự {#running-tests-in-parallel-or-consecutively}

Khi bạn chạy nhiều kiểm thử, theo mặc định chúng chạy song song bằng thread, nghĩa là chúng chạy xong nhanh hơn và bạn nhận được phản hồi sớm hơn. Vì các kiểm thử đang chạy cùng lúc, bạn phải đảm bảo các kiểm thử của mình không phụ thuộc vào nhau hoặc vào bất kỳ trạng thái chia sẻ nào, bao gồm môi trường chia sẻ, chẳng hạn thư mục làm việc hiện tại hoặc biến môi trường.

Ví dụ, giả sử mỗi kiểm thử của bạn chạy một số mã tạo một file trên đĩa tên _test-output.txt_ và ghi một số dữ liệu vào file đó. Sau đó, mỗi kiểm thử đọc dữ liệu trong file đó và khẳng định rằng file chứa một giá trị cụ thể, khác nhau ở mỗi kiểm thử. Vì các kiểm thử chạy cùng lúc, một kiểm thử có thể ghi đè file trong khoảng thời gian giữa lúc một kiểm thử khác đang ghi và đọc file. Kiểm thử thứ hai khi đó sẽ thất bại, không phải vì mã sai mà vì các kiểm thử đã can thiệp lẫn nhau khi chạy song song. Một giải pháp là đảm bảo mỗi kiểm thử ghi vào một file khác nhau; giải pháp khác là chạy các kiểm thử từng cái một.

Nếu bạn không muốn chạy các kiểm thử song song hoặc nếu bạn muốn kiểm soát chi tiết hơn số lượng thread được dùng, bạn có thể gửi cờ `--test-threads` và số lượng thread bạn muốn dùng cho file nhị phân kiểm thử. Hãy xem ví dụ sau:

```console
$ cargo test -- --test-threads=1
```

Chúng ta đặt số thread kiểm thử là `1`, bảo chương trình không dùng bất kỳ sự song song nào. Chạy các kiểm thử bằng một thread sẽ mất nhiều thời gian hơn chạy chúng song song, nhưng các kiểm thử sẽ không can thiệp lẫn nhau nếu chúng chia sẻ trạng thái.

### Hiển thị đầu ra của hàm {#showing-function-output}

Theo mặc định, nếu một kiểm thử đạt, thư viện kiểm thử của Rust thu giữ bất cứ thứ gì được in ra standard output. Ví dụ, nếu chúng ta gọi `println!` trong một kiểm thử và kiểm thử đạt, chúng ta sẽ không thấy đầu ra của `println!` trong terminal; chúng ta sẽ chỉ thấy dòng cho biết kiểm thử đạt. Nếu một kiểm thử thất bại, chúng ta sẽ thấy bất cứ thứ gì đã được in ra standard output cùng với phần còn lại của thông báo thất bại.

Ví dụ, Listing 11-10 có một hàm ngớ ngẩn in giá trị của tham số và trả về 10, cũng như một kiểm thử đạt và một kiểm thử thất bại.

<Listing number="11-10" file-name="src/lib.rs" caption="Kiểm thử cho một hàm gọi `println!`">

```rust,panics,noplayground
{{#rustdoc_include ../listings/ch11-writing-automated-tests/listing-11-10/src/lib.rs}}
```

</Listing>

Khi chạy các kiểm thử này bằng `cargo test`, chúng ta sẽ thấy kết quả sau:

```console
{{#include ../listings/ch11-writing-automated-tests/listing-11-10/output.txt}}
```

Lưu ý rằng không nơi nào trong kết quả này chúng ta thấy `I got the value 4`, được in khi kiểm thử đạt chạy. Đầu ra đó đã bị thu giữ. Đầu ra từ kiểm thử thất bại, `I got the value 8`, xuất hiện trong phần tóm tắt kết quả kiểm thử, phần này cũng cho thấy nguyên nhân kiểm thử thất bại.

Nếu chúng ta muốn thấy các giá trị được in cho cả các kiểm thử đạt, chúng ta có thể bảo Rust cũng hiển thị đầu ra của các kiểm thử thành công bằng `--show-output`:

```console
$ cargo test -- --show-output
```

Khi chạy lại các kiểm thử trong Listing 11-10 với cờ `--show-output`, chúng ta thấy kết quả sau:

```console
{{#include ../listings/ch11-writing-automated-tests/output-only-01-show-output/output.txt}}
```

### Chạy một tập con kiểm thử theo tên {#running-a-subset-of-tests-by-name}

Chạy toàn bộ bộ kiểm thử đôi khi có thể mất nhiều thời gian. Nếu bạn đang làm việc với mã ở một khu vực cụ thể, bạn có thể muốn chỉ chạy các kiểm thử liên quan đến mã đó. Bạn có thể chọn kiểm thử nào để chạy bằng cách truyền cho `cargo test` tên hoặc các tên của kiểm thử bạn muốn chạy làm đối số.

Để minh họa cách chạy một tập con kiểm thử, trước tiên chúng ta sẽ tạo ba kiểm thử cho hàm `add_two` của chúng ta, như trong Listing 11-11, và chọn cái nào để chạy.

<Listing number="11-11" file-name="src/lib.rs" caption="Ba kiểm thử với ba tên khác nhau">

```rust,noplayground
{{#rustdoc_include ../listings/ch11-writing-automated-tests/listing-11-11/src/lib.rs}}
```

</Listing>

Nếu chúng ta chạy các kiểm thử mà không truyền bất kỳ đối số nào, như chúng ta đã thấy trước đó, tất cả các kiểm thử sẽ chạy song song:

```console
{{#include ../listings/ch11-writing-automated-tests/listing-11-11/output.txt}}
```

#### Chạy từng kiểm thử đơn {#running-single-tests}

Chúng ta có thể truyền tên của bất kỳ hàm kiểm thử nào cho `cargo test` để chỉ chạy kiểm thử đó:

```console
{{#include ../listings/ch11-writing-automated-tests/output-only-02-single-test/output.txt}}
```

Chỉ kiểm thử có tên `one_hundred` chạy; hai kiểm thử còn lại không khớp tên đó. Kết quả kiểm thử cho chúng ta biết chúng ta có thêm các kiểm thử không chạy bằng cách hiển thị `2 filtered out` ở cuối.

Chúng ta không thể chỉ định tên của nhiều kiểm thử theo cách này; chỉ giá trị đầu tiên được đưa cho `cargo test` sẽ được dùng. Nhưng có một cách để chạy nhiều kiểm thử.

#### Lọc để chạy nhiều kiểm thử {#filtering-to-run-multiple-tests}

Chúng ta có thể chỉ định một phần của tên kiểm thử, và bất kỳ kiểm thử nào có tên khớp giá trị đó sẽ được chạy. Ví dụ, vì tên của hai kiểm thử của chúng ta chứa `add`, chúng ta có thể chạy hai kiểm thử đó bằng cách chạy `cargo test add`:

```console
{{#include ../listings/ch11-writing-automated-tests/output-only-03-multiple-tests/output.txt}}
```

Lệnh này đã chạy tất cả các kiểm thử có `add` trong tên và lọc ra kiểm thử tên `one_hundred`. Cũng lưu ý rằng module nơi một kiểm thử xuất hiện trở thành một phần của tên kiểm thử, nên chúng ta có thể chạy tất cả các kiểm thử trong một module bằng cách lọc theo tên module.

<!-- Old headings. Do not remove or links may break. -->

<a id="ignoring-some-tests-unless-specifically-requested"></a>

### Bỏ qua kiểm thử trừ khi được yêu cầu cụ thể {#ignoring-tests-unless-specifically-requested}

Đôi khi một vài kiểm thử cụ thể có thể rất tốn thời gian để thực thi, nên bạn có thể muốn loại trừ chúng trong hầu hết các lần chạy `cargo test`. Thay vì liệt kê làm đối số tất cả các kiểm thử bạn muốn chạy, bạn có thể chú thích các kiểm thử tốn thời gian bằng thuộc tính `ignore` để loại trừ chúng, như trình bày ở đây:

<span class="filename">Tên file: src/lib.rs</span>

```rust,noplayground
{{#rustdoc_include ../listings/ch11-writing-automated-tests/no-listing-11-ignore-a-test/src/lib.rs:here}}
```

Sau `#[test]`, chúng ta thêm dòng `#[ignore]` vào kiểm thử chúng ta muốn loại trừ. Giờ khi chạy các kiểm thử, `it_works` chạy, nhưng `expensive_test` thì không:

```console
{{#include ../listings/ch11-writing-automated-tests/no-listing-11-ignore-a-test/output.txt}}
```

Hàm `expensive_test` được liệt kê là `ignored`. Nếu chúng ta muốn chỉ chạy các kiểm thử bị bỏ qua, chúng ta có thể dùng `cargo test -- --ignored`:

```console
{{#include ../listings/ch11-writing-automated-tests/output-only-04-running-ignored/output.txt}}
```

Bằng cách kiểm soát những kiểm thử nào chạy, bạn có thể đảm bảo kết quả `cargo test` của bạn được trả về nhanh chóng. Khi bạn ở thời điểm hợp lý để kiểm tra kết quả của các kiểm thử `ignored` và có thời gian chờ kết quả, bạn có thể chạy `cargo test -- --ignored` thay thế. Nếu bạn muốn chạy tất cả các kiểm thử dù chúng có bị bỏ qua hay không, bạn có thể chạy `cargo test -- --include-ignored`.
