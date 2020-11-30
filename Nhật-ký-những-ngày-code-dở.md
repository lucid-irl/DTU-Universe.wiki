**11/11/2020**

Hôm nay tối ưu đoạn code quét xung đột.
Biết là xoá đi chất xám của bản thân thì tiếc lắm. Nhưng đây là cái phải làm. _KHÔNG ai tắm trên cùng một dòng sông_ cả. Rõ ràng là 4 cái vòng for kèm theo 2 con if đi cùng sẽ khiến team mình khó đọc code hơn. Những ý tưởng mới được mình nghĩ ra lúc code sẽ làm cho đoạn code tối ưu và ứng dụng chạy tốt hơn. Cho nên hi sinh là xứng đáng.
![Code thật ngu để Ctrl+Z](https://images.unsplash.com/photo-1515879218367-8466d910aaa4?ixlib=rb-1.2.1&ixid=eyJhcHBfaWQiOjEyMDd9&auto=format&fit=crop&w=1950&q=80)

**12/11/2020**

Mình nghĩ ra được cách làm cho VSCode hiểu được QObject trả về từ findChild là QWidget gì. Nó kiểu như một dạng ép kiểu cú pháp nhằm giúp thuận tiện hơn trong lúc code.

**13/11/2020 Thứ Sáu**

Cục nợ kỹ thuật là cục nợ mà ai cũng muốn giảm thiếu. Những lúc tôi tưởng chừng kiến trúc của mình an toàn và thấy rằng không có cục nợ kỹ thuật nào ở đây thì đùng một phát, khi chỉnh nó về đúng hướng thì tôi nhận ra rằng cục nợ này to đến cỡ nào. Và rồi...
Sai ban đầu ngay từ ý tưởng, đến kiến trúc nó sẽ tạo ra một cục nợ to thật to nấp mình vô cùng kỹ cho đến khi ta định hướng dự án lại cho nó đi đúng hướng, nó xuất hiện và vả vào mặt mình rằng:
* Một phương thức hoặc hàm phải thao tác trên tham số được truyền vào nó, không được thao tác trên một biến toàn cục.
* Một phương thức, hàm cần phải giữ được những liên kết lỏng lẻo với class cha/file chứa nó.
* Kiến trúc kỹ càng là cần thiết.

**16/11/2000**

Thực hiện xoá item trong list hãy dùng while thay vì for.

**30/11/2020**

Với PyQt5, sử dụng signal để phát đi những sự kiện thay vì bắt giá trị trả về từ return. Chúng hiệu quả trong trường hợp class Dữ liệu con có sự thay đổi trong runtime.