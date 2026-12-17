# Nền tảng của lập trình bất đồng bộ: Async, Await, Future và Stream {#fundamentals-of-asynchronous-programming-async-await-futures-and-streams}

Nhiều thao tác chúng ta yêu cầu máy tính thực hiện có thể mất một lúc để hoàn thành. Sẽ thật tốt nếu chúng ta có thể làm việc khác trong khi chờ các tiến trình chạy lâu đó hoàn tất. Máy tính hiện đại cung cấp hai kỹ thuật để làm việc trên nhiều hơn một thao tác tại một thời điểm: song song (parallelism) và đồng thời (concurrency). Tuy nhiên, logic của chương trình chúng ta chủ yếu được viết theo kiểu tuyến tính. Chúng ta muốn có thể chỉ định các thao tác mà chương trình nên thực hiện và các điểm mà tại đó một hàm có thể tạm dừng và một phần khác của chương trình có thể chạy thay thế, mà không cần chỉ định trước chính xác thứ tự và cách thức mỗi đoạn mã nên chạy. _Lập trình bất đồng bộ (asynchronous programming)_ là một abstraction cho phép chúng ta biểu đạt mã của mình theo các điểm tạm dừng tiềm năng và các kết quả cuối cùng, và lo liệu các chi tiết phối hợp cho chúng ta.

Chương này xây dựng trên việc dùng thread của Chương 16 cho song song và đồng thời bằng cách giới thiệu một cách tiếp cận thay thế để viết mã: future, stream của Rust, và cú pháp `async` và `await` cho phép chúng ta biểu đạt cách các thao tác có thể bất đồng bộ, và các crate bên thứ ba cài đặt các runtime bất đồng bộ: mã quản lý và phối hợp việc thực thi các thao tác bất đồng bộ.

Hãy xét một ví dụ. Giả sử bạn đang xuất một video bạn đã tạo về một buổi lễ gia đình, một thao tác có thể mất từ vài phút đến vài giờ. Việc xuất video sẽ dùng nhiều sức mạnh CPU và GPU nhất có thể. Nếu bạn chỉ có một nhân CPU và hệ điều hành của bạn không tạm dừng việc xuất đó cho đến khi nó hoàn thành—tức là nếu nó thực thi việc xuất _đồng bộ_—bạn không thể làm gì khác trên máy tính trong khi tác vụ đó chạy. Đó sẽ là một trải nghiệm khá bực bội. May mắn là hệ điều hành của máy tính bạn có thể, và thực sự đang, ngắt việc xuất một cách vô hình đủ thường xuyên để cho phép bạn làm việc khác đồng thời.

Giờ giả sử bạn đang tải xuống một video do người khác chia sẻ, cũng có thể mất một lúc nhưng không chiếm nhiều thời gian CPU. Trong trường hợp này, CPU phải chờ dữ liệu đến từ mạng. Dù bạn có thể bắt đầu đọc dữ liệu khi nó bắt đầu đến, có thể mất một thời gian để tất cả xuất hiện. Ngay cả khi dữ liệu đã có đủ, nếu video khá lớn, có thể mất ít nhất một hai giây để tải tất cả. Điều đó nghe có vẻ không nhiều, nhưng đó là một khoảng thời gian rất dài với một bộ xử lý hiện đại, có thể thực hiện hàng tỷ thao tác mỗi giây. Một lần nữa, hệ điều hành của bạn sẽ ngắt chương trình của bạn một cách vô hình để cho phép CPU thực hiện công việc khác trong khi chờ lời gọi mạng hoàn tất.

Việc xuất video là một ví dụ về thao tác _CPU-bound_ hay _compute-bound_ (bị giới hạn bởi CPU/tính toán). Nó bị giới hạn bởi tốc độ xử lý dữ liệu tiềm năng của máy tính trong CPU hoặc GPU, và bao nhiêu phần của tốc độ đó nó có thể dành cho thao tác. Việc tải video xuống là một ví dụ về thao tác _I/O-bound_ (bị giới hạn bởi I/O), vì nó bị giới hạn bởi tốc độ _đầu vào và đầu ra_ của máy tính; nó chỉ có thể nhanh bằng tốc độ dữ liệu có thể được gửi qua mạng.

Trong cả hai ví dụ này, các ngắt vô hình của hệ điều hành cung cấp một dạng đồng thời. Tuy nhiên, sự đồng thời đó chỉ xảy ra ở cấp toàn bộ chương trình: hệ điều hành ngắt một chương trình để các chương trình khác làm việc. Trong nhiều trường hợp, vì chúng ta hiểu chương trình của mình ở mức chi tiết hơn nhiều so với hệ điều hành, chúng ta có thể phát hiện các cơ hội đồng thời mà hệ điều hành không thể thấy.

Ví dụ, nếu chúng ta đang xây dựng một công cụ quản lý tải file, chúng ta nên có thể viết chương trình sao cho việc bắt đầu một lần tải sẽ không làm đơ UI, và người dùng nên có thể bắt đầu nhiều lần tải cùng lúc. Tuy nhiên, nhiều API hệ điều hành để tương tác với mạng là _chặn (blocking)_; tức là chúng chặn tiến trình của chương trình cho đến khi dữ liệu chúng đang xử lý hoàn toàn sẵn sàng.

> Lưu ý: Đây là cách _hầu hết_ lời gọi hàm hoạt động, nếu bạn nghĩ về nó. Tuy nhiên, thuật ngữ _blocking_ thường được dành cho các lời gọi hàm tương tác với file, mạng hoặc các tài nguyên khác trên máy tính, vì đó là những trường hợp một chương trình riêng lẻ sẽ hưởng lợi từ việc thao tác _không_ chặn.

Chúng ta có thể tránh chặn thread chính bằng cách tạo một thread chuyên dụng để tải mỗi file. Tuy nhiên, chi phí tài nguyên hệ thống do các thread đó dùng cuối cùng sẽ trở thành vấn đề. Sẽ tốt hơn nếu lời gọi ngay từ đầu không chặn, và thay vào đó chúng ta có thể định nghĩa một số tác vụ mà chúng ta muốn chương trình hoàn thành và để runtime chọn thứ tự và cách thức tốt nhất để chạy chúng.

Đó chính xác là điều abstraction _async_ (viết tắt của _asynchronous_) của Rust mang lại cho chúng ta. Trong chương này, bạn sẽ học tất cả về async khi chúng ta đề cập các chủ đề sau:

- Cách dùng cú pháp `async` và `await` của Rust và thực thi các hàm bất đồng bộ với một runtime
- Cách dùng mô hình async để giải quyết một số thách thức giống những gì chúng ta đã xem ở Chương 16
- Cách đa luồng và async cung cấp các giải pháp bổ sung cho nhau mà bạn có thể kết hợp trong nhiều trường hợp

Tuy nhiên, trước khi chúng ta xem async hoạt động thế nào trong thực tế, chúng ta cần đi đường vòng ngắn để thảo luận về sự khác biệt giữa song song và đồng thời.

## Song song và đồng thời {#parallelism-and-concurrency}

Cho đến giờ chúng ta đã coi song song và đồng thời gần như có thể thay thế nhau. Giờ chúng ta cần phân biệt chúng chính xác hơn, vì sự khác biệt sẽ lộ ra khi chúng ta bắt đầu làm việc.

Hãy xét các cách khác nhau mà một nhóm có thể chia công việc trong một dự án phần mềm. Bạn có thể giao cho một thành viên nhiều tác vụ, giao cho mỗi thành viên một tác vụ, hoặc dùng kết hợp hai cách tiếp cận.

Khi một cá nhân làm việc trên nhiều tác vụ khác nhau trước khi bất kỳ tác vụ nào hoàn thành, đây là _đồng thời (concurrency)_. Một cách cài đặt đồng thời tương tự như có hai dự án khác nhau được checkout trên máy tính của bạn, và khi bạn chán hoặc bị kẹt ở một dự án, bạn chuyển sang dự án kia. Bạn chỉ là một người, nên bạn không thể tiến bộ ở cả hai tác vụ vào đúng cùng một thời điểm, nhưng bạn có thể làm nhiều việc, tiến bộ ở từng việc một bằng cách chuyển đổi giữa chúng (xem Hình 17-1).

<figure>

<img src="img/trpl17-01.svg" class="center" alt="Một sơ đồ với các hộp xếp chồng có nhãn Task A và Task B, với các hình thoi bên trong biểu diễn các tác vụ con. Các mũi tên chỉ từ A1 đến B1, B1 đến A2, A2 đến B2, B2 đến A3, A3 đến A4, và A4 đến B3. Các mũi tên giữa các tác vụ con cắt qua các hộp giữa Task A và Task B." />

<figcaption>Hình 17-1: Một quy trình đồng thời, chuyển đổi giữa Task A và Task B</figcaption>

</figure>

Khi nhóm chia một nhóm tác vụ bằng cách để mỗi thành viên nhận một tác vụ và làm việc trên nó một mình, đây là _song song (parallelism)_. Mỗi người trong nhóm có thể tiến bộ vào đúng cùng một thời điểm (xem Hình 17-2).

<figure>

<img src="img/trpl17-02.svg" class="center" alt="Một sơ đồ với các hộp xếp chồng có nhãn Task A và Task B, với các hình thoi bên trong biểu diễn các tác vụ con. Các mũi tên chỉ từ A1 đến A2, A2 đến A3, A3 đến A4, B1 đến B2, và B2 đến B3. Không có mũi tên nào cắt giữa các hộp của Task A và Task B." />

<figcaption>Hình 17-2: Một quy trình song song, nơi công việc diễn ra độc lập trên Task A và Task B</figcaption>

</figure>

Trong cả hai quy trình này, bạn có thể phải phối hợp giữa các tác vụ khác nhau. Có lẽ bạn nghĩ tác vụ được giao cho một người hoàn toàn độc lập với công việc của mọi người khác, nhưng thực ra nó đòi hỏi một người khác trong nhóm hoàn thành tác vụ của họ trước. Một phần công việc có thể được làm song song, nhưng một phần thực ra là _tuần tự (serial)_: nó chỉ có thể xảy ra theo một chuỗi, tác vụ này sau tác vụ khác, như trong Hình 17-3.

<figure>

<img src="img/trpl17-03.svg" class="center" alt="Một sơ đồ với các hộp xếp chồng có nhãn Task A và Task B, với các hình thoi bên trong biểu diễn các tác vụ con. Trong Task A, các mũi tên chỉ từ A1 đến A2, từ A2 đến một cặp đường thẳng đứng dày giống ký hiệu “tạm dừng”, và từ ký hiệu đó đến A3. Trong task B, các mũi tên chỉ từ B1 đến B2, từ B2 đến B3, từ B3 đến A3, và từ B3 đến B4." />

<figcaption>Hình 17-3: Một quy trình song song một phần, nơi công việc diễn ra độc lập trên Task A và Task B cho đến khi Task A3 bị chặn chờ kết quả của Task B3.</figcaption>

</figure>

Tương tự, bạn có thể nhận ra rằng một trong các tác vụ của chính bạn phụ thuộc vào một tác vụ khác của bạn. Giờ công việc đồng thời của bạn cũng đã trở thành tuần tự.

Song song và đồng thời cũng có thể giao nhau. Nếu bạn biết rằng một đồng nghiệp bị kẹt cho đến khi bạn hoàn thành một trong các tác vụ của mình, bạn có thể sẽ tập trung mọi nỗ lực vào tác vụ đó để “gỡ chặn” đồng nghiệp. Bạn và đồng nghiệp của bạn không còn có thể làm việc song song, và bạn cũng không còn có thể làm việc đồng thời trên các tác vụ của riêng mình.

Cùng những động lực cơ bản đó xuất hiện với phần mềm và phần cứng. Trên một máy có một nhân CPU, CPU chỉ có thể thực hiện một thao tác tại một thời điểm, nhưng nó vẫn có thể làm việc đồng thời. Dùng các công cụ như thread, tiến trình và async, máy tính có thể tạm dừng một hoạt động và chuyển sang các hoạt động khác trước khi cuối cùng quay lại hoạt động đầu tiên đó. Trên một máy có nhiều nhân CPU, nó cũng có thể làm việc song song. Một nhân có thể thực hiện một tác vụ trong khi nhân khác thực hiện một tác vụ hoàn toàn không liên quan, và các thao tác đó thực sự diễn ra cùng một lúc.

Chạy mã async trong Rust thường diễn ra đồng thời. Tùy thuộc vào phần cứng, hệ điều hành và runtime async chúng ta đang dùng (sẽ nói thêm về runtime async ngay sau đây), sự đồng thời đó cũng có thể dùng song song bên dưới.

Giờ hãy đi sâu vào cách lập trình async trong Rust thực sự hoạt động.
