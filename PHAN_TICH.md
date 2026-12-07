# Phân tích lỗi: bỏ món khỏi giỏ hàng

## 1. Chạy tay pop(0) trên ["A", "B", "C"]

Các bước còn thiếu:
-Ban đầu: _data = ["A", "B", "C"], _size = 3.
-Dịch trái: _data[0] = "B", _data[1] = "C"; sau vòng dịch _data = ["B", "C", "C"], _size = 3.
-Thiếu giảm _size đi 1 và đặt _data[_size] = None. Kết quả đúng phải là _data = ["B", "C", None], _size = 2.
## 2. Vì sao "Chè" vẫn trong giỏ
pop() mặc định lấy chỉ số cuối nên vòng dịch không chạy. Hàm trả về giá trị "Chè" nhưng mã cũ không giảm _size, do đó "Chè" vẫn nằm trong phạm vi giỏ. Cần giảm _size và đặt ô cuối thành None kể cả khi không có phần tử nào phải dịch

## 3. Chạy tay remove("Trà đá") (mã hiện tại)

| j | _size | _data sau vòng |
|---|---|---|
|0 |5 |	["Bánh mì", "Trà đá", "Trà đá", "Chè", "Chè"] |
|1 |5 |	["Bánh mì", "Trà đá", "Trà đá", "Chè", "Chè"] |
|2 |5 |	["Bánh mì", "Trà đá", "Chè", "Chè", "Chè"] |
|3 |5 |	["Bánh mì", "Trà đá", "Chè", "Chè", "Chè"] | 
|4 |5 |	["Bánh mì", "Trà đá", "Chè", "Chè", "Chè"] |
## 4. Hai món trùng liền nhau
Sau khi sửa pop, nếu remove không return sau lần khớp đầu, phần tử thứ hai sẽ dồn lên đúng chỉ số vừa xóa. Nhưng vòng lặp tăng j nên bỏ qua phần tử đó. Nếu còn phần tử trùng ở vị trí sau, hàm có thể xóa nhầm lần xuất hiện tiếp theo. Vì vậy phải dừng ngay bằng return sau pop(j)
## 5. checks, moves; Big-O

| Món ở | checks | moves |
|---|---|---|
| đầu |1 |n-1 |
| cuối |n |0 |
| không có |n |0 |

## 6. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Sau khi sửa |
|---|---|---|
|Basket(["A"]), gọi pop() |	Trả về "A"; giỏ [], size 0, ô dữ liệu là None |Đạt |
|Basket([]), gọi pop() |Báo IndexError("Chỉ số ngoài phạm vi phần tử") |Đạt |
|Basket(["Trà", "Trà"]), gọi remove("Trà") |Giỏ còn ["Trà"]; checks == 1 |Đạt |
|Basket(["Phở"]), gọi remove("Cơm") |Báo ValueError("không tìm thấy món"); giỏ không đổi |Đạt |