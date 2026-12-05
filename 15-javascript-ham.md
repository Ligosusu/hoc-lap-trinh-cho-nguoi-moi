# Bài 15 — JavaScript: hàm

## Mục tiêu
- Khai báo hàm, nhận tham số và `return` kết quả.
- Hiểu biến cục bộ trong hàm.
- Dùng hàm để tách một tác vụ thành phần dễ kiểm tra.

## Giải thích
Hàm là khối lệnh có tên, có thể gọi nhiều lần. Giá trị truyền vào là đối số, tên nhận bên trong là tham số. `return` trả kết quả cho chỗ gọi; nếu không có `return`, hàm trả `undefined`. Hàm mũi tên là dạng viết khác, nhưng hàm thường có tên phù hợp cho bài đầu tiên.

## Ví dụ chạy được
```javascript
function tinhTienSauThue(gia, thueSuat) {
  return gia * (1 + thueSuat);
}
const thanhTien = tinhTienSauThue(100000, 0.08);
console.log(`Thành tiền: ${thanhTien}`);
```

## Bài tập
Viết hàm `laSoChan(so)` trả `true` nếu số chẵn, ngược lại trả `false`. Gọi với 8 và 5.

### Lời giải tham khảo
```javascript
function laSoChan(so) {
  return so % 2 === 0;
}
console.log(laSoChan(8)); // true
console.log(laSoChan(5)); // false
```
Phép chia lấy dư `%` bằng 0 khi số chia hết cho 2.

## Lỗi thường gặp / tự kiểm tra
- Gọi hàm không có `()` chỉ tham chiếu tới hàm, chưa thực thi nó.
- Kiểm tra `return` có nằm trong thân hàm và có được gọi ở nhánh cần thiết không.
- Thử số 0, số âm và số lẻ để kiểm tra nhiều trường hợp.
