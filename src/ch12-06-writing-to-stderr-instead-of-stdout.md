<!-- Old headings. Do not remove or links may break. -->

<a id="writing-error-messages-to-standard-error-instead-of-standard-output"></a>

## Chuyển hướng lỗi sang Standard Error {#redirecting-errors-to-standard-error}

Hiện giờ, chúng ta đang ghi tất cả đầu ra ra terminal bằng macro `println!`. Trong hầu hết các terminal, có hai loại đầu ra: _standard output_ (`stdout`) cho thông tin chung và _standard error_ (`stderr`) cho thông báo lỗi. Sự phân biệt này cho phép người dùng chọn chuyển hướng đầu ra thành công của một chương trình vào một file nhưng vẫn in thông báo lỗi ra màn hình.

Macro `println!` chỉ có khả năng in ra standard output, nên chúng ta phải dùng thứ khác để in ra standard error.

### Kiểm tra nơi lỗi được ghi {#checking-where-errors-are-written}

Trước tiên, hãy quan sát cách nội dung được `minigrep` in hiện đang được ghi ra standard output, bao gồm mọi thông báo lỗi mà chúng ta muốn ghi ra standard error thay thế. Chúng ta sẽ làm điều đó bằng cách chuyển hướng luồng standard output vào một file trong khi cố ý gây ra lỗi. Chúng ta sẽ không chuyển hướng luồng standard error, nên mọi nội dung được gửi đến standard error sẽ tiếp tục hiển thị trên màn hình.

Các chương trình dòng lệnh được mong đợi gửi thông báo lỗi đến luồng standard error để chúng ta vẫn có thể thấy thông báo lỗi trên màn hình ngay cả khi chúng ta chuyển hướng luồng standard output vào một file. Chương trình của chúng ta hiện chưa cư xử tốt: chúng ta sắp thấy rằng nó lưu đầu ra thông báo lỗi vào một file thay thế!

Để minh họa hành vi này, chúng ta sẽ chạy chương trình với `>` và đường dẫn file, _output.txt_, mà chúng ta muốn chuyển hướng luồng standard output tới. Chúng ta sẽ không truyền bất kỳ đối số nào, điều này sẽ gây ra lỗi:

```console
$ cargo run > output.txt
```

Cú pháp `>` bảo shell ghi nội dung của standard output vào _output.txt_ thay vì màn hình. Chúng ta không thấy thông báo lỗi mà chúng ta mong đợi được in ra màn hình, nên điều đó có nghĩa nó hẳn đã nằm trong file. Đây là những gì _output.txt_ chứa:

```text
Problem parsing arguments: not enough arguments
```

Đúng vậy, thông báo lỗi của chúng ta đang được in ra standard output. Sẽ hữu ích hơn nhiều khi các thông báo lỗi như thế này được in ra standard error để chỉ dữ liệu từ một lần chạy thành công nằm trong file. Chúng ta sẽ thay đổi điều đó.

### In lỗi ra Standard Error {#printing-errors-to-standard-error}

Chúng ta sẽ dùng mã trong Listing 12-24 để thay đổi cách thông báo lỗi được in. Nhờ việc tái cấu trúc chúng ta đã làm trước đó trong chương này, tất cả mã in thông báo lỗi nằm trong một hàm, `main`. Thư viện chuẩn cung cấp macro `eprintln!` in ra luồng standard error, nên hãy đổi hai chỗ chúng ta đang gọi `println!` để in lỗi sang dùng `eprintln!` thay thế.

<Listing number="12-24" file-name="src/main.rs" caption="Ghi thông báo lỗi ra standard error thay vì standard output bằng `eprintln!`">

```rust,ignore
{{#rustdoc_include ../listings/ch12-an-io-project/listing-12-24/src/main.rs:here}}
```

</Listing>

Giờ hãy chạy lại chương trình theo cùng cách, không có đối số và chuyển hướng standard output bằng `>`:

```console
$ cargo run > output.txt
Problem parsing arguments: not enough arguments
```

Giờ chúng ta thấy lỗi trên màn hình và _output.txt_ không chứa gì, đó là hành vi chúng ta mong đợi ở các chương trình dòng lệnh.

Hãy chạy lại chương trình với các đối số không gây ra lỗi nhưng vẫn chuyển hướng standard output vào một file, như sau:

```console
$ cargo run -- to poem.txt > output.txt
```

Chúng ta sẽ không thấy bất kỳ đầu ra nào trong terminal, và _output.txt_ sẽ chứa kết quả của chúng ta:

<span class="filename">Tên file: output.txt</span>

```text
Are you nobody, too?
How dreary to be somebody!
```

Điều này cho thấy giờ chúng ta đang dùng standard output cho đầu ra thành công và standard error cho đầu ra lỗi một cách phù hợp.

## Tóm tắt {#summary}

Chương này đã ôn lại một số khái niệm chính bạn đã học cho đến giờ và đề cập cách thực hiện các thao tác I/O phổ biến trong Rust. Bằng cách dùng đối số dòng lệnh, file, biến môi trường và macro `eprintln!` để in lỗi, giờ bạn đã sẵn sàng viết các ứng dụng dòng lệnh. Kết hợp với các khái niệm trong các chương trước, mã của bạn sẽ được tổ chức tốt, lưu dữ liệu hiệu quả trong các cấu trúc dữ liệu phù hợp, xử lý lỗi gọn gàng, và được kiểm thử tốt.

Tiếp theo, chúng ta sẽ khám phá một số tính năng Rust chịu ảnh hưởng của các ngôn ngữ hàm: closure và iterator.
