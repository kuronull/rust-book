## Đọc một file {#reading-a-file}

Bây giờ chúng ta sẽ thêm chức năng đọc file được chỉ định trong đối số `file_path`. Trước tiên, chúng ta cần một file mẫu để kiểm thử: chúng ta sẽ dùng một file có một lượng nhỏ văn bản trên nhiều dòng với một số từ lặp lại. Listing 12-3 có một bài thơ của Emily Dickinson sẽ rất phù hợp! Hãy tạo một file tên _poem.txt_ ở cấp gốc của dự án, và nhập bài thơ “I’m Nobody! Who are you?”

<Listing number="12-3" file-name="poem.txt" caption="Một bài thơ của Emily Dickinson là một trường hợp kiểm thử tốt.">

```text
{{#include ../listings/ch12-an-io-project/listing-12-03/poem.txt}}
```

</Listing>

Khi đã có văn bản, hãy sửa _src/main.rs_ và thêm mã để đọc file, như trong Listing 12-4.

<Listing number="12-4" file-name="src/main.rs" caption="Đọc nội dung của file được chỉ định bởi đối số thứ hai">

```rust,should_panic,noplayground
{{#rustdoc_include ../listings/ch12-an-io-project/listing-12-04/src/main.rs:here}}
```

</Listing>

Đầu tiên, chúng ta đưa một phần liên quan của thư viện chuẩn vào bằng câu lệnh `use`: chúng ta cần `std::fs` để xử lý file.

Trong `main`, câu lệnh mới `fs::read_to_string` nhận `file_path`, mở file đó, và trả về một giá trị kiểu `std::io::Result<String>` chứa nội dung của file.

Sau đó, chúng ta lại thêm một câu lệnh `println!` tạm thời in giá trị của `contents` sau khi file được đọc để chúng ta có thể kiểm tra rằng chương trình đang hoạt động cho đến giờ.

Hãy chạy mã này với bất kỳ chuỗi nào làm đối số dòng lệnh đầu tiên (vì chúng ta chưa cài đặt phần tìm kiếm) và file _poem.txt_ làm đối số thứ hai:

```console
{{#rustdoc_include ../listings/ch12-an-io-project/listing-12-04/output.txt}}
```

Tuyệt! Mã đã đọc rồi in nội dung của file. Nhưng mã có một vài thiếu sót. Hiện giờ, hàm `main` có nhiều trách nhiệm: nhìn chung, hàm rõ ràng hơn và dễ bảo trì hơn nếu mỗi hàm chỉ chịu trách nhiệm cho một ý tưởng. Vấn đề khác là chúng ta chưa xử lý lỗi tốt như có thể. Chương trình vẫn còn nhỏ, nên những thiếu sót này không phải vấn đề lớn, nhưng khi chương trình lớn lên, sẽ khó sửa chúng gọn gàng hơn. Bắt đầu tái cấu trúc sớm khi phát triển một chương trình là một thực hành tốt vì tái cấu trúc một lượng mã nhỏ dễ hơn nhiều. Chúng ta sẽ làm điều đó tiếp theo.
