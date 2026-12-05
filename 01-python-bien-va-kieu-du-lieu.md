# Bài 01 — Python: biến và kiểu dữ liệu

**Thời lượng gợi ý:** 30–45 phút. Không cần chạy đua; hãy thử thay giá trị và quan sát kết quả.

## Mục tiêu
- Hiểu biến là tên gắn với một giá trị.
- Nhận biết số nguyên (`int`), số thập phân (`float`), chuỗi (`str`) và đúng/sai (`bool`).
- In kiểu dữ liệu bằng `type()`.

## Giải thích
Python tự nhận kiểu dựa trên giá trị bạn gán. Dấu `=` có nghĩa là gán giá trị, không phải phép so sánh. Tên biến nên gợi nghĩa, bắt đầu bằng chữ hoặc `_`, không có khoảng trắng. Chuỗi đặt trong nháy đơn hoặc nháy kép. Một tên biến có thể được gán lại giá trị mới.

## Ví dụ chạy được
Lưu thành `bai01.py`, chạy `python bai01.py` (một số máy dùng `python3 bai01.py`):

```python
ho_ten = "Lan"
tuoi = 19
chieu_cao = 1.62
dang_hoc = True

print(ho_ten, type(ho_ten))
print(tuoi, type(tuoi))
print(chieu_cao, type(chieu_cao))
print(dang_hoc, type(dang_hoc))

nam_sau = tuoi + 1
print(f"{ho_ten} năm sau sẽ {nam_sau} tuổi.")
```

## Bài tập
Tạo ba biến `mon_hoc` (chuỗi), `so_buoi` (số nguyên), `da_hoan_thanh` (đúng/sai). In một câu mô tả cả ba.

### Lời giải tham khảo
```python
mon_hoc = "Python"
so_buoi = 3
da_hoan_thanh = False
print(f"Môn {mon_hoc} có {so_buoi} buổi; đã hoàn thành: {da_hoan_thanh}.")
```
`f"...{ten_bien}..."` chèn giá trị vào chuỗi; nó không đổi kiểu của biến gốc.

## Lỗi thường gặp / tự kiểm tra
- Gõ `tuoi = "19"` thì đó là chuỗi, không phải số; thử `print(type(tuoi))`.
- `Ten` và `ten` là hai tên khác nhau vì Python phân biệt chữ hoa/thường.
- Tên như `2mon` không hợp lệ; đổi thành `mon2`.
- Tự kiểm tra: dự đoán kiểu của `3`, `3.0`, `"3"`, `False` rồi chạy `type()` để xác nhận.
