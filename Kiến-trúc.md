# Kiến trúc chung
![Kiến trúc chung](https://github.com/MrSometimeswinmid/DoAn/blob/main/Images/kientruchatan.png)
Kiến trúc chung bao gồm ba phần chính đó là Bộ cào, Semester, và phần giao diện.
- Bộ cào đảm nhiệm công việc lấy dữ liệu từ trên web về, làm sạch theo định dạng, lưu trữ thành file excel.
- Semester là thành phần giao tiếp giữa kho lưu trữ data để đổ lên Giao diện. Từ Semeter có thể gọi Bộ cào. Mọi xử lý logic của phần giao diện đều phải đi qua Semester trước khi đến với Local Storage.
- Phần giao diện chịu trách nhiệm hiển thị cho người dùng, mọi xử lý về giao diện đều được đặt ở đây.
- Ngoài ra ứng dụng sẽ có các thành phần nhỏ khác sẽ được nhắc đến sau.
# Kiến trúc bộ cào
Nói chung bộ cào sẽ xuất ra một file Excel có các cột như ID lớp, tên lớp,...Nhưng quan trọng nhất vẫn là chuỗi Schedule, chuỗi này quan trọng trong việc sắp xếp các môn trong một Tuần học. Hàm clean chuỗi này được mình viết chi tiết trong cleanSubTime.py

File excel lấy được sẽ trông như sau:

| **ID**               | **Tên lớp**       | **Schedule**  | **Nơi học** | **Giáo viên** | **Số tín chỉ** |
| ---------------- |:-------------:|:---------:|:-------:|:-------:|:----------:|
| ENG117202001009  | ENG 117 A     | [{"T2":["07:00-09:00"]},{"T5":["07:00-09:00"]}]   | Hoà Khánh Nam | NGUYỄN DŨNG | 1 |
| ENG117202001011  | ENG 117 AC    | [{"T2":["07:00-09:00"]},{"T5":["07:00-09:00"]}]   | Hoà Khánh Nam | VIẾT NIN    | 1 |
| ENG117202001012  | ENG 117 B     | [{"T2":["07:00-09:00"]},{"T5":["07:00-09:00"]}]   | Hoà Khánh Nam | VĂN HIỀN    | 1 |

# Các class cốt lõi
## Schedule
Class này giúp bạn thao tác dễ dàng hơn với chuỗi Schedule có trong file excel. Nó bao gồm các phương thức tính toán thông kế đơn giản.

## Subject
Đây là class quan trọng đại diện cho một Môn học. Đóng vai trò quan trọng trong việc sắp xếp các môn lên lịch.

## Conflit
Class này như tên của nó, nó đại diện cho một xung đột giữa hai Schedule khi được thêm vào Semeter. Xung đột này được phát hiện thông qua timedelta.

## Semeter
Class chính trong việc xử lý logic. Trung gian tương tác với GUI và Subjects.