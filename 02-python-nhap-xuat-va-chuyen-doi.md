# Bài 02 — Python: nhập, xuất và chuyển đổi kiểu

## Mục tiêu
- Dùng `input()` để nhận dữ liệu và `print()` để hiển thị.
- Hiểu `input()` luôn trả về chuỗi.
- Chuyển chuỗi số thành `int` hoặc `float` khi cần tính toán.

## Giải thích
Khi chạy chương trình, `input()` tạm dừng để chờ người dùng gõ và nhấn Enter. Dù gõ `8`, kết quả nhận được vẫn là văn bản `"8"`. Dùng `int(...)` với số nguyên, `float(...)` với số thập phân. Nếu đầu vào không phải số hợp lệ, phép chuyển đổi sẽ gây lỗi; xử lý lỗi sẽ học ở bài 08.

## Ví dụ chạy được
```python
ten = input("Bạn tên gì? ")
tuoi_text = input("Bạn bao nhiêu tuổi? ")
tuoi = int(tuoi_text)
print(f"Chào {ten}! Sang năm bạn sẽ {tuoi + 1} tuổi.")
```
Chạy bằng `python bai02.py`, nhập thử `An` rồi `12`.

## Bài tập
Hỏi người dùng chiều dài và chiều rộng hình chữ nhật (số nguyên), sau đó in chu vi và diện tích.

### Lời giải tham khảo
```python
dai = int(input("Chiều dài: "))
rong = int(input("Chiều rộng: "))
chu_vi = 2 * (dai + rong)
dien_tich = dai * rong
print(f"Chu vi: {chu_vi}; diện tích: {dien_tich}")
```
Ta đổi kiểu ngay sau khi nhập, vì vậy dấu `+` và `*` thực hiện phép tính số học.

## Lỗi thường gặp / tự kiểm tra
- Nếu cộng trực tiếp hai giá trị `input()`, `"2" + "3"` thành `"23"`, không phải `5`.
- `int("3.5")` không hợp lệ; dùng `float("3.5")` nếu cần phần lẻ.
- Đầu vào `abc` làm `int()` báo lỗi. Thử nhập chữ để quan sát, chưa cần sửa ở bài này.
- Tự kiểm tra: với đầu vào chiều dài 4, rộng 3, kết quả phải là chu vi 14, diện tích 12.
