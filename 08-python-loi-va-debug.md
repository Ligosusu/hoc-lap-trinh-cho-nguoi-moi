# Bài 08 — Python: lỗi và gỡ lỗi

## Mục tiêu
- Phân biệt lỗi cú pháp, lỗi khi chạy và lỗi logic.
- Đọc thông báo lỗi, dùng `try/except` cho đầu vào dự kiến có thể sai.
- Debug từng bước bằng cách in trạng thái trung gian.

## Giải thích
Lỗi cú pháp khiến Python không hiểu chương trình. Lỗi khi chạy xuất hiện trong lúc thực thi, chẳng hạn chia cho 0. Lỗi logic là chương trình chạy nhưng cho kết quả sai. Traceback thường chỉ ra dòng và loại lỗi. Chỉ bắt loại lỗi bạn dự kiến xử lý; không nên dùng `except:` rộng để che mọi vấn đề.

## Ví dụ chạy được
```python
def chia(a, b):
    return a / b

try:
    tu = float(input("Tử số: "))
    mau = float(input("Mẫu số: "))
    ket_qua = chia(tu, mau)
except ValueError:
    print("Hãy nhập số hợp lệ.")
except ZeroDivisionError:
    print("Mẫu số không được bằng 0.")
else:
    print(f"Kết quả: {ket_qua}")
```

## Bài tập
Hàm `lay_so_nguyen()` nhận một chuỗi và trả về số nguyên. Nếu chuỗi không chuyển được thành số, hãy trả về `None` và in thông báo thân thiện.

### Lời giải tham khảo
```python
def lay_so_nguyen(chuoi):
    try:
        return int(chuoi)
    except ValueError:
        print("Giá trị này không phải số nguyên.")
        return None

print(lay_so_nguyen("42"))
print(lay_so_nguyen("bốn"))
```
Chỉ bắt `ValueError`, đúng loại lỗi mà `int()` có thể ném với văn bản không phải số.

## Lỗi thường gặp / tự kiểm tra
- Đọc dòng cuối traceback để nhận loại lỗi, sau đó kiểm tra dòng được nêu.
- `except` không sửa nguyên nhân nếu đặt quá rộng; lỗi khác vẫn nên hiện ra.
- Lỗi logic cần so sánh kết quả mong muốn với các giá trị trung gian.
- Tự tạo ba ca kiểm thử: đầu vào hợp lệ, chữ, và số 0 (nếu phép chia).
