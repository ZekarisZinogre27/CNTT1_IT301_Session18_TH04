# Phân tích và thiết kế: bảng kê bưu phẩm Viettel Post

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1. Xem các bưu cục | Không | stt. tên: số bưu phẩm | Không |
| 2. Nhận bưu phẩm | số bưu cục, mã, giờ (str) | Đã nhận <mã> tại bưu cục <tên> | Lỗi: Bưu cục phải từ 1 đến <k>; Lỗi: Mã bưu phẩm phải có dạng VP và 4 chữ số; Lỗi: Mã bưu phẩm đã có: <mã>; Lỗi: Giờ phải có dạng HH:MM từ 06:00 đến 21:00; Lỗi: Giờ nhận không được sớm hơn bưu phẩm cuối của bưu cục (<giờ>) |
| 3. Xem bảng kê chung | Không | stt. giờ \| mã, rồi Tổng <n> bưu phẩm, <c> phép so sánh | Không |
| 4. Xem trong khung giờ | giờ đầu, giờ cuối (str) | Các bưu phẩm trong khung, tính cả hai đầu; nếu rỗng: Không có bưu phẩm trong khung giờ này | Lỗi: Giờ phải có dạng HH:MM từ 06:00 đến 21:00; Lỗi: Giờ bắt đầu không được muộn hơn giờ kết thúc |
| 5. Thoát | Không | Tạm biệt! | Không |

## 2. Luồng chương trình

- Tạo dữ liệu mẫu bằng make_offices().
- In menu, đọc lựa chọn và dữ liệu cần thiết.
- Gọi hàm trong bang_ke.py, rồi in kết quả.
- Gặp ValueError thì in Lỗi: <thông báo> và quay lại menu.
- Chọn 5 thì thoát.

## 3. Trộn lần lượt: giải thuật, lưu đồ, chạy tay

- Bắt đầu với result rỗng, total = 0.
- Với từng bưu cục, trộn result với danh sách của bưu cục đó.
- Khi trộn, so giờ của hai phần tử đầu; nếu giờ bên trái nhỏ hơn hoặc bằng thì lấy bên trái.
- Một bên hết thì nối phần còn lại của bên kia.
- Cộng số phép so sánh vào total.

| Bước | Bưu cục trộn vào | result sau bước | So sánh | Cộng dồn |
|---|---|---|---|---|
| 1 | Cầu Giấy | 1001, 1004, 1007 | 0 | 0 |
| 2 | Hà Đông | 1001, 1002, 1004, 1005, 1007 | 4 | 4 |
| 3 | Long Biên | 1003, 1001, 1002, 1004, 1006, 1005, 1007, 1008 | 7 | 11 |

## 4. Quy định cùng giờ

- Bưu phẩm của bưu cục đứng trước trong danh sách đi trước. Ví dụ lúc 07:10: VP1001 (Cầu Giấy) trước VP1002 (Hà Đông).
- Trong cùng một bưu cục, thứ tự nhận được giữ nguyên.
- Cách làm: điều kiện trộn dùng <=, và result luôn nằm bên trái. Nhờ vậy phép trộn ổn định.

## 5. Chi phí khi có k bưu cục

- Trộn lần lượt: O(N·k), vì result dài dần và bị duyệt lại ở mỗi lần trộn.
- Trộn theo cặp: O(N log k), nhanh hơn khi k lớn.
- Bộ nhớ phụ: O(N).
