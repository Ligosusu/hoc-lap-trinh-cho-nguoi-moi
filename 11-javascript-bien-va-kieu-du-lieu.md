# Bài 11 — JavaScript: biến và kiểu dữ liệu

## Mục tiêu
- Khai báo biến bằng `const` và `let`.
- Nhận biết chuỗi, số, Boolean, `null` và `undefined`.
- Dùng `typeof` để kiểm tra một số kiểu cơ bản.

## Giải thích
Dùng `const` nếu không định gán lại biến; dùng `let` khi giá trị cần thay đổi. Tránh `var` trong mã mới vì phạm vi hoạt động dễ gây bất ngờ. JavaScript có một kiểu `number` cho số nguyên và số thập phân. `typeof null` là một kết quả lịch sử gây ngạc nhiên (`"object"`); đây là ngoại lệ của ngôn ngữ.

## Ví dụ chạy được
Lưu thành `bai11.js`, chạy `node bai11.js`:
```javascript
const ten = "Mai";
let soBuoi = 2;
const dangHoc = true;
let ghiChu = null;

console.log(ten, typeof ten);
console.log(soBuoi, typeof soBuoi);
console.log(dangHoc, typeof dangHoc);
console.log(ghiChu, typeof ghiChu);
soBuoi += 1;
console.log(`${ten} đã học ${soBuoi} buổi.`);
```

## Bài tập
Tạo hằng `monHoc`, biến `soNgay` có thể thay đổi và biến Boolean `daNopBai`. In một câu cho biết số ngày còn lại sau khi giảm `soNgay` đi một.

### Lời giải tham khảo
```javascript
const monHoc = "JavaScript";
let soNgay = 5;
const daNopBai = false;
soNgay -= 1;
console.log(`${monHoc}: còn ${soNgay} ngày; đã nộp: ${daNopBai}`);
```

## Lỗi thường gặp / tự kiểm tra
- Gán lại cho `const` gây lỗi; chuyển sang `let` nếu cần cập nhật.
- `"5"` là chuỗi còn `5` là số; so sánh `typeof` hai giá trị.
- Dùng `===` cho so sánh giá trị lẫn kiểu ở các bài sau, tránh dựa vào ép kiểu ngầm.
