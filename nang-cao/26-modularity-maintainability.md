# 26. Modularity và maintainability: chia chương trình để đổi một phần không làm vỡ phần khác

## Mục tiêu

Modularity (tính mô-đun) là tổ chức chương trình thành các phần có trách nhiệm, giao diện và phụ thuộc tương đối rõ. Maintainability (khả năng bảo trì) là mức độ một người có thể hiểu, sửa, kiểm tra và vận hành chương trình trong tương lai với chi phí hợp lý. Chương này nối tiếp các hàm cơ bản trong repo, đưa ra quy trình refactor an toàn, cách đặt tên và quyết định khi nào nên tách module. Các con số, quy tắc kinh doanh minh họa đều được ghi là giả định.

## Vì sao mã chạy chưa chắc dễ bảo trì?

Một tệp duy nhất chứa nhập dữ liệu, kiểm tra, tính toán, đọc file, in báo cáo có thể chạy tốt ở phiên bản đầu. Khi quy tắc đổi, ta phải dò nhiều nơi, và một thay đổi có thể ảnh hưởng phần không liên quan. Chia chương trình thành nhiều tệp không tự làm nó có mô-đun; nếu mỗi hàm gọi vòng quanh nhau, có biến toàn cục khó đoán và tên mơ hồ, ta chỉ biến một tệp khó đọc thành nhiều tệp khó tìm.

Mô-đun tốt giảm sự phụ thuộc không cần thiết, gom phần thay đổi cùng nhau và bộc lộ hợp đồng của từng phần. Ví dụ một công cụ sổ chi tiêu giả định cho sinh viên ở Huế có thể chia thành: phần nhận dữ liệu, phần xác thực giao dịch, phần tính tổng theo danh mục, phần đọc/ghi JSON và phần in báo cáo. Đây là dự án học tập, không nhằm thay thế dịch vụ tài chính hay tư vấn quản lý tiền. Nếu đổi cách hiển thị số tiền, ta muốn sửa báo cáo chứ không sửa phép cộng; nếu đổi định dạng tệp, ta muốn không viết lại logic tổng hợp.

## Ba nguyên tắc thực hành

**Trách nhiệm rõ:** mỗi module hoặc hàm có thể giải thích bằng một câu. `validate_expense` xác nhận giao dịch; `total_by_category` cộng theo nhóm. Nếu tên hàm cần từ “và” hoặc “sau đó”, có thể nó đang làm quá nhiều việc.

**Giao diện nhỏ:** phần khác cần biết ít chi tiết. Hàm tính tổng nhận danh sách giao dịch hợp lệ và trả về dict; nó không tự đọc đường dẫn cố định hay hỏi input. Giao diện nhỏ giúp thay thế cách nhập mà không ảnh hưởng tính toán.

**Phụ thuộc một chiều khi có thể:** lớp báo cáo có thể gọi hàm tổng hợp, còn hàm tổng hợp không nên gọi ngược giao diện terminal. Nếu hai module gọi qua lại, có thể tách phần dữ liệu chung hoặc thiết kế luồng một chiều.

| Câu hỏi | Dấu hiệu phân tách phù hợp | Cảnh báo |
|---|---|---|
| Phần nào thay đổi vì lý do khác nhau? | quy tắc nghiệp vụ riêng với I/O | đừng tách mỗi dòng thành tệp |
| Phần nào có thể kiểm tra độc lập? | hàm thuần, module xác thực | test bị buộc phải chạy toàn ứng dụng |
| Dữ liệu đi qua ranh giới nào? | tham số/giá trị trả rõ | biến toàn cục ẩn phụ thuộc |
| Ai gọi ai? | chiều phụ thuộc nhất quán | import vòng gây khó khởi tạo |

## Ví dụ một hàm quá nhiều trách nhiệm

```python
import json

def report(path):
    with open(path, encoding="utf-8") as file:
        expenses = json.load(file)
    totals = {}
    for item in expenses:
        category = item["category"]
        totals[category] = totals.get(category, 0) + item["amount_vnd"]
    for category, amount in totals.items():
        print(category, f"{amount:,} đ")
```

Hàm này mở tệp, giả định dữ liệu hợp lệ, nhóm tiền và định dạng/in. Nếu khóa thiếu, lỗi xuất hiện giữa tính toán; nếu muốn dùng giao diện web, `print` không phù hợp; nếu test, phải chuẩn bị tệp. Refactor từng bước để giữ hành vi: tách hàm tính thuần, tách định dạng, giữ hàm điều phối đọc tệp. Ta vẫn có thể giữ tất cả trong một tệp lúc mới học; mục tiêu là trách nhiệm rõ trước khi tách file.

```python
def totals_by_category(expenses):
    totals = {}
    for item in expenses:
        category = item["category"]
        totals[category] = totals.get(category, 0) + item["amount_vnd"]
    return totals

def format_totals(totals):
    return [f"{category}: {amount:,} đ" for category, amount in totals.items()]

def load_expenses(path):
    import json
    with open(path, encoding="utf-8") as file:
        return json.load(file)
```

Hàm `totals_by_category` có thể kiểm tra mà không truy cập hệ thống tệp. Ở bản thật, cần xác thực cấu trúc trước khi dùng khóa; đây là minh họa cách chia trách nhiệm, không phải thiết kế lưu trữ an toàn hoàn chỉnh. Hàm `format_totals` trả danh sách chuỗi thay vì in ngay, giúp lớp khác quyết định hiển thị ở đâu.

## Tổ chức module Python và JavaScript

Trong Python, có thể đặt hàm tính toán ở `expenses.py`, phần terminal ở `app.py`, rồi import từ module. Giữ tên file không trùng module tích hợp như `json.py`, vì có thể che khuất thư viện chuẩn. Khi chạy ví dụ, đứng ở đúng thư mục và dùng `python3 app.py`; import tương đối có quy ước riêng trong package nên theo cách dự án hiện hữu.

```python
# expenses.py
def totals_by_category(expenses):
    totals = {}
    for item in expenses:
        category = item["category"]
        totals[category] = totals.get(category, 0) + item["amount_vnd"]
    return totals
```

```python
# app.py
from expenses import totals_by_category

sample = [
    {"category": "đi lại", "amount_vnd": 20_000},
    {"category": "ăn uống", "amount_vnd": 35_000},
    {"category": "đi lại", "amount_vnd": 10_000},
]
print(totals_by_category(sample))
```

JavaScript có thể dùng module ES:

```javascript
// expenses.js
export function totalsByCategory(expenses) {
  const totals = new Map();
  for (const item of expenses) {
    totals.set(item.category, (totals.get(item.category) ?? 0) + item.amountVnd);
  }
  return totals;
}
```

Cách chạy import tùy cấu hình Node.js (chẳng hạn `type: module` trong `package.json`) hoặc dùng cú pháp CommonJS theo dự án. Đừng trộn hai kiểu import tùy tiện; xem file cấu hình và các module hiện hữu trước. Nguyên tắc chung: export chức năng có chủ đích, import đúng nơi dùng và không tạo side effect lớn ngay khi module được tải.

## Refactor an toàn theo từng bước

Refactor thay đổi cấu trúc mà giữ nguyên hành vi quan sát được. Trước tiên, ghi một ví dụ đầu ra hiện tại hoặc tạo test. Sau đó thực hiện một thay đổi nhỏ, như trích một hàm, chạy test, xem diff. Kế tiếp tách hàm khác, test lại. Nếu thay đổi cấu trúc lẫn quy tắc nghiệp vụ cùng lúc, khó biết lỗi do đâu. Khi buộc phải đổi hành vi, nêu rõ phần đó riêng.

Đặt tên theo khái niệm trong miền bài toán: `amount_vnd`, `category`, `transaction_date`; tránh tên chung `data`, `thing`, `do_work`. Tên không cần dài nếu ngữ cảnh đã rõ, nhưng không nên viết tắt riêng tư. Hằng số cho những quy tắc có tên như `MAX_GIFT_BOXES` giúp giảm giá trị rải rác. Comment nên giải thích vì sao có lựa chọn, không lặp lại câu lệnh như “cộng tiền vào tổng”.

Dữ liệu có hình dạng thống nhất giảm điều kiện đặc biệt. Nếu mỗi giao dịch dùng cùng cấu trúc `{category, amount_vnd}`, ghi lại trường bắt buộc, kiểu và giới hạn. Không sửa trực tiếp danh sách đầu vào nếu người gọi có thể dùng lại; trả dữ liệu mới khi phù hợp hoặc nói rõ mutation. Trạng thái ẩn là nguyên nhân phổ biến làm test phụ thuộc thứ tự.

## Làm việc với giả định và sai sót

Trong ví dụ trên, ta giả định mỗi khoản có danh mục và số đồng không âm; thực tế giao dịch có thể cần hoàn tiền, ngày, tiền tệ khác, danh mục chưa xác định. Một module dễ bảo trì làm ranh giới hợp đồng rõ để biết điểm mở rộng. Đừng xây sẵn framework cho các trường hợp chưa có; ghi câu hỏi cần xác nhận và giữ code đủ đơn giản để thay đổi sau.

Có thể dùng README hoặc chú thích cấu trúc để giải thích cách chạy, dữ liệu mẫu, module nào chịu trách nhiệm và cách kiểm tra. Nếu một quyết định không rõ trong mã (ví dụ ngưỡng tính theo số tiền trước hay sau phí), ghi nó trong tài liệu hoặc test. Việc viết tài liệu không thay thế code dễ đọc, nhưng giảm sự phụ thuộc vào trí nhớ tác giả.

## Bài tập thực hành

Một chương trình giả định của câu lạc bộ ở Đà Lạt đọc danh sách vật dụng quyên góp có `item`, `quantity`, `unit_price_vnd`, rồi tính tổng giá trị. Hiện một hàm duy nhất đọc tệp JSON, tính tiền và in kết quả. Hãy đề xuất ba trách nhiệm, viết hàm thuần `total_value` có xác thực số lượng/đơn giá không âm, cho ví dụ tính tay và giải thích cách test nó mà không tạo tệp. Dữ liệu/giá trị chỉ là giả định cho bài tập, không phải số liệu về hoạt động từ thiện thực tế.

### Lời giải tham khảo

Tách `load_items(path)` cho I/O; `total_value(items)` cho kiểm tra/tính; `format_report(value)` hoặc lớp giao diện cho trình bày. Hàm tính không được tự mở file hoặc in. Ta cần quyết định cho phép quantity bằng 0 hay không; lời giải giả định quantity nguyên không âm, đơn giá nguyên không âm, và mỗi mục có khóa hợp lệ.

```python
def total_value(items):
    total = 0
    for item in items:
        quantity = item.get("quantity")
        unit_price = item.get("unit_price_vnd")
        if not isinstance(quantity, int) or isinstance(quantity, bool) or quantity < 0:
            raise ValueError("quantity phải là số nguyên không âm")
        if not isinstance(unit_price, int) or isinstance(unit_price, bool) or unit_price < 0:
            raise ValueError("unit_price_vnd phải là số nguyên không âm")
        total += quantity * unit_price
    return total

items = [
    {"item": "vở", "quantity": 10, "unit_price_vnd": 12_000},
    {"item": "bút", "quantity": 5, "unit_price_vnd": 4_000},
]
assert total_value(items) == 140_000
```

Tính tay: 10 × 12.000 + 5 × 4.000 = 140.000 đồng. Unit test chỉ cần truyền list Python, không cần đọc file. Thêm test list rỗng (kỳ vọng 0 theo giả định), số lượng -1 (lỗi), chuỗi giá (lỗi) và đơn giá 0. Nếu nghiệp vụ thật yêu cầu tiền hoàn, số lẻ hoặc đa tiền tệ, cần thay contract thay vì âm thầm nới kiểm tra.

## Lỗi thường gặp

- **Tách file vì nghe nói tệp lớn xấu:** tách theo lý do thay đổi và trách nhiệm, không theo số dòng cố định.
- **Một module chung chung:** `utils.py` dễ biến thành nơi mọi thứ bị ném vào. Đặt tên theo miền và chức năng.
- **Hàm vừa đọc vừa tính vừa in:** giữ I/O ở ranh giới, logic quan trọng có thể kiểm tra bằng tham số và giá trị trả.
- **Refactor đồng thời đổi quy tắc:** tạo test trước, thay đổi nhỏ, phân biệt refactor với feature.
- **Biến toàn cục thay đổi khắp nơi:** truyền dữ liệu rõ qua tham số, giới hạn mutation và ghi giao ước.
- **Tạo abstraction quá sớm:** một hàm đơn giản đủ dùng có thể tốt hơn khuôn mẫu tổng quát chưa cần.
- **Comment thay thế tên tốt:** đổi tên biến/hàm rõ nghĩa, để comment bổ sung lý do và giả định.
- **Không viết cách chạy:** người dùng không thể tái hiện môi trường; ghi lệnh cần thiết theo repo.

## Checklist maintainability

- [ ] Mỗi hàm/module có trách nhiệm có thể mô tả trong một câu.
- [ ] Tính toán quan trọng tách khỏi tệp, terminal hoặc giao diện khi phù hợp.
- [ ] Tham số và giá trị trả tạo contract dễ hiểu.
- [ ] Tên thể hiện miền và đơn vị; quy tắc quan trọng đặt ở nơi rõ.
- [ ] Phụ thuộc đi theo chiều dễ lần theo, không import vòng không cần.
- [ ] Refactor có test hoặc ví dụ bảo vệ hành vi.
- [ ] Lỗi đầu vào được phát hiện ở ranh giới thích hợp.
- [ ] Có hướng dẫn chạy, dữ liệu giả định và cách kiểm tra.
- [ ] Giải pháp giữ đơn giản, không thiết kế trước cho yêu cầu chưa có.

Khả năng bảo trì là lựa chọn tích lũy. Tên chính xác, hàm ngắn có mục tiêu, test, diff dễ đọc và tài liệu đúng chỗ giúp người kế tiếp thay đổi an toàn. Kể cả khi người kế tiếp là bạn sau vài tháng, việc ghi rõ giả định và cách chạy sẽ tiết kiệm đáng kể thời gian tìm lại bối cảnh.
