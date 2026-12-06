# 22. Cấu trúc dữ liệu và độ phức tạp: chọn cách lưu để thao tác thuận lợi

## Mục tiêu

Chương này mở rộng các kiểu dữ liệu đã gặp ở phần Python và JavaScript: list/array, tuple, set, dict/object và Map. Bạn sẽ học cách chọn cấu trúc theo thao tác thường dùng, ước lượng thời gian và bộ nhớ bằng ký hiệu Big O, so sánh bằng dữ liệu nhỏ, và tránh tối ưu dựa trên cảm giác. Ví dụ không cần thư viện ngoài.

## Cấu trúc dữ liệu là quyết định về thao tác

Cấu trúc dữ liệu là cách tổ chức các giá trị để truy cập, thêm, sửa hoặc loại bỏ chúng. Không tồn tại lựa chọn “tốt nhất” cho mọi trường hợp. Một danh sách sản phẩm giữ thứ tự hiển thị; một tập mã đơn không lặp; một ánh xạ mã sản phẩm sang đối tượng sản phẩm; một hàng đợi xử lý lần lượt có thể biểu diễn bằng các cấu trúc khác nhau. Câu hỏi hữu ích không phải “cấu trúc nào hiện đại hơn?” mà là “chương trình thường làm thao tác gì, trên bao nhiêu phần tử, với ràng buộc nào?”.

Bảng sau dùng mô tả Big O theo kỳ vọng thông thường của cấu trúc động trong Python/JavaScript. Chi tiết cài đặt có thể khác theo ngôn ngữ và phiên bản; Big O không phải cam kết thời gian chính xác. `n` là số phần tử trong cấu trúc.

| Nhu cầu | Cấu trúc gợi ý | Ví dụ thao tác | Chi phí thường gặp | Lưu ý |
|---|---|---|---|---|
| Giữ thứ tự, truy cập theo vị trí | list / array | lấy phần tử thứ i | truy cập O(1), tìm O(n) | chèn đầu có thể phải dịch phần tử |
| Kiểm tra có mã đã xuất hiện chưa | set | `code in codes` | trung bình O(1) | không dùng khi cần vị trí/thứ tự nghiệp vụ |
| Tra hồ sơ từ khóa | dict / Map | `by_id[id]` | trung bình O(1) | khóa phải xác định rõ, xử lý thiếu khóa |
| Giữ cặp khóa–giá trị | dict / Map | mã → trạng thái | trung bình O(1) | thứ tự không thay nghĩa nghiệp vụ |
| So sánh hai danh sách | hai vòng lặp | so từng cặp | O(n²) | có thể đổi sang set/dict |

“Trung bình O(1)” cho bảng băm không có nghĩa mọi thao tác luôn tốn đúng một bước. Va chạm, tái cấp phát và cách cài đặt ảnh hưởng hằng số; Big O mô tả xu hướng khi kích thước tăng. Nên dùng ký hiệu để so sánh hình dạng tăng trưởng, không để đoán mili giây trên máy cụ thể.

## Trực giác về Big O

Big O tập trung vào phần tăng nhanh nhất khi `n` tăng lớn. Nếu một thuật toán kiểm tra mỗi phần tử một lần, số công việc tăng tỷ lệ với n, thường viết O(n). Nếu mỗi phần tử so sánh với mọi phần tử khác, số cặp tăng gần n², thường viết O(n²). Nếu tìm bằng cách liên tục chia đôi vùng đã sắp xếp, ta có O(log n). Truy cập theo chỉ số trong mảng thường được coi O(1), tức không tăng theo số phần tử trong mô hình này.

| n phần tử | O(1) | O(n) | O(n²) | Ý nghĩa thực hành |
|---:|---:|---:|---:|---|
| 10 | 1 | 10 | 100 | khác biệt khó nhận ra |
| 100 | 1 | 100 | 10.000 | cặp lặp bắt đầu tăng rõ |
| 1.000 | 1 | 1.000 | 1.000.000 | xem xét thay thuật toán |
| 100.000 | 1 | 100.000 | 10.000.000.000 | vòng lặp lồng nhau có thể không phù hợp |

Các con số chỉ đếm phép toán theo mô hình đơn giản, không phải thời gian thực. Thực tế còn phụ thuộc thiết bị, dữ liệu, bộ nhớ đệm, I/O và hằng số ẩn. Một giải pháp O(n²) trên 20 phần tử có thể dễ hiểu và đủ tốt; một giải pháp O(n) nhưng khó đọc, lỗi, hoặc đo sai nhu cầu có thể tệ hơn. Đo và xác định giới hạn trước khi tối ưu.

## Ví dụ: ghép tên sản phẩm với giá

Giả sử một cửa hàng sách giả định tại Huế có danh sách 4.000 mã sản phẩm trong một ngày; đây là con số minh họa, không phải thống kê thị trường. Ta có một danh sách mã đã bán và cần biết mỗi mã có được tìm trong bảng giá hay không. Cách ngây thơ lặp qua toàn bộ bảng giá cho từng mặt hàng tạo nhiều phép so sánh.

```python
catalog = ["SACH-101", "SACH-205", "BUT-011"]
sold = ["BUT-011", "SACH-101"]

# Tìm tuần tự: với mỗi mã bán, quét catalog
for code in sold:
    found = code in catalog
    print(code, found)
```

Một phép `code in catalog` có thể kiểm tra từ đầu đến khi thấy hoặc hết danh sách, tức O(n) trong trường hợp xấu. Thực hiện với m mã bán, tổng độ phức tạp là O(mn). Nếu cần hỏi lặp đi lặp lại, tạo set từ danh mục rồi tra cứu:

```python
catalog_set = set(catalog)
for code in sold:
    print(code, code in catalog_set)
```

Tạo tập mất O(n) thời gian và bộ nhớ O(n); sau đó mỗi tra cứu thường O(1), nên m lần tra cứu có chi phí trung bình O(m). Tổng thể O(n + m). Nếu chỉ tra đúng một lần trên danh mục rất nhỏ, bước tạo set có thể không đáng. Nếu cần giá chứ không chỉ có/không, dùng dict:

```python
price_by_code = {"SACH-101": 45_000, "SACH-205": 62_000, "BUT-011": 8_000}
code = "BUT-011"
price = price_by_code.get(code)  # 8000; None nếu thiếu
```

Cấu trúc phù hợp vì câu hỏi nghiệp vụ là “từ mã, lấy giá”. Dùng `.get` hoặc kiểm tra khóa giúp xử lý mã chưa có rõ ràng. Không nên dùng chỉ số danh sách như `catalog[code]` nếu mã không phải số nguyên vị trí.

## Ví dụ JavaScript

```javascript
const codes = ["SACH-101", "SACH-205", "BUT-011"];
const sold = ["BUT-011", "SACH-101"];
const codeSet = new Set(codes);
for (const code of sold) {
  console.log(code, codeSet.has(code));
}

const priceByCode = new Map([
  ["SACH-101", 45000],
  ["SACH-205", 62000],
  ["BUT-011", 8000],
]);
console.log(priceByCode.get("BUT-011"));
```

`Set` phù hợp khi chỉ cần tính duy nhất hoặc thành viên; `Map` rõ ý nghĩa khi ánh xạ khóa sang giá trị. Một object thuần cũng thường dùng cho khóa chuỗi đơn giản. Chọn một cách nhất quán với quy ước dự án và hành vi cần có, không thay đổi kiểu chỉ vì tên gọi có vẻ “chuyên nghiệp”.

## Khi nào vòng lặp lồng nhau là vấn đề?

Giả sử danh sách mới và danh sách cũ mỗi bên có 2.000 mã. So từng mã mới với từng mã cũ tạo tối đa khoảng 4 triệu phép so sánh. Nếu dùng một tập để chứa mã cũ, ta duyệt danh sách cũ một lần để tạo tập và danh sách mới một lần để kiểm tra, tổng khoảng vài nghìn thao tác tra cứu trung bình. Cách thứ hai dùng thêm bộ nhớ và phải nghĩ về quy tắc trùng lặp, nhưng tăng tốt hơn khi danh sách lớn.

Có thể tối ưu bằng cách chuyển thao tác lặp lại thành tra cứu. Tuy vậy, trước hết xác định liệu danh sách có thực sự lớn đến mức ảnh hưởng. Nếu dữ liệu đến từ tệp/Internet, thời gian chờ I/O có thể lớn hơn tính toán. Đo bằng dữ liệu đại diện, giữ lại phép đo và chạy cùng bộ kiểm thử sau khi đổi thuật toán. Đừng suy luận rằng mọi vòng lặp lồng nhau đều xấu; có khi n luôn là 5 và giải pháp trực quan là hợp lý.

## Bài tập thực hành

Một ứng dụng giả định của câu lạc bộ đọc sách ở Hải Phòng có danh sách 1.500 mã thành viên và danh sách người đăng ký một buổi đọc sách. Chỉ cần xác định đăng ký nào là thành viên; không cần sắp xếp. Dữ liệu có thể lặp mã đăng ký. Hãy chọn cấu trúc, ước lượng độ phức tạp và viết Python trả về các mã đăng ký hợp lệ, giữ nguyên thứ tự và cả lần lặp như dữ liệu đầu vào. Số liệu chỉ là giả định học tập.

### Lời giải chi tiết

Tạo set mã thành viên để kiểm tra thành viên nhanh; duyệt danh sách đăng ký theo thứ tự ban đầu và đưa mã hợp lệ vào kết quả. Cách này giữ thứ tự và bản sao trong danh sách đăng ký, vì kết quả là list; tập chỉ dùng để tra cứu. Nếu có n mã thành viên và m lượt đăng ký, thời gian trung bình O(n + m), bộ nhớ phụ O(n + k), k là số mã hợp lệ kết quả.

```python
def valid_registrations(member_codes, registrations):
    members = set(member_codes)
    result = []
    for code in registrations:
        if code in members:
            result.append(code)
    return result

members = ["MB-01", "MB-02", "MB-03"]
registrations = ["MB-02", "KH-99", "MB-02", "MB-01"]
print(valid_registrations(members, registrations))
# ['MB-02', 'MB-02', 'MB-01']
```

Nếu yêu cầu thay đổi thành “mỗi thành viên chỉ xuất hiện một lần theo thứ tự đăng ký đầu tiên”, ta phải bổ sung set `seen` để lọc trùng. Không nên tự thêm hành vi đó khi đề chưa yêu cầu; giữ đúng dữ liệu lặp có thể quan trọng để phát hiện đăng ký gửi lại. Một phiên bản khác dùng vòng lặp lồng nhau cũng trả đúng trên ví dụ nhỏ, nhưng với nhiều dữ liệu sẽ tăng như O(nm).

## Lỗi thường gặp và cách khắc phục

- **Nói “O(1) luôn nhanh”:** O(1) mô tả tăng trưởng, không tính chi phí khởi tạo hay hằng số. Đo trong bối cảnh thật.
- **Dùng set rồi mất thứ tự hoặc số lần lặp:** set loại trùng theo mục đích. Giữ list riêng nếu thứ tự và bản sao thuộc nghiệp vụ.
- **Tạo cấu trúc phụ nhưng không tái sử dụng:** tạo set trước một truy vấn duy nhất có thể không đem lại lợi ích. Tính tổng chi phí tạo và dùng.
- **Đếm sai các vòng lặp:** hai vòng liên tiếp là O(n) + O(n), rút gọn thành O(n); hai vòng lồng nhau thường O(n²). Đọc quan hệ thực thi, không đếm số dòng.
- **Bỏ qua bộ nhớ:** dict/set thường đổi bộ nhớ lấy tra cứu nhanh. Trên tập dữ liệu rất lớn, cần xét giới hạn bộ nhớ.
- **Mã hóa giả định về khóa:** mã sản phẩm có thể là chuỗi có số 0 ở đầu. Không chuyển mã định danh thành số nếu không cần tính toán.
- **Tối ưu trước khi có chuẩn đúng:** lập ca kiểm thử trước, rồi mới thay cấu trúc. So sánh kết quả để chắc rằng đổi tốc độ không đổi ý nghĩa.

## Checklist chọn cấu trúc và độ phức tạp

- [ ] Câu hỏi chính là truy cập theo vị trí, kiểm tra thành viên, hay tra khóa?
- [ ] Thứ tự và phần tử trùng lặp có ý nghĩa không?
- [ ] N và M cỡ bao nhiêu, giới hạn tăng trưởng ra sao?
- [ ] Tôi đã nhận diện vòng lặp lồng nhau và thao tác tìm kiếm bên trong chưa?
- [ ] Phép tối ưu có thêm bộ nhớ hoặc chi phí khởi tạo nào?
- [ ] Tôi ghi rõ Big O là ước lượng, không phải thời gian chính xác.
- [ ] Có dữ liệu thử đại diện và kiểm tra kết quả trước/sau tối ưu.
- [ ] Cấu trúc mới làm ý định chương trình dễ đọc hơn.

Hãy dùng bảng nhu cầu để xem lại một chương trình đã viết: tìm nơi gọi `in` trên list trong vòng lặp, nơi tìm khóa nhiều lần, và nơi thứ tự bị mất khi đổi sang set. Ghi lại lý do chọn cấu trúc ngay cạnh thiết kế nếu lựa chọn không hiển nhiên. Đó là giải thích có ích cho người bảo trì hơn một câu “vì nhanh hơn” chưa đo đạc.
