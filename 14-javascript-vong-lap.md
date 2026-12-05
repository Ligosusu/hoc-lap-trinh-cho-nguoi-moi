# Bài 14 — JavaScript: vòng lặp

## Mục tiêu
- Dùng `for` cho số lượt biết trước.
- Dùng `while` khi lặp phụ thuộc điều kiện.
- Cập nhật biến đếm để tránh lặp vô hạn.

## Giải thích
Vòng `for` gồm khởi tạo, điều kiện tiếp tục và bước cập nhật. Vòng `while` kiểm tra điều kiện trước mỗi lượt. `break` kết thúc vòng, `continue` bỏ phần còn lại của lượt hiện tại. Dùng vòng lặp để cộng dồn hoặc duyệt dãy dữ liệu.

## Ví dụ chạy được
```javascript
let tong = 0;
for (let so = 1; so <= 5; so += 1) {
  tong += so;
}
console.log(`Tổng: ${tong}`);

let dem = 3;
while (dem > 0) {
  console.log(dem);
  dem -= 1;
}
```

## Bài tập
Tính tổng các số chẵn từ 2 đến 20. In tổng và số lượng số hạng.

### Lời giải tham khảo
```javascript
let tong = 0;
let soLuong = 0;
for (let so = 2; so <= 20; so += 2) {
  tong += so;
  soLuong += 1;
}
console.log(`Tổng ${tong}; số lượng ${soLuong}`); // 110; 10
```

## Lỗi thường gặp / tự kiểm tra
- Điều kiện `so <= 20` bao gồm 20; `so < 20` thì không.
- Thiếu `so += 2` khiến vòng lặp không đổi và có thể chạy mãi.
- Tự đổi cận cuối thành 2, 3 để thử nhanh và tính tay đối chiếu.
