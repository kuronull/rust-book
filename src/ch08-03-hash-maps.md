## Lưu khóa cùng giá trị liên kết trong Hash Map {#storing-keys-with-associated-values-in-hash-maps}

Collection phổ biến cuối cùng của chúng ta là hash map. Kiểu `HashMap<K, V>` lưu một ánh xạ từ các khóa kiểu `K` đến các giá trị kiểu `V` bằng một _hàm băm (hashing function)_, quyết định cách nó đặt các khóa và giá trị này vào
bộ nhớ. Nhiều ngôn ngữ lập trình hỗ trợ loại cấu trúc dữ liệu này, nhưng chúng thường dùng tên khác, chẳng hạn _hash_, _map_, _object_, _hash table_, _dictionary_ hoặc _associative array_, chỉ kể một vài cái tên.

Hash map hữu ích khi bạn muốn tra cứu dữ liệu không phải bằng chỉ số, như với vector, mà bằng một khóa có thể thuộc bất kỳ kiểu nào. Ví dụ, trong một trò chơi, bạn có thể theo dõi điểm của mỗi đội trong một hash map trong đó mỗi
khóa là tên một đội và các giá trị là điểm của mỗi đội. Với tên một đội, bạn có thể lấy điểm của đội đó.

Chúng ta sẽ đi qua API cơ bản của hash map trong mục này, nhưng còn nhiều thứ hay ho khác ẩn trong các hàm được thư viện chuẩn định nghĩa trên `HashMap<K, V>`. Như mọi khi, hãy xem tài liệu thư viện chuẩn để biết thêm thông tin.

### Tạo một Hash Map mới {#creating-a-new-hash-map}

Một cách để tạo hash map rỗng là dùng `new` và thêm phần tử bằng `insert`. Trong Listing 8-20, chúng ta theo dõi điểm của hai đội tên _Blue_ và _Yellow_. Đội Blue bắt đầu với 10 điểm, và đội Yellow bắt đầu với 50.

<Listing number="8-20" caption="Tạo một hash map mới và chèn một số khóa và giá trị">

```rust
{{#rustdoc_include ../listings/ch08-common-collections/listing-08-20/src/main.rs:here}}
```

</Listing>

Lưu ý rằng chúng ta cần `use` `HashMap` từ phần collection của thư viện chuẩn trước. Trong ba collection phổ biến của chúng ta, collection này ít được dùng nhất, nên nó không nằm trong các tính năng được đưa vào phạm vi tự động
trong prelude. Hash map cũng có ít hỗ trợ hơn từ thư viện chuẩn; chẳng hạn không có macro tích hợp để tạo chúng.

Giống như vector, hash map lưu dữ liệu của chúng trên heap. `HashMap` này có các khóa kiểu `String` và các giá trị kiểu `i32`. Giống như vector, hash map là đồng nhất: tất cả các khóa phải cùng kiểu, và tất cả các giá trị phải cùng
kiểu.

### Truy cập giá trị trong Hash Map {#accessing-values-in-a-hash-map}

Chúng ta có thể lấy một giá trị ra khỏi hash map bằng cách đưa khóa của nó cho phương thức `get`, như trong Listing 8-21.

<Listing number="8-21" caption="Truy cập điểm của đội Blue được lưu trong hash map">

```rust
{{#rustdoc_include ../listings/ch08-common-collections/listing-08-21/src/main.rs:here}}
```

</Listing>

Ở đây, `score` sẽ có giá trị liên kết với đội Blue, và kết quả sẽ là `10`. Phương thức `get` trả về một `Option<&V>`; nếu không có giá trị cho khóa đó trong hash map, `get` sẽ trả về `None`. Chương trình này xử lý `Option` bằng cách
gọi `copied` để nhận một `Option<i32>` thay vì `Option<&i32>`, rồi `unwrap_or` để đặt `score` bằng không nếu `scores` không có mục nào cho khóa đó.

Chúng ta có thể lặp qua từng cặp khóa-giá trị trong một hash map theo cách tương tự như với vector, bằng vòng lặp `for`:

```rust
{{#rustdoc_include ../listings/ch08-common-collections/no-listing-03-iterate-over-hashmap/src/main.rs:here}}
```

Mã này sẽ in từng cặp theo thứ tự tùy ý:

```text
Yellow: 50
Blue: 10
```

<!-- Old headings. Do not remove or links may break. -->

<a id="hash-maps-and-ownership"></a>

### Quản lý ownership trong Hash Map {#managing-ownership-in-hash-maps}

Với các kiểu cài đặt trait `Copy`, như `i32`, các giá trị được sao chép vào hash map. Với các giá trị có ownership như `String`, các giá trị sẽ bị move và hash map sẽ là chủ sở hữu của các giá trị đó, như được minh họa trong
Listing 8-22.

<Listing number="8-22" caption="Cho thấy khóa và giá trị thuộc sở hữu của hash map một khi chúng được chèn vào">

```rust
{{#rustdoc_include ../listings/ch08-common-collections/listing-08-22/src/main.rs:here}}
```

</Listing>

Chúng ta không thể dùng các biến `field_name` và `field_value` sau khi chúng bị move vào hash map bằng lời gọi `insert`.

Nếu chúng ta chèn các tham chiếu đến giá trị vào hash map, các giá trị sẽ không bị move vào hash map. Các giá trị mà tham chiếu trỏ tới phải hợp lệ ít nhất chừng nào hash map còn hợp lệ. Chúng ta sẽ nói thêm về những vấn đề này trong
[“Kiểm tra tính hợp lệ của tham chiếu với Lifetime”][validating-references-with-lifetimes]<!-- ignore --> ở Chương 10.

### Cập nhật một Hash Map {#updating-a-hash-map}

Dù số cặp khóa và giá trị có thể tăng lên, mỗi khóa duy nhất chỉ có thể có một giá trị liên kết tại một thời điểm (nhưng không phải ngược lại: ví dụ, cả đội Blue và đội Yellow đều có thể có giá trị `10` được lưu trong hash map
`scores`).

Khi bạn muốn thay đổi dữ liệu trong hash map, bạn phải quyết định cách xử lý trường hợp một khóa đã có giá trị được gán. Bạn có thể thay giá trị cũ bằng giá trị mới, hoàn toàn bỏ qua giá trị cũ. Bạn có thể giữ giá trị cũ và bỏ qua
giá trị mới, chỉ thêm giá trị mới nếu khóa _chưa_ có giá trị. Hoặc bạn có thể kết hợp giá trị cũ và giá trị mới. Hãy xem cách thực hiện từng cách này!

#### Ghi đè một giá trị {#overwriting-a-value}

Nếu chúng ta chèn một khóa và một giá trị vào hash map rồi chèn cùng khóa đó với một giá trị khác, giá trị liên kết với khóa đó sẽ bị thay thế. Dù mã trong Listing 8-23 gọi `insert` hai lần, hash map sẽ chỉ chứa một cặp khóa-giá
trị vì chúng ta chèn giá trị cho khóa của đội Blue cả hai lần.

<Listing number="8-23" caption="Thay thế một giá trị được lưu với một khóa cụ thể">

```rust
{{#rustdoc_include ../listings/ch08-common-collections/listing-08-23/src/main.rs:here}}
```

</Listing>

Mã này sẽ in `{"Blue": 25}`. Giá trị ban đầu `10` đã bị ghi đè.

<!-- Old headings. Do not remove or links may break. -->

<a id="only-inserting-a-value-if-the-key-has-no-value"></a>

#### Chỉ thêm khóa và giá trị nếu khóa chưa tồn tại {#adding-a-key-and-value-only-if-a-key-isnt-present}

Việc kiểm tra xem một khóa cụ thể đã tồn tại trong hash map với một giá trị hay chưa rồi thực hiện các hành động sau là phổ biến: nếu khóa tồn tại trong hash map, giá trị hiện có nên giữ nguyên; nếu khóa không tồn tại, hãy chèn nó
cùng một giá trị cho nó.

Hash map có một API đặc biệt cho việc này gọi là `entry` nhận khóa bạn muốn kiểm tra làm tham số. Giá trị trả về của phương thức `entry` là một enum gọi là `Entry` biểu diễn một giá trị có thể tồn tại hoặc không. Giả sử chúng ta
muốn kiểm tra xem khóa của đội Yellow có giá trị liên kết hay không. Nếu không, chúng ta muốn chèn giá trị `50`, và tương tự cho đội Blue. Dùng API `entry`, mã trông như Listing 8-24.

<Listing number="8-24" caption="Dùng phương thức `entry` để chỉ chèn nếu khóa chưa có giá trị">

```rust
{{#rustdoc_include ../listings/ch08-common-collections/listing-08-24/src/main.rs:here}}
```

</Listing>

Phương thức `or_insert` trên `Entry` được định nghĩa để trả về một tham chiếu khả biến đến giá trị của khóa `Entry` tương ứng nếu khóa đó tồn tại, và nếu không, nó chèn tham số làm giá trị mới cho khóa này và trả về một tham chiếu
khả biến đến giá trị mới. Kỹ thuật này gọn gàng hơn nhiều so với việc tự viết logic và, ngoài ra, phối hợp tốt hơn với borrow checker.

Chạy mã trong Listing 8-24 sẽ in `{"Yellow": 50, "Blue": 10}`. Lời gọi `entry` đầu tiên sẽ chèn khóa của đội Yellow với giá trị `50` vì đội Yellow chưa có giá trị. Lời gọi `entry` thứ hai sẽ không thay đổi hash map, vì đội Blue đã
có giá trị `10`.

#### Cập nhật một giá trị dựa trên giá trị cũ {#updating-a-value-based-on-the-old-value}

Một trường hợp sử dụng phổ biến khác của hash map là tra cứu giá trị của một khóa rồi cập nhật nó dựa trên giá trị cũ. Ví dụ, Listing 8-25 cho thấy mã đếm số lần mỗi từ xuất hiện trong một đoạn văn bản. Chúng ta dùng một hash
map với các từ làm khóa và tăng giá trị để theo dõi số lần chúng ta đã thấy từ đó. Nếu là lần đầu thấy một từ, chúng ta sẽ chèn giá trị `0` trước.

<Listing number="8-25" caption="Đếm số lần xuất hiện của các từ bằng hash map lưu từ và số đếm">

```rust
{{#rustdoc_include ../listings/ch08-common-collections/listing-08-25/src/main.rs:here}}
```

</Listing>

Mã này sẽ in `{"world": 2, "hello": 1, "wonderful": 1}`. Bạn có thể thấy các cặp khóa-giá trị giống nhau được in theo thứ tự khác: hãy nhớ từ [“Truy cập giá trị trong Hash Map”][access]<!-- ignore --> rằng việc lặp qua hash map
diễn ra theo thứ tự tùy ý.

Phương thức `split_whitespace` trả về một iterator trên các subslice, được ngăn cách bởi khoảng trắng, của giá trị trong `text`. Phương thức `or_insert` trả về một tham chiếu khả biến (`&mut V`) đến giá trị của khóa được chỉ định. Ở
đây, chúng ta lưu tham chiếu khả biến đó vào biến `count`, nên để gán cho giá trị đó, trước hết chúng ta phải giải tham chiếu `count` bằng dấu hoa thị (`*`). Tham chiếu khả biến đi ra khỏi phạm vi ở cuối vòng lặp `for`, nên tất cả các
thay đổi này đều an toàn và được các quy tắc borrowing cho phép.

### Hàm băm {#hashing-functions}

Theo mặc định, `HashMap` dùng một hàm băm gọi là _SipHash_ có thể chống lại các cuộc tấn công từ chối dịch vụ (DoS) liên quan đến bảng băm[^siphash]<!-- ignore -->. Đây không phải thuật toán băm nhanh nhất hiện có, nhưng sự đánh đổi để có
bảo mật tốt hơn đi kèm với sự giảm hiệu năng là xứng đáng. Nếu bạn profile mã của mình và thấy hàm băm mặc định quá chậm cho mục đích của bạn, bạn có thể chuyển sang hàm khác bằng cách chỉ định một hasher khác. _Hasher_ là một kiểu cài
đặt trait `BuildHasher`. Chúng ta sẽ nói về trait và cách cài đặt chúng ở [Chương 10][traits]<!-- ignore -->. Bạn không nhất thiết phải tự cài đặt hasher từ đầu; [crates.io](https://crates.io/)<!-- ignore --> có các thư viện do những người
dùng Rust khác chia sẻ cung cấp các hasher cài đặt nhiều thuật toán băm phổ biến.

[^siphash]: [https://en.wikipedia.org/wiki/SipHash](https://en.wikipedia.org/wiki/SipHash)

## Tóm tắt {#summary}

Vector, string và hash map sẽ cung cấp một lượng lớn chức năng cần thiết trong các chương trình khi bạn cần lưu, truy cập và sửa đổi dữ liệu. Đây là một số bài tập mà giờ bạn đã đủ khả năng giải:

1. Cho một danh sách các số nguyên, hãy dùng một vector và trả về trung vị (median) (khi được sắp xếp, giá trị ở vị trí giữa) và yếu vị (mode) (giá trị xuất hiện thường xuyên nhất; hash map sẽ hữu ích ở đây) của danh sách.
1. Chuyển các chuỗi sang Pig Latin. Phụ âm đầu tiên của mỗi từ được chuyển xuống cuối từ và thêm _ay_, nên _first_ trở thành _irst-fay_. Các từ bắt đầu bằng nguyên âm thì thêm _hay_ vào cuối thay thế (_apple_ trở thành
   _apple-hay_). Hãy nhớ các chi tiết về mã hóa UTF-8!
1. Dùng hash map và vector, hãy tạo một giao diện văn bản cho phép người dùng thêm tên nhân viên vào một phòng ban trong công ty; ví dụ, “Add Sally to Engineering” hoặc “Add Amir to Sales.” Sau đó, cho người dùng lấy danh sách tất cả
   mọi người trong một phòng ban hoặc tất cả mọi người trong công ty theo phòng ban, được sắp xếp theo thứ tự bảng chữ cái.

Tài liệu API thư viện chuẩn mô tả các phương thức mà vector, string và hash map có sẽ hữu ích cho các bài tập này!

Chúng ta đang đi vào các chương trình phức tạp hơn trong đó các thao tác có thể thất bại, nên đây là thời điểm hoàn hảo để thảo luận về xử lý lỗi. Chúng ta sẽ làm điều đó tiếp theo!

[validating-references-with-lifetimes]: ch10-03-lifetime-syntax.html#validating-references-with-lifetimes
[access]: #accessing-values-in-a-hash-map
[traits]: ch10-02-traits.html
