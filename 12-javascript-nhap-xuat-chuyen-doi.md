# Bài 12 — JavaScript: nhập xuất và chuyển đổi

## Mục tiêu
- In thông tin bằng `console.log`.
- Nhận một dòng nhập trong Node.js bằng `readline`.
- Chuyển chuỗi nhập thành số và kiểm tra đầu vào.

## Giải thích
Trên trình duyệt có `prompt`, nhưng trong Node.js ta dùng module `readline`. Nó trả đầu vào dưới dạng chuỗi. `Number(...)` chuyển văn bản thành số; `Number.isFinite(...)` giúp nhận ra dữ liệu không phải số (hoặc vô cực). Dùng mẫu này khi chạy từ terminal.

## Ví dụ chạy được
```javascript
const readline = require("node:readline");
const rl = readline.createInterface({ input: process.stdin, output: process.stdout });

rl.question("Bạn tên gì? ", (ten) => {
  rl.question("Bạn bao nhiêu tuổi? ", (tuoiText) => {
    const tuoi = Number(tuoiText);
    if (!Number.isFinite(tuoi)) {
      console.log("Tuổi cần là một số.");
    } else {
      console.log(`Chào ${ten}; năm sau bạn ${tuoi + 1} tuổi.`);
    }
    rl.close();
  });
});
```
Lưu `bai12.js`, chạy `node bai12.js`.

## Bài tập
Hỏi người dùng chiều dài và chiều rộng. Nếu cả hai là số hợp lệ, in diện tích; nếu không, báo nhập số.

### Lời giải tham khảo
```javascript
const readline = require("node:readline");
const rl = readline.createInterface({ input: process.stdin, output: process.stdout });
rl.question("Nhập chiều dài và chiều rộng, cách nhau bằng dấu cách: ", (dong) => {
  const [daiText, rongText] = dong.trim().split(/\s+/);
  const dai = Number(daiText);
  const rong = Number(rongText);
  if (!Number.isFinite(dai) || !Number.isFinite(rong)) {
    console.log("Hãy nhập hai số hợp lệ.");
  } else {
    console.log(`Diện tích: ${dai * rong}`);
  }
  rl.close();
});
```

## Lỗi thường gặp / tự kiểm tra
- `Number("")` cho kết quả 0; ở bài nâng cấp, kiểm tra dòng rỗng riêng.
- Nhập `5 x` để xem `Number("x")` bị từ chối.
- Đóng `rl` sau khi nhận dữ liệu để quá trình Node kết thúc gọn.
