# Bài 16 — JavaScript: chuỗi và mảng

## Mục tiêu
- Lấy độ dài, cắt và biến đổi chuỗi.
- Tạo mảng, thêm phần tử và duyệt mảng.
- Dùng `map` hoặc `filter` ở mức nhập môn.

## Giải thích
Chuỗi không thay đổi tại chỗ; `trim()` hay `toLowerCase()` trả chuỗi mới. Mảng giữ thứ tự và có thể thêm phần tử bằng `push()`. Index bắt đầu từ 0. `map` biến mỗi phần tử thành giá trị tương ứng; `filter` giữ lại phần tử thỏa điều kiện.

## Ví dụ chạy được
```javascript
const cau = "  Hoc JavaScript moi ngay  ";
const sach = cau.trim();
console.log(sach.toLowerCase());
console.log(sach.slice(0, 3));

const diem = [7, 9, 6, 10];
diem.push(8);
const diemDat = diem.filter((muc) => muc >= 8);
const diemGapDoi = diem.map((muc) => muc * 2);
console.log(diem, diemDat, diemGapDoi);
```

## Bài tập
Cho danh sách tên có khoảng trắng thừa ` ["  an", "BÌNH ", " chi  "]`. Bỏ khoảng trắng hai đầu và đổi thành chữ thường.

### Lời giải tham khảo
```javascript
const ten = ["  an", "BÌNH ", " chi  "];
const tenSach = ten.map((muc) => muc.trim().toLowerCase());
console.log(tenSach); // ["an", "bình", "chi"]
```
`map` không sửa mảng ban đầu; nó trả về một mảng mới.

## Lỗi thường gặp / tự kiểm tra
- `slice(0, 3)` lấy từ vị trí 0 đến trước vị trí 3.
- `filter` trả về các phần tử gốc đạt điều kiện, không biến đổi chúng.
- Cẩn thận chữ hoa có dấu khi đổi kiểu chữ; hãy thử trên môi trường của bạn.
- Tự kiểm tra: thêm số bằng `push`, xem `length` đổi ra sao.
