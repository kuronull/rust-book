## Xuất bản Crate lên Crates.io {#publishing-a-crate-to-cratesio}

Chúng ta đã dùng các package từ [crates.io](https://crates.io/)<!-- ignore --> làm dependency của dự án, nhưng bạn cũng có thể chia sẻ mã của mình với người khác bằng cách xuất bản các package của riêng bạn. Registry crate tại [crates.io](https://crates.io/)<!-- ignore --> phân phối mã nguồn của các package của bạn, nên nó chủ yếu lưu trữ mã mã nguồn mở.

Rust và Cargo có các tính năng giúp package đã xuất bản của bạn dễ được mọi người tìm thấy và dùng hơn. Chúng ta sẽ nói về một số tính năng này tiếp theo rồi giải thích cách xuất bản một package.

### Tạo các chú thích tài liệu hữu ích {#making-useful-documentation-comments}

Tài liệu hóa chính xác các package của bạn sẽ giúp người dùng khác biết cách và khi nào dùng chúng, nên đáng đầu tư thời gian để viết tài liệu. Ở Chương 3, chúng ta đã thảo luận cách chú thích mã Rust bằng hai dấu gạch chéo, `//`. Rust cũng có một loại chú thích đặc biệt cho tài liệu, được gọi tiện lợi là _chú thích tài liệu (documentation comment)_, sẽ tạo tài liệu HTML. HTML hiển thị nội dung của các chú thích tài liệu cho các mục API công khai nhằm dành cho các lập trình viên quan tâm đến việc biết cách _dùng_ crate của bạn thay vì crate của bạn được _cài đặt_ như thế nào.

Chú thích tài liệu dùng ba dấu gạch chéo, `///`, thay vì hai và hỗ trợ ký hiệu Markdown để định dạng văn bản. Hãy đặt chú thích tài liệu ngay trước mục mà chúng đang ghi tài liệu. Listing 14-1 cho thấy chú thích tài liệu cho một hàm `add_one` trong một crate tên `my_crate`.

<Listing number="14-1" file-name="src/lib.rs" caption="Một chú thích tài liệu cho một hàm">

```rust,ignore
{{#rustdoc_include ../listings/ch14-more-about-cargo/listing-14-01/src/lib.rs}}
```

</Listing>

Ở đây, chúng ta đưa ra mô tả về việc hàm `add_one` làm gì, bắt đầu một section với tiêu đề `Examples`, rồi cung cấp mã minh họa cách dùng hàm `add_one`. Chúng ta có thể tạo tài liệu HTML từ chú thích tài liệu này bằng cách chạy `cargo doc`. Lệnh này chạy công cụ `rustdoc` được phân phối cùng Rust và đặt tài liệu HTML được tạo ra trong thư mục _target/doc_.

Để tiện lợi, chạy `cargo doc --open` sẽ build HTML cho tài liệu của crate hiện tại của bạn (cũng như tài liệu cho tất cả dependency của crate của bạn) và mở kết quả trong trình duyệt web. Hãy điều hướng đến hàm `add_one` và bạn sẽ thấy văn bản trong các chú thích tài liệu được hiển thị như thế nào, như trong Hình 14-1.

<img alt="Tài liệu HTML được hiển thị cho hàm `add_one` của `my_crate`" src="img/trpl14-01.png" class="center" />

<span class="caption">Hình 14-1: Tài liệu HTML cho hàm `add_one`</span>

#### Các section thường dùng {#commonly-used-sections}

Chúng ta đã dùng tiêu đề Markdown `# Examples` trong Listing 14-1 để tạo một section trong HTML với tiêu đề “Examples.” Đây là một số section khác mà các tác giả crate thường dùng trong tài liệu của họ:

- **Panics**: Đây là các tình huống mà hàm đang được ghi tài liệu có thể panic. Người gọi hàm không muốn chương trình của họ panic nên đảm bảo họ không gọi hàm trong những tình huống này.
- **Errors**: Nếu hàm trả về một `Result`, mô tả các loại lỗi có thể xảy ra và những điều kiện nào có thể khiến các lỗi đó được trả về có thể hữu ích cho người gọi để họ có thể viết mã xử lý các loại lỗi khác nhau theo các cách khác nhau.
- **Safety**: Nếu hàm là `unsafe` để gọi (chúng ta thảo luận về unsafe ở Chương 20), nên có một section giải thích vì sao hàm là unsafe và đề cập các bất biến mà hàm mong đợi người gọi duy trì.

Hầu hết các chú thích tài liệu không cần tất cả các section này, nhưng đây là một danh sách kiểm tra tốt để nhắc bạn về các khía cạnh của mã mà người dùng sẽ quan tâm muốn biết.

#### Chú thích tài liệu làm kiểm thử {#documentation-comments-as-tests}

Thêm các khối mã ví dụ trong chú thích tài liệu của bạn có thể giúp minh họa cách dùng thư viện của bạn và có thêm một lợi ích: chạy `cargo test` sẽ chạy các ví dụ mã trong tài liệu của bạn như các kiểm thử! Không gì tốt hơn tài liệu có ví dụ. Nhưng không gì tệ hơn các ví dụ không hoạt động vì mã đã thay đổi kể từ khi tài liệu được viết. Nếu chúng ta chạy `cargo test` với tài liệu cho hàm `add_one` từ Listing 14-1, chúng ta sẽ thấy một section trong kết quả kiểm thử trông như sau:

<!-- manual-regeneration
cd listings/ch14-more-about-cargo/listing-14-01/
cargo test
copy just the doc-tests section below
-->

```text
   Doc-tests my_crate

running 1 test
test src/lib.rs - add_one (line 5) ... ok

test result: ok. 1 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out; finished in 0.27s
```

Giờ, nếu chúng ta thay đổi hàm hoặc ví dụ sao cho `assert_eq!` trong ví dụ panic, và chạy lại `cargo test`, chúng ta sẽ thấy các doc test bắt được rằng ví dụ và mã không đồng bộ với nhau!

<!-- Old headings. Do not remove or links may break. -->

<a id="commenting-contained-items"></a>

#### Chú thích mục được chứa {#contained-item-comments}

Kiểu chú thích tài liệu `//!` thêm tài liệu cho mục *chứa* các chú thích thay vì cho các mục *theo sau* các chú thích. Chúng ta thường dùng các chú thích tài liệu này bên trong file crate root (theo quy ước là _src/lib.rs_) hoặc bên trong một module để ghi tài liệu cho crate hoặc module nói chung.

Ví dụ, để thêm tài liệu mô tả mục đích của crate `my_crate` chứa hàm `add_one`, chúng ta thêm các chú thích tài liệu bắt đầu bằng `//!` vào đầu file _src/lib.rs_, như trong Listing 14-2.

<Listing number="14-2" file-name="src/lib.rs" caption="Tài liệu cho crate `my_crate` nói chung">

```rust,ignore
{{#rustdoc_include ../listings/ch14-more-about-cargo/listing-14-02/src/lib.rs:here}}
```

</Listing>

Lưu ý rằng không có mã nào sau dòng cuối cùng bắt đầu bằng `//!`. Vì chúng ta bắt đầu các chú thích bằng `//!` thay vì `///`, chúng ta đang ghi tài liệu cho mục chứa chú thích này thay vì một mục theo sau chú thích này. Trong trường hợp này, mục đó là file _src/lib.rs_, là crate root. Các chú thích này mô tả toàn bộ crate.

Khi chúng ta chạy `cargo doc --open`, các chú thích này sẽ hiển thị trên trang chủ của tài liệu cho `my_crate` phía trên danh sách các mục công khai trong crate, như trong Hình 14-2.

Chú thích tài liệu trong các mục đặc biệt hữu ích để mô tả crate và module. Hãy dùng chúng để giải thích mục đích tổng thể của vật chứa để giúp người dùng của bạn hiểu cách tổ chức của crate.

<img alt="Tài liệu HTML được hiển thị với một chú thích cho toàn bộ crate" src="img/trpl14-02.png" class="center" />

<span class="caption">Hình 14-2: Tài liệu được hiển thị cho `my_crate`, bao gồm chú thích mô tả crate nói chung</span>

<!-- Old headings. Do not remove or links may break. -->

<a id="exporting-a-convenient-public-api-with-pub-use"></a>

### Xuất một API công khai thuận tiện {#exporting-a-convenient-public-api}

Cấu trúc của API công khai của bạn là một cân nhắc lớn khi xuất bản một crate. Những người dùng crate của bạn ít quen thuộc với cấu trúc hơn bạn và có thể gặp khó khăn tìm các phần họ muốn dùng nếu crate của bạn có một hệ thống phân cấp module lớn.

Ở Chương 7, chúng ta đã đề cập cách làm các mục public bằng từ khóa `pub`, và cách đưa các mục vào phạm vi bằng từ khóa `use`. Tuy nhiên, cấu trúc hợp lý với bạn khi bạn đang phát triển một crate có thể không thuận tiện lắm cho người dùng của bạn. Bạn có thể muốn tổ chức các struct của mình trong một hệ thống phân cấp chứa nhiều cấp, nhưng khi đó những người muốn dùng một kiểu bạn đã định nghĩa sâu trong hệ thống phân cấp có thể gặp khó khăn khi biết kiểu đó tồn tại. Họ cũng có thể khó chịu khi phải nhập `use my_crate::some_module::another_module::UsefulType;` thay vì `use my_crate::UsefulType;`.

Tin tốt là nếu cấu trúc _không_ thuận tiện cho người khác dùng từ một thư viện khác, bạn không phải sắp xếp lại tổ chức nội bộ của mình: thay vào đó, bạn có thể tái xuất các mục để tạo một cấu trúc công khai khác với cấu trúc private của bạn bằng cách dùng `pub use`. *Tái xuất (Re-exporting)* lấy một mục public ở một vị trí và làm nó public ở một vị trí khác, như thể nó được định nghĩa ở vị trí kia.

Ví dụ, giả sử chúng ta tạo một thư viện tên `art` để mô hình hóa các khái niệm nghệ thuật. Trong thư viện này có hai module: một module `kinds` chứa hai enum tên `PrimaryColor` và `SecondaryColor` và một module `utils` chứa một hàm tên `mix`, như trong Listing 14-3.

<Listing number="14-3" file-name="src/lib.rs" caption="Một thư viện `art` với các mục được tổ chức vào các module `kinds` và `utils`">

```rust,noplayground,test_harness
{{#rustdoc_include ../listings/ch14-more-about-cargo/listing-14-03/src/lib.rs:here}}
```

</Listing>

Hình 14-3 cho thấy trang chủ của tài liệu cho crate này do `cargo doc` tạo ra sẽ trông thế nào.

<img alt="Tài liệu được hiển thị cho crate `art` liệt kê các module `kinds` và `utils`" src="img/trpl14-03.png" class="center" />

<span class="caption">Hình 14-3: Trang chủ của tài liệu cho `art` liệt kê các module `kinds` và `utils`</span>

Lưu ý rằng các kiểu `PrimaryColor` và `SecondaryColor` không được liệt kê trên trang chủ, hàm `mix` cũng vậy. Chúng ta phải nhấp vào `kinds` và `utils` để thấy chúng.

Một crate khác phụ thuộc vào thư viện này sẽ cần các câu lệnh `use` đưa các mục từ `art` vào phạm vi, chỉ định cấu trúc module hiện được định nghĩa. Listing 14-4 cho thấy một ví dụ về crate dùng các mục `PrimaryColor` và `mix` từ crate `art`.

<Listing number="14-4" file-name="src/main.rs" caption="Một crate dùng các mục của crate `art` với cấu trúc nội bộ của nó được xuất">

```rust,ignore
{{#rustdoc_include ../listings/ch14-more-about-cargo/listing-14-04/src/main.rs}}
```

</Listing>

Tác giả của mã trong Listing 14-4, dùng crate `art`, phải tìm ra rằng `PrimaryColor` nằm trong module `kinds` và `mix` nằm trong module `utils`. Cấu trúc module của crate `art` liên quan nhiều hơn đến các lập trình viên làm việc trên crate `art` so với những người dùng nó. Cấu trúc nội bộ không chứa bất kỳ thông tin hữu ích nào cho người đang cố hiểu cách dùng crate `art`, mà thay vào đó gây nhầm lẫn vì các lập trình viên dùng nó phải tìm xem cần xem ở đâu, và phải chỉ định tên module trong các câu lệnh `use`.

Để loại bỏ tổ chức nội bộ khỏi API công khai, chúng ta có thể sửa mã crate `art` trong Listing 14-3 để thêm các câu lệnh `pub use` nhằm tái xuất các mục ở cấp cao nhất, như trong Listing 14-5.

<Listing number="14-5" file-name="src/lib.rs" caption="Thêm các câu lệnh `pub use` để tái xuất các mục">

```rust,ignore
{{#rustdoc_include ../listings/ch14-more-about-cargo/listing-14-05/src/lib.rs:here}}
```

</Listing>

Tài liệu API mà `cargo doc` tạo cho crate này giờ sẽ liệt kê và liên kết các mục tái xuất trên trang chủ, như trong Hình 14-4, giúp các kiểu `PrimaryColor` và `SecondaryColor` và hàm `mix` dễ tìm hơn.

<img alt="Tài liệu được hiển thị cho crate `art` với các mục tái xuất trên trang chủ" src="img/trpl14-04.png" class="center" />

<span class="caption">Hình 14-4: Trang chủ của tài liệu cho `art` liệt kê các mục tái xuất</span>

Người dùng crate `art` vẫn có thể thấy và dùng cấu trúc nội bộ từ Listing 14-3 như minh họa trong Listing 14-4, hoặc họ có thể dùng cấu trúc thuận tiện hơn trong Listing 14-5, như trong Listing 14-6.

<Listing number="14-6" file-name="src/main.rs" caption="Một chương trình dùng các mục được tái xuất từ crate `art`">

```rust,ignore
{{#rustdoc_include ../listings/ch14-more-about-cargo/listing-14-06/src/main.rs:here}}
```

</Listing>

Trong các trường hợp có nhiều module lồng nhau, tái xuất các kiểu ở cấp cao nhất bằng `pub use` có thể tạo ra sự khác biệt đáng kể trong trải nghiệm của những người dùng crate. Một cách dùng phổ biến khác của `pub use` là tái xuất các định nghĩa của một dependency trong crate hiện tại để biến các định nghĩa của crate đó thành một phần của API công khai của crate của bạn.

Tạo một cấu trúc API công khai hữu ích là nghệ thuật nhiều hơn khoa học, và bạn có thể lặp lại để tìm API hoạt động tốt nhất cho người dùng của bạn. Chọn `pub use` cho bạn sự linh hoạt trong cách bạn cấu trúc crate của mình bên trong và tách rời cấu trúc nội bộ đó khỏi những gì bạn trình bày cho người dùng. Hãy xem một số mã của các crate bạn đã cài đặt để xem cấu trúc nội bộ của chúng có khác API công khai của chúng không.

### Thiết lập tài khoản Crates.io {#setting-up-a-cratesio-account}

Trước khi bạn có thể xuất bản bất kỳ crate nào, bạn cần tạo một tài khoản trên [crates.io](https://crates.io/)<!-- ignore --> và lấy một API token. Để làm vậy, hãy truy cập trang chủ tại [crates.io](https://crates.io/)<!-- ignore --> và đăng nhập qua một tài khoản GitHub. (Tài khoản GitHub hiện là một yêu cầu, nhưng trang web có thể hỗ trợ các cách khác để tạo tài khoản trong tương lai.) Sau khi đăng nhập, hãy truy cập cài đặt tài khoản của bạn tại [https://crates.io/me/](https://crates.io/me/)<!-- ignore --> và lấy API key của bạn. Sau đó, chạy lệnh `cargo login` và dán API key của bạn khi được nhắc, như sau:

```console
$ cargo login
abcdefghijklmnopqrstuvwxyz012345
```

Lệnh này sẽ thông báo cho Cargo về API token của bạn và lưu nó cục bộ trong _~/.cargo/credentials.toml_. Lưu ý rằng token này là bí mật: đừng chia sẻ nó với bất kỳ ai khác. Nếu bạn chia sẻ nó với bất kỳ ai vì bất kỳ lý do gì, bạn nên thu hồi nó và tạo một token mới trên [crates.io](https://crates.io/)<!-- ignore -->.

### Thêm metadata cho một Crate mới {#adding-metadata-to-a-new-crate}

Giả sử bạn có một crate muốn xuất bản. Trước khi xuất bản, bạn sẽ cần thêm một số metadata vào section `[package]` của file _Cargo.toml_ của crate.

Crate của bạn sẽ cần một tên duy nhất. Khi bạn làm việc với một crate cục bộ, bạn có thể đặt tên crate là bất cứ gì bạn thích. Tuy nhiên, tên crate trên [crates.io](https://crates.io/)<!-- ignore --> được cấp phát theo nguyên tắc ai đến trước được phục vụ trước. Một khi một tên crate đã bị lấy, không ai khác có thể xuất bản một crate với tên đó. Trước khi cố xuất bản một crate, hãy tìm kiếm tên bạn muốn dùng. Nếu tên đã được dùng, bạn sẽ cần tìm một tên khác và sửa trường `name` trong file _Cargo.toml_ dưới section `[package]` để dùng tên mới cho việc xuất bản, như sau:

<span class="filename">Tên file: Cargo.toml</span>

```toml
[package]
name = "guessing_game"
```

Ngay cả khi bạn đã chọn một tên duy nhất, khi chạy `cargo publish` để xuất bản crate vào thời điểm này, bạn sẽ nhận một cảnh báo rồi một lỗi:

<!-- manual-regeneration
Create a new package with an unregistered name, making no further modifications
  to the generated package, so it is missing the description and license fields.
cargo publish
copy just the relevant lines below
-->

```console
$ cargo publish
    Updating crates.io index
warning: manifest has no description, license, license-file, documentation, homepage or repository.
See https://doc.rust-lang.org/cargo/reference/manifest.html#package-metadata for more info.
--snip--
error: failed to publish to registry at https://crates.io

Caused by:
  the remote server responded with an error (status 400 Bad Request): missing or empty metadata fields: description, license. Please see https://doc.rust-lang.org/cargo/reference/manifest.html for more information on configuring these fields
```

Điều này gây ra lỗi vì bạn thiếu một số thông tin quan trọng: cần có mô tả và giấy phép để mọi người biết crate của bạn làm gì và theo các điều khoản nào họ có thể dùng nó. Trong _Cargo.toml_, hãy thêm một mô tả chỉ một hoặc hai câu, vì nó sẽ xuất hiện cùng crate của bạn trong kết quả tìm kiếm. Với trường `license`, bạn cần đưa ra một _giá trị định danh giấy phép_. [Software Package Data Exchange (SPDX) của Linux Foundation][spdx] liệt kê các định danh bạn có thể dùng cho giá trị này. Ví dụ, để chỉ định rằng bạn đã cấp phép crate của mình bằng Giấy phép MIT, hãy thêm định danh `MIT`:

<span class="filename">Tên file: Cargo.toml</span>

```toml
[package]
name = "guessing_game"
license = "MIT"
```

Nếu bạn muốn dùng một giấy phép không xuất hiện trong SPDX, bạn cần đặt văn bản của giấy phép đó trong một file, đưa file vào dự án của bạn, rồi dùng `license-file` để chỉ định tên file đó thay vì dùng khóa `license`.

Hướng dẫn về giấy phép nào phù hợp cho dự án của bạn nằm ngoài phạm vi của cuốn sách này. Nhiều người trong cộng đồng Rust cấp phép dự án của họ theo cùng cách như Rust bằng cách dùng giấy phép kép `MIT OR Apache-2.0`. Thực hành này cho thấy bạn cũng có thể chỉ định nhiều định danh giấy phép được ngăn cách bằng `OR` để có nhiều giấy phép cho dự án của bạn.

Với một tên duy nhất, phiên bản, mô tả và giấy phép đã được thêm, file _Cargo.toml_ của một dự án sẵn sàng xuất bản có thể trông như sau:

<span class="filename">Tên file: Cargo.toml</span>

```toml
[package]
name = "guessing_game"
version = "0.1.0"
edition = "2024"
description = "A fun game where you guess what number the computer has chosen."
license = "MIT OR Apache-2.0"

[dependencies]
```

[Tài liệu của Cargo](https://doc.rust-lang.org/cargo/) mô tả các metadata khác bạn có thể chỉ định để đảm bảo người khác có thể khám phá và dùng crate của bạn dễ dàng hơn.

### Xuất bản lên Crates.io {#publishing-to-cratesio}

Giờ bạn đã tạo một tài khoản, lưu API token, chọn tên cho crate của bạn, và chỉ định metadata bắt buộc, bạn đã sẵn sàng xuất bản! Xuất bản một crate tải một phiên bản cụ thể lên [crates.io](https://crates.io/)<!-- ignore --> để người khác dùng.

Hãy cẩn thận, vì việc xuất bản là _vĩnh viễn_. Phiên bản không bao giờ có thể bị ghi đè, và mã không thể bị xóa trừ một số trường hợp nhất định. Một mục tiêu chính của Crates.io là hoạt động như một kho lưu trữ vĩnh viễn của mã để các bản build của tất cả các dự án phụ thuộc vào các crate từ [crates.io](https://crates.io/)<!-- ignore --> sẽ tiếp tục hoạt động. Cho phép xóa phiên bản sẽ khiến việc đạt mục tiêu đó là bất khả thi. Tuy nhiên, không có giới hạn về số phiên bản crate bạn có thể xuất bản.

Hãy chạy lại lệnh `cargo publish`. Giờ nó sẽ thành công:

<!-- manual-regeneration
go to some valid crate, publish a new version
cargo publish
copy just the relevant lines below
-->

```console
$ cargo publish
    Updating crates.io index
   Packaging guessing_game v0.1.0 (file:///projects/guessing_game)
    Packaged 6 files, 1.2KiB (895.0B compressed)
   Verifying guessing_game v0.1.0 (file:///projects/guessing_game)
   Compiling guessing_game v0.1.0
(file:///projects/guessing_game/target/package/guessing_game-0.1.0)
    Finished `dev` profile [unoptimized + debuginfo] target(s) in 0.19s
   Uploading guessing_game v0.1.0 (file:///projects/guessing_game)
    Uploaded guessing_game v0.1.0 to registry `crates-io`
note: waiting for `guessing_game v0.1.0` to be available at registry
`crates-io`.
You may press ctrl-c to skip waiting; the crate should be available shortly.
   Published guessing_game v0.1.0 at registry `crates-io`
```

Chúc mừng! Giờ bạn đã chia sẻ mã của mình với cộng đồng Rust, và bất kỳ ai cũng có thể dễ dàng thêm crate của bạn làm dependency của dự án của họ.

### Xuất bản phiên bản mới của một Crate đã có {#publishing-a-new-version-of-an-existing-crate}

Khi bạn đã thực hiện các thay đổi cho crate của mình và sẵn sàng phát hành một phiên bản mới, bạn đổi giá trị `version` được chỉ định trong file _Cargo.toml_ của bạn và xuất bản lại. Hãy dùng [các quy tắc Semantic Versioning][semver] để quyết định số phiên bản tiếp theo phù hợp là gì, dựa trên các loại thay đổi bạn đã thực hiện. Sau đó, chạy `cargo publish` để tải phiên bản mới lên.

<!-- Old headings. Do not remove or links may break. -->

<a id="removing-versions-from-cratesio-with-cargo-yank"></a>
<a id="deprecating-versions-from-cratesio-with-cargo-yank"></a>

### Loại bỏ phiên bản khỏi Crates.io {#deprecating-versions-from-cratesio}

Dù bạn không thể xóa các phiên bản trước của một crate, bạn có thể ngăn bất kỳ dự án nào trong tương lai thêm chúng làm dependency mới. Điều này hữu ích khi một phiên bản crate bị hỏng vì lý do này hay lý do khác. Trong những tình huống như vậy, Cargo hỗ trợ yank một phiên bản crate.

_Yank_ một phiên bản ngăn các dự án mới phụ thuộc vào phiên bản đó trong khi cho phép tất cả các dự án hiện có phụ thuộc vào nó tiếp tục. Về cơ bản, một yank nghĩa là tất cả các dự án có _Cargo.lock_ sẽ không bị hỏng, và bất kỳ file _Cargo.lock_ nào được tạo trong tương lai sẽ không dùng phiên bản bị yank.

Để yank một phiên bản của một crate, trong thư mục của crate bạn đã xuất bản trước đó, hãy chạy `cargo yank` và chỉ định phiên bản bạn muốn yank. Ví dụ, nếu chúng ta đã xuất bản một crate tên `guessing_game` phiên bản 1.0.1 và chúng ta muốn yank nó, chúng ta sẽ chạy lệnh sau trong thư mục dự án cho `guessing_game`:

<!-- manual-regeneration:
cargo yank carol-test --version 2.1.0
cargo yank carol-test --version 2.1.0 --undo
-->

```console
$ cargo yank --vers 1.0.1
    Updating crates.io index
        Yank guessing_game@1.0.1
```

Bằng cách thêm `--undo` vào lệnh, bạn cũng có thể hoàn tác một yank và cho phép các dự án bắt đầu phụ thuộc vào một phiên bản trở lại:

```console
$ cargo yank --vers 1.0.1 --undo
    Updating crates.io index
      Unyank guessing_game@1.0.1
```

Một yank _không_ xóa bất kỳ mã nào. Chẳng hạn nó không thể xóa các bí mật vô tình được tải lên. Nếu điều đó xảy ra, bạn phải đặt lại các bí mật đó ngay lập tức.

[spdx]: https://spdx.org/licenses/
[semver]: https://semver.org/
