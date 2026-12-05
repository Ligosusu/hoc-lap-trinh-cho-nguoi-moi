# Bài 09 — Python: tệp văn bản và JSON

## Mục tiêu
- Đọc/ghi văn bản với `with open(...)`.
- Lưu dữ liệu Python vào JSON và đọc lại.
- Hiểu UTF-8 và vì sao `with` giúp đóng tệp an toàn.

## Giải thích
Tệp lưu dữ liệu sau khi chương trình kết thúc. `with` tự đóng tệp dù xảy ra lỗi. Chế độ `"w"` ghi mới (thay nội dung cũ), còn `"r"` đọc. JSON là định dạng văn bản phổ biến để lưu danh sách và đối tượng đơn giản. `json.dump` ghi JSON, `json.load` đọc; `ensure_ascii=False` giữ chữ tiếng Việt dễ đọc.

## Ví dụ chạy được
```python
import json

ho_so = {"ten": "Minh", "ky_nang": ["Python", "giải quyết vấn đề"]}
with open("ho_so.json", "w", encoding="utf-8") as tep:
    json.dump(ho_so, tep, ensure_ascii=False, indent=2)

with open("ho_so.json", "r", encoding="utf-8") as tep:
    doc_lai = json.load(tep)
print(doc_lai["ten"], doc_lai["ky_nang"])
```
Chạy trong thư mục bạn có quyền ghi; tệp `ho_so.json` được tạo ở thư mục hiện hành.

## Bài tập
Tạo danh sách ba việc cần làm, lưu vào `viec.json`, đọc lại rồi in từng việc trên một dòng.

### Lời giải tham khảo
```python
import json

viec = ["đọc đề", "viết thử", "kiểm tra kết quả"]
with open("viec.json", "w", encoding="utf-8") as tep:
    json.dump(viec, tep, ensure_ascii=False, indent=2)
with open("viec.json", encoding="utf-8") as tep:
    viec_da_doc = json.load(tep)
for muc in viec_da_doc:
    print("-", muc)
```
JSON biến danh sách thành văn bản có thể lưu; `load` phục hồi thành danh sách Python.

## Lỗi thường gặp / tự kiểm tra
- Sai thư mục làm bạn không thấy tệp; in `Path.cwd()` từ `pathlib` để kiểm tra thư mục hiện hành.
- JSON cần dấu ngoặc kép cho chuỗi và không hỗ trợ mọi kiểu Python (ví dụ `set`).
- `"w"` ghi đè nội dung trước đó; sao lưu trước khi áp dụng cho tệp quan trọng.
- Tự mở JSON tạo ra bằng trình soạn thảo để nhìn cấu trúc, rồi chạy lại chương trình đọc.
