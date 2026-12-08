# Phân tích lỗi: số tháng tiết kiệm "Heo đất"

## 1. Chạy tay ví dụ 5 tháng

|  Tầng	|balance	 |Gọi tiếp   |	Giá trị trả về|
| 1     |	1.000.000|	1.800.000|	5|
| 2     |	1.800.000|	2.600.000|	4|
| 3     |	2.600.000|	3.400.000|	3|
| 4     |	3.400.000|	4.200.000|	2|
| 5     |	4.200.000|	5.000.000	|1|
| 6     |	5.000.000|	Không	|None|

Tầng trả về None và lý do; vì sao lỗi là TypeError:
Tầng 6 có balance == goal nên trả về 0,mã hiện tại thiếu return trước lời gọi đệ quy nên các tầng phía trên không nhận được kết quả và đều trả về None.
Vì sao lỗi là TypeError?
Do chương trình thực hiện phép cộng None + 1, không thể cộng giá trị None với số nguyên.
## 2. Điều kiện balance == goal và cơ sở đúng
Điều kiện balance == goal chưa đủ vì số dư có thể vượt mục tiêu.
## 3. Góp 0đ: kiểm tra cần thêm
Khi góp 0đ, số dư không thay đổi nên lời gọi đệ quy không tiến về trường hợp cơ sở.Nếu góp số âm thì số dư còn giảm xuống.
Cần kiểm tra monthly <= 0 ở đầu hàm và trả về None.
## 4. Số tầng với mục tiêu 100 triệu; vì sao vẫn RecursionError
Số tháng cần thiết:100.000.000 / 50.000 = 2.000 tháng.
Hàm đệ quy cần khoảng 2.001 tầng gọi.
Python mặc định chỉ cho phép khoảng 1.000 tầng đệ quy nên chương trình vẫn gây RecursionError.
## 5. Cách vòng lặp; so sánh bộ nhớ phụ

| Cách | Bộ nhớ phụ |
|---|---|
| Đệ quy |O(n) |
| Vòng lặp |O(1) |

## 6. Vì sao không dùng sys.setrecursionlimit(100000)
- Tăng giới hạn không giải quyết được vấn đề sử dụng nhiều bộ nhớ.
- Có thể gây tràn ngăn xếp và làm chương trình bị lỗi nghiêm trọng.
- Với bài toán cần hàng chục nghìn tháng, vòng lặp phù hợp hơn và sử dụng ít bộ nhớ hơn.