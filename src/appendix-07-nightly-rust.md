## Phụ lục G - Rust được tạo ra như thế nào và “Nightly Rust” {#appendix-g---how-rust-is-made-and-nightly-rust}

Phụ lục này nói về cách Rust được tạo ra và điều đó ảnh hưởng đến bạn như một lập trình viên Rust thế nào.

### Ổn định mà không đình trệ {#stability-without-stagnation}

Là một ngôn ngữ, Rust quan tâm _rất nhiều_ đến sự ổn định của mã của bạn. Chúng tôi muốn Rust là một nền tảng vững như đá để bạn xây dựng trên đó, và nếu mọi thứ liên tục thay đổi, điều đó sẽ không thể. Đồng thời, nếu chúng tôi không thể thử nghiệm các tính năng mới, chúng tôi có thể không phát hiện ra các khiếm khuyết quan trọng cho đến sau khi chúng được phát hành, khi chúng tôi không thể thay đổi nữa.

Giải pháp của chúng tôi cho vấn đề này là cái chúng tôi gọi là “ổn định mà không đình trệ”, và nguyên tắc chỉ đạo của chúng tôi là: bạn không bao giờ phải lo ngại về việc nâng cấp lên một phiên bản mới của Rust stable. Mỗi lần nâng cấp nên không đau đớn, nhưng cũng nên mang đến cho bạn các tính năng mới, ít lỗi hơn và thời gian biên dịch nhanh hơn.

### Chu, chu! Các kênh phát hành và đi tàu {#choo-choo-release-channels-and-riding-the-trains}

Việc phát triển Rust vận hành theo một _lịch trình tàu hỏa_. Tức là, tất cả việc phát triển được thực hiện trong nhánh chính của kho Rust. Các bản phát hành theo mô hình tàu phát hành phần mềm, mô hình đã được Cisco IOS và các dự án phần mềm khác dùng. Có ba _kênh phát hành_ cho Rust:

- Nightly
- Beta
- Stable

Hầu hết các nhà phát triển Rust chủ yếu dùng kênh stable, nhưng những người muốn thử các tính năng mới mang tính thử nghiệm có thể dùng nightly hoặc beta.

Đây là một ví dụ về cách quy trình phát triển và phát hành hoạt động: giả sử nhóm Rust đang làm việc trên bản phát hành Rust 1.5. Bản phát hành đó diễn ra vào tháng 12 năm 2015, nhưng nó sẽ cung cấp cho chúng ta các số phiên bản thực tế. Một tính năng mới được thêm vào Rust: một commit mới được đưa vào nhánh chính. Mỗi đêm, một phiên bản nightly mới của Rust được tạo ra. Mỗi ngày là một ngày phát hành, và các bản phát hành này được cơ sở hạ tầng phát hành của chúng tôi tạo tự động. Vì vậy theo thời gian, các bản phát hành của chúng ta trông như thế này, mỗi đêm một lần:

```text
nightly: * - - * - - *
```

Cứ sáu tuần, đã đến lúc chuẩn bị một bản phát hành mới! Nhánh `beta` của kho Rust tách ra từ nhánh chính được nightly dùng. Bây giờ, có hai bản phát hành:

```text
nightly: * - - * - - *
                     |
beta:                *
```

Hầu hết người dùng Rust không tích cực dùng các bản phát hành beta, nhưng kiểm thử với beta trong hệ thống CI của họ để giúp Rust phát hiện các hồi quy (regression) có thể có. Trong lúc đó, vẫn có một bản phát hành nightly mỗi đêm:

```text
nightly: * - - * - - * - - * - - *
                     |
beta:                *
```

Giả sử một hồi quy được tìm thấy. May mà chúng ta có chút thời gian để kiểm thử bản phát hành beta trước khi hồi quy lọt vào một bản phát hành stable! Bản sửa được áp dụng vào nhánh chính, để nightly được sửa, rồi bản sửa được backport vào nhánh `beta`, và một bản phát hành beta mới được tạo ra:

```text
nightly: * - - * - - * - - * - - * - - *
                     |
beta:                * - - - - - - - - *
```

Sáu tuần sau khi beta đầu tiên được tạo, đã đến lúc cho một bản phát hành stable! Nhánh `stable` được tạo ra từ nhánh `beta`:

```text
nightly: * - - * - - * - - * - - * - - * - * - *
                     |
beta:                * - - - - - - - - *
                                       |
stable:                                *
```

Hoan hô! Rust 1.5 xong rồi! Tuy nhiên, chúng ta đã quên một điều: vì sáu tuần đã trôi qua, chúng ta cũng cần một beta mới của phiên bản _tiếp theo_ của Rust, 1.6. Vậy sau khi `stable` tách ra khỏi `beta`, phiên bản `beta` tiếp theo lại tách ra từ `nightly`:

```text
nightly: * - - * - - * - - * - - * - - * - * - *
                     |                         |
beta:                * - - - - - - - - *       *
                                       |
stable:                                *
```

Đây được gọi là “mô hình tàu hỏa” vì cứ sáu tuần, một bản phát hành “rời ga”, nhưng vẫn phải đi một hành trình qua kênh beta trước khi nó đến nơi như một bản phát hành stable.

Rust phát hành sáu tuần một lần, đều như đồng hồ. Nếu bạn biết ngày của một bản phát hành Rust, bạn có thể biết ngày của bản tiếp theo: sáu tuần sau. Một khía cạnh hay của việc có các bản phát hành theo lịch mỗi sáu tuần là chuyến tàu tiếp theo sắp đến. Nếu một tính năng tình cờ lỡ một bản phát hành cụ thể, không cần lo lắng: sẽ có một bản khác diễn ra trong thời gian ngắn! Điều này giúp giảm áp lực phải lén đưa các tính năng có thể chưa hoàn thiện vào sát hạn chót phát hành.

Nhờ quy trình này, bạn luôn có thể xem bản build tiếp theo của Rust và tự xác minh rằng dễ dàng nâng cấp lên nó: nếu một bản phát hành beta không hoạt động như mong đợi, bạn có thể báo cáo cho nhóm và nhận được bản sửa trước khi bản phát hành stable tiếp theo diễn ra! Hỏng hóc trong một bản phát hành beta tương đối hiếm, nhưng `rustc` vẫn là một phần mềm, và lỗi vẫn tồn tại.

### Thời gian bảo trì {#maintenance-time}

Dự án Rust hỗ trợ phiên bản stable gần nhất. Khi một phiên bản stable mới được phát hành, phiên bản cũ đạt đến hết vòng đời (EOL). Điều này nghĩa là mỗi phiên bản được hỗ trợ trong sáu tuần.

### Tính năng không ổn định {#unstable-features}

Có thêm một điểm lưu ý với mô hình phát hành này: các tính năng không ổn định. Rust dùng một kỹ thuật gọi là “feature flag” (cờ tính năng) để xác định những tính năng nào được bật trong một bản phát hành cho trước. Nếu một tính năng mới đang được phát triển tích cực, nó được đưa vào nhánh chính, và do đó vào nightly, nhưng đằng sau một _feature flag_. Nếu bạn, với tư cách người dùng, muốn thử tính năng đang phát triển, bạn có thể, nhưng bạn phải dùng bản phát hành nightly của Rust và chú thích mã nguồn của bạn với cờ thích hợp để chọn dùng.

Nếu bạn đang dùng bản phát hành beta hoặc stable của Rust, bạn không thể dùng bất kỳ feature flag nào. Đây là chìa khóa cho phép chúng tôi có được việc dùng thực tế với các tính năng mới trước khi chúng tôi tuyên bố chúng ổn định mãi mãi. Những ai muốn chọn dùng bản tiên phong nhất có thể làm vậy, và những ai muốn một trải nghiệm vững như đá có thể gắn bó với stable và biết rằng mã của họ sẽ không hỏng. Ổn định mà không đình trệ.

Cuốn sách này chỉ chứa thông tin về các tính năng stable, vì các tính năng đang phát triển vẫn đang thay đổi, và chắc chắn chúng sẽ khác giữa lúc cuốn sách này được viết và khi chúng được bật trong các bản build stable. Bạn có thể tìm tài liệu cho các tính năng chỉ có trên nightly trực tuyến.

### Rustup và vai trò của Rust Nightly {#rustup-and-the-role-of-rust-nightly}

Rustup giúp dễ dàng chuyển giữa các kênh phát hành khác nhau của Rust, trên toàn cục hoặc theo từng dự án. Theo mặc định, bạn sẽ có Rust stable được cài đặt. Để cài nightly, ví dụ:

```console
$ rustup toolchain install nightly
```

Bạn cũng có thể thấy tất cả các _toolchain_ (các bản phát hành Rust và các thành phần liên quan) bạn đã cài đặt bằng `rustup`. Đây là một ví dụ trên máy tính Windows của một trong các tác giả:

```powershell
> rustup toolchain list
stable-x86_64-pc-windows-msvc (default)
beta-x86_64-pc-windows-msvc
nightly-x86_64-pc-windows-msvc
```

Như bạn thấy, toolchain stable là mặc định. Hầu hết người dùng Rust dùng stable hầu hết thời gian. Bạn có thể muốn dùng stable hầu hết thời gian, nhưng dùng nightly trên một dự án cụ thể, vì bạn quan tâm đến một tính năng tiên tiến. Để làm vậy, bạn có thể dùng `rustup override` trong thư mục của dự án đó để đặt toolchain nightly là cái `rustup` nên dùng khi bạn ở trong thư mục đó:

```console
$ cd ~/projects/needs-nightly
$ rustup override set nightly
```

Giờ, mỗi lần bạn gọi `rustc` hoặc `cargo` bên trong _~/projects/needs-nightly_, `rustup` sẽ đảm bảo rằng bạn đang dùng Rust nightly, thay vì mặc định stable của bạn. Điều này tiện lợi khi bạn có nhiều dự án Rust!

### Quy trình RFC và các nhóm {#the-rfc-process-and-teams}

Vậy làm sao bạn biết về các tính năng mới này? Mô hình phát triển của Rust theo một _quy trình Request For Comments (RFC)_. Nếu bạn muốn một cải tiến trong Rust, bạn có thể viết một đề xuất, gọi là RFC.

Bất kỳ ai cũng có thể viết RFC để cải thiện Rust, và các đề xuất được nhóm Rust xem xét và thảo luận, nhóm này gồm nhiều nhóm con theo chủ đề. Có một danh sách đầy đủ các nhóm [trên trang web của Rust](https://www.rust-lang.org/governance), bao gồm các nhóm cho từng lĩnh vực của dự án: thiết kế ngôn ngữ, cài đặt trình biên dịch, cơ sở hạ tầng, tài liệu, v.v. Nhóm thích hợp đọc đề xuất và các bình luận, viết một số bình luận của riêng họ, và cuối cùng, có sự đồng thuận để chấp nhận hoặc từ chối tính năng.

Nếu tính năng được chấp nhận, một issue được mở trên kho Rust, và ai đó có thể cài đặt nó. Người cài đặt rất có thể không phải là người đã đề xuất tính năng ngay từ đầu! Khi cài đặt sẵn sàng, nó được đưa vào nhánh chính đằng sau một feature gate, như chúng ta đã thảo luận trong mục [“Tính năng không ổn định”](#unstable-features)<!-- ignore -->.

Sau một thời gian, khi các nhà phát triển Rust dùng các bản phát hành nightly đã có thể thử tính năng mới, các thành viên nhóm sẽ thảo luận về tính năng, nó đã diễn ra thế nào trên nightly, và quyết định xem nó có nên vào Rust stable hay không. Nếu quyết định là tiến lên, feature gate được gỡ bỏ, và tính năng giờ được coi là ổn định! Nó đi tàu vào một bản phát hành stable mới của Rust.
