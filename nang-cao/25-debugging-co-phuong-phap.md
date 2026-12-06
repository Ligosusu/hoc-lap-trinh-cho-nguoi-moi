# 25. Debugging có phương pháp: biến lỗi thành câu hỏi có thể kiểm tra

## Mục tiêu

Debugging (gỡ lỗi) không phải đoán rồi sửa liên tục, cũng không phải bằng chứng rằng bạn không giỏi lập trình. Đây là quy trình thu thập bằng chứng để giải thích vì sao hành vi thực tế khác kỳ vọng. Chương này áp dụng cho Python và JavaScript, từ đọc traceback/console đến thu nhỏ ca tái hiện, dùng log hoặc debugger, kiểm tra giả thuyết và xác nhận rằng sửa lỗi không gây lỗi mới.

## Kỳ vọng, thực tế, khoảng cách

Bắt đầu bằng một câu có thể kiểm tra: “Với 2,2 km và giỏ hàng 120.000 đồng, hàm phải trả 24.000 nhưng trả 20.000.” Đây tốt hơn “phí giao sai”. Cần ghi ba điều: đầu vào chính xác, kết quả mong đợi, kết quả thực tế. Nếu lỗi chỉ xuất hiện đôi khi, ghi cả các bước, thời gian, phiên bản, hệ điều hành hoặc trạng thái cần thiết, nhưng không thu thập bí mật hoặc thông tin cá nhân không cần thiết.

Ví dụ minh họa giả định một bài tập tính phí giao cho tiệm bánh ở Đà Nẵng: phí mở đơn 12.000 đồng, mỗi km đã làm tròn lên là 4.000 đồng; quãng đường lớn hơn 0 và không quá 30 km. Những số liệu này hoàn toàn giả định để thực hành, không phải biểu phí thực tế. Đầu vào 2,2 km, giỏ hàng 120.000 đồng phải cho 12.000 + 3 × 4.000 = 24.000. Nếu chương trình in 20.000, ta có khoảng cách cụ thể giữa điều mong đợi và thực tế để điều tra.

| Quan sát | Giá trị minh họa | Vai trò khi gỡ lỗi |
|---|---:|---|
| Khoảng cách nhập | 2,2 km | đầu vào tái hiện được |
| Số km cần tính | 3 km | kết quả của quy tắc làm tròn lên |
| Kết quả mong đợi | 24.000 đồng | phép tính tay theo giả định |
| Kết quả thực tế sai | 20.000 đồng | chênh lệch cần giải thích |

Ghi bảng nhỏ như vậy làm cho trao đổi trong nhóm cụ thể hơn: mọi người có thể kiểm tra đầu vào và phép tính thay vì tranh luận bằng cụm “chắc là tính sai”.

## Quy trình sáu bước

1. **Tái hiện:** tìm các bước nhỏ nhất khiến lỗi xảy ra. Nếu có thể, dùng cùng một đầu vào mỗi lần.
2. **Quan sát:** đọc thông báo từ dưới lên hoặc xem console; ghi vị trí, biến, kiểu và giá trị liên quan.
3. **Đặt giả thuyết:** phát biểu một nguyên nhân có thể sai: “`round` làm tròn 2,2 xuống 2 nên thiếu 4.000.”
4. **Thiết kế phép kiểm tra:** xem giá trị trung gian, thử đầu vào 2,01, hoặc dùng `ceil`.
5. **Sửa nguyên nhân, không che triệu chứng:** đổi quy tắc làm tròn nếu đặc tả nói làm tròn lên; không cộng thêm 4.000 cho riêng một ví dụ.
6. **Xác nhận:** chạy lại ca lỗi, ca lân cận và toàn bộ test liên quan; đọc diff và ghi chú điều đã học.

Mỗi bước giúp giảm phạm vi. Nếu sửa nhiều thứ cùng lúc, ta không biết phần nào giải quyết vấn đề. Một thay đổi có chủ đích tạo cơ hội học cơ chế thực sự. Khi giả thuyết sai, đó vẫn là tiến bộ: đã loại được một nguyên nhân bằng bằng chứng.

## Đọc thông báo lỗi và traceback

Traceback Python thường liệt kê các lời gọi, dòng lỗi và loại ngoại lệ. Đọc từ cuối lên để thấy loại lỗi và thông điệp, sau đó tìm dòng trong mã của bạn đầu tiên xuất hiện gần cuối. Một `TypeError` cho biết thao tác không phù hợp kiểu; `KeyError` thường cho biết khóa không có; `IndexError` có thể báo chỉ số ngoài miền. Dòng được nêu thường là nơi lỗi bộc lộ, không nhất thiết là nơi dữ liệu sai được tạo ra.

JavaScript trong Node thường in tên lỗi và stack; trên trình duyệt có thể xem Developer Tools → Console và Sources. Nếu gặp `Cannot read properties of undefined`, hãy truy ngược vì sao biến thành `undefined`, thay vì chỉ thêm `?.` ở mọi nơi để ẩn lỗi. Nếu không có lỗi nhưng kết quả sai, đó là lỗi logic; cần so sánh giá trị trung gian với phép tính mong đợi.

## Ví dụ sai và sửa có căn cứ

```python
import math

def fee_wrong(distance_km):
    return 12_000 + round(distance_km) * 4_000

def fee_correct(distance_km):
    if distance_km <= 0 or distance_km > 30:
        raise ValueError("Khoảng cách phải thuộc (0, 30]")
    return 12_000 + math.ceil(distance_km) * 4_000

print(fee_wrong(2.2))     # 20000: chỉ tính 2 km
print(fee_correct(2.2))   # 24000: bao phủ đủ 3 km
```

Không nên dừng ở việc nhìn thấy `round` khác `ceil`; cần đối chiếu đặc tả. Nếu quy tắc là làm tròn đến kilomet gần nhất, `round` có thể đúng về mặt khái niệm (dù cần xem cách xử lý nửa đơn vị); nếu quy tắc là tính từng kilomet đã bắt đầu thì cần `ceil`. Debugging tốt tìm ra sự khác biệt giữa quy tắc mong muốn và quy tắc mã hóa.

Trong JavaScript cũng có thể quan sát từng bước:

```javascript
function fee(distanceKm) {
  const billedKm = Math.ceil(distanceKm);
  const base = 12000;
  const perKm = 4000;
  console.log({ distanceKm, billedKm, base, perKm });
  return base + billedKm * perKm;
}
console.log(fee(2.2));
```

Log chỉ hữu ích khi có câu hỏi. Đặt một log ở ranh giới dữ liệu hoặc trước phép tính liên quan; tránh in mọi biến ở mọi bước. Sau điều tra, bỏ log tạm hoặc chuyển sang logging có cấu trúc phù hợp. Không ghi mật khẩu, token, mã xác thực hay thông tin cá nhân. Khi chia sẻ log, xóa dữ liệu nhạy cảm trước.

## In ra, breakpoint và thu nhỏ ca tái hiện

`print()`/`console.log()` có ưu điểm đơn giản; chèn giá trị, chạy lại, so với tính tay. Nhưng khi nhiều nhánh, log trở nên nhiễu và thường thiếu ngữ cảnh. Debugger cho phép tạm dừng tại breakpoint, chạy từng bước, xem biến và call stack. Trong VS Code hay IDE khác, giao diện khác nhau nhưng khái niệm chung: chọn tệp và dòng, chạy debug, quan sát, bước qua hoặc vào hàm. Nếu chưa quen IDE, một phép in giá trị có chủ đích vẫn hợp lệ.

Thu nhỏ ca tái hiện là kỹ năng quan trọng. Nếu lỗi xảy ra với tệp gồm 500 bản ghi, thử lấy bản ghi tối thiểu vẫn tạo lỗi. Nếu liên quan biểu mẫu, bỏ các trường không ảnh hưởng. Một ca nhỏ giúp dễ nhận thấy mối quan hệ nguyên nhân-kết quả và thường trở thành test hồi quy sau khi sửa. Không cần gửi toàn bộ dữ liệu khách hàng cho người giúp gỡ lỗi; tạo dữ liệu tổng hợp có cùng cấu trúc.

## Phân biệt nơi tạo lỗi và nơi lộ lỗi

Một hàm nhận `None`/`null` có thể thất bại ở phép cộng, nhưng nguyên nhân gốc là chỗ đọc tệp trả về giá trị thiếu hoặc nơi người gọi không truyền tham số. Hãy lần theo dữ liệu: nó xuất phát từ đâu, đổi kiểu ở đâu, điều kiện nào bỏ qua xác thực? Bổ sung kiểm tra tại ranh giới phù hợp, không rải điều kiện phòng thủ trùng lặp ở tất cả hàm.

Nếu lỗi không thể tái hiện nhất quán, ghi lại trạng thái môi trường: phiên bản runtime, lệnh chạy, thư mục hiện tại, dữ liệu đầu vào, thứ tự thao tác. Kiểm tra xem chương trình có đọc tệp tương đối với thư mục chạy hay không, có phụ thuộc trạng thái trước đó không, và có dùng dữ liệu không xác định như thời gian hiện tại. Môi trường khác nhau là nguyên nhân thường gặp của “máy tôi chạy được”.

## Bài tập thực hành

Một bài tập sổ chi tiêu giả định ở TP.HCM cho rằng khi nhập số tiền `"25000"`, tổng chi tiêu vẫn tăng đúng 25.000 đồng, nhưng chương trình Python báo `TypeError`. Hàm hiện tại là `def add_expense(total, amount): return total + amount`. Hãy nêu kỳ vọng/thực tế, đưa ra giả thuyết, viết cách tái hiện tối thiểu, giải thích lựa chọn chuyển đổi và viết phiên bản an toàn hơn cùng các kiểm tra phù hợp. Dữ liệu chỉ là ví dụ học tập.

### Lời giải chi tiết

Kỳ vọng: thêm 25.000 đồng vào tổng số nguyên. Thực tế: phép cộng giữa `int` và `str` gây lỗi. Giả thuyết: dữ liệu từ `input()` là chuỗi và hàm đang giả định đã chuyển kiểu. Ca tái hiện nhỏ:

```python
print(add_expense(100_000, "25000"))
```

Không nên dùng `int(amount)` một cách im lặng trong mọi tầng. Ta cần quyết định hàm nhận số nguyên đã xác thực, còn lớp nhập liệu chuyển chuỗi; hoặc hàm chịu trách nhiệm chuyển đổi và báo lỗi có nghĩa. Lời giải ở đây xác thực tại hàm và nêu rõ contract: nhận tổng không âm và số tiền nguyên dương; đầu vào chuỗi có thể đổi nếu chỉ gồm chữ số.

```python
def add_expense(total, amount):
    if isinstance(amount, str):
        text = amount.strip()
        if not text.isdigit():
            raise ValueError("Số tiền cần là số nguyên dương")
        amount = int(text)
    if not isinstance(total, int) or isinstance(total, bool) or total < 0:
        raise ValueError("Tổng phải là số nguyên không âm")
    if not isinstance(amount, int) or isinstance(amount, bool) or amount <= 0:
        raise ValueError("Khoản chi phải là số nguyên dương")
    return total + amount

assert add_expense(100_000, "25000") == 125_000
```

Nên thử chuỗi rỗng, ký tự lạ, số 0, số âm, số thực và chuỗi có ký tự. Nếu cần hỗ trợ dấu phân cách hàng nghìn như `25.000`, cần thống nhất định dạng đầu vào và viết parser cụ thể; không xóa dấu tùy tiện vì `25,50` có thể mang ý nghĩa số thập phân trong một định dạng khác. Khi áp dụng thực tế, tách giao diện nhập và phép toán số nguyên để lỗi được hiển thị rõ cho người dùng.

## Lỗi thường gặp và cách khắc phục

- **Đọc lỗi như lời phán:** trích đúng thông điệp và dòng, xác định kiểu dữ liệu thực tế; thử một ví dụ nhỏ.
- **Sửa ngay dòng đang báo mà không truy nguồn dữ liệu:** theo dấu biến qua các hàm và ranh giới đọc/nhập.
- **Thay nhiều thứ trong một lượt:** mỗi giả thuyết một phép kiểm tra và sửa nhỏ; nếu không hiệu quả, quay về trạng thái đã lưu.
- **Thêm `try/except` hoặc `try/catch` để bỏ qua:** bắt lỗi chỉ khi có cách xử lý có ý nghĩa; không nuốt ngoại lệ khiến dữ liệu sai âm thầm.
- **In dữ liệu nhạy cảm ra log:** dùng dữ liệu tổng hợp, che bớt thông tin và không ghi bí mật.
- **Sửa xong chỉ thử một ví dụ:** kiểm tra ca tái hiện, biên cạnh và các test khác.
- **Đổ lỗi cho môi trường ngay:** ghi phiên bản, đường dẫn, câu lệnh và dữ liệu trước khi kết luận.
- **Log tạm còn lại trong bản gửi:** xem diff, xóa log nhiễu hoặc chuyển thành log có chủ đích.

## Checklist gỡ lỗi dùng ngay

- [ ] Tôi ghi đầu vào, kết quả mong đợi và kết quả thực tế.
- [ ] Tôi có ca tái hiện tối thiểu và dữ liệu an toàn.
- [ ] Tôi đọc traceback/console và xác định kiểu, giá trị, dòng liên quan.
- [ ] Mỗi giả thuyết có một cách xác minh.
- [ ] Sửa theo đặc tả, không vá riêng triệu chứng.
- [ ] Tôi kiểm tra lại ca lỗi và các ca lân cận.
- [ ] Log không chứa bí mật; log tạm đã được xem xét.
- [ ] Kinh nghiệm lỗi lặp lại được chuyển thành test hồi quy.

Một lỗi khó đôi khi cần người khác xem. Khi nhờ hỗ trợ, đưa mã tối thiểu, câu lệnh chạy, phiên bản runtime, đầu vào giả lập, thông báo lỗi nguyên văn đã loại thông tin riêng tư và những giả thuyết đã thử. Cách trình bày đó giúp người khác cùng điều tra, đồng thời giúp bạn nhận ra vấn đề rõ hơn.
