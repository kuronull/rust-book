# Kiểu Generic, Trait và Lifetime {#generic-types-traits-and-lifetimes}

Mọi ngôn ngữ lập trình đều có các công cụ để xử lý hiệu quả việc trùng lặp các khái niệm. Trong Rust, một công cụ như vậy là _generic_: các vật thay thế trừu tượng cho các kiểu cụ thể hoặc các thuộc tính khác. Chúng ta có thể biểu diễn hành vi của generic hoặc cách chúng liên hệ với các generic khác mà không cần
biết thứ gì sẽ ở vị trí của chúng khi biên dịch và chạy mã.

Hàm có thể nhận các tham số thuộc một kiểu generic nào đó, thay vì một kiểu cụ thể như `i32` hay `String`, theo cùng cách chúng nhận các tham số có giá trị chưa biết để chạy cùng một mã trên nhiều giá trị cụ thể. Thực tế, chúng ta đã dùng generic ở Chương 6 với `Option<T>`, ở Chương 8 với `Vec<T>` và
`HashMap<K, V>`, và ở Chương 9 với `Result<T, E>`. Trong chương này, bạn sẽ khám phá cách định nghĩa các kiểu, hàm và phương thức của riêng bạn bằng generic!

Trước tiên, chúng ta sẽ ôn lại cách tách một hàm để giảm trùng lặp mã. Sau đó chúng ta sẽ dùng cùng kỹ thuật để tạo một hàm generic từ hai hàm chỉ khác nhau ở kiểu của các tham số. Chúng ta cũng sẽ giải thích cách dùng kiểu generic trong định nghĩa struct và enum.

Sau đó, bạn sẽ học cách dùng trait để định nghĩa hành vi theo cách generic. Bạn có thể kết hợp trait với kiểu generic để ràng buộc một kiểu generic chỉ chấp nhận những kiểu có một hành vi cụ thể, thay vì chỉ bất kỳ kiểu nào.

Cuối cùng, chúng ta sẽ thảo luận _lifetime_: một dạng generic cung cấp cho trình biên dịch thông tin về cách các tham chiếu liên hệ với nhau. Lifetime cho phép chúng ta cung cấp cho trình biên dịch đủ thông tin về các giá trị được mượn để nó có thể đảm bảo rằng các tham chiếu sẽ hợp lệ trong nhiều tình huống
hơn so với khi không có sự giúp đỡ của chúng ta.

## Loại bỏ trùng lặp bằng cách tách một hàm {#removing-duplication-by-extracting-a-function}

Generic cho phép chúng ta thay thế các kiểu cụ thể bằng một chỗ giữ chỗ đại diện cho nhiều kiểu để loại bỏ trùng lặp mã. Trước khi đi sâu vào cú pháp generic, trước hết hãy xem cách loại bỏ trùng lặp theo cách không liên quan đến kiểu generic bằng cách tách một hàm thay thế các giá trị cụ thể bằng một chỗ giữ chỗ
đại diện cho nhiều giá trị. Sau đó, chúng ta sẽ áp dụng cùng kỹ thuật để tách một hàm generic! Bằng cách xem cách nhận ra mã trùng lặp mà bạn có thể tách thành một hàm, bạn sẽ bắt đầu nhận ra mã trùng lặp có thể dùng generic.

Chúng ta sẽ bắt đầu với chương trình ngắn trong Listing 10-1 tìm số lớn nhất trong một danh sách.

<Listing number="10-1" file-name="src/main.rs" caption="Tìm số lớn nhất trong một danh sách các số">

```rust
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/listing-10-01/src/main.rs:here}}
```

</Listing>

Chúng ta lưu một danh sách các số nguyên trong biến `number_list` và đặt một tham chiếu đến số đầu tiên trong danh sách vào một biến tên `largest`. Sau đó chúng ta lặp qua tất cả các số trong danh sách, và nếu số hiện tại lớn hơn số được lưu trong `largest`, chúng ta thay tham chiếu trong biến đó. Tuy
nhiên, nếu số hiện tại nhỏ hơn hoặc bằng số lớn nhất đã thấy cho đến giờ, biến không thay đổi, và mã chuyển sang số tiếp theo trong danh sách. Sau khi xét tất cả các số trong danh sách, `largest` sẽ tham chiếu đến số lớn nhất, trong trường hợp này là 100.

Giờ chúng ta được giao nhiệm vụ tìm số lớn nhất trong hai danh sách số khác nhau. Để làm vậy, chúng ta có thể chọn nhân đôi mã trong Listing 10-1 và dùng cùng logic ở hai nơi khác nhau trong chương trình, như trong Listing 10-2.

<Listing number="10-2" file-name="src/main.rs" caption="Mã tìm số lớn nhất trong *hai* danh sách số">

```rust
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/listing-10-02/src/main.rs}}
```

</Listing>

Dù mã này hoạt động, việc nhân đôi mã là tẻ nhạt và dễ sai sót. Chúng ta cũng phải nhớ cập nhật mã ở nhiều nơi khi muốn thay đổi nó.

Để loại bỏ sự trùng lặp này, chúng ta sẽ tạo một abstraction bằng cách định nghĩa một hàm hoạt động trên bất kỳ danh sách số nguyên nào được truyền vào làm tham số. Giải pháp này làm mã của chúng ta rõ ràng hơn và cho phép chúng ta biểu diễn khái niệm tìm số lớn nhất trong một danh sách một cách trừu
tượng.

Trong Listing 10-3, chúng ta tách mã tìm số lớn nhất thành một hàm tên `largest`. Sau đó, chúng ta gọi hàm để tìm số lớn nhất trong hai danh sách từ Listing 10-2. Chúng ta cũng có thể dùng hàm này trên bất kỳ danh sách giá trị `i32` nào khác mà chúng ta có thể có trong tương lai.

<Listing number="10-3" file-name="src/main.rs" caption="Mã được trừu tượng hóa để tìm số lớn nhất trong hai danh sách">

```rust
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/listing-10-03/src/main.rs:here}}
```

</Listing>

Hàm `largest` có một tham số gọi là `list`, đại diện cho bất kỳ slice cụ thể nào gồm các giá trị `i32` mà chúng ta có thể truyền vào hàm. Kết quả là, khi chúng ta gọi hàm, mã chạy trên các giá trị cụ thể mà chúng ta truyền vào.

Tóm lại, đây là các bước chúng ta đã thực hiện để đổi mã từ Listing 10-2 sang Listing 10-3:

1. Xác định mã trùng lặp.
1. Tách mã trùng lặp vào thân hàm, và chỉ định đầu vào và giá trị trả về của mã đó trong chữ ký hàm.
1. Cập nhật hai chỗ có mã trùng lặp để gọi hàm thay thế.

Tiếp theo, chúng ta sẽ dùng cùng các bước này với generic để giảm trùng lặp mã. Giống như thân hàm có thể hoạt động trên một `list` trừu tượng thay vì các giá trị cụ thể, generic cho phép mã hoạt động trên các kiểu trừu tượng.

Ví dụ, giả sử chúng ta có hai hàm: một hàm tìm phần tử lớn nhất trong một slice các giá trị `i32` và một hàm tìm phần tử lớn nhất trong một slice các giá trị `char`. Làm sao chúng ta loại bỏ sự trùng lặp đó? Hãy cùng tìm hiểu!
