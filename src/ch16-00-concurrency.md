# Lập trình đồng thời không sợ hãi (Fearless Concurrency) {#fearless-concurrency}

Xử lý lập trình đồng thời một cách an toàn và hiệu quả là một trong những mục tiêu lớn khác của Rust. _Lập trình đồng thời (concurrent programming)_, trong đó các phần khác nhau của chương trình thực thi độc lập, và _lập trình song song (parallel programming)_, trong đó các phần khác nhau của chương trình thực thi cùng một lúc, đang ngày càng quan trọng khi ngày càng nhiều máy tính tận dụng nhiều bộ xử lý của chúng. Trong lịch sử, lập trình trong những ngữ cảnh này khó và dễ sai sót. Rust hy vọng thay đổi điều đó.

Ban đầu, nhóm Rust nghĩ rằng đảm bảo an toàn bộ nhớ và ngăn chặn các vấn đề về đồng thời là hai thách thức riêng biệt cần được giải quyết bằng các phương pháp khác nhau. Theo thời gian, nhóm phát hiện ra rằng các hệ thống ownership và kiểu là một bộ công cụ mạnh mẽ giúp quản lý các vấn đề an toàn bộ nhớ _và_ đồng thời! Bằng cách tận dụng ownership và kiểm tra kiểu, nhiều lỗi đồng thời là lỗi lúc biên dịch trong Rust thay vì lỗi lúc chạy. Do đó, thay vì khiến bạn mất nhiều thời gian cố tái tạo chính xác các hoàn cảnh mà một lỗi đồng thời lúc chạy xảy ra, mã sai sẽ từ chối biên dịch và đưa ra một lỗi giải thích vấn đề. Kết quả là, bạn có thể sửa mã trong khi đang làm việc với nó thay vì có thể sau khi nó đã được đưa lên production. Chúng tôi đã đặt biệt danh cho khía cạnh này của Rust là _fearless concurrency_ (đồng thời không sợ hãi). Fearless concurrency cho phép bạn viết mã không có các lỗi tinh vi và dễ tái cấu trúc mà không đưa ra lỗi mới.

> Lưu ý: Để đơn giản, chúng tôi sẽ gọi nhiều vấn đề là _đồng thời (concurrent)_ thay vì chính xác hơn bằng cách nói _đồng thời và/hoặc song song_. Với chương này, xin hãy tự thay thế _đồng thời và/hoặc song song_ trong đầu mỗi khi chúng tôi dùng _đồng thời_. Trong chương tiếp theo, nơi sự phân biệt quan trọng hơn, chúng tôi sẽ cụ thể hơn.

Nhiều ngôn ngữ giáo điều về các giải pháp chúng đưa ra để xử lý các vấn đề đồng thời. Ví dụ, Erlang có chức năng thanh lịch cho đồng thời truyền thông điệp nhưng chỉ có những cách khó hiểu để chia sẻ trạng thái giữa các thread. Chỉ hỗ trợ một tập con các giải pháp khả dĩ là một chiến lược hợp lý cho các ngôn ngữ cấp cao hơn vì một ngôn ngữ cấp cao hứa hẹn lợi ích từ việc từ bỏ một số quyền kiểm soát để có abstraction. Tuy nhiên, các ngôn ngữ cấp thấp hơn được kỳ vọng cung cấp giải pháp có hiệu năng tốt nhất trong bất kỳ tình huống nào và có ít abstraction hơn trên phần cứng. Do đó, Rust cung cấp nhiều công cụ để mô hình hóa các vấn đề theo bất kỳ cách nào phù hợp với tình huống và yêu cầu của bạn.

Đây là các chủ đề chúng ta sẽ đề cập trong chương này:

- Cách tạo thread để chạy nhiều đoạn mã cùng lúc
- Đồng thời _truyền thông điệp (message-passing)_, nơi các channel gửi thông điệp giữa các thread
- Đồng thời _trạng thái chia sẻ (shared-state)_, nơi nhiều thread có quyền truy cập vào một mẩu dữ liệu
- Các trait `Sync` và `Send`, mở rộng các đảm bảo đồng thời của Rust cho các kiểu do người dùng định nghĩa cũng như các kiểu do thư viện chuẩn cung cấp
