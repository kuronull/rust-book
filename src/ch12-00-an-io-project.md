# Dự án I/O: Xây dựng chương trình dòng lệnh {#an-io-project-building-a-command-line-program}

Chương này là phần ôn lại nhiều kỹ năng bạn đã học cho đến giờ và là phần khám phá thêm một vài tính năng của thư viện chuẩn. Chúng ta sẽ xây dựng một công cụ dòng lệnh tương tác với file và đầu vào/đầu ra dòng lệnh để thực hành một số khái niệm Rust mà bạn hiện đã nắm được.

Tốc độ, độ an toàn, đầu ra là một file nhị phân đơn và khả năng hỗ trợ đa nền tảng của Rust làm cho nó trở thành một ngôn ngữ lý tưởng để tạo công cụ dòng lệnh, nên với dự án của chúng ta, chúng ta sẽ làm phiên bản của riêng mình của công cụ tìm kiếm dòng lệnh cổ điển `grep` (**g**lobally search a **r**egular **e**xpression and **p**rint). Trong trường hợp sử dụng đơn giản nhất, `grep` tìm kiếm một chuỗi được chỉ định trong một file được chỉ định. Để làm vậy, `grep` nhận làm đối số một đường dẫn file và một chuỗi. Sau đó, nó đọc file, tìm các dòng trong file đó chứa chuỗi đối số, và in các dòng đó ra.

Trong quá trình này, chúng ta sẽ cho thấy cách làm cho công cụ dòng lệnh của chúng ta dùng các tính năng terminal mà nhiều công cụ dòng lệnh khác dùng. Chúng ta sẽ đọc giá trị của một biến môi trường để cho phép người dùng cấu hình hành vi của công cụ. Chúng ta cũng sẽ in thông báo lỗi ra luồng console lỗi chuẩn (`stderr`) thay vì đầu ra chuẩn (`stdout`) để, chẳng hạn, người dùng có thể chuyển hướng đầu ra thành công vào một file trong khi vẫn thấy thông báo lỗi trên màn hình.

Một thành viên cộng đồng Rust, Andrew Gallant, đã tạo một phiên bản `grep` đầy đủ tính năng, rất nhanh, gọi là `ripgrep`. So sánh ra, phiên bản của chúng ta sẽ khá đơn giản, nhưng chương này sẽ cung cấp cho bạn một số kiến thức nền tảng bạn cần để hiểu một dự án thực tế như `ripgrep`.

Dự án `grep` của chúng ta sẽ kết hợp một số khái niệm bạn đã học cho đến giờ:

- Tổ chức mã ([Chương 7][ch7]<!-- ignore -->)
- Dùng vector và chuỗi ([Chương 8][ch8]<!-- ignore -->)
- Xử lý lỗi ([Chương 9][ch9]<!-- ignore -->)
- Dùng trait và lifetime khi thích hợp ([Chương 10][ch10]<!-- ignore -->)
- Viết kiểm thử ([Chương 11][ch11]<!-- ignore -->)

Chúng ta cũng sẽ giới thiệu ngắn gọn về closure, iterator và trait object, mà [Chương 13][ch13]<!-- ignore --> và [Chương 18][ch18]<!-- ignore --> sẽ đề cập chi tiết.

[ch7]: ch07-00-managing-growing-projects-with-packages-crates-and-modules.html
[ch8]: ch08-00-common-collections.html
[ch9]: ch09-00-error-handling.html
[ch10]: ch10-00-generics.html
[ch11]: ch11-00-testing.html
[ch13]: ch13-00-functional-features.html
[ch18]: ch18-00-oop.html
