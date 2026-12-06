# 29. Nền tảng bảo mật: giảm rủi ro ngay từ ranh giới dữ liệu

## Mục tiêu và giới hạn

Bảo mật không phải một tính năng thêm vào cuối, mà là cách suy nghĩ về dữ liệu, quyền và hậu quả từ đầu. Chương này giới thiệu các nguyên tắc nền tảng áp dụng cho Python, JavaScript và ứng dụng web: không tin dữ liệu từ bên ngoài, xác thực và phân quyền, bảo vệ bí mật, tránh injection, xử lý dữ liệu cá nhân thận trọng, cập nhật phụ thuộc và thiết kế lỗi/log an toàn. Đây là hướng dẫn học tập phổ thông, không phải kiểm toán bảo mật, tư vấn pháp lý hay bảo đảm hệ thống an toàn.

Ví dụ giả định một trang web đặt bàn cho quán ăn ở Hội An lưu tên hiển thị, số lượng khách và ghi chú. Tất cả tên, dữ liệu, con số và quy tắc trong chương là minh họa, không phải dữ liệu doanh nghiệp hoặc quy định thật. Một lỗi tưởng như nhỏ như cho phép trình duyệt gửi `user_id` của người khác có thể làm lộ thông tin. Vì vậy ta hỏi: ai có thể gửi dữ liệu này, dữ liệu đi qua đâu, ai có quyền xem/sửa, và điều gì xảy ra nếu giá trị bị thay đổi?

## Ranh giới tin cậy

Mọi dữ liệu từ phía người dùng, URL, biểu mẫu, tệp tải lên, API bên ngoài, biến môi trường chưa được kiểm tra, thậm chí bản ghi database đã cũ đều có thể sai hoặc không như kỳ vọng. Đừng nhầm giao diện web đã kiểm tra trường với bảo vệ server: người gọi có thể gửi request trực tiếp. Xác thực (validation) ở phía máy chủ là cần thiết tại ranh giới nhận dữ liệu.

Kiểm tra định dạng và ngữ nghĩa khác nhau. Định dạng: `guest_count` phải là số nguyên. Ngữ nghĩa: số lượng nằm trong khoảng giả định 1–12. Tổ hợp: đặt bàn đã đóng không nhận thêm người. Nên kiểm tra kiểu, độ dài, phạm vi và danh sách giá trị được phép; từ chối phần thừa hoặc không hợp lệ thay vì cắt tỉa âm thầm nếu nó làm thay đổi ý nghĩa.

| Nguyên tắc | Áp dụng | Ví dụ minh họa |
|---|---|---|
| Ít quyền nhất | chỉ cấp quyền cần thiết | tài khoản ứng dụng chỉ đọc bảng cần dùng |
| Mặc định từ chối | nếu không rõ quyền thì không cho | thiếu thông tin xác thực → không xem đặt bàn |
| Kiểm tra ở server | không tin trình duyệt | kiểm tra guest_count trên endpoint |
| Giảm thiểu dữ liệu | chỉ thu điều cần thiết | không yêu cầu ngày sinh nếu không dùng |
| An toàn khi lỗi | không lộ nội bộ | người dùng thấy mã lỗi, log có chi tiết đã lọc |

## Xác thực, phân quyền và quyền sở hữu

Xác thực (authentication) xác định danh tính; phân quyền (authorization) quyết định hành động được phép. Một người đăng nhập hợp lệ vẫn chỉ nên đọc các lượt đặt thuộc phạm vi được cấp. Mỗi request cần kiểm tra quyền đối với tài nguyên cụ thể, không chỉ kiểm tra có phiên đăng nhập. ID đoán khó không thay thế việc kiểm tra quyền.

Giả sử API nhận `GET /reservations/R-204`. Máy chủ tìm bản ghi, sau đó so sánh tài khoản đang đăng nhập với chủ sở hữu hoặc vai trò có quyền. Nếu không thuộc phạm vi, phản hồi cần theo chính sách đã thiết kế. Không trả thông tin nội bộ của người khác. Kiểm tra quyền phải lặp lại ở mọi điểm truy cập, kể cả đường cập nhật, xóa, xuất báo cáo và endpoint quản trị.

Không tự thiết kế thuật toán lưu mật khẩu. Hệ thống thật nên dùng thư viện/framework đáng tin cậy, cơ chế băm mật khẩu phù hợp theo hướng dẫn hiện hành, chính sách xác thực và quản lý phiên được đánh giá. Không lưu mật khẩu dạng rõ, không gửi qua log, và không tự viết mã hóa mật khẩu. Bí mật dịch vụ (API token) là loại khác: lưu trong secret manager/biến môi trường được quản lý, giới hạn phạm vi, xoay vòng khi lộ; không đưa vào mã nguồn, README, screenshot hay lịch sử Git.

## Injection và mã hóa theo ngữ cảnh

Injection xảy ra khi dữ liệu được diễn giải như một phần của câu lệnh hoặc ngôn ngữ. Với SQL, nối chuỗi đầu vào có thể khiến người dùng thay đổi cấu trúc truy vấn. Dùng tham số hóa do driver hỗ trợ, như chương SQL đã giới thiệu. Với HTML, đưa chuỗi không tin cậy vào `innerHTML` có thể thực thi markup/script; ưu tiên `textContent` cho văn bản, dùng framework/encoder đã được đánh giá nếu cần render HTML.

```javascript
// Hiển thị tên người dùng như văn bản
const label = document.querySelector("#customer-name");
label.textContent = untrustedName;
```

Không có một thao tác “escape” dùng được mọi nơi. Mã hóa phù hợp phụ thuộc ngữ cảnh: SQL, HTML, URL, shell, JSON có quy tắc khác. Tránh dựng câu lệnh shell từ dữ liệu người dùng; khi cần chạy tiến trình, dùng API truyền đối số riêng và danh sách cho phép. Nếu không rõ, giảm khả năng diễn giải dữ liệu, dùng thư viện chuyên dụng và hỏi người có chuyên môn thay vì tự tạo bộ lọc.

## Bí mật, cấu hình và Git

Ví dụ local không cần tài khoản dịch vụ nên không cần khóa API. Nếu dự án cần khóa, đưa tên biến như `SERVICE_TOKEN` vào tài liệu, còn giá trị thật chỉ ở môi trường được kiểm soát. `.env` thường cần được loại khỏi Git bằng `.gitignore`, nhưng chỉ ignore file không xóa bí mật đã commit hoặc đẩy. Nếu bí mật từng lộ, coi như đã bị sao chép: thu hồi/đổi qua chủ dịch vụ và đánh giá quyền, không chỉ xóa dòng ở commit mới.

```python
import os

service_token = os.environ.get("SERVICE_TOKEN")
if not service_token:
    raise RuntimeError("Thiếu cấu hình SERVICE_TOKEN")
```

Không in giá trị token khi kiểm tra cấu hình; chỉ ghi trạng thái có/không nếu cần. Thông tin cấu hình khác bí mật (ví dụ cổng mặc định) vẫn cần quản lý nhưng có thể công khai. Không dùng quyền admin rộng cho tiện, không chia sẻ cùng một khóa giữa môi trường thử nghiệm và sản phẩm thật nếu có thể tách quyền.

## Dữ liệu cá nhân và log

Thu thập ít nhất có thể; ghi rõ mục đích sử dụng nội bộ, giới hạn người truy cập và thời hạn lưu theo yêu cầu áp dụng của tổ chức. Đây không phải xác nhận về quy định pháp lý tại Việt Nam; yêu cầu hiện hành phụ thuộc bối cảnh và cần được chuyên gia/đơn vị có thẩm quyền kiểm tra. Không lấy dữ liệu khách hàng thật cho bài tập hoặc gửi vào công cụ công khai.

Log phục vụ chẩn đoán nhưng cũng có thể làm lộ dữ liệu. Thay số điện thoại bằng dấu che, không ghi mật khẩu, token, mã xác thực hay toàn bộ nội dung ghi chú riêng tư. Ghi request ID, loại lỗi, thời gian và trạng thái cần thiết. Xác định ai được đọc log và thời gian giữ; log cũng cần bảo vệ như dữ liệu khác. Khi chia sẻ ví dụ, dùng dữ liệu tổng hợp có cùng định dạng, không “ẩn tên” nhưng giữ số điện thoại/email có thể nhận diện.

## Lỗi an toàn và dependency

Thông báo cho người dùng nên hữu ích nhưng không tiết lộ stack trace, truy vấn, đường dẫn máy chủ hoặc phiên bản có thể bị khai thác. Chi tiết lỗi được giữ ở kênh vận hành phù hợp với quyền hạn và đã lọc dữ liệu. Không bắt lỗi rồi im lặng trả thành công; một thao tác thất bại nhưng giao diện nói đã xong có thể làm người dùng lặp thao tác hoặc mất dữ liệu.

Thư viện ngoài cũng là phần của bề mặt rủi ro. Chỉ dùng dependency thật sự cần; cài từ nguồn tin cậy, quản lý phiên bản theo công cụ dự án, xem cảnh báo và cập nhật theo quy trình. Không chạy lệnh cài đặt được gửi từ nguồn lạ mà chưa hiểu. Tệp khóa phụ thuộc giúp tái lập môi trường, nhưng cập nhật hàng loạt mà không test có thể gây lỗi. Đọc README, release notes và mức thay đổi; thử trong môi trường riêng.

## Bài tập thực hành

Một API giả định cho lớp học trực tuyến ở Đà Nẵng cho phép đọc hồ sơ bằng `/students/{id}`. Người dùng gửi ID qua URL. Hãy liệt kê rủi ro nếu chỉ kiểm tra “đã đăng nhập”, nêu ba lớp bảo vệ, viết giả mã Python kiểm tra ID và quyền sở hữu ở mức khái niệm, và mô tả lỗi nên trả ra. Không dùng hồ sơ học sinh thật; tên, lớp và mã trong bài là giả định.

### Lời giải tham khảo

Rủi ro: người đăng nhập có thể thay ID và xem hồ sơ người khác; ID có thể bị dò; đầu vào có thể sai định dạng; log có thể lưu dữ liệu nhạy cảm. Ba lớp: xác thực danh tính, kiểm tra quyền trên từng bản ghi ở server, giảm dữ liệu trả về chỉ còn trường thật sự cần; thêm giới hạn truy vấn/giám sát để phát hiện dò bất thường theo chính sách phù hợp.

```python
def read_student(student_id, current_user, repository):
    if not isinstance(student_id, str) or not student_id.startswith("ST-"):
        raise ValueError("Mã hồ sơ không hợp lệ")
    record = repository.find_by_id(student_id)
    if record is None:
        return None
    if not current_user.can_view(record):
        return None  # chính sách ví dụ: không tiết lộ bản ghi tồn tại
    return {
        "student_id": record.student_id,
        "display_name": record.display_name,
        "class_name": record.class_name,
    }
```

`current_user.can_view` ở đây là giả mã, không phải hàm bảo mật có sẵn. Hệ thật cần định nghĩa vai trò và quyền theo yêu cầu của tổ chức, kiểm tra ở server và có test cho người được quyền, người không được quyền, ID sai, bản ghi thiếu. Trả 404 cho bản ghi không tồn tại và không thuộc quyền là lựa chọn chính sách trong ví dụ, không phải đáp án bắt buộc. Không đưa địa chỉ, điểm hay ghi chú riêng tư nếu endpoint không cần.

## Lỗi thường gặp và cách khắc phục

- **Chỉ xác thực ở trình duyệt:** server luôn kiểm tra lại định dạng và quyền.
- **Tin ID khó đoán:** kiểm tra quyền sở hữu trên từng tài nguyên, mọi endpoint.
- **Lưu bí mật trong mã hoặc Git:** dùng secret manager/biến môi trường; nếu đã lộ thì thu hồi/đổi khóa.
- **Nối chuỗi SQL/HTML/shell:** tham số hóa hoặc API an toàn theo ngữ cảnh; tránh tạo bộ lọc tự chế.
- **Ghi toàn bộ request vào log:** tối thiểu hóa, che thông tin, phân quyền và thời hạn lưu.
- **Trả stack trace cho người dùng:** thông báo an toàn, request ID để đối chiếu log hạn chế.
- **Thu thập dữ liệu “có thể cần”:** định nghĩa mục đích và giảm thiểu; xin rà soát khi có dữ liệu thật.
- **Cài gói không rõ nguồn:** kiểm tra nguồn, dependency và quy trình cập nhật.
- **Bắt ngoại lệ rồi bỏ qua:** phân loại và xử lý; không báo thành công giả.
- **Nghĩ một lớp bảo vệ là đủ:** dùng phòng thủ nhiều lớp và test các đường truy cập.

## Checklist bảo mật nền tảng

- [ ] Dữ liệu ngoài được xác thực ở server tại ranh giới.
- [ ] Xác thực tách biệt với phân quyền; quyền kiểm tra trên từng tài nguyên.
- [ ] Chỉ thu thập và trả về dữ liệu cần thiết.
- [ ] SQL dùng tham số; HTML hiển thị văn bản theo cách an toàn; shell không ghép chuỗi tùy tiện.
- [ ] Bí mật không nằm trong mã, Git, log hoặc tài liệu công khai.
- [ ] Lỗi công khai không tiết lộ chi tiết nội bộ.
- [ ] Log được tối thiểu hóa, bảo vệ và lọc dữ liệu nhạy cảm.
- [ ] Dependency có nguồn/version và cập nhật theo quy trình có kiểm thử.
- [ ] Có test cho quyền đúng/sai, dữ liệu sai và trạng thái không tìm thấy.
- [ ] Yêu cầu pháp lý/nhạy cảm được chuyển cho người có chuyên môn rà soát.

Bảo mật nền tảng bắt đầu bằng câu hỏi “điều gì xảy ra nếu dữ liệu hoặc người gọi không như mong đợi?”. Hãy kiểm tra từng ranh giới, cấp quyền tối thiểu, giữ bí mật ngoài mã nguồn, và xây test cho đường từ chối. Khi mức rủi ro tăng hoặc dữ liệu thật được xử lý, dừng lại để xin rà soát phù hợp thay vì xem chương nhập môn này là xác nhận an toàn.
