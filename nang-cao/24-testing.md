# 24. Testing: biến kỳ vọng thành bằng chứng lặp lại được

## Mục tiêu

Testing là cách kiểm tra chương trình có hành vi như ta kỳ vọng trên các tình huống đã chọn hay không. Chương này đi từ kiểm tra thủ công tới kiểm thử tự động cơ bản trong Python/JavaScript, hướng dẫn tạo ca thông thường, biên, sai định dạng; phân biệt kiểm tra hàm với kiểm tra tích hợp; và giải thích vì sao một bộ test hữu ích không chỉ đơn thuần nhiều dòng. Ví dụ dùng số liệu minh họa, không mô tả chính sách thật của cơ sở kinh doanh.

## Tại sao phải kiểm thử khi ví dụ vẫn chạy?

Một chương trình có thể chạy mà vẫn cho kết quả sai. Nếu hàm tính phí giao hàng luôn trả 12.000, không có lỗi cú pháp nhưng sai với khoảng cách dài và đơn miễn phí. Kiểm thử mã hóa các kỳ vọng dưới dạng câu hỏi có câu trả lời rõ: với đầu vào cụ thể, kết quả có đúng không? Khi thay đổi code, có thể chạy lại cùng các câu hỏi nhanh và phát hiện hồi quy—tức hành vi đúng trước đây bị hỏng.

Kiểm thử không chứng minh được mọi đầu vào đều đúng, trừ một số hệ rất nhỏ có thể kiểm tra vét cạn. Một test chỉ bao phủ một số trường hợp; chất lượng đến từ việc chọn tình huống đại diện và rủi ro. Ta không nên viết test để xác nhận mọi chi tiết cài đặt, mà nên xác nhận hành vi quan trọng nhìn từ bên ngoài. Nếu đổi một thuật toán tương đương, test thường vẫn qua; đó là dấu hiệu tốt.

## Bảng thiết kế ca kiểm thử

Dùng giả định của chương 21: phí giao 12.000 + 4.000 mỗi kilomet làm tròn lên; giỏ hàng từ 300.000 đồng thì miễn phí; khoảng cách trong (0, 30] km; giỏ hàng không âm. Số liệu là giả định học tập.

| Nhóm | Đầu vào | Kỳ vọng | Lý do chọn |
|---|---|---|---|
| Thông thường | 2,2 km; 120.000 đ | 24.000 đ | ceil(2,2)=3 |
| Dưới ngưỡng sát biên | 1 km; 299.999 đ | 16.000 đ | vẫn tính phí |
| Đúng ngưỡng | 1 km; 300.000 đ | 0 đ | xác nhận `>=` |
| Khoảng cách nhỏ hợp lệ | 0,01 km; 0 đ | 16.000 đ | làm tròn lên 1 |
| Khoảng cách bằng 0 | 0 km | lỗi | miền không hợp lệ |
| Quá giới hạn | 30,01 km | lỗi | vượt ngưỡng giả định |
| Khoảng cách không hữu hạn | NaN | lỗi | NaN không thỏa phép so sánh biên thông thường |
| Giá trị giỏ âm | -1 đ | lỗi | phải từ chối |
| Sai kiểu | chuỗi thay vì số | lỗi | không tính trên dữ liệu sai |

Bảng kiểm thử chứa cả kỳ vọng thành công lẫn lỗi. Ta đặc biệt thử đúng ngưỡng vì điều kiện `>` và `>=` có thể khác nhau đúng một đồng. Một ca đúng biên thường phát hiện lỗi mà nhiều ca giữa miền không phát hiện.

## Kiểm thử hàm thuần bằng Python unittest

Hàm thuần nhận đầu vào và trả kết quả mà không phụ thuộc giao diện, tệp hay mạng thường dễ test. Trong Python, thư viện chuẩn `unittest` có sẵn:

```python
import math
import unittest

def delivery_fee(distance_km, basket_vnd):
    if not isinstance(distance_km, (int, float)) or isinstance(distance_km, bool):
        raise ValueError("Khoảng cách phải là số")
    if distance_km <= 0 or distance_km > 30 or not math.isfinite(distance_km):
        raise ValueError("Khoảng cách phải thuộc (0, 30]")
    if not isinstance(basket_vnd, int) or isinstance(basket_vnd, bool):
        raise ValueError("Giỏ hàng phải là số nguyên")
    if basket_vnd < 0:
        raise ValueError("Giỏ hàng không được âm")
    if basket_vnd >= 300_000:
        return 0
    return 12_000 + math.ceil(distance_km) * 4_000

class DeliveryFeeTests(unittest.TestCase):
    def test_rounds_distance_up(self):
        self.assertEqual(delivery_fee(2.2, 120_000), 24_000)

    def test_free_delivery_at_threshold(self):
        self.assertEqual(delivery_fee(1, 300_000), 0)

    def test_rejects_zero_distance(self):
        with self.assertRaises(ValueError):
            delivery_fee(0, 1_000)

    def test_rejects_nan_distance(self):
        with self.assertRaises(ValueError):
            delivery_fee(float("nan"), 1_000)

if __name__ == "__main__":
    unittest.main()
```

Lưu trong tệp `test_delivery.py`, chạy `python3 -m unittest -v`. Tên lớp kết thúc bằng `Tests`, phương thức bắt đầu bằng `test_` để test runner tự tìm. `assertEqual` so sánh kết quả và kỳ vọng; `assertRaises` kiểm tra hành vi lỗi. Test tốt có thể đọc như đặc tả nhỏ. Nội dung lỗi cụ thể chỉ cần so sánh khi đó là giao ước quan trọng; nếu không, loại lỗi có thể đủ.

## Kiểm tra cơ bản trong JavaScript

Node.js có `node:assert/strict` tích hợp. Ví dụ tối giản:

```javascript
const assert = require("node:assert/strict");

function totalWithBoxes(cakeTotal, boxes) {
  if (!Number.isSafeInteger(cakeTotal) || cakeTotal < 0) {
    throw new Error("cakeTotal không hợp lệ");
  }
  if (!Number.isSafeInteger(boxes) || boxes < 0 || boxes > 3) {
    throw new Error("boxes phải từ 0 đến 3");
  }
  return cakeTotal + boxes * 15000;
}

assert.equal(totalWithBoxes(150000, 2), 180000);
assert.throws(() => totalWithBoxes(1000, 4), /boxes/);
console.log("Tất cả kiểm tra đã qua");
```

Lưu `test_total.js` rồi chạy `node test_total.js`. Với dự án lớn, có thể dùng test runner được dự án chọn; đừng tự thêm phụ thuộc nếu hướng dẫn repo chưa yêu cầu. Một test runner đưa ra báo cáo tốt hơn, nhưng ý tưởng vẫn là sắp xếp rõ ràng: chuẩn bị dữ liệu, gọi hành vi, so kết quả.

## Ba mức thường gặp

**Unit test** kiểm tra một đơn vị nhỏ, thường là hàm, với phụ thuộc được giữ đơn giản. **Integration test** xác nhận nhiều phần phối hợp, ví dụ hàm đọc một tệp JSON rồi chuyển dữ liệu cho hàm tính. **End-to-end test** mô phỏng đường đi người dùng rộng hơn, như nhập dữ liệu trên trang rồi thấy kết quả. Mỗi mức có độ tin cậy và chi phí khác nhau: test nhỏ thường nhanh và khoanh vùng lỗi tốt; test rộng bao phủ tích hợp nhưng có thể chậm và mong manh.

Người mới có thể bắt đầu với unit test cho công thức và xác thực; thêm test tích hợp khi có rủi ro ở tệp, mạng, cơ sở dữ liệu hoặc giao diện. Không phải mọi hàm cần cùng số lượng test. Ưu tiên logic quan trọng, thay đổi thường xuyên, có điều kiện biên hoặc tác động lớn khi sai. Nếu một dòng chỉ chuyển tiếp không có logic, một test chuyên biệt có thể tốn hơn lợi ích.

## Phân vùng đầu vào và biên

Phân vùng tương đương gom các đầu vào mà ta mong đợi chương trình xử lý giống nhau: giỏ hàng âm, dưới ngưỡng, từ ngưỡng trở lên; khoảng cách không dương, hợp lệ, vượt mức; số nguyên, số thực, chuỗi. Chọn ít nhất một đại diện mỗi nhóm. Kiểm tra biên tập trung quanh điểm chuyển trạng thái: 299.999, 300.000, 300.001. Đừng quên giá trị rỗng, 0, `None`/`null`, số rất lớn và định dạng sai nếu chúng có thể xuất hiện.

Với hai đầu vào có nhiều nhóm, số kết hợp tăng nhanh. Không nhất thiết kiểm tra mọi tổ hợp; chọn tổ hợp dựa trên cách biến ảnh hưởng lẫn nhau. Ví dụ khoảng cách 31 km có thể bị từ chối trước khi kiểm tra miễn phí, nhưng nếu thứ tự điều kiện là một giao ước, ghi rõ. Tách test theo hành vi giúp mỗi lỗi chỉ ra câu hỏi cụ thể thay vì một ca khổng lồ nhiều điều kiện.

## Bài tập thực hành

Hàm giả định `order_total(cake_vnd, boxes)` tính tiền bánh, cộng 15.000 đồng mỗi hộp, số hộp 0–3. Phí giao 10.000 đồng nếu tiền bánh dưới 200.000, miễn phí nếu tiền bánh từ 200.000; ngưỡng xét trên tiền bánh, không tính hộp. Viết ít nhất bốn ca kiểm thử gồm biên và lỗi, mô tả kỳ vọng, sau đó đưa ra lời giải Python unittest hoàn chỉnh. Số liệu chỉ dành cho bài tập.

### Lời giải chi tiết

Ta cần kiểm tra trường hợp thường, ngưỡng ngay dưới, đúng ngưỡng, tối đa hộp, hộp không hợp lệ và tiền âm. Để tránh trùng, test có thể kiểm tra mỗi hành vi có ý nghĩa rõ. Hàm và test mẫu:

```python
import unittest

def order_total(cake_vnd, boxes):
    if not isinstance(cake_vnd, int) or isinstance(cake_vnd, bool) or cake_vnd < 0:
        raise ValueError("Tiền bánh phải là số nguyên không âm")
    if not isinstance(boxes, int) or isinstance(boxes, bool) or not 0 <= boxes <= 3:
        raise ValueError("Số hộp phải từ 0 đến 3")
    delivery = 10_000 if cake_vnd < 200_000 else 0
    return cake_vnd + boxes * 15_000 + delivery

class OrderTotalTests(unittest.TestCase):
    def test_below_threshold_includes_delivery(self):
        self.assertEqual(order_total(150_000, 2), 190_000)

    def test_threshold_is_free(self):
        self.assertEqual(order_total(200_000, 1), 215_000)

    def test_max_boxes_allowed(self):
        self.assertEqual(order_total(200_000, 3), 245_000)

    def test_rejects_four_boxes(self):
        with self.assertRaises(ValueError):
            order_total(100_000, 4)

    def test_rejects_negative_cake_total(self):
        with self.assertRaises(ValueError):
            order_total(-1, 0)

if __name__ == "__main__":
    unittest.main()
```

Ở ca thứ nhất: 150.000 + 30.000 + 10.000 = 190.000. Đúng ngưỡng: 200.000 + 15.000, không cộng giao. Ca cuối có ba hộp: 200.000 + 45.000 = 245.000. Những kết quả thể hiện rõ thứ tự quy tắc. Nếu yêu cầu lại nói ngưỡng dựa trên tổng sau khi cộng hộp, cần sửa hàm và kỳ vọng; test cũ sẽ giúp nhìn thấy thay đổi hành vi.

## Cách đọc lỗi test

Khi một test thất bại, đọc tên test trước, sau đó xem expected và actual, rồi tái hiện ca đó bằng lời. Hỏi lỗi ở dữ liệu setup, giả định, hàm hay test? Một test đỏ không tự động có nghĩa mã sai; có thể kỳ vọng lỗi thời. Nhưng đừng sửa expected chỉ để test xanh trước khi xác nhận đặc tả. Sau khi sửa, chạy đúng test đó và toàn bộ bộ test để kiểm tra hồi quy.

Test có thể bất ổn nếu phụ thuộc đồng hồ, mạng, thứ tự ngẫu nhiên, đường dẫn tuyệt đối hoặc dữ liệu ngoài. Giữ test hàm tính đơn giản và đưa phụ thuộc biến đổi thành tham số hoặc tách lớp tương tác. Nếu test cần gọi API thật, cân nhắc giả lập hoặc dùng môi trường kiểm thử được cho phép; không gửi thông tin riêng tư hay tạo chi phí ngoài ý muốn.

## Lỗi thường gặp và cách sửa

- **Chỉ kiểm tra đầu ra nhìn bằng mắt:** lưu kiểm tra thành test có thể chạy lại; ghi rõ ca và kỳ vọng.
- **Chỉ có test “happy path”:** thêm giá trị biên và sai kiểu/miền theo rủi ro.
- **Test phụ thuộc implementation:** kiểm tra kết quả/contract, không bắt buộc một cấu trúc nội bộ nếu có thể thay thế tương đương.
- **Đổi expected để làm test qua:** trước hết đối chiếu yêu cầu và phép tính tay; sửa kỳ vọng chỉ khi hành vi mong đợi đã đổi.
- **Một test khổng lồ kiểm tra tất cả:** chia test theo câu hỏi để tên lỗi giúp khoanh vùng.
- **Tên test mơ hồ:** đặt tên hành vi như `test_threshold_is_free`.
- **Bỏ qua kiểm tra toàn bộ sau một test xanh:** thay đổi một hàm có thể ảnh hưởng chỗ khác; chạy toàn bộ theo quy trình.
- **Test sai dữ liệu thật:** dùng dữ liệu tổng hợp, không đưa mật khẩu, token hoặc thông tin khách hàng vào fixture.

## Checklist test

- [ ] Hành vi quan trọng có ví dụ kỳ vọng rõ.
- [ ] Có đại diện các nhóm đầu vào và điểm biên.
- [ ] Hành vi lỗi được kiểm tra, không chỉ kết quả thành công.
- [ ] Tên test cho biết điều gì đang được xác minh.
- [ ] Test nhanh, lặp lại được và không phụ thuộc mạng ngoài nếu không cần.
- [ ] Kết quả có thể tính tay hoặc truy ngược về quy tắc.
- [ ] Khi đổi quy tắc, cập nhật đặc tả và test có chủ đích.
- [ ] Tôi chạy test mới và bộ test hiện có.

Bắt đầu với một test duy nhất cho hàm bạn hiểu. Khi gặp lỗi mới, cân nhắc thêm một test hồi quy thể hiện tình huống đó. Nhờ vậy bộ kiểm thử phát triển theo những bài học thật, thay vì trở thành danh sách dài không ai biết nó đang bảo vệ hành vi nào.
