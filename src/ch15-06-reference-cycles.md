## Vòng tham chiếu có thể gây rò rỉ bộ nhớ {#reference-cycles-can-leak-memory}

Các đảm bảo an toàn bộ nhớ của Rust làm cho việc vô tình tạo ra bộ nhớ không bao giờ được dọn dẹp (được gọi là _rò rỉ bộ nhớ - memory leak_) trở nên khó, nhưng không phải bất khả thi. Ngăn chặn hoàn toàn rò rỉ bộ nhớ không phải là một trong các đảm bảo của Rust, nghĩa là rò rỉ bộ nhớ là an toàn bộ nhớ trong Rust. Chúng ta có thể thấy Rust cho phép rò rỉ bộ nhớ bằng cách dùng `Rc<T>` và `RefCell<T>`: có thể tạo các tham chiếu mà các phần tử tham chiếu lẫn nhau theo vòng. Điều này tạo ra rò rỉ bộ nhớ vì số đếm tham chiếu của mỗi phần tử trong vòng sẽ không bao giờ đạt 0, và các giá trị sẽ không bao giờ bị drop.

### Tạo một vòng tham chiếu {#creating-a-reference-cycle}

Hãy xem một vòng tham chiếu có thể xảy ra thế nào và cách ngăn chặn nó, bắt đầu bằng định nghĩa enum `List` và một phương thức `tail` trong Listing 15-25.

<Listing number="15-25" file-name="src/main.rs" caption="Một định nghĩa cons list chứa một `RefCell<T>` để chúng ta có thể sửa thứ mà một variant `Cons` đang tham chiếu đến">

```rust
{{#rustdoc_include ../listings/ch15-smart-pointers/listing-15-25/src/main.rs:here}}
```

</Listing>

Chúng ta đang dùng một biến thể khác của định nghĩa `List` từ Listing 15-5. Phần tử thứ hai trong variant `Cons` giờ là `RefCell<Rc<List>>`, nghĩa là thay vì có khả năng sửa giá trị `i32` như chúng ta đã làm trong Listing 15-24, chúng ta muốn sửa giá trị `List` mà một variant `Cons` đang trỏ tới. Chúng ta cũng đang thêm một phương thức `tail` để tiện cho chúng ta truy cập phần tử thứ hai nếu chúng ta có một variant `Cons`.

Trong Listing 15-26, chúng ta đang thêm một hàm `main` dùng các định nghĩa trong Listing 15-25. Mã này tạo một danh sách trong `a` và một danh sách trong `b` trỏ đến danh sách trong `a`. Sau đó, nó sửa danh sách trong `a` để trỏ đến `b`, tạo một vòng tham chiếu. Có các câu lệnh `println!` dọc đường để cho thấy số đếm tham chiếu là bao nhiêu tại các điểm khác nhau trong quá trình này.

<Listing number="15-26" file-name="src/main.rs" caption="Tạo một vòng tham chiếu gồm hai giá trị `List` trỏ đến nhau">

```rust
{{#rustdoc_include ../listings/ch15-smart-pointers/listing-15-26/src/main.rs:here}}
```

</Listing>

Chúng ta tạo một instance `Rc<List>` chứa một giá trị `List` trong biến `a` với một danh sách ban đầu là `5, Nil`. Sau đó chúng ta tạo một instance `Rc<List>` chứa một giá trị `List` khác trong biến `b` chứa giá trị `10` và trỏ đến danh sách trong `a`.

Chúng ta sửa `a` để nó trỏ đến `b` thay vì `Nil`, tạo ra một vòng. Chúng ta làm điều đó bằng cách dùng phương thức `tail` để lấy một tham chiếu đến `RefCell<Rc<List>>` trong `a`, mà chúng ta đặt vào biến `link`. Sau đó, chúng ta dùng phương thức `borrow_mut` trên `RefCell<Rc<List>>` để đổi giá trị bên trong từ một `Rc<List>` chứa giá trị `Nil` thành `Rc<List>` trong `b`.

Khi chạy mã này, tạm thời giữ `println!` cuối cùng được chú thích, chúng ta sẽ nhận kết quả này:

```console
{{#include ../listings/ch15-smart-pointers/listing-15-26/output.txt}}
```

Số đếm tham chiếu của các instance `Rc<List>` trong cả `a` và `b` là 2 sau khi chúng ta đổi danh sách trong `a` để trỏ đến `b`. Ở cuối `main`, Rust drop biến `b`, làm giảm số đếm tham chiếu của instance `Rc<List>` của `b` từ 2 xuống 1. Bộ nhớ mà `Rc<List>` có trên heap sẽ không bị drop tại thời điểm này vì số đếm tham chiếu của nó là 1, không phải 0. Sau đó, Rust drop `a`, làm giảm số đếm tham chiếu của instance `Rc<List>` của `a` từ 2 xuống 1 cũng vậy. Bộ nhớ của instance này cũng không thể bị drop, vì instance `Rc<List>` kia vẫn tham chiếu đến nó. Bộ nhớ được cấp phát cho danh sách sẽ mãi mãi không được thu hồi. Để hình dung vòng tham chiếu này, chúng ta đã tạo sơ đồ trong Hình 15-4.

<img alt="Một hình chữ nhật có nhãn 'a' trỏ đến một hình chữ nhật chứa số nguyên 5. Một hình chữ nhật có nhãn 'b' trỏ đến một hình chữ nhật chứa số nguyên 10. Hình chữ nhật chứa 5 trỏ đến hình chữ nhật chứa 10, và hình chữ nhật chứa 10 trỏ ngược lại hình chữ nhật chứa 5, tạo thành một vòng." src="img/trpl15-04.svg" class="center" />

<span class="caption">Hình 15-4: Một vòng tham chiếu của các danh sách `a` và `b` trỏ đến nhau</span>

Nếu bạn bỏ chú thích `println!` cuối cùng và chạy chương trình, Rust sẽ cố in vòng này với `a` trỏ đến `b` trỏ đến `a` và cứ thế cho đến khi nó làm tràn stack.

So với một chương trình thực tế, hậu quả của việc tạo một vòng tham chiếu trong ví dụ này không quá nghiêm trọng: ngay sau khi chúng ta tạo vòng tham chiếu, chương trình kết thúc. Tuy nhiên, nếu một chương trình phức tạp hơn cấp phát nhiều bộ nhớ trong một vòng và giữ nó trong một thời gian dài, chương trình sẽ dùng nhiều bộ nhớ hơn mức cần thiết và có thể làm quá tải hệ thống, khiến nó hết bộ nhớ khả dụng.

Tạo vòng tham chiếu không dễ làm, nhưng cũng không bất khả thi. Nếu bạn có các giá trị `RefCell<T>` chứa các giá trị `Rc<T>` hoặc các tổ hợp lồng nhau tương tự của các kiểu có interior mutability và đếm tham chiếu, bạn phải đảm bảo không tạo ra vòng; bạn không thể dựa vào Rust để bắt chúng. Tạo một vòng tham chiếu sẽ là một lỗi logic trong chương trình của bạn mà bạn nên dùng kiểm thử tự động, review mã, và các thực hành phát triển phần mềm khác để giảm thiểu.

Một giải pháp khác để tránh vòng tham chiếu là tổ chức lại cấu trúc dữ liệu của bạn để một số tham chiếu biểu diễn ownership và một số tham chiếu thì không. Kết quả là, bạn có thể có các vòng được tạo thành từ một số quan hệ ownership và một số quan hệ không phải ownership, và chỉ các quan hệ ownership ảnh hưởng đến việc một giá trị có thể bị drop hay không. Trong Listing 15-25, chúng ta luôn muốn các variant `Cons` sở hữu danh sách của chúng, nên việc tổ chức lại cấu trúc dữ liệu là không khả thi. Hãy xem một ví dụ dùng đồ thị gồm các nút cha và nút con để thấy khi nào các quan hệ không phải ownership là cách phù hợp để ngăn vòng tham chiếu.

<!-- Old headings. Do not remove or links may break. -->

<a id="preventing-reference-cycles-turning-an-rct-into-a-weakt"></a>

### Ngăn vòng tham chiếu bằng `Weak<T>` {#preventing-reference-cycles-using-weak}

Cho đến giờ, chúng ta đã minh họa rằng gọi `Rc::clone` làm tăng `strong_count` của một instance `Rc<T>`, và một instance `Rc<T>` chỉ được dọn dẹp nếu `strong_count` của nó là 0. Bạn cũng có thể tạo một tham chiếu yếu (weak reference) đến giá trị bên trong một instance `Rc<T>` bằng cách gọi `Rc::downgrade` và truyền một tham chiếu đến `Rc<T>`. *Tham chiếu mạnh (strong reference)* là cách bạn có thể chia sẻ ownership của một instance `Rc<T>`. *Tham chiếu yếu (weak reference)* không biểu diễn một quan hệ ownership, và số đếm của chúng không ảnh hưởng đến việc khi nào một instance `Rc<T>` được dọn dẹp. Chúng sẽ không gây ra vòng tham chiếu, vì bất kỳ vòng nào liên quan đến một số tham chiếu yếu sẽ bị phá vỡ một khi số đếm tham chiếu mạnh của các giá trị liên quan là 0.

Khi bạn gọi `Rc::downgrade`, bạn nhận một con trỏ thông minh kiểu `Weak<T>`. Thay vì tăng `strong_count` trong instance `Rc<T>` lên 1, gọi `Rc::downgrade` tăng `weak_count` lên 1. Kiểu `Rc<T>` dùng `weak_count` để theo dõi có bao nhiêu tham chiếu `Weak<T>` tồn tại, tương tự `strong_count`. Điểm khác biệt là `weak_count` không cần là 0 để instance `Rc<T>` được dọn dẹp.

Vì giá trị mà `Weak<T>` tham chiếu đến có thể đã bị drop, để làm bất cứ điều gì với giá trị mà một `Weak<T>` đang trỏ tới, bạn phải đảm bảo giá trị đó vẫn còn tồn tại. Hãy làm điều này bằng cách gọi phương thức `upgrade` trên một instance `Weak<T>`, sẽ trả về một `Option<Rc<T>>`. Bạn sẽ nhận kết quả `Some` nếu giá trị `Rc<T>` chưa bị drop và kết quả `None` nếu giá trị `Rc<T>` đã bị drop. Vì `upgrade` trả về một `Option<Rc<T>>`, Rust sẽ đảm bảo rằng trường hợp `Some` và trường hợp `None` được xử lý, và sẽ không có con trỏ không hợp lệ.

Là một ví dụ, thay vì dùng một danh sách mà các phần tử chỉ biết về phần tử tiếp theo, chúng ta sẽ tạo một cây mà các phần tử biết về các phần tử con của chúng _và_ các phần tử cha của chúng.

<!-- Old headings. Do not remove or links may break. -->

<a id="creating-a-tree-data-structure-a-node-with-child-nodes"></a>

#### Tạo một cấu trúc dữ liệu cây {#creating-a-tree-data-structure}

Để bắt đầu, chúng ta sẽ xây dựng một cây với các nút biết về các nút con của chúng. Chúng ta sẽ tạo một struct tên `Node` chứa giá trị `i32` của chính nó cũng như các tham chiếu đến các giá trị `Node` con của nó:

<span class="filename">Tên file: src/main.rs</span>

```rust
{{#rustdoc_include ../listings/ch15-smart-pointers/listing-15-27/src/main.rs:here}}
```

Chúng ta muốn một `Node` sở hữu các con của nó, và chúng ta muốn chia sẻ ownership đó với các biến để có thể truy cập từng `Node` trong cây trực tiếp. Để làm vậy, chúng ta định nghĩa các phần tử `Vec<T>` là các giá trị kiểu `Rc<Node>`. Chúng ta cũng muốn sửa nút nào là con của một nút khác, nên chúng ta có một `RefCell<T>` trong `children` bao quanh `Vec<Rc<Node>>`.

Tiếp theo, chúng ta sẽ dùng định nghĩa struct của mình và tạo một instance `Node` tên `leaf` với giá trị `3` và không có con, và một instance khác tên `branch` với giá trị `5` và `leaf` là một trong các con của nó, như trong Listing 15-27.

<Listing number="15-27" file-name="src/main.rs" caption="Tạo một nút `leaf` không có con và một nút `branch` có `leaf` là một trong các con của nó">

```rust
{{#rustdoc_include ../listings/ch15-smart-pointers/listing-15-27/src/main.rs:there}}
```

</Listing>

Chúng ta clone `Rc<Node>` trong `leaf` và lưu nó trong `branch`, nghĩa là `Node` trong `leaf` giờ có hai owner: `leaf` và `branch`. Chúng ta có thể đi từ `branch` đến `leaf` thông qua `branch.children`, nhưng không có cách nào đi từ `leaf` đến `branch`. Lý do là `leaf` không có tham chiếu đến `branch` và không biết chúng có liên quan. Chúng ta muốn `leaf` biết rằng `branch` là cha của nó. Chúng ta sẽ làm điều đó tiếp theo.

#### Thêm tham chiếu từ con đến cha {#adding-a-reference-from-a-child-to-its-parent}

Để làm cho nút con biết về cha của nó, chúng ta cần thêm một trường `parent` vào định nghĩa struct `Node` của chúng ta. Rắc rối là quyết định kiểu của `parent` nên là gì. Chúng ta biết nó không thể chứa một `Rc<T>`, vì điều đó sẽ tạo một vòng tham chiếu với `leaf.parent` trỏ đến `branch` và `branch.children` trỏ đến `leaf`, khiến các giá trị `strong_count` của chúng không bao giờ là 0.

Nghĩ về các quan hệ theo cách khác, một nút cha nên sở hữu các con của nó: nếu một nút cha bị drop, các nút con của nó cũng nên bị drop. Tuy nhiên, một nút con không nên sở hữu cha của nó: nếu chúng ta drop một nút con, nút cha vẫn nên tồn tại. Đây là trường hợp cho tham chiếu yếu!

Vì vậy, thay vì `Rc<T>`, chúng ta sẽ làm kiểu của `parent` dùng `Weak<T>`, cụ thể là một `RefCell<Weak<Node>>`. Giờ định nghĩa struct `Node` của chúng ta trông như sau:

<span class="filename">Tên file: src/main.rs</span>

```rust
{{#rustdoc_include ../listings/ch15-smart-pointers/listing-15-28/src/main.rs:here}}
```

Một nút sẽ có thể tham chiếu đến nút cha của nó nhưng không sở hữu cha của nó. Trong Listing 15-28, chúng ta cập nhật `main` để dùng định nghĩa mới này để nút `leaf` có cách tham chiếu đến cha của nó, `branch`.

<Listing number="15-28" file-name="src/main.rs" caption="Một nút `leaf` có một tham chiếu yếu đến nút cha của nó, `branch`">

```rust
{{#rustdoc_include ../listings/ch15-smart-pointers/listing-15-28/src/main.rs:there}}
```

</Listing>

Việc tạo nút `leaf` trông tương tự Listing 15-27 ngoại trừ trường `parent`: `leaf` bắt đầu không có cha, nên chúng ta tạo một instance tham chiếu `Weak<Node>` mới, rỗng.

Tại thời điểm này, khi chúng ta cố lấy một tham chiếu đến cha của `leaf` bằng phương thức `upgrade`, chúng ta nhận giá trị `None`. Chúng ta thấy điều này trong kết quả từ câu lệnh `println!` đầu tiên:

```text
leaf parent = None
```

Khi chúng ta tạo nút `branch`, nó cũng sẽ có một tham chiếu `Weak<Node>` mới trong trường `parent` vì `branch` không có nút cha. Chúng ta vẫn có `leaf` là một trong các con của `branch`. Khi chúng ta có instance `Node` trong `branch`, chúng ta có thể sửa `leaf` để cho nó một tham chiếu `Weak<Node>` đến cha của nó. Chúng ta dùng phương thức `borrow_mut` trên `RefCell<Weak<Node>>` trong trường `parent` của `leaf`, rồi chúng ta dùng hàm `Rc::downgrade` để tạo một tham chiếu `Weak<Node>` đến `branch` từ `Rc<Node>` trong `branch`.

Khi chúng ta in cha của `leaf` lần nữa, lần này chúng ta sẽ nhận một variant `Some` chứa `branch`: giờ `leaf` có thể truy cập cha của nó! Khi chúng ta in `leaf`, chúng ta cũng tránh được vòng cuối cùng kết thúc bằng tràn stack như chúng ta đã có trong Listing 15-26; các tham chiếu `Weak<Node>` được in là `(Weak)`:

```text
leaf parent = Some(Node { value: 5, parent: RefCell { value: (Weak) },
children: RefCell { value: [Node { value: 3, parent: RefCell { value: (Weak) },
children: RefCell { value: [] } }] } })
```

Việc không có kết quả vô hạn cho thấy mã này không tạo vòng tham chiếu. Chúng ta cũng có thể biết điều này bằng cách xem các giá trị chúng ta nhận từ việc gọi `Rc::strong_count` và `Rc::weak_count`.

#### Hình dung các thay đổi của `strong_count` và `weak_count` {#visualizing-changes-to-strong_count-and-weak_count}

Hãy xem các giá trị `strong_count` và `weak_count` của các instance `Rc<Node>` thay đổi thế nào bằng cách tạo một phạm vi bên trong mới và chuyển việc tạo `branch` vào phạm vi đó. Bằng cách làm vậy, chúng ta có thể thấy điều gì xảy ra khi `branch` được tạo rồi bị drop khi nó đi ra khỏi phạm vi. Các sửa đổi được trình bày trong Listing 15-29.

<Listing number="15-29" file-name="src/main.rs" caption="Tạo `branch` trong một phạm vi bên trong và xem xét số đếm tham chiếu mạnh và yếu">

```rust
{{#rustdoc_include ../listings/ch15-smart-pointers/listing-15-29/src/main.rs:here}}
```

</Listing>

Sau khi `leaf` được tạo, `Rc<Node>` của nó có số đếm mạnh là 1 và số đếm yếu là 0. Trong phạm vi bên trong, chúng ta tạo `branch` và liên kết nó với `leaf`, tại thời điểm đó khi chúng ta in các số đếm, `Rc<Node>` trong `branch` sẽ có số đếm mạnh là 1 và số đếm yếu là 1 (do `leaf.parent` trỏ đến `branch` bằng một `Weak<Node>`). Khi chúng ta in các số đếm trong `leaf`, chúng ta sẽ thấy nó có số đếm mạnh là 2 vì `branch` giờ có một bản clone của `Rc<Node>` của `leaf` được lưu trong `branch.children` nhưng vẫn có số đếm yếu là 0.

Khi phạm vi bên trong kết thúc, `branch` đi ra khỏi phạm vi và số đếm mạnh của `Rc<Node>` giảm xuống 0, nên `Node` của nó bị drop. Số đếm yếu là 1 từ `leaf.parent` không ảnh hưởng đến việc `Node` có bị drop hay không, nên chúng ta không bị rò rỉ bộ nhớ!

Nếu chúng ta cố truy cập cha của `leaf` sau khi phạm vi kết thúc, chúng ta sẽ lại nhận `None`. Ở cuối chương trình, `Rc<Node>` trong `leaf` có số đếm mạnh là 1 và số đếm yếu là 0 vì biến `leaf` giờ lại là tham chiếu duy nhất đến `Rc<Node>`.

Toàn bộ logic quản lý các số đếm và việc drop giá trị được tích hợp sẵn trong `Rc<T>` và `Weak<T>` và các cài đặt trait `Drop` của chúng. Bằng cách chỉ định rằng quan hệ từ con đến cha của nó nên là một tham chiếu `Weak<T>` trong định nghĩa của `Node`, bạn có thể có các nút cha trỏ đến nút con và ngược lại mà không tạo vòng tham chiếu và rò rỉ bộ nhớ.

## Tóm tắt {#summary}

Chương này đã đề cập cách dùng con trỏ thông minh để đưa ra các đảm bảo và đánh đổi khác với những gì Rust mặc định đưa ra với tham chiếu thông thường. Kiểu `Box<T>` có kích thước đã biết và trỏ đến dữ liệu được cấp phát trên heap. Kiểu `Rc<T>` theo dõi số lượng tham chiếu đến dữ liệu trên heap để dữ liệu có thể có nhiều owner. Kiểu `RefCell<T>` với interior mutability của nó cho chúng ta một kiểu có thể dùng khi cần một kiểu bất biến nhưng cần đổi một giá trị bên trong của kiểu đó; nó cũng thực thi các quy tắc borrowing lúc chạy thay vì lúc biên dịch.

Cũng đã thảo luận các trait `Deref` và `Drop`, vốn cho phép nhiều chức năng của con trỏ thông minh. Chúng ta đã khám phá vòng tham chiếu có thể gây rò rỉ bộ nhớ và cách ngăn chúng bằng `Weak<T>`.

Nếu chương này đã khơi gợi sự hứng thú của bạn và bạn muốn cài đặt con trỏ thông minh của riêng mình, hãy xem [“The Rustonomicon”][nomicon] để có thêm thông tin hữu ích.

Tiếp theo, chúng ta sẽ nói về đồng thời trong Rust. Bạn thậm chí sẽ học về một vài con trỏ thông minh mới.

[nomicon]: ../nomicon/index.html
