# Bài 07 — Python: list, tuple, set và dict

## Mục tiêu
- Chọn cấu trúc dữ liệu phù hợp cho một nhóm giá trị.
- Thêm, sửa, duyệt phần tử list; dùng dict cho cặp khóa–giá trị.
- Nhận biết tuple cố định và set loại trùng.

## Giải thích
`list` giữ thứ tự và có thể sửa đổi. `tuple` cũng giữ thứ tự nhưng thường dùng cho nhóm giá trị cố định. `set` chứa phần tử không trùng và không dùng để dựa vào thứ tự. `dict` ánh xạ khóa sang giá trị, ví dụ tên mặt hàng sang số lượng. Dùng `in` để kiểm tra phần tử hoặc khóa.

## Ví dụ chạy được
```python
mon_an = ["súp", "cơm", "trái cây"]
mon_an.append("sữa chua")
mon_an[0] = "cháo"
print(mon_an)

kich_thuoc_man_hinh = (1920, 1080)
the_loai = {"sách", "nhạc", "sách"}
dem_hang = {"táo": 4, "cam": 2}
dem_hang["táo"] += 1
print(kich_thuoc_man_hinh, the_loai, dem_hang)
```

## Bài tập
Từ danh sách `diem = [7, 9, 8]`, thêm điểm 10, tính điểm trung bình. Tạo dict đếm số lần mỗi chữ cái xuất hiện trong `"aba"`.

### Lời giải tham khảo
```python
diem = [7, 9, 8]
diem.append(10)
print(sum(diem) / len(diem))

chuoi = "aba"
dem = {}
for ky_tu in chuoi:
    dem[ky_tu] = dem.get(ky_tu, 0) + 1
print(dem)  # {'a': 2, 'b': 1}
```
`get(ky_tu, 0)` lấy số đếm hiện có, hoặc dùng 0 nếu khóa chưa xuất hiện.

## Lỗi thường gặp / tự kiểm tra
- Index list bắt đầu ở 0; `diem[3]` hợp lệ sau khi đã có bốn điểm.
- Với dict, truy cập khóa chưa tồn tại bằng `dict[key]` gây `KeyError`; thử `get`.
- Set bỏ phần tử trùng; không kiểm tra thứ tự in của set.
- Tự kiểm tra: xóa một phần tử list bằng `pop()` và quan sát giá trị mà nó trả về.
