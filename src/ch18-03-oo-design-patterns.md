## Cài đặt một mẫu thiết kế hướng đối tượng {#implementing-an-object-oriented-design-pattern}

_Mẫu trạng thái (state pattern)_ là một mẫu thiết kế hướng đối tượng. Điểm cốt lõi của mẫu là chúng ta định nghĩa một tập các trạng thái mà một giá trị có thể có bên trong. Các trạng thái được biểu diễn bởi một tập _đối tượng trạng thái (state object)_, và hành vi của giá trị thay đổi dựa trên trạng thái của nó. Chúng ta sẽ làm qua một ví dụ về một struct bài đăng blog có một trường để giữ trạng thái của nó, sẽ là một đối tượng trạng thái từ tập “draft” (bản nháp), “review” (đang duyệt) hoặc “published” (đã xuất bản).

Các đối tượng trạng thái chia sẻ chức năng: trong Rust, tất nhiên, chúng ta dùng struct và trait thay vì đối tượng và kế thừa. Mỗi đối tượng trạng thái chịu trách nhiệm về hành vi của riêng nó và về việc chi phối khi nào nó nên chuyển sang một trạng thái khác. Giá trị giữ một đối tượng trạng thái không biết gì về hành vi khác nhau của các trạng thái hay khi nào chuyển đổi giữa các trạng thái.

Ưu điểm của việc dùng mẫu trạng thái là, khi các yêu cầu nghiệp vụ của chương trình thay đổi, chúng ta sẽ không cần đổi mã của giá trị giữ trạng thái hoặc mã dùng giá trị đó. Chúng ta sẽ chỉ cần cập nhật mã bên trong một trong các đối tượng trạng thái để đổi quy tắc của nó hoặc có thể thêm nhiều đối tượng trạng thái hơn.

Trước tiên, chúng ta sẽ cài đặt mẫu trạng thái theo cách hướng đối tượng truyền thống hơn. Sau đó, chúng ta sẽ dùng một cách tiếp cận tự nhiên hơn một chút trong Rust. Hãy bắt đầu cài đặt dần một quy trình bài đăng blog bằng mẫu trạng thái.

Chức năng cuối cùng sẽ trông như sau:

1. Một bài đăng blog bắt đầu là một bản nháp rỗng.
1. Khi bản nháp xong, một yêu cầu duyệt bài đăng được đưa ra.
1. Khi bài đăng được chấp thuận, nó được xuất bản.
1. Chỉ các bài đăng blog đã xuất bản mới trả về nội dung để in để các bài đăng chưa được chấp thuận không thể vô tình bị xuất bản.

Bất kỳ thay đổi nào khác cố thực hiện trên một bài đăng sẽ không có tác dụng. Ví dụ, nếu chúng ta cố chấp thuận một bài đăng blog bản nháp trước khi yêu cầu duyệt, bài đăng nên vẫn là một bản nháp chưa xuất bản.

<!-- Old headings. Do not remove or links may break. -->

<a id="a-traditional-object-oriented-attempt"></a>

### Thử phong cách hướng đối tượng truyền thống {#attempting-traditional-object-oriented-style}

Có vô số cách để cấu trúc mã giải quyết cùng một vấn đề, mỗi cách có các đánh đổi khác nhau. Cài đặt trong mục này thiên về phong cách hướng đối tượng truyền thống hơn, có thể viết được trong Rust, nhưng không tận dụng một số điểm mạnh của Rust. Sau đó, chúng ta sẽ minh họa một giải pháp khác vẫn dùng mẫu thiết kế hướng đối tượng nhưng được cấu trúc theo cách có thể trông kém quen thuộc hơn với các lập trình viên có kinh nghiệm hướng đối tượng. Chúng ta sẽ so sánh hai giải pháp để trải nghiệm các đánh đổi của việc thiết kế mã Rust khác với mã ở các ngôn ngữ khác.

Listing 18-11 cho thấy quy trình này dưới dạng mã: đây là một ví dụ sử dụng API chúng ta sẽ cài đặt trong một library crate tên `blog`. Mã này chưa biên dịch được vì chúng ta chưa cài đặt crate `blog`.

<Listing number="18-11" file-name="src/main.rs" caption="Mã minh họa hành vi mong muốn chúng ta muốn crate `blog` của mình có">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch18-oop/listing-18-11/src/main.rs:all}}
```

</Listing>

Chúng ta muốn cho phép người dùng tạo một bài đăng blog bản nháp mới bằng `Post::new`. Chúng ta muốn cho phép thêm văn bản vào bài đăng blog. Nếu chúng ta cố lấy nội dung của bài đăng ngay lập tức, trước khi được chấp thuận, chúng ta không nên nhận được văn bản nào vì bài đăng vẫn là bản nháp. Chúng ta đã thêm `assert_eq!` trong mã cho mục đích minh họa. Một unit test xuất sắc cho việc này sẽ là khẳng định rằng một bài đăng blog bản nháp trả về một chuỗi rỗng từ phương thức `content`, nhưng chúng ta sẽ không viết kiểm thử cho ví dụ này.

Tiếp theo, chúng ta muốn cho phép một yêu cầu duyệt bài đăng, và chúng ta muốn `content` trả về một chuỗi rỗng trong khi chờ duyệt. Khi bài đăng nhận được sự chấp thuận, nó nên được xuất bản, nghĩa là văn bản của bài đăng sẽ được trả về khi `content` được gọi.

Lưu ý rằng kiểu duy nhất chúng ta tương tác từ crate là kiểu `Post`. Kiểu này sẽ dùng mẫu trạng thái và sẽ giữ một giá trị sẽ là một trong ba đối tượng trạng thái biểu diễn các trạng thái khác nhau mà một bài đăng có thể ở—bản nháp, đang duyệt, hoặc đã xuất bản. Việc chuyển từ trạng thái này sang trạng thái khác sẽ được quản lý nội bộ trong kiểu `Post`. Các trạng thái thay đổi để đáp ứng các phương thức được người dùng thư viện của chúng ta gọi trên instance `Post`, nhưng họ không phải quản lý các thay đổi trạng thái trực tiếp. Ngoài ra, người dùng không thể mắc lỗi với các trạng thái, chẳng hạn xuất bản một bài đăng trước khi nó được duyệt.

<!-- Old headings. Do not remove or links may break. -->

<a id="defining-post-and-creating-a-new-instance-in-the-draft-state"></a>

#### Định nghĩa `Post` và tạo một instance mới {#defining-post-and-creating-a-new-instance}

Hãy bắt đầu cài đặt thư viện! Chúng ta biết cần một struct `Post` public chứa một số nội dung, nên chúng ta sẽ bắt đầu với định nghĩa struct và một hàm `new` public liên kết để tạo một instance của `Post`, như trong Listing 18-12. Chúng ta cũng sẽ tạo một trait `State` private sẽ định nghĩa hành vi mà tất cả các đối tượng trạng thái của một `Post` phải có.

Sau đó, `Post` sẽ giữ một trait object `Box<dyn State>` bên trong một `Option<T>` trong một trường private tên `state` để giữ đối tượng trạng thái. Bạn sẽ thấy vì sao `Option<T>` là cần thiết ngay sau đây.

<Listing number="18-12" file-name="src/lib.rs" caption="Định nghĩa một struct `Post` và một hàm `new` tạo một instance `Post` mới, một trait `State`, và một struct `Draft`">

```rust,noplayground
{{#rustdoc_include ../listings/ch18-oop/listing-18-12/src/lib.rs}}
```

</Listing>

Trait `State` định nghĩa hành vi được chia sẻ bởi các trạng thái bài đăng khác nhau. Các đối tượng trạng thái là `Draft`, `PendingReview` và `Published`, và tất cả chúng sẽ cài đặt trait `State`. Hiện giờ, trait chưa có phương thức nào, và chúng ta sẽ bắt đầu bằng cách chỉ định nghĩa trạng thái `Draft` vì đó là trạng thái chúng ta muốn một bài đăng bắt đầu.

Khi chúng ta tạo một `Post` mới, chúng ta đặt trường `state` của nó thành một giá trị `Some` chứa một `Box`. `Box` này trỏ đến một instance mới của struct `Draft`. Điều này đảm bảo rằng bất cứ khi nào chúng ta tạo một instance mới của `Post`, nó sẽ bắt đầu là một bản nháp. Vì trường `state` của `Post` là private, không có cách nào để tạo một `Post` ở bất kỳ trạng thái nào khác! Trong hàm `Post::new`, chúng ta đặt trường `content` thành một `String` mới, rỗng.

#### Lưu văn bản của nội dung bài đăng {#storing-the-text-of-the-post-content}

Chúng ta đã thấy trong Listing 18-11 rằng chúng ta muốn có thể gọi một phương thức tên `add_text` và truyền cho nó một `&str` sau đó được thêm làm nội dung văn bản của bài đăng blog. Chúng ta cài đặt điều này dưới dạng một phương thức, thay vì phơi bày trường `content` là `pub`, để sau này chúng ta có thể cài đặt một phương thức sẽ kiểm soát cách dữ liệu của trường `content` được đọc. Phương thức `add_text` khá đơn giản, nên hãy thêm cài đặt trong Listing 18-13 vào khối `impl Post`.

<Listing number="18-13" file-name="src/lib.rs" caption="Cài đặt phương thức `add_text` để thêm văn bản vào `content` của một bài đăng">

```rust,noplayground
{{#rustdoc_include ../listings/ch18-oop/listing-18-13/src/lib.rs:here}}
```

</Listing>

Phương thức `add_text` nhận một tham chiếu khả biến đến `self` vì chúng ta đang thay đổi instance `Post` mà chúng ta đang gọi `add_text` trên đó. Sau đó chúng ta gọi `push_str` trên `String` trong `content` và truyền đối số `text` để thêm vào `content` đã lưu. Hành vi này không phụ thuộc vào trạng thái mà bài đăng đang ở, nên nó không phải là một phần của mẫu trạng thái. Phương thức `add_text` hoàn toàn không tương tác với trường `state`, nhưng nó là một phần của hành vi chúng ta muốn hỗ trợ.

<!-- Old headings. Do not remove or links may break. -->

<a id="ensuring-the-content-of-a-draft-post-is-empty"></a>

#### Đảm bảo nội dung của bài đăng bản nháp là rỗng {#ensuring-that-the-content-of-a-draft-post-is-empty}

Ngay cả sau khi chúng ta đã gọi `add_text` và thêm một số nội dung vào bài đăng, chúng ta vẫn muốn phương thức `content` trả về một string slice rỗng vì bài đăng vẫn ở trạng thái bản nháp, như `assert_eq!` đầu tiên trong Listing 18-11 cho thấy. Hiện giờ, hãy cài đặt phương thức `content` bằng thứ đơn giản nhất sẽ đáp ứng yêu cầu này: luôn trả về một string slice rỗng. Chúng ta sẽ đổi điều này sau khi cài đặt khả năng đổi trạng thái của một bài đăng để nó có thể được xuất bản. Cho đến giờ, bài đăng chỉ có thể ở trạng thái bản nháp, nên nội dung bài đăng luôn nên rỗng. Listing 18-14 cho thấy cài đặt giữ chỗ này.

<Listing number="18-14" file-name="src/lib.rs" caption="Thêm một cài đặt giữ chỗ cho phương thức `content` trên `Post` luôn trả về một string slice rỗng">

```rust,noplayground
{{#rustdoc_include ../listings/ch18-oop/listing-18-14/src/lib.rs:here}}
```

</Listing>

Với phương thức `content` được thêm này, mọi thứ trong Listing 18-11 cho đến `assert_eq!` đầu tiên hoạt động như dự định.

<!-- Old headings. Do not remove or links may break. -->

<a id="requesting-a-review-of-the-post-changes-its-state"></a>
<a id="requesting-a-review-changes-the-posts-state"></a>

#### Yêu cầu duyệt, làm thay đổi trạng thái của bài đăng {#requesting-a-review-which-changes-the-posts-state}

Tiếp theo, chúng ta cần thêm chức năng yêu cầu duyệt một bài đăng, nên đổi trạng thái của nó từ `Draft` sang `PendingReview`. Listing 18-15 cho thấy mã này.

<Listing number="18-15" file-name="src/lib.rs" caption="Cài đặt các phương thức `request_review` trên `Post` và trait `State`">

```rust,noplayground
{{#rustdoc_include ../listings/ch18-oop/listing-18-15/src/lib.rs:here}}
```

</Listing>

Chúng ta cho `Post` một phương thức public tên `request_review` sẽ nhận một tham chiếu khả biến đến `self`. Sau đó, chúng ta gọi một phương thức `request_review` nội bộ trên trạng thái hiện tại của `Post`, và phương thức `request_review` thứ hai này tiêu thụ trạng thái hiện tại và trả về một trạng thái mới.

Chúng ta thêm phương thức `request_review` vào trait `State`; tất cả các kiểu cài đặt trait giờ sẽ cần cài đặt phương thức `request_review`. Lưu ý rằng thay vì có `self`, `&self` hoặc `&mut self` làm tham số đầu tiên của phương thức, chúng ta có `self: Box<Self>`. Cú pháp này nghĩa là phương thức chỉ hợp lệ khi được gọi trên một `Box` giữ kiểu đó. Cú pháp này nhận ownership của `Box<Self>`, vô hiệu hóa trạng thái cũ để giá trị trạng thái của `Post` có thể biến đổi thành một trạng thái mới.

Để tiêu thụ trạng thái cũ, phương thức `request_review` cần nhận ownership của giá trị trạng thái. Đây là nơi `Option` trong trường `state` của `Post` xuất hiện: chúng ta gọi phương thức `take` để lấy giá trị `Some` ra khỏi trường `state` và để lại một `None` ở chỗ của nó vì Rust không cho phép chúng ta có các trường chưa được điền trong struct. Điều này cho phép chúng ta move giá trị `state` ra khỏi `Post` thay vì mượn nó. Sau đó, chúng ta sẽ đặt giá trị `state` của bài đăng thành kết quả của thao tác này.

Chúng ta cần đặt `state` thành `None` tạm thời thay vì đặt nó trực tiếp bằng mã như `self.state = self.state.request_review();` để có ownership của giá trị `state`. Điều này đảm bảo rằng `Post` không thể dùng giá trị `state` cũ sau khi chúng ta đã biến đổi nó thành một trạng thái mới.

Phương thức `request_review` trên `Draft` trả về một instance mới, được box của một struct `PendingReview` mới, biểu diễn trạng thái khi một bài đăng đang chờ duyệt. Struct `PendingReview` cũng cài đặt phương thức `request_review` nhưng không thực hiện bất kỳ biến đổi nào. Thay vào đó, nó trả về chính nó vì khi chúng ta yêu cầu duyệt một bài đăng đã ở trạng thái `PendingReview`, nó nên giữ ở trạng thái `PendingReview`.

Giờ chúng ta có thể bắt đầu thấy các ưu điểm của mẫu trạng thái: phương thức `request_review` trên `Post` giống nhau bất kể giá trị `state` của nó. Mỗi trạng thái chịu trách nhiệm về quy tắc của riêng nó.

Chúng ta sẽ để nguyên phương thức `content` trên `Post`, trả về một string slice rỗng. Giờ chúng ta có thể có một `Post` ở trạng thái `PendingReview` cũng như ở trạng thái `Draft`, nhưng chúng ta muốn cùng hành vi ở trạng thái `PendingReview`. Listing 18-11 giờ hoạt động đến lời gọi `assert_eq!` thứ hai!

<!-- Old headings. Do not remove or links may break. -->

<a id="adding-the-approve-method-that-changes-the-behavior-of-content"></a>
<a id="adding-approve-to-change-the-behavior-of-content"></a>

#### Thêm `approve` để đổi hành vi của `content` {#adding-approve-to-change-contents-behavior}

Phương thức `approve` sẽ tương tự phương thức `request_review`: nó sẽ đặt `state` thành giá trị mà trạng thái hiện tại nói rằng nó nên có khi trạng thái đó được chấp thuận, như trong Listing 18-16.

<Listing number="18-16" file-name="src/lib.rs" caption="Cài đặt phương thức `approve` trên `Post` và trait `State`">

```rust,noplayground
{{#rustdoc_include ../listings/ch18-oop/listing-18-16/src/lib.rs:here}}
```

</Listing>

Chúng ta thêm phương thức `approve` vào trait `State` và thêm một struct mới cài đặt `State`, trạng thái `Published`.

Tương tự cách `request_review` trên `PendingReview` hoạt động, nếu chúng ta gọi phương thức `approve` trên một `Draft`, nó sẽ không có tác dụng vì `approve` sẽ trả về `self`. Khi chúng ta gọi `approve` trên `PendingReview`, nó trả về một instance mới, được box của struct `Published`. Struct `Published` cài đặt trait `State`, và với cả phương thức `request_review` và phương thức `approve`, nó trả về chính nó vì bài đăng nên giữ ở trạng thái `Published` trong những trường hợp đó.

Giờ chúng ta cần cập nhật phương thức `content` trên `Post`. Chúng ta muốn giá trị trả về từ `content` phụ thuộc vào trạng thái hiện tại của `Post`, nên chúng ta sẽ để `Post` ủy quyền (delegate) cho một phương thức `content` được định nghĩa trên `state` của nó, như trong Listing 18-17.

<Listing number="18-17" file-name="src/lib.rs" caption="Cập nhật phương thức `content` trên `Post` để ủy quyền cho một phương thức `content` trên `State`">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch18-oop/listing-18-17/src/lib.rs:here}}
```

</Listing>

Vì mục tiêu là giữ tất cả các quy tắc này bên trong các struct cài đặt `State`, chúng ta gọi một phương thức `content` trên giá trị trong `state` và truyền instance bài đăng (tức là `self`) làm đối số. Sau đó, chúng ta trả về giá trị được trả về từ việc dùng phương thức `content` trên giá trị `state`.

Chúng ta gọi phương thức `as_ref` trên `Option` vì chúng ta muốn một tham chiếu đến giá trị bên trong `Option` thay vì ownership của giá trị. Vì `state` là một `Option<Box<dyn State>>`, khi chúng ta gọi `as_ref`, một `Option<&Box<dyn State>>` được trả về. Nếu chúng ta không gọi `as_ref`, chúng ta sẽ nhận một lỗi vì chúng ta không thể move `state` ra khỏi `&self` được mượn của tham số hàm.

Sau đó chúng ta gọi phương thức `unwrap`, mà chúng ta biết sẽ không bao giờ panic vì chúng ta biết các phương thức trên `Post` đảm bảo rằng `state` sẽ luôn chứa một giá trị `Some` khi các phương thức đó hoàn tất. Đây là một trong những trường hợp chúng ta đã nói đến trong mục [“Khi bạn có nhiều thông tin hơn trình biên dịch”][more-info-than-rustc]<!-- ignore --> của Chương 9 khi chúng ta biết một giá trị `None` là không bao giờ có thể, dù trình biên dịch không thể hiểu điều đó.

Đến đây, khi chúng ta gọi `content` trên `&Box<dyn State>`, deref coercion sẽ có hiệu lực trên `&` và `Box` để phương thức `content` cuối cùng sẽ được gọi trên kiểu cài đặt trait `State`. Điều đó nghĩa là chúng ta cần thêm `content` vào định nghĩa trait `State`, và đó là nơi chúng ta sẽ đặt logic cho nội dung cần trả về tùy theo trạng thái chúng ta có, như trong Listing 18-18.

<Listing number="18-18" file-name="src/lib.rs" caption="Thêm phương thức `content` vào trait `State`">

```rust,noplayground
{{#rustdoc_include ../listings/ch18-oop/listing-18-18/src/lib.rs:here}}
```

</Listing>

Chúng ta thêm một cài đặt mặc định cho phương thức `content` trả về một string slice rỗng. Điều đó nghĩa là chúng ta không cần cài đặt `content` trên các struct `Draft` và `PendingReview`. Struct `Published` sẽ ghi đè phương thức `content` và trả về giá trị trong `post.content`. Dù tiện lợi, việc có phương thức `content` trên `State` xác định nội dung của `Post` làm mờ ranh giới giữa trách nhiệm của `State` và trách nhiệm của `Post`.

Lưu ý rằng chúng ta cần chú thích lifetime trên phương thức này, như chúng ta đã thảo luận ở Chương 10. Chúng ta đang nhận một tham chiếu đến một `post` làm đối số và trả về một tham chiếu đến một phần của `post` đó, nên lifetime của tham chiếu được trả về liên quan đến lifetime của đối số `post`.

Và chúng ta xong rồi—toàn bộ Listing 18-11 giờ hoạt động! Chúng ta đã cài đặt mẫu trạng thái với các quy tắc của quy trình bài đăng blog. Logic liên quan đến các quy tắc nằm trong các đối tượng trạng thái thay vì rải rác khắp `Post`.

> ### Tại sao không dùng Enum?
>
> Bạn có thể đã thắc mắc vì sao chúng ta không dùng một enum với các trạng thái bài đăng khả dĩ khác nhau làm variant. Đó chắc chắn là một giải pháp khả thi; hãy thử và so sánh kết quả cuối cùng để xem bạn thích cái nào hơn! Một nhược điểm của việc dùng enum là mọi nơi kiểm tra giá trị của enum sẽ cần một biểu thức `match` hoặc tương tự để xử lý mọi variant khả dĩ. Điều này có thể lặp lại nhiều hơn giải pháp trait object này.

<!-- Old headings. Do not remove or links may break. -->

<a id="trade-offs-of-the-state-pattern"></a>

#### Đánh giá mẫu trạng thái {#evaluating-the-state-pattern}

Chúng ta đã cho thấy Rust có khả năng cài đặt mẫu trạng thái hướng đối tượng để đóng gói các loại hành vi khác nhau mà một bài đăng nên có ở mỗi trạng thái. Các phương thức trên `Post` không biết gì về các hành vi khác nhau. Nhờ cách chúng ta tổ chức mã, chúng ta chỉ phải xem ở một nơi để biết các cách khác nhau mà một bài đăng đã xuất bản có thể hoạt động: cài đặt của trait `State` trên struct `Published`.

Nếu chúng ta tạo một cài đặt thay thế không dùng mẫu trạng thái, chúng ta có thể thay vào đó dùng các biểu thức `match` trong các phương thức trên `Post` hoặc thậm chí trong mã `main` kiểm tra trạng thái của bài đăng và thay đổi hành vi ở những nơi đó. Điều đó nghĩa là chúng ta sẽ phải xem ở nhiều nơi để hiểu tất cả các hệ quả của việc một bài đăng ở trạng thái đã xuất bản.

Với mẫu trạng thái, các phương thức `Post` và các nơi chúng ta dùng `Post` không cần biểu thức `match`, và để thêm một trạng thái mới, chúng ta chỉ cần thêm một struct mới và cài đặt các phương thức trait trên struct đó ở một nơi.

Cài đặt dùng mẫu trạng thái dễ mở rộng để thêm nhiều chức năng hơn. Để thấy sự đơn giản của việc bảo trì mã dùng mẫu trạng thái, hãy thử một vài gợi ý sau:

- Thêm một phương thức `reject` đổi trạng thái của bài đăng từ `PendingReview` trở lại `Draft`.
- Yêu cầu hai lần gọi `approve` trước khi trạng thái có thể được đổi thành `Published`.
- Chỉ cho phép người dùng thêm nội dung văn bản khi một bài đăng ở trạng thái `Draft`. Gợi ý: để đối tượng trạng thái chịu trách nhiệm về những gì có thể thay đổi của nội dung nhưng không chịu trách nhiệm sửa đổi `Post`.

Một nhược điểm của mẫu trạng thái là, vì các trạng thái cài đặt các chuyển đổi giữa các trạng thái, một số trạng thái bị ghép nối với nhau. Nếu chúng ta thêm một trạng thái khác giữa `PendingReview` và `Published`, chẳng hạn `Scheduled`, chúng ta sẽ phải đổi mã trong `PendingReview` để chuyển sang `Scheduled` thay thế. Sẽ ít công hơn nếu `PendingReview` không cần thay đổi khi thêm một trạng thái mới, nhưng điều đó nghĩa là chuyển sang một mẫu thiết kế khác.

Một nhược điểm khác là chúng ta đã nhân đôi một số logic. Để loại bỏ một phần sự trùng lặp, chúng ta có thể thử tạo các cài đặt mặc định cho các phương thức `request_review` và `approve` trên trait `State` trả về `self`. Tuy nhiên, điều này sẽ không hoạt động: khi dùng `State` như một trait object, trait không biết chính xác `self` cụ thể sẽ là gì, nên kiểu trả về không được biết tại thời điểm biên dịch. (Đây là một trong các quy tắc dyn compatibility đã đề cập trước đó.)

Sự trùng lặp khác bao gồm các cài đặt tương tự của các phương thức `request_review` và `approve` trên `Post`. Cả hai phương thức dùng `Option::take` với trường `state` của `Post`, và nếu `state` là `Some`, chúng ủy quyền cho cài đặt của giá trị được bọc của cùng phương thức và đặt giá trị mới của trường `state` thành kết quả. Nếu chúng ta có nhiều phương thức trên `Post` theo mẫu này, chúng ta có thể cân nhắc định nghĩa một macro để loại bỏ sự lặp lại (xem mục [“Macro”][macros]<!-- ignore --> ở Chương 20).

Bằng cách cài đặt mẫu trạng thái chính xác như nó được định nghĩa cho các ngôn ngữ hướng đối tượng, chúng ta không tận dụng đầy đủ các điểm mạnh của Rust như có thể. Hãy xem một số thay đổi chúng ta có thể thực hiện với crate `blog` có thể biến các trạng thái và chuyển đổi không hợp lệ thành lỗi lúc biên dịch.

### Mã hóa trạng thái và hành vi thành các Kiểu {#encoding-states-and-behavior-as-types}

Chúng tôi sẽ cho bạn thấy cách suy nghĩ lại mẫu trạng thái để có một tập đánh đổi khác. Thay vì đóng gói hoàn toàn các trạng thái và chuyển đổi để mã bên ngoài không biết gì về chúng, chúng ta sẽ mã hóa các trạng thái thành các kiểu khác nhau. Do đó, hệ thống kiểm tra kiểu của Rust sẽ ngăn chặn các nỗ lực dùng bài đăng bản nháp ở nơi chỉ cho phép bài đăng đã xuất bản bằng cách đưa ra lỗi trình biên dịch.

Hãy xét phần đầu của `main` trong Listing 18-11:

<Listing file-name="src/main.rs">

```rust,ignore
{{#rustdoc_include ../listings/ch18-oop/listing-18-11/src/main.rs:here}}
```

</Listing>

Chúng ta vẫn cho phép tạo các bài đăng mới ở trạng thái bản nháp bằng `Post::new` và khả năng thêm văn bản vào nội dung bài đăng. Nhưng thay vì có một phương thức `content` trên một bài đăng bản nháp trả về một chuỗi rỗng, chúng ta sẽ làm sao cho các bài đăng bản nháp hoàn toàn không có phương thức `content`. Nhờ vậy, nếu chúng ta cố lấy nội dung của một bài đăng bản nháp, chúng ta sẽ nhận một lỗi trình biên dịch cho biết phương thức không tồn tại. Kết quả là, chúng ta không thể vô tình hiển thị nội dung bài đăng bản nháp trong production vì mã đó thậm chí sẽ không biên dịch được. Listing 18-19 cho thấy định nghĩa của một struct `Post` và một struct `DraftPost`, cũng như các phương thức trên mỗi struct.

<Listing number="18-19" file-name="src/lib.rs" caption="Một `Post` có phương thức `content` và một `DraftPost` không có phương thức `content`">

```rust,noplayground
{{#rustdoc_include ../listings/ch18-oop/listing-18-19/src/lib.rs}}
```

</Listing>

Cả hai struct `Post` và `DraftPost` đều có một trường `content` private lưu văn bản bài đăng blog. Các struct không còn có trường `state` vì chúng ta đang chuyển việc mã hóa trạng thái sang các kiểu của các struct. Struct `Post` sẽ biểu diễn một bài đăng đã xuất bản, và nó có một phương thức `content` trả về `content`.

Chúng ta vẫn có một hàm `Post::new`, nhưng thay vì trả về một instance của `Post`, nó trả về một instance của `DraftPost`. Vì `content` là private và không có hàm nào trả về `Post`, hiện không thể tạo một instance của `Post`.

Struct `DraftPost` có một phương thức `add_text`, nên chúng ta có thể thêm văn bản vào `content` như trước, nhưng lưu ý rằng `DraftPost` không có phương thức `content` được định nghĩa! Vì vậy giờ chương trình đảm bảo rằng tất cả bài đăng bắt đầu là bài đăng bản nháp, và các bài đăng bản nháp không có nội dung của chúng sẵn sàng để hiển thị. Bất kỳ nỗ lực lách các ràng buộc này sẽ dẫn đến lỗi trình biên dịch.

<!-- Old headings. Do not remove or links may break. -->

<a id="implementing-transitions-as-transformations-into-different-types"></a>

Vậy, làm sao chúng ta có một bài đăng đã xuất bản? Chúng ta muốn thực thi quy tắc rằng một bài đăng bản nháp phải được duyệt và chấp thuận trước khi nó có thể được xuất bản. Một bài đăng ở trạng thái đang chờ duyệt vẫn không nên hiển thị bất kỳ nội dung nào. Hãy cài đặt các ràng buộc này bằng cách thêm một struct khác, `PendingReviewPost`, định nghĩa phương thức `request_review` trên `DraftPost` để trả về một `PendingReviewPost` và định nghĩa một phương thức `approve` trên `PendingReviewPost` để trả về một `Post`, như trong Listing 18-20.

<Listing number="18-20" file-name="src/lib.rs" caption="Một `PendingReviewPost` được tạo bằng cách gọi `request_review` trên `DraftPost` và một phương thức `approve` biến một `PendingReviewPost` thành một `Post` đã xuất bản">

```rust,noplayground
{{#rustdoc_include ../listings/ch18-oop/listing-18-20/src/lib.rs:here}}
```

</Listing>

Các phương thức `request_review` và `approve` nhận ownership của `self`, do đó tiêu thụ các instance `DraftPost` và `PendingReviewPost` và biến đổi chúng lần lượt thành một `PendingReviewPost` và một `Post` đã xuất bản. Nhờ vậy, chúng ta sẽ không có instance `DraftPost` nào còn sót lại sau khi chúng ta đã gọi `request_review` trên chúng, và cứ thế. Struct `PendingReviewPost` không có phương thức `content` được định nghĩa trên nó, nên cố đọc nội dung của nó dẫn đến lỗi trình biên dịch, như với `DraftPost`. Vì cách duy nhất để có một instance `Post` đã xuất bản có phương thức `content` được định nghĩa là gọi phương thức `approve` trên một `PendingReviewPost`, và cách duy nhất để có một `PendingReviewPost` là gọi phương thức `request_review` trên một `DraftPost`, chúng ta giờ đã mã hóa quy trình bài đăng blog vào hệ thống kiểu.

Nhưng chúng ta cũng phải thực hiện một số thay đổi nhỏ với `main`. Các phương thức `request_review` và `approve` trả về các instance mới thay vì sửa đổi struct chúng được gọi trên đó, nên chúng ta cần thêm nhiều phép gán che khuất `let post =` để lưu các instance được trả về. Chúng ta cũng không thể có các khẳng định về nội dung của bài đăng bản nháp và đang chờ duyệt là chuỗi rỗng, cũng không cần chúng: chúng ta không thể biên dịch mã cố dùng nội dung của các bài đăng ở những trạng thái đó nữa. Mã cập nhật trong `main` được trình bày trong Listing 18-21.

<Listing number="18-21" file-name="src/main.rs" caption="Các sửa đổi với `main` để dùng cài đặt mới của quy trình bài đăng blog">

```rust,ignore
{{#rustdoc_include ../listings/ch18-oop/listing-18-21/src/main.rs}}
```

</Listing>

Những thay đổi chúng ta cần thực hiện với `main` để gán lại `post` nghĩa là cài đặt này không còn hoàn toàn tuân theo mẫu trạng thái hướng đối tượng: các chuyển đổi giữa các trạng thái không còn được đóng gói hoàn toàn trong cài đặt `Post`. Tuy nhiên, lợi ích của chúng ta là các trạng thái không hợp lệ giờ là bất khả thi nhờ hệ thống kiểu và việc kiểm tra kiểu diễn ra tại thời điểm biên dịch! Điều này đảm bảo rằng một số lỗi nhất định, chẳng hạn hiển thị nội dung của một bài đăng chưa xuất bản, sẽ được phát hiện trước khi chúng lên đến production.

Hãy thử các nhiệm vụ được gợi ý ở đầu mục này trên crate `blog` như nó đang có sau Listing 18-21 để xem bạn nghĩ gì về thiết kế của phiên bản mã này. Lưu ý rằng một số nhiệm vụ có thể đã được hoàn thành trong thiết kế này.

Chúng ta đã thấy rằng dù Rust có khả năng cài đặt các mẫu thiết kế hướng đối tượng, các mẫu khác, chẳng hạn mã hóa trạng thái vào hệ thống kiểu, cũng có sẵn trong Rust. Các mẫu này có các đánh đổi khác nhau. Dù bạn có thể rất quen thuộc với các mẫu hướng đối tượng, suy nghĩ lại vấn đề để tận dụng các tính năng của Rust có thể mang lại lợi ích, chẳng hạn ngăn chặn một số lỗi lúc biên dịch. Các mẫu hướng đối tượng sẽ không phải lúc nào cũng là giải pháp tốt nhất trong Rust do một số tính năng, như ownership, mà các ngôn ngữ hướng đối tượng không có.

## Tóm tắt {#summary}

Bất kể bạn có nghĩ Rust là một ngôn ngữ hướng đối tượng hay không sau khi đọc chương này, giờ bạn biết rằng bạn có thể dùng trait object để có một số tính năng hướng đối tượng trong Rust. Dynamic dispatch có thể cho mã của bạn một chút linh hoạt để đổi lấy một chút hiệu năng lúc chạy. Bạn có thể dùng sự linh hoạt này để cài đặt các mẫu hướng đối tượng có thể giúp ích cho khả năng bảo trì của mã. Rust cũng có các tính năng khác, như ownership, mà các ngôn ngữ hướng đối tượng không có. Một mẫu hướng đối tượng sẽ không phải lúc nào cũng là cách tốt nhất để tận dụng các điểm mạnh của Rust, nhưng nó là một lựa chọn có sẵn.

Tiếp theo, chúng ta sẽ xem pattern, một tính năng khác của Rust cho phép nhiều sự linh hoạt. Chúng ta đã xem chúng ngắn gọn xuyên suốt cuốn sách nhưng chưa thấy toàn bộ khả năng của chúng. Bắt đầu thôi!

[more-info-than-rustc]: ch09-03-to-panic-or-not-to-panic.html#cases-in-which-you-have-more-information-than-the-compiler
[macros]: ch20-05-macros.html#macros
