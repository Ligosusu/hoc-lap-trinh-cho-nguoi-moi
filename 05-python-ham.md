# Bài 05 — Python: hàm và giá trị trả về

## Mục tiêu
- Tạo hàm bằng `def`.
- Truyền tham số và trả kết quả bằng `return`.
- Phân biệt trả về với chỉ in ra màn hình.

## Giải thích
Hàm gom một việc có tên để gọi lại nhiều lần. Tham số là dữ liệu hàm nhận vào. `return` gửi kết quả về chỗ gọi hàm; `print()` chỉ hiển thị cho người đọc. Nên chọn tên diễn tả việc hàm làm và giữ mỗi hàm tập trung vào một nhiệm vụ.

## Ví dụ chạy được
```python
def tien_sau_thue(gia, thue_suat):
    return gia * (1 + thue_suat)

ket_qua = tien_sau_thue(100_000, 0.08)
print(f"Thành tiền: {ket_qua:.0f} đồng")
```

## Bài tập
Viết hàm `la_so_chan(so)` trả về `True` nếu số chẵn, `False` nếu lẻ. Gọi hàm với 8 và 5, in hai kết quả.

### Lời giải tham khảo
```python
def la_so_chan(so):
    return so % 2 == 0

print(la_so_chan(8))  # True
print(la_so_chan(5))  # False
```
Phép `%` lấy phần dư; số chia hết cho 2 có phần dư 0. Biểu thức so sánh tự tạo kết quả Boolean.

## Lỗi thường gặp / tự kiểm tra
- Tên tham số và đối số phải khớp vị trí (hoặc tên khi dùng đối số có tên).
- Nếu quên `return`, hàm trả `None` dù có thể đã in kết quả.
- Các lệnh thuộc hàm phải thụt lề.
- Tự kiểm tra: gọi với 0, -2 và 7; cân nhắc xem hàm có làm đúng với số âm không.
