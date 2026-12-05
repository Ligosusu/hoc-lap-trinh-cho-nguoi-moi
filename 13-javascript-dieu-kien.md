# Bài 13 — JavaScript: điều kiện

## Mục tiêu
- Dùng `if`, `else if`, `else`.
- So sánh bằng `===`, `!==`, `<`, `>=`.
- Ghép điều kiện với `&&` (và), `||` (hoặc), `!` (phủ định).

## Giải thích
Một nhánh chạy khi điều kiện có giá trị đúng. Trong JavaScript có các giá trị truthy/falsy, nhưng người mới nên tạo điều kiện Boolean rõ ràng, chẳng hạn `diem >= 70`. `===` không tự ép kiểu như `==`, giúp tránh một số kết quả bất ngờ.

## Ví dụ chạy được
```javascript
const diem = 76;
let xepLoai;
if (diem >= 90) {
  xepLoai = "Xuất sắc";
} else if (diem >= 70) {
  xepLoai = "Đạt tốt";
} else {
  xepLoai = "Cần luyện thêm";
}
console.log(xepLoai);
```

## Bài tập
Với một biến `gio`, in “Chào buổi sáng” nếu giờ từ 5 đến dưới 12, “Chào buổi chiều” nếu từ 12 đến dưới 18, còn lại in “Chào buổi tối”.

### Lời giải tham khảo
```javascript
const gio = 14;
if (gio >= 5 && gio < 12) {
  console.log("Chào buổi sáng");
} else if (gio >= 12 && gio < 18) {
  console.log("Chào buổi chiều");
} else {
  console.log("Chào buổi tối");
}
```
`&&` yêu cầu cả điều kiện đầu và cuối khoảng đều đúng.

## Lỗi thường gặp / tự kiểm tra
- `=` gán giá trị; dùng `===` để so sánh.
- Kiểm tra 4, 5, 11, 12, 17, 18 để xác nhận ranh giới.
- Nếu điểm có thể ngoài khoảng 0–100, thêm nhánh kiểm tra dữ liệu trước khi xếp loại.
