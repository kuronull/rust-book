## Xây dựng máy chủ web đơn luồng {#building-a-single-threaded-web-server}

Chúng ta sẽ bắt đầu bằng việc làm cho một máy chủ web đơn luồng hoạt động. Trước khi bắt đầu, hãy xem tổng quan nhanh về các giao thức liên quan đến việc xây dựng máy chủ web. Chi tiết của các giao thức này nằm ngoài phạm vi cuốn sách, nhưng một tổng quan ngắn gọn sẽ cung cấp cho bạn thông tin cần thiết.

Hai giao thức chính liên quan đến máy chủ web là _Hypertext Transfer Protocol_ _(HTTP)_ và _Transmission Control Protocol_ _(TCP)_. Cả hai giao thức đều là giao thức _yêu cầu-phản hồi (request-response)_, nghĩa là một _client_ khởi tạo các yêu cầu và một _server_ lắng nghe các yêu cầu và cung cấp một phản hồi cho client. Nội dung của các yêu cầu và phản hồi đó được định nghĩa bởi các giao thức.

TCP là giao thức cấp thấp hơn mô tả chi tiết cách thông tin đi từ máy chủ này đến máy chủ khác nhưng không chỉ định thông tin đó là gì. HTTP xây dựng trên nền TCP bằng cách định nghĩa nội dung của các yêu cầu và phản hồi. Về mặt kỹ thuật có thể dùng HTTP với các giao thức khác, nhưng trong đại đa số trường hợp, HTTP gửi dữ liệu của nó qua TCP. Chúng ta sẽ làm việc với các byte thô của yêu cầu và phản hồi TCP và HTTP.

### Lắng nghe kết nối TCP {#listening-to-the-tcp-connection}

Máy chủ web của chúng ta cần lắng nghe một kết nối TCP, nên đó là phần đầu tiên chúng ta sẽ làm. Thư viện chuẩn cung cấp một module `std::net` cho phép chúng ta làm việc này. Hãy tạo một dự án mới theo cách thông thường:

```console
$ cargo new hello
     Created binary (application) `hello` project
$ cd hello
```

Bây giờ nhập mã trong Listing 21-1 vào _src/main.rs_ để bắt đầu. Mã này sẽ lắng nghe tại địa chỉ cục bộ `127.0.0.1:7878` các stream TCP đến. Khi nhận một stream đến, nó sẽ in `Connection established!`.

<Listing number="21-1" file-name="src/main.rs" caption="Lắng nghe các stream đến và in một thông báo khi chúng ta nhận một stream">

```rust,no_run
{{#rustdoc_include ../listings/ch21-web-server/listing-21-01/src/main.rs}}
```

</Listing>

Dùng `TcpListener`, chúng ta có thể lắng nghe các kết nối TCP tại địa chỉ `127.0.0.1:7878`. Trong địa chỉ, phần trước dấu hai chấm là một địa chỉ IP đại diện cho máy tính của bạn (điều này giống nhau trên mọi máy tính và không đại diện cụ thể cho máy tính của các tác giả), và `7878` là cổng (port). Chúng tôi chọn cổng này vì hai lý do: HTTP thường không được chấp nhận trên cổng này, nên máy chủ của chúng ta khó có khả năng xung đột với bất kỳ máy chủ web nào khác bạn có thể đang chạy trên máy, và 7878 là _rust_ khi gõ trên bàn phím điện thoại.

Hàm `bind` trong kịch bản này hoạt động giống hàm `new` ở chỗ nó sẽ trả về một instance `TcpListener` mới. Hàm được gọi là `bind` vì, trong mạng, việc kết nối đến một cổng để lắng nghe được gọi là “binding vào một cổng”.

Hàm `bind` trả về một `Result<T, E>`, cho biết có thể việc bind thất bại, ví dụ, nếu chúng ta chạy hai instance của chương trình và do đó có hai chương trình lắng nghe cùng một cổng. Vì chúng ta đang viết một máy chủ cơ bản chỉ cho mục đích học tập, chúng ta sẽ không lo xử lý các loại lỗi này; thay vào đó, chúng ta dùng `unwrap` để dừng chương trình nếu có lỗi xảy ra.

Phương thức `incoming` trên `TcpListener` trả về một iterator cho chúng ta một chuỗi các stream (cụ thể hơn, các stream kiểu `TcpStream`). Một _stream_ đơn lẻ biểu diễn một kết nối mở giữa client và server. _Connection_ (kết nối) là tên gọi cho toàn bộ quá trình yêu cầu và phản hồi trong đó một client kết nối đến server, server tạo một phản hồi, và server đóng kết nối. Do đó, chúng ta sẽ đọc từ `TcpStream` để xem client đã gửi gì rồi ghi phản hồi của chúng ta vào stream để gửi dữ liệu trở lại cho client. Nhìn chung, vòng lặp `for` này sẽ xử lý lần lượt từng kết nối và tạo ra một chuỗi các stream để chúng ta xử lý.

Hiện tại, việc xử lý stream của chúng ta gồm gọi `unwrap` để kết thúc chương trình nếu stream có bất kỳ lỗi nào; nếu không có lỗi, chương trình in một thông báo. Chúng ta sẽ thêm nhiều chức năng hơn cho trường hợp thành công trong listing tiếp theo. Lý do chúng ta có thể nhận lỗi từ phương thức `incoming` khi một client kết nối đến server là vì chúng ta thực sự không lặp qua các kết nối. Thay vào đó, chúng ta đang lặp qua các _nỗ lực kết nối_. Kết nối có thể không thành công vì nhiều lý do, nhiều lý do trong số đó phụ thuộc hệ điều hành. Ví dụ, nhiều hệ điều hành có giới hạn về số kết nối mở đồng thời chúng có thể hỗ trợ; các nỗ lực kết nối mới vượt quá số đó sẽ tạo ra lỗi cho đến khi một số kết nối đang mở được đóng.

Hãy thử chạy mã này! Gọi `cargo run` trong terminal rồi tải _127.0.0.1:7878_ trong một trình duyệt web. Trình duyệt nên hiển thị một thông báo lỗi như “Connection reset” vì máy chủ hiện không gửi lại bất kỳ dữ liệu nào. Nhưng khi bạn nhìn vào terminal, bạn sẽ thấy vài thông báo được in khi trình duyệt kết nối đến máy chủ!

```text
     Running `target/debug/hello`
Connection established!
Connection established!
Connection established!
```

Đôi khi bạn sẽ thấy nhiều thông báo được in cho một yêu cầu của trình duyệt; lý do có thể là trình duyệt đang thực hiện một yêu cầu cho trang cũng như một yêu cầu cho các tài nguyên khác, như biểu tượng _favicon.ico_ xuất hiện trên tab trình duyệt.

Cũng có thể trình duyệt đang cố kết nối đến máy chủ nhiều lần vì máy chủ không phản hồi bất kỳ dữ liệu nào. Khi `stream` ra khỏi phạm vi và bị drop ở cuối vòng lặp, kết nối được đóng như một phần của cài đặt `drop`. Trình duyệt đôi khi xử lý các kết nối bị đóng bằng cách thử lại, vì vấn đề có thể là tạm thời.

Trình duyệt cũng đôi khi mở nhiều kết nối đến máy chủ mà không gửi bất kỳ yêu cầu nào để nếu sau đó chúng *có* gửi yêu cầu, các yêu cầu đó có thể diễn ra nhanh hơn. Khi điều này xảy ra, máy chủ của chúng ta sẽ thấy từng kết nối, bất kể có yêu cầu nào qua kết nối đó hay không. Nhiều phiên bản trình duyệt nền Chrome làm điều này, chẳng hạn; bạn có thể tắt tối ưu hóa đó bằng cách dùng chế độ duyệt web riêng tư hoặc dùng một trình duyệt khác.

Yếu tố quan trọng là chúng ta đã lấy thành công một handle đến một kết nối TCP!

Nhớ dừng chương trình bằng cách nhấn <kbd>ctrl</kbd>-<kbd>C</kbd> khi bạn chạy xong một phiên bản mã cụ thể. Sau đó, khởi động lại chương trình bằng cách gọi lệnh `cargo run` sau khi bạn thực hiện mỗi tập thay đổi mã để đảm bảo bạn đang chạy mã mới nhất.

### Đọc yêu cầu {#reading-the-request}

Hãy cài đặt chức năng đọc yêu cầu từ trình duyệt! Để tách biệt các mối quan tâm của việc đầu tiên là lấy một kết nối và sau đó thực hiện một hành động nào đó với kết nối, chúng ta sẽ bắt đầu một hàm mới để xử lý các kết nối. Trong hàm `handle_connection` mới này, chúng ta sẽ đọc dữ liệu từ stream TCP và in nó ra để có thể thấy dữ liệu được gửi từ trình duyệt. Đổi mã để trông như Listing 21-2.

<Listing number="21-2" file-name="src/main.rs" caption="Đọc từ `TcpStream` và in dữ liệu">

```rust,no_run
{{#rustdoc_include ../listings/ch21-web-server/listing-21-02/src/main.rs}}
```

</Listing>

Chúng ta đưa `std::io::BufReader` và `std::io::prelude` vào phạm vi để có quyền truy cập các trait và kiểu cho phép chúng ta đọc từ và ghi vào stream. Trong vòng lặp `for` ở hàm `main`, thay vì in một thông báo nói rằng chúng ta đã tạo một kết nối, giờ chúng ta gọi hàm `handle_connection` mới và truyền `stream` cho nó.

Trong hàm `handle_connection`, chúng ta tạo một instance `BufReader` mới bọc một tham chiếu đến `stream`. `BufReader` thêm bộ đệm bằng cách quản lý các lời gọi đến các phương thức của trait `std::io::Read` cho chúng ta.

Chúng ta tạo một biến tên `http_request` để thu thập các dòng của yêu cầu mà trình duyệt gửi đến máy chủ của chúng ta. Chúng ta chỉ ra rằng chúng ta muốn thu thập các dòng này vào một vector bằng cách thêm chú thích kiểu `Vec<_>`.

`BufReader` cài đặt trait `std::io::BufRead`, cung cấp phương thức `lines`. Phương thức `lines` trả về một iterator của `Result<String, std::io::Error>` bằng cách tách luồng dữ liệu bất cứ khi nào nó thấy một byte xuống dòng. Để lấy từng `String`, chúng ta `map` và `unwrap` từng `Result`. `Result` có thể là lỗi nếu dữ liệu không phải UTF-8 hợp lệ hoặc nếu có vấn đề khi đọc từ stream. Một lần nữa, một chương trình production nên xử lý các lỗi này nhẹ nhàng hơn, nhưng chúng ta chọn dừng chương trình trong trường hợp lỗi cho đơn giản.

Trình duyệt báo hiệu kết thúc một yêu cầu HTTP bằng cách gửi hai ký tự xuống dòng liên tiếp, nên để lấy một yêu cầu từ stream, chúng ta lấy các dòng cho đến khi nhận một dòng là chuỗi rỗng. Khi đã thu thập các dòng vào vector, chúng ta in chúng ra bằng định dạng debug đẹp (pretty debug) để có thể xem các chỉ thị mà trình duyệt web đang gửi đến máy chủ của chúng ta.

Hãy thử mã này! Khởi động chương trình và thực hiện một yêu cầu trong trình duyệt web lần nữa. Lưu ý rằng chúng ta vẫn sẽ nhận một trang lỗi trong trình duyệt, nhưng đầu ra của chương trình trong terminal giờ sẽ trông tương tự như thế này:

<!-- manual-regeneration
cd listings/ch21-web-server/listing-21-02
cargo run
make a request to 127.0.0.1:7878
Can't automate because the output depends on making requests
-->

```console
$ cargo run
   Compiling hello v0.1.0 (file:///projects/hello)
    Finished `dev` profile [unoptimized + debuginfo] target(s) in 0.42s
     Running `target/debug/hello`
Request: [
    "GET / HTTP/1.1",
    "Host: 127.0.0.1:7878",
    "User-Agent: Mozilla/5.0 (Macintosh; Intel Mac OS X 10.15; rv:99.0) Gecko/20100101 Firefox/99.0",
    "Accept: text/html,application/xhtml+xml,application/xml;q=0.9,image/avif,image/webp,*/*;q=0.8",
    "Accept-Language: en-US,en;q=0.5",
    "Accept-Encoding: gzip, deflate, br",
    "DNT: 1",
    "Connection: keep-alive",
    "Upgrade-Insecure-Requests: 1",
    "Sec-Fetch-Dest: document",
    "Sec-Fetch-Mode: navigate",
    "Sec-Fetch-Site: none",
    "Sec-Fetch-User: ?1",
    "Cache-Control: max-age=0",
]
```

Tùy trình duyệt của bạn, bạn có thể nhận đầu ra hơi khác. Giờ chúng ta đang in dữ liệu yêu cầu, chúng ta có thể thấy vì sao chúng ta nhận nhiều kết nối từ một yêu cầu của trình duyệt bằng cách nhìn vào đường dẫn sau `GET` trong dòng đầu của yêu cầu. Nếu các kết nối lặp lại đều yêu cầu _/_, chúng ta biết trình duyệt đang cố lấy _/_ nhiều lần vì nó không nhận được phản hồi từ chương trình của chúng ta.

Hãy phân tích dữ liệu yêu cầu này để hiểu trình duyệt đang yêu cầu gì từ chương trình của chúng ta.

<!-- Old headings. Do not remove or links may break. -->

<a id="a-closer-look-at-an-http-request"></a>
<a id="looking-closer-at-an-http-request"></a>

### Xem xét kỹ hơn một yêu cầu HTTP {#looking-more-closely-at-an-http-request}

HTTP là một giao thức dựa trên văn bản, và một yêu cầu có định dạng này:

```text
Method Request-URI HTTP-Version CRLF
headers CRLF
message-body
```

Dòng đầu tiên là _dòng yêu cầu (request line)_ chứa thông tin về những gì client đang yêu cầu. Phần đầu tiên của dòng yêu cầu chỉ ra phương thức đang được dùng, chẳng hạn `GET` hoặc `POST`, mô tả cách client thực hiện yêu cầu này. Client của chúng ta đã dùng một yêu cầu `GET`, nghĩa là nó đang yêu cầu thông tin.

Phần tiếp theo của dòng yêu cầu là _/_, cho biết _uniform resource identifier_ _(URI)_ mà client đang yêu cầu: một URI gần như, nhưng không hoàn toàn, giống một _uniform resource locator_ _(URL)_. Sự khác biệt giữa URI và URL không quan trọng cho mục đích của chúng ta trong chương này, nhưng đặc tả HTTP dùng thuật ngữ _URI_, nên chúng ta có thể thay _URL_ cho _URI_ trong đầu ở đây.

Phần cuối là phiên bản HTTP mà client dùng, rồi dòng yêu cầu kết thúc bằng một chuỗi CRLF. (_CRLF_ viết tắt của _carriage return_ và _line feed_, là các thuật ngữ từ thời máy đánh chữ!) Chuỗi CRLF cũng có thể được viết là `\r\n`, trong đó `\r` là carriage return và `\n` là line feed. _Chuỗi CRLF_ phân tách dòng yêu cầu khỏi phần còn lại của dữ liệu yêu cầu. Lưu ý rằng khi CRLF được in ra, chúng ta thấy một dòng mới bắt đầu thay vì `\r\n`.

Nhìn vào dữ liệu dòng yêu cầu chúng ta nhận được từ việc chạy chương trình cho đến giờ, chúng ta thấy `GET` là phương thức, _/_ là URI yêu cầu, và `HTTP/1.1` là phiên bản.

Sau dòng yêu cầu, các dòng còn lại bắt đầu từ `Host:` trở đi là các header. Các yêu cầu `GET` không có body.

Hãy thử thực hiện một yêu cầu từ một trình duyệt khác hoặc yêu cầu một địa chỉ khác, chẳng hạn _127.0.0.1:7878/test_, để xem dữ liệu yêu cầu thay đổi thế nào.

Giờ chúng ta đã biết trình duyệt đang yêu cầu gì, hãy gửi lại một số dữ liệu!

### Ghi một phản hồi {#writing-a-response}

Chúng ta sẽ cài đặt việc gửi dữ liệu để phản hồi một yêu cầu của client. Các phản hồi có định dạng sau:

```text
HTTP-Version Status-Code Reason-Phrase CRLF
headers CRLF
message-body
```

Dòng đầu tiên là một _dòng trạng thái (status line)_ chứa phiên bản HTTP được dùng trong phản hồi, một mã trạng thái dạng số tóm tắt kết quả của yêu cầu, và một cụm từ lý do (reason phrase) cung cấp mô tả bằng văn bản của mã trạng thái. Sau chuỗi CRLF là các header bất kỳ, một chuỗi CRLF nữa, và body của phản hồi.

Đây là một phản hồi ví dụ dùng HTTP phiên bản 1.1 và có mã trạng thái 200, cụm từ lý do OK, không có header và không có body:

```text
HTTP/1.1 200 OK\r\n\r\n
```

Mã trạng thái 200 là phản hồi thành công tiêu chuẩn. Đoạn văn bản là một phản hồi HTTP thành công rất nhỏ. Hãy ghi nó vào stream làm phản hồi của chúng ta cho một yêu cầu thành công! Từ hàm `handle_connection`, xóa `println!` đang in dữ liệu yêu cầu và thay nó bằng mã trong Listing 21-3.

<Listing number="21-3" file-name="src/main.rs" caption="Ghi một phản hồi HTTP thành công nhỏ vào stream">

```rust,no_run
{{#rustdoc_include ../listings/ch21-web-server/listing-21-03/src/main.rs:here}}
```

</Listing>

Dòng mới đầu tiên định nghĩa biến `response` chứa dữ liệu của thông báo thành công. Sau đó, chúng ta gọi `as_bytes` trên `response` để chuyển dữ liệu chuỗi thành byte. Phương thức `write_all` trên `stream` nhận một `&[u8]` và gửi các byte đó trực tiếp xuống kết nối. Vì thao tác `write_all` có thể thất bại, chúng ta dùng `unwrap` trên bất kỳ kết quả lỗi nào như trước. Một lần nữa, trong một ứng dụng thực, bạn sẽ thêm xử lý lỗi ở đây.

Với những thay đổi này, hãy chạy mã và thực hiện một yêu cầu. Chúng ta không còn in dữ liệu nào ra terminal, nên chúng ta sẽ không thấy đầu ra nào ngoài đầu ra của Cargo. Khi bạn tải _127.0.0.1:7878_ trong một trình duyệt web, bạn sẽ nhận một trang trống thay vì một lỗi. Bạn vừa tự tay viết mã nhận một yêu cầu HTTP và gửi một phản hồi!

### Trả về HTML thật {#returning-real-html}

Hãy cài đặt chức năng trả về nhiều hơn một trang trống. Tạo file mới _hello.html_ ở thư mục gốc của dự án, không phải trong thư mục _src_. Bạn có thể nhập bất kỳ HTML nào bạn muốn; Listing 21-4 cho thấy một khả năng.

<Listing number="21-4" file-name="hello.html" caption="Một file HTML mẫu để trả về trong một phản hồi">

```html
{{#include ../listings/ch21-web-server/listing-21-05/hello.html}}
```

</Listing>

Đây là một tài liệu HTML5 tối thiểu với một tiêu đề và một chút văn bản. Để trả về nó từ máy chủ khi nhận một yêu cầu, chúng ta sẽ sửa `handle_connection` như trong Listing 21-5 để đọc file HTML, thêm nó vào phản hồi làm body, và gửi nó.

<Listing number="21-5" file-name="src/main.rs" caption="Gửi nội dung của *hello.html* làm body của phản hồi">

```rust,no_run
{{#rustdoc_include ../listings/ch21-web-server/listing-21-05/src/main.rs:here}}
```

</Listing>

Chúng ta đã thêm `fs` vào câu lệnh `use` để đưa module hệ thống file của thư viện chuẩn vào phạm vi. Mã đọc nội dung một file vào một chuỗi nên trông quen thuộc; chúng ta đã dùng nó khi đọc nội dung một file cho dự án I/O của chúng ta trong Listing 12-4.

Tiếp theo, chúng ta dùng `format!` để thêm nội dung của file làm body của phản hồi thành công. Để đảm bảo một phản hồi HTTP hợp lệ, chúng ta thêm header `Content-Length`, được đặt bằng kích thước body phản hồi của chúng ta—trong trường hợp này, kích thước của `hello.html`.

Chạy mã này với `cargo run` và tải _127.0.0.1:7878_ trong trình duyệt của bạn; bạn sẽ thấy HTML của mình được hiển thị!

Hiện tại, chúng ta đang bỏ qua dữ liệu yêu cầu trong `http_request` và chỉ gửi lại nội dung của file HTML vô điều kiện. Điều đó nghĩa là nếu bạn thử yêu cầu _127.0.0.1:7878/something-else_ trong trình duyệt, bạn vẫn sẽ nhận lại cùng phản hồi HTML này. Hiện giờ, máy chủ của chúng ta rất hạn chế và không làm những gì hầu hết máy chủ web làm. Chúng ta muốn tùy chỉnh các phản hồi tùy theo yêu cầu và chỉ gửi lại file HTML cho một yêu cầu đúng định dạng tới _/_.

### Xác thực yêu cầu và phản hồi có chọn lọc {#validating-the-request-and-selectively-responding}

Ngay bây giờ, máy chủ web của chúng ta sẽ trả về HTML trong file bất kể client yêu cầu gì. Hãy thêm chức năng kiểm tra rằng trình duyệt đang yêu cầu _/_ trước khi trả về file HTML và trả về một lỗi nếu trình duyệt yêu cầu bất kỳ thứ gì khác. Cho việc này chúng ta cần sửa `handle_connection`, như trong Listing 21-6. Mã mới này kiểm tra nội dung của yêu cầu nhận được với những gì chúng ta biết một yêu cầu cho _/_ trông như thế nào và thêm các khối `if` và `else` để xử lý các yêu cầu khác nhau.

<Listing number="21-6" file-name="src/main.rs" caption="Xử lý các yêu cầu tới */* khác với các yêu cầu khác">

```rust,no_run
{{#rustdoc_include ../listings/ch21-web-server/listing-21-06/src/main.rs:here}}
```

</Listing>

Chúng ta chỉ xem dòng đầu tiên của yêu cầu HTTP, nên thay vì đọc toàn bộ yêu cầu vào một vector, chúng ta gọi `next` để lấy phần tử đầu tiên từ iterator. `unwrap` đầu tiên xử lý `Option` và dừng chương trình nếu iterator không có phần tử nào. `unwrap` thứ hai xử lý `Result` và có cùng hiệu ứng như `unwrap` đã có trong `map` được thêm trong Listing 21-2.

Tiếp theo, chúng ta kiểm tra `request_line` xem nó có bằng dòng yêu cầu của một yêu cầu GET tới đường dẫn _/_ không. Nếu có, khối `if` trả về nội dung của file HTML của chúng ta.

Nếu `request_line` _không_ bằng yêu cầu GET tới đường dẫn _/_, nghĩa là chúng ta đã nhận một yêu cầu khác. Chúng ta sẽ thêm mã vào khối `else` ngay sau đây để phản hồi tất cả các yêu cầu khác.

Chạy mã này ngay và yêu cầu _127.0.0.1:7878_; bạn sẽ nhận HTML trong _hello.html_. Nếu bạn thực hiện bất kỳ yêu cầu nào khác, chẳng hạn _127.0.0.1:7878/something-else_, bạn sẽ nhận một lỗi kết nối như những lỗi bạn đã thấy khi chạy mã trong Listing 21-1 và Listing 21-2.

Bây giờ hãy thêm mã trong Listing 21-7 vào khối `else` để trả về một phản hồi với mã trạng thái 404, báo hiệu rằng nội dung cho yêu cầu không được tìm thấy. Chúng ta cũng sẽ trả về một ít HTML cho một trang để hiển thị trong trình duyệt cho biết phản hồi tới người dùng cuối.

<Listing number="21-7" file-name="src/main.rs" caption="Phản hồi với mã trạng thái 404 và một trang lỗi nếu có yêu cầu bất kỳ thứ gì ngoài */*">

```rust,no_run
{{#rustdoc_include ../listings/ch21-web-server/listing-21-07/src/main.rs:here}}
```

</Listing>

Ở đây, phản hồi của chúng ta có một dòng trạng thái với mã trạng thái 404 và cụm từ lý do `NOT FOUND`. Body của phản hồi sẽ là HTML trong file _404.html_. Bạn sẽ cần tạo một file _404.html_ bên cạnh _hello.html_ cho trang lỗi; một lần nữa, cứ thoải mái dùng bất kỳ HTML nào bạn muốn, hoặc dùng HTML ví dụ trong Listing 21-8.

<Listing number="21-8" file-name="404.html" caption="Nội dung mẫu cho trang gửi lại với bất kỳ phản hồi 404 nào">

```html
{{#include ../listings/ch21-web-server/listing-21-07/404.html}}
```

</Listing>

Với những thay đổi này, hãy chạy lại máy chủ của bạn. Yêu cầu _127.0.0.1:7878_ sẽ trả về nội dung của _hello.html_, và bất kỳ yêu cầu nào khác, như _127.0.0.1:7878/foo_, sẽ trả về HTML lỗi từ _404.html_.

<!-- Old headings. Do not remove or links may break. -->

<a id="a-touch-of-refactoring"></a>

### Tái cấu trúc {#refactoring}

Hiện tại, các khối `if` và `else` có nhiều sự lặp lại: cả hai đều đọc file và ghi nội dung file vào stream. Những khác biệt duy nhất là dòng trạng thái và tên file. Hãy làm mã súc tích hơn bằng cách tách những khác biệt đó ra thành các dòng `if` và `else` riêng gán giá trị của dòng trạng thái và tên file cho các biến; sau đó chúng ta có thể dùng các biến đó vô điều kiện trong mã để đọc file và ghi phản hồi. Listing 21-9 cho thấy mã kết quả sau khi thay thế các khối `if` và `else` lớn.

<Listing number="21-9" file-name="src/main.rs" caption="Tái cấu trúc các khối `if` và `else` để chỉ chứa mã khác nhau giữa hai trường hợp">

```rust,no_run
{{#rustdoc_include ../listings/ch21-web-server/listing-21-09/src/main.rs:here}}
```

</Listing>

Giờ các khối `if` và `else` chỉ trả về các giá trị phù hợp cho dòng trạng thái và tên file trong một tuple; sau đó chúng ta dùng destructuring để gán hai giá trị này cho `status_line` và `filename` bằng một pattern trong câu lệnh `let`, như đã thảo luận ở Chương 19.

Mã trước đây bị trùng lặp giờ nằm ngoài các khối `if` và `else` và dùng các biến `status_line` và `filename`. Điều này giúp dễ thấy sự khác biệt giữa hai trường hợp hơn, và nó nghĩa là chúng ta chỉ có một nơi để cập nhật mã nếu muốn thay đổi cách đọc file và ghi phản hồi hoạt động. Hành vi của mã trong Listing 21-9 sẽ giống với Listing 21-7.

Tuyệt vời! Giờ chúng ta có một máy chủ web đơn giản trong khoảng 40 dòng mã Rust phản hồi một yêu cầu bằng một trang nội dung và phản hồi tất cả các yêu cầu khác bằng một phản hồi 404.

Hiện tại, máy chủ của chúng ta chạy trong một thread duy nhất, nghĩa là nó chỉ có thể phục vụ một yêu cầu tại một thời điểm. Hãy xem điều đó có thể là vấn đề thế nào bằng cách mô phỏng một số yêu cầu chậm. Sau đó, chúng ta sẽ sửa để máy chủ có thể xử lý nhiều yêu cầu cùng lúc.
