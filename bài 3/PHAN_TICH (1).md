# Phân tích và thiết kế: check-in Vietjet

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1 (3 cách xem) | Lựa chọn cách xem ('1', '2' hoặc '3', kiểu str); nếu chọn '2' hoặc '3' thì nhập thêm số lượng hành khách k (str biểu diễn số nguyên dương) | Cách 1 in toàn bộ danh sách kèm số thứ tự và dòng Tổng: <n> hành khách; cách 2 in k người đầu; cách 3 in k người cuối (nếu k lớn hơn tổng số người thì in tất cả) | Nhập menu phụ khác 1, 2, 3 thì in Lựa chọn không hợp lệ.; nhập k bằng 0, số âm, số thập phân, chữ hoặc bỏ trống thì in Lỗi: Số hành khách phải là số nguyên dương |
| 2 | Nhập 3 chuỗi (str): mã đặt chỗ, họ tên hành khách, số kg hành lý ký gửi (số nguyên từ 0 đến 40) | Chuẩn hóa mã in hoa và bỏ khoảng trắng hai đầu, chèn hành khách vào đúng vị trí để danh sách vẫn tăng dần theo mã và in: Đã check-in <MÃ> ở vị trí <i>/<n>. (mã nhỏ nhất vào đầu, mã lớn nhất vào cuối) | Danh sách giữ nguyên và in Lỗi: <thông báo> tương ứng: Mã đặt chỗ phải gồm 2 chữ cái và 3 chữ số; Mã đặt chỗ <MÃ> đã check-in (kể cả nhập chữ thường); Họ tên không được để trống; Hành lý phải là số nguyên từ 0 đến 40 kg (khi nhập số âm, lớn hơn 40, số thập phân hoặc chữ) |
| 3 (2 cách tìm) | Lựa chọn cách tìm ('1' tìm tuần tự hoặc '2' tìm có dừng sớm, kiểu str) và mã đặt chỗ cần tìm (str) | Chuẩn hóa mã in hoa và tra cứu theo cách đã chọn; nếu thấy thì in Tìm tuần tự: <thông tin> (so sánh <k> mã). hoặc Tìm có dừng sớm: <thông tin> (so sánh <k> mã). | Menu phụ nhập khác 1, 2 thì in Lựa chọn không hợp lệ.; mã sai định dạng in Lỗi: Mã đặt chỗ phải gồm 2 chữ cái và 3 chữ số; mã không có trong danh sách thì in <Cách tìm>: không có <MÃ> (so sánh <k> mã). |
| 4 | Không nhập từ bàn phím, duyệt trực tiếp danh sách hành khách hiện có (list) | Cộng dồn tổng số kg hành lý và đếm số người vượt 20 kg mà không tạo list phụ, sau đó in: Tổng hành lý: <tổng> kg. Vượt 20 kg: <số người> hành khách. | Nếu danh sách đang rỗng thì vòng lặp không chạy bước nào và in: Tổng hành lý: 0 kg. Vượt 20 kg: 0 hành khách. |
| Menu chính, menu phụ | Chuỗi lựa chọn nhập từ bàn phím (str) | Menu chính chọn 1 đến 4 thì mở chức năng tương ứng rồi lặp lại menu; chọn 5 thì in Đóng quầy check-in. Chúc chuyến bay tốt đẹp! và dừng chương trình. Menu phụ chọn đúng số thì thực hiện chức năng con | Menu chính nhập chữ, số ngoài khoảng 1-5, số thập phân hoặc bấm Enter trống thì in Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5. và hỏi lại; menu phụ nhập sai thì in Lựa chọn không hợp lệ. và quay về menu chính |

## 2. Luồng chương trình

- Bước 1: Khi khởi chạy, chương trình gọi hàm make_passengers() để tạo bản sao danh sách 6 hành khách mẫu đã sắp xếp tăng dần theo mã đặt chỗ.
- Bước 2: Vào vòng lặp chính, hiển thị menu 5 chức năng của quầy check-in và đọc chuỗi lựa chọn của nhân viên (cắt bỏ khoảng trắng hai đầu).
- Bước 3: Kiểm tra lựa chọn để rẽ nhánh xử lý:
  - Chọn 1: Gọi view_menu(passengers), hiện menu phụ gồm 3 cách xem. Nếu chọn 1 thì in toàn bộ kèm dòng tổng số hành khách; nếu chọn 2 hoặc 3 thì hỏi số lượng k, dùng parse_count(k_text) kiểm tra hợp lệ rồi gọi first_k(...) hoặc last_k(...) để in danh sách tương ứng.
  - Chọn 2: Gọi checkin_menu(passengers), lần lượt hỏi mã đặt chỗ, họ tên và số kg hành lý. Gọi check_in(...) trong khối try...except ValueError; nếu hợp lệ thì chèn đúng thứ tự tăng dần và báo vị trí vừa thêm, nếu sai dữ liệu thì bắt lỗi và in thông báo lỗi.
  - Chọn 3: Gọi find_menu(passengers), hiện menu phụ chọn tìm tuần tự hoặc tìm có dừng sớm. Nếu chọn đúng 1 hoặc 2 thì hỏi mã đặt chỗ, chuẩn hóa bằng normalize_code(...) rồi gọi find_linear(...) hoặc find_early_stop(...) để in kết quả kèm số lần so sánh mã.
  - Chọn 4: Gọi baggage_stats(passengers) để tính tổng số kg hành lý và số hành khách vượt mức 20 kg, sau đó in kết quả thống kê ra màn hình.
  - Chọn 5: In thông báo đóng quầy check-in và dùng break thoát khỏi vòng lặp để kết thúc chương trình.
  - Nhập khác 1 đến 5: In thông báo lựa chọn không hợp lệ và quay lại Bước 2.

## 3. Số lần so sánh của hai cách tìm

| Mã | Tìm tuần tự | Tìm có dừng sớm |
|---|---|---|
| DN452 | 4 | 4 |
| CA000 | 6 | 3 |
| AA000 | 6 | 1 |
| ZZ999 | 6 | 6 |

Nhận xét và Big-O:
- Khi nào dừng sớm có lợi: Cách tìm có dừng sớm tiết kiệm rõ rệt số lần so sánh khi mã cần tìm không có trong danh sách và nằm ở đầu hoặc giữa thứ tự bảng chữ cái (ví dụ AA000 chỉ mất 1 lần so sánh thay vì 6 lần, CA000 mất 3 lần thay vì 6 lần vì gặp CK310 lớn hơn là dừng ngay).
- Khi nào dừng sớm không có lợi: Khi mã cần tìm thực sự tồn tại trong danh sách thì cả hai cách đều dừng ngay tại vị trí tìm thấy nên số bước bằng nhau (như DN452 đều mất 4 bước). Ngoài ra, khi mã không tồn tại nhưng lại lớn hơn toàn bộ mã hiện có (như ZZ999) thì tìm có dừng sớm vẫn phải duyệt đến cuối danh sách như tìm tuần tự.
- Big-O xấu nhất: Cả hai cách tìm đều có độ phức tạp thời gian trường hợp xấu nhất là O(n), vì khi mã nằm ở cuối danh sách hoặc không tồn tại và lớn hơn phần tử cuối thì đều phải duyệt qua toàn bộ n hành khách.

## 4. Chi phí check-in giữ thứ tự; bộ nhớ phụ của thống kê

- Chi phí check-in giữ thứ tự theo n: Thao tác này gồm hai phần việc liên tiếp. Đầu tiên chương trình duyệt tuần tự tối đa n hành khách hiện có để kiểm tra xem mã đã check-in chưa và tìm ra vị trí thích hợp để chèn (tốn tối đa n bước, tức O(n)). Sau đó, thao tác insert() đưa hành khách mới vào giữa danh sách phải dịch chuyển toàn bộ các phần tử đứng phía sau lùi sang phải một vị trí (tốn tối đa n bước nếu chèn ở ngay đầu danh sách, tức O(n)). Tổng cộng cả quá trình tốn tối đa khoảng 2n bước, tương ứng độ phức tạp thời gian là O(n).
- Vì sao chức năng 4 chỉ cần bộ nhớ phụ O(1): Hàm baggage_stats chỉ sử dụng đúng 2 biến số nguyên đơn lẻ (một biến cộng dồn tổng số kg hành lý và một biến đếm số khách vượt quá 20 kg) rồi duyệt trực tiếp qua từng hành khách bằng vòng lặp for. Toàn bộ quá trình không tạo thêm bất kỳ danh sách phụ hay bản sao dữ liệu nào theo kích thước n nên lượng bộ nhớ phụ luôn cố định ở mức O(1).