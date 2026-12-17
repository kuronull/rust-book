# Tìm hiểu về quyền sở hữu (Ownership) {#understanding-ownership}

Ownership là tính năng độc đáo nhất của Rust và có những tác động sâu sắc đến phần
còn lại của ngôn ngữ. Nó cho phép Rust đưa ra các đảm bảo về an toàn bộ nhớ mà không
cần garbage collector, vì vậy việc hiểu ownership hoạt động thế nào là rất quan
trọng. Trong chương này, chúng ta sẽ nói về ownership cũng như một số tính năng liên
quan: borrowing (mượn), slice, và cách Rust bố trí dữ liệu trong bộ nhớ.
