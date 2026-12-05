# Bài 19 — JavaScript: DOM, sự kiện và JSON

## Mục tiêu
- Hiểu DOM là cách JavaScript tìm và thay đổi phần tử HTML.
- Bắt sự kiện nhấn nút và cập nhật trang.
- Chuyển dữ liệu qua lại giữa object và JSON.

## Giải thích
Bài này chạy trong trình duyệt, không chạy trực tiếp bằng Node.js. `querySelector` tìm phần tử theo bộ chọn CSS; `addEventListener` đăng ký việc cần làm khi có sự kiện. `JSON.stringify` đổi dữ liệu thành văn bản, `JSON.parse` đọc lại. Có thể lưu chuỗi đơn giản trong `localStorage` của trình duyệt.

## Ví dụ chạy được
Lưu toàn bộ nội dung sau thành `bai19.html`, mở bằng trình duyệt:
```html
<!doctype html>
<html lang="vi">
<meta charset="utf-8">
<title>Danh sách việc nhỏ</title>
<label>Việc cần làm <input id="viec" value="Đọc một trang sách"></label>
<button id="them">Thêm</button>
<ul id="danh-sach"></ul>
<script>
  const input = document.querySelector("#viec");
  const danhSach = document.querySelector("#danh-sach");
  const viec = JSON.parse(localStorage.getItem("viec") || "[]");

  function hienThi() {
    danhSach.replaceChildren();
    for (const muc of viec) {
      const li = document.createElement("li");
      li.textContent = muc;
      danhSach.append(li);
    }
    localStorage.setItem("viec", JSON.stringify(viec));
  }
  document.querySelector("#them").addEventListener("click", () => {
    const noiDung = input.value.trim();
    if (!noiDung) return;
    viec.push(noiDung);
    input.value = "";
    hienThi();
  });
  hienThi();
</script>
</html>
```

## Bài tập
Thêm nút “Xóa hết” để xóa danh sách trên trang và trong `localStorage`.

### Lời giải tham khảo
Thêm nút sau nút Thêm:
```html
<button id="xoa">Xóa hết</button>
```
Và thêm vào trong `<script>`:
```javascript
document.querySelector("#xoa").addEventListener("click", () => {
  viec.length = 0;
  hienThi();
});
```
`hienThi()` vẽ lại danh sách rỗng và lưu mảng rỗng vào bộ nhớ trình duyệt.

## Lỗi thường gặp / tự kiểm tra
- Tệp cần đuôi `.html` và mở bằng trình duyệt, không phải `node bai19.html`.
- Mở Developer Tools → Console để xem lỗi JavaScript.
- Nếu đổi cấu trúc dữ liệu lưu trước đó, `JSON.parse` có thể cần xử lý lỗi.
- `localStorage` gắn với trình duyệt và địa chỉ tệp/trang; nó không tự đồng bộ giữa thiết bị.
