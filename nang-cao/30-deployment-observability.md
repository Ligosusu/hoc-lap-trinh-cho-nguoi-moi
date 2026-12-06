# 30. Deployment và observability: đưa chương trình chạy có kiểm soát

## Mục tiêu

Deployment là quá trình đưa một phiên bản ứng dụng tới môi trường nơi người khác có thể dùng. Observability (khả năng quan sát) là khả năng hiểu trạng thái bên trong hệ thống từ những tín hiệu bên ngoài như log, metric và trace. Một script chạy trên máy cá nhân là điểm khởi đầu tốt, nhưng đưa lên môi trường dùng chung đòi hỏi biết phiên bản nào chạy, cấu hình từ đâu, cách phát hiện lỗi và cách quay lại. Chương này dành cho ví dụ Python/JavaScript cơ bản, không gắn với nhà cung cấp cloud hay framework cụ thể.

Ví dụ giả định một dịch vụ nhỏ của câu lạc bộ đọc sách ở Đà Nẵng hiển thị lịch sự kiện. Quy mô, người dùng và dữ liệu hoàn toàn minh họa; không phải số liệu thực tế hoặc cam kết về thời gian hoạt động. Mục tiêu học tập là thiết lập quy trình có thể lặp lại, không phải tuyên bố dịch vụ đã an toàn hay sẵn sàng cho dữ liệu thật.

## Môi trường và bản phát hành

Môi trường thường gồm máy phát triển, môi trường thử nghiệm/staging và môi trường production. Mỗi nơi có dữ liệu, quyền truy cập và cấu hình khác nhau. Không sao chép dữ liệu cá nhân thật vào môi trường thử nếu chưa có quy trình được phép; dùng dữ liệu tổng hợp. Mã ứng dụng nên được kiểm tra trước khi phát hành; cấu hình theo môi trường nằm ngoài mã, bí mật ngoài kho mã. Mọi môi trường phải ghi lại phiên bản runtime và cách cài phụ thuộc để tránh “máy này chạy, máy kia không”.

Một bản phát hành có thể nhận diện bằng commit ID, tag hoặc số phiên bản. Ghi lại phiên bản giúp trả lời “đang chạy mã nào?” và kết nối một lỗi với thay đổi liên quan. Giữ artifact/build có thể tái tạo theo quy trình; tránh sửa trực tiếp mã trên máy chạy vì khó biết trạng thái thực và không thể lặp lại. Khi phát hiện lỗi, cần biết cách phát hành bản sửa hoặc quay lại phiên bản trước an toàn.

| Hạng mục | Câu hỏi cần trả lời | Ví dụ học tập |
|---|---|---|
| Runtime | Cần phiên bản Python/Node nào? | ghi lệnh kiểm tra version |
| Dependencies | Có gói ngoài nào, phiên bản nào? | không cài khi dự án không cần |
| Configuration | URL, cổng, chế độ lấy từ đâu? | biến môi trường với giá trị mặc định phù hợp |
| Data | dữ liệu tạo, lưu, sao lưu và phục hồi ra sao? | dùng tệp demo, không dữ liệu thật |
| Health | làm sao biết tiến trình còn phục vụ? | endpoint hoặc lệnh kiểm tra có ý nghĩa |
| Release | bản nào đang chạy, rollback bằng cách nào? | ghi commit/version và hướng dẫn |

## Cấu hình không gắn với mã

Không ghi cứng đường dẫn tuyệt đối, khóa dịch vụ, cổng production hay bật debug trong mã. Dùng cấu hình từ biến môi trường hoặc cơ chế mà nền tảng triển khai hỗ trợ. Giá trị mặc định chỉ nên dùng cho cấu hình không nhạy cảm trong môi trường dev. Nếu thiếu biến bắt buộc, chương trình nên dừng với thông báo rõ, không chạy ở chế độ nguy hiểm âm thầm.

```python
import os

mode = os.getenv("APP_MODE", "development")
port_text = os.getenv("PORT", "8000")
if not port_text.isdigit():
    raise ValueError("PORT phải là số nguyên")
port = int(port_text)
if mode == "production" and os.getenv("DEBUG") == "1":
    raise RuntimeError("Không bật debug trong production")
```

Đây là ví dụ đọc cấu hình, không phải server web hoàn chỉnh. JavaScript/Node có thể dùng `process.env.PORT` và kiểm tra kiểu; giá trị môi trường thường là chuỗi. Không đưa secret thật vào lệnh shell lưu ở lịch sử hoặc screenshot. Dùng cơ chế secret được nền tảng quản lý, giới hạn quyền, xoay vòng khi cần. Cấu hình cùng tên có thể có giá trị khác theo môi trường, nhưng ý nghĩa phải nhất quán.

## Triển khai theo các bước có thể lặp

Một quy trình phát hành nhỏ: (1) lấy mã đúng commit; (2) cài đúng runtime và dependencies theo tài liệu dự án; (3) chạy kiểm tra tự động; (4) chuẩn bị cấu hình; (5) triển khai vào thử nghiệm; (6) kiểm tra chức năng và log; (7) phê duyệt và triển khai production theo quyền; (8) xác minh phiên bản và tình trạng; (9) theo dõi tín hiệu; (10) có đường quay lại nếu lỗi. Công cụ triển khai khác nhau nhưng các câu hỏi tương tự.

Đối với kho học tập hiện tại, các chương chạy bằng Python 3 hoặc Node.js mà không cần thư viện ngoài. Đây không phải ứng dụng server được cấu hình deploy ngay; không nên tuyên bố đã có container, pipeline hoặc hosting. Trước khi triển khai bất cứ ứng dụng nào, đọc quy ước repo và hướng dẫn nền tảng, xin quyền thích hợp, kiểm tra chi phí và tác động. Lệnh deploy có thể thay đổi hệ thống đang dùng, vì vậy không chạy ví dụ tùy tiện lên tài khoản thật.

Mỗi bước nên tạo đầu ra có thể xác minh: phiên bản runtime, trạng thái test, mã phát hành, cấu hình đã nạp (không in giá trị bí mật), URL/health check nếu có. Nếu bước nào thất bại, dừng hoặc rollback theo quy trình, thay vì tiếp tục triển khai “cho xong”. Số liệu thời gian, SLA và ngưỡng cảnh báo phải do chủ sở hữu sản phẩm lựa chọn theo mục đích, không bịa mức bảo đảm.

## Observability: logs, metrics, traces

**Logs** là sự kiện rời rạc theo thời gian, ví dụ ứng dụng khởi động, request bị từ chối, lỗi xử lý. Log tốt có thời gian, mức độ, request ID, phiên bản và ngữ cảnh cần thiết; không chứa token, mật khẩu, dữ liệu cá nhân dư thừa. Dùng mức debug/info/warning/error hợp lý; không biến mọi dòng thành error vì sẽ khó nhận ra điều quan trọng.

**Metrics** là số đo được tổng hợp theo thời gian: số request, tỷ lệ lỗi, thời gian phản hồi, số công việc đang chờ. Metric giúp phát hiện xu hướng mà không phải đọc từng log. **Trace** nối một request qua nhiều thành phần, hữu ích khi hệ thống phân tán; ứng dụng nhập môn một tiến trình có thể chưa cần tracing, nhưng khái niệm tương tự là theo dấu request qua các hàm.

Ví dụ giả định dịch vụ lịch sự kiện nhận 100 request trong một cửa sổ quan sát, 3 request lỗi máy chủ, thời gian phản hồi trung vị 120 ms. Đây chỉ là số minh họa, không phải mục tiêu hiệu năng. Tỷ lệ lỗi 3% có thể khiến người điều hành điều tra, nhưng có ý nghĩa ra sao tùy bối cảnh, lượng mẫu và thời gian. Không suy luận chất lượng từ một metric duy nhất. Hãy nối tín hiệu: phiên bản vừa deploy, log của request lỗi, thay đổi gần đây, trạng thái phụ thuộc.

## Health check và hành vi khi lỗi

Health check nên trả lời câu hỏi cụ thể. Liveness: tiến trình còn chạy hay bị kẹt? Readiness: ứng dụng đã sẵn sàng nhận traffic chưa, các phần phụ thuộc thiết yếu có khả dụng không? Một endpoint health không nên thực hiện giao dịch thật hay trả chi tiết cấu hình/bí mật. Kiểm tra phụ thuộc quá nhiều có thể khiến ứng dụng bị xem là hỏng khi một dịch vụ tùy chọn tạm chậm; phân biệt điều gì thật sự thiết yếu.

Khi một dịch vụ bên ngoài chậm, đặt timeout để request không treo vô hạn. Retry có giới hạn, có backoff khi phù hợp và chỉ với thao tác an toàn lặp lại. Một POST tạo sự kiện có thể bị tạo hai lần nếu client retry sau timeout; cần hiểu idempotency theo thiết kế. Khi không thể phục vụ, trả thông báo thích hợp, ghi request ID và giữ ứng dụng ổn định thay vì lộ stack trace.

## Ví dụ ghi log có ngữ cảnh

```javascript
function logEvent(level, event, context = {}) {
  const record = {
    timestamp: new Date().toISOString(),
    level,
    event,
    release: process.env.APP_VERSION ?? "unknown",
    requestId: context.requestId ?? "n/a",
  };
  console.log(JSON.stringify(record));
}

logEvent("info", "event_list_loaded", { requestId: "req-demo-17" });
```

Ví dụ không ghi nội dung request hay thông tin cá nhân. Log JSON giúp máy tìm theo trường; sản phẩm thật cần log sink, mức truy cập, lưu giữ và mã hóa theo yêu cầu. Đừng để log trong terminal cá nhân bị coi là hệ thống giám sát hoàn chỉnh. Python có thư viện `logging` chuẩn để cấu hình level và handler; nguyên tắc là dùng log có cấu trúc phù hợp môi trường, không `print` bí mật.

## Rollback và ứng phó lỗi

Rollback là đưa hệ thống về trạng thái trước đó khi bản mới gây vấn đề; khả năng này cần được chuẩn bị trước. Bản phát hành cũ phải tương thích với dữ liệu hiện tại. Thay đổi database có thể không đảo ngược đơn giản; migration cần kế hoạch tương thích từng bước, backup và kiểm chứng phục hồi. Không chạy migration phá dữ liệu khi chưa có bản sao và quyền phê duyệt.

Khi sự cố: xác định phạm vi và tác động; kiểm tra phiên bản, logs, metrics và thay đổi gần đây; giảm tác động theo quy trình (rollback, tắt chức năng hoặc thông báo); ghi lại thời gian và quyết định; sau đó phân tích nguyên nhân và thêm test/biện pháp phòng ngừa. Mục tiêu không phải tìm người để đổ lỗi mà khôi phục dịch vụ và học điều gì trong hệ thống cho phép lỗi lọt qua. Với dữ liệu nhạy cảm hay ảnh hưởng tài chính/pháp lý thật, báo đúng đầu mối có thẩm quyền; không tự xử lý vượt quyền.

## Bài tập thực hành

Một trang lịch sự kiện giả định của câu lạc bộ sinh viên ở Đà Nẵng vừa được đưa lên môi trường thử. Sau bản phát hành mới, người dùng thấy danh sách trống, nhưng tiến trình vẫn chạy. Hãy lập kế hoạch quan sát và chẩn đoán: cần log/metric/health nào, thông tin nào không ghi, các bước kiểm tra thứ tự, cách xác minh phiên bản và điều kiện rollback. Nêu ít nhất ba giả thuyết không quy kết cá nhân. Tất cả tình huống là giả định.

### Lời giải chi tiết

Giả thuyết có thể là: dữ liệu thử chưa được nạp; cấu hình đường dẫn sai; truy vấn trả danh sách rỗng do thay đổi logic; client không đọc schema response mới; endpoint thành công nhưng lỗi ở giao diện. Đầu tiên ghi thời điểm, môi trường, release ID và URL/route; tái hiện với mã request tổng hợp. Kiểm tra liveness và readiness: tiến trình sẵn sàng không đồng nghĩa dữ liệu đúng. Xem tỷ lệ response 2xx/4xx/5xx, số kết quả trả về và thời gian phản hồi theo phiên bản; log có request ID và event name, không ghi tên thật hay token.

Tiếp theo so sánh API response trong môi trường thử với schema kỳ vọng bằng dữ liệu giả; kiểm tra cấu hình và quyền đọc dữ liệu, xem diff/commit mới, chạy test truy vấn/logic. Nếu một bản release mới tương quan rõ với lỗi và ảnh hưởng trải nghiệm, theo quy trình nhóm quay về phiên bản trước hoặc vô hiệu hóa phần mới, miễn tương thích dữ liệu. Ghi ai phê duyệt và xác nhận sau rollback bằng health, test chức năng và phiên bản đang chạy. Nếu rollback không an toàn vì migration, dừng và gọi người phụ trách dữ liệu; không xóa hoặc sửa dữ liệu thử một cách mù quáng.

Bản ghi sự cố ngắn có thể gồm: “10:15 thử: route `/events` trả danh sách rỗng; release `demo-abc`; liveness/readiness OK; chưa thấy 5xx; request ID `req-demo-17`; nghi cấu hình data source hoặc thay đổi schema response; không có dữ liệu cá nhân trong log.” Đây là câu mô tả có căn cứ, không kết luận vội rằng hệ thống hoàn toàn khỏe chỉ vì tiến trình sống.

## Lỗi thường gặp và cách khắc phục

- **Deploy thủ công không ghi phiên bản:** gắn commit/version và quy trình triển khai có thể lặp.
- **Khác runtime giữa dev và production:** ghi version, khóa dependencies và kiểm tra ở môi trường tương tự.
- **Mã chứa cấu hình môi trường/bí mật:** đọc từ cấu hình ngoài, secret được quản lý; không đưa vào Git.
- **Chỉ có health check tiến trình:** phân biệt liveness, readiness và kiểm tra chức năng thiết yếu.
- **Log quá ít hoặc quá nhiều:** dùng event, level, request ID; không log mọi dữ liệu hay bí mật.
- **Chỉ nhìn số request:** kết hợp lỗi, latency, kết quả chức năng và phiên bản; diễn giải theo khoảng thời gian/mẫu.
- **Retry vô hạn:** timeout, giới hạn retry, backoff và xem thao tác có lặp an toàn không.
- **Không có rollback:** chuẩn bị trước, hiểu tương thích dữ liệu, thử quy trình khôi phục.
- **Thấy tiến trình chạy thì tuyên bố thành công:** xác nhận chức năng, cấu hình, phiên bản và tín hiệu người dùng.
- **Sao chép dữ liệu thật vào test:** dùng dữ liệu tổng hợp và quy trình được phép.

## Checklist deployment/observability

- [ ] Phiên bản mã, runtime và phụ thuộc được ghi.
- [ ] Test và kiểm tra trước phát hành đã chạy; kết quả có thể xem lại.
- [ ] Cấu hình khác nhau theo môi trường, secret không nằm trong mã/log.
- [ ] Có bước triển khai thử, xác minh và phê duyệt đúng quyền.
- [ ] Logs có thời gian, level, request ID và không phơi dữ liệu nhạy cảm.
- [ ] Có metrics phù hợp như tỷ lệ lỗi, latency và số lượng kết quả.
- [ ] Health check phản ánh câu hỏi cụ thể; endpoint không tiết lộ nội bộ.
- [ ] Timeout, retry và thao tác lặp được cân nhắc.
- [ ] Có quy trình rollback/khôi phục phù hợp với dữ liệu.
- [ ] Sự cố được ghi lại, xử lý theo quyền và chuyển thành cải tiến/test.

Deployment không kết thúc khi lệnh triển khai trả về thành công. Cần biết bản nào chạy, chức năng có hoạt động và cách nhận biết khi sai. Hãy làm quy trình nhỏ, có thể lặp trên môi trường thử trước; không tự đẩy chương trình học lên dịch vụ thật hoặc xử lý dữ liệu thật nếu chưa được cho phép. Tư duy quan sát giúp bảo trì dài hạn: bằng chứng tốt cho phép nhóm sửa đúng chỗ, giảm phỏng đoán và cải thiện hệ thống theo từng vòng.
