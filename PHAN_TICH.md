# Phân tích và thiết kế: tiết kiệm tích lũy Techcombank

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1. Nhập thông tin | Tiền gửi (int), lãi suất (%) | Tiền gửi và lãi suất đã lưu | Tiền ngoài 1 triệu–10 tỷ hoặc lãi ngoài 0–20%, sai định dạng: báo lỗi |
| 2. Số dư | Số tháng (int), 1–600 | Số dư sau n tháng | Chưa nhập thông tin hoặc số tháng không hợp lệ |
| 3. Đạt mục tiêu | Mục tiêu (int) | Số tháng cần thiết; 0 nếu đã đạt | Số dư không tăng hoặc cần hơn 600 tháng |
| 4. Bảng theo năm | Số năm (int), 1–50 | Số dư cuối từng năm | Chưa nhập thông tin hoặc số năm không hợp lệ |
| 5. Thoát | Lựa chọn 5 | Lời cảm ơn | Menu sai thì báo lỗi và hỏi lại |

## 2. Luồng chương trình

- Bắt đầu, chưa có tiền gửi và lãi suất.
- Hiển thị menu, nhập lựa chọn.
- Nếu chọn 1 thì kiểm tra dữ liệu rồi lưu.
- Nếu chọn 2–4 thì kiểm tra đã có thông tin chưa, sau đó gọi hàm tương ứng.
- Nếu dữ liệu sai thì báo lỗi và quay lại menu.
- Nếu chọn 5 thì in lời cảm ơn và kết thúc.

## 3. Ba hàm đệ quy

| Hàm | Trường hợp cơ sở | Bước đệ quy | Vì sao dừng |
|---|---|---|---|
| balance_after | 0 tháng: trả số dư | Cộng lãi tháng, gọi lại với số tháng giảm 1 | Số tháng giảm dần về 0 |
| months_to_reach | Đã đạt: trả số tháng; lãi bằng 0 hoặc hết giới hạn: báo lỗi | Cộng lãi và tăng số tháng lên 1 | Đạt mục tiêu hoặc gặp một điều kiện dừng |
| yearly_table (thiết kế, chưa viết code) | 0 năm: trả list rỗng | Tính số dư sau 12 tháng rồi gọi lại với số năm giảm 1 | Số năm giảm dần về 0 |

Lãi một tháng = số dư * rate_bp // 120000. Nếu lãi bằng 0 thì số dư không tăng, vì vậy không thể tiếp tục đệ quy để tìm mục tiêu lớn hơn.

## 4. Độ sâu đệ quy và giới hạn 600 tháng

Nếu bắt đầu từ months = 0, hàm months_to_reach có tối đa 601 tầng gọi của chính nó (từ 0 đến 600). Khi chưa đạt mục tiêu ở tháng 600 thì báo lỗi thay vì tiếp tục gọi. Giới hạn này thấp hơn giới hạn đệ quy mặc định thường là 1000 của Python, giúp tránh RecursionError trong chương trình thông thường.

Bản thực hành mới triển khai balance_after và months_to_reach. Phần yearly_table và chức năng 4 còn để tự thực hành.
