# Các khái niệm lập trình phổ biến {#common-programming-concepts}

Chương này đề cập các khái niệm xuất hiện trong hầu hết mọi ngôn ngữ lập trình
và cách chúng hoạt động trong Rust. Nhiều ngôn ngữ lập trình có rất nhiều điểm
chung ở cốt lõi. Không khái niệm nào được trình bày trong chương này là riêng
của Rust, nhưng chúng ta sẽ thảo luận về chúng trong bối cảnh của Rust và giải
thích các quy ước khi sử dụng chúng.

Cụ thể, bạn sẽ học về biến, các kiểu cơ bản, hàm, chú thích và luồng điều khiển.
Những nền tảng này sẽ có mặt trong mọi chương trình Rust, và học chúng sớm sẽ cho
bạn một cốt lõi vững chắc để bắt đầu.

> #### Từ khóa
>
> Ngôn ngữ Rust có một tập các _từ khóa_ chỉ được dành riêng cho ngôn ngữ sử
> dụng, giống như ở các ngôn ngữ khác. Hãy nhớ rằng bạn không thể dùng những từ
> này làm tên biến hoặc tên hàm. Hầu hết các từ khóa có ý nghĩa đặc biệt, và bạn
> sẽ dùng chúng để thực hiện nhiều tác vụ khác nhau trong chương trình Rust; một
> vài từ khóa hiện chưa có chức năng nào gắn với chúng nhưng đã được dành riêng
> cho những chức năng có thể được thêm vào Rust trong tương lai. Bạn có thể tìm
> danh sách các từ khóa trong [Phụ lục A][appendix_a]<!-- ignore -->.

[appendix_a]: appendix-01-keywords.md
