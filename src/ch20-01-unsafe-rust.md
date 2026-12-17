## Unsafe Rust {#unsafe-rust}

Tất cả mã chúng ta đã thảo luận cho đến giờ đều có các đảm bảo an toàn bộ nhớ của Rust được thực thi tại thời điểm biên dịch. Tuy nhiên, Rust có một ngôn ngữ thứ hai ẩn bên trong nó không thực thi các đảm bảo an toàn bộ nhớ này: nó được gọi là _unsafe Rust_ và hoạt động giống Rust thông thường nhưng cho chúng ta thêm siêu năng lực.

Unsafe Rust tồn tại vì, về bản chất, phân tích tĩnh là bảo thủ. Khi trình biên dịch cố xác định liệu mã có duy trì các đảm bảo hay không, tốt hơn là nó từ chối một số chương trình hợp lệ còn hơn chấp nhận một số chương trình không hợp lệ. Dù mã _có thể_ ổn, nếu trình biên dịch Rust không có đủ thông tin để tự tin, nó sẽ từ chối mã. Trong những trường hợp này, bạn có thể dùng mã unsafe để nói với trình biên dịch, “Hãy tin tôi, tôi biết mình đang làm gì.” Tuy nhiên, hãy lưu ý rằng bạn dùng unsafe Rust với rủi ro của riêng bạn: nếu bạn dùng mã unsafe không đúng, các vấn đề có thể xảy ra do không an toàn bộ nhớ, chẳng hạn giải tham chiếu con trỏ null.

Một lý do khác Rust có một bản thể unsafe là phần cứng máy tính bên dưới vốn không an toàn. Nếu Rust không cho phép bạn thực hiện các thao tác unsafe, bạn sẽ không thể làm một số tác vụ nhất định. Rust cần cho phép bạn thực hiện lập trình hệ thống cấp thấp, chẳng hạn tương tác trực tiếp với hệ điều hành hoặc thậm chí viết hệ điều hành của riêng bạn. Làm việc với lập trình hệ thống cấp thấp là một trong những mục tiêu của ngôn ngữ. Hãy khám phá những gì chúng ta có thể làm với unsafe Rust và cách làm.

<!-- Old headings. Do not remove or links may break. -->

<a id="unsafe-superpowers"></a>

### Thực hiện các siêu năng lực Unsafe {#performing-unsafe-superpowers}

Để chuyển sang unsafe Rust, hãy dùng từ khóa `unsafe` rồi bắt đầu một khối mới chứa mã unsafe. Bạn có thể thực hiện năm hành động trong unsafe Rust mà bạn không thể trong Rust an toàn, mà chúng ta gọi là _siêu năng lực unsafe_. Những siêu năng lực đó bao gồm khả năng:

1. Giải tham chiếu một con trỏ thô (raw pointer).
1. Gọi một hàm hoặc phương thức unsafe.
1. Truy cập hoặc sửa đổi một biến static khả biến.
1. Cài đặt một trait unsafe.
1. Truy cập các trường của `union`.

Điều quan trọng là hiểu rằng `unsafe` không tắt borrow checker hay vô hiệu hóa bất kỳ bước kiểm tra an toàn nào khác của Rust: nếu bạn dùng một tham chiếu trong mã unsafe, nó vẫn sẽ được kiểm tra. Từ khóa `unsafe` chỉ cho bạn quyền truy cập năm tính năng này mà sau đó không được trình biên dịch kiểm tra về an toàn bộ nhớ. Bạn vẫn sẽ có một mức độ an toàn nhất định bên trong một khối unsafe.

Ngoài ra, `unsafe` không có nghĩa mã bên trong khối nhất thiết nguy hiểm hoặc chắc chắn sẽ có vấn đề an toàn bộ nhớ: ý định là với tư cách lập trình viên, bạn sẽ đảm bảo mã bên trong một khối `unsafe` sẽ truy cập bộ nhớ theo cách hợp lệ.

Con người có thể mắc sai lầm và lỗi sẽ xảy ra, nhưng bằng cách yêu cầu năm thao tác unsafe này nằm bên trong các khối được chú thích `unsafe`, bạn sẽ biết rằng bất kỳ lỗi nào liên quan đến an toàn bộ nhớ phải nằm trong một khối `unsafe`. Hãy giữ các khối `unsafe` nhỏ; bạn sẽ biết ơn sau này khi điều tra các lỗi bộ nhớ.

Để cô lập mã unsafe nhiều nhất có thể, tốt nhất là bao mã đó trong một abstraction an toàn và cung cấp một API an toàn, mà chúng ta sẽ thảo luận ở phần sau của chương khi xem xét các hàm và phương thức unsafe. Các phần của thư viện chuẩn được cài đặt dưới dạng abstraction an toàn trên mã unsafe đã được kiểm toán. Bọc mã unsafe trong một abstraction an toàn ngăn việc dùng `unsafe` rò rỉ ra tất cả những nơi bạn hoặc người dùng của bạn có thể muốn dùng chức năng được cài đặt bằng mã `unsafe`, vì dùng một abstraction an toàn là an toàn.

Hãy xem lần lượt từng siêu năng lực unsafe trong năm siêu năng lực. Chúng ta cũng sẽ xem một số abstraction cung cấp giao diện an toàn cho mã unsafe.

### Giải tham chiếu một con trỏ thô {#dereferencing-a-raw-pointer}

Ở Chương 4, trong mục [“Tham chiếu treo”][dangling-references]<!-- ignore -->, chúng ta đã đề cập rằng trình biên dịch đảm bảo tham chiếu luôn hợp lệ. Unsafe Rust có hai kiểu mới gọi là _con trỏ thô (raw pointer)_ tương tự tham chiếu. Như với tham chiếu, con trỏ thô có thể bất biến hoặc khả biến và lần lượt được viết là `*const T` và `*mut T`. Dấu hoa thị không phải là toán tử giải tham chiếu; nó là một phần của tên kiểu. Trong ngữ cảnh con trỏ thô, _bất biến_ nghĩa là con trỏ không thể được gán trực tiếp sau khi bị giải tham chiếu.

Khác với tham chiếu và con trỏ thông minh, con trỏ thô:

- Được phép bỏ qua các quy tắc borrowing bằng cách có cả con trỏ bất biến và khả biến hoặc nhiều con trỏ khả biến đến cùng một vị trí
- Không được đảm bảo trỏ đến bộ nhớ hợp lệ
- Được phép là null
- Không cài đặt bất kỳ việc dọn dẹp tự động nào

Bằng cách từ bỏ việc Rust thực thi các đảm bảo này, bạn có thể từ bỏ sự an toàn được đảm bảo để đổi lấy hiệu năng cao hơn hoặc khả năng giao tiếp với một ngôn ngữ hoặc phần cứng khác nơi các đảm bảo của Rust không áp dụng.

Listing 20-1 cho thấy cách tạo một con trỏ thô bất biến và một con trỏ thô khả biến.

<Listing number="20-1" caption="Tạo con trỏ thô bằng các toán tử raw borrow">

```rust
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-01/src/main.rs:here}}
```

</Listing>

Lưu ý rằng chúng ta không bao gồm từ khóa `unsafe` trong mã này. Chúng ta có thể tạo con trỏ thô trong mã an toàn; chúng ta chỉ không thể giải tham chiếu con trỏ thô bên ngoài một khối unsafe, như bạn sẽ thấy sau một lát.

Chúng ta đã tạo con trỏ thô bằng cách dùng các toán tử raw borrow: `&raw const num` tạo một con trỏ thô bất biến `*const i32`, và `&raw mut num` tạo một con trỏ thô khả biến `*mut i32`. Vì chúng ta tạo chúng trực tiếp từ một biến cục bộ, chúng ta biết các con trỏ thô cụ thể này hợp lệ, nhưng chúng ta không thể đưa ra giả định đó về bất kỳ con trỏ thô nào.

Để minh họa điều này, tiếp theo chúng ta sẽ tạo một con trỏ thô mà chúng ta không thể chắc chắn về tính hợp lệ, dùng từ khóa `as` để ép kiểu một giá trị thay vì dùng toán tử raw borrow. Listing 20-2 cho thấy cách tạo một con trỏ thô đến một vị trí tùy ý trong bộ nhớ. Cố dùng bộ nhớ tùy ý là không xác định: có thể có dữ liệu tại địa chỉ đó hoặc có thể không, trình biên dịch có thể tối ưu mã để không có truy cập bộ nhớ nào, hoặc chương trình có thể kết thúc với lỗi segmentation fault. Thường không có lý do tốt để viết mã như thế này, đặc biệt trong các trường hợp bạn có thể dùng toán tử raw borrow thay thế, nhưng nó có thể làm được.

<Listing number="20-2" caption="Tạo một con trỏ thô đến một địa chỉ bộ nhớ tùy ý">

```rust
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-02/src/main.rs:here}}
```

</Listing>

Hãy nhớ rằng chúng ta có thể tạo con trỏ thô trong mã an toàn, nhưng chúng ta không thể giải tham chiếu con trỏ thô và đọc dữ liệu đang được trỏ tới. Trong Listing 20-3, chúng ta dùng toán tử giải tham chiếu `*` trên một con trỏ thô, điều đòi hỏi một khối `unsafe`.

<Listing number="20-3" caption="Giải tham chiếu con trỏ thô trong một khối `unsafe`">

```rust
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-03/src/main.rs:here}}
```

</Listing>

Tạo một con trỏ không gây hại gì; chỉ khi chúng ta cố truy cập giá trị mà nó trỏ tới thì chúng ta mới có thể phải xử lý một giá trị không hợp lệ.

Cũng lưu ý rằng trong Listing 20-1 và 20-3, chúng ta đã tạo các con trỏ thô `*const i32` và `*mut i32` đều trỏ đến cùng một vị trí bộ nhớ, nơi `num` được lưu. Nếu chúng ta thay vào đó cố tạo một tham chiếu bất biến và một tham chiếu khả biến đến `num`, mã sẽ không biên dịch được vì các quy tắc ownership của Rust không cho phép một tham chiếu khả biến cùng lúc với bất kỳ tham chiếu bất biến nào. Với con trỏ thô, chúng ta có thể tạo một con trỏ khả biến và một con trỏ bất biến đến cùng một vị trí và thay đổi dữ liệu qua con trỏ khả biến, có khả năng tạo ra data race. Hãy cẩn thận!

Với tất cả những nguy hiểm này, vì sao bạn lại dùng con trỏ thô? Một trường hợp sử dụng chính là khi giao tiếp với mã C, như bạn sẽ thấy ở mục tiếp theo. Một trường hợp khác là khi xây dựng các abstraction an toàn mà borrow checker không hiểu. Chúng ta sẽ giới thiệu các hàm unsafe rồi xem một ví dụ về một abstraction an toàn dùng mã unsafe.

### Gọi một hàm hoặc phương thức Unsafe {#calling-an-unsafe-function-or-method}

Loại thao tác thứ hai bạn có thể thực hiện trong một khối unsafe là gọi các hàm unsafe. Các hàm và phương thức unsafe trông giống hệt các hàm và phương thức thông thường, nhưng chúng có thêm `unsafe` ở trước phần còn lại của định nghĩa. Từ khóa `unsafe` trong ngữ cảnh này cho biết hàm có các yêu cầu chúng ta cần duy trì khi gọi hàm này, vì Rust không thể đảm bảo chúng ta đã đáp ứng các yêu cầu này. Bằng cách gọi một hàm unsafe trong một khối `unsafe`, chúng ta đang nói rằng chúng ta đã đọc tài liệu của hàm này và chúng ta nhận trách nhiệm duy trì các hợp đồng của hàm.

Đây là một hàm unsafe tên `dangerous` không làm gì trong thân của nó:

```rust
{{#rustdoc_include ../listings/ch20-advanced-features/no-listing-01-unsafe-fn/src/main.rs:here}}
```

Chúng ta phải gọi hàm `dangerous` trong một khối `unsafe` riêng. Nếu cố gọi `dangerous` mà không có khối `unsafe`, chúng ta sẽ nhận một lỗi:

```console
{{#include ../listings/ch20-advanced-features/output-only-01-missing-unsafe/output.txt}}
```

Với khối `unsafe`, chúng ta đang khẳng định với Rust rằng chúng ta đã đọc tài liệu của hàm, chúng ta hiểu cách dùng nó đúng, và chúng ta đã xác minh rằng chúng ta đang thực hiện hợp đồng của hàm.

Để thực hiện các thao tác unsafe trong thân của một hàm `unsafe`, bạn vẫn cần dùng một khối `unsafe`, giống như trong một hàm thông thường, và trình biên dịch sẽ cảnh báo bạn nếu bạn quên. Điều này giúp chúng ta giữ các khối `unsafe` nhỏ nhất có thể, vì các thao tác unsafe có thể không cần trên toàn bộ thân hàm.

#### Tạo một Abstraction an toàn trên mã Unsafe {#creating-a-safe-abstraction-over-unsafe-code}

Chỉ vì một hàm chứa mã unsafe không có nghĩa là chúng ta cần đánh dấu toàn bộ hàm là unsafe. Thực tế, bọc mã unsafe trong một hàm an toàn là một abstraction phổ biến. Làm ví dụ, hãy nghiên cứu hàm `split_at_mut` từ thư viện chuẩn, đòi hỏi một số mã unsafe. Chúng ta sẽ khám phá cách chúng ta có thể cài đặt nó. Phương thức an toàn này được định nghĩa trên các slice khả biến: nó nhận một slice và biến nó thành hai bằng cách chia slice tại chỉ số được đưa ra làm đối số. Listing 20-4 cho thấy cách dùng `split_at_mut`.

<Listing number="20-4" caption="Dùng hàm an toàn `split_at_mut`">

```rust
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-04/src/main.rs:here}}
```

</Listing>

Chúng ta không thể cài đặt hàm này chỉ bằng Rust an toàn. Một nỗ lực có thể trông giống Listing 20-5, sẽ không biên dịch được. Để đơn giản, chúng ta sẽ cài đặt `split_at_mut` dưới dạng một hàm thay vì một phương thức và chỉ cho các slice các giá trị `i32` thay vì cho một kiểu generic `T`.

<Listing number="20-5" caption="Một nỗ lực cài đặt `split_at_mut` chỉ bằng Rust an toàn">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-05/src/main.rs:here}}
```

</Listing>

Hàm này đầu tiên lấy tổng độ dài của slice. Sau đó, nó khẳng định rằng chỉ số được đưa ra làm tham số nằm trong slice bằng cách kiểm tra xem nó có nhỏ hơn hoặc bằng độ dài không. Khẳng định này nghĩa là nếu chúng ta truyền một chỉ số lớn hơn độ dài để chia slice, hàm sẽ panic trước khi nó cố dùng chỉ số đó.

Sau đó, chúng ta trả về hai slice khả biến trong một tuple: một từ đầu slice gốc đến chỉ số `mid` và một từ `mid` đến cuối slice.

Khi cố biên dịch mã trong Listing 20-5, chúng ta sẽ nhận một lỗi:

```console
{{#include ../listings/ch20-advanced-features/listing-20-05/output.txt}}
```

Borrow checker của Rust không thể hiểu rằng chúng ta đang mượn các phần khác nhau của slice; nó chỉ biết rằng chúng ta đang mượn từ cùng một slice hai lần. Mượn các phần khác nhau của một slice về cơ bản là ổn vì hai slice không chồng lên nhau, nhưng Rust không đủ thông minh để biết điều này. Khi chúng ta biết mã ổn, nhưng Rust thì không, đã đến lúc dùng mã unsafe.

Listing 20-6 cho thấy cách dùng một khối `unsafe`, một con trỏ thô và một vài lời gọi hàm unsafe để làm cho cài đặt `split_at_mut` hoạt động.

<Listing number="20-6" caption="Dùng mã unsafe trong cài đặt hàm `split_at_mut`">

```rust
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-06/src/main.rs:here}}
```

</Listing>

Hãy nhớ từ mục [“Kiểu Slice”][the-slice-type]<!-- ignore --> ở Chương 4 rằng slice là một con trỏ đến một số dữ liệu và độ dài của slice. Chúng ta dùng phương thức `len` để lấy độ dài của slice và phương thức `as_mut_ptr` để truy cập con trỏ thô của slice. Trong trường hợp này, vì chúng ta có một slice khả biến các giá trị `i32`, `as_mut_ptr` trả về một con trỏ thô có kiểu `*mut i32`, mà chúng ta đã lưu trong biến `ptr`.

Chúng ta giữ khẳng định rằng chỉ số `mid` nằm trong slice. Sau đó, chúng ta đến với mã unsafe: hàm `slice::from_raw_parts_mut` nhận một con trỏ thô và một độ dài, và nó tạo một slice. Chúng ta dùng hàm này để tạo một slice bắt đầu từ `ptr` và dài `mid` phần tử. Sau đó, chúng ta gọi phương thức `add` trên `ptr` với `mid` làm đối số để có một con trỏ thô bắt đầu tại `mid`, và chúng ta tạo một slice dùng con trỏ đó và số phần tử còn lại sau `mid` làm độ dài.

Hàm `slice::from_raw_parts_mut` là unsafe vì nó nhận một con trỏ thô và phải tin rằng con trỏ này hợp lệ. Phương thức `add` trên con trỏ thô cũng là unsafe vì nó phải tin rằng vị trí lệch cũng là một con trỏ hợp lệ. Do đó, chúng ta phải đặt một khối `unsafe` quanh các lời gọi `slice::from_raw_parts_mut` và `add` để có thể gọi chúng. Bằng cách nhìn vào mã và bằng cách thêm khẳng định rằng `mid` phải nhỏ hơn hoặc bằng `len`, chúng ta có thể biết rằng tất cả các con trỏ thô được dùng trong khối `unsafe` sẽ là các con trỏ hợp lệ đến dữ liệu trong slice. Đây là một cách dùng `unsafe` chấp nhận được và phù hợp.

Lưu ý rằng chúng ta không cần đánh dấu hàm `split_at_mut` kết quả là `unsafe`, và chúng ta có thể gọi hàm này từ Rust an toàn. Chúng ta đã tạo một abstraction an toàn cho mã unsafe với một cài đặt của hàm dùng mã `unsafe` theo cách an toàn, vì nó chỉ tạo các con trỏ hợp lệ từ dữ liệu mà hàm này có quyền truy cập.

Ngược lại, việc dùng `slice::from_raw_parts_mut` trong Listing 20-7 nhiều khả năng sẽ crash khi slice được dùng. Mã này lấy một vị trí bộ nhớ tùy ý và tạo một slice dài 10.000 phần tử.

<Listing number="20-7" caption="Tạo một slice từ một vị trí bộ nhớ tùy ý">

```rust
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-07/src/main.rs:here}}
```

</Listing>

Chúng ta không sở hữu bộ nhớ tại vị trí tùy ý này, và không có đảm bảo rằng slice mà mã này tạo chứa các giá trị `i32` hợp lệ. Cố dùng `values` như thể nó là một slice hợp lệ dẫn đến hành vi không xác định.

#### Dùng hàm `extern` để gọi mã bên ngoài {#using-extern-functions-to-call-external-code}

Đôi khi mã Rust của bạn có thể cần tương tác với mã được viết bằng một ngôn ngữ khác. Cho việc này, Rust có từ khóa `extern` hỗ trợ việc tạo và dùng một _Foreign Function Interface (FFI)_ (giao diện hàm ngoại lai), là một cách để một ngôn ngữ lập trình định nghĩa các hàm và cho phép một ngôn ngữ lập trình khác (ngoại lai) gọi các hàm đó.

Listing 20-8 minh họa cách thiết lập một sự tích hợp với hàm `abs` từ thư viện chuẩn C. Các hàm được khai báo trong các khối `extern` nhìn chung là unsafe để gọi từ mã Rust, nên các khối `extern` cũng phải được đánh dấu `unsafe`. Lý do là các ngôn ngữ khác không thực thi các quy tắc và đảm bảo của Rust, và Rust không thể kiểm tra chúng, nên trách nhiệm thuộc về lập trình viên để đảm bảo an toàn.

<Listing number="20-8" file-name="src/main.rs" caption="Khai báo và gọi một hàm `extern` được định nghĩa trong một ngôn ngữ khác">

```rust
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-08/src/main.rs}}
```

</Listing>

Trong khối `unsafe extern "C"`, chúng ta liệt kê tên và chữ ký của các hàm bên ngoài từ một ngôn ngữ khác mà chúng ta muốn gọi. Phần `"C"` định nghĩa hàm bên ngoài dùng _application binary interface (ABI)_ (giao diện nhị phân ứng dụng) nào: ABI định nghĩa cách gọi hàm ở cấp assembly. ABI `"C"` là phổ biến nhất và tuân theo ABI của ngôn ngữ lập trình C. Thông tin về tất cả các ABI mà Rust hỗ trợ có sẵn trong [Rust Reference][ABI].

Mọi mục được khai báo trong một khối `unsafe extern` đều ngầm là unsafe. Tuy nhiên, một số hàm FFI *là* an toàn để gọi. Ví dụ, hàm `abs` từ thư viện chuẩn của C không có cân nhắc nào về an toàn bộ nhớ, và chúng ta biết nó có thể được gọi với bất kỳ `i32` nào. Trong những trường hợp như thế này, chúng ta có thể dùng từ khóa `safe` để nói rằng hàm cụ thể này an toàn để gọi dù nó nằm trong một khối `unsafe extern`. Khi chúng ta thực hiện thay đổi đó, việc gọi nó không còn đòi hỏi một khối `unsafe`, như trong Listing 20-9.

<Listing number="20-9" file-name="src/main.rs" caption="Đánh dấu tường minh một hàm là `safe` trong một khối `unsafe extern` và gọi nó một cách an toàn">

```rust
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-09/src/main.rs}}
```

</Listing>

Đánh dấu một hàm là `safe` không tự nó làm hàm an toàn! Thay vào đó, nó giống như một lời hứa bạn đưa ra với Rust rằng nó an toàn. Vẫn là trách nhiệm của bạn để đảm bảo lời hứa đó được giữ!

#### Gọi hàm Rust từ các ngôn ngữ khác {#calling-rust-functions-from-other-languages}

Chúng ta cũng có thể dùng `extern` để tạo một giao diện cho phép các ngôn ngữ khác gọi các hàm Rust. Thay vì tạo cả một khối `extern`, chúng ta thêm từ khóa `extern` và chỉ định ABI cần dùng ngay trước từ khóa `fn` cho hàm liên quan. Chúng ta cũng cần thêm chú thích `#[unsafe(no_mangle)]` để bảo trình biên dịch Rust không làm biến dạng (mangle) tên của hàm này. _Mangling_ là khi một trình biên dịch đổi tên chúng ta đặt cho một hàm thành một tên khác chứa nhiều thông tin hơn cho các phần khác của quá trình biên dịch dùng nhưng kém dễ đọc với con người hơn. Mỗi trình biên dịch ngôn ngữ lập trình mangle tên hơi khác nhau, nên để một hàm Rust có thể được gọi tên bởi các ngôn ngữ khác, chúng ta phải vô hiệu hóa việc mangle tên của trình biên dịch Rust. Điều này là unsafe vì có thể có xung đột tên giữa các thư viện nếu không có mangle tích hợp sẵn, nên trách nhiệm của chúng ta là đảm bảo tên chúng ta chọn an toàn để xuất mà không mangle.

Trong ví dụ sau, chúng ta làm cho hàm `call_from_c` có thể truy cập từ mã C, sau khi nó được biên dịch thành một thư viện chia sẻ và được liên kết từ C:

```
#[unsafe(no_mangle)]
pub extern "C" fn call_from_c() {
    println!("Just called a Rust function from C!");
}
```

Cách dùng `extern` này chỉ đòi hỏi `unsafe` trong thuộc tính, không phải trên khối `extern`.

### Truy cập hoặc sửa đổi một biến Static khả biến {#accessing-or-modifying-a-mutable-static-variable}

Trong cuốn sách này, chúng ta chưa nói về biến toàn cục, mà Rust có hỗ trợ nhưng có thể gây vấn đề với các quy tắc ownership của Rust. Nếu hai thread truy cập cùng một biến toàn cục khả biến, nó có thể gây ra data race.

Trong Rust, biến toàn cục được gọi là biến _static_. Listing 20-10 cho thấy một ví dụ khai báo và dùng một biến static với một string slice làm giá trị.

<Listing number="20-10" file-name="src/main.rs" caption="Định nghĩa và dùng một biến static bất biến">

```rust
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-10/src/main.rs}}
```

</Listing>

Biến static tương tự hằng số, mà chúng ta đã thảo luận trong mục [“Khai báo hằng số”][constants]<!-- ignore --> ở Chương 3. Tên của biến static theo quy ước ở dạng `SCREAMING_SNAKE_CASE`. Biến static chỉ có thể lưu các tham chiếu có lifetime `'static`, nghĩa là trình biên dịch Rust có thể tự xác định lifetime và chúng ta không bắt buộc phải chú thích nó một cách tường minh. Truy cập một biến static bất biến là an toàn.

Một khác biệt tinh tế giữa hằng số và biến static bất biến là các giá trị trong biến static có địa chỉ cố định trong bộ nhớ. Dùng giá trị sẽ luôn truy cập cùng một dữ liệu. Ngược lại, hằng số được phép nhân đôi dữ liệu của chúng bất cứ khi nào chúng được dùng. Một khác biệt khác là biến static có thể khả biến. Truy cập và sửa đổi biến static khả biến là _unsafe_. Listing 20-11 cho thấy cách khai báo, truy cập và sửa đổi một biến static khả biến tên `COUNTER`.

<Listing number="20-11" file-name="src/main.rs" caption="Đọc từ hoặc ghi vào một biến static khả biến là unsafe.">

```rust
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-11/src/main.rs}}
```

</Listing>

Như với biến thông thường, chúng ta chỉ định tính khả biến bằng từ khóa `mut`. Bất kỳ mã nào đọc hoặc ghi từ `COUNTER` phải nằm trong một khối `unsafe`. Mã trong Listing 20-11 biên dịch và in `COUNTER: 3` như chúng ta mong đợi vì nó đơn luồng. Có nhiều thread truy cập `COUNTER` nhiều khả năng sẽ dẫn đến data race, nên đó là hành vi không xác định. Do đó, chúng ta cần đánh dấu toàn bộ hàm là `unsafe` và ghi lại giới hạn an toàn để bất kỳ ai gọi hàm biết họ được và không được phép làm gì một cách an toàn.

Bất cứ khi nào chúng ta viết một hàm unsafe, theo thông lệ là viết một chú thích bắt đầu bằng `SAFETY` và giải thích người gọi cần làm gì để gọi hàm một cách an toàn. Tương tự, bất cứ khi nào chúng ta thực hiện một thao tác unsafe, theo thông lệ là viết một chú thích bắt đầu bằng `SAFETY` để giải thích cách các quy tắc an toàn được duy trì.

Ngoài ra, trình biên dịch sẽ mặc định từ chối bất kỳ nỗ lực nào tạo tham chiếu đến một biến static khả biến thông qua một lint của trình biên dịch. Bạn phải hoặc tường minh từ bỏ sự bảo vệ của lint đó bằng cách thêm chú thích `#[allow(static_mut_refs)]` hoặc truy cập biến static khả biến thông qua một con trỏ thô được tạo bằng một trong các toán tử raw borrow. Điều đó bao gồm các trường hợp tham chiếu được tạo một cách vô hình, như khi nó được dùng trong `println!` trong listing mã này. Yêu cầu các tham chiếu đến biến static khả biến phải được tạo qua con trỏ thô giúp làm các yêu cầu an toàn khi dùng chúng rõ ràng hơn.

Với dữ liệu khả biến có thể truy cập toàn cục, khó đảm bảo không có data race, đó là lý do Rust coi các biến static khả biến là unsafe. Khi có thể, nên dùng các kỹ thuật đồng thời và con trỏ thông minh an toàn luồng mà chúng ta đã thảo luận ở Chương 16 để trình biên dịch kiểm tra rằng việc truy cập dữ liệu từ các thread khác nhau được thực hiện an toàn.

### Cài đặt một Trait Unsafe {#implementing-an-unsafe-trait}

Chúng ta có thể dùng `unsafe` để cài đặt một trait unsafe. Một trait là unsafe khi ít nhất một trong các phương thức của nó có một bất biến mà trình biên dịch không thể xác minh. Chúng ta khai báo một trait là `unsafe` bằng cách thêm từ khóa `unsafe` trước `trait` và đánh dấu việc cài đặt trait cũng là `unsafe`, như trong Listing 20-12.

<Listing number="20-12" caption="Định nghĩa và cài đặt một trait unsafe">

```rust
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-12/src/main.rs:here}}
```

</Listing>

Bằng cách dùng `unsafe impl`, chúng ta đang hứa rằng chúng ta sẽ duy trì các bất biến mà trình biên dịch không thể xác minh.

Làm ví dụ, hãy nhớ các marker trait `Send` và `Sync` chúng ta đã thảo luận trong mục [“Đồng thời có thể mở rộng với `Send` và `Sync`”][send-and-sync]<!-- ignore --> ở Chương 16: trình biên dịch cài đặt các trait này tự động nếu các kiểu của chúng ta được tạo hoàn toàn từ các kiểu khác cài đặt `Send` và `Sync`. Nếu chúng ta cài đặt một kiểu chứa một kiểu không cài đặt `Send` hay `Sync`, chẳng hạn con trỏ thô, và chúng ta muốn đánh dấu kiểu đó là `Send` hoặc `Sync`, chúng ta phải dùng `unsafe`. Rust không thể xác minh rằng kiểu của chúng ta duy trì các đảm bảo rằng nó có thể được gửi an toàn qua các thread hoặc được truy cập từ nhiều thread; do đó, chúng ta cần thực hiện các bước kiểm tra đó thủ công và chỉ ra như vậy bằng `unsafe`.

### Truy cập các trường của Union {#accessing-fields-of-a-union}

Hành động cuối cùng chỉ hoạt động với `unsafe` là truy cập các trường của một union. Một *union* tương tự một `struct`, nhưng chỉ một trường được khai báo được dùng trong một instance cụ thể tại một thời điểm. Union chủ yếu được dùng để giao tiếp với union trong mã C. Truy cập các trường union là unsafe vì Rust không thể đảm bảo kiểu của dữ liệu hiện đang được lưu trong instance union. Bạn có thể tìm hiểu thêm về union trong [Rust Reference][unions].

### Dùng Miri để kiểm tra mã Unsafe {#using-miri-to-check-unsafe-code}

Khi viết mã unsafe, bạn có thể muốn kiểm tra rằng những gì bạn đã viết thực sự an toàn và đúng. Một trong những cách tốt nhất để làm điều đó là dùng Miri, một công cụ chính thức của Rust để phát hiện hành vi không xác định. Trong khi borrow checker là một công cụ _tĩnh_ hoạt động tại thời điểm biên dịch, Miri là một công cụ _động_ hoạt động lúc chạy. Nó kiểm tra mã của bạn bằng cách chạy chương trình, hoặc bộ kiểm thử của nó, và phát hiện khi bạn vi phạm các quy tắc nó hiểu về cách Rust nên hoạt động.

Dùng Miri đòi hỏi một bản build nightly của Rust (mà chúng ta nói thêm trong [Phụ lục G: Rust được tạo ra như thế nào và “Nightly Rust”][nightly]<!-- ignore -->). Bạn có thể cài cả một phiên bản nightly của Rust và công cụ Miri bằng cách gõ `rustup +nightly component add miri`. Điều này không đổi phiên bản Rust mà dự án của bạn dùng; nó chỉ thêm công cụ vào hệ thống của bạn để bạn có thể dùng khi muốn. Bạn có thể chạy Miri trên một dự án bằng cách gõ `cargo +nightly miri run` hoặc `cargo +nightly miri test`.

Để có ví dụ về mức độ hữu ích của nó, hãy xét điều xảy ra khi chúng ta chạy nó với Listing 20-7.

```console
{{#include ../listings/ch20-advanced-features/listing-20-07/output.txt}}
```

Miri cảnh báo đúng rằng chúng ta đang ép một số nguyên thành con trỏ, có thể là một vấn đề, nhưng Miri không thể xác định liệu có vấn đề tồn tại hay không vì nó không biết con trỏ bắt nguồn thế nào. Sau đó, Miri trả về một lỗi nơi Listing 20-7 có hành vi không xác định vì chúng ta có một con trỏ treo. Nhờ Miri, giờ chúng ta biết có rủi ro hành vi không xác định, và chúng ta có thể nghĩ cách làm mã an toàn. Trong một số trường hợp, Miri thậm chí có thể đưa ra khuyến nghị về cách sửa lỗi.

Miri không bắt được mọi thứ bạn có thể làm sai khi viết mã unsafe. Miri là một công cụ phân tích động, nên nó chỉ bắt các vấn đề với mã thực sự được chạy. Điều đó nghĩa là bạn sẽ cần dùng nó kết hợp với các kỹ thuật kiểm thử tốt để tăng sự tự tin của bạn về mã unsafe bạn đã viết. Miri cũng không bao phủ mọi cách mà mã của bạn có thể không đúng đắn (unsound).

Nói cách khác: nếu Miri _bắt được_ một vấn đề, bạn biết có lỗi, nhưng chỉ vì Miri _không bắt được_ một lỗi không có nghĩa là không có vấn đề. Tuy nhiên, nó có thể bắt được rất nhiều. Hãy thử chạy nó trên các ví dụ khác về mã unsafe trong chương này và xem nó nói gì!

Bạn có thể tìm hiểu thêm về Miri tại [kho GitHub của nó][miri].

<!-- Old headings. Do not remove or links may break. -->

<a id="when-to-use-unsafe-code"></a>

### Dùng mã Unsafe đúng cách {#using-unsafe-code-correctly}

Dùng `unsafe` để dùng một trong năm siêu năng lực vừa thảo luận không sai hay thậm chí không bị phản đối, nhưng khó làm mã `unsafe` đúng hơn vì trình biên dịch không thể giúp duy trì an toàn bộ nhớ. Khi bạn có lý do để dùng mã `unsafe`, bạn có thể làm vậy, và việc có chú thích `unsafe` tường minh giúp dễ truy tìm nguồn gốc của các vấn đề khi chúng xảy ra. Bất cứ khi nào bạn viết mã unsafe, bạn có thể dùng Miri để giúp bạn tự tin hơn rằng mã bạn đã viết duy trì các quy tắc của Rust.

Để khám phá sâu hơn nhiều về cách làm việc hiệu quả với unsafe Rust, hãy đọc hướng dẫn chính thức của Rust về `unsafe`, [The Rustonomicon][nomicon].

[dangling-references]: ch04-02-references-and-borrowing.html#dangling-references
[ABI]: ../reference/items/external-blocks.html#abi
[constants]: ch03-01-variables-and-mutability.html#declaring-constants
[send-and-sync]: ch16-04-extensible-concurrency-sync-and-send.html
[the-slice-type]: ch04-03-slices.html#the-slice-type
[unions]: ../reference/items/unions.html
[miri]: https://github.com/rust-lang/miri
[editions]: appendix-05-editions.html
[nightly]: appendix-07-nightly-rust.html
[nomicon]: https://doc.rust-lang.org/nomicon/
