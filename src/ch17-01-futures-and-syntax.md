## Future và cú pháp Async {#futures-and-the-async-syntax}

Các yếu tố chính của lập trình bất đồng bộ trong Rust là _future_ và các từ khóa `async` và `await` của Rust.

_Future_ là một giá trị có thể chưa sẵn sàng bây giờ nhưng sẽ sẵn sàng vào một thời điểm nào đó trong tương lai. (Khái niệm này xuất hiện trong nhiều ngôn ngữ, đôi khi dưới các tên khác như _task_ hay _promise_.) Rust cung cấp trait `Future` như một khối xây dựng để các thao tác async khác nhau có thể được cài đặt bằng các cấu trúc dữ liệu khác nhau nhưng với một giao diện chung. Trong Rust, future là các kiểu cài đặt trait `Future`. Mỗi future giữ thông tin riêng của nó về tiến độ đã đạt được và “sẵn sàng” có nghĩa là gì.

Bạn có thể áp dụng từ khóa `async` cho các khối và hàm để chỉ định rằng chúng có thể bị ngắt và tiếp tục. Trong một khối async hoặc hàm async, bạn có thể dùng từ khóa `await` để _chờ một future_ (tức là chờ nó sẵn sàng). Bất kỳ điểm nào bạn chờ một future trong một khối hoặc hàm async là một vị trí tiềm năng để khối hoặc hàm đó tạm dừng và tiếp tục. Quá trình kiểm tra với một future để xem giá trị của nó đã có chưa được gọi là _polling_.

Một số ngôn ngữ khác, chẳng hạn C# và JavaScript, cũng dùng các từ khóa `async` và `await` cho lập trình async. Nếu bạn quen với các ngôn ngữ đó, bạn có thể nhận thấy một số khác biệt đáng kể trong cách Rust xử lý cú pháp. Điều đó có lý do chính đáng, như chúng ta sẽ thấy!

Khi viết Rust async, chúng ta dùng các từ khóa `async` và `await` hầu hết thời gian. Rust biên dịch chúng thành mã tương đương dùng trait `Future`, giống như nó biên dịch vòng lặp `for` thành mã tương đương dùng trait `Iterator`. Tuy nhiên, vì Rust cung cấp trait `Future`, bạn cũng có thể cài đặt nó cho các kiểu dữ liệu của riêng bạn khi cần. Nhiều hàm chúng ta sẽ thấy xuyên suốt chương này trả về các kiểu có cài đặt `Future` riêng. Chúng ta sẽ quay lại định nghĩa của trait ở cuối chương và đào sâu thêm về cách nó hoạt động, nhưng chi tiết này là đủ để giữ chúng ta tiến lên.

Tất cả điều này có thể hơi trừu tượng, nên hãy viết chương trình async đầu tiên của chúng ta: một web scraper nhỏ. Chúng ta sẽ truyền hai URL từ dòng lệnh, lấy cả hai đồng thời, và trả về kết quả của URL nào hoàn thành trước. Ví dụ này sẽ có khá nhiều cú pháp mới, nhưng đừng lo—chúng ta sẽ giải thích mọi thứ bạn cần biết khi đi.

## Chương trình Async đầu tiên của chúng ta {#our-first-async-program}

Để giữ trọng tâm của chương này vào việc học async thay vì xoay xở các phần của hệ sinh thái, chúng tôi đã tạo crate `trpl` (`trpl` là viết tắt của “The Rust Programming Language”). Nó tái xuất tất cả các kiểu, trait và hàm bạn sẽ cần, chủ yếu từ các crate [`futures`][futures-crate]<!-- ignore --> và [`tokio`][tokio]<!-- ignore -->. Crate `futures` là ngôi nhà chính thức cho việc thử nghiệm của Rust với mã async, và thực ra là nơi trait `Future` ban đầu được thiết kế. Tokio là runtime async được dùng rộng rãi nhất trong Rust hiện nay, đặc biệt cho ứng dụng web. Có những runtime tuyệt vời khác, và chúng có thể phù hợp hơn với mục đích của bạn. Chúng tôi dùng crate `tokio` bên dưới cho `trpl` vì nó được kiểm thử tốt và được dùng rộng rãi.

Trong một số trường hợp, `trpl` cũng đổi tên hoặc bọc các API gốc để giữ bạn tập trung vào các chi tiết liên quan đến chương này. Nếu bạn muốn hiểu crate làm gì, chúng tôi khuyến khích bạn xem [mã nguồn của nó][crate-source]. Bạn sẽ có thể thấy mỗi mục tái xuất đến từ crate nào, và chúng tôi đã để lại các chú thích phong phú giải thích crate làm gì.

Hãy tạo một dự án binary mới tên `hello-async` và thêm crate `trpl` làm dependency:

```console
$ cargo new hello-async
$ cd hello-async
$ cargo add trpl
```

Giờ chúng ta có thể dùng các phần khác nhau do `trpl` cung cấp để viết chương trình async đầu tiên của chúng ta. Chúng ta sẽ xây dựng một công cụ dòng lệnh nhỏ lấy hai trang web, lấy phần tử `<title>` từ mỗi trang, và in ra tiêu đề của trang nào hoàn thành toàn bộ quá trình đó trước.

### Định nghĩa hàm page_title {#defining-the-page_title-function}

Hãy bắt đầu bằng việc viết một hàm nhận URL của một trang làm tham số, thực hiện một yêu cầu tới nó, và trả về văn bản của phần tử `<title>` (xem Listing 17-1).

<Listing number="17-1" file-name="src/main.rs" caption="Định nghĩa một hàm async để lấy phần tử title từ một trang HTML">

```rust
{{#rustdoc_include ../listings/ch17-async-await/listing-17-01/src/main.rs:all}}
```

</Listing>

Đầu tiên, chúng ta định nghĩa một hàm tên `page_title` và đánh dấu nó bằng từ khóa `async`. Sau đó chúng ta dùng hàm `trpl::get` để lấy bất kỳ URL nào được truyền vào và thêm từ khóa `await` để chờ phản hồi. Để lấy văn bản của `response`, chúng ta gọi phương thức `text` của nó và một lần nữa chờ nó bằng từ khóa `await`. Cả hai bước này đều bất đồng bộ. Với hàm `get`, chúng ta phải chờ server gửi lại phần đầu tiên của phản hồi, bao gồm các HTTP header, cookie, v.v. và có thể được gửi riêng khỏi phần thân phản hồi. Đặc biệt nếu phần thân rất lớn, có thể mất một chút thời gian để tất cả đến nơi. Vì chúng ta phải chờ _toàn bộ_ phản hồi đến, phương thức `text` cũng là async.

Chúng ta phải chờ tường minh cả hai future này, vì future trong Rust là _lười (lazy)_: chúng không làm gì cho đến khi bạn yêu cầu chúng bằng từ khóa `await`. (Thực tế, Rust sẽ hiển thị cảnh báo trình biên dịch nếu bạn không dùng một future.) Điều này có thể làm bạn nhớ đến thảo luận về iterator trong mục [“Xử lý một chuỗi phần tử với Iterator”][iterators-lazy]<!-- ignore --> ở Chương 13. Iterator không làm gì trừ khi bạn gọi phương thức `next` của chúng—trực tiếp hoặc bằng cách dùng vòng lặp `for` hoặc các phương thức như `map` dùng `next` bên dưới. Tương tự, future không làm gì trừ khi bạn yêu cầu chúng một cách tường minh. Sự lười này cho phép Rust tránh chạy mã async cho đến khi thực sự cần.

> Lưu ý: Điều này khác với hành vi chúng ta đã thấy khi dùng `thread::spawn` trong mục [“Tạo một Thread mới với `spawn`”][thread-spawn]<!-- ignore --> ở Chương 16, nơi closure chúng ta truyền cho thread khác bắt đầu chạy ngay lập tức. Nó cũng khác với cách nhiều ngôn ngữ khác tiếp cận async. Nhưng điều quan trọng là để Rust có thể đưa ra các đảm bảo hiệu năng của nó, giống như với iterator.

Khi chúng ta có `response_text`, chúng ta có thể phân tích nó thành một instance của kiểu `Html` bằng `Html::parse`. Thay vì một chuỗi thô, giờ chúng ta có một kiểu dữ liệu có thể dùng để làm việc với HTML như một cấu trúc dữ liệu phong phú hơn. Cụ thể, chúng ta có thể dùng phương thức `select_first` để tìm instance đầu tiên của một CSS selector cho trước. Bằng cách truyền chuỗi `"title"`, chúng ta sẽ lấy phần tử `<title>` đầu tiên trong tài liệu, nếu có. Vì có thể không có phần tử khớp nào, `select_first` trả về một `Option<ElementRef>`. Cuối cùng, chúng ta dùng phương thức `Option::map`, cho phép chúng ta làm việc với phần tử trong `Option` nếu có, và không làm gì nếu không có. (Chúng ta cũng có thể dùng biểu thức `match` ở đây, nhưng `map` theo thông lệ hơn.) Trong thân của hàm chúng ta cung cấp cho `map`, chúng ta gọi `inner_html` trên `title` để lấy nội dung của nó, là một `String`. Rốt cuộc, chúng ta có một `Option<String>`.

Lưu ý rằng từ khóa `await` của Rust đi _sau_ biểu thức bạn đang chờ, không phải trước nó. Tức là, nó là một từ khóa _hậu tố (postfix)_. Điều này có thể khác với những gì bạn quen nếu bạn đã dùng `async` ở các ngôn ngữ khác, nhưng trong Rust nó làm cho chuỗi các phương thức dễ làm việc hơn nhiều. Kết quả là, chúng ta có thể đổi thân của `page_title` để nối chuỗi các lời gọi hàm `trpl::get` và `text` với `await` ở giữa chúng, như trong Listing 17-2.

<Listing number="17-2" file-name="src/main.rs" caption="Nối chuỗi với từ khóa `await`">

```rust
{{#rustdoc_include ../listings/ch17-async-await/listing-17-02/src/main.rs:chaining}}
```

</Listing>

Vậy là chúng ta đã viết thành công hàm async đầu tiên! Trước khi thêm một số mã trong `main` để gọi nó, hãy nói thêm một chút về những gì chúng ta đã viết và ý nghĩa của nó.

Khi Rust thấy một _khối_ được đánh dấu bằng từ khóa `async`, nó biên dịch nó thành một kiểu dữ liệu ẩn danh, duy nhất cài đặt trait `Future`. Khi Rust thấy một _hàm_ được đánh dấu `async`, nó biên dịch nó thành một hàm không async có thân là một khối async. Kiểu trả về của hàm async là kiểu của kiểu dữ liệu ẩn danh mà trình biên dịch tạo cho khối async đó.

Do đó, viết `async fn` tương đương với viết một hàm trả về một _future_ của kiểu trả về. Với trình biên dịch, một định nghĩa hàm như `async fn page_title` trong Listing 17-1 gần tương đương với một hàm không async được định nghĩa như sau:

```rust
# extern crate trpl; // required for mdbook test
use std::future::Future;
use trpl::Html;

fn page_title(url: &str) -> impl Future<Output = Option<String>> {
    async move {
        let text = trpl::get(url).await.text().await;
        Html::parse(&text)
            .select_first("title")
            .map(|title| title.inner_html())
    }
}
```

Hãy đi qua từng phần của phiên bản đã biến đổi:

- Nó dùng cú pháp `impl Trait` mà chúng ta đã thảo luận ở Chương 10 trong mục [“Dùng Trait làm tham số”][impl-trait]<!-- ignore -->.
- Giá trị được trả về cài đặt trait `Future` với một associated type là `Output`. Lưu ý rằng kiểu `Output` là `Option<String>`, giống với kiểu trả về gốc từ phiên bản `async fn` của `page_title`.
- Tất cả mã được gọi trong thân của hàm gốc được bọc trong một khối `async move`. Hãy nhớ rằng khối là biểu thức. Toàn bộ khối này là biểu thức được trả về từ hàm.
- Khối async này tạo ra một giá trị với kiểu `Option<String>`, như vừa mô tả. Giá trị đó khớp với kiểu `Output` trong kiểu trả về. Điều này giống các khối khác bạn đã thấy.
- Thân hàm mới là một khối `async move` vì cách nó dùng tham số `url`. (Chúng ta sẽ nói nhiều hơn về `async` so với `async move` ở phần sau của chương.)

Giờ chúng ta có thể gọi `page_title` trong `main`.

<!-- Old headings. Do not remove or links may break. -->

<a id ="determining-a-single-pages-title"></a>

### Thực thi một hàm Async với Runtime {#executing-an-async-function-with-a-runtime}

Để bắt đầu, chúng ta sẽ lấy tiêu đề của một trang đơn, như trong Listing 17-3. Đáng tiếc là mã này chưa biên dịch được.

<Listing number="17-3" file-name="src/main.rs" caption="Gọi hàm `page_title` từ `main` với đối số do người dùng cung cấp">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch17-async-await/listing-17-03/src/main.rs:main}}
```

</Listing>

Chúng ta theo cùng mẫu đã dùng để lấy đối số dòng lệnh trong mục [“Nhận đối số dòng lệnh”][cli-args]<!-- ignore --> ở Chương 12. Sau đó chúng ta truyền đối số URL cho `page_title` và chờ kết quả. Vì giá trị do future tạo ra là một `Option<String>`, chúng ta dùng biểu thức `match` để in các thông điệp khác nhau tùy theo trang có `<title>` hay không.

Nơi duy nhất chúng ta có thể dùng từ khóa `await` là trong các hàm hoặc khối async, và Rust sẽ không cho phép chúng ta đánh dấu hàm `main` đặc biệt là `async`.

<!-- manual-regeneration
cd listings/ch17-async-await/listing-17-03
cargo build
copy just the compiler error
-->

```text
error[E0752]: `main` function is not allowed to be `async`
 --> src/main.rs:6:1
  |
6 | async fn main() {
  | ^^^^^^^^^^^^^^^ `main` function is not allowed to be `async`
```

Lý do `main` không thể được đánh dấu `async` là mã async cần một _runtime_: một crate Rust quản lý các chi tiết thực thi mã bất đồng bộ. Hàm `main` của một chương trình có thể _khởi tạo_ một runtime, nhưng bản thân nó không phải là một runtime. (Chúng ta sẽ thấy thêm về lý do tại sao điều này đúng sau một lát.) Mọi chương trình Rust thực thi mã async đều có ít nhất một nơi nó thiết lập một runtime thực thi các future.

Hầu hết các ngôn ngữ hỗ trợ async đều đóng gói sẵn một runtime, nhưng Rust thì không. Thay vào đó, có nhiều runtime async khác nhau, mỗi runtime đưa ra các đánh đổi khác nhau phù hợp với trường hợp sử dụng mà nó nhắm tới. Ví dụ, một web server thông lượng cao với nhiều nhân CPU và lượng RAM lớn có nhu cầu rất khác với một vi điều khiển với một nhân, lượng RAM nhỏ và không có khả năng cấp phát heap. Các crate cung cấp các runtime đó cũng thường cung cấp các phiên bản async của các chức năng phổ biến như I/O file hoặc mạng.

Ở đây, và xuyên suốt phần còn lại của chương này, chúng ta sẽ dùng hàm `block_on` từ crate `trpl`, nhận một future làm đối số và chặn thread hiện tại cho đến khi future này chạy đến khi hoàn thành. Ở phía sau, gọi `block_on` thiết lập một runtime dùng crate `tokio` được dùng để chạy future được truyền vào (hành vi `block_on` của crate `trpl` tương tự các hàm `block_on` của các crate runtime khác). Khi future hoàn thành, `block_on` trả về bất kỳ giá trị nào mà future tạo ra.

Chúng ta có thể truyền trực tiếp future do `page_title` trả về cho `block_on` và, khi nó hoàn thành, chúng ta có thể match trên `Option<String>` kết quả như chúng ta đã cố làm trong Listing 17-3. Tuy nhiên, với hầu hết các ví dụ trong chương (và hầu hết mã async trong thực tế), chúng ta sẽ làm nhiều hơn chỉ một lời gọi hàm async, nên thay vào đó chúng ta sẽ truyền một khối `async` và chờ tường minh kết quả của lời gọi `page_title`, như trong Listing 17-4.

<Listing number="17-4" caption="Chờ một khối async với `trpl::block_on`" file-name="src/main.rs">

<!-- should_panic,noplayground because mdbook test does not pass args -->

```rust,should_panic,noplayground
{{#rustdoc_include ../listings/ch17-async-await/listing-17-04/src/main.rs:run}}
```

</Listing>

Khi chạy mã này, chúng ta nhận hành vi mà chúng ta ban đầu mong đợi:

<!-- manual-regeneration
cd listings/ch17-async-await/listing-17-04
cargo build # skip all the build noise
cargo run -- "https://www.rust-lang.org"
# copy the output here {#copy-the-output-here}
-->

```console
$ cargo run -- "https://www.rust-lang.org"
    Finished `dev` profile [unoptimized + debuginfo] target(s) in 0.05s
     Running `target/debug/async_await 'https://www.rust-lang.org'`
The title for https://www.rust-lang.org was
            Rust Programming Language
```

Phù—cuối cùng chúng ta cũng có một số mã async chạy được! Nhưng trước khi thêm mã để cho hai trang web đua nhau, hãy ngắn gọn chuyển sự chú ý về cách future hoạt động.

Mỗi _điểm await (await point)_—tức là mọi nơi mã dùng từ khóa `await`—đại diện cho một nơi quyền điều khiển được trả lại cho runtime. Để làm điều đó hoạt động, Rust cần theo dõi trạng thái liên quan đến khối async để runtime có thể khởi động một số công việc khác rồi quay lại khi sẵn sàng thử tiến tiếp cái đầu tiên. Đây là một máy trạng thái (state machine) vô hình, như thể bạn đã viết một enum như thế này để lưu trạng thái hiện tại tại mỗi điểm await:

```rust
{{#rustdoc_include ../listings/ch17-async-await/no-listing-state-machine/src/lib.rs:enum}}
```

Tuy nhiên, viết mã để chuyển đổi giữa từng trạng thái bằng tay sẽ tẻ nhạt và dễ sai sót, đặc biệt khi bạn cần thêm nhiều chức năng và nhiều trạng thái hơn vào mã sau này. May mắn là trình biên dịch Rust tạo và quản lý các cấu trúc dữ liệu máy trạng thái cho mã async một cách tự động. Các quy tắc borrowing và ownership thông thường xung quanh các cấu trúc dữ liệu vẫn áp dụng, và may mắn là trình biên dịch cũng xử lý việc kiểm tra những điều đó cho chúng ta và cung cấp các thông báo lỗi hữu ích. Chúng ta sẽ làm qua một vài cái trong số đó ở phần sau của chương.

Cuối cùng, phải có thứ gì đó thực thi máy trạng thái này, và thứ đó là một runtime. (Đây là lý do bạn có thể gặp các đề cập đến _executor_ khi tìm hiểu về runtime: executor là phần của runtime chịu trách nhiệm thực thi mã async.)

Giờ bạn có thể thấy vì sao trình biên dịch đã ngăn chúng ta biến chính `main` thành hàm async trong Listing 17-3. Nếu `main` là một hàm async, thứ gì đó khác sẽ cần quản lý máy trạng thái cho bất kỳ future nào `main` trả về, nhưng `main` là điểm bắt đầu của chương trình! Thay vào đó, chúng ta gọi hàm `trpl::block_on` trong `main` để thiết lập một runtime và chạy future do khối `async` trả về cho đến khi xong.

> Lưu ý: Một số runtime cung cấp macro để bạn _có thể_ viết một hàm `main` async. Các macro đó viết lại `async fn main() { ... }` thành một `fn main` thông thường, làm cùng điều chúng ta đã làm bằng tay trong Listing 17-4: gọi một hàm chạy một future đến khi hoàn thành theo cách `trpl::block_on` làm.

Giờ hãy ghép các phần này lại với nhau và xem cách chúng ta có thể viết mã đồng thời.

<!-- Old headings. Do not remove or links may break. -->

<a id="racing-our-two-urls-against-each-other"></a>

### Cho hai URL đua nhau một cách đồng thời {#racing-two-urls-against-each-other-concurrently}

Trong Listing 17-5, chúng ta gọi `page_title` với hai URL khác nhau được truyền từ dòng lệnh và cho chúng đua nhau bằng cách chọn future nào hoàn thành trước.

<Listing number="17-5" caption="Gọi `page_title` cho hai URL để xem cái nào trả về trước" file-name="src/main.rs">

<!-- should_panic,noplayground because mdbook does not pass args -->

```rust,should_panic,noplayground
{{#rustdoc_include ../listings/ch17-async-await/listing-17-05/src/main.rs:all}}
```

</Listing>

Chúng ta bắt đầu bằng việc gọi `page_title` cho từng URL do người dùng cung cấp. Chúng ta lưu các future kết quả là `title_fut_1` và `title_fut_2`. Hãy nhớ, chúng chưa làm gì cả, vì future là lười và chúng ta chưa chờ chúng. Sau đó chúng ta truyền các future cho `trpl::select`, hàm trả về một giá trị cho biết future nào trong các future được truyền cho nó hoàn thành trước.

> Lưu ý: Bên dưới, `trpl::select` được xây dựng trên hàm `select` tổng quát hơn được định nghĩa trong crate `futures`. Hàm `select` của crate `futures` có thể làm nhiều thứ mà hàm `trpl::select` không thể, nhưng nó cũng có thêm một số độ phức tạp mà chúng ta có thể bỏ qua bây giờ.

Một trong hai future có thể “thắng” một cách hợp lệ, nên trả về một `Result` là không hợp lý. Thay vào đó, `trpl::select` trả về một kiểu chúng ta chưa thấy, `trpl::Either`. Kiểu `Either` hơi tương tự `Result` ở chỗ nó có hai trường hợp. Tuy nhiên, không giống `Result`, không có khái niệm thành công hay thất bại được tích hợp trong `Either`. Thay vào đó, nó dùng `Left` và `Right` để chỉ “cái này hoặc cái kia”:

```rust
enum Either<A, B> {
    Left(A),
    Right(B),
}
```

Hàm `select` trả về `Left` cùng đầu ra của future đó nếu đối số đầu tiên thắng, và `Right` cùng đầu ra của đối số future thứ hai nếu _cái đó_ thắng. Điều này khớp với thứ tự các đối số xuất hiện khi gọi hàm: đối số đầu tiên nằm bên trái đối số thứ hai.

Chúng ta cũng cập nhật `page_title` để trả về cùng URL được truyền vào. Nhờ vậy, nếu trang trả về trước không có `<title>` mà chúng ta có thể phân giải, chúng ta vẫn có thể in một thông điệp có ý nghĩa. Với thông tin đó có sẵn, chúng ta kết thúc bằng cách cập nhật kết quả `println!` để cho biết cả URL nào hoàn thành trước và `<title>`, nếu có, của trang web ở URL đó là gì.

Giờ bạn đã xây dựng một web scraper nhỏ chạy được! Hãy chọn vài URL và chạy công cụ dòng lệnh. Bạn có thể khám phá ra một số trang liên tục nhanh hơn các trang khác, trong khi ở các trường hợp khác trang nhanh hơn thay đổi theo từng lần chạy. Quan trọng hơn, bạn đã học những kiến thức cơ bản về làm việc với future, nên giờ chúng ta có thể đào sâu hơn vào những gì chúng ta có thể làm với async.

[impl-trait]: ch10-02-traits.html#traits-as-parameters
[iterators-lazy]: ch13-02-iterators.html
[thread-spawn]: ch16-01-threads.html#creating-a-new-thread-with-spawn
[cli-args]: ch12-01-accepting-command-line-arguments.html

<!-- TODO: map source link version to version of Rust? -->

[crate-source]: https://github.com/rust-lang/book/tree/main/packages/trpl
[futures-crate]: https://crates.io/crates/futures
[tokio]: https://tokio.rs
