# Học lập trình cho người mới

Tài liệu tự học tiếng Việt, gồm **10 bài Python và 10 bài JavaScript**. Mỗi bài là một tệp Markdown độc lập, có mục tiêu, giải thích, ví dụ có thể chạy hoặc mở, bài tập cụ thể, lời giải tham khảo và phần tự kiểm tra. Nội dung được viết ngắn gọn theo lộ trình tăng dần, không yêu cầu học nhanh hay ghi nhớ mọi thứ ngay.

## Mục lục

### Python — bắt đầu từ nền tảng
1. [Biến và kiểu dữ liệu](01-python-bien-va-kieu-du-lieu.md)
2. [Nhập, xuất và chuyển đổi kiểu](02-python-nhap-xuat-va-chuyen-doi.md)
3. [Điều kiện](03-python-dieu-kien.md)
4. [Vòng lặp](04-python-vong-lap.md)
5. [Hàm và giá trị trả về](05-python-ham.md)
6. [Chuỗi](06-python-chuoi.md)
7. [List, tuple, set và dict](07-python-list-tuple-set-dict.md)
8. [Lỗi và gỡ lỗi](08-python-loi-va-debug.md)
9. [Tệp và JSON](09-python-file-va-json.md)
10. [Dự án nhỏ: sổ chi tiêu](10-python-du-an-nho.md)

### JavaScript — từ cú pháp đến trình duyệt và async
11. [Biến và kiểu dữ liệu](11-javascript-bien-va-kieu-du-lieu.md)
12. [Nhập, xuất và chuyển đổi](12-javascript-nhap-xuat-chuyen-doi.md)
13. [Điều kiện](13-javascript-dieu-kien.md)
14. [Vòng lặp](14-javascript-vong-lap.md)
15. [Hàm](15-javascript-ham.md)
16. [Chuỗi và mảng](16-javascript-chuoi-va-mang.md)
17. [Object, Map và Set](17-javascript-object-map-set.md)
18. [Lỗi và gỡ lỗi](18-javascript-loi-va-debug.md)
19. [DOM, sự kiện và JSON](19-javascript-dom-va-json.md)
20. [Async cơ bản và dự án nhỏ](20-javascript-async-du-an-nho.md)

## Cài đặt công cụ

Bạn không cần cài cả hai ngôn ngữ cùng lúc. Chọn ngôn ngữ muốn thử trước; các ví dụ được thiết kế để chạy cục bộ, không cần tài khoản dịch vụ.

### Python 3

1. Chọn cách cài phù hợp:
   - **Windows:** tải bộ cài Python 3 cho Windows từ [python.org/downloads](https://www.python.org/downloads/), mở bộ cài và bật **Add Python to PATH** nếu tùy chọn xuất hiện, rồi chọn cài đặt mặc định.
   - **macOS:** tải bộ cài macOS từ trang trên; nếu đã dùng Homebrew, có thể chạy `brew install python` trong Terminal.
   - **Ubuntu/Debian:** mở Terminal và chạy `sudo apt update` rồi `sudo apt install python3`.
   - **Fedora:** chạy `sudo dnf install python3` trong Terminal.
2. Mở cửa sổ PowerShell/Terminal mới để hệ điều hành nhận PATH, rồi xác minh cài đặt:
   - Windows: `py --version` (hoặc `python --version`)
   - macOS/Linux: `python3 --version`
   Lệnh cần in ra phiên bản Python 3. Nếu không nhận lệnh, kiểm tra lại bước cài đặt/PATH hoặc hỏi người quản trị thiết bị.
3. Lưu đoạn mã vào tệp `.py`, chuyển terminal tới thư mục chứa tệp, rồi chạy `py ten_tep.py` trên Windows hoặc `python3 ten_tep.py` trên macOS/Linux. Nếu lệnh `python` đã trỏ đến Python 3 trên máy bạn, có thể dùng `python ten_tep.py`.

### Node.js cho JavaScript

1. Cài **Node.js LTS** (bản hỗ trợ dài hạn) từ [nodejs.org](https://nodejs.org/): chọn bộ cài phù hợp hệ điều hành, mở và chấp nhận các tùy chọn mặc định. Bộ cài thường kèm npm; các bài này không cần thư viện ngoài. Trên macOS có Homebrew, có thể cài bằng `brew install node`.
2. Mở cửa sổ terminal mới và chạy `node --version` cùng `npm --version`. Cả hai lệnh cần in phiên bản; nếu không, kiểm tra lại PATH hoặc khởi động lại terminal.
3. Lưu ví dụ dạng `.js`, chuyển terminal tới thư mục chứa tệp rồi chạy `node ten_tep.js`.
4. Bài 19 là HTML/DOM: lưu đúng đuôi `.html` rồi mở trong trình duyệt. Không chạy bài đó bằng Node.

Nếu lệnh chưa được nhận diện, mở terminal mới sau khi cài đặt và kiểm tra PATH; bạn có thể cần nhờ người quản trị thiết bị cài công cụ.

## Lộ trình gợi ý

- **Chặng 1 — nền tảng (bài 01–05 và 11–15):** biến, kiểu, nhập xuất, chuyển đổi, điều kiện, vòng lặp, hàm. Với mỗi khái niệm, sửa ví dụ một chút và giải thích kết quả bằng lời.
- **Chặng 2 — dữ liệu (bài 06–07 và 16–17):** chuỗi, list/array, tuple, set, dict/object, Map. Tập chọn cấu trúc dựa trên việc cần lưu và tra cứu.
- **Chặng 3 — tự sửa chương trình (bài 08 và 18):** cố ý thử đầu vào xấu, đọc thông báo, khoanh vùng dòng lỗi và viết trường hợp kiểm thử.
- **Chặng 4 — chương trình có dữ liệu lâu dài hoặc giao diện (bài 09 và 19):** tệp/JSON, DOM, sự kiện, localStorage.
- **Chặng 5 — ghép kiến thức (bài 10 và 20):** sổ chi tiêu và bài tập async; mở rộng dần thành sản phẩm nhỏ.

Bạn có thể học một bài trong nhiều buổi, quay lại giữa các chặng, hoặc chỉ chọn Python hay JavaScript trước. Không có thời hạn bắt buộc và không có lời hứa về tốc độ tiến bộ; hiểu được vì sao chương trình chạy quan trọng hơn đọc hết thật nhanh.

## Cách tự luyện

1. **Tự gõ lại ví dụ** thay vì chỉ đọc; trước khi chạy, thử đoán đầu ra.
2. **Thay một yếu tố mỗi lần** — đổi đầu vào, ranh giới, kiểu dữ liệu — rồi mô tả điều thay đổi.
3. **Làm bài tập trước khi xem lời giải.** Nếu bí, viết các bước bằng lời hoặc tính tay một ví dụ nhỏ.
4. **Tạo ca kiểm thử:** trường hợp thông thường, giá trị biên, đầu vào rỗng/sai nếu phù hợp. So sánh kết quả thực tế với kết quả bạn mong đợi.
5. **Khi gặp lỗi, đọc thông báo từ cuối lên:** loại lỗi, tên tệp và dòng liên quan; kiểm tra biến tại dòng đó. Lỗi là thông tin để điều tra, không phải dấu hiệu rằng bạn không thể học.
6. **Lưu phiên bản đang chạy.** Sau khi thêm một thay đổi, chạy lại ví dụ và bài kiểm tra cũ để nhận ra thay đổi nào gây lỗi.
7. **Giải thích lại bằng lời của mình** hoặc sửa lời giải tham khảo theo cách khác. Có nhiều lời giải hợp lý nếu chúng đúng và dễ hiểu.
8. **Nghỉ và ôn lại.** Lặp lại bài sau một khoảng thời gian thường hữu ích hơn cố nhồi nhiều khái niệm trong một lần.

## Thói quen an toàn và hữu ích

- Chạy các ví dụ trong thư mục thử nghiệm, nhất là bài ghi tệp; chế độ ghi mới có thể thay thế tệp cùng tên.
- Không nhập mật khẩu, token hay dữ liệu riêng tư vào ví dụ hoặc kho lưu mã.
- Đặt tên tệp đơn giản, tránh đặt tệp của mình là `json.py`, `random.py` hoặc `readline.js` vì có thể che khuất module tích hợp.
- Dùng Python 3 và Node.js hiện đại; nếu ví dụ không chạy, kiểm tra phiên bản, dấu ngoặc, thụt lề và tên tệp trước.

## Về tài liệu

Các ví dụ và bài tập được viết mới cho kho học tập này, giữ nhỏ để người mới có thể chạy, sửa và quan sát. Lời giải là một cách làm tham khảo chứ không phải cách duy nhất. Môi trường và giao diện terminal có thể khác đôi chút tùy hệ điều hành.
