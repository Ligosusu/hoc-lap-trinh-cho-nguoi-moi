# 27. API và xử lý lỗi: giao ước rõ ràng giữa các phần mềm

## Mục tiêu

API (Application Programming Interface) là giao diện để một phần mềm hoặc module yêu cầu chức năng từ phần khác. Trong chương này ta tập trung vào API web theo phong cách HTTP/JSON, đồng thời liên hệ với hàm trong Python/JavaScript: cả hai đều có đầu vào, đầu ra, quy tắc lỗi và cách dùng. Bạn sẽ thiết kế request/response nhỏ, hiểu nhóm mã trạng thái, xác thực dữ liệu và tránh trả về thông tin nội bộ cho người gọi.

## API là hợp đồng, không chỉ URL

Hãy hình dung một ứng dụng giả định của quán cà phê ở Hà Nội muốn hiển thị trạng thái đơn. Giao diện gửi `GET /api/orders/ORD-104`; máy chủ trả thông tin nếu có, hoặc lỗi rõ ràng nếu mã không tồn tại. Ví dụ dưới đây là dữ liệu minh họa, không đại diện hệ thống hay chính sách của một doanh nghiệp thật. Hợp đồng cần nói: endpoint nào, phương thức nào, trường nào bắt buộc, kiểu dữ liệu và đơn vị, xác thực/quyền nào cần thiết, kết quả thành công và lỗi ra sao, có phân trang hoặc giới hạn hay không.

Một đường dẫn không mô tả hết giao ước. Nếu API trả `total: 125000`, người gọi cần biết đó là đồng nguyên, không phải giá trị theo nghìn đồng. Nếu trường có thể thiếu, cần nói vì sao. Nếu sai dữ liệu, cần phân biệt lỗi cú pháp với lỗi quy tắc. Giao ước rõ giúp hai phía phát triển riêng và kiểm thử bằng ví dụ mà không phải đọc code nội bộ.

| Ý nghĩa | HTTP method thường dùng | Ví dụ minh họa | Nguyên tắc |
|---|---|---|---|
| Lấy tài nguyên | GET | `/api/orders/ORD-104` | không nên gây thay đổi dữ liệu |
| Tạo tài nguyên | POST | `/api/orders` | trả mã/đường dẫn hoặc tài nguyên đã tạo |
| Thay toàn bộ hoặc cập nhật | PUT/PATCH | `/api/orders/ORD-104` | quy định rõ trường nào bị thay |
| Xóa tài nguyên | DELETE | `/api/orders/ORD-104` | xác định quyền và hành vi lặp lại |

Đây là quy ước phổ biến, không phải luật bắt buộc cho mọi API. Đọc tài liệu dịch vụ trước khi gọi; không đoán method, tham số hay endpoint. Gọi POST có thể tạo tài nguyên hoặc tác động bên ngoài. Khi API xử lý thanh toán, hồ sơ sức khỏe, dữ liệu cá nhân hoặc hoạt động pháp lý, cần tuân thủ yêu cầu của chủ dịch vụ và chuyên gia có thẩm quyền; ví dụ chương này chỉ học thiết kế.

## Ví dụ request/response

Request tạo đơn giả định:

```http
POST /api/orders HTTP/1.1
Content-Type: application/json

{
  "customer_name": "Lan",
  "items": [
    {"sku": "CAFE-01", "quantity": 2}
  ]
}
```

Response thành công có thể là `201 Created`:

```json
{
  "id": "ORD-104",
  "status": "received",
  "items_count": 2
}
```

Không nên bắt người gọi tự suy ra thành công từ chuỗi thông báo tiếng Việt như “xong rồi nhé”. Dữ liệu máy đọc được nên có cấu trúc ổn định; giao diện có thể dịch/định dạng thông báo riêng. `items_count` ở đây giả định là tổng số đơn vị, không phải số dòng; nếu ý nghĩa không rõ, chọn tên khác hoặc mô tả contract.

## Mã trạng thái và lỗi hữu ích

HTTP status mô tả kết quả ở mức giao thức. `200 OK` thường cho yêu cầu thành công; `201 Created` cho tài nguyên mới; `400 Bad Request` cho dữ liệu yêu cầu không hợp lệ; `401 Unauthorized` thường là thiếu/không hợp lệ xác thực; `403 Forbidden` là không được phép; `404 Not Found` là không tìm thấy; `409 Conflict` là xung đột trạng thái; `500 Internal Server Error` là lỗi máy chủ chưa xử lý. Ý nghĩa cụ thể cần phù hợp API và phiên bản; không trả mã 200 cho mọi trường hợp rồi nhét thông tin lỗi vào thân response.

Một cấu trúc lỗi có thể trông như sau:

```json
{
  "error": {
    "code": "INVALID_QUANTITY",
    "message": "Số lượng phải là số nguyên dương.",
    "field": "items[0].quantity",
    "request_id": "req-example-123"
  }
}
```

`code` ổn định để chương trình gọi có thể xử lý; `message` hướng người dùng; `field` cho biết vị trí; `request_id` giúp quản trị viên đối chiếu log. Không đưa stack trace, đường dẫn máy chủ, câu lệnh SQL, token hoặc dữ liệu của người khác vào response công khai. Chi tiết nội bộ nên ở log có quyền truy cập phù hợp và phải tránh bí mật.

## Xác thực và phân biệt xác thực với phân quyền

Xác thực hỏi “bạn là ai?”; phân quyền hỏi “bạn có được làm việc này trên tài nguyên này không?”. Có token không tự động có quyền xem mọi đơn. Máy chủ phải kiểm tra quyền trên từng tài nguyên, không chỉ tin ID từ request. Đây là hướng dẫn thiết kế căn bản, không thay tư vấn an ninh chuyên sâu.

Dữ liệu request phải được kiểm tra ở phía máy chủ. Kiểm tra ở trình duyệt giúp trải nghiệm, nhưng người gọi có thể bỏ qua trình duyệt. Kiểm tra loại, định dạng, phạm vi, kích thước và tổ hợp trường. Ví dụ `quantity` là số nguyên từ 1 đến 20 theo giả định bài tập. Những giới hạn giúp từ chối dữ liệu vô tình hoặc độc hại. Đừng cho phép client tự gửi `is_admin: true` hoặc giá trị tổng tiền đáng tin mà máy chủ không tính lại.

## Ví dụ xử lý response trong JavaScript

```javascript
async function getOrder(orderId) {
  const response = await fetch(`/api/orders/${encodeURIComponent(orderId)}`);
  const body = await response.json().catch(() => null);

  if (!response.ok) {
    const code = body?.error?.code ?? "REQUEST_FAILED";
    throw new Error(`Không lấy được đơn (${response.status}, ${code})`);
  }
  if (!body || typeof body.id !== "string" || typeof body.status !== "string") {
    throw new Error("Response không đúng định dạng dự kiến");
  }
  return body;
}
```

`fetch` thường chỉ reject khi có lỗi mạng, không tự reject vì status 404; cần kiểm tra `response.ok`. Mã hóa đường dẫn tránh nối trực tiếp chuỗi không kiểm soát. Khi lỗi, giao diện có thể thông báo ngắn, còn chi tiết kỹ thuật lưu ở log phù hợp. Không hiển thị nội dung tùy ý từ server mà chưa xem xét nguy cơ chèn HTML.

Python gọi dịch vụ bên ngoài thường cần thư viện, nhưng chương gốc repo không đòi thư viện ngoài; ví dụ khái niệm giả định `response` đã có từ client được cấu hình theo hướng dẫn dịch vụ:

```python
def read_order_response(response):
    if response.status_code == 404:
        return None  # lớp gọi quyết định thông báo không tìm thấy
    if response.status_code >= 500:
        raise RuntimeError("Dịch vụ đang gặp sự cố")
    if response.status_code >= 400:
        raise ValueError("Yêu cầu chưa được chấp nhận")
    data = response.json()
    if not isinstance(data.get("id"), str):
        raise ValueError("Response thiếu id hợp lệ")
    return data
```

Đây là hàm xử lý response trừu tượng; muốn chạy cần đối tượng response từ thư viện HTTP, không có sẵn trong Python chuẩn. Luôn kiểm tra timeout, retry theo hướng dẫn và giới hạn số lần; không retry POST tùy tiện nếu có thể tạo đơn lặp. Cơ chế idempotency (khóa chống xử lý lặp) phụ thuộc API cụ thể và phải đọc tài liệu.

## Lỗi ở ranh giới: xác thực, nghiệp vụ, hạ tầng

Có thể phân loại: **lỗi đầu vào** (thiếu tên, quantity sai), **lỗi quy tắc** (đơn không thể chuyển từ trạng thái đã hủy sang đã gửi), **lỗi quyền** (người dùng không được xem), **lỗi không tìm thấy**, **lỗi hạ tầng** (dịch vụ tạm thời không sẵn sàng). Tách loại lỗi làm cho người gọi biết nên sửa dữ liệu, xin quyền, thử lại sau, hay báo hỗ trợ. Không biến mọi lỗi thành `500` hoặc mọi lỗi thành “không tìm thấy” nếu điều đó che khuất ý nghĩa và rủi ro.

Một API cần nghĩ đến giới hạn thời gian chờ, kích thước request, mã hóa ký tự, phiên bản, khả năng tương thích và phân trang cho danh sách lớn. Nếu endpoint trả toàn bộ đơn hàng trong nhiều năm, phản hồi lớn và chậm. Thiết kế giới hạn hoặc cursor có thể cần khi bài toán phát triển; người mới có thể bắt đầu bằng giới hạn rõ và không giả định danh sách vô hạn.

## Bài tập thực hành

Thiết kế API giả định cho quán ăn ở Huế để lấy chi tiết đơn hàng theo mã. Nêu method, URL, ví dụ thành công, hai lỗi khác nhau, mã trạng thái và dữ liệu không nên trả ra. Giả định ID đơn do hệ thống cấp; người dùng chỉ xem được đơn thuộc tài khoản của mình. Các dữ liệu chỉ dùng để học, không đại diện dịch vụ thật.

### Lời giải tham khảo

Dùng `GET /api/orders/{order_id}`. Thành công có thể trả 200 và JSON gồm `id`, `status`, `items` với mã hàng, số lượng; không trả token, mật khẩu hay thông tin khách hàng không cần thiết. Không tìm thấy tài nguyên có thể trả 404; người dùng chưa xác thực có thể trả 401, còn đã xác thực nhưng không có quyền trả 403 hoặc 404 theo chính sách chống dò tìm ID của hệ thống. Lựa chọn giữa 403 và 404 cần được quy định nhất quán; ví dụ học tập chọn 404 cho đơn không thuộc người dùng để không tiết lộ đơn tồn tại.

```json
{
  "id": "ORD-204",
  "status": "preparing",
  "items": [{"sku": "BUN-02", "quantity": 1}]
}
```

Lỗi theo cấu trúc:

```json
{
  "error": {
    "code": "ORDER_NOT_AVAILABLE",
    "message": "Không tìm thấy đơn hàng.",
    "request_id": "req-demo-8"
  }
}
```

Hàm máy chủ cần xác thực người dùng, tìm đơn, so chủ sở hữu hoặc quyền, rồi mới trả dữ liệu. Không nên tin rằng ID khó đoán là biện pháp phân quyền. Test gồm ID hợp lệ của chủ, ID không tồn tại, ID của người khác, thiếu xác thực và lỗi dịch vụ; kỳ vọng phải ghi trước để nhóm thống nhất hành vi.

## Lỗi thường gặp và cách khắc phục

- **Trả trạng thái 200 cho lỗi:** dùng status đúng và cấu trúc lỗi ổn định.
- **Trả thông báo văn bản tự do làm giao ước:** có mã lỗi ổn định và thông báo có thể hiển thị riêng.
- **Tin dữ liệu client:** xác thực lại tại server, tính lại giá trị cần tin cậy và kiểm tra quyền trên tài nguyên.
- **Retry mọi request:** phân biệt lỗi tạm và lỗi vĩnh viễn; kiểm tra tính lặp an toàn theo tài liệu API.
- **Lộ stack trace hoặc bí mật:** response công khai tối giản, log nội bộ có kiểm soát và lọc dữ liệu.
- **Không kiểm tra `response.ok` trong fetch:** status lỗi không nhất thiết tạo exception.
- **Mã 401/403/404 lẫn lộn:** xác định hợp đồng và chính sách tiết lộ tài nguyên nhất quán.
- **Trả danh sách vô hạn:** dùng giới hạn và phân trang theo nhu cầu, tránh tải dữ liệu quá lớn.
- **Đoán API:** xem tài liệu dịch vụ chính thức, phiên bản và quyền trước khi gửi request.

## Checklist API/errors

- [ ] Endpoint, method, request fields, kiểu và đơn vị đã mô tả.
- [ ] Thành công có status và response schema ổn định.
- [ ] Lỗi phân loại được và có mã dùng cho máy.
- [ ] Xác thực và quyền được xem là hai câu hỏi khác nhau.
- [ ] Dữ liệu được xác thực ở phía server; giới hạn được nêu.
- [ ] Response không chứa thông tin nội bộ hoặc bí mật.
- [ ] Client kiểm tra status và cấu trúc response.
- [ ] Timeout, retry, lặp request và phân trang được xem xét.
- [ ] Có test cho thành công, dữ liệu sai, không tìm thấy, quyền và lỗi hạ tầng.

Một giao ước tốt giúp cả bên gọi lẫn bên phục vụ thay đổi có kiểm soát. Hãy bắt đầu từ một endpoint giả lập, viết request/response mẫu và test hành vi lỗi trước khi tích hợp dịch vụ bên ngoài. Nếu API liên quan dữ liệu nhạy cảm hoặc tác động tài chính/pháp lý thật, cần rà soát bảo mật, quyền truy cập và yêu cầu pháp lý hiện hành bởi người có chuyên môn; chương này không đưa ra tư vấn cá nhân hóa.
