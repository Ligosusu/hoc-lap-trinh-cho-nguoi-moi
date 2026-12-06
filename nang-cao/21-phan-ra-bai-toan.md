# 21. Phân rã bài toán: biến yêu cầu mơ hồ thành các bước kiểm chứng được

## Mục tiêu

Sau chương này, bạn có thể hỏi rõ yêu cầu, xác định dữ liệu vào/ra, tách một công việc thành thao tác nhỏ, viết thuật toán bằng lời hoặc giả mã, rồi mới chuyển thành Python hay JavaScript. Đây là kỹ năng dùng chung cho cả hai ngôn ngữ trong kho; các ví dụ chỉ dùng cú pháp nền tảng, không cần thư viện ngoài.

## Vì sao bắt đầu bằng phân rã?

Một câu như “làm chương trình tính tiền giao hàng cho cửa hàng ở Đà Nẵng” nghe đơn giản nhưng chưa phải đặc tả. Phí có theo quãng đường không? Có mức tối thiểu? Đơn vị kilomet hay mét? Ngày mưa có phụ thu không? Khuyến mãi áp dụng trước hay sau phí? Khi thiếu thông tin, người viết mã thường vô tình tự chọn một quy tắc rồi xây tiếp trên giả định đó. Kết quả có thể chạy rất tốt nhưng không đáp ứng điều người yêu cầu muốn.

Phân rã không có nghĩa là chia mọi việc thành thật nhiều hàm ngay lập tức. Ta giảm sự mơ hồ theo trình tự: xác định mục đích, ghi giả định, tìm đầu vào và đầu ra, nêu quy tắc, nhận diện trường hợp biên, tạo ví dụ kiểm tra, rồi chia quy trình thành các bước có thể đặt tên. Mỗi bước nên đủ nhỏ để giải thích trong một câu và đủ rõ để kiểm tra độc lập.

Ví dụ minh họa trong chương giả định một cửa hàng giả định ở Đà Nẵng tính 12.000 đồng phí mở đơn, cộng 4.000 đồng cho mỗi kilomet được làm tròn lên, miễn phí khi tổng hàng hóa từ 300.000 đồng trở lên. Đây chỉ là số liệu giả định để học cách thiết kế thuật toán, không phải bảng giá hay chính sách của đơn vị thật. Quy định giả định thêm: khoảng cách phải lớn hơn 0 và không quá 30 km; giá trị giỏ hàng không âm; không xét mã giảm giá.

| Đại lượng giả định | Giá trị | Ý nghĩa trong bài |
|---|---:|---|
| Phí mở đơn | 12.000 đồng | cộng khi đơn chưa đạt ngưỡng miễn phí |
| Đơn giá theo quãng đường | 4.000 đồng/km | áp dụng cho mỗi kilomet đã bắt đầu |
| Ngưỡng miễn phí | 300.000 đồng | xét trên tiền hàng trước phí giao |
| Khoảng cách hợp lệ | lớn hơn 0, tối đa 30 km | ngoài miền thì báo lỗi |

Bảng này ghi lại các giả định trước khi tính; nếu người yêu cầu thay đổi một giá trị, ta có thể cập nhật ca kiểm thử và hằng số tương ứng thay vì tìm một con số được chép rải rác trong nhiều biểu thức.

## Khung tư duy sáu câu hỏi

Trước khi viết mã, hãy trả lời sáu câu dưới đây trong ghi chú hoặc đề bài của chính mình.

1. **Ai cần kết quả và để làm gì?** Người dùng là thu ngân, khách hàng hay hệ thống khác? Mục đích quyết định cách trình bày và mức độ chính xác cần thiết.
2. **Đầu vào là gì, kiểu gì, đơn vị gì?** Ví dụ `distance_km` là số thực theo kilomet; `basket_vnd` là số nguyên đồng. Tránh biến tên chung như `x`, `n` khi ý nghĩa chưa rõ.
3. **Đầu ra là gì?** Một con số, một thông báo, hay cả số tiền lẫn lý do miễn phí? Xác định được đầu ra sẽ giúp chọn hàm và kiểm thử.
4. **Quy tắc nào đã biết, quy tắc nào còn giả định?** Ghi riêng để người đọc phân biệt dữ kiện được cung cấp với lựa chọn tạm thời.
5. **Điều gì có thể sai hoặc ở ranh giới?** Đầu vào rỗng, âm, sai kiểu, đúng ngưỡng 300.000, hoặc khoảng cách 0,1 km là các tình huống đáng xét.
6. **Có ví dụ nhỏ nào tính tay được?** Ví dụ 2,2 km được làm tròn lên thành 3 km; phí mở đơn cộng phí khoảng cách là 24.000 đồng. Nếu giỏ hàng 310.000 đồng thì theo giả định sẽ miễn phí giao.

## Từ yêu cầu đến thuật toán

Bước đầu, diễn đạt quy tắc bằng ngôn ngữ đời thường, không dùng chi tiết cú pháp: “Nếu giỏ hàng đạt ngưỡng thì phí bằng không; nếu không thì tính phí mở đơn cộng số kilomet nguyên tối thiểu bao phủ quãng đường nhân đơn giá.” Sau đó thay những cụm mơ hồ bằng định nghĩa. “Làm tròn lên” có nghĩa 2,01 km thành 3 km, không phải làm tròn gần nhất. Cần xem xét đơn vị tiền: lưu bằng đồng nguyên để tránh lỗi số thực trong những phép tiền tệ cơ bản.

Tiếp theo viết giả mã:

```text
nếu khoảng_cách không hợp lệ: báo lỗi
nếu giá_trị_giỏ không hợp lệ: báo lỗi
nếu giá_trị_giỏ >= 300000: phí = 0
ngược lại:
    số_km_tính_phí = làm_tròn_lên(khoảng_cách)
    phí = 12000 + số_km_tính_phí * 4000
trả về phí
```

Giả mã giúp tập trung vào logic thay vì cú pháp. Trước khi chuyển sang code, tự hỏi từng dòng có quy tắc rõ hay chưa. Đặc biệt, phép làm tròn lên cần biết thư viện hoặc cách cài đặt; quy tắc nghiệp vụ không nên bị giấu trong một biểu thức khó đọc.

## Ví dụ chạy được bằng Python

```python
import math

MIN_FEE = 12_000
PER_KM = 4_000
FREE_FROM = 300_000
MAX_DISTANCE = 30

def delivery_fee(distance_km, basket_vnd):
    if not isinstance(distance_km, (int, float)) or isinstance(distance_km, bool):
        raise ValueError("Khoảng cách phải là số")
    if distance_km <= 0 or distance_km > MAX_DISTANCE or not math.isfinite(distance_km):
        raise ValueError("Khoảng cách phải lớn hơn 0 và không quá 30 km")
    if not isinstance(basket_vnd, int) or isinstance(basket_vnd, bool):
        raise ValueError("Giá trị giỏ hàng phải là số nguyên đồng")
    if basket_vnd < 0:
        raise ValueError("Giá trị giỏ hàng không được âm")
    if basket_vnd >= FREE_FROM:
        return 0
    return MIN_FEE + math.ceil(distance_km) * PER_KM

print(delivery_fee(2.2, 120_000))  # 24.000
print(delivery_fee(2.2, 310_000)) # 0
```

Ta kiểm tra kiểu và miền giá trị trước khi áp dụng công thức. `bool` là lớp con của `int` trong Python, vì thế ví dụ loại trừ `True` riêng để không vô tình coi giá trị đúng/sai là số đồng. Hằng số viết hoa gom các giả định vào nơi dễ tìm. Dùng `return` làm cho kết quả có thể tái sử dụng, thay vì chỉ in ra màn hình. Trong một sản phẩm thật, lỗi đầu vào có thể được chuyển thành thông báo thân thiện ở lớp giao diện.

## Ví dụ JavaScript tương ứng

```javascript
const MIN_FEE = 12000;
const PER_KM = 4000;
const FREE_FROM = 300000;
const MAX_DISTANCE = 30;

function deliveryFee(distanceKm, basketVnd) {
  if (typeof distanceKm !== "number" || !Number.isFinite(distanceKm)) {
    throw new Error("Khoảng cách phải là số hữu hạn");
  }
  if (distanceKm <= 0 || distanceKm > MAX_DISTANCE) {
    throw new Error("Khoảng cách phải lớn hơn 0 và không quá 30 km");
  }
  if (!Number.isSafeInteger(basketVnd) || basketVnd < 0) {
    throw new Error("Giá trị giỏ hàng phải là số nguyên không âm");
  }
  if (basketVnd >= FREE_FROM) return 0;
  return MIN_FEE + Math.ceil(distanceKm) * PER_KM;
}

console.log(deliveryFee(2.2, 120000)); // 24000
```

Cách đặt tên camelCase theo thông lệ JavaScript; thuật toán vẫn giữ nguyên. Điều này cho thấy có thể tách tư duy giải quyết vấn đề khỏi ngôn ngữ cụ thể. Cần tránh dùng `parseInt` tùy tiện ở tầng hàm nghiệp vụ vì chuỗi sai như `"120abc"` có thể bị chuyển thành 120 mà không báo lỗi theo ý muốn. Chuyển đổi dữ liệu và xác thực phải được thiết kế có chủ ý.

## Chia quy trình thành các việc nhỏ

Một cách phân rã hữu ích là viết quy trình của cả chương trình ở mức cao: nhận dữ liệu từ người dùng; chuyển đổi và xác thực; tính phí; trình bày kết quả. Hàm tính phí không cần biết dữ liệu được nhập từ terminal, biểu mẫu web hay tệp JSON. Nhờ vậy, ta có thể thay giao diện mà vẫn giữ phép tính.

Có thể chia tiếp khi một phần có nhiều trách nhiệm. Nhưng không nên tạo hàm chỉ để đổi tên cho một dòng tầm thường nếu điều đó khiến người mới phải nhảy qua lại nhiều tệp. Mức phân rã tốt giúp người đọc trả lời được “bước này làm gì?” và “nếu thay quy tắc này, tôi sửa ở đâu?”. Nếu câu trả lời không rõ, hãy đặt tên lại, tách dữ liệu khỏi tính toán hoặc bổ sung ghi chú.

Viết bảng ca kiểm thử trước khi code là cách kiểm tra giả định. Ví dụ: khoảng cách 1 km, giỏ hàng dưới ngưỡng; khoảng cách 2,01 km; giỏ hàng đúng 300.000; khoảng cách 0; khoảng cách 30,01; giá trị giỏ hàng âm. Từng ca nên nêu đầu vào và kết quả kỳ vọng. Với đầu vào không hợp lệ, kết quả mong đợi là lỗi có thể hiểu được chứ không phải một con số bất ngờ.

## Bài tập thực hành

Một tiệm bánh giả định ở Cần Thơ muốn tính tổng đơn gồm giá bánh, hộp quà và phí giao. Giả định minh họa: một hộp quà giá 15.000 đồng; khách chọn tối đa ba hộp; phí giao cố định 10.000 đồng; đơn từ 200.000 đồng tiền bánh trở lên được miễn phí giao. Chưa xét thuế, mã giảm giá hay phí khác. Hãy mô tả đầu vào/đầu ra, nêu trường hợp biên, viết hàm Python trả về tổng phải trả và giải thích hai ca kiểm thử.

### Lời giải tham khảo

Đầu vào là `cake_total_vnd`, tổng tiền bánh nguyên đồng không âm; `gift_boxes`, số nguyên từ 0 đến 3. Đầu ra là tổng tiền gồm bánh, hộp và phí giao. Giả định cần nói rõ: mức miễn phí xét tiền bánh trước khi cộng hộp; phí giao không phụ thuộc khoảng cách. Ca biên gồm giỏ bánh 199.999 và 200.000 đồng, số hộp 0 và 3, số hộp -1 hoặc 4, tiền bánh âm và dữ liệu sai kiểu.

```python
GIFT_BOX_PRICE = 15_000
DELIVERY_FEE = 10_000
FREE_DELIVERY_FROM = 200_000

def order_total(cake_total_vnd, gift_boxes):
    if not isinstance(cake_total_vnd, int) or isinstance(cake_total_vnd, bool):
        raise ValueError("Tiền bánh phải là số nguyên đồng")
    if cake_total_vnd < 0:
        raise ValueError("Tiền bánh không được âm")
    if not isinstance(gift_boxes, int) or isinstance(gift_boxes, bool):
        raise ValueError("Số hộp phải là số nguyên")
    if gift_boxes < 0 or gift_boxes > 3:
        raise ValueError("Số hộp phải từ 0 đến 3")
    gift_total = gift_boxes * GIFT_BOX_PRICE
    delivery = 0 if cake_total_vnd >= FREE_DELIVERY_FROM else DELIVERY_FEE
    return cake_total_vnd + gift_total + delivery

print(order_total(150_000, 2))  # 190000
print(order_total(200_000, 1))  # 215000
```

Ca thứ nhất gồm 150.000 + 30.000 + 10.000 = 190.000. Ca thứ hai đạt ngưỡng miễn phí dựa trên tiền bánh, nên 200.000 + 15.000 = 215.000. Nếu chính sách miễn phí được tính trên tổng sau hộp, kết quả ở một số biên có thể khác; vì vậy nêu giả định là một phần của lời giải. Một đáp án tốt không chỉ đưa ra phép cộng mà còn bảo vệ được ý nghĩa của từng điều kiện.

## Lỗi thường gặp và cách khắc phục

- **Nhảy ngay vào code:** quay lại ghi đầu vào, đầu ra, quy tắc và ví dụ nhỏ. Một trang giả mã thường rẻ hơn nhiều lần sửa logic.
- **Giả định ngầm:** ghi rõ số liệu minh họa, đơn vị, cách làm tròn, thứ tự áp dụng miễn phí và giới hạn. Đánh dấu câu hỏi cần xác nhận thay vì đoán.
- **Một hàm làm tất cả:** tách thu thập dữ liệu, xác thực, tính toán và trình bày khi chúng có thể thay đổi độc lập. Bắt đầu bằng một hàm thuần tính toán thường dễ thử nhất.
- **Tên biến không mang nghĩa:** đổi `a`, `b`, `z` thành `distance_km`, `basket_vnd`, `delivery_fee`. Tên tốt làm giảm nhu cầu chú thích giải thích điều hiển nhiên.
- **Chỉ thử ca thuận lợi:** thêm giá trị đúng ngưỡng, rỗng, âm, quá lớn và sai kiểu. Đưa mỗi ca thành một dòng có kỳ vọng.
- **Trộn định dạng với nghiệp vụ:** hàm trả về số nguyên, một phần khác định dạng thành `24.000 ₫`. Định dạng hiển thị không nên làm thay đổi giá trị tính toán.
- **Sửa đề giữa chừng mà không cập nhật kiểm thử:** ghi thay đổi quy tắc và sửa cả ví dụ kỳ vọng. Kiểm thử là bản ghi hành vi được thống nhất, không phải vật trang trí.

## Checklist dùng ngay

- [ ] Tôi diễn đạt được mục tiêu trong một câu.
- [ ] Mỗi đầu vào có tên, kiểu, đơn vị và miền giá trị.
- [ ] Đầu ra và cách xử lý dữ liệu không hợp lệ đã rõ.
- [ ] Quy tắc đã cho được tách khỏi giả định minh họa.
- [ ] Có ví dụ tính tay, ca biên và kết quả kỳ vọng.
- [ ] Giả mã mô tả rõ thứ tự điều kiện và phép tính.
- [ ] Mỗi bước nhỏ có trách nhiệm và tên dễ hiểu.
- [ ] Code trả về kết quả để phần khác có thể kiểm tra.
- [ ] Tôi giải thích được vì sao kết quả đúng, không chỉ nói chương trình chạy.

Hãy lưu khung sáu câu hỏi và bảng ca kiểm thử này. Khi gặp một yêu cầu lớn hơn, áp dụng trước cho một phần nhỏ có thể hoàn thành trong một buổi. Phân rã tốt không xóa hết sự không chắc chắn; nó làm lộ rõ phần nào đã biết, phần nào cần hỏi và phần nào có thể kiểm chứng ngay.
