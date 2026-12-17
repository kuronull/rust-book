## Nên `panic!` hay không nên `panic!` {#to-panic-or-not-to-panic}

Vậy, làm thế nào để bạn quyết định khi nào nên gọi `panic!` và khi nào nên trả về `Result`? Khi mã panic, không có cách nào để phục hồi. Bạn có thể gọi `panic!` cho bất kỳ tình huống lỗi nào, dù có cách khả dĩ để phục hồi hay không, nhưng khi đó bạn đang
đưa ra quyết định rằng một tình huống là không thể phục hồi thay cho mã gọi. Khi bạn chọn trả về một giá trị `Result`, bạn cho mã gọi các lựa chọn. Mã gọi có thể chọn cố phục hồi theo cách phù hợp với tình huống của nó, hoặc nó có thể quyết định rằng một giá
trị `Err` trong trường hợp này là không thể phục hồi, nên nó có thể gọi `panic!` và biến lỗi có thể phục hồi của bạn thành lỗi không thể phục hồi. Do đó, trả về `Result` là một lựa chọn mặc định tốt khi bạn định nghĩa một hàm có thể thất bại.

Trong các tình huống như ví dụ, mã nguyên mẫu (prototype) và kiểm thử, viết mã panic thay vì trả về `Result` là phù hợp hơn. Hãy khám phá lý do, rồi thảo luận các tình huống mà trình biên dịch không thể biết rằng thất bại là bất khả thi, nhưng bạn với tư cách con người
thì biết. Chương sẽ kết thúc với một số hướng dẫn chung về cách quyết định có nên panic trong mã thư viện hay không.

### Ví dụ, mã nguyên mẫu và kiểm thử {#examples-prototype-code-and-tests}

Khi bạn viết một ví dụ để minh họa một khái niệm nào đó, việc bao gồm cả mã xử lý lỗi vững chắc có thể làm ví dụ kém rõ ràng. Trong các ví dụ, người ta hiểu rằng một lời gọi đến phương thức như `unwrap` có thể panic chỉ là chỗ giữ chỗ cho cách bạn muốn ứng dụng của mình
xử lý lỗi, vốn có thể khác nhau tùy theo phần còn lại của mã đang làm gì.

Tương tự, các phương thức `unwrap` và `expect` rất tiện khi bạn đang làm prototype và chưa sẵn sàng quyết định cách xử lý lỗi. Chúng để lại những dấu mốc rõ ràng trong mã cho khi bạn sẵn sàng làm chương trình vững chắc hơn.

Nếu một lời gọi phương thức thất bại trong một bài kiểm thử, bạn muốn cả bài kiểm thử thất bại, ngay cả khi phương thức đó không phải chức năng đang được kiểm thử. Vì `panic!` là cách một bài kiểm thử được đánh dấu là thất bại, gọi `unwrap` hoặc `expect` chính xác là điều nên xảy ra.

<!-- Old headings. Do not remove or links may break. -->

<a id="cases-in-which-you-have-more-information-than-the-compiler"></a>

### Khi bạn có nhiều thông tin hơn trình biên dịch {#when-you-have-more-information-than-the-compiler}

Gọi `expect` cũng là phù hợp khi bạn có một logic khác đảm bảo rằng `Result` sẽ có giá trị `Ok`, nhưng logic đó không phải thứ trình biên dịch hiểu được. Bạn vẫn sẽ có một giá trị `Result` cần xử lý: thao tác bạn đang gọi nhìn chung vẫn có khả năng thất bại, dù nó bất khả thi
về mặt logic trong tình huống cụ thể của bạn. Nếu bạn có thể đảm bảo bằng cách kiểm tra mã thủ công rằng bạn sẽ không bao giờ có variant `Err`, hoàn toàn chấp nhận được khi gọi `expect` và ghi lại lý do bạn nghĩ mình sẽ không bao giờ có variant `Err` trong văn bản đối số. Đây là
một ví dụ:

```rust
{{#rustdoc_include ../listings/ch09-error-handling/no-listing-08-unwrap-that-cant-fail/src/main.rs:here}}
```

Chúng ta đang tạo một instance `IpAddr` bằng cách phân tích một chuỗi được viết cứng. Chúng ta có thể thấy `127.0.0.1` là một địa chỉ IP hợp lệ, nên dùng `expect` ở đây là chấp nhận được. Tuy nhiên, việc có một chuỗi hợp lệ được viết cứng không thay đổi kiểu trả về của phương thức
`parse`: chúng ta vẫn nhận một giá trị `Result`, và trình biên dịch vẫn sẽ bắt chúng ta xử lý `Result` như thể variant `Err` là một khả năng vì trình biên dịch không đủ thông minh để thấy chuỗi này luôn là địa chỉ IP hợp lệ. Nếu chuỗi địa chỉ IP đến từ người dùng thay vì được viết cứng
vào chương trình và do đó _có_ khả năng thất bại, chúng ta chắc chắn sẽ muốn xử lý `Result` theo cách vững chắc hơn. Việc nhắc đến giả định rằng địa chỉ IP này được viết cứng sẽ nhắc chúng ta đổi `expect` thành mã xử lý lỗi tốt hơn nếu, trong tương lai, chúng ta cần lấy địa chỉ
IP từ nguồn khác.

### Hướng dẫn xử lý lỗi {#guidelines-for-error-handling}

Nên cho mã của bạn panic khi có khả năng mã của bạn rơi vào trạng thái xấu. Trong ngữ cảnh này, _trạng thái xấu (bad state)_ là khi một giả định, đảm bảo, hợp đồng hoặc bất biến nào đó đã bị phá vỡ, chẳng hạn khi các giá trị không hợp lệ, các giá trị mâu thuẫn, hoặc các giá trị bị
thiếu được truyền cho mã của bạn—cộng với một hoặc nhiều điều sau:

- Trạng thái xấu là điều không mong đợi, khác với điều có thể thỉnh thoảng xảy ra, như người dùng nhập dữ liệu sai định dạng.
- Mã của bạn sau điểm này cần dựa vào việc không ở trong trạng thái xấu này, thay vì kiểm tra vấn đề ở mỗi bước.
- Không có cách tốt để mã hóa thông tin này trong các kiểu bạn dùng. Chúng ta sẽ làm qua một ví dụ về ý này trong [“Mã hóa trạng thái và hành vi thành các Kiểu”][encoding]<!-- ignore --> ở Chương 18.

Nếu ai đó gọi mã của bạn và truyền vào các giá trị vô nghĩa, tốt nhất là trả về một lỗi nếu bạn có thể để người dùng thư viện có thể quyết định họ muốn làm gì trong trường hợp đó. Tuy nhiên, trong những trường hợp tiếp tục có thể không an toàn hoặc có hại, lựa chọn tốt nhất có thể là
gọi `panic!` và cảnh báo người dùng thư viện của bạn về lỗi trong mã của họ để họ có thể sửa nó trong quá trình phát triển. Tương tự, `panic!` thường phù hợp nếu bạn đang gọi mã bên ngoài nằm ngoài tầm kiểm soát của bạn và nó trả về một trạng thái không hợp lệ mà bạn không có cách nào sửa.

Tuy nhiên, khi thất bại là điều được mong đợi, trả về `Result` là phù hợp hơn so với gọi `panic!`. Các ví dụ bao gồm một parser nhận dữ liệu sai định dạng hoặc một yêu cầu HTTP trả về một trạng thái cho biết bạn đã chạm giới hạn tốc độ (rate limit). Trong những trường hợp này, trả về
`Result` cho biết thất bại là một khả năng được mong đợi mà mã gọi phải quyết định cách xử lý.

Khi mã của bạn thực hiện một thao tác có thể đặt người dùng vào rủi ro nếu nó được gọi với các giá trị không hợp lệ, mã của bạn nên xác minh các giá trị hợp lệ trước và panic nếu các giá trị không hợp lệ. Điều này chủ yếu vì lý do an toàn: cố thao tác trên dữ liệu không hợp lệ có thể phơi
bày mã của bạn trước các lỗ hổng. Đây là lý do chính khiến thư viện chuẩn sẽ gọi `panic!` nếu bạn cố truy cập bộ nhớ ngoài giới hạn: cố truy cập bộ nhớ không thuộc cấu trúc dữ liệu hiện tại là một vấn đề bảo mật phổ biến. Các hàm thường có _hợp đồng (contract)_: hành vi của chúng chỉ được đảm
bảo nếu đầu vào đáp ứng các yêu cầu cụ thể. Panic khi hợp đồng bị vi phạm là hợp lý vì vi phạm hợp đồng luôn cho thấy một lỗi phía bên gọi, và đó không phải loại lỗi bạn muốn mã gọi phải xử lý tường minh. Thực tế, không có cách hợp lý nào để mã gọi phục hồi; các _lập trình viên_ gọi cần sửa mã.
Hợp đồng của một hàm, đặc biệt khi vi phạm sẽ gây ra panic, nên được giải thích trong tài liệu API của hàm.

Tuy nhiên, có nhiều bước kiểm tra lỗi trong tất cả các hàm của bạn sẽ dài dòng và phiền phức. May mắn là bạn có thể dùng hệ thống kiểu của Rust (và do đó việc kiểm tra kiểu do trình biên dịch thực hiện) để làm nhiều bước kiểm tra giúp bạn. Nếu hàm của bạn có một kiểu cụ thể làm tham số, bạn có
thể tiếp tục logic mã của mình khi biết rằng trình biên dịch đã đảm bảo bạn có một giá trị hợp lệ. Ví dụ, nếu bạn có một kiểu thay vì `Option`, chương trình của bạn mong đợi có _thứ gì đó_ thay vì _không có gì_. Mã của bạn khi đó không phải xử lý hai trường hợp cho các variant `Some` và
`None`: nó sẽ chỉ có một trường hợp là chắc chắn có giá trị. Mã cố truyền không có gì vào hàm của bạn thậm chí sẽ không biên dịch được, nên hàm của bạn không phải kiểm tra trường hợp đó lúc chạy. Một ví dụ khác là dùng kiểu số nguyên không dấu như `u32`, đảm bảo tham số không bao giờ âm.

<!-- Old headings. Do not remove or links may break. -->

<a id="creating-custom-types-for-validation"></a>

### Kiểu tùy chỉnh để kiểm tra tính hợp lệ {#custom-types-for-validation}

Hãy đưa ý tưởng dùng hệ thống kiểu của Rust để đảm bảo chúng ta có một giá trị hợp lệ đi thêm một bước và xem xét việc tạo một kiểu tùy chỉnh để kiểm tra tính hợp lệ. Hãy nhớ trò chơi đoán số ở Chương 2 trong đó mã của chúng ta yêu cầu người dùng đoán một số từ 1 đến 100. Chúng ta chưa bao giờ
kiểm tra rằng dự đoán của người dùng nằm giữa các số đó trước khi so sánh nó với số bí mật; chúng ta chỉ kiểm tra rằng dự đoán là số dương. Trong trường hợp này, hậu quả không quá nghiêm trọng: kết quả “Too high” hoặc “Too low” của chúng ta vẫn đúng. Nhưng sẽ là một cải tiến hữu ích nếu
hướng dẫn người dùng đến các dự đoán hợp lệ và có hành vi khác khi người dùng đoán một số nằm ngoài phạm vi so với khi người dùng gõ, chẳng hạn, chữ cái thay thế.

Một cách để làm điều này là phân tích dự đoán thành `i32` thay vì chỉ `u32` để cho phép các số có khả năng âm, rồi thêm một bước kiểm tra số nằm trong phạm vi, như sau:

<Listing file-name="src/main.rs">

```rust,ignore
{{#rustdoc_include ../listings/ch09-error-handling/no-listing-09-guess-out-of-range/src/main.rs:here}}
```

</Listing>

Biểu thức `if` kiểm tra xem giá trị của chúng ta có nằm ngoài phạm vi không, cho người dùng biết về vấn đề, và gọi `continue` để bắt đầu lần lặp tiếp theo của vòng lặp và yêu cầu dự đoán khác. Sau biểu thức `if`, chúng ta có thể tiến hành các phép so sánh giữa `guess` và số bí mật khi
biết rằng `guess` nằm giữa 1 và 100.

Tuy nhiên, đây không phải giải pháp lý tưởng: nếu việc chương trình chỉ hoạt động trên các giá trị từ 1 đến 100 là tuyệt đối quan trọng, và nó có nhiều hàm có yêu cầu này, việc có một bước kiểm tra như thế này trong mọi hàm sẽ tẻ nhạt (và có thể ảnh hưởng đến hiệu năng).

Thay vào đó, chúng ta có thể tạo một kiểu mới trong một module riêng và đặt các bước kiểm tra tính hợp lệ trong một hàm tạo instance của kiểu thay vì lặp lại các bước kiểm tra ở khắp nơi. Nhờ vậy, các hàm có thể an toàn dùng kiểu mới trong chữ ký của chúng và tự tin dùng các giá trị
chúng nhận được. Listing 9-13 cho thấy một cách định nghĩa kiểu `Guess` chỉ tạo một instance của `Guess` nếu hàm `new` nhận một giá trị từ 1 đến 100.

<Listing number="9-13" caption="Một kiểu `Guess` chỉ tiếp tục với các giá trị từ 1 đến 100" file-name="src/guessing_game.rs">

```rust
{{#rustdoc_include ../listings/ch09-error-handling/listing-09-13/src/guessing_game.rs}}
```

</Listing>

Lưu ý rằng mã này trong *src/guessing_game.rs* phụ thuộc vào việc thêm khai báo module `mod guessing_game;` trong *src/lib.rs* mà chúng ta chưa trình bày ở đây. Trong file của module mới này, chúng ta định nghĩa một struct tên `Guess` có một trường tên `value` chứa một `i32`. Đây là nơi
số sẽ được lưu.

Sau đó, chúng ta cài đặt một hàm liên kết tên `new` trên `Guess` tạo các instance của các giá trị `Guess`. Hàm `new` được định nghĩa có một tham số tên `value` kiểu `i32` và trả về một `Guess`. Mã trong thân hàm `new` kiểm tra `value` để đảm bảo nó nằm giữa 1 và 100. Nếu `value` không
vượt qua bài kiểm tra này, chúng ta gọi `panic!`, điều này sẽ cảnh báo lập trình viên đang viết mã gọi rằng họ có một lỗi cần sửa, vì tạo một `Guess` với một `value` nằm ngoài phạm vi này sẽ vi phạm hợp đồng mà `Guess::new` đang dựa vào. Các điều kiện mà `Guess::new` có thể panic nên
được thảo luận trong tài liệu API công khai của nó; chúng ta sẽ đề cập các quy ước tài liệu cho biết khả năng có `panic!` trong tài liệu API mà bạn tạo ở Chương 14. Nếu `value` vượt qua bài kiểm tra, chúng ta tạo một `Guess` mới với trường `value` được đặt bằng tham số `value` và
trả về `Guess`.

Tiếp theo, chúng ta cài đặt một phương thức tên `value` mượn `self`, không có tham số nào khác, và trả về một `i32`. Loại phương thức này đôi khi được gọi là _getter_ vì mục đích của nó là lấy một số dữ liệu từ các trường của nó và trả về. Phương thức public này là cần thiết vì trường
`value` của struct `Guess` là private. Việc trường `value` là private là quan trọng để mã dùng struct `Guess` không được phép đặt `value` trực tiếp: mã bên ngoài module `guessing_game` _phải_ dùng hàm `Guess::new` để tạo một instance của `Guess`, nhờ đó đảm bảo không có cách nào để một
`Guess` có một `value` chưa được kiểm tra bởi các điều kiện trong hàm `Guess::new`.

Một hàm có tham số hoặc chỉ trả về các số từ 1 đến 100 khi đó có thể khai báo trong chữ ký của nó rằng nó nhận hoặc trả về một `Guess` thay vì một `i32` và sẽ không cần thực hiện bất kỳ bước kiểm tra bổ sung nào trong thân hàm.

## Tóm tắt {#summary}

Các tính năng xử lý lỗi của Rust được thiết kế để giúp bạn viết mã vững chắc hơn. Macro `panic!` báo hiệu rằng chương trình của bạn đang ở trạng thái nó không thể xử lý và cho phép bạn bảo tiến trình dừng lại thay vì cố tiếp tục với các giá trị không hợp lệ hoặc không chính xác. Enum
`Result` dùng hệ thống kiểu của Rust để cho biết các thao tác có thể thất bại theo cách mà mã của bạn có thể phục hồi. Bạn có thể dùng `Result` để cho mã gọi mã của bạn biết rằng nó cũng cần xử lý khả năng thành công hoặc thất bại. Dùng `panic!` và `Result` trong các tình huống phù
hợp sẽ làm mã của bạn đáng tin cậy hơn khi đối mặt với những vấn đề không thể tránh khỏi.

Giờ bạn đã thấy những cách hữu ích mà thư viện chuẩn dùng generic với các enum `Option` và `Result`, chúng ta sẽ nói về cách generic hoạt động và cách bạn có thể dùng chúng trong mã của mình.

[encoding]: ch18-03-oo-design-patterns.html#encoding-states-and-behavior-as-types
