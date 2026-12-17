## Đồng thời với trạng thái chia sẻ {#shared-state-concurrency}

Truyền thông điệp là một cách tốt để xử lý đồng thời, nhưng không phải cách duy nhất. Một phương pháp khác là để nhiều thread truy cập cùng dữ liệu chia sẻ. Hãy xem lại phần này của khẩu hiệu từ tài liệu ngôn ngữ Go: “Đừng giao tiếp bằng cách chia sẻ bộ nhớ.”

Giao tiếp bằng cách chia sẻ bộ nhớ sẽ trông thế nào? Ngoài ra, vì sao những người ủng hộ truyền thông điệp lại cảnh báo không nên chia sẻ bộ nhớ?

Theo một cách nào đó, channel trong bất kỳ ngôn ngữ lập trình nào cũng tương tự ownership đơn vì một khi bạn chuyển một giá trị xuống một channel, bạn không nên dùng giá trị đó nữa. Đồng thời bộ nhớ chia sẻ giống như nhiều ownership: nhiều thread có thể truy cập cùng một vị trí bộ nhớ tại cùng một thời điểm. Như bạn đã thấy ở Chương 15, nơi con trỏ thông minh làm cho nhiều ownership trở nên khả thi, nhiều ownership có thể thêm độ phức tạp vì các owner khác nhau này cần được quản lý. Hệ thống kiểu và các quy tắc ownership của Rust hỗ trợ rất nhiều trong việc làm cho việc quản lý này đúng. Để làm ví dụ, hãy xem mutex, một trong những nguyên thủy đồng thời phổ biến hơn cho bộ nhớ chia sẻ.

<!-- Old headings. Do not remove or links may break. -->

<a id="using-mutexes-to-allow-access-to-data-from-one-thread-at-a-time"></a>

### Kiểm soát truy cập bằng Mutex {#controlling-access-with-mutexes}

_Mutex_ là viết tắt của _mutual exclusion_ (loại trừ lẫn nhau), nghĩa là một mutex chỉ cho phép một thread truy cập một số dữ liệu tại bất kỳ thời điểm nào. Để truy cập dữ liệu trong một mutex, một thread trước tiên phải báo hiệu rằng nó muốn truy cập bằng cách xin lấy lock của mutex. _Lock_ là một cấu trúc dữ liệu là một phần của mutex theo dõi ai hiện có quyền truy cập độc quyền vào dữ liệu. Do đó, mutex được mô tả là _bảo vệ (guarding)_ dữ liệu nó giữ thông qua hệ thống khóa.

Mutex nổi tiếng là khó dùng vì bạn phải nhớ hai quy tắc:

1. Bạn phải cố lấy lock trước khi dùng dữ liệu.
2. Khi bạn dùng xong dữ liệu mà mutex bảo vệ, bạn phải mở khóa dữ liệu để các thread khác có thể lấy lock.

Với một phép ẩn dụ thực tế cho mutex, hãy tưởng tượng một buổi thảo luận bàn tròn tại một hội nghị chỉ có một micro. Trước khi một diễn giả có thể nói, họ phải xin hoặc ra hiệu rằng họ muốn dùng micro. Khi họ có micro, họ có thể nói bao lâu tùy ý rồi đưa micro cho diễn giả tiếp theo yêu cầu phát biểu. Nếu một diễn giả quên đưa micro đi khi họ dùng xong, không ai khác có thể nói. Nếu việc quản lý micro chia sẻ đi sai, buổi thảo luận sẽ không diễn ra như kế hoạch!

Quản lý mutex có thể cực kỳ khó để làm đúng, đó là lý do nhiều người nhiệt tình với channel. Tuy nhiên, nhờ hệ thống kiểu và các quy tắc ownership của Rust, bạn không thể khóa và mở khóa sai.

#### API của `Mutex<T>` {#the-api-of-mutex}

Là ví dụ về cách dùng mutex, hãy bắt đầu bằng việc dùng một mutex trong ngữ cảnh đơn luồng, như trong Listing 16-12.

<Listing number="16-12" file-name="src/main.rs" caption="Khám phá API của `Mutex<T>` trong ngữ cảnh đơn luồng cho đơn giản">

```rust
{{#rustdoc_include ../listings/ch16-fearless-concurrency/listing-16-12/src/main.rs}}
```

</Listing>

Như với nhiều kiểu, chúng ta tạo một `Mutex<T>` bằng hàm liên kết `new`. Để truy cập dữ liệu bên trong mutex, chúng ta dùng phương thức `lock` để lấy lock. Lời gọi này sẽ chặn thread hiện tại để nó không thể làm bất kỳ công việc nào cho đến khi đến lượt chúng ta có lock.

Lời gọi `lock` sẽ thất bại nếu một thread khác đang giữ lock bị panic. Trong trường hợp đó, sẽ không ai có thể lấy được lock, nên chúng ta đã chọn `unwrap` và để thread này panic nếu chúng ta ở trong tình huống đó.

Sau khi đã lấy lock, chúng ta có thể đối xử với giá trị trả về, tên `num` trong trường hợp này, như một tham chiếu khả biến đến dữ liệu bên trong. Hệ thống kiểu đảm bảo rằng chúng ta lấy lock trước khi dùng giá trị trong `m`. Kiểu của `m` là `Mutex<i32>`, không phải `i32`, nên chúng ta _phải_ gọi `lock` để có thể dùng giá trị `i32`. Chúng ta không thể quên; hệ thống kiểu sẽ không cho chúng ta truy cập `i32` bên trong nếu không.

Lời gọi `lock` trả về một kiểu gọi là `MutexGuard`, được bọc trong một `LockResult` mà chúng ta đã xử lý bằng lời gọi `unwrap`. Kiểu `MutexGuard` cài đặt `Deref` để trỏ đến dữ liệu bên trong của chúng ta; kiểu này cũng có một cài đặt `Drop` tự động giải phóng lock khi một `MutexGuard` đi ra khỏi phạm vi, điều xảy ra ở cuối phạm vi bên trong. Kết quả là, chúng ta không có nguy cơ quên giải phóng lock và chặn mutex khỏi việc được các thread khác dùng vì việc giải phóng lock diễn ra tự động.

Sau khi drop lock, chúng ta có thể in giá trị mutex và thấy rằng chúng ta đã có thể đổi `i32` bên trong thành `6`.

<!-- Old headings. Do not remove or links may break. -->

<a id="sharing-a-mutext-between-multiple-threads"></a>

#### Truy cập chia sẻ vào `Mutex<T>` {#shared-access-to-mutex}

Giờ hãy thử chia sẻ một giá trị giữa nhiều thread bằng `Mutex<T>`. Chúng ta sẽ khởi động 10 thread và cho mỗi thread tăng một giá trị đếm lên 1, để bộ đếm đi từ 0 đến 10. Ví dụ trong Listing 16-13 sẽ có một lỗi trình biên dịch, và chúng ta sẽ dùng lỗi đó để tìm hiểu thêm về cách dùng `Mutex<T>` và cách Rust giúp chúng ta dùng nó đúng.

<Listing number="16-13" file-name="src/main.rs" caption="Mười thread, mỗi thread tăng một bộ đếm được bảo vệ bởi một `Mutex<T>`">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch16-fearless-concurrency/listing-16-13/src/main.rs}}
```

</Listing>

Chúng ta tạo một biến `counter` để chứa một `i32` bên trong một `Mutex<T>`, như chúng ta đã làm trong Listing 16-12. Tiếp theo, chúng ta tạo 10 thread bằng cách lặp qua một range các số. Chúng ta dùng `thread::spawn` và đưa cho tất cả các thread cùng một closure: một closure move bộ đếm vào thread, lấy lock trên `Mutex<T>` bằng cách gọi phương thức `lock`, rồi cộng 1 vào giá trị trong mutex. Khi một thread chạy xong closure của nó, `num` sẽ đi ra khỏi phạm vi và giải phóng lock để một thread khác có thể lấy nó.

Trong thread chính, chúng ta thu thập tất cả các join handle. Sau đó, như chúng ta đã làm trong Listing 16-2, chúng ta gọi `join` trên từng handle để đảm bảo tất cả các thread kết thúc. Tại thời điểm đó, thread chính sẽ lấy lock và in kết quả của chương trình này.

Chúng ta đã gợi ý rằng ví dụ này sẽ không biên dịch được. Giờ hãy tìm hiểu vì sao!

```console
{{#include ../listings/ch16-fearless-concurrency/listing-16-13/output.txt}}
```

Thông báo lỗi nói rằng giá trị `counter` đã bị move trong lần lặp trước của vòng lặp. Rust đang cho chúng ta biết rằng chúng ta không thể move ownership của lock `counter` vào nhiều thread. Hãy sửa lỗi trình biên dịch bằng phương pháp nhiều ownership mà chúng ta đã thảo luận ở Chương 15.

#### Nhiều Ownership với nhiều Thread {#multiple-ownership-with-multiple-threads}

Ở Chương 15, chúng ta đã đưa một giá trị cho nhiều owner bằng cách dùng con trỏ thông minh `Rc<T>` để tạo một giá trị đếm tham chiếu. Hãy làm tương tự ở đây và xem điều gì xảy ra. Chúng ta sẽ bọc `Mutex<T>` trong `Rc<T>` trong Listing 16-14 và clone `Rc<T>` trước khi move ownership sang thread.

<Listing number="16-14" file-name="src/main.rs" caption="Cố dùng `Rc<T>` để cho phép nhiều thread sở hữu `Mutex<T>`">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch16-fearless-concurrency/listing-16-14/src/main.rs}}
```

</Listing>

Một lần nữa, chúng ta biên dịch và nhận... các lỗi khác! Trình biên dịch đang dạy chúng ta rất nhiều:

```console
{{#include ../listings/ch16-fearless-concurrency/listing-16-14/output.txt}}
```

Chà, thông báo lỗi đó rất dài dòng! Đây là phần quan trọng cần tập trung: `` `Rc<Mutex<i32>>` cannot be sent between threads safely ``. Trình biên dịch cũng cho chúng ta biết lý do: `` the trait `Send` is not implemented for `Rc<Mutex<i32>>` ``. Chúng ta sẽ nói về `Send` ở mục tiếp theo: nó là một trong các trait đảm bảo rằng các kiểu chúng ta dùng với thread được dự định dùng trong các tình huống đồng thời.

Đáng tiếc là `Rc<T>` không an toàn để chia sẻ giữa các thread. Khi `Rc<T>` quản lý số đếm tham chiếu, nó cộng vào số đếm cho mỗi lời gọi `clone` và trừ khỏi số đếm khi mỗi bản clone bị drop. Nhưng nó không dùng bất kỳ nguyên thủy đồng thời nào để đảm bảo rằng các thay đổi đối với số đếm không thể bị một thread khác ngắt quãng. Điều này có thể dẫn đến số đếm sai—các lỗi tinh vi có thể dẫn đến rò rỉ bộ nhớ hoặc một giá trị bị drop trước khi chúng ta dùng xong. Thứ chúng ta cần là một kiểu giống hệt `Rc<T>`, nhưng thực hiện các thay đổi đối với số đếm tham chiếu theo cách an toàn luồng.

#### Đếm tham chiếu nguyên tử với `Arc<T>` {#atomic-reference-counting-with-arc}

May mắn là `Arc<T>` _là_ một kiểu giống `Rc<T>` an toàn để dùng trong các tình huống đồng thời. Chữ _a_ là viết tắt của _atomic_ (nguyên tử), nghĩa là nó là một kiểu _đếm tham chiếu nguyên tử_. Atomic là một loại nguyên thủy đồng thời bổ sung mà chúng ta sẽ không đề cập chi tiết ở đây: xem tài liệu thư viện chuẩn cho [`std::sync::atomic`][atomic]<!-- ignore --> để biết thêm chi tiết. Hiện giờ, bạn chỉ cần biết rằng atomic hoạt động như các kiểu nguyên thủy nhưng an toàn để chia sẻ giữa các thread.

Khi đó bạn có thể thắc mắc vì sao không phải mọi kiểu nguyên thủy đều là atomic và vì sao các kiểu thư viện chuẩn không được cài đặt để dùng `Arc<T>` theo mặc định. Lý do là an toàn luồng đi kèm một hình phạt hiệu năng mà bạn chỉ muốn trả khi thực sự cần. Nếu bạn chỉ thực hiện các thao tác trên giá trị trong một thread đơn, mã của bạn có thể chạy nhanh hơn nếu nó không phải thực thi các đảm bảo mà atomic cung cấp.

Hãy quay lại ví dụ của chúng ta: `Arc<T>` và `Rc<T>` có cùng API, nên chúng ta sửa chương trình bằng cách đổi dòng `use`, lời gọi `new` và lời gọi `clone`. Mã trong Listing 16-15 cuối cùng sẽ biên dịch và chạy.

<Listing number="16-15" file-name="src/main.rs" caption="Dùng một `Arc<T>` để bọc `Mutex<T>` để có thể chia sẻ ownership giữa nhiều thread">

```rust
{{#rustdoc_include ../listings/ch16-fearless-concurrency/listing-16-15/src/main.rs}}
```

</Listing>

Mã này sẽ in ra như sau:

<!-- Not extracting output because changes to this output aren't significant;
the changes are likely to be due to the threads running differently rather than
changes in the compiler -->

```text
Result: 10
```

Chúng ta đã làm được! Chúng ta đã đếm từ 0 đến 10, có vẻ không ấn tượng lắm, nhưng nó đã dạy chúng ta rất nhiều về `Mutex<T>` và an toàn luồng. Bạn cũng có thể dùng cấu trúc của chương trình này để thực hiện các thao tác phức tạp hơn chỉ là tăng một bộ đếm. Dùng chiến lược này, bạn có thể chia một phép tính thành các phần độc lập, chia các phần đó giữa các thread, rồi dùng một `Mutex<T>` để mỗi thread cập nhật kết quả cuối cùng với phần của nó.

Lưu ý rằng nếu bạn đang thực hiện các thao tác số học đơn giản, có các kiểu đơn giản hơn các kiểu `Mutex<T>` được cung cấp bởi [module `std::sync::atomic` của thư viện chuẩn][atomic]<!-- ignore -->. Các kiểu này cung cấp truy cập nguyên tử, đồng thời, an toàn đến các kiểu nguyên thủy. Chúng ta chọn dùng `Mutex<T>` với một kiểu nguyên thủy cho ví dụ này để có thể tập trung vào cách `Mutex<T>` hoạt động.

<!-- Old headings. Do not remove or links may break. -->

<a id="similarities-between-refcelltrct-and-mutextarct"></a>

### So sánh `RefCell<T>`/`Rc<T>` và `Mutex<T>`/`Arc<T>` {#comparing-refcellrc-and-mutexarc}

Bạn có thể đã nhận thấy rằng `counter` là bất biến nhưng chúng ta có thể lấy một tham chiếu khả biến đến giá trị bên trong nó; điều này nghĩa là `Mutex<T>` cung cấp interior mutability, như họ `Cell`. Cũng như chúng ta đã dùng `RefCell<T>` ở Chương 15 để cho phép chúng ta thay đổi nội dung bên trong một `Rc<T>`, chúng ta dùng `Mutex<T>` để thay đổi nội dung bên trong một `Arc<T>`.

Một chi tiết khác cần lưu ý là Rust không thể bảo vệ bạn khỏi mọi loại lỗi logic khi bạn dùng `Mutex<T>`. Hãy nhớ từ Chương 15 rằng dùng `Rc<T>` đi kèm rủi ro tạo vòng tham chiếu, nơi hai giá trị `Rc<T>` tham chiếu lẫn nhau, gây rò rỉ bộ nhớ. Tương tự, `Mutex<T>` đi kèm rủi ro tạo _deadlock_. Chúng xảy ra khi một thao tác cần khóa hai tài nguyên và hai thread mỗi thread đã lấy một trong các lock, khiến chúng chờ nhau mãi mãi. Nếu bạn quan tâm đến deadlock, hãy thử tạo một chương trình Rust có deadlock; sau đó, nghiên cứu các chiến lược giảm thiểu deadlock cho mutex trong bất kỳ ngôn ngữ nào và thử cài đặt chúng trong Rust. Tài liệu API thư viện chuẩn cho `Mutex<T>` và `MutexGuard` cung cấp thông tin hữu ích.

Chúng ta sẽ kết thúc chương này bằng cách nói về các trait `Send` và `Sync` và cách chúng ta có thể dùng chúng với các kiểu tùy chỉnh.

[atomic]: ../std/sync/atomic/index.html
