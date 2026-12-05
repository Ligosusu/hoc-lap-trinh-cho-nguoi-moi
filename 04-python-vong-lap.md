# Bài 04 — Python: vòng lặp `for` và `while`

## Mục tiêu
- Lặp qua một dãy bằng `for` và `range()`.
- Dùng `while` khi lặp đến khi một điều kiện thay đổi.
- Biết rằng vòng lặp cần có điểm dừng.

## Giải thích
`for` thường dùng khi biết số lượt hoặc có danh sách cần duyệt. `range(1, 6)` tạo các số từ 1 đến 5; cận cuối không được lấy. `while` chạy khi điều kiện còn đúng. Nếu không cập nhật biến điều kiện, chương trình có thể lặp mãi.

## Ví dụ chạy được
```python
tong = 0
for so in range(1, 6):
    tong += so
print(f"Tổng từ 1 đến 5 là {tong}")

dem = 3
while dem > 0:
    print(dem)
    dem -= 1
print("Bắt đầu!")
```

## Bài tập
Tính tổng các số chẵn từ 2 đến 20 bằng vòng lặp, rồi in kết quả.

### Lời giải tham khảo
```python
tong_chan = 0
for so in range(2, 21, 2):
    tong_chan += so
print(tong_chan)  # 110
```
Bước nhảy `2` khiến `range` lần lượt sinh 2, 4, ..., 20.

## Lỗi thường gặp / tự kiểm tra
- `range(1, 6)` không bao gồm 6. Nếu muốn tính đến 20, điểm dừng là 21.
- Quên giảm `dem` trong vòng `while` có thể tạo vòng lặp vô hạn.
- In `so` bên trong vòng lặp để nhìn rõ từng lượt.
- Tự thử `range(5)` và ghi ra các giá trị trước khi dự đoán tổng.
