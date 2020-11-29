# CS4RSA cho phép bạn thêm chức năng mới một cách dễ dàng
Quay lại với phần [kiến trúc chung](https://github.com/MrSometimeswinmid/DoAn/wiki/Ki%E1%BA%BFn-tr%C3%BAc). Một chức năng thêm vào dù thao tác với data hay không để cũng sẽ phải bắt đầu từ một nhánh mũi tên được vẽ từ khối Giao diện. Sau đó hãy triển khai như cách mà Semester đang làm.
## Có vài thứ cần lưu ý
1. Mọi dữ liệu trước khi vào main phải qua một chức năng.
2. Mọi dữ liệu trước khi từ main vào lại Local Storage hay Clound (Google Sheet) thì cũng phải đi qua một chức năng, hoặc một bộ làm sạch data của chức năng đó để đảm bảo dữ liệu vào ra được quản lý và đúng logic.
3. Triển khai các thành phần dữ liệu liên quan. Ví dụ như Semester có các Subject, Conflict, Schedule.
![Kiến trúc chung](https://live.staticflickr.com/65535/50660300637_7fed7322af_b.jpg)

**KIẾN TRÚC CỦA DỰ ÁN NÀY SẼ VẪN NHƯ TRÊN dù trong tương lai có thêm những thứ mới mẻ khác được thêm vào.**