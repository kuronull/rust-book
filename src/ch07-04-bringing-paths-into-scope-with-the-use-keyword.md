## Đưa đường dẫn vào phạm vi với từ khóa `use` {#bringing-paths-into-scope-with-the-use-keyword}

Việc phải viết ra các đường dẫn để gọi hàm có thể gây cảm giác bất tiện và lặp đi lặp lại. Trong Listing 7-7, dù chúng ta chọn đường dẫn tuyệt đối hay tương đối đến hàm `add_to_waitlist`, mỗi lần muốn gọi
`add_to_waitlist` chúng ta đều phải chỉ định cả `front_of_house` và `hosting`. May mắn là có một cách để đơn giản hóa quá trình này: chúng ta có thể tạo một lối tắt đến một đường dẫn bằng từ khóa `use` một lần rồi dùng
tên ngắn hơn ở mọi nơi khác trong phạm vi.

Trong Listing 7-11, chúng ta đưa module `crate::front_of_house::hosting` vào phạm vi của hàm `eat_at_restaurant` để chúng ta chỉ phải chỉ định `hosting::add_to_waitlist` để gọi hàm `add_to_waitlist` trong
`eat_at_restaurant`.

<Listing number="7-11" file-name="src/lib.rs" caption="Đưa một module vào phạm vi bằng `use`">

```rust,noplayground,test_harness
{{#rustdoc_include ../listings/ch07-managing-growing-projects/listing-07-11/src/lib.rs}}
```

</Listing>

Thêm `use` và một đường dẫn vào một phạm vi tương tự như tạo một liên kết tượng trưng (symbolic link) trong hệ thống file. Bằng cách thêm `use crate::front_of_house::hosting` vào crate root, `hosting` giờ là một tên hợp
lệ trong phạm vi đó, giống như thể module `hosting` đã được định nghĩa trong crate root. Các đường dẫn được đưa vào phạm vi bằng `use` cũng được kiểm tra tính riêng tư, như mọi đường dẫn khác.

Lưu ý rằng `use` chỉ tạo lối tắt cho phạm vi cụ thể nơi `use` xuất hiện. Listing 7-12 chuyển hàm `eat_at_restaurant` vào một module con mới tên `customer`, module này khi đó là một phạm vi khác với câu lệnh `use`, nên
thân hàm sẽ không biên dịch được.

<Listing number="7-12" file-name="src/lib.rs" caption="Một câu lệnh `use` chỉ áp dụng trong phạm vi mà nó nằm.">

```rust,noplayground,test_harness,does_not_compile,ignore
{{#rustdoc_include ../listings/ch07-managing-growing-projects/listing-07-12/src/lib.rs}}
```

</Listing>

Lỗi trình biên dịch cho thấy lối tắt không còn áp dụng trong module `customer`:

```console
{{#include ../listings/ch07-managing-growing-projects/listing-07-12/output.txt}}
```

Lưu ý rằng cũng có một cảnh báo là `use` không còn được dùng trong phạm vi của nó! Để sửa vấn đề này, hãy chuyển `use` vào bên trong module `customer` luôn, hoặc tham chiếu lối tắt trong module cha bằng
`super::hosting` bên trong module con `customer`.

### Tạo đường dẫn `use` theo thông lệ {#creating-idiomatic-use-paths}

Trong Listing 7-11, bạn có thể đã thắc mắc vì sao chúng ta chỉ định `use crate::front_of_house::hosting` rồi gọi `hosting::add_to_waitlist` trong `eat_at_restaurant`, thay vì chỉ định đường dẫn `use` đến tận hàm
`add_to_waitlist` để đạt cùng kết quả, như trong Listing 7-13.

<Listing number="7-13" file-name="src/lib.rs" caption="Đưa hàm `add_to_waitlist` vào phạm vi bằng `use`, không theo thông lệ">

```rust,noplayground,test_harness
{{#rustdoc_include ../listings/ch07-managing-growing-projects/listing-07-13/src/lib.rs}}
```

</Listing>

Dù cả Listing 7-11 và Listing 7-13 hoàn thành cùng một tác vụ, Listing 7-11 là cách theo thông lệ để đưa một hàm vào phạm vi bằng `use`. Đưa module cha của hàm vào phạm vi bằng `use` nghĩa là chúng ta phải chỉ định
module cha khi gọi hàm. Việc chỉ định module cha khi gọi hàm làm rõ rằng hàm không được định nghĩa cục bộ trong khi vẫn giảm thiểu lặp lại đường dẫn đầy đủ. Mã trong Listing 7-13 không rõ ràng về nơi `add_to_waitlist`
được định nghĩa.

Mặt khác, khi đưa struct, enum và các mục khác vào bằng `use`, thông lệ là chỉ định đường dẫn đầy đủ. Listing 7-14 cho thấy cách theo thông lệ để đưa struct `HashMap` của thư viện chuẩn vào phạm vi của một binary
crate.

<Listing number="7-14" file-name="src/main.rs" caption="Đưa `HashMap` vào phạm vi theo thông lệ">

```rust
{{#rustdoc_include ../listings/ch07-managing-growing-projects/listing-07-14/src/main.rs}}
```

</Listing>

Không có lý do mạnh mẽ nào đằng sau thông lệ này: nó chỉ là quy ước đã hình thành, và mọi người đã quen với việc đọc và viết mã Rust theo cách này.

Ngoại lệ của thông lệ này là nếu chúng ta đưa hai mục cùng tên vào phạm vi bằng các câu lệnh `use`, vì Rust không cho phép điều đó. Listing 7-15 cho thấy cách đưa hai kiểu `Result` có cùng tên nhưng khác module cha
vào phạm vi, và cách tham chiếu đến chúng.

<Listing number="7-15" file-name="src/lib.rs" caption="Đưa hai kiểu cùng tên vào cùng một phạm vi đòi hỏi dùng module cha của chúng.">

```rust,noplayground
{{#rustdoc_include ../listings/ch07-managing-growing-projects/listing-07-15/src/lib.rs:here}}
```

</Listing>

Như bạn thấy, việc dùng các module cha phân biệt hai kiểu `Result`. Nếu thay vào đó chúng ta chỉ định `use std::fmt::Result` và `use std::io::Result`, chúng ta sẽ có hai kiểu `Result` trong cùng một phạm vi, và Rust
sẽ không biết chúng ta muốn nói kiểu nào khi dùng `Result`.

### Đặt tên mới với từ khóa `as` {#providing-new-names-with-the-as-keyword}

Có một giải pháp khác cho vấn đề đưa hai kiểu cùng tên vào cùng một phạm vi bằng `use`: sau đường dẫn, chúng ta có thể chỉ định `as` và một tên cục bộ mới, hay _bí danh (alias)_, cho kiểu. Listing 7-16 cho thấy một
cách khác để viết mã trong Listing 7-15 bằng cách đổi tên một trong hai kiểu `Result` bằng `as`.

<Listing number="7-16" file-name="src/lib.rs" caption="Đổi tên một kiểu khi đưa nó vào phạm vi bằng từ khóa `as`">

```rust,noplayground
{{#rustdoc_include ../listings/ch07-managing-growing-projects/listing-07-16/src/lib.rs:here}}
```

</Listing>

Trong câu lệnh `use` thứ hai, chúng ta chọn tên mới `IoResult` cho kiểu `std::io::Result`, tên này sẽ không xung đột với `Result` từ `std::fmt` mà chúng ta cũng đã đưa vào phạm vi. Listing 7-15 và Listing 7-16 đều
được coi là theo thông lệ, nên lựa chọn là tùy bạn!

### Tái xuất tên với `pub use` {#re-exporting-names-with-pub-use}

Khi chúng ta đưa một tên vào phạm vi bằng từ khóa `use`, tên đó là private đối với phạm vi mà chúng ta đã import nó vào. Để cho phép mã bên ngoài phạm vi đó tham chiếu đến tên đó như thể nó được định nghĩa trong phạm
vi đó, chúng ta có thể kết hợp `pub` và `use`. Kỹ thuật này được gọi là _tái xuất (re-exporting)_ vì chúng ta đang đưa một mục vào phạm vi nhưng cũng làm mục đó có sẵn cho người khác đưa vào phạm vi của họ.

Listing 7-17 cho thấy mã trong Listing 7-11 với `use` trong module gốc được đổi thành `pub use`.

<Listing number="7-17" file-name="src/lib.rs" caption="Làm một tên có sẵn cho bất kỳ mã nào dùng từ một phạm vi mới bằng `pub use`">

```rust,noplayground,test_harness
{{#rustdoc_include ../listings/ch07-managing-growing-projects/listing-07-17/src/lib.rs}}
```

</Listing>

Trước thay đổi này, mã bên ngoài sẽ phải gọi hàm `add_to_waitlist` bằng đường dẫn `restaurant::front_of_house::hosting::add_to_waitlist()`, điều này cũng đòi hỏi module `front_of_house` phải được đánh dấu `pub`. Giờ
`pub use` này đã tái xuất module `hosting` từ module gốc, mã bên ngoài có thể dùng đường dẫn `restaurant::hosting::add_to_waitlist()` thay thế.

Tái xuất hữu ích khi cấu trúc nội bộ của mã khác với cách các lập trình viên gọi mã của bạn nghĩ về miền. Ví dụ, trong phép ẩn dụ nhà hàng này, những người điều hành nhà hàng nghĩ về “front of house” và “back of
house”. Nhưng khách hàng đến nhà hàng có lẽ sẽ không nghĩ về các phần của nhà hàng theo những thuật ngữ đó. Với `pub use`, chúng ta có thể viết mã với một cấu trúc nhưng phơi bày một cấu trúc khác. Làm vậy giúp thư viện
của chúng ta được tổ chức tốt cho cả lập trình viên làm việc trên thư viện và lập trình viên gọi thư viện. Chúng ta sẽ xem một ví dụ khác về `pub use` và cách nó ảnh hưởng đến tài liệu của crate của bạn trong [“Xuất
một API công khai thuận tiện”][ch14-pub-use]<!-- ignore --> ở Chương 14.

### Dùng package bên ngoài {#using-external-packages}

Ở Chương 2, chúng ta đã lập trình dự án trò chơi đoán số dùng một package bên ngoài tên `rand` để lấy số ngẫu nhiên. Để dùng `rand` trong dự án, chúng ta đã thêm dòng này vào _Cargo.toml_:

<!-- When updating the version of `rand` used, also update the version of
`rand` used in these files so they all match:

* ch01-01-installation.md
* ch02-00-guessing-game-tutorial.md
* ch14-03-cargo-workspaces.md
-->

<Listing file-name="Cargo.toml">

```toml
{{#include ../listings/ch02-guessing-game-tutorial/listing-02-02/Cargo.toml:9:}}
```

</Listing>

Thêm `rand` làm dependency trong _Cargo.toml_ bảo Cargo tải package `rand` và mọi dependency từ [crates.io](https://crates.io/) và làm cho `rand` có sẵn trong dự án của chúng ta.

Sau đó, để đưa các định nghĩa của `rand` vào phạm vi của package, chúng ta thêm một dòng `use` bắt đầu bằng tên crate, `rand`, và liệt kê các mục chúng ta muốn đưa vào phạm vi. Hãy nhớ rằng trong [“Sinh một số ngẫu
nhiên”][rand]<!-- ignore --> ở Chương 2, chúng ta đã đưa các mục trong module `rand::prelude` vào phạm vi và gọi hàm `rand::rng`:

```rust,ignore
{{#rustdoc_include ../listings/ch02-guessing-game-tutorial/listing-02-03/src/main.rs:ch07-04}}
```

Các thành viên của cộng đồng Rust đã cung cấp nhiều package tại [crates.io](https://crates.io/), và việc kéo bất kỳ package nào trong số đó vào package của bạn bao gồm các bước tương tự: liệt kê chúng trong file
_Cargo.toml_ của package và dùng `use` để đưa các mục từ crate của chúng vào phạm vi.

Lưu ý rằng thư viện chuẩn `std` cũng là một crate bên ngoài package của chúng ta. Vì thư viện chuẩn được phân phối cùng ngôn ngữ Rust, chúng ta không cần sửa _Cargo.toml_ để bao gồm `std`. Nhưng chúng ta cần tham chiếu
đến nó bằng `use` để đưa các mục từ đó vào phạm vi của package. Ví dụ, với `HashMap` chúng ta sẽ dùng dòng này:

```rust
use std::collections::HashMap;
```

Đây là một đường dẫn tuyệt đối bắt đầu bằng `std`, tên của crate thư viện chuẩn.

<!-- Old headings. Do not remove or links may break. -->

<a id="using-nested-paths-to-clean-up-large-use-lists"></a>

### Dùng đường dẫn lồng nhau để dọn dẹp danh sách `use` lớn {#using-nested-paths-to-clean-up-use-lists}

Nếu chúng ta dùng nhiều mục được định nghĩa trong cùng một crate hoặc cùng một module, việc liệt kê mỗi mục trên một dòng riêng có thể chiếm nhiều không gian dọc trong file của chúng ta. Ví dụ, hai câu lệnh `use` mà
chúng ta có trong trò chơi đoán số ở Listing 2-4 đưa các mục từ `std` vào phạm vi:

<Listing file-name="src/main.rs">

```rust,ignore
{{#rustdoc_include ../listings/ch07-managing-growing-projects/no-listing-01-use-std-unnested/src/main.rs:here}}
```

</Listing>

Thay vào đó, chúng ta có thể dùng đường dẫn lồng nhau để đưa các mục giống nhau vào phạm vi trong một dòng. Chúng ta làm điều này bằng cách chỉ định phần chung của đường dẫn, theo sau là hai dấu hai chấm, rồi dấu ngoặc
nhọn bao quanh danh sách các phần của đường dẫn khác nhau, như trong Listing 7-18.

<Listing number="7-18" file-name="src/main.rs" caption="Chỉ định một đường dẫn lồng nhau để đưa nhiều mục có cùng tiền tố vào phạm vi">

```rust,ignore
{{#rustdoc_include ../listings/ch07-managing-growing-projects/listing-07-18/src/main.rs:here}}
```

</Listing>

Trong các chương trình lớn hơn, việc đưa nhiều mục từ cùng một crate hoặc module vào phạm vi bằng đường dẫn lồng nhau có thể giảm đáng kể số lượng câu lệnh `use` riêng biệt cần thiết!

Chúng ta có thể dùng đường dẫn lồng nhau ở bất kỳ cấp nào trong một đường dẫn, điều này hữu ích khi kết hợp hai câu lệnh `use` có chung một đường dẫn con. Ví dụ, Listing 7-19 cho thấy hai câu lệnh `use`: một câu đưa
`std::io` vào phạm vi và một câu đưa `std::io::Write` vào phạm vi.

<Listing number="7-19" file-name="src/lib.rs" caption="Hai câu lệnh `use` trong đó một câu là đường dẫn con của câu kia">

```rust,noplayground
{{#rustdoc_include ../listings/ch07-managing-growing-projects/listing-07-19/src/lib.rs}}
```

</Listing>

Phần chung của hai đường dẫn này là `std::io`, và đó là toàn bộ đường dẫn đầu tiên. Để gộp hai đường dẫn này thành một câu lệnh `use`, chúng ta có thể dùng `self` trong đường dẫn lồng nhau, như trong Listing 7-20.

<Listing number="7-20" file-name="src/lib.rs" caption="Kết hợp các đường dẫn trong Listing 7-19 thành một câu lệnh `use`">

```rust,noplayground
{{#rustdoc_include ../listings/ch07-managing-growing-projects/listing-07-20/src/lib.rs}}
```

</Listing>

Dòng này đưa `std::io` và `std::io::Write` vào phạm vi.

<!-- Old headings. Do not remove or links may break. -->

<a id="the-glob-operator"></a>

### Import các mục bằng toán tử Glob {#importing-items-with-the-glob-operator}

Nếu chúng ta muốn đưa _tất cả_ các mục public được định nghĩa trong một đường dẫn vào phạm vi, chúng ta có thể chỉ định đường dẫn đó theo sau là toán tử glob `*`:

```rust
use std::collections::*;
```

Câu lệnh `use` này đưa tất cả các mục public được định nghĩa trong `std::collections` vào phạm vi hiện tại. Hãy cẩn thận khi dùng toán tử glob! Glob có thể làm khó phân biệt những tên nào đang ở trong phạm vi và tên được
dùng trong chương trình của bạn được định nghĩa ở đâu. Ngoài ra, nếu dependency thay đổi các định nghĩa của nó, những gì bạn đã import cũng thay đổi theo, điều này có thể dẫn đến lỗi trình biên dịch khi bạn nâng cấp
dependency nếu dependency thêm một định nghĩa cùng tên với một định nghĩa của bạn trong cùng phạm vi, chẳng hạn.

Toán tử glob thường được dùng khi kiểm thử để đưa mọi thứ đang được kiểm thử vào module `tests`; chúng ta sẽ nói về điều đó trong [“Cách viết kiểm thử”][writing-tests]<!-- ignore --> ở Chương 11. Toán tử glob cũng
đôi khi được dùng như một phần của mẫu prelude: xem [tài liệu thư viện chuẩn](../std/prelude/index.html#other-preludes)<!-- ignore --> để biết thêm thông tin về mẫu đó.

[ch14-pub-use]: ch14-02-publishing-to-crates-io.html#exporting-a-convenient-public-api
[rand]: ch02-00-guessing-game-tutorial.html#generating-a-random-number
[writing-tests]: ch11-01-writing-tests.html#how-to-write-tests
