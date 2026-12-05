# Bài 17 — JavaScript: object, Map và Set

## Mục tiêu
- Lưu thông tin có tên trường trong object.
- Duyệt thuộc tính cơ bản và cập nhật giá trị.
- Biết dùng `Set` để loại phần tử trùng và `Map` cho ánh xạ khóa–giá trị.

## Giải thích
Object phù hợp cho một thực thể có các thuộc tính, như sản phẩm có tên và giá. Truy cập bằng `doiTuong.ten` hoặc `doiTuong["ten"]`. `Set` giữ các giá trị duy nhất. `Map` ánh xạ khóa sang giá trị và có các phương thức `set`, `get`, `has`. Chọn cấu trúc theo loại câu hỏi bạn cần trả lời.

## Ví dụ chạy được
```javascript
const sanPham = { ten: "Sổ", gia: 25000, conHang: true };
sanPham.gia += 5000;
console.log(`${sanPham.ten}: ${sanPham.gia}`);

const nhan = new Set(["mới", "bán chạy", "mới"]);
const diem = new Map([["Lan", 8], ["Nam", 9]]);
diem.set("Lan", 10);
console.log(nhan, diem.get("Lan"), diem.has("Nam"));
```

## Bài tập
Tạo object sách gồm `tuaDe` và `soTrang`. Tạo `Set` từ danh sách thể loại có một mục bị lặp, in số thể loại duy nhất.

### Lời giải tham khảo
```javascript
const sach = { tuaDe: "Ngày đầu viết mã", soTrang: 120 };
const theLoai = new Set(["học tập", "truyện", "học tập"]);
console.log(`${sach.tuaDe} có ${sach.soTrang} trang.`);
console.log(`Có ${theLoai.size} thể loại duy nhất.`);
```
Set tự loại phần tử trùng, còn `size` cho biết số phần tử khác nhau.

## Lỗi thường gặp / tự kiểm tra
- Truy cập sai tên thuộc tính thường cho `undefined`; kiểm tra chính tả.
- Không nhầm `Set.size` với `array.length`.
- `Map` dùng `.get(key)`, không dùng cú pháp `map.key`.
- Tự thử tra khóa không tồn tại và xem kết quả.
