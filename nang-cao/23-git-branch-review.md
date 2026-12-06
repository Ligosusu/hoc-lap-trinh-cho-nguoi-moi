# 23. Git branch và review: thay đổi nhỏ, lịch sử dễ đọc

## Mục tiêu và phạm vi

Các chương đầu giúp bạn viết mã; chương này giúp bạn thay đổi mã mà vẫn biết điều gì đã đổi, vì sao đổi và cách quay lại nếu cần. Ta tập trung vào Git cục bộ cùng khái niệm nhánh và review theo quy trình GitHub phổ biến. Câu lệnh ví dụ không cần cài thư viện dự án. Dùng `git status` và xem lại diff thường xuyên; đừng chạy lệnh xóa hoặc ghi đè khi chưa hiểu tác động.

Một nhánh là một tên trỏ đến chuỗi lịch sử commit, giúp công việc đang làm tách khỏi đường chính. Không phải một bản sao hoàn chỉnh độc lập của thư mục theo nghĩa thông thường; Git chuyển con trỏ và nội dung làm việc giữa các commit. Branch giảm va chạm khi nhiều thay đổi được chuẩn bị song song, nhưng không tự làm thay đổi an toàn. Một nhánh quá lớn, sống lâu và không được kiểm tra vẫn khó review.

## Từ yêu cầu đến pull request

Quy trình đơn giản thường gồm: cập nhật nhánh chính, tạo branch có phạm vi nhỏ, sửa và kiểm tra cục bộ, xem diff, commit với thông điệp mô tả, đẩy branch lên nơi chia sẻ, mở pull request, nhận review, sửa và kiểm tra lại, cuối cùng hợp nhất theo quy định dự án. Tên gọi có thể là merge request ở một số nền tảng; ý tưởng tương tự: yêu cầu người khác xem thay đổi trước khi đưa vào nhánh chung.

Ví dụ minh họa: nhóm học lập trình giả định có kho Python/JavaScript. Một người bổ sung hàm tính tổng đơn hàng cho tiệm bánh giả định ở Cần Thơ; nhóm muốn người thứ hai xem công thức, kiểm tra lỗi đầu vào và đảm bảo không sửa ngoài phạm vi. Không giả định có quy định doanh nghiệp cụ thể; đây là quy trình học tập, có thể điều chỉnh theo hướng dẫn repo thật.

| Bước | Mục đích | Câu hỏi tự kiểm |
|---|---|---|
| Cập nhật nhánh đích | bắt đầu từ trạng thái mới | Tôi đang ở đúng nhánh không? |
| Tạo nhánh | cô lập phạm vi công việc | Tên branch gợi đúng việc không? |
| Sửa từng phần | dễ hiểu và kiểm tra | Mỗi phần phục vụ yêu cầu nào? |
| Chạy kiểm tra, xem diff | phát hiện sai lệch | Có tệp ngoài phạm vi hoặc bí mật không? |
| Commit nhỏ, rõ nghĩa | lưu mốc có lý do | Commit này có thể diễn đạt trong một câu không? |
| Review | kiểm tra tính đúng và dễ bảo trì | Người khác có thể tái hiện và góp ý cụ thể không? |
| Hợp nhất | đưa thay đổi đã duyệt vào chung | Nhánh đích còn mới, kiểm tra còn xanh? |

## Các lệnh thường dùng

```bash
git status
git switch main
git pull --ff-only
git switch -c feat/tinh-tong-don
git status
# sửa mã, chạy kiểm thử
git diff
git diff --check
git add ten_tep.py
git diff --cached
git commit -m "Add order total calculation"
git push -u origin feat/tinh-tong-don
```

Tên nhánh `main` có thể là `master` hay tên khác; hãy xem `git branch --show-current` hoặc hỏi tài liệu repo trước. `git pull --ff-only` từ chối tự tạo merge commit nếu lịch sử đã rẽ nhánh, giúp người mới không vô tình hợp nhất một lịch sử phức tạp. `git switch -c` tạo và chuyển sang branch mới. `git diff` cho thấy thay đổi chưa staged; sau `git add`, `git diff --cached` xem phần sẽ commit. `git diff --check` tìm whitespace lỗi như dấu cách cuối dòng. Commit chỉ lưu nội dung đã stage, không nhất thiết mọi tệp đang sửa.

Không cần phải có một commit cho mỗi lần lưu. Hãy tạo mốc logic: chẳng hạn một commit thêm hàm, commit kế tiếp thêm kiểm thử, miễn lịch sử dễ hiểu. Tránh thông điệp `update`, `fix` hoặc `final` không nói điều gì đã thay đổi. Dùng ngôn ngữ thống nhất của nhóm; thông điệp ngắn ở dạng mệnh lệnh như “Add validation for gift boxes” thường dễ quét.

## Đọc diff trước khi chia sẻ

Diff là phần cần review nhất. Xem tên tệp, dòng thêm/xóa, khoảng trắng, dữ liệu thật, khóa API, file build vô tình, tệp log và đầu ra thử nghiệm. Nếu sửa file Markdown, kiểm tra link và tiêu đề; nếu sửa Python/JavaScript, chạy chương trình/kiểm thử của repo. Đừng chỉ tin màu xanh “tất cả đã stage”. Git không biết một tệp chứa bí mật hoặc dữ liệu cá nhân; quyết định nội dung cần thuộc về người làm.

```bash
git status --short
git diff --stat
git diff --name-only
git diff --check
git diff
```

Trong một repo học có các chương độc lập, một PR có thể chỉ bổ sung một chương hoặc nhóm thay đổi cùng mục tiêu. Ví dụ sửa lỗi liên kết mục lục và thêm chương có thể hợp lý nếu cả hai phục vụ cùng nội dung; nhưng cập nhật cấu trúc khác không liên quan làm khó review. Mục tiêu không phải ép số dòng nhỏ bằng mọi giá, mà giới hạn đủ để người xem hiểu được bối cảnh, quy tắc và kiểm thử.

## Review như một cuộc trao đổi có căn cứ

Người review không phải giám khảo tìm lỗi chính tả để đánh giá tác giả. Review kiểm tra yêu cầu, độ đúng, trường hợp biên, khả năng đọc, an toàn và khả năng vận hành. Hãy hỏi câu có thể hành động: “Nếu `gift_boxes` là -1, hàm hiện trả tổng thấp hơn; nên từ chối đầu vào này và thêm ca kiểm tra?” Thay vì “mã này tệ”, chỉ ra hành vi, tác động, ví dụ tái hiện và đề xuất nếu có.

Người gửi PR nên viết mô tả ngắn: vấn đề, cách sửa, cách kiểm tra, giả định và những điểm muốn được xem xét. Chẳng hạn: “Thêm `order_total`; miễn phí giao tính trên tiền bánh theo giả định của bài. Đã thử 199.999/200.000 đồng và hộp 0/3. Xin xem giúp điều kiện biên.” Nếu chính sách chưa xác nhận, nêu rõ không phải quy định thật. Review không thay thế kiểm thử tự động nhưng tạo thêm cặp mắt và bối cảnh.

Khi nhận góp ý, phân loại: lỗi thật, câu hỏi, lựa chọn phong cách, hoặc đề xuất ngoài phạm vi. Nếu chưa hiểu, hỏi ví dụ; đừng tranh luận về ý định mà không xét hành vi. Khi sửa, chạy lại kiểm thử và phản hồi đúng thay đổi. Nếu không đồng ý, giải thích dữ kiện và đánh đổi, giữ giọng tôn trọng. Người review cũng chịu trách nhiệm cập nhật ý kiến khi thay đổi đã giải quyết quan ngại.

## Bài tập thực hành

Tạo branch cho bài tập thêm kiểm tra `gift_boxes` trong hàm Python. Hãy giả sử kho có nhánh chính `main`, yêu cầu không sửa tệp khác, phải từ chối số hộp ngoài 0–3 và giữ một ca hợp lệ. Viết chuỗi lệnh từ khi bắt đầu tới trước khi hợp nhất, nội dung PR và hai bình luận review cụ thể. Không đẩy lên dịch vụ nếu repo không thuộc bạn hoặc không được phép.

### Lời giải mẫu

```bash
git status
git switch main
git pull --ff-only
git switch -c fix/gift-box-range
# sửa hàm và ca thử
git diff --check
git diff --name-only
python3 -m unittest   # nếu repo đã có unittest; nếu chưa, chạy ví dụ kiểm tra phù hợp
git diff
git add ten_tep.py
git diff --cached
git commit -m "Validate gift box count"
```

Nếu được phép đẩy và repo đã cấu hình remote, có thể dùng `git push -u origin fix/gift-box-range`; sau đó mở PR theo nền tảng. Mô tả mẫu: “Từ chối `gift_boxes` nhỏ hơn 0 hoặc lớn hơn 3 theo giả định bài tập. Đã kiểm tra hộp 0, hộp 3 và đầu vào -1/4. Chỉ sửa hàm và kiểm tra liên quan.” Bình luận review thứ nhất: “Có thể xác nhận `True` có bị coi là số nguyên hợp lệ trong Python không? Nếu không, thêm kiểm tra rõ.” Bình luận thứ hai: “Ca hộp = 3 đã bao gồm biên trên; nhờ thêm ca 4 để khẳng định hành vi lỗi.” Cả hai nêu hành vi cụ thể, không quy kết người viết.

## Xử lý xung đột ở mức căn bản

Xung đột xảy ra khi Git không thể tự chọn giữa hai chỉnh sửa cùng vùng. Trước khi xử lý, lưu trạng thái công việc, đọc `git status`, rồi mở tệp có dấu phân cách `<<<<<<<`, `=======`, `>>>>>>>`. Không xóa dấu một cách máy móc: xem cả hai thay đổi và đặc tả, quyết định kết quả đúng rồi xóa dấu. Chạy kiểm thử sau khi ghép. Nếu không hiểu ý nghĩa của một phía, hỏi người sửa hoặc giữ lại tệp để trao đổi; đừng dùng `--ours`/`--theirs` chỉ để dẹp thông báo.

```text
start marker: <<<<<<< HEAD
phần đang có
separator: =======
phần từ thay đổi được hợp nhất
end marker: >>>>>>> branch-kia
```

Khi giải quyết xong, kiểm tra cả `git diff` và `git status`, stage đúng tệp, tiếp tục thao tác theo thông báo Git. Không dùng lệnh reset mạnh hoặc xóa nhánh khi chưa chắc thay đổi đã được lưu ở nơi khác. Người mới nên tìm hiểu lệnh cụ thể trong tài liệu Git trước khi dùng lệnh có thể làm mất dữ liệu.

## Lỗi thường gặp và cách khắc phục

- **Làm việc thẳng trên nhánh chính:** tạo branch trước khi sửa; nếu đã sửa, xem `git status` và hỏi trước khi di chuyển thay đổi. Đừng reset để “bắt đầu sạch” khi chưa sao lưu.
- **Commit cả tệp ngoài phạm vi:** kiểm tra `git status --short`, `git diff --cached --name-only`; stage từng tệp thay vì mặc định `git add .` khi chưa hiểu repo.
- **PR quá lớn:** chia theo mục tiêu, giữ phần cùng nhau mới có thể kiểm tra. Nếu không chia được, cung cấp đề cương và các kiểm tra rõ.
- **Thông điệp commit không nói gì:** nêu hành động và đối tượng thay đổi. Bản thân tiêu đề không phải toàn bộ tài liệu, nhưng giúp đọc lịch sử.
- **Review cảm tính:** đưa ví dụ đầu vào, kết quả thực tế và yêu cầu kỳ vọng. Tập trung vào mã, không phán xét cá nhân.
- **Bỏ qua góp ý sau khi sửa:** chạy lại thử nghiệm, trả lời người review và cập nhật trạng thái PR.
- **Conflicts được giải bằng cách xóa hết phần một phía:** hiểu cả hai thay đổi, ghép theo yêu cầu rồi kiểm thử.
- **Đẩy nhầm dữ liệu nhạy cảm:** kiểm tra diff trước khi commit. Nếu lỡ chia sẻ bí mật, không chỉ xóa dòng mới; phải coi bí mật đã lộ và xử lý theo quy trình của chủ sở hữu dịch vụ.

## Checklist branch/review dùng ngay

- [ ] Tôi biết nhánh đích và trạng thái làm việc sạch/đã lưu.
- [ ] Branch mới có tên ngắn mô tả mục tiêu.
- [ ] Thay đổi nằm trong một phạm vi có thể giải thích.
- [ ] Tôi chạy kiểm tra phù hợp và ghi kết quả.
- [ ] Tôi đọc diff, danh sách tệp và kiểm tra whitespace.
- [ ] Thông điệp commit nêu hành động thay đổi.
- [ ] PR nêu vấn đề, cách sửa, giả định và kiểm tra.
- [ ] Ý kiến review có ví dụ, tác động và câu hỏi cụ thể.
- [ ] Sau khi hợp nhất, tôi xác nhận trạng thái theo quy trình dự án.

Thực hành quy trình này trên bản sao hoặc nhánh riêng. Tên lệnh có thể khác tùy nhánh chính và quyền repo; mọi thao tác đẩy hoặc hợp nhất cần theo quyền được cấp. Git là công cụ hỗ trợ cộng tác, không phải sự đảm bảo không mất dữ liệu. Thói quen xem trạng thái, diff và kiểm tra trước mỗi mốc mới là lớp bảo vệ hàng ngày.
