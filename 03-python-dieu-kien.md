# Bài 03 — Python: điều kiện

## Mục tiêu
- Viết nhánh `if`, `elif`, `else`.
- Dùng toán tử so sánh và kết hợp điều kiện bằng `and`, `or`, `not`.

## Giải thích
Điều kiện là biểu thức có kết quả đúng (`True`) hoặc sai (`False`). Python chỉ chạy khối lệnh thụt vào bên dưới nhánh phù hợp. `elif` kiểm tra trường hợp tiếp theo; `else` là phương án còn lại. `==` so sánh hai giá trị, còn `=` dùng để gán.

## Ví dụ chạy được
```python
diem = 76
if diem >= 90:
    xep_loai = "Xuất sắc"
elif diem >= 70:
    xep_loai = "Đạt tốt"
else:
    xep_loai = "Cần luyện thêm"
print(xep_loai)
```

## Bài tập
Đặt `nhiet_do` thành một số. In “lạnh” nếu dưới 18, “dễ chịu” nếu từ 18 đến 27 (kể cả hai đầu), còn lại in “nóng”.

### Lời giải tham khảo
```python
nhiet_do = 24
if nhiet_do < 18:
    print("lạnh")
elif nhiet_do <= 27:
    print("dễ chịu")
else:
    print("nóng")
```
Khi đã biết nhiệt độ không dưới 18 ở nhánh `elif`, chỉ cần kiểm tra đầu trên `<= 27`.

## Lỗi thường gặp / tự kiểm tra
- Viết `if diem = 10:` là lỗi cú pháp; điều kiện so sánh cần `==`.
- Python dùng dấu `:` và thụt lề nhất quán (thường 4 dấu cách).
- Kiểm thử lần lượt 17, 18, 27, 28 để chắc các mốc biên đúng.
