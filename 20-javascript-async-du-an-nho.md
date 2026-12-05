# Bài 20 — JavaScript: async cơ bản và dự án nhỏ

## Mục tiêu
- Hiểu Promise biểu diễn kết quả sẽ có sau này.
- Dùng `async`/`await` để đọc mã bất đồng bộ gần giống tuần tự.
- Kết hợp vòng lặp, mảng, hàm và kiểm soát lỗi trong chương trình nhỏ.

## Giải thích
Một việc bất đồng bộ có thể hoàn tất sau, chẳng hạn bộ hẹn giờ hoặc yêu cầu mạng. Hàm `async` luôn trả về Promise. `await` chờ Promise bên trong hàm `async` mà không chặn toàn bộ môi trường JavaScript. `try/catch` xử lý trường hợp Promise bị từ chối. Ví dụ sau dùng bộ hẹn giờ, không cần mạng.

## Ví dụ chạy được
Chạy bằng Node.js hiện đại: `node bai20.js`.
```javascript
function choMotChut(ms) {
  return new Promise((resolve) => setTimeout(resolve, ms));
}

async function demNguoc() {
  try {
    for (let so = 3; so > 0; so -= 1) {
      console.log(so);
      await choMotChut(300);
    }
    console.log("Bắt đầu!");
  } catch (loi) {
    console.error("Có lỗi:", loi.message);
  }
}

demNguoc();
```

## Bài tập
Viết hàm `layThongBao()` chờ 200 mili giây rồi trả về chuỗi `"Đã lưu"`. Gọi hàm bằng `await` trong một hàm `async` và in thông báo.

### Lời giải tham khảo
```javascript
function choMotChut(ms) {
  return new Promise((resolve) => setTimeout(resolve, ms));
}
async function layThongBao() {
  await choMotChut(200);
  return "Đã lưu";
}
async function chay() {
  const ketQua = await layThongBao();
  console.log(ketQua);
}
chay();
```
Vì `layThongBao` là `async`, nó trả Promise; `await` lấy giá trị mà Promise hoàn thành.

## Lỗi thường gặp / tự kiểm tra
- Chỉ dùng `await` bên trong hàm `async` trong cách viết tương thích rộng.
- Quên `await` khiến bạn nhận Promise thay vì giá trị cuối.
- Async không làm công việc biến mất; nó giúp chờ mà không khóa luồng giao diện.
- Tự tăng thời gian lên 1000 ms và quan sát khoảng nghỉ giữa các lần in.

## Dự án nhỏ để tự mở rộng
Tạo danh sách nhắc việc chạy trong terminal: nhập hoặc khai báo vài việc, lưu bằng JSON (Node có module `node:fs/promises`), rồi viết hàm async đọc tệp và in các việc. Hãy chia nhỏ thành: định dạng dữ liệu, lưu, đọc, hiển thị; kiểm tra trường hợp tệp chưa tồn tại và ghi thông báo dễ hiểu. Đây là bài luyện thêm, không phải bước bắt buộc phải hoàn tất ngay.
