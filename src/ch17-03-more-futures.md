
<!-- Old headings. Do not remove or links may break. -->

<a id="yielding"></a>

### Nhường quyền điều khiển cho Runtime {#yielding-control-to-the-runtime}

Hãy nhớ từ mục [“Chương trình Async đầu tiên của chúng ta”][async-program]<!-- ignore --> rằng tại mỗi điểm await, Rust cho runtime cơ hội tạm dừng task và chuyển sang một task khác nếu future đang được chờ chưa sẵn sàng. Điều ngược lại cũng đúng: Rust _chỉ_ tạm dừng các khối async và trả quyền điều khiển cho runtime tại một điểm await. Mọi thứ giữa các điểm await là đồng bộ.

Điều đó có nghĩa là nếu bạn làm một loạt công việc trong một khối async mà không có điểm await, future đó sẽ chặn bất kỳ future nào khác tiến bộ. Đôi khi bạn có thể nghe điều này được gọi là một future _bỏ đói (starving)_ các future khác. Trong một số trường hợp, điều đó có thể không phải vấn đề lớn. Tuy nhiên, nếu bạn đang thực hiện một loại thiết lập tốn kém hoặc công việc chạy lâu, hoặc nếu bạn có một future sẽ tiếp tục làm một tác vụ cụ thể vô thời hạn, bạn sẽ cần nghĩ về việc khi nào và ở đâu trả quyền điều khiển cho runtime.

Hãy mô phỏng một thao tác chạy lâu để minh họa vấn đề bỏ đói, rồi khám phá cách giải quyết nó. Listing 17-14 giới thiệu một hàm `slow`.

<Listing number="17-14" caption="Dùng `thread::sleep` để mô phỏng các thao tác chậm" file-name="src/main.rs">

```rust
{{#rustdoc_include ../listings/ch17-async-await/listing-17-14/src/main.rs:slow}}
```

</Listing>

Mã này dùng `std::thread::sleep` thay vì `trpl::sleep` để việc gọi `slow` sẽ chặn thread hiện tại trong một số mili giây. Chúng ta có thể dùng `slow` để đại diện cho các thao tác thực tế vừa chạy lâu vừa chặn.

Trong Listing 17-15, chúng ta dùng `slow` để mô phỏng việc thực hiện loại công việc CPU-bound này trong một cặp future.

<Listing number="17-15" caption="Gọi hàm `slow` để mô phỏng các thao tác chậm" file-name="src/main.rs">

```rust
{{#rustdoc_include ../listings/ch17-async-await/listing-17-15/src/main.rs:slow-futures}}
```

</Listing>

Mỗi future chỉ trả quyền điều khiển cho runtime _sau khi_ thực hiện một loạt thao tác chậm. Nếu chạy mã này, bạn sẽ thấy kết quả này:

<!-- manual-regeneration
cd listings/ch17-async-await/listing-17-15/
cargo run
copy just the output
-->

```text
'a' started.
'a' ran for 30ms
'a' ran for 10ms
'a' ran for 20ms
'b' started.
'b' ran for 75ms
'b' ran for 10ms
'b' ran for 15ms
'b' ran for 350ms
'a' finished.
```

Như với Listing 17-5 nơi chúng ta dùng `trpl::select` để cho các future lấy hai URL đua nhau, `select` vẫn kết thúc ngay khi `a` xong. Tuy nhiên, không có sự xen kẽ giữa các lời gọi `slow` trong hai future. Future `a` làm toàn bộ công việc của nó cho đến khi `trpl::sleep` được chờ, rồi future `b` làm toàn bộ công việc của nó cho đến khi lời gọi `trpl::sleep` của chính nó được chờ, và cuối cùng future `a` hoàn thành. Để cho phép cả hai future tiến bộ giữa các tác vụ chậm của chúng, chúng ta cần các điểm await để có thể trả quyền điều khiển cho runtime. Điều đó nghĩa là chúng ta cần thứ gì đó có thể chờ!

Chúng ta đã có thể thấy kiểu bàn giao này diễn ra trong Listing 17-15: nếu chúng ta bỏ `trpl::sleep` ở cuối future `a`, nó sẽ hoàn thành mà future `b` _hoàn toàn không_ chạy. Hãy thử dùng hàm `trpl::sleep` làm điểm xuất phát để cho các thao tác luân phiên tiến bộ, như trong Listing 17-16.

<Listing number="17-16" caption="Dùng `trpl::sleep` để cho các thao tác luân phiên tiến bộ" file-name="src/main.rs">

```rust
{{#rustdoc_include ../listings/ch17-async-await/listing-17-16/src/main.rs:here}}
```

</Listing>

Chúng ta đã thêm các lời gọi `trpl::sleep` với các điểm await giữa mỗi lời gọi `slow`. Giờ công việc của hai future được xen kẽ:

<!-- manual-regeneration
cd listings/ch17-async-await/listing-17-16
cargo run
copy just the output
-->

```text
'a' started.
'a' ran for 30ms
'b' started.
'b' ran for 75ms
'a' ran for 10ms
'b' ran for 10ms
'a' ran for 20ms
'b' ran for 15ms
'a' finished.
```

Future `a` vẫn chạy một lúc trước khi trao quyền điều khiển cho `b`, vì nó gọi `slow` trước khi từng gọi `trpl::sleep`, nhưng sau đó các future hoán đổi qua lại mỗi khi một trong chúng gặp một điểm await. Trong trường hợp này, chúng ta đã làm điều đó sau mỗi lời gọi `slow`, nhưng chúng ta có thể chia nhỏ công việc theo bất kỳ cách nào hợp lý nhất với chúng ta.

Tuy nhiên, chúng ta không thực sự muốn _ngủ_ ở đây: chúng ta muốn tiến bộ nhanh nhất có thể. Chúng ta chỉ cần trả lại quyền điều khiển cho runtime. Chúng ta có thể làm điều đó trực tiếp, dùng hàm `trpl::yield_now`. Trong Listing 17-17, chúng ta thay tất cả các lời gọi `trpl::sleep` đó bằng `trpl::yield_now`.

<Listing number="17-17" caption="Dùng `yield_now` để cho các thao tác luân phiên tiến bộ" file-name="src/main.rs">

```rust
{{#rustdoc_include ../listings/ch17-async-await/listing-17-17/src/main.rs:yields}}
```

</Listing>

Mã này vừa rõ ràng hơn về ý định thực sự vừa có thể nhanh hơn đáng kể so với dùng `sleep`, vì các bộ hẹn giờ như cái mà `sleep` dùng thường có giới hạn về độ chi tiết của chúng. Ví dụ, phiên bản `sleep` chúng ta đang dùng sẽ luôn ngủ ít nhất một mili giây, ngay cả khi chúng ta truyền cho nó một `Duration` là một nano giây. Một lần nữa, máy tính hiện đại _nhanh_: chúng có thể làm rất nhiều trong một mili giây!

Điều này nghĩa là async có thể hữu ích ngay cả với các tác vụ compute-bound, tùy vào chương trình của bạn còn đang làm gì khác, vì nó cung cấp một công cụ hữu ích để cấu trúc mối quan hệ giữa các phần khác nhau của chương trình (nhưng với chi phí overhead của máy trạng thái async). Đây là một dạng _đa nhiệm hợp tác (cooperative multitasking)_, nơi mỗi future có quyền xác định khi nào nó trao quyền điều khiển thông qua các điểm await. Do đó mỗi future cũng có trách nhiệm tránh chặn quá lâu. Trong một số hệ điều hành nhúng dựa trên Rust, đây là loại đa nhiệm _duy nhất_!

Trong mã thực tế, bạn thường sẽ không xen kẽ các lời gọi hàm với các điểm await trên mọi dòng, tất nhiên. Dù việc nhường quyền điều khiển theo cách này tương đối rẻ, nó không miễn phí. Trong nhiều trường hợp, cố chia nhỏ một tác vụ compute-bound có thể làm nó chậm đáng kể, nên đôi khi tốt hơn cho hiệu năng _tổng thể_ là để một thao tác chặn ngắn gọn. Hãy luôn đo lường để xem các nút thắt cổ chai hiệu năng thực sự của mã bạn là gì. Tuy nhiên, động lực nền tảng là quan trọng cần ghi nhớ, nếu bạn _đang_ thấy nhiều công việc diễn ra tuần tự mà bạn mong đợi diễn ra đồng thời!

### Xây dựng các Abstraction Async của riêng chúng ta {#building-our-own-async-abstractions}

Chúng ta cũng có thể kết hợp các future với nhau để tạo các mẫu mới. Ví dụ, chúng ta có thể xây dựng một hàm `timeout` bằng các khối xây dựng async chúng ta đã có. Khi xong, kết quả sẽ là một khối xây dựng khác mà chúng ta có thể dùng để tạo thêm các abstraction async nữa.

Listing 17-18 cho thấy chúng ta mong đợi `timeout` này hoạt động thế nào với một future chậm.

<Listing number="17-18" caption="Dùng `timeout` mà chúng ta tưởng tượng để chạy một thao tác chậm với giới hạn thời gian" file-name="src/main.rs">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch17-async-await/listing-17-18/src/main.rs:here}}
```

</Listing>

Hãy cài đặt nó! Để bắt đầu, hãy nghĩ về API của `timeout`:

- Bản thân nó cần là một hàm async để chúng ta có thể chờ nó.
- Tham số đầu tiên của nó nên là một future để chạy. Chúng ta có thể làm nó generic để cho phép nó hoạt động với bất kỳ future nào.
- Tham số thứ hai của nó sẽ là thời gian tối đa để chờ. Nếu chúng ta dùng `Duration`, điều đó sẽ giúp dễ truyền sang `trpl::sleep`.
- Nó nên trả về một `Result`. Nếu future hoàn thành thành công, `Result` sẽ là `Ok` với giá trị do future tạo ra. Nếu timeout hết trước, `Result` sẽ là `Err` với khoảng thời gian mà timeout đã chờ.

Listing 17-19 cho thấy khai báo này.

<!-- This is not tested because it intentionally does not compile. -->

<Listing number="17-19" caption="Định nghĩa chữ ký của `timeout`" file-name="src/main.rs">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch17-async-await/listing-17-19/src/main.rs:declaration}}
```

</Listing>

Điều đó thỏa mãn các mục tiêu của chúng ta về kiểu. Giờ hãy nghĩ về _hành vi_ chúng ta cần: chúng ta muốn cho future được truyền vào đua với khoảng thời gian. Chúng ta có thể dùng `trpl::sleep` để tạo một future bộ hẹn giờ từ khoảng thời gian, và dùng `trpl::select` để chạy bộ hẹn giờ đó với future mà người gọi truyền vào.

Trong Listing 17-20, chúng ta cài đặt `timeout` bằng cách match trên kết quả của việc chờ `trpl::select`.

<Listing number="17-20" caption="Định nghĩa `timeout` bằng `select` và `sleep`" file-name="src/main.rs">

```rust
{{#rustdoc_include ../listings/ch17-async-await/listing-17-20/src/main.rs:implementation}}
```

</Listing>

Cài đặt của `trpl::select` không công bằng: nó luôn poll các đối số theo thứ tự chúng được truyền vào (các cài đặt `select` khác sẽ chọn ngẫu nhiên đối số nào để poll trước). Do đó, chúng ta truyền `future_to_try` cho `select` trước để nó có cơ hội hoàn thành ngay cả khi `max_time` là một khoảng rất ngắn. Nếu `future_to_try` kết thúc trước, `select` sẽ trả về `Left` với đầu ra từ `future_to_try`. Nếu `timer` kết thúc trước, `select` sẽ trả về `Right` với đầu ra của bộ hẹn giờ là `()`.

Nếu `future_to_try` thành công và chúng ta nhận `Left(output)`, chúng ta trả về `Ok(output)`. Nếu bộ hẹn giờ ngủ hết thay vì vậy và chúng ta nhận `Right(())`, chúng ta bỏ qua `()` bằng `_` và trả về `Err(max_time)` thay thế.

Vậy là chúng ta có một `timeout` hoạt động được xây từ hai trợ giúp async khác. Nếu chạy mã, nó sẽ in chế độ lỗi sau timeout:

```text
Failed after 2 seconds
```

Vì future kết hợp được với các future khác, bạn có thể xây dựng các công cụ thực sự mạnh mẽ bằng các khối xây dựng async nhỏ hơn. Ví dụ, bạn có thể dùng cùng cách tiếp cận này để kết hợp timeout với thử lại (retry), và đến lượt dùng chúng với các thao tác như lời gọi mạng (chẳng hạn những cái trong Listing 17-5).

Trong thực tế, bạn thường sẽ làm việc trực tiếp với `async` và `await`, và thứ yếu là với các hàm như `select` và các macro như macro `join!` để kiểm soát cách các future ngoài cùng được thực thi.

Giờ chúng ta đã thấy một số cách làm việc với nhiều future cùng lúc. Tiếp theo, chúng ta sẽ xem cách làm việc với nhiều future theo một chuỗi theo thời gian bằng _stream_.

[async-program]: ch17-01-futures-and-syntax.html#our-first-async-program
