## Cải thiện dự án I/O của chúng ta {#improving-our-io-project}

Với kiến thức mới này về iterator, chúng ta có thể cải thiện dự án I/O ở Chương 12 bằng cách dùng iterator để làm một số chỗ trong mã rõ ràng và ngắn gọn hơn. Hãy xem iterator có thể cải thiện cài đặt hàm `Config::build` và hàm `search` của chúng ta như thế nào.

### Loại bỏ một `clone` bằng Iterator {#removing-a-clone-using-an-iterator}

Trong Listing 12-6, chúng ta đã thêm mã nhận một slice các giá trị `String` và tạo một instance của struct `Config` bằng cách đánh chỉ mục vào slice và clone các giá trị, cho phép struct `Config` sở hữu các giá trị đó. Trong Listing 13-17, chúng ta đã tái hiện cài đặt của hàm `Config::build` như nó đã có trong Listing 12-23.

<Listing number="13-17" file-name="src/main.rs" caption="Tái hiện hàm `Config::build` từ Listing 12-23">

```rust,ignore
{{#rustdoc_include ../listings/ch13-functional-features/listing-12-23-reproduced/src/main.rs:ch13}}
```

</Listing>

Vào lúc đó, chúng ta đã nói đừng lo về các lời gọi `clone` kém hiệu quả vì chúng ta sẽ loại bỏ chúng trong tương lai. Giờ chính là lúc đó!

Chúng ta cần `clone` ở đây vì chúng ta có một slice với các phần tử `String` trong tham số `args`, nhưng hàm `build` không sở hữu `args`. Để trả về ownership của một instance `Config`, chúng ta phải clone các giá trị từ các trường `query` và `file_path` của `Config` để instance `Config` có thể sở hữu các giá trị của nó.

Với kiến thức mới về iterator, chúng ta có thể đổi hàm `build` để nhận ownership của một iterator làm đối số thay vì mượn một slice. Chúng ta sẽ dùng chức năng iterator thay vì mã kiểm tra độ dài của slice và đánh chỉ mục vào các vị trí cụ thể. Điều này sẽ làm rõ hàm `Config::build` đang làm gì vì iterator sẽ truy cập các giá trị.

Một khi `Config::build` nhận ownership của iterator và ngừng dùng các thao tác đánh chỉ mục có mượn, chúng ta có thể move các giá trị `String` từ iterator vào `Config` thay vì gọi `clone` và tạo một lần cấp phát mới.

#### Dùng trực tiếp Iterator được trả về {#using-the-returned-iterator-directly}

Hãy mở file _src/main.rs_ của dự án I/O của bạn, nó sẽ trông như sau:

<span class="filename">Tên file: src/main.rs</span>

```rust,ignore
{{#rustdoc_include ../listings/ch13-functional-features/listing-12-24-reproduced/src/main.rs:ch13}}
```

Trước tiên chúng ta sẽ đổi phần đầu của hàm `main` mà chúng ta có trong Listing 12-24 thành mã trong Listing 13-18, lần này dùng một iterator. Mã này sẽ không biên dịch được cho đến khi chúng ta cũng cập nhật `Config::build`.

<Listing number="13-18" file-name="src/main.rs" caption="Truyền giá trị trả về của `env::args` cho `Config::build`">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch13-functional-features/listing-13-18/src/main.rs:here}}
```

</Listing>

Hàm `env::args` trả về một iterator! Thay vì thu thập các giá trị iterator vào một vector rồi truyền một slice cho `Config::build`, giờ chúng ta truyền ownership của iterator được trả về từ `env::args` trực tiếp cho `Config::build`.

Tiếp theo, chúng ta cần cập nhật định nghĩa của `Config::build`. Hãy đổi chữ ký của `Config::build` để trông như Listing 13-19. Mã này vẫn sẽ không biên dịch được, vì chúng ta cần cập nhật thân hàm.

<Listing number="13-19" file-name="src/main.rs" caption="Cập nhật chữ ký của `Config::build` để mong đợi một iterator">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch13-functional-features/listing-13-19/src/main.rs:here}}
```

</Listing>

Tài liệu thư viện chuẩn cho hàm `env::args` cho thấy kiểu của iterator mà nó trả về là `std::env::Args`, và kiểu đó cài đặt trait `Iterator` và trả về các giá trị `String`.

Chúng ta đã cập nhật chữ ký của hàm `Config::build` để tham số `args` có một kiểu generic với các trait bound `impl Iterator<Item = String>` thay vì `&[String]`. Cách dùng cú pháp `impl Trait` mà chúng ta đã thảo luận trong mục [“Dùng Trait làm tham số”][impl-trait]<!-- ignore --> của Chương 10 nghĩa là `args` có thể là bất kỳ kiểu nào cài đặt trait `Iterator` và trả về các phần tử `String`.

Vì chúng ta đang nhận ownership của `args` và chúng ta sẽ thay đổi `args` bằng cách lặp qua nó, chúng ta có thể thêm từ khóa `mut` vào phần chỉ định của tham số `args` để làm nó khả biến.

<!-- Old headings. Do not remove or links may break. -->

<a id="using-iterator-trait-methods-instead-of-indexing"></a>

#### Dùng các phương thức của Trait `Iterator` {#using-iterator-trait-methods}

Tiếp theo, chúng ta sẽ sửa thân của `Config::build`. Vì `args` cài đặt trait `Iterator`, chúng ta biết có thể gọi phương thức `next` trên nó! Listing 13-20 cập nhật mã từ Listing 12-23 để dùng phương thức `next`.

<Listing number="13-20" file-name="src/main.rs" caption="Đổi thân của `Config::build` để dùng các phương thức iterator">

```rust,ignore,noplayground
{{#rustdoc_include ../listings/ch13-functional-features/listing-13-20/src/main.rs:here}}
```

</Listing>

Hãy nhớ rằng giá trị đầu tiên trong giá trị trả về của `env::args` là tên của chương trình. Chúng ta muốn bỏ qua nó và đến giá trị tiếp theo, nên trước tiên chúng ta gọi `next` và không làm gì với giá trị trả về. Sau đó, chúng ta gọi `next` để lấy giá trị chúng ta muốn đặt vào trường `query` của `Config`. Nếu `next` trả về `Some`, chúng ta dùng `match` để trích xuất giá trị. Nếu nó trả về `None`, điều đó có nghĩa là không đủ đối số được đưa ra, và chúng ta return sớm với một giá trị `Err`. Chúng ta làm điều tương tự cho giá trị `file_path`.

<!-- Old headings. Do not remove or links may break. -->

<a id="making-code-clearer-with-iterator-adapters"></a>

### Làm mã rõ ràng hơn với Iterator Adapter {#clarifying-code-with-iterator-adapters}

Chúng ta cũng có thể tận dụng iterator trong hàm `search` trong dự án I/O của chúng ta, được tái hiện ở đây trong Listing 13-21 như nó đã có trong Listing 12-19.

<Listing number="13-21" file-name="src/lib.rs" caption="Cài đặt hàm `search` từ Listing 12-19">

```rust,ignore
{{#rustdoc_include ../listings/ch12-an-io-project/listing-12-19/src/lib.rs:ch13}}
```

</Listing>

Chúng ta có thể viết mã này theo cách ngắn gọn hơn bằng các phương thức iterator adapter. Làm vậy cũng cho phép chúng ta tránh có một vector trung gian khả biến `results`. Phong cách lập trình hàm ưu tiên giảm thiểu lượng trạng thái khả biến để làm mã rõ ràng hơn. Việc loại bỏ trạng thái khả biến có thể cho phép một cải tiến trong tương lai để việc tìm kiếm diễn ra song song vì chúng ta sẽ không phải quản lý truy cập đồng thời vào vector `results`. Listing 13-22 cho thấy thay đổi này.

<Listing number="13-22" file-name="src/lib.rs" caption="Dùng các phương thức iterator adapter trong cài đặt hàm `search`">

```rust,ignore
{{#rustdoc_include ../listings/ch13-functional-features/listing-13-22/src/lib.rs:here}}
```

</Listing>

Hãy nhớ rằng mục đích của hàm `search` là trả về tất cả các dòng trong `contents` chứa `query`. Tương tự ví dụ `filter` trong Listing 13-16, mã này dùng adapter `filter` để chỉ giữ các dòng mà `line.contains(query)` trả về `true`. Sau đó chúng ta thu thập các dòng khớp vào một vector khác bằng `collect`. Đơn giản hơn nhiều! Hãy thoải mái thực hiện cùng thay đổi để dùng các phương thức iterator trong hàm `search_case_insensitive` nữa.

Để cải tiến thêm, hãy trả về một iterator từ hàm `search` bằng cách loại bỏ lời gọi `collect` và đổi kiểu trả về thành `impl Iterator<Item = &'a str>` để hàm trở thành một iterator adapter. Lưu ý rằng bạn cũng sẽ cần cập nhật các kiểm thử! Hãy tìm kiếm trong một file lớn bằng công cụ `minigrep` của bạn trước và sau khi thực hiện thay đổi này để quan sát sự khác biệt về hành vi. Trước thay đổi này, chương trình sẽ không in bất kỳ kết quả nào cho đến khi nó đã thu thập tất cả kết quả, nhưng sau thay đổi, các kết quả sẽ được in khi từng dòng khớp được tìm thấy vì vòng lặp `for` trong hàm `run` có thể tận dụng tính lười của iterator.

<!-- Old headings. Do not remove or links may break. -->

<a id="choosing-between-loops-or-iterators"></a>

### Chọn giữa vòng lặp và Iterator {#choosing-between-loops-and-iterators}

Câu hỏi hợp lý tiếp theo là bạn nên chọn phong cách nào trong mã của riêng bạn và vì sao: cài đặt gốc trong Listing 13-21 hay phiên bản dùng iterator trong Listing 13-22 (giả sử chúng ta thu thập tất cả kết quả trước khi trả về chúng thay vì trả về iterator). Hầu hết lập trình viên Rust thích dùng phong cách iterator. Lúc đầu hơi khó nắm bắt hơn, nhưng một khi bạn có cảm giác về các iterator adapter khác nhau và chúng làm gì, iterator có thể dễ hiểu hơn. Thay vì loay hoay với các phần khác nhau của việc lặp và xây dựng vector mới, mã tập trung vào mục tiêu cấp cao của vòng lặp. Điều này trừu tượng hóa bớt một số mã thông thường để dễ thấy các khái niệm riêng của mã này, chẳng hạn điều kiện lọc mà mỗi phần tử trong iterator phải vượt qua.

Nhưng liệu hai cài đặt có thực sự tương đương không? Giả định trực giác có thể là vòng lặp ở mức thấp hơn sẽ nhanh hơn. Hãy nói về hiệu năng.

[impl-trait]: ch10-02-traits.html#traits-as-parameters
