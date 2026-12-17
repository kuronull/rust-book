<!-- Old headings. Do not remove or links may break. -->

<a id="concurrency-with-async"></a>

## Áp dụng đồng thời với Async {#applying-concurrency-with-async}

Trong mục này, chúng ta sẽ áp dụng async cho một số thách thức đồng thời giống những gì chúng ta đã giải quyết bằng thread ở Chương 16. Vì chúng ta đã nói về nhiều ý tưởng chính ở đó, trong mục này chúng ta sẽ tập trung vào những gì khác nhau giữa thread và future.

Trong nhiều trường hợp, các API để làm việc với đồng thời bằng async rất giống với các API dùng thread. Trong các trường hợp khác, chúng cuối cùng khá khác nhau. Ngay cả khi các API _trông_ giống nhau giữa thread và async, chúng thường có hành vi khác nhau—và chúng hầu như luôn có đặc tính hiệu năng khác nhau.

<!-- Old headings. Do not remove or links may break. -->

<a id="counting"></a>

### Tạo một Task mới với `spawn_task` {#creating-a-new-task-with-spawn_task}

Thao tác đầu tiên chúng ta đã giải quyết trong mục [“Tạo một Thread mới với `spawn`”][thread-spawn]<!-- ignore --> ở Chương 16 là đếm lên trên hai thread riêng biệt. Hãy làm tương tự bằng async. Crate `trpl` cung cấp một hàm `spawn_task` trông rất giống API `thread::spawn`, và một hàm `sleep` là phiên bản async của API `thread::sleep`. Chúng ta có thể dùng chúng cùng nhau để cài đặt ví dụ đếm, như trong Listing 17-6.

<Listing number="17-6" caption="Tạo một task mới để in một thứ trong khi task chính in thứ khác" file-name="src/main.rs">

```rust
{{#rustdoc_include ../listings/ch17-async-await/listing-17-06/src/main.rs:all}}
```

</Listing>

Làm điểm xuất phát, chúng ta thiết lập hàm `main` với `trpl::block_on` để hàm cấp cao nhất của chúng ta có thể là async.

> Lưu ý: Từ điểm này trở đi trong chương, mọi ví dụ sẽ bao gồm cùng mã bọc `trpl::block_on` này trong `main`, nên chúng ta thường sẽ bỏ qua nó giống như chúng ta làm với `main`. Hãy nhớ đưa nó vào mã của bạn!

Sau đó chúng ta viết hai vòng lặp trong khối đó, mỗi vòng chứa một lời gọi `trpl::sleep`, chờ nửa giây (500 mili giây) trước khi gửi thông điệp tiếp theo. Chúng ta đặt một vòng lặp trong thân của `trpl::spawn_task` và vòng lặp kia trong một vòng lặp `for` cấp cao nhất. Chúng ta cũng thêm một `await` sau các lời gọi `sleep`.

Mã này hoạt động tương tự cài đặt dựa trên thread—bao gồm cả việc bạn có thể thấy các thông điệp xuất hiện theo thứ tự khác trong terminal của riêng bạn khi chạy nó:

<!-- Not extracting output because changes to this output aren't significant;
the changes are likely to be due to the threads running differently rather than
changes in the compiler -->

```text
hi number 1 from the second task!
hi number 1 from the first task!
hi number 2 from the first task!
hi number 2 from the second task!
hi number 3 from the first task!
hi number 3 from the second task!
hi number 4 from the first task!
hi number 4 from the second task!
hi number 5 from the first task!
```

Phiên bản này dừng ngay khi vòng lặp `for` trong thân khối async chính kết thúc, vì task được tạo bởi `spawn_task` bị tắt khi hàm `main` kết thúc. Nếu bạn muốn nó chạy hết đến khi task hoàn thành, bạn sẽ cần dùng một join handle để chờ task đầu tiên hoàn thành. Với thread, chúng ta dùng phương thức `join` để “chặn” cho đến khi thread chạy xong. Trong Listing 17-7, chúng ta có thể dùng `await` để làm điều tương tự, vì chính task handle là một future. Kiểu `Output` của nó là một `Result`, nên chúng ta cũng unwrap nó sau khi chờ.

<Listing number="17-7" caption="Dùng `await` với một join handle để chạy một task đến khi hoàn thành" file-name="src/main.rs">

```rust
{{#rustdoc_include ../listings/ch17-async-await/listing-17-07/src/main.rs:handle}}
```

</Listing>

Phiên bản cập nhật này chạy cho đến khi _cả hai_ vòng lặp kết thúc:

<!-- Not extracting output because changes to this output aren't significant;
the changes are likely to be due to the threads running differently rather than
changes in the compiler -->

```text
hi number 1 from the second task!
hi number 1 from the first task!
hi number 2 from the first task!
hi number 2 from the second task!
hi number 3 from the first task!
hi number 3 from the second task!
hi number 4 from the first task!
hi number 4 from the second task!
hi number 5 from the first task!
hi number 6 from the first task!
hi number 7 from the first task!
hi number 8 from the first task!
hi number 9 from the first task!
```

Cho đến giờ, có vẻ async và thread cho chúng ta kết quả tương tự, chỉ với cú pháp khác nhau: dùng `await` thay vì gọi `join` trên join handle, và chờ các lời gọi `sleep`.

Khác biệt lớn hơn là chúng ta không cần tạo một thread hệ điều hành khác để làm điều này. Thực tế, chúng ta thậm chí không cần tạo task ở đây. Vì các khối async biên dịch thành các future ẩn danh, chúng ta có thể đặt mỗi vòng lặp trong một khối async và cho runtime chạy cả hai đến khi hoàn thành bằng hàm `trpl::join`.

Trong mục [“Chờ tất cả Thread kết thúc”][join-handles]<!-- ignore --> ở Chương 16, chúng ta đã cho thấy cách dùng phương thức `join` trên kiểu `JoinHandle` được trả về khi bạn gọi `std::thread::spawn`. Hàm `trpl::join` tương tự, nhưng cho future. Khi bạn đưa cho nó hai future, nó tạo ra một future mới duy nhất có đầu ra là một tuple chứa đầu ra của từng future bạn truyền vào khi _cả hai_ hoàn thành. Do đó, trong Listing 17-8, chúng ta dùng `trpl::join` để chờ cả `fut1` và `fut2` kết thúc. Chúng ta _không_ chờ `fut1` và `fut2` mà chờ future mới do `trpl::join` tạo ra. Chúng ta bỏ qua đầu ra, vì nó chỉ là một tuple chứa hai giá trị unit.

<Listing number="17-8" caption="Dùng `trpl::join` để chờ hai future ẩn danh" file-name="src/main.rs">

```rust
{{#rustdoc_include ../listings/ch17-async-await/listing-17-08/src/main.rs:join}}
```

</Listing>

Khi chạy mã này, chúng ta thấy cả hai future chạy đến khi hoàn thành:

<!-- Not extracting output because changes to this output aren't significant;
the changes are likely to be due to the threads running differently rather than
changes in the compiler -->

```text
hi number 1 from the first task!
hi number 1 from the second task!
hi number 2 from the first task!
hi number 2 from the second task!
hi number 3 from the first task!
hi number 3 from the second task!
hi number 4 from the first task!
hi number 4 from the second task!
hi number 5 from the first task!
hi number 6 from the first task!
hi number 7 from the first task!
hi number 8 from the first task!
hi number 9 from the first task!
```

Giờ, bạn sẽ thấy cùng một thứ tự chính xác mỗi lần, rất khác với những gì chúng ta đã thấy với thread và với `trpl::spawn_task` trong Listing 17-7. Đó là vì hàm `trpl::join` là _công bằng (fair)_, nghĩa là nó kiểm tra mỗi future đều đặn như nhau, luân phiên giữa chúng, và không bao giờ để một cái chạy vượt lên nếu cái kia đã sẵn sàng. Với thread, hệ điều hành quyết định thread nào để kiểm tra và cho nó chạy bao lâu. Với Rust async, runtime quyết định task nào để kiểm tra. (Trong thực tế, các chi tiết trở nên phức tạp vì một runtime async có thể dùng thread hệ điều hành bên dưới như một phần của cách nó quản lý đồng thời, nên đảm bảo tính công bằng có thể tốn nhiều công hơn cho một runtime—nhưng vẫn khả thi!) Runtime không bắt buộc phải đảm bảo tính công bằng cho bất kỳ thao tác nào, và chúng thường cung cấp các API khác nhau để cho bạn chọn có muốn tính công bằng hay không.

Hãy thử một số biến thể sau về việc chờ các future và xem chúng làm gì:

- Bỏ khối async quanh một hoặc cả hai vòng lặp.
- Chờ mỗi khối async ngay sau khi định nghĩa nó.
- Chỉ bọc vòng lặp đầu tiên trong một khối async, và chờ future kết quả sau thân của vòng lặp thứ hai.

Để có thêm thử thách, hãy xem bạn có thể tìm ra kết quả sẽ là gì trong mỗi trường hợp _trước khi_ chạy mã không!

<!-- Old headings. Do not remove or links may break. -->

<a id="message-passing"></a>
<a id="counting-up-on-two-tasks-using-message-passing"></a>

### Gửi dữ liệu giữa hai Task bằng truyền thông điệp {#sending-data-between-two-tasks-using-message-passing}

Chia sẻ dữ liệu giữa các future cũng sẽ quen thuộc: chúng ta sẽ lại dùng truyền thông điệp, nhưng lần này với các phiên bản async của các kiểu và hàm. Chúng ta sẽ đi một con đường hơi khác so với mục [“Truyền dữ liệu giữa các Thread bằng truyền thông điệp”][message-passing-threads]<!-- ignore --> ở Chương 16 để minh họa một số khác biệt chính giữa đồng thời dựa trên thread và dựa trên future. Trong Listing 17-9, chúng ta sẽ bắt đầu chỉ với một khối async—_không_ tạo task riêng như chúng ta đã tạo thread riêng.

<Listing number="17-9" caption="Tạo một channel async và gán hai nửa cho `tx` và `rx`" file-name="src/main.rs">

```rust
{{#rustdoc_include ../listings/ch17-async-await/listing-17-09/src/main.rs:channel}}
```

</Listing>

Ở đây, chúng ta dùng `trpl::channel`, một phiên bản async của API channel nhiều bên sản xuất, một bên tiêu thụ mà chúng ta đã dùng với thread ở Chương 16. Phiên bản async của API chỉ khác một chút so với phiên bản dựa trên thread: nó dùng một bộ nhận `rx` khả biến thay vì bất biến, và phương thức `recv` của nó tạo ra một future mà chúng ta cần chờ thay vì tạo giá trị trực tiếp. Giờ chúng ta có thể gửi thông điệp từ bên gửi sang bên nhận. Lưu ý rằng chúng ta không phải tạo thread riêng hay thậm chí một task; chúng ta chỉ cần chờ lời gọi `rx.recv`.

Phương thức đồng bộ `Receiver::recv` trong `std::mpsc::channel` chặn cho đến khi nhận được thông điệp. Phương thức `trpl::Receiver::recv` thì không, vì nó là async. Thay vì chặn, nó trả quyền điều khiển lại cho runtime cho đến khi một thông điệp được nhận hoặc phía gửi của channel đóng. Ngược lại, chúng ta không chờ lời gọi `send`, vì nó không chặn. Nó không cần, vì channel chúng ta đang gửi vào là không giới hạn (unbounded).

> Lưu ý: Vì tất cả mã async này chạy trong một khối async trong lời gọi `trpl::block_on`, mọi thứ bên trong nó có thể tránh chặn. Tuy nhiên, mã _bên ngoài_ nó sẽ chặn chờ hàm `block_on` trả về. Đó là toàn bộ mục đích của hàm `trpl::block_on`: nó cho phép bạn _chọn_ nơi để chặn trên một tập mã async nào đó, và do đó nơi để chuyển đổi giữa mã đồng bộ và mã async.

Hãy lưu ý hai điều về ví dụ này. Thứ nhất, thông điệp sẽ đến ngay lập tức. Thứ hai, dù chúng ta dùng một future ở đây, chưa có đồng thời. Mọi thứ trong listing diễn ra theo tuần tự, giống như khi không có future nào liên quan.

Hãy giải quyết phần đầu tiên bằng cách gửi một loạt thông điệp và ngủ giữa chúng, như trong Listing 17-10.

<!-- We cannot test this one because it never stops! -->

<Listing number="17-10" caption="Gửi và nhận nhiều thông điệp qua channel async và ngủ với một `await` giữa mỗi thông điệp" file-name="src/main.rs">

```rust,ignore
{{#rustdoc_include ../listings/ch17-async-await/listing-17-10/src/main.rs:many-messages}}
```

</Listing>

Ngoài việc gửi các thông điệp, chúng ta cần nhận chúng. Trong trường hợp này, vì chúng ta biết có bao nhiêu thông điệp đến, chúng ta có thể làm điều đó thủ công bằng cách gọi `rx.recv().await` bốn lần. Tuy nhiên, trong thế giới thực, chúng ta thường sẽ chờ một số lượng thông điệp _chưa biết_, nên chúng ta cần tiếp tục chờ cho đến khi xác định không còn thông điệp nào nữa.

Trong Listing 16-10, chúng ta đã dùng vòng lặp `for` để xử lý tất cả các phần tử nhận được từ một channel đồng bộ. Tuy nhiên, Rust chưa có cách dùng vòng lặp `for` với một chuỗi phần tử được _tạo ra bất đồng bộ_, nên chúng ta cần dùng một vòng lặp chúng ta chưa thấy: vòng lặp có điều kiện `while let`. Đây là phiên bản vòng lặp của cấu trúc `if let` chúng ta đã thấy trong mục [“Luồng điều khiển ngắn gọn với `if let` và `let...else`”][if-let]<!-- ignore --> ở Chương 6. Vòng lặp sẽ tiếp tục thực thi chừng nào pattern nó chỉ định tiếp tục khớp với giá trị.

Lời gọi `rx.recv` tạo ra một future, mà chúng ta chờ. Runtime sẽ tạm dừng future cho đến khi nó sẵn sàng. Khi một thông điệp đến, future sẽ phân giải thành `Some(message)` bao nhiêu lần có thông điệp đến. Khi channel đóng, bất kể _có_ thông điệp nào đến hay không, future sẽ thay vào đó phân giải thành `None` để cho biết không còn giá trị nào nữa và do đó chúng ta nên ngừng polling—tức là ngừng chờ.

Vòng lặp `while let` gộp tất cả điều này lại. Nếu kết quả của việc gọi `rx.recv().await` là `Some(message)`, chúng ta có quyền truy cập thông điệp và chúng ta có thể dùng nó trong thân vòng lặp, giống như với `if let`. Nếu kết quả là `None`, vòng lặp kết thúc. Mỗi lần vòng lặp hoàn tất, nó lại gặp điểm await, nên runtime lại tạm dừng nó cho đến khi một thông điệp khác đến.

Mã giờ gửi và nhận thành công tất cả các thông điệp. Đáng tiếc là vẫn còn một vài vấn đề. Một là, các thông điệp không đến theo khoảng cách nửa giây. Chúng đến cùng lúc, 2 giây (2.000 mili giây) sau khi chúng ta bắt đầu chương trình. Hai là, chương trình này cũng không bao giờ thoát! Thay vào đó, nó chờ mãi các thông điệp mới. Bạn sẽ cần tắt nó bằng <kbd>ctrl</kbd>-<kbd>C</kbd>.

#### Mã trong một khối Async thực thi tuyến tính {#code-within-one-async-block-executes-linearly}

Hãy bắt đầu bằng việc xem xét vì sao các thông điệp đến cùng lúc sau toàn bộ độ trễ, thay vì đến với độ trễ giữa mỗi cái. Trong một khối async cho trước, thứ tự các từ khóa `await` xuất hiện trong mã cũng là thứ tự chúng được thực thi khi chương trình chạy.

Chỉ có một khối async trong Listing 17-10, nên mọi thứ trong nó chạy tuyến tính. Vẫn chưa có đồng thời. Tất cả các lời gọi `tx.send` diễn ra, xen kẽ với tất cả các lời gọi `trpl::sleep` và các điểm await liên quan của chúng. Chỉ sau đó vòng lặp `while let` mới được đi qua bất kỳ điểm `await` nào trên các lời gọi `recv`.

Để có hành vi chúng ta muốn, nơi độ trễ ngủ diễn ra giữa mỗi thông điệp, chúng ta cần đặt các thao tác `tx` và `rx` trong các khối async riêng của chúng, như trong Listing 17-11. Khi đó runtime có thể thực thi từng khối riêng biệt bằng `trpl::join`, giống như trong Listing 17-8. Một lần nữa, chúng ta chờ kết quả của lời gọi `trpl::join`, không phải các future riêng lẻ. Nếu chúng ta chờ các future riêng lẻ theo tuần tự, chúng ta sẽ lại quay về một luồng tuần tự—chính xác điều chúng ta đang cố _không_ làm.

<!-- We cannot test this one because it never stops! -->

<Listing number="17-11" caption="Tách `send` và `recv` vào các khối `async` riêng của chúng và chờ các future cho các khối đó" file-name="src/main.rs">

```rust,ignore
{{#rustdoc_include ../listings/ch17-async-await/listing-17-11/src/main.rs:futures}}
```

</Listing>

Với mã cập nhật trong Listing 17-11, các thông điệp được in theo khoảng cách 500 mili giây, thay vì tất cả ào ạt sau 2 giây.

#### Chuyển Ownership vào một khối Async {#moving-ownership-into-an-async-block}

Tuy nhiên chương trình vẫn không bao giờ thoát, vì cách vòng lặp `while let` tương tác với `trpl::join`:

- Future được trả về từ `trpl::join` chỉ hoàn thành khi _cả hai_ future được truyền cho nó đã hoàn thành.
- Future `tx_fut` hoàn thành khi nó ngủ xong sau khi gửi thông điệp cuối cùng trong `vals`.
- Future `rx_fut` sẽ không hoàn thành cho đến khi vòng lặp `while let` kết thúc.
- Vòng lặp `while let` sẽ không kết thúc cho đến khi chờ `rx.recv` tạo ra `None`.
- Chờ `rx.recv` sẽ chỉ trả về `None` khi đầu kia của channel đóng.
- Channel sẽ chỉ đóng nếu chúng ta gọi `rx.close` hoặc khi phía gửi, `tx`, bị drop.
- Chúng ta không gọi `rx.close` ở đâu cả, và `tx` sẽ không bị drop cho đến khi khối async ngoài cùng được truyền cho `trpl::block_on` kết thúc.
- Khối không thể kết thúc vì nó bị chặn chờ `trpl::join` hoàn thành, đưa chúng ta quay lại đầu danh sách này.

Hiện giờ, khối async nơi chúng ta gửi các thông điệp chỉ _mượn_ `tx` vì việc gửi một thông điệp không đòi hỏi ownership, nhưng nếu chúng ta có thể _move_ `tx` vào khối async đó, nó sẽ bị drop khi khối đó kết thúc. Trong mục [“Nắm bắt tham chiếu hoặc chuyển Ownership”][capture-or-move]<!-- ignore --> ở Chương 13, bạn đã học cách dùng từ khóa `move` với closure, và, như đã thảo luận trong mục [“Dùng closure `move` với Thread”][move-threads]<!-- ignore --> ở Chương 16, chúng ta thường cần move dữ liệu vào closure khi làm việc với thread. Cùng động lực cơ bản áp dụng cho các khối async, nên từ khóa `move` hoạt động với các khối async giống như với closure.

Trong Listing 17-12, chúng ta đổi khối dùng để gửi thông điệp từ `async` sang `async move`.

<Listing number="17-12" caption="Một bản sửa đổi của mã từ Listing 17-11 tắt đúng cách khi hoàn thành" file-name="src/main.rs">

```rust
{{#rustdoc_include ../listings/ch17-async-await/listing-17-12/src/main.rs:with-move}}
```

</Listing>

Khi chạy phiên bản _này_ của mã, nó tắt êm sau khi thông điệp cuối cùng được gửi và nhận. Tiếp theo, hãy xem cần đổi gì để gửi dữ liệu từ nhiều hơn một future.

#### Join nhiều Future với macro `join!` {#joining-a-number-of-futures-with-the-join-macro}

Channel async này cũng là một channel nhiều bên sản xuất, nên chúng ta có thể gọi `clone` trên `tx` nếu muốn gửi thông điệp từ nhiều future, như trong Listing 17-13.

<Listing number="17-13" caption="Dùng nhiều bên sản xuất với các khối async" file-name="src/main.rs">

```rust
{{#rustdoc_include ../listings/ch17-async-await/listing-17-13/src/main.rs:here}}
```

</Listing>

Đầu tiên, chúng ta clone `tx`, tạo `tx1` bên ngoài khối async đầu tiên. Chúng ta move `tx1` vào khối đó giống như chúng ta đã làm trước đây với `tx`. Sau đó, chúng ta move `tx` gốc vào một khối async _mới_, nơi chúng ta gửi thêm thông điệp với độ trễ chậm hơn một chút. Chúng ta tình cờ đặt khối async mới này sau khối async để nhận thông điệp, nhưng nó cũng có thể đứng trước. Điểm mấu chốt là thứ tự các future được chờ, không phải thứ tự chúng được tạo.

Cả hai khối async để gửi thông điệp cần là các khối `async move` để cả `tx` và `tx1` đều bị drop khi các khối đó kết thúc. Nếu không, chúng ta sẽ quay lại vòng lặp vô hạn như lúc bắt đầu.

Cuối cùng, chúng ta chuyển từ `trpl::join` sang `trpl::join!` để xử lý future bổ sung: macro `join!` chờ một số lượng tùy ý các future nơi chúng ta biết số lượng future tại thời điểm biên dịch. Chúng ta sẽ thảo luận việc chờ một collection gồm số lượng future chưa biết ở phần sau của chương này.

Giờ chúng ta thấy tất cả các thông điệp từ cả hai future gửi, và vì các future gửi dùng độ trễ hơi khác nhau sau khi gửi, các thông điệp cũng được nhận theo các khoảng đó:

<!-- Not extracting output because changes to this output aren't significant;
the changes are likely to be due to the threads running differently rather than
changes in the compiler -->

```text
received 'hi'
received 'more'
received 'from'
received 'the'
received 'messages'
received 'future'
received 'for'
received 'you'
```

Chúng ta đã khám phá cách dùng truyền thông điệp để gửi dữ liệu giữa các future, cách mã trong một khối async chạy tuần tự, cách move ownership vào một khối async, và cách join nhiều future. Tiếp theo, hãy thảo luận cách thức và lý do bảo runtime rằng nó có thể chuyển sang một task khác.

[thread-spawn]: ch16-01-threads.html#creating-a-new-thread-with-spawn
[join-handles]: ch16-01-threads.html#waiting-for-all-threads-to-finish
[message-passing-threads]: ch16-02-message-passing.html
[if-let]: ch06-03-if-let.html
[capture-or-move]: ch13-01-closures.html#capturing-references-or-moving-ownership
[move-threads]: ch16-01-threads.html#using-move-closures-with-threads
