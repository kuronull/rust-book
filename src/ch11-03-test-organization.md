## Tổ chức kiểm thử {#test-organization}

Như đã đề cập ở đầu chương, kiểm thử là một ngành phức tạp, và những người khác nhau dùng thuật ngữ và cách tổ chức khác nhau. Cộng đồng Rust nghĩ về kiểm thử theo hai loại chính: unit test và integration test. _Unit test_ nhỏ và tập trung hơn, kiểm thử một module riêng biệt tại một thời điểm, và có thể kiểm thử các giao diện private. _Integration test_ hoàn toàn nằm ngoài thư viện của bạn và dùng mã của bạn theo cùng cách như bất kỳ mã bên ngoài nào khác, chỉ dùng giao diện public và có khả năng thực thi nhiều module trong mỗi kiểm thử.

Viết cả hai loại kiểm thử là quan trọng để đảm bảo rằng các phần của thư viện của bạn đang làm những gì bạn mong đợi, riêng lẻ và cùng nhau.

### Unit test {#unit-tests}

Mục đích của unit test là kiểm thử từng đơn vị mã một cách tách biệt với phần còn lại của mã để nhanh chóng xác định chính xác mã hoạt động và không hoạt động như mong đợi ở đâu. Bạn sẽ đặt unit test trong thư mục _src_ trong mỗi file với mã mà chúng đang kiểm thử. Quy ước là tạo một module tên `tests` trong mỗi file để chứa các hàm kiểm thử và chú thích module bằng `cfg(test)`.

#### Module `tests` và `#[cfg(test)]` {#the-tests-module-and-cfgtest}

Chú thích `#[cfg(test)]` trên module `tests` cho Rust biết chỉ biên dịch và chạy mã kiểm thử khi bạn chạy `cargo test`, không phải khi bạn chạy `cargo build`. Điều này tiết kiệm thời gian biên dịch khi bạn chỉ muốn build thư viện và tiết kiệm dung lượng trong artifact đã biên dịch kết quả vì các kiểm thử không được bao gồm. Bạn sẽ thấy rằng vì integration test nằm trong một thư mục khác, chúng không cần chú thích `#[cfg(test)]`. Tuy nhiên, vì unit test nằm trong cùng các file với mã, bạn sẽ dùng `#[cfg(test)]` để chỉ định rằng chúng không nên được bao gồm trong kết quả biên dịch.

Hãy nhớ rằng khi chúng ta tạo dự án `adder` mới ở mục đầu tiên của chương này, Cargo đã sinh ra mã này cho chúng ta:

<span class="filename">Tên file: src/lib.rs</span>

```rust,noplayground
{{#rustdoc_include ../listings/ch11-writing-automated-tests/listing-11-01/src/lib.rs}}
```

Trên module `tests` được tự động sinh ra, thuộc tính `cfg` là viết tắt của _configuration_ (cấu hình) và cho Rust biết rằng mục theo sau chỉ nên được bao gồm với một tùy chọn cấu hình nhất định. Trong trường hợp này, tùy chọn cấu hình là `test`, được Rust cung cấp để biên dịch và chạy kiểm thử. Bằng cách dùng thuộc tính `cfg`, Cargo chỉ biên dịch mã kiểm thử của chúng ta nếu chúng ta chủ động chạy kiểm thử bằng `cargo test`. Điều này bao gồm mọi hàm trợ giúp có thể nằm trong module này, ngoài các hàm được chú thích bằng `#[test]`.

<!-- Old headings. Do not remove or links may break. -->

<a id="testing-private-functions"></a>

#### Kiểm thử hàm private {#private-function-tests}

Có sự tranh luận trong cộng đồng kiểm thử về việc có nên kiểm thử trực tiếp các hàm private hay không, và các ngôn ngữ khác làm cho việc kiểm thử hàm private trở nên khó khăn hoặc bất khả thi. Bất kể bạn theo tư tưởng kiểm thử nào, các quy tắc về tính riêng tư của Rust cho phép bạn kiểm thử hàm private. Hãy xét mã trong Listing 11-12 với hàm private `internal_adder`.

<Listing number="11-12" file-name="src/lib.rs" caption="Kiểm thử một hàm private">

```rust,noplayground
{{#rustdoc_include ../listings/ch11-writing-automated-tests/listing-11-12/src/lib.rs}}
```

</Listing>

Lưu ý rằng hàm `internal_adder` không được đánh dấu `pub`. Kiểm thử chỉ là mã Rust, và module `tests` chỉ là một module khác. Như chúng ta đã thảo luận trong [“Đường dẫn để tham chiếu đến một mục trong cây Module”][paths]<!-- ignore -->, các mục trong module con có thể dùng các mục trong các module tổ tiên của chúng. Trong kiểm thử này, chúng ta đưa tất cả các mục thuộc module cha của module `tests` vào phạm vi bằng `use super::*`, rồi kiểm thử có thể gọi `internal_adder`. Nếu bạn không nghĩ nên kiểm thử hàm private, không có gì trong Rust sẽ ép buộc bạn làm vậy.

### Integration test {#integration-tests}

Trong Rust, integration test hoàn toàn nằm ngoài thư viện của bạn. Chúng dùng thư viện của bạn theo cùng cách như bất kỳ mã nào khác, nghĩa là chúng chỉ có thể gọi các hàm là một phần của API công khai của thư viện. Mục đích của chúng là kiểm thử xem nhiều phần của thư viện có hoạt động cùng nhau đúng cách không. Các đơn vị mã hoạt động đúng khi đứng riêng có thể có vấn đề khi được tích hợp, nên độ bao phủ kiểm thử của mã đã tích hợp cũng quan trọng. Để tạo integration test, trước tiên bạn cần một thư mục _tests_.

#### Thư mục _tests_ {#the-tests-directory}

Chúng ta tạo một thư mục _tests_ ở cấp cao nhất của thư mục dự án, cạnh _src_. Cargo biết tìm các file integration test trong thư mục này. Sau đó chúng ta có thể tạo bao nhiêu file kiểm thử tùy ý, và Cargo sẽ biên dịch từng file như một crate riêng lẻ.

Hãy tạo một integration test. Với mã trong Listing 11-12 vẫn nằm trong file _src/lib.rs_, hãy tạo một thư mục _tests_, và tạo một file mới tên _tests/integration_test.rs_. Cấu trúc thư mục của bạn sẽ trông như sau:

```text
adder
├── Cargo.lock
├── Cargo.toml
├── src
│   └── lib.rs
└── tests
    └── integration_test.rs
```

Nhập mã trong Listing 11-13 vào file _tests/integration_test.rs_.

<Listing number="11-13" file-name="tests/integration_test.rs" caption="Một integration test của một hàm trong crate `adder`">

```rust,ignore
{{#rustdoc_include ../listings/ch11-writing-automated-tests/listing-11-13/tests/integration_test.rs}}
```

</Listing>

Mỗi file trong thư mục _tests_ là một crate riêng, nên chúng ta cần đưa thư viện của chúng ta vào phạm vi của từng crate kiểm thử. Vì lý do đó, chúng ta thêm `use adder::add_two;` ở đầu mã, điều chúng ta không cần trong unit test.

Chúng ta không cần chú thích bất kỳ mã nào trong _tests/integration_test.rs_ bằng `#[cfg(test)]`. Cargo xử lý thư mục _tests_ một cách đặc biệt và chỉ biên dịch các file trong thư mục này khi chúng ta chạy `cargo test`. Hãy chạy `cargo test` ngay bây giờ:

```console
{{#include ../listings/ch11-writing-automated-tests/listing-11-13/output.txt}}
```

Ba phần của kết quả bao gồm unit test, integration test và doc test. Lưu ý rằng nếu bất kỳ kiểm thử nào trong một phần thất bại, các phần sau sẽ không được chạy. Ví dụ, nếu một unit test thất bại, sẽ không có kết quả nào cho integration test và doc test, vì các kiểm thử đó chỉ được chạy nếu tất cả unit test đều đạt.

Phần đầu tiên cho unit test giống những gì chúng ta đã thấy: một dòng cho mỗi unit test (một cái tên `internal` mà chúng ta đã thêm trong Listing 11-12) rồi một dòng tóm tắt cho unit test.

Phần integration test bắt đầu bằng dòng `Running tests/integration_test.rs`. Tiếp theo, có một dòng cho mỗi hàm kiểm thử trong integration test đó và một dòng tóm tắt kết quả của integration test ngay trước khi phần `Doc-tests adder` bắt đầu.

Mỗi file integration test có phần riêng của nó, nên nếu chúng ta thêm nhiều file trong thư mục _tests_, sẽ có nhiều phần integration test hơn.

Chúng ta vẫn có thể chạy một hàm integration test cụ thể bằng cách chỉ định tên hàm kiểm thử làm đối số cho `cargo test`. Để chạy tất cả các kiểm thử trong một file integration test cụ thể, hãy dùng đối số `--test` của `cargo test` theo sau là tên file:

```console
{{#include ../listings/ch11-writing-automated-tests/output-only-05-single-integration/output.txt}}
```

Lệnh này chỉ chạy các kiểm thử trong file _tests/integration_test.rs_.

#### Submodule trong integration test {#submodules-in-integration-tests}

Khi bạn thêm nhiều integration test, bạn có thể muốn tạo nhiều file hơn trong thư mục _tests_ để giúp tổ chức chúng; ví dụ, bạn có thể nhóm các hàm kiểm thử theo chức năng chúng đang kiểm thử. Như đã đề cập trước đó, mỗi file trong thư mục _tests_ được biên dịch như một crate riêng biệt, hữu ích để tạo các phạm vi riêng nhằm bắt chước sát hơn cách người dùng cuối sẽ dùng crate của bạn. Tuy nhiên, điều này có nghĩa là các file trong thư mục _tests_ không có cùng hành vi như các file trong _src_, như bạn đã học ở Chương 7 về cách tách mã thành module và file.

Hành vi khác biệt của các file trong thư mục _tests_ dễ nhận thấy nhất khi bạn có một tập các hàm trợ giúp để dùng trong nhiều file integration test, và bạn cố làm theo các bước trong mục [“Tách Module ra các file riêng”][separating-modules-into-files]<!-- ignore --> của Chương 7 để tách chúng vào một module chung. Ví dụ, nếu chúng ta tạo _tests/common.rs_ và đặt một hàm tên `setup` vào đó, chúng ta có thể thêm một số mã vào `setup` mà chúng ta muốn gọi từ nhiều hàm kiểm thử trong nhiều file kiểm thử:

<span class="filename">Tên file: tests/common.rs</span>

```rust,noplayground
{{#rustdoc_include ../listings/ch11-writing-automated-tests/no-listing-12-shared-test-code-problem/tests/common.rs}}
```

Khi chạy lại các kiểm thử, chúng ta sẽ thấy một phần mới trong kết quả kiểm thử cho file _common.rs_, dù file này không chứa hàm kiểm thử nào cũng như chúng ta không gọi hàm `setup` từ bất kỳ đâu:

```console
{{#include ../listings/ch11-writing-automated-tests/no-listing-12-shared-test-code-problem/output.txt}}
```

Việc `common` xuất hiện trong kết quả kiểm thử với `running 0 tests` được hiển thị cho nó không phải điều chúng ta muốn. Chúng ta chỉ muốn chia sẻ một số mã với các file integration test khác. Để tránh `common` xuất hiện trong kết quả kiểm thử, thay vì tạo _tests/common.rs_, chúng ta sẽ tạo _tests/common/mod.rs_. Thư mục dự án giờ trông như sau:

```text
├── Cargo.lock
├── Cargo.toml
├── src
│   └── lib.rs
└── tests
    ├── common
    │   └── mod.rs
    └── integration_test.rs
```

Đây là quy ước đặt tên cũ hơn mà Rust cũng hiểu mà chúng ta đã đề cập trong [“Đường dẫn file thay thế”][alt-paths]<!-- ignore --> ở Chương 7. Đặt tên file theo cách này bảo Rust không coi module `common` là một file integration test. Khi chúng ta chuyển mã hàm `setup` vào _tests/common/mod.rs_ và xóa file _tests/common.rs_, phần trong kết quả kiểm thử sẽ không còn xuất hiện. Các file trong thư mục con của thư mục _tests_ không được biên dịch như các crate riêng biệt hoặc có phần trong kết quả kiểm thử.

Sau khi chúng ta đã tạo _tests/common/mod.rs_, chúng ta có thể dùng nó từ bất kỳ file integration test nào như một module. Đây là một ví dụ về việc gọi hàm `setup` từ kiểm thử `it_adds_two` trong _tests/integration_test.rs_:

<span class="filename">Tên file: tests/integration_test.rs</span>

```rust,ignore
{{#rustdoc_include ../listings/ch11-writing-automated-tests/no-listing-13-fix-shared-test-code-problem/tests/integration_test.rs}}
```

Lưu ý rằng khai báo `mod common;` giống với khai báo module mà chúng ta đã minh họa trong Listing 7-21. Sau đó, trong hàm kiểm thử, chúng ta có thể gọi hàm `common::setup()`.

#### Integration test cho Binary Crate {#integration-tests-for-binary-crates}

Nếu dự án của chúng ta là một binary crate chỉ chứa file _src/main.rs_ và không có file _src/lib.rs_, chúng ta không thể tạo integration test trong thư mục _tests_ và đưa các hàm được định nghĩa trong file _src/main.rs_ vào phạm vi bằng câu lệnh `use`. Chỉ library crate mới phơi bày các hàm mà các crate khác có thể dùng; binary crate được dự định để chạy độc lập.

Đây là một trong những lý do các dự án Rust cung cấp một binary có một file _src/main.rs_ đơn giản gọi logic nằm trong file _src/lib.rs_. Dùng cấu trúc đó, integration test _có thể_ kiểm thử library crate bằng `use` để làm cho chức năng quan trọng có sẵn. Nếu chức năng quan trọng hoạt động, lượng mã nhỏ trong file _src/main.rs_ cũng sẽ hoạt động, và lượng mã nhỏ đó không cần được kiểm thử.

## Tóm tắt {#summary}

Các tính năng kiểm thử của Rust cung cấp một cách chỉ định mã nên hoạt động như thế nào để đảm bảo nó tiếp tục hoạt động như bạn mong đợi, ngay cả khi bạn thay đổi. Unit test thực thi các phần khác nhau của thư viện một cách riêng biệt và có thể kiểm thử các chi tiết cài đặt private. Integration test kiểm tra rằng nhiều phần của thư viện hoạt động cùng nhau đúng cách, và chúng dùng API công khai của thư viện để kiểm thử mã theo cùng cách mã bên ngoài sẽ dùng nó. Dù hệ thống kiểu và các quy tắc ownership của Rust giúp ngăn một số loại lỗi, kiểm thử vẫn quan trọng để giảm các lỗi logic liên quan đến cách mã của bạn được mong đợi hoạt động.

Hãy kết hợp kiến thức bạn đã học trong chương này và các chương trước để làm việc với một dự án!

[paths]: ch07-03-paths-for-referring-to-an-item-in-the-module-tree.html
[separating-modules-into-files]: ch07-05-separating-modules-into-different-files.html
[alt-paths]: ch07-05-separating-modules-into-different-files.html#alternate-file-paths
