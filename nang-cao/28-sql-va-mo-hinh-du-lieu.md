# 28. SQL và mô hình hóa dữ liệu: biểu diễn sự thật có quan hệ

## Mục tiêu

Chương này giới thiệu mô hình dữ liệu quan hệ và SQL ở mức người mới: chuyển mô tả đời thường thành bảng, chọn khóa, thiết lập quan hệ và ràng buộc, truy vấn bằng `SELECT`, `JOIN`, `GROUP BY`, và cập nhật có chủ ý. Ta dùng SQLite làm cú pháp học tập vì có thể chạy cục bộ khi cài sẵn, nhưng phần lớn khái niệm áp dụng cho các hệ quản trị quan hệ khác. Câu lệnh thay đổi dữ liệu cần chạy trên bản thử nghiệm hoặc bản sao, không tùy tiện trên dữ liệu thật.

## Từ danh sách đến mô hình

Một cửa hàng sách giả định ở Huế cần ghi đơn hàng. Nếu lưu tất cả thông tin khách, mặt hàng và số lượng trong một dòng văn bản như “Lan mua 2 sách và 1 bút”, việc tìm tất cả đơn của khách hay tính số lượng sản phẩm trở nên khó. Mô hình quan hệ tách các thực thể: khách hàng, sản phẩm, đơn hàng, và dòng hàng trong đơn. Dòng hàng nối đơn với sản phẩm và lưu số lượng, giá tại thời điểm mua.

Dữ liệu minh họa dưới đây hoàn toàn hư cấu: 3 sản phẩm giá giả định, vài khách và đơn mẫu. Đơn vị tiền là đồng nguyên; không phải danh mục hay giá của cửa hàng thật. Một câu hỏi trước khi tạo bảng: “Thông tin nào có danh tính độc lập và có thể được tham chiếu?” Khách, sản phẩm, đơn là các thực thể; `order_items` biểu diễn quan hệ nhiều-nhiều giữa đơn và sản phẩm.

| Bảng | Một hàng đại diện | Khóa chính | Quan hệ |
|---|---|---|---|
| customers | một khách giả định | customer_id | có nhiều orders |
| products | một mặt hàng | product_id | xuất hiện trong nhiều order_items |
| orders | một đơn | order_id | thuộc một customer |
| order_items | một dòng trong đơn | (order_id, product_id) hoặc id riêng | nối orders với products |

Khóa chính (primary key) định danh duy nhất mỗi hàng. Khóa ngoại (foreign key) tham chiếu khóa của bảng khác. Ràng buộc `NOT NULL`, `UNIQUE`, `CHECK` giúp ngăn dữ liệu không hợp lệ ở nơi lưu, thay vì trông chờ mọi giao diện đều đúng. Chọn khóa tự nhiên như email có thể gặp thay đổi hoặc trùng; khóa số/mã hệ thống ít phụ thuộc thuộc tính nghiệp vụ, nhưng cần quản lý sinh mã. Không có một lựa chọn phù hợp mọi hệ thống.

## Tạo bảng SQLite mẫu

```sql
PRAGMA foreign_keys = ON;

CREATE TABLE customers (
  customer_id INTEGER PRIMARY KEY,
  full_name TEXT NOT NULL
);

CREATE TABLE products (
  product_id INTEGER PRIMARY KEY,
  sku TEXT NOT NULL UNIQUE,
  product_name TEXT NOT NULL,
  unit_price_vnd INTEGER NOT NULL CHECK (unit_price_vnd >= 0)
);

CREATE TABLE orders (
  order_id INTEGER PRIMARY KEY,
  customer_id INTEGER NOT NULL,
  created_at TEXT NOT NULL,
  FOREIGN KEY (customer_id) REFERENCES customers(customer_id)
);

CREATE TABLE order_items (
  order_id INTEGER NOT NULL,
  product_id INTEGER NOT NULL,
  quantity INTEGER NOT NULL CHECK (quantity > 0),
  unit_price_vnd INTEGER NOT NULL CHECK (unit_price_vnd >= 0),
  PRIMARY KEY (order_id, product_id),
  FOREIGN KEY (order_id) REFERENCES orders(order_id),
  FOREIGN KEY (product_id) REFERENCES products(product_id)
);
```

Lưu `unit_price_vnd` vào dòng đơn là lựa chọn mô hình hóa có chủ đích: giá trong sản phẩm có thể đổi sau này, nhưng đơn lịch sử cần giữ giá được áp dụng vào thời điểm tạo (theo giả định của bài). Điều này có thể tạo dữ liệu lặp, nhưng sao chép có lý do để bảo toàn lịch sử. Quyết định thực tế cần theo quy tắc miền; không nên tự áp dụng vào hệ thống đang ghi nhận nghiệp vụ thật khi chưa hiểu chính sách.

## Dữ liệu mẫu và truy vấn

```sql
INSERT INTO customers (customer_id, full_name) VALUES
  (1, 'An'), (2, 'Bình');

INSERT INTO products (product_id, sku, product_name, unit_price_vnd) VALUES
  (10, 'SACH-01', 'Sổ tay', 30000),
  (11, 'BUT-02', 'Bút mực', 12000);

INSERT INTO orders (order_id, customer_id, created_at) VALUES
  (1001, 1, '2026-11-02T09:00:00+07:00');

INSERT INTO order_items (order_id, product_id, quantity, unit_price_vnd) VALUES
  (1001, 10, 2, 30000),
  (1001, 11, 1, 12000);
```

Lấy đơn cùng tên khách:

```sql
SELECT o.order_id, c.full_name, o.created_at
FROM orders AS o
JOIN customers AS c ON c.customer_id = o.customer_id
WHERE o.order_id = 1001;
```

Tính tổng mỗi đơn:

```sql
SELECT order_id, SUM(quantity * unit_price_vnd) AS total_vnd
FROM order_items
GROUP BY order_id;
```

Kết quả minh họa cho đơn 1001 là 2 × 30.000 + 1 × 12.000 = 72.000 đồng. `JOIN` ghép hàng có khóa tương ứng; `WHERE` lọc hàng; `GROUP BY` gom nhóm; `SUM` tính tổng. Khi thêm cột không tổng hợp vào câu truy vấn nhóm, phải xác định nó thuộc nhóm nào và phù hợp quy tắc SQL của hệ đang dùng.

## Chống cập nhật sai và thực hành an toàn

Truy vấn `UPDATE` và `DELETE` có thể tác động nhiều hàng. Trước khi chạy, dùng `SELECT` với cùng điều kiện `WHERE` để xác định chính xác tập hàng; sau đó mới cập nhật trong môi trường thử. Dùng giao dịch để nhóm thay đổi liên quan khi hệ quản trị hỗ trợ. Sao lưu và quy trình phục hồi là trách nhiệm riêng của hệ thống; một câu `ROLLBACK` không thay thế backup sau khi đã commit hoặc có thao tác bên ngoài.

```sql
BEGIN;
UPDATE products
SET unit_price_vnd = 31000
WHERE product_id = 10;
SELECT product_id, product_name, unit_price_vnd
FROM products
WHERE product_id = 10;
-- Khi kiểm tra môi trường học xong:
ROLLBACK;
```

Trong ứng dụng, không nối chuỗi đầu vào trực tiếp thành SQL. Dùng tham số hóa do driver cung cấp; tên placeholder tùy thư viện. Ví dụ khái niệm: `SELECT ... WHERE sku = ?` rồi truyền giá trị bằng tham số. Tham số bảo vệ giá trị, không thể thay tên bảng hoặc cột tùy ý; nếu cần chọn cột, dùng danh sách cho phép, không lấy trực tiếp từ đầu vào.

## Mô hình hóa và chuẩn hóa ở mức căn bản

Chuẩn hóa giúp giảm lặp thông tin và các bất thường khi thêm, sửa, xóa. Nếu tên khách lặp trong từng đơn, sửa tên phải cập nhật nhiều dòng; bỏ một đơn cuối có thể vô tình mất dữ liệu khách. Tách khách thành `customers` và tham chiếu bằng khóa tránh một số bất thường. Tuy nhiên, không cần chuẩn hóa máy móc đến mức mọi giá trị thành một bảng phức tạp. Thiết kế cần cân bằng truy vấn, toàn vẹn, hiệu năng và quy tắc lưu trữ.

Một bảng tốt thường có một ý nghĩa hàng nhất quán, cột giữ một giá trị nguyên tử theo mô hình nghiệp vụ, khóa giúp định danh, và ràng buộc biểu diễn điều luôn phải đúng. Tránh lưu danh sách CSV trong một ô nếu cần truy vấn từng phần tử; dùng bảng quan hệ riêng. Cần xác định tính tùy chọn: `NULL` có nghĩa chưa biết/không áp dụng, khác chuỗi rỗng hay số 0. Nếu không xác định được ý nghĩa của NULL, truy vấn và phép tổng hợp dễ gây hiểu nhầm.

## Bài tập thực hành

Một câu lạc bộ sách giả định ở Cần Thơ ghi buổi đọc, thành viên tham gia và số ghế đặt. Thiết kế ba bảng `members`, `events`, `registrations`; nêu khóa chính/ngoại, ràng buộc số ghế dương, đảm bảo một thành viên không đăng ký trùng một buổi; viết SQL lấy tên thành viên và số ghế cho buổi `EV-01`; cho biết kết quả kỳ vọng với dữ liệu giả định. Không cần lưu thông tin nhạy cảm; tên và mã chỉ là ví dụ.

### Lời giải chi tiết

Mỗi bảng giữ một loại thực thể/quan hệ. Có thể dùng khóa kép `(member_id, event_id)` trong `registrations` để chặn đăng ký trùng. Mã sự kiện `event_code` là duy nhất. Số ghế được kiểm tra dương.

```sql
CREATE TABLE members (
  member_id INTEGER PRIMARY KEY,
  display_name TEXT NOT NULL
);

CREATE TABLE events (
  event_id INTEGER PRIMARY KEY,
  event_code TEXT NOT NULL UNIQUE,
  title TEXT NOT NULL
);

CREATE TABLE registrations (
  member_id INTEGER NOT NULL,
  event_id INTEGER NOT NULL,
  seats INTEGER NOT NULL CHECK (seats > 0),
  PRIMARY KEY (member_id, event_id),
  FOREIGN KEY (member_id) REFERENCES members(member_id),
  FOREIGN KEY (event_id) REFERENCES events(event_id)
);
```

Truy vấn:

```sql
SELECT m.display_name, r.seats
FROM registrations AS r
JOIN members AS m ON m.member_id = r.member_id
JOIN events AS e ON e.event_id = r.event_id
WHERE e.event_code = 'EV-01'
ORDER BY m.display_name;
```

Nếu thêm dữ liệu giả định thành viên An đặt 1 ghế và Bình đặt 2, kết quả gồm hai hàng tương ứng. Nếu một người có thể đặt nhiều lượt riêng biệt cho cùng sự kiện, khóa kép không còn phù hợp; cần định nghĩa `registration_id` hoặc lưu lần đặt, rồi mô hình hóa việc hủy/thay đổi. Bài tập nhấn mạnh khóa phản ánh quy tắc thật, không chỉ là cú pháp SQL.

## Lỗi thường gặp và cách khắc phục

- **Bảng chứa nhiều giá trị trong một ô:** tách thành bảng quan hệ nếu cần lọc, nối hoặc bảo đảm từng mục.
- **Không đặt khóa ngoại:** bản ghi mồ côi có thể xuất hiện; bật/check hành vi hệ quản trị và dùng ràng buộc phù hợp.
- **Không xác định nghĩa NULL:** ghi rõ chưa biết hay không áp dụng, không đánh đồng với 0 hoặc chuỗi rỗng.
- **Lưu giá ở đơn chỉ tham chiếu sản phẩm:** lịch sử có thể thay đổi theo giá hiện tại; cân nhắc snapshot theo quy tắc nghiệp vụ.
- **SQL nối chuỗi đầu vào:** dùng prepared statements/parameterized query; danh sách cho phép cho thành phần không thể tham số hóa.
- **UPDATE/DELETE thiếu WHERE:** chạy SELECT cùng điều kiện trước, thao tác trong môi trường thử và backup theo quy trình.
- **Chọn khóa từ thuộc tính có thể đổi:** đánh giá độ ổn định và tính duy nhất; tách ID kỹ thuật khỏi mã hiển thị khi cần.
- **Không kiểm tra kiểu và đơn vị:** đặt tên `_vnd`, ràng buộc số nguyên không âm, ghi thời gian kèm quy ước múi giờ.
- **Chạy cú pháp của hệ khác trên SQLite:** tài liệu hóa hệ quản trị và phiên bản; cú pháp, khóa ngoại, kiểu ngày có khác biệt.

## Checklist mô hình và truy vấn

- [ ] Mỗi bảng có ý nghĩa hàng và khóa chính xác định.
- [ ] Quan hệ một-nhiều/nhiều-nhiều được biểu diễn tường minh.
- [ ] Khóa ngoại và các ràng buộc quan trọng được khai báo.
- [ ] Giá trị có đơn vị, kiểu, quy tắc NULL rõ.
- [ ] Lịch sử và bản sao có chủ đích được ghi chú.
- [ ] Truy vấn dùng JOIN có điều kiện khóa rõ ràng.
- [ ] Truy vấn cập nhật/xóa được kiểm tra phạm vi trước.
- [ ] Dữ liệu đầu vào đi qua tham số SQL, không nối chuỗi.
- [ ] Test dùng dữ liệu giả lập, không sao chép dữ liệu cá nhân.

Bắt đầu bằng sơ đồ trên giấy, ghi câu hỏi cần trả lời, rồi xác định bảng nào cung cấp dữ liệu. SQL tốt không chỉ trả kết quả; nó giữ quan hệ và ngăn trạng thái vô nghĩa. Với dữ liệu thật có yêu cầu riêng tư, tài chính hoặc pháp lý, cần theo quy tắc hiện hành của tổ chức và chuyên gia phù hợp; đây là bài học kỹ thuật minh họa, không phải hướng dẫn pháp lý hay lời khuyên nghiệp vụ.
