<!-- Old headings. Do not remove or links may break. -->

<a id="digging-into-the-traits-for-async"></a>

## Tìm hiểu kỹ hơn về các Trait dành cho Async {#a-closer-look-at-the-traits-for-async}

Xuyên suốt chương này, chúng ta đã dùng các trait `Future`, `Stream` và `StreamExt` theo nhiều cách khác nhau. Tuy nhiên, cho đến giờ, chúng ta đã tránh đi quá sâu vào chi tiết cách chúng hoạt động hoặc cách chúng khớp với nhau, điều này ổn hầu hết thời gian cho công việc Rust hằng ngày của bạn. Tuy nhiên, đôi khi bạn sẽ gặp những tình huống cần hiểu thêm một số chi tiết của các trait này, cùng với kiểu `Pin` và trait `Unpin`. Trong mục này, chúng ta sẽ đào sâu vừa đủ để giúp trong những kịch bản đó, vẫn để phần đào sâu _thực sự_ cho các tài liệu khác.

<!-- Old headings. Do not remove or links may break. -->

<a id="future"></a>

### Trait `Future` {#the-future-trait}

Hãy bắt đầu bằng việc xem kỹ hơn cách trait `Future` hoạt động. Đây là cách Rust định nghĩa nó:

```rust
use std::pin::Pin;
use std::task::{Context, Poll};

pub trait Future {
    type Output;

    fn poll(self: Pin<&mut Self>, cx: &mut Context<'_>) -> Poll<Self::Output>;
}
```

Định nghĩa trait đó bao gồm một loạt kiểu mới và cũng một số cú pháp chúng ta chưa thấy trước đây, nên hãy đi qua định nghĩa từng phần một.

Đầu tiên, associated type `Output` của `Future` cho biết future phân giải thành gì. Điều này tương tự associated type `Item` của trait `Iterator`. Thứ hai, `Future` có phương thức `poll`, nhận một tham chiếu `Pin` đặc biệt cho tham số `self` của nó và một tham chiếu khả biến đến kiểu `Context`, và trả về một `Poll<Self::Output>`. Chúng ta sẽ nói thêm về `Pin` và `Context` ngay sau đây. Hiện giờ, hãy tập trung vào những gì phương thức trả về, kiểu `Poll`:

```rust
pub enum Poll<T> {
    Ready(T),
    Pending,
}
```

Kiểu `Poll` này tương tự `Option`. Nó có một variant có giá trị, `Ready(T)`, và một variant không có, `Pending`. Tuy nhiên `Poll` có ý nghĩa khá khác với `Option`! Variant `Pending` cho biết future vẫn còn việc phải làm, nên người gọi sẽ cần kiểm tra lại sau. Variant `Ready` cho biết `Future` đã hoàn thành công việc của nó và giá trị `T` có sẵn.

> Lưu ý: Hiếm khi cần gọi `poll` trực tiếp, nhưng nếu bạn cần, hãy nhớ rằng với hầu hết các future, người gọi không nên gọi `poll` lần nữa sau khi future đã trả về `Ready`. Nhiều future sẽ panic nếu được poll lần nữa sau khi đã sẵn sàng. Các future an toàn để poll lại sẽ nói rõ điều đó trong tài liệu của chúng. Điều này tương tự cách `Iterator::next` hoạt động.

Khi bạn thấy mã dùng `await`, Rust biên dịch nó bên dưới thành mã gọi `poll`. Nếu nhìn lại Listing 17-4, nơi chúng ta in tiêu đề trang cho một URL đơn khi nó được phân giải, Rust biên dịch nó thành thứ gì đó hơi giống (dù không hoàn toàn) như sau:

```rust,ignore
match page_title(url).poll() {
    Ready(page_title) => match page_title {
        Some(title) => println!("The title for {url} was {title}"),
        None => println!("{url} had no title"),
    }
    Pending => {
        // But what goes here?
    }
}
```

Chúng ta nên làm gì khi future vẫn là `Pending`? Chúng ta cần một cách nào đó để thử lại, và thử lại, và thử lại, cho đến khi future cuối cùng sẵn sàng. Nói cách khác, chúng ta cần một vòng lặp:

```rust,ignore
let mut page_title_fut = page_title(url);
loop {
    match page_title_fut.poll() {
        Ready(value) => match page_title {
            Some(title) => println!("The title for {url} was {title}"),
            None => println!("{url} had no title"),
        }
        Pending => {
            // continue
        }
    }
}
```

Tuy nhiên, nếu Rust biên dịch nó thành chính xác đoạn mã đó, mỗi `await` sẽ là chặn—chính xác ngược lại với những gì chúng ta hướng tới! Thay vào đó, Rust đảm bảo rằng vòng lặp có thể trao quyền điều khiển cho một thứ có thể tạm dừng công việc trên future này để làm việc trên các future khác rồi kiểm tra lại future này sau. Như chúng ta đã thấy, thứ đó là một runtime async, và công việc lập lịch và phối hợp này là một trong những nhiệm vụ chính của nó.

Trong mục [“Gửi dữ liệu giữa hai Task bằng truyền thông điệp”][message-passing]<!-- ignore -->, chúng ta đã mô tả việc chờ `rx.recv`. Lời gọi `recv` trả về một future, và chờ future đó là poll nó. Chúng ta đã lưu ý rằng runtime sẽ tạm dừng future cho đến khi nó sẵn sàng với `Some(message)` hoặc `None` khi channel đóng. Với hiểu biết sâu hơn về trait `Future`, và cụ thể là `Future::poll`, chúng ta có thể thấy điều đó hoạt động thế nào. Runtime biết future chưa sẵn sàng khi nó trả về `Poll::Pending`. Ngược lại, runtime biết future _đã_ sẵn sàng và tiến nó đi tiếp khi `poll` trả về `Poll::Ready(Some(message))` hoặc `Poll::Ready(None)`.

Các chi tiết chính xác về cách một runtime làm điều đó nằm ngoài phạm vi của cuốn sách này, nhưng điều mấu chốt là thấy cơ chế cơ bản của future: một runtime _poll_ từng future mà nó chịu trách nhiệm, đưa future trở lại trạng thái ngủ khi nó chưa sẵn sàng.

<!-- Old headings. Do not remove or links may break. -->

<a id="pinning-and-the-pin-and-unpin-traits"></a>
<a id="the-pin-and-unpin-traits"></a>

### Kiểu `Pin` và trait `Unpin` {#the-pin-type-and-the-unpin-trait}

Quay lại Listing 17-13, chúng ta đã dùng macro `trpl::join!` để chờ ba future. Tuy nhiên, thường có một collection như vector chứa một số lượng future nào đó mà sẽ không biết cho đến lúc chạy. Hãy đổi Listing 17-13 thành mã trong Listing 17-23 đặt ba future vào một vector và gọi hàm `trpl::join_all` thay thế, chưa biên dịch được.

<Listing number="17-23" caption="Chờ các future trong một collection"  file-name="src/main.rs">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch17-async-await/listing-17-23/src/main.rs:here}}
```

</Listing>

Chúng ta đặt mỗi future trong một `Box` để biến chúng thành _trait object_, giống như chúng ta đã làm trong mục “Trả về lỗi từ `run`” ở Chương 12. (Chúng ta sẽ đề cập trait object chi tiết ở Chương 18.) Dùng trait object cho phép chúng ta đối xử với từng future ẩn danh do các kiểu này tạo ra là cùng một kiểu, vì tất cả chúng đều cài đặt trait `Future`.

Điều này có thể gây ngạc nhiên. Dù sao thì, không khối async nào trả về gì cả, nên mỗi khối tạo ra một `Future<Output = ()>`. Tuy nhiên hãy nhớ rằng `Future` là một trait, và trình biên dịch tạo một enum duy nhất cho mỗi khối async, ngay cả khi chúng có kiểu đầu ra giống hệt nhau. Giống như bạn không thể đặt hai struct viết tay khác nhau vào một `Vec`, bạn không thể trộn các enum do trình biên dịch sinh ra.

Sau đó chúng ta truyền collection các future cho hàm `trpl::join_all` và chờ kết quả. Tuy nhiên, điều này không biên dịch được; đây là phần liên quan của các thông báo lỗi.

<!-- manual-regeneration
cd listings/ch17-async-await/listing-17-23
cargo build
copy *only* the final `error` block from the errors
-->

```text
error[E0277]: `dyn Future<Output = ()>` cannot be unpinned
  --> src/main.rs:48:33
   |
48 |         trpl::join_all(futures).await;
   |                                 ^^^^^ the trait `Unpin` is not implemented for `dyn Future<Output = ()>`
   |
   = note: consider using the `pin!` macro
           consider using `Box::pin` if you need to access the pinned value outside of the current scope
   = note: required for `Box<dyn Future<Output = ()>>` to implement `Future`
note: required by a bound in `futures_util::future::join_all::JoinAll`
  --> file:///home/.cargo/registry/src/index.crates.io-1949cf8c6b5b557f/futures-util-0.3.30/src/future/join_all.rs:29:8
   |
27 | pub struct JoinAll<F>
   |            ------- required by a bound in this struct
28 | where
29 |     F: Future,
   |        ^^^^^^ required by this bound in `JoinAll`
```

Ghi chú trong thông báo lỗi này cho chúng ta biết rằng chúng ta nên dùng macro `pin!` để _pin_ (ghim) các giá trị, nghĩa là đặt chúng bên trong kiểu `Pin` đảm bảo các giá trị sẽ không bị di chuyển trong bộ nhớ. Thông báo lỗi nói rằng việc pin là bắt buộc vì `dyn Future<Output = ()>` cần cài đặt trait `Unpin` và hiện nó chưa làm vậy.

Hàm `trpl::join_all` trả về một struct tên `JoinAll`. Struct đó là generic trên một kiểu `F`, bị ràng buộc phải cài đặt trait `Future`. Chờ trực tiếp một future bằng `await` ghim future đó một cách ngầm định. Đó là lý do chúng ta không cần dùng `pin!` ở mọi nơi chúng ta muốn chờ future.

Tuy nhiên, ở đây chúng ta không chờ trực tiếp một future. Thay vào đó, chúng ta xây dựng một future mới, JoinAll, bằng cách truyền một collection các future cho hàm `join_all`. Chữ ký của `join_all` yêu cầu các kiểu của các phần tử trong collection đều cài đặt trait `Future`, và `Box<T>` chỉ cài đặt `Future` nếu `T` mà nó bọc là một future cài đặt trait `Unpin`.

Thật nhiều thứ để tiếp thu! Để thực sự hiểu, hãy đào sâu thêm một chút vào cách trait `Future` thực sự hoạt động, đặc biệt xung quanh việc pin. Hãy nhìn lại định nghĩa của trait `Future`:

```rust
use std::pin::Pin;
use std::task::{Context, Poll};

pub trait Future {
    type Output;

    // Required method
    fn poll(self: Pin<&mut Self>, cx: &mut Context<'_>) -> Poll<Self::Output>;
}
```

Tham số `cx` và kiểu `Context` của nó là chìa khóa cho cách một runtime thực sự biết khi nào kiểm tra bất kỳ future cho trước nào trong khi vẫn lười. Một lần nữa, chi tiết cách điều đó hoạt động nằm ngoài phạm vi của chương này, và bạn nhìn chung chỉ cần nghĩ về điều này khi viết một cài đặt `Future` tùy chỉnh. Thay vào đó chúng ta sẽ tập trung vào kiểu của `self`, vì đây là lần đầu tiên chúng ta thấy một phương thức mà `self` có chú thích kiểu. Chú thích kiểu cho `self` hoạt động giống chú thích kiểu cho các tham số hàm khác nhưng có hai khác biệt chính:

- Nó cho Rust biết `self` phải là kiểu gì để phương thức được gọi.
- Nó không thể là bất kỳ kiểu nào. Nó bị giới hạn ở kiểu mà phương thức được cài đặt trên đó, một tham chiếu hoặc con trỏ thông minh đến kiểu đó, hoặc một `Pin` bọc một tham chiếu đến kiểu đó.

Chúng ta sẽ thấy thêm về cú pháp này ở [Chương 18][ch-18]<!-- ignore -->. Hiện giờ, chỉ cần biết rằng nếu muốn poll một future để kiểm tra nó là `Pending` hay `Ready(Output)`, chúng ta cần một tham chiếu khả biến được bọc `Pin` đến kiểu đó.

`Pin` là một lớp bọc cho các kiểu giống con trỏ như `&`, `&mut`, `Box` và `Rc`. (Về mặt kỹ thuật, `Pin` hoạt động với các kiểu cài đặt các trait `Deref` hoặc `DerefMut`, nhưng điều này thực tế tương đương với chỉ làm việc với tham chiếu và con trỏ thông minh.) `Pin` không phải là một con trỏ và không có bất kỳ hành vi riêng nào như `Rc` và `Arc` làm với việc đếm tham chiếu; nó hoàn toàn là một công cụ mà trình biên dịch có thể dùng để thực thi các ràng buộc về việc dùng con trỏ.

Nhớ rằng `await` được cài đặt theo các lời gọi `poll` bắt đầu giải thích thông báo lỗi chúng ta đã thấy trước đó, nhưng đó là về `Unpin`, không phải `Pin`. Vậy `Pin` liên quan đến `Unpin` chính xác như thế nào, và vì sao `Future` cần `self` nằm trong một kiểu `Pin` để gọi `poll`?

Hãy nhớ từ trước đó trong chương này rằng một chuỗi các điểm await trong một future được biên dịch thành một máy trạng thái, và trình biên dịch đảm bảo máy trạng thái đó tuân theo tất cả các quy tắc thông thường của Rust về an toàn, bao gồm borrowing và ownership. Để làm điều đó hoạt động, Rust xem dữ liệu nào cần thiết giữa một điểm await và điểm await tiếp theo hoặc cuối khối async. Sau đó nó tạo một variant tương ứng trong máy trạng thái đã biên dịch. Mỗi variant nhận quyền truy cập nó cần vào dữ liệu sẽ được dùng trong phần đó của mã nguồn, dù bằng cách nhận ownership của dữ liệu đó hay bằng cách nhận một tham chiếu khả biến hoặc bất biến đến nó.

Cho đến giờ thì ổn: nếu chúng ta làm sai điều gì về ownership hoặc tham chiếu trong một khối async cho trước, borrow checker sẽ cho chúng ta biết. Khi chúng ta muốn di chuyển future tương ứng với khối đó—như move nó vào một `Vec` để truyền cho `join_all`—mọi thứ trở nên phức tạp hơn.

Khi chúng ta di chuyển một future—dù bằng cách đẩy nó vào một cấu trúc dữ liệu để dùng như một iterator với `join_all` hay bằng cách trả nó từ một hàm—điều đó thực sự có nghĩa là di chuyển máy trạng thái mà Rust tạo ra cho chúng ta. Và không giống hầu hết các kiểu khác trong Rust, các future mà Rust tạo cho khối async có thể có các tham chiếu đến chính chúng trong các trường của bất kỳ variant nào, như trong hình minh họa đơn giản hóa ở Hình 17-4.

<figure>

<img alt="Một bảng một cột, ba hàng biểu diễn một future, fut1, có các giá trị dữ liệu 0 và 1 trong hai hàng đầu và một mũi tên chỉ từ hàng thứ ba ngược lại hàng thứ hai, biểu diễn một tham chiếu nội bộ trong future." src="img/trpl17-04.svg" class="center" />

<figcaption>Hình 17-4: Một kiểu dữ liệu tự tham chiếu</figcaption>

</figure>

Tuy nhiên, theo mặc định, bất kỳ đối tượng nào có tham chiếu đến chính nó đều không an toàn để di chuyển, vì tham chiếu luôn trỏ đến địa chỉ bộ nhớ thực của bất cứ thứ gì chúng tham chiếu (xem Hình 17-5). Nếu bạn di chuyển chính cấu trúc dữ liệu, các tham chiếu nội bộ đó sẽ bị để lại trỏ đến vị trí cũ. Tuy nhiên, vị trí bộ nhớ đó giờ không còn hợp lệ. Một mặt, giá trị của nó sẽ không được cập nhật khi bạn thực hiện thay đổi đối với cấu trúc dữ liệu. Mặt khác—quan trọng hơn—máy tính giờ được tự do dùng lại bộ nhớ đó cho các mục đích khác! Bạn có thể kết thúc việc đọc dữ liệu hoàn toàn không liên quan sau này.

<figure>

<img alt="Hai bảng, mô tả hai future, fut1 và fut2, mỗi cái có một cột và ba hàng, biểu diễn kết quả của việc đã di chuyển một future từ fut1 sang fut2. Bảng đầu tiên, fut1, bị làm mờ, với một dấu chấm hỏi ở mỗi chỉ số, biểu diễn bộ nhớ không xác định. Bảng thứ hai, fut2, có 0 và 1 ở hàng thứ nhất và thứ hai và một mũi tên chỉ từ hàng thứ ba ngược lại hàng thứ hai của fut1, biểu diễn một con trỏ đang tham chiếu vị trí cũ trong bộ nhớ của future trước khi nó được di chuyển." src="img/trpl17-05.svg" class="center" />

<figcaption>Hình 17-5: Kết quả không an toàn của việc di chuyển một kiểu dữ liệu tự tham chiếu</figcaption>

</figure>

Về lý thuyết, trình biên dịch Rust có thể cố cập nhật mọi tham chiếu đến một đối tượng bất cứ khi nào nó bị di chuyển, nhưng điều đó có thể thêm rất nhiều chi phí hiệu năng, đặc biệt nếu cả một mạng lưới tham chiếu cần cập nhật. Nếu thay vào đó chúng ta có thể đảm bảo cấu trúc dữ liệu đang xét _không di chuyển trong bộ nhớ_, chúng ta sẽ không phải cập nhật bất kỳ tham chiếu nào. Đây chính xác là mục đích của borrow checker của Rust: trong mã an toàn, nó ngăn bạn di chuyển bất kỳ mục nào có tham chiếu đang hoạt động đến nó.

`Pin` xây dựng trên điều đó để cho chúng ta đảm bảo chính xác chúng ta cần. Khi chúng ta _pin_ một giá trị bằng cách bọc một con trỏ đến giá trị đó trong `Pin`, nó không còn có thể di chuyển. Do đó, nếu bạn có `Pin<Box<SomeType>>`, bạn thực sự pin giá trị `SomeType`, _không phải_ con trỏ `Box`. Hình 17-6 minh họa quá trình này.

<figure>

<img alt="Ba hộp được bố trí cạnh nhau. Hộp đầu tiên có nhãn “Pin”, hộp thứ hai “b1”, và hộp thứ ba “pinned”. Trong “pinned” là một bảng có nhãn “fut”, với một cột duy nhất; nó biểu diễn một future với các ô cho từng phần của cấu trúc dữ liệu. Ô đầu tiên của nó có giá trị “0”, ô thứ hai có một mũi tên đi ra và chỉ đến ô thứ tư và cuối cùng, có giá trị “1” bên trong, và ô thứ ba có các đường nét đứt và dấu ba chấm để chỉ ra có thể có các phần khác của cấu trúc dữ liệu. Tất cả cùng nhau, bảng “fut” biểu diễn một future tự tham chiếu. Một mũi tên rời khỏi hộp có nhãn “Pin”, đi qua hộp có nhãn “b1” và kết thúc bên trong hộp “pinned” tại bảng “fut”." src="img/trpl17-06.svg" class="center" />

<figcaption>Hình 17-6: Ghim một `Box` trỏ đến một kiểu future tự tham chiếu</figcaption>

</figure>

Thực tế, con trỏ `Box` vẫn có thể di chuyển tự do. Hãy nhớ: chúng ta quan tâm đến việc đảm bảo dữ liệu cuối cùng đang được tham chiếu ở yên tại chỗ. Nếu một con trỏ di chuyển quanh, _nhưng dữ liệu nó trỏ tới_ ở cùng một nơi, như trong Hình 17-7, không có vấn đề tiềm ẩn. (Như một bài tập độc lập, hãy xem tài liệu cho các kiểu cũng như module `std::pin` và thử tìm cách bạn sẽ làm điều này với một `Pin` bọc một `Box`.) Điều mấu chốt là bản thân kiểu tự tham chiếu không thể di chuyển, vì nó vẫn đang được pin.

<figure>

<img alt="Bốn hộp được bố trí trong ba cột thô, giống sơ đồ trước với một thay đổi ở cột thứ hai. Giờ có hai hộp trong cột thứ hai, có nhãn “b1” và “b2”, “b1” bị làm mờ, và mũi tên từ “Pin” đi qua “b2” thay vì “b1”, cho biết con trỏ đã di chuyển từ “b1” sang “b2”, nhưng dữ liệu trong “pinned” không di chuyển." src="img/trpl17-07.svg" class="center" />

<figcaption>Hình 17-7: Di chuyển một `Box` trỏ đến một kiểu future tự tham chiếu</figcaption>

</figure>

Tuy nhiên, hầu hết các kiểu hoàn toàn an toàn để di chuyển, ngay cả khi chúng tình cờ nằm sau một con trỏ `Pin`. Chúng ta chỉ cần nghĩ về việc pin khi các phần tử có tham chiếu nội bộ. Các giá trị nguyên thủy như số và Boolean an toàn vì chúng rõ ràng không có tham chiếu nội bộ. Hầu hết các kiểu bạn thường làm việc trong Rust cũng không có. Bạn có thể di chuyển một `Vec`, chẳng hạn, mà không lo lắng. Với những gì chúng ta đã thấy cho đến giờ, nếu bạn có một `Pin<Vec<String>>`, bạn sẽ phải làm mọi thứ thông qua các API an toàn nhưng hạn chế do `Pin` cung cấp, dù một `Vec<String>` luôn an toàn để di chuyển nếu không có tham chiếu nào khác đến nó. Chúng ta cần một cách để cho trình biên dịch biết rằng việc di chuyển các phần tử là ổn trong các trường hợp như thế này—và đó là nơi `Unpin` xuất hiện.

`Unpin` là một marker trait, tương tự các trait `Send` và `Sync` chúng ta đã thấy ở Chương 16, và do đó không có chức năng riêng. Marker trait chỉ tồn tại để cho trình biên dịch biết việc dùng kiểu cài đặt một trait cho trước trong một ngữ cảnh cụ thể là an toàn. `Unpin` thông báo cho trình biên dịch rằng một kiểu cho trước _không_ cần duy trì bất kỳ đảm bảo nào về việc giá trị đang xét có thể được di chuyển an toàn hay không.

<!--
  The inline `<code>` in the next block is to allow the inline `<em>` inside it,
  matching what NoStarch does style-wise, and emphasizing within the text here
  that it is something distinct from a normal type.
-->

Giống như với `Send` và `Sync`, trình biên dịch tự động cài đặt `Unpin` cho tất cả các kiểu mà nó có thể chứng minh là an toàn. Một trường hợp đặc biệt, lại tương tự `Send` và `Sync`, là nơi `Unpin` _không_ được cài đặt cho một kiểu. Ký hiệu cho điều này là <code>impl !Unpin for <em>SomeType</em></code>, trong đó <code><em>SomeType</em></code> là tên của một kiểu _cần_ duy trì các đảm bảo đó để an toàn bất cứ khi nào một con trỏ đến kiểu đó được dùng trong một `Pin`.

Nói cách khác, có hai điều cần ghi nhớ về mối quan hệ giữa `Pin` và `Unpin`. Thứ nhất, `Unpin` là trường hợp “bình thường”, và `!Unpin` là trường hợp đặc biệt. Thứ hai, việc một kiểu cài đặt `Unpin` hay `!Unpin` _chỉ_ quan trọng khi bạn đang dùng một con trỏ được pin đến kiểu đó như <code>Pin<&mut <em>SomeType</em>></code>.

Để làm điều đó cụ thể, hãy nghĩ về một `String`: nó có độ dài và các ký tự Unicode tạo nên nó. Chúng ta có thể bọc một `String` trong `Pin`, như trong Hình 17-8. Tuy nhiên, `String` tự động cài đặt `Unpin`, cũng như hầu hết các kiểu khác trong Rust.

<figure>

<img alt="Một hộp có nhãn “Pin” bên trái với một mũi tên đi từ nó đến một hộp có nhãn “String” bên phải. Hộp “String” chứa dữ liệu 5usize, biểu diễn độ dài của chuỗi, và các chữ cái “h”, “e”, “l”, “l” và “o” biểu diễn các ký tự của chuỗi “hello” được lưu trong instance String này. Một hình chữ nhật nét chấm bao quanh hộp “String” và nhãn của nó, nhưng không bao quanh hộp “Pin”." src="img/trpl17-08.svg" class="center" />

<figcaption>Hình 17-8: Ghim một `String`; đường nét chấm cho biết `String` cài đặt trait `Unpin` và do đó không bị ghim</figcaption>

</figure>

Kết quả là, chúng ta có thể làm những việc sẽ bất hợp pháp nếu `String` cài đặt `!Unpin` thay thế, chẳng hạn thay một chuỗi bằng một chuỗi khác tại đúng cùng vị trí trong bộ nhớ như trong Hình 17-9. Điều này không vi phạm hợp đồng `Pin`, vì `String` không có tham chiếu nội bộ nào làm cho việc di chuyển nó không an toàn. Đó chính xác là lý do nó cài đặt `Unpin` thay vì `!Unpin`.

<figure>

<img alt="Cùng dữ liệu chuỗi “hello” từ ví dụ trước, giờ có nhãn “s1” và bị làm mờ. Hộp “Pin” từ ví dụ trước giờ trỏ đến một instance String khác, cái có nhãn “s2”, hợp lệ, có độ dài 7usize, và chứa các ký tự của chuỗi “goodbye”. s2 được bao quanh bởi một hình chữ nhật nét chấm vì nó cũng cài đặt trait Unpin." src="img/trpl17-09.svg" class="center" />

<figcaption>Hình 17-9: Thay `String` bằng một `String` hoàn toàn khác trong bộ nhớ</figcaption>

</figure>

Giờ chúng ta đã biết đủ để hiểu các lỗi được báo cho lời gọi `join_all` đó từ Listing 17-23. Ban đầu chúng ta cố move các future do các khối async tạo ra vào một `Vec<Box<dyn Future<Output = ()>>>`, nhưng như chúng ta đã thấy, các future đó có thể có tham chiếu nội bộ, nên chúng không tự động cài đặt `Unpin`. Một khi chúng ta pin chúng, chúng ta có thể truyền kiểu `Pin` kết quả vào `Vec`, tin chắc rằng dữ liệu bên dưới trong các future sẽ _không_ bị di chuyển. Listing 17-24 cho thấy cách sửa mã bằng cách gọi macro `pin!` ở nơi mỗi trong ba future được định nghĩa và điều chỉnh kiểu trait object.

<Listing number="17-24" caption="Ghim các future để cho phép di chuyển chúng vào vector">

```rust
{{#rustdoc_include ../listings/ch17-async-await/listing-17-24/src/main.rs:here}}
```

</Listing>

Ví dụ này giờ biên dịch và chạy, và chúng ta có thể thêm hoặc bớt future khỏi vector lúc chạy và join tất cả chúng.

`Pin` và `Unpin` chủ yếu quan trọng để xây dựng các thư viện cấp thấp hơn, hoặc khi bạn đang xây dựng chính một runtime, hơn là cho mã Rust hằng ngày. Tuy nhiên, khi bạn thấy các trait này trong thông báo lỗi, giờ bạn sẽ có ý tưởng tốt hơn về cách sửa mã của mình!

> Lưu ý: Sự kết hợp `Pin` và `Unpin` này giúp có thể cài đặt một cách an toàn cả một lớp các kiểu phức tạp trong Rust mà nếu không sẽ thách thức vì chúng tự tham chiếu. Các kiểu yêu cầu `Pin` xuất hiện phổ biến nhất trong Rust async ngày nay, nhưng thỉnh thoảng, bạn có thể thấy chúng trong các ngữ cảnh khác nữa.
>
> Chi tiết cụ thể về cách `Pin` và `Unpin` hoạt động, và các quy tắc chúng bắt buộc phải duy trì, được đề cập rộng rãi trong tài liệu API cho `std::pin`, nên nếu bạn muốn tìm hiểu thêm, đó là nơi tuyệt vời để bắt đầu.
>
> Nếu bạn muốn hiểu mọi thứ hoạt động ở bên dưới chi tiết hơn nữa, hãy xem Chương [2][under-the-hood]<!-- ignore --> và [4][pinning]<!-- ignore --> của [_Asynchronous Programming in Rust_][async-book].

### Trait `Stream` {#the-stream-trait}

Giờ bạn đã nắm sâu hơn về các trait `Future`, `Pin` và `Unpin`, chúng ta có thể chuyển sự chú ý sang trait `Stream`. Như bạn đã học trước đó trong chương, stream tương tự iterator bất đồng bộ. Tuy nhiên, không giống `Iterator` và `Future`, `Stream` không có định nghĩa trong thư viện chuẩn tại thời điểm viết, nhưng _có_ một định nghĩa rất phổ biến từ crate `futures` được dùng khắp hệ sinh thái.

Hãy xem lại các định nghĩa của trait `Iterator` và `Future` trước khi xem một trait `Stream` có thể gộp chúng lại thế nào. Từ `Iterator`, chúng ta có ý tưởng về một chuỗi: phương thức `next` của nó cung cấp một `Option<Self::Item>`. Từ `Future`, chúng ta có ý tưởng về sự sẵn sàng theo thời gian: phương thức `poll` của nó cung cấp một `Poll<Self::Output>`. Để biểu diễn một chuỗi các phần tử trở nên sẵn sàng theo thời gian, chúng ta định nghĩa một trait `Stream` đặt các tính năng đó lại với nhau:

```rust
use std::pin::Pin;
use std::task::{Context, Poll};

trait Stream {
    type Item;

    fn poll_next(
        self: Pin<&mut Self>,
        cx: &mut Context<'_>
    ) -> Poll<Option<Self::Item>>;
}
```

Trait `Stream` định nghĩa một associated type gọi là `Item` cho kiểu của các phần tử do stream tạo ra. Điều này tương tự `Iterator`, nơi có thể có từ không đến nhiều phần tử, và không giống `Future`, nơi luôn có một `Output` đơn, ngay cả khi nó là kiểu unit `()`.

`Stream` cũng định nghĩa một phương thức để lấy các phần tử đó. Chúng ta gọi nó là `poll_next`, để làm rõ rằng nó poll theo cùng cách `Future::poll` làm và tạo ra một chuỗi phần tử theo cùng cách `Iterator::next` làm. Kiểu trả về của nó kết hợp `Poll` với `Option`. Kiểu ngoài là `Poll`, vì nó phải được kiểm tra sự sẵn sàng, giống như một future. Kiểu trong là `Option`, vì nó cần báo hiệu liệu còn thông điệp nào nữa không, giống như một iterator.

Một thứ rất giống định nghĩa này nhiều khả năng sẽ trở thành một phần của thư viện chuẩn của Rust. Trong khi đó, nó là một phần của bộ công cụ của hầu hết các runtime, nên bạn có thể dựa vào nó, và mọi thứ chúng ta đề cập tiếp theo nhìn chung sẽ áp dụng!

Tuy nhiên, trong các ví dụ chúng ta đã thấy ở mục [“Stream: Các Future theo chuỗi”][streams]<!-- ignore -->, chúng ta không dùng `poll_next` _hay_ `Stream`, mà thay vào đó dùng `next` và `StreamExt`. Tất nhiên chúng ta _có thể_ làm việc trực tiếp theo API `poll_next` bằng cách tự viết tay các máy trạng thái `Stream` của riêng mình, giống như chúng ta _có thể_ làm việc với future trực tiếp qua phương thức `poll` của chúng. Tuy nhiên dùng `await` đẹp hơn nhiều, và trait `StreamExt` cung cấp phương thức `next` để chúng ta có thể làm đúng như vậy:

```rust
{{#rustdoc_include ../listings/ch17-async-await/no-listing-stream-ext/src/lib.rs:here}}
```

<!--
TODO: update this if/when tokio/etc. update their MSRV and switch to using async functions
in traits, since the lack thereof is the reason they do not yet have this.
-->

> Lưu ý: Định nghĩa thực tế chúng ta đã dùng trước đó trong chương trông hơi khác so với cái này, vì nó hỗ trợ các phiên bản Rust chưa hỗ trợ dùng hàm async trong trait. Kết quả là, nó trông như sau:
>
> ```rust,ignore
> fn next(&mut self) -> Next<'_, Self> where Self: Unpin;
> ```
>
> Kiểu `Next` đó là một `struct` cài đặt `Future` và cho phép chúng ta đặt tên cho lifetime của tham chiếu đến `self` bằng `Next<'_, Self>`, để `await` có thể hoạt động với phương thức này.

Trait `StreamExt` cũng là nơi chứa tất cả các phương thức thú vị có sẵn để dùng với stream. `StreamExt` được tự động cài đặt cho mọi kiểu cài đặt `Stream`, nhưng các trait này được định nghĩa riêng để cho phép cộng đồng lặp lại trên các API tiện lợi mà không ảnh hưởng đến trait nền tảng.

Trong phiên bản `StreamExt` được dùng trong crate `trpl`, trait không chỉ định nghĩa phương thức `next` mà còn cung cấp một cài đặt mặc định của `next` xử lý đúng các chi tiết gọi `Stream::poll_next`. Điều này nghĩa là ngay cả khi bạn cần viết kiểu dữ liệu streaming của riêng mình, bạn _chỉ_ phải cài đặt `Stream`, và khi đó bất kỳ ai dùng kiểu dữ liệu của bạn có thể dùng `StreamExt` và các phương thức của nó với nó một cách tự động.

Đó là tất cả những gì chúng ta sẽ đề cập về các chi tiết cấp thấp hơn của các trait này. Để kết thúc, hãy xem xét cách future (bao gồm stream), task và thread khớp với nhau!

[message-passing]: ch17-02-concurrency-with-async.md#sending-data-between-two-tasks-using-message-passing
[ch-18]: ch18-00-oop.html
[async-book]: https://rust-lang.github.io/async-book/
[under-the-hood]: https://rust-lang.github.io/async-book/02_execution/01_chapter.html
[pinning]: https://rust-lang.github.io/async-book/04_pinning/01_chapter.html
[first-async]: ch17-01-futures-and-syntax.html#our-first-async-program
[any-number-futures]: ch17-03-more-futures.html#working-with-any-number-of-futures
[streams]: ch17-04-streams.html
