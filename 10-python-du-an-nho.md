# Bài 10 — Python: dự án nhỏ, sổ chi tiêu

## Mục tiêu
- Kết hợp biến, nhập liệu, list, vòng lặp, hàm và xử lý lỗi.
- Viết một chương trình hoàn chỉnh vừa sức, có nhiều lần nhập.
- Hiểu một dự án có thể chia thành các việc nhỏ.

## Giải thích
Ta ghi từng khoản chi dưới dạng dict gồm tên và số tiền. Vòng lặp cho phép thêm nhiều khoản. Hàm kiểm tra và đổi số tiền sang số thực. Cuối chương trình, tính tổng bằng cách cộng trường `so_tien`. Bản này giữ dữ liệu trong bộ nhớ; đóng chương trình là mất, hãy tự mở rộng bằng bài 09 để lưu JSON.

## Ví dụ chạy được
```python
def doc_so_tien(chuoi):
    try:
        so_tien = float(chuoi)
        if so_tien < 0:
            return None
        return so_tien
    except ValueError:
        return None

chi_tieu = []
while True:
    ten = input("Tên khoản chi (Enter để kết thúc): ").strip()
    if not ten:
        break
    so_tien = doc_so_tien(input("Số tiền: "))
    if so_tien is None:
        print("Số tiền không hợp lệ, bỏ qua khoản này.")
        continue
    chi_tieu.append({"ten": ten, "so_tien": so_tien})

tong = sum(khoan["so_tien"] for khoan in chi_tieu)
print("Các khoản:")
for khoan in chi_tieu:
    print(f"- {khoan['ten']}: {khoan['so_tien']:.0f}")
print(f"Tổng chi: {tong:.0f}")
```

## Bài tập
Mở rộng chương trình: nếu danh sách trống, in “Chưa có khoản chi”; nếu có dữ liệu, in khoản chi lớn nhất.

### Lời giải tham khảo
Sau đoạn tạo `chi_tieu`, dùng:
```python
if not chi_tieu:
    print("Chưa có khoản chi.")
else:
    lon_nhat = max(chi_tieu, key=lambda khoan: khoan["so_tien"])
    print(f"Khoản lớn nhất: {lon_nhat['ten']} ({lon_nhat['so_tien']:.0f})")
```
`max(..., key=...)` so sánh các khoản dựa trên số tiền, thay vì so sánh toàn bộ dict.

## Lỗi thường gặp / tự kiểm tra
- Thử kết thúc ngay bằng Enter, nhập số âm và nhập chữ để kiểm tra các nhánh.
- Đảm bảo dùng `break` để kết thúc và `continue` chỉ để bỏ qua khoản lỗi.
- Tổng bằng 0 khi không có khoản nào; quyết định xem thông báo đó có đủ rõ với người dùng không.
- Tự nâng cấp: lưu danh sách vào JSON sau khi nhập, rồi nạp lại khi chương trình khởi động.
