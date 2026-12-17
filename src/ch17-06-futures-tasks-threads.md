## Tổng hợp: Future, Task và Thread {#putting-it-all-together-futures-tasks-and-threads}

Như chúng ta đã thấy ở [Chương 16][ch16]<!-- ignore -->, thread cung cấp một cách tiếp cận cho đồng thời. Chúng ta đã thấy một cách tiếp cận khác trong chương này: dùng async với future và stream. Nếu bạn đang thắc mắc khi nào chọn phương pháp này thay vì phương pháp kia, câu trả lời là: tùy! Và trong nhiều trường hợp, lựa chọn không phải thread _hoặc_ async mà là thread _và_ async.

Nhiều hệ điều hành đã cung cấp các mô hình đồng thời dựa trên thread trong nhiều thập kỷ, và nhiều ngôn ngữ lập trình hỗ trợ chúng do đó. Tuy nhiên, các mô hình này không phải không có đánh đổi. Trên nhiều hệ điều hành, chúng dùng khá nhiều bộ nhớ cho mỗi thread. Thread cũng chỉ là một lựa chọn khi hệ điều hành và phần cứng của bạn hỗ trợ chúng. Không giống máy tính để bàn và di động phổ thông, một số hệ thống nhúng hoàn toàn không có hệ điều hành, nên chúng cũng không có thread.

Mô hình async cung cấp một tập đánh đổi khác—và cuối cùng bổ sung. Trong mô hình async, các thao tác đồng thời không đòi hỏi thread riêng của chúng. Thay vào đó, chúng có thể chạy trên các task, như khi chúng ta dùng `trpl::spawn_task` để khởi động công việc từ một hàm đồng bộ trong mục stream. Task tương tự thread, nhưng thay vì được hệ điều hành quản lý, nó được quản lý bởi mã cấp thư viện: runtime.

Có lý do các API để tạo thread và tạo task rất giống nhau. Thread đóng vai trò ranh giới cho các tập thao tác đồng bộ; đồng thời có thể xảy ra _giữa_ các thread. Task đóng vai trò ranh giới cho các tập thao tác _bất đồng bộ_; đồng thời có thể xảy ra cả _giữa_ và _trong_ các task, vì một task có thể chuyển đổi giữa các future trong thân của nó. Cuối cùng, future là đơn vị đồng thời chi tiết nhất của Rust, và mỗi future có thể biểu diễn một cây các future khác. Runtime—cụ thể là executor của nó—quản lý các task, và task quản lý các future. Về mặt đó, task tương tự các thread nhẹ, do runtime quản lý với các khả năng bổ sung đến từ việc được runtime quản lý thay vì hệ điều hành.

Điều này không có nghĩa là task async luôn tốt hơn thread (hoặc ngược lại). Đồng thời bằng thread ở một số khía cạnh là một mô hình lập trình đơn giản hơn đồng thời bằng `async`. Điều đó có thể là điểm mạnh hoặc điểm yếu. Thread có phần “bắn rồi quên (fire and forget)”; chúng không có thứ tương đương gốc với future, nên chúng đơn giản chạy đến khi hoàn thành mà không bị ngắt ngoại trừ bởi chính hệ điều hành.

Và hóa ra thread và task thường hoạt động rất tốt cùng nhau, vì task có thể (ít nhất ở một số runtime) được di chuyển giữa các thread. Thực tế, bên dưới, runtime chúng ta đã dùng—bao gồm các hàm `spawn_blocking` và `spawn_task`—mặc định là đa luồng! Nhiều runtime dùng một cách tiếp cận gọi là _work stealing_ (trộm việc) để di chuyển task giữa các thread một cách trong suốt, dựa trên mức độ các thread hiện đang được sử dụng, nhằm cải thiện hiệu năng tổng thể của hệ thống. Cách tiếp cận đó thực sự đòi hỏi thread _và_ task, và do đó cả future.

Khi nghĩ nên dùng phương pháp nào khi nào, hãy cân nhắc các quy tắc ngón tay cái sau:

- Nếu công việc _rất có thể song song hóa_ (tức là CPU-bound), chẳng hạn xử lý một loạt dữ liệu mà mỗi phần có thể được xử lý riêng, thread là lựa chọn tốt hơn.
- Nếu công việc _rất đồng thời_ (tức là I/O-bound), chẳng hạn xử lý thông điệp từ một loạt nguồn khác nhau có thể đến theo các khoảng hoặc tốc độ khác nhau, async là lựa chọn tốt hơn.

Và nếu bạn cần cả song song và đồng thời, bạn không phải chọn giữa thread và async. Bạn có thể dùng chúng cùng nhau một cách tự do, để mỗi cái đóng vai trò nó giỏi nhất. Ví dụ, Listing 17-25 cho thấy một ví dụ khá phổ biến về loại kết hợp này trong mã Rust thực tế.

<Listing number="17-25" caption="Gửi thông điệp bằng mã chặn trong một thread và chờ các thông điệp trong một khối async" file-name="src/main.rs">

```rust
{{#rustdoc_include ../listings/ch17-async-await/listing-17-25/src/main.rs:all}}
```

</Listing>

Chúng ta bắt đầu bằng việc tạo một channel async, rồi tạo một thread nhận ownership của phía gửi của channel bằng từ khóa `move`. Trong thread, chúng ta gửi các số từ 1 đến 10, ngủ một giây giữa mỗi số. Cuối cùng, chúng ta chạy một future được tạo bằng một khối async được truyền cho `trpl::block_on` giống như chúng ta đã làm xuyên suốt chương. Trong future đó, chúng ta chờ các thông điệp đó, giống như trong các ví dụ truyền thông điệp khác chúng ta đã thấy.

Để quay lại kịch bản chúng ta đã mở đầu chương, hãy tưởng tượng chạy một tập các tác vụ mã hóa video bằng một thread chuyên dụng (vì mã hóa video là compute-bound) nhưng thông báo cho UI rằng các thao tác đó đã xong bằng một channel async. Có vô số ví dụ về những loại kết hợp này trong các trường hợp sử dụng thực tế.

## Tóm tắt {#summary}

Đây không phải lần cuối bạn thấy đồng thời trong cuốn sách này. Dự án ở [Chương 21][ch21]<!-- ignore --> sẽ áp dụng các khái niệm này trong một tình huống thực tế hơn các ví dụ đơn giản đã thảo luận ở đây và so sánh trực tiếp hơn việc giải quyết vấn đề bằng thread với bằng task và future.

Dù bạn chọn cách tiếp cận nào trong số này, Rust cung cấp cho bạn các công cụ bạn cần để viết mã đồng thời an toàn, nhanh—dù cho một web server thông lượng cao hay một hệ điều hành nhúng.

Tiếp theo, chúng ta sẽ nói về các cách theo thông lệ để mô hình hóa vấn đề và cấu trúc giải pháp khi chương trình Rust của bạn lớn hơn. Ngoài ra, chúng ta sẽ thảo luận cách các thành ngữ của Rust liên hệ với những thành ngữ bạn có thể đã quen từ lập trình hướng đối tượng.

[ch16]: ch16-00-concurrency.html
[combining-futures]: ch17-03-more-futures.html#building-our-own-async-abstractions
[streams]: ch17-04-streams.html#composing-streams
[ch21]: ch21-00-final-project-a-web-server.html
