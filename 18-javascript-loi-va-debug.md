# Bài 18 — JavaScript: lỗi và gỡ lỗi

## Mục tiêu
- Nhận ra lỗi cú pháp, lỗi khi chạy và lỗi logic.
- Bắt lỗi dự kiến với `try/catch`.
- Dùng thông báo và kiểm tra giá trị trung gian trong Node.js.

## Giải thích
Lỗi cú pháp ngăn chương trình khởi chạy; lỗi khi chạy phát sinh trong lúc chạy, ví dụ chuyển JSON sai; lỗi logic tạo ra kết quả không như ý. Khối `try` chứa thao tác có thể lỗi; `catch` nhận đối tượng lỗi. Trong lúc debug, thu hẹp vấn đề: kiểm tra đầu vào, phép tính trung gian và kết quả mong đợi.

## Ví dụ chạy được
```javascript
function docCauHinh(text) {
  try {
    const duLieu = JSON.parse(text);
    console.log("Đã đọc cấu hình:", duLieu);
    return duLieu;
  } catch (loi) {
    console.log("JSON không hợp lệ:", loi.message);
    return null;
  }
}

docCauHinh('{"mau":"xanh"}');
docCauHinh('{mau:xanh}');
```

## Bài tập
Viết hàm chia hai số. Nếu mẫu số bằng 0, chủ động ném lỗi bằng `throw`; bắt lỗi ở chỗ gọi và in thông báo.

### Lời giải tham khảo
```javascript
function chia(a, b) {
  if (b === 0) throw new Error("Mẫu số không được bằng 0");
  return a / b;
}
try {
  console.log(chia(10, 0));
} catch (loi) {
  console.log(`Không thể tính: ${loi.message}`);
}
```
`throw` làm dừng phần còn lại trong `try` và chuyển quyền xử lý cho `catch` gần nhất.

## Lỗi thường gặp / tự kiểm tra
- `JSON.parse` yêu cầu JSON chuẩn: khóa và chuỗi dùng dấu nháy kép.
- Tránh bắt lỗi rồi bỏ qua hoàn toàn; ghi thông báo đủ hữu ích.
- Nếu không vào `catch`, kiểm tra xem lỗi có thật sự được ném trong phạm vi `try` không.
- Tự tạo dữ liệu hợp lệ và sai để xác nhận cả hai đường chạy.
