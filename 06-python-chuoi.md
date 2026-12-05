# Bài 06 — Python: làm việc với chuỗi

## Mục tiêu
- Nối chuỗi, lấy độ dài và truy cập ký tự.
- Dùng `strip`, `lower`, `upper`, `replace`, `split`.
- Tạo chuỗi định dạng dễ đọc.

## Giải thích
Chuỗi là dãy ký tự. Vị trí (index) bắt đầu từ 0; index âm đếm từ cuối. Chuỗi không thay đổi tại chỗ: các phương thức như `lower()` tạo ra chuỗi mới, nên cần lưu hoặc dùng kết quả. Dùng `in` để kiểm tra chuỗi con xuất hiện hay không.

## Ví dụ chạy được
```python
cau = "  Hoc Python moi ngay  "
sach = cau.strip()
print(sach.lower())
print(sach.upper())
print(sach.replace("Python", "lập trình"))
print(sach.split())
print(f"Có {len(sach)} ký tự; ký tự đầu là {sach[0]!r}")
```

## Bài tập
Nhận một câu có thể có khoảng trắng hai đầu, bỏ khoảng trắng đó, in câu viết thường và số từ.

### Lời giải tham khảo
```python
cau_nhap = "   Hom nay toi hoc code   "
cau_sach = cau_nhap.strip()
cac_tu = cau_sach.split()
print(cau_sach.lower())
print(f"Số từ: {len(cac_tu)}")
```
`split()` không có đối số sẽ tách theo một hay nhiều khoảng trắng và bỏ các khoảng trắng thừa.

## Lỗi thường gặp / tự kiểm tra
- `cau.lower()` không sửa `cau`; hãy gán kết quả nếu cần giữ phiên bản chữ thường.
- Truy cập `cau[len(cau)]` vượt giới hạn; vị trí cuối là `len(cau) - 1`.
- Dấu nháy trong chuỗi cần được đặt hoặc escape hợp lý.
- Tự thử với chuỗi rỗng và chuỗi chỉ chứa dấu cách.
