# Giới thiệu {#introduction}

> Lưu ý: Ấn bản này của cuốn sách giống với [Ngôn ngữ lập trình Rust][nsprust]
> có bán dưới dạng sách giấy và ebook của [No Starch Press][nsp].

[nsprust]: https://nostarch.com/rust-programming-language-3rd-edition
[nsp]: https://nostarch.com/

Chào mừng bạn đến với _Ngôn ngữ lập trình Rust_, một cuốn sách nhập môn về
Rust. Ngôn ngữ lập trình Rust giúp bạn viết phần mềm nhanh hơn và đáng tin cậy
hơn. Trong thiết kế ngôn ngữ lập trình, sự tiện dụng ở mức cao và khả năng kiểm
soát ở mức thấp thường mâu thuẫn với nhau; Rust thách thức mâu thuẫn đó. Bằng
cách cân bằng giữa năng lực kỹ thuật mạnh mẽ và trải nghiệm tuyệt vời cho lập
trình viên, Rust cho bạn lựa chọn kiểm soát các chi tiết ở mức thấp (chẳng hạn
như việc sử dụng bộ nhớ) mà không phải chịu mọi rắc rối vốn thường đi kèm với
việc kiểm soát đó.

## Rust dành cho ai {#who-rust-is-for}

Rust lý tưởng với nhiều người vì nhiều lý do khác nhau. Hãy cùng xem một vài
nhóm quan trọng nhất.

### Các nhóm lập trình viên {#teams-of-developers}

Rust đang chứng tỏ là một công cụ hiệu quả để cộng tác giữa các nhóm lớn gồm
những lập trình viên có trình độ hiểu biết về lập trình hệ thống khác nhau. Mã
ở mức thấp dễ phát sinh nhiều lỗi tinh vi mà ở hầu hết các ngôn ngữ khác chỉ có
thể phát hiện thông qua kiểm thử kỹ lưỡng và việc review mã cẩn thận bởi các lập
trình viên giàu kinh nghiệm. Trong Rust, trình biên dịch đóng vai trò người gác
cổng bằng cách từ chối biên dịch mã chứa những lỗi khó nắm bắt này, kể cả các
lỗi về đồng thời. Nhờ làm việc cùng trình biên dịch, nhóm có thể dành thời gian
tập trung vào logic của chương trình thay vì đi săn lỗi.

Rust cũng mang các công cụ phát triển hiện đại đến với thế giới lập trình hệ
thống:

- Cargo, công cụ quản lý dependency và build đi kèm sẵn, giúp việc thêm, biên
  dịch và quản lý dependency trở nên dễ dàng và nhất quán trên toàn hệ sinh thái
  Rust.
- Công cụ định dạng `rustfmt` đảm bảo phong cách viết mã nhất quán giữa các lập
  trình viên.
- Rust Language Server hỗ trợ việc tích hợp với môi trường phát triển tích hợp
  (IDE) để gợi ý hoàn thành mã và hiển thị lỗi ngay trong dòng mã.

Nhờ dùng những công cụ này và các công cụ khác trong hệ sinh thái Rust, lập
trình viên có thể làm việc hiệu quả khi viết mã ở cấp hệ thống.

### Sinh viên {#students}

Rust dành cho sinh viên và những ai muốn tìm hiểu về các khái niệm hệ thống. Nhờ
Rust, nhiều người đã học được các chủ đề như phát triển hệ điều hành. Cộng đồng
rất thân thiện và sẵn lòng giải đáp thắc mắc của sinh viên. Thông qua những nỗ
lực như cuốn sách này, các nhóm phát triển Rust muốn đưa các khái niệm hệ thống
đến gần hơn với nhiều người, đặc biệt là những người mới lập trình.

### Doanh nghiệp {#companies}

Hàng trăm công ty, lớn và nhỏ, dùng Rust trong môi trường production cho nhiều
tác vụ khác nhau, bao gồm công cụ dòng lệnh, dịch vụ web, công cụ DevOps, thiết
bị nhúng, phân tích và chuyển mã âm thanh/video, tiền mã hóa, tin sinh học, công
cụ tìm kiếm, ứng dụng Internet vạn vật (IoT), học máy, và thậm chí những phần
quan trọng của trình duyệt web Firefox.

### Nhà phát triển mã nguồn mở {#open-source-developers}

Rust dành cho những ai muốn xây dựng ngôn ngữ lập trình Rust, cộng đồng, công cụ
phát triển và các thư viện. Chúng tôi rất muốn bạn đóng góp cho ngôn ngữ Rust.

### Những người coi trọng tốc độ và sự ổn định {#people-who-value-speed-and-stability}

Rust dành cho những ai khao khát tốc độ và sự ổn định ở một ngôn ngữ. Về tốc độ,
chúng tôi muốn nói đến cả việc mã Rust chạy nhanh đến đâu lẫn tốc độ mà Rust cho
phép bạn viết chương trình. Các bước kiểm tra của trình biên dịch Rust đảm bảo
sự ổn định khi thêm tính năng và tái cấu trúc. Điều này trái ngược với mã kế
thừa mong manh trong các ngôn ngữ thiếu những bước kiểm tra này, thứ mà lập
trình viên thường ngại sửa đổi. Bằng cách theo đuổi các abstraction không tốn chi
phí (zero-cost abstraction)—những tính năng ở mức cao được biên dịch thành mã
ở mức thấp nhanh ngang với mã viết tay—Rust nỗ lực làm cho mã an toàn cũng là mã
nhanh.

Ngôn ngữ Rust cũng hy vọng hỗ trợ nhiều đối tượng người dùng khác; những người
được nhắc đến ở đây chỉ là một số bên liên quan lớn nhất. Nhìn chung, tham vọng
lớn nhất của Rust là xóa bỏ những sự đánh đổi mà các lập trình viên đã chấp nhận
suốt nhiều thập kỷ, bằng cách mang lại sự an toàn _và_ năng suất, tốc độ _và_ sự
tiện dụng. Hãy thử Rust và xem những lựa chọn của nó có phù hợp với bạn không.

## Cuốn sách này dành cho ai {#who-this-book-is-for}

Cuốn sách này giả định rằng bạn đã viết mã bằng một ngôn ngữ lập trình khác,
nhưng không giả định đó là ngôn ngữ nào. Chúng tôi đã cố gắng làm cho nội dung
dễ tiếp cận với những người có nền tảng lập trình rất đa dạng. Chúng tôi không
dành nhiều thời gian để nói về việc lập trình _là gì_ hay cách suy nghĩ về nó.
Nếu bạn hoàn toàn mới với lập trình, bạn sẽ được phục vụ tốt hơn khi đọc một
cuốn sách nhập môn lập trình chuyên biệt.

## Cách sử dụng cuốn sách này {#how-to-use-this-book}

Nhìn chung, cuốn sách này giả định rằng bạn đọc tuần tự từ đầu đến cuối. Các
chương sau xây dựng dựa trên khái niệm ở các chương trước, và các chương trước
có thể không đi sâu vào chi tiết về một chủ đề cụ thể nhưng sẽ quay lại chủ đề
đó ở chương sau.

Bạn sẽ thấy hai loại chương trong cuốn sách này: chương khái niệm và chương dự
án. Trong các chương khái niệm, bạn sẽ học về một khía cạnh của Rust. Trong các
chương dự án, chúng ta sẽ cùng xây dựng các chương trình nhỏ, áp dụng những gì
đã học cho đến nay. Chương 2, Chương 12 và Chương 21 là các chương dự án; những
chương còn lại là chương khái niệm.

**Chương 1** giải thích cách cài đặt Rust, cách viết chương trình “Hello,
world!”, và cách dùng Cargo, trình quản lý package và công cụ build của Rust.
**Chương 2** là phần giới thiệu thực hành về việc viết một chương trình bằng
Rust, trong đó bạn sẽ xây dựng một trò chơi đoán số. Ở đây, chúng ta bàn về các
khái niệm ở mức tổng quan, và các chương sau sẽ cung cấp thêm chi tiết. Nếu bạn
muốn bắt tay vào làm ngay, Chương 2 là nơi dành cho việc đó. Nếu bạn là người
học đặc biệt tỉ mỉ, thích nắm mọi chi tiết trước khi chuyển sang phần tiếp theo,
bạn có thể bỏ qua Chương 2 và đi thẳng đến **Chương 3**, chương nói về các tính
năng của Rust tương tự như ở các ngôn ngữ lập trình khác; sau đó bạn có thể quay
lại Chương 2 khi muốn làm một dự án áp dụng những chi tiết đã học.

Trong **Chương 4**, bạn sẽ tìm hiểu về hệ thống ownership của Rust. **Chương 5**
bàn về struct và phương thức. **Chương 6** đề cập đến enum, biểu thức `match`,
và các cấu trúc luồng điều khiển `if let` và `let...else`. Bạn sẽ dùng struct và
enum để tạo các kiểu tùy chỉnh.

Trong **Chương 7**, bạn sẽ tìm hiểu về hệ thống module của Rust và các quy tắc
về tính riêng tư để tổ chức mã cũng như giao diện lập trình ứng dụng (API) công
khai của nó. **Chương 8** bàn về một số cấu trúc dữ liệu collection phổ biến mà
thư viện chuẩn cung cấp: vector, string và hash map. **Chương 9** khám phá triết
lý và các kỹ thuật xử lý lỗi của Rust.

**Chương 10** đi sâu vào generic, trait và lifetime, những thứ cho bạn khả năng
định nghĩa mã áp dụng cho nhiều kiểu. **Chương 11** nói hoàn toàn về kiểm thử,
thứ vốn cần thiết để đảm bảo logic của chương trình đúng, ngay cả khi đã có các
đảm bảo an toàn của Rust. Trong **Chương 12**, chúng ta sẽ tự xây dựng một bản
cài đặt cho một tập con chức năng của công cụ dòng lệnh `grep`, dùng để tìm văn
bản trong các file. Để làm việc này, chúng ta sẽ dùng nhiều khái niệm đã thảo
luận ở các chương trước.

**Chương 13** khám phá closure và iterator: các tính năng của Rust vốn đến từ các
ngôn ngữ lập trình hàm. Trong **Chương 14**, chúng ta sẽ xem xét Cargo sâu hơn
và nói về các thực hành tốt nhất để chia sẻ thư viện của bạn với người khác.
**Chương 15** bàn về các con trỏ thông minh mà thư viện chuẩn cung cấp và các
trait giúp chúng hoạt động.

Trong **Chương 16**, chúng ta sẽ điểm qua các mô hình lập trình đồng thời khác
nhau và nói về cách Rust giúp bạn lập trình đa luồng mà không sợ hãi. Trong
**Chương 17**, chúng ta tiếp tục bằng việc khám phá cú pháp async và await của
Rust, cùng với task, future và stream, cũng như mô hình đồng thời nhẹ mà chúng
mang lại.

**Chương 18** xem xét các cách viết đặc trưng của Rust so với các nguyên lý lập
trình hướng đối tượng mà bạn có thể đã quen thuộc. **Chương 19** là tài liệu
tham khảo về pattern và việc khớp mẫu, những cách mạnh mẽ để diễn đạt ý tưởng
xuyên suốt các chương trình Rust. **Chương 20** chứa một tuyển tập đa dạng các
chủ đề nâng cao đáng quan tâm, bao gồm unsafe Rust, macro, và nhiều hơn nữa về
lifetime, trait, kiểu, hàm và closure.

Trong **Chương 21**, chúng ta sẽ hoàn thành một dự án triển khai một web server
đa luồng ở mức thấp!

Cuối cùng, một số phụ lục chứa thông tin hữu ích về ngôn ngữ theo định dạng
giống tài liệu tham khảo hơn. **Phụ lục A** nói về các từ khóa của Rust, **Phụ
lục B** nói về các toán tử và ký hiệu của Rust, **Phụ lục C** nói về các trait có
thể derive do thư viện chuẩn cung cấp, **Phụ lục D** nói về một số công cụ phát
triển hữu ích, và **Phụ lục E** giải thích các edition của Rust. Trong **Phụ lục
F**, bạn có thể tìm thấy các bản dịch của cuốn sách, và trong **Phụ lục G**,
chúng ta sẽ nói về cách Rust được tạo ra và nightly Rust là gì.

Không có cách đọc cuốn sách này nào là sai: nếu muốn đọc nhảy cóc, cứ làm vậy!
Bạn có thể phải quay lại các chương trước nếu gặp điều gì khó hiểu. Nhưng hãy
làm theo cách nào hiệu quả với bạn.

<span id="ferris"></span>

Một phần quan trọng trong quá trình học Rust là học cách đọc các thông báo lỗi
mà trình biên dịch hiển thị: chúng sẽ dẫn bạn đến đoạn mã chạy được. Vì vậy,
chúng tôi sẽ cung cấp nhiều ví dụ không biên dịch được, kèm theo thông báo lỗi
mà trình biên dịch sẽ hiển thị cho bạn trong từng trường hợp. Hãy biết rằng nếu
bạn nhập và chạy một ví dụ ngẫu nhiên, nó có thể không biên dịch được! Hãy chắc
chắn đọc phần văn bản xung quanh để xem ví dụ bạn định chạy có chủ ý gây ra lỗi
hay không. Trong hầu hết trường hợp, chúng tôi sẽ dẫn bạn đến phiên bản đúng của
bất kỳ đoạn mã nào không biên dịch được. Ferris cũng sẽ giúp bạn phân biệt
những đoạn mã không có ý định chạy được:

| Ferris                                                                                                           | Ý nghĩa                                                       |
| ---------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------- |
| <img src="img/ferris/does_not_compile.svg" class="ferris-explain" alt="Ferris với một dấu chấm hỏi"/>            | Đoạn mã này không biên dịch được!                             |
| <img src="img/ferris/panics.svg" class="ferris-explain" alt="Ferris giơ hai tay lên bất lực"/>                   | Đoạn mã này gây panic!                                        |
| <img src="img/ferris/not_desired_behavior.svg" class="ferris-explain" alt="Ferris giơ một càng lên, nhún vai"/> | Đoạn mã này không tạo ra hành vi như mong muốn.               |

Trong hầu hết trường hợp, chúng tôi sẽ dẫn bạn đến phiên bản đúng của bất kỳ
đoạn mã nào không biên dịch được.

## Mã nguồn {#source-code}

Các file nguồn dùng để tạo ra cuốn sách này có thể được tìm thấy trên
[GitHub][book].

[book]: https://github.com/rust-lang/book/tree/main/src
