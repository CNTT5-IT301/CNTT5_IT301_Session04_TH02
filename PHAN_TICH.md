# Phân tích và thiết kế: tiết kiệm tích lũy Techcombank

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1. Nhập tiền gửi và lãi suất | Tiền gửi: chuỗi số nguyên `1.000.000`–`10.000.000.000` (`int`); Lãi suất: chuỗi số thực `0`–`20` dùng `.` hoặc `,`, tối đa 2 chữ số thập phân (lưu dạng điểm cơ bản `int` `0`–`2000`) | `Đã lưu: gửi <tiền>, lãi <lãi suất>%/năm.` | Tiền sai: `Lỗi: Số tiền phải là số nguyên từ 1.000.000 đến 10.000.000.000`<br>Lãi suất sai: `Lỗi: Lãi suất phải từ 0 đến 20 (%/năm), tối đa 2 chữ số thập phân` |
| 2. Số dư sau n tháng | Số tháng: chuỗi số nguyên `1`–`600` (`int`) | `Sau <n> tháng: <tiền>` | Chưa nhập chức năng 1: `Chưa nhập tiền gửi và lãi suất (chức năng 1).`<br>Số tháng sai: `Lỗi: Số tháng phải là số nguyên từ 1 đến 600` |
| 3. Số tháng để đạt mục tiêu | Số tiền mục tiêu: chuỗi số nguyên `1.000.000`–`10.000.000.000` (`int`) | `Cần <k> tháng để đạt <tiền>.` (trả về `0` nếu mục tiêu ≤ tiền gửi) | Chưa nhập chức năng 1: `Chưa nhập tiền gửi và lãi suất (chức năng 1).`<br>Tiền mục tiêu sai: `Lỗi: Số tiền phải là số nguyên từ 1.000.000 đến 10.000.000.000`<br>Lãi tháng = 0: `Lỗi: Số dư không tăng, không bao giờ đạt mục tiêu`<br>Cần > 600 tháng: `Lỗi: Cần hơn 600 tháng để đạt mục tiêu` |
| 4. Bảng số dư cuối mỗi năm | Số năm: chuỗi số nguyên `1`–`50` (`int`) | Mỗi năm một dòng: `Năm <i>: <tiền>` (`i` từ `1` đến `years`) | Chưa nhập chức năng 1: `Chưa nhập tiền gửi và lãi suất (chức năng 1).`<br>Số năm sai: `Lỗi: Số năm phải là số nguyên từ 1 đến 50` |
| 5. Thoát | Lựa chọn `"5"` (`str`) | `Cảm ơn quý khách đã sử dụng dịch vụ Techcombank!` và kết thúc | Lựa chọn ngoài `1`–`5`: `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` |

## 2. Luồng chương trình

```text
Khởi tạo principal = None, rate_bp = None
Lặp vô hạn:
    In menu chính (1-5)
    Đọc choice từ người dùng
    Nếu choice == "5":
        In lời cảm ơn và thoát vòng lặp
    Nếu choice không thuộc {"1", "2", "3", "4"}:
        In "Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5."
        Quay lại đầu vòng lặp
    Nếu choice != "1" và principal là None:
        In "Chưa nhập tiền gửi và lãi suất (chức năng 1)."
        Quay lại đầu vòng lặp
    Thử (try):
        - Nếu choice == "1": đọc & kiểm tra tiền gửi, lãi suất; hợp lệ cả hai mới lưu và in xác nhận
        - Nếu choice == "2": đọc số tháng (1-600), gọi balance_after, in kết quả
        - Nếu choice == "3": đọc tiền mục tiêu, gọi months_to_reach, in kết quả
        - Nếu choice == "4": đọc số năm (1-50), gọi yearly_table, in từng dòng "Năm i: <tiền>"
    Bắt ValueError as error:
        In "Lỗi: " + str(error) rồi quay lại menu
```

## 3. Ba hàm đệ quy

| Hàm | Trường hợp cơ sở | Bước đệ quy | Vì sao dừng |
|---|---|---|---|
| `balance_after(principal, rate_bp, months)` | `months <= 0` → trả về `principal` | Tính `monthly_interest = principal * rate_bp // 120000`, gọi `balance_after(principal + monthly_interest, rate_bp, months - 1)` | `months` là số nguyên không âm giảm đi 1 sau mỗi lần gọi, chắc chắn chạm `0` sau đúng `months` bước (kể cả khi lãi bằng 0). |
| `months_to_reach(principal, rate_bp, target, months=0)` | 1. `principal >= target` → trả về `months`<br>2. `months >= 600` → ném `ValueError("Cần hơn 600 tháng để đạt mục tiêu")`<br>3. `monthly_interest == 0` → ném `ValueError("Số dư không tăng, không bao giờ đạt mục tiêu")` | Gọi `months_to_reach(principal + monthly_interest, rate_bp, target, months + 1)` | Nếu lãi tháng bằng 0 thì dừng ngay ở lần gọi đầu tiên nhờ điều kiện 3. Nếu lãi tháng ≥ 1 thì mỗi bước `months` tăng 1 và `principal` tăng ít nhất 1 đồng, nên chắc chắn hoặc đạt `target`, hoặc chạm ngưỡng `months == 600` sau tối đa 600 bước. |
| `yearly_table(principal, rate_bp, years)` | `years <= 0` → trả về `[]` | Tính `year_end_balance = balance_after(principal, rate_bp, 12)`, trả về `[year_end_balance] + yearly_table(year_end_balance, rate_bp, years - 1)` | `years` giảm đi 1 sau mỗi lần gọi nên chắc chắn chạm `0` sau đúng `years` bước; mỗi lời gọi `balance_after(..., 12)` dừng sau đúng 12 bước. |

## 4. Độ sâu đệ quy và giới hạn 600 tháng

- `months_to_reach` bắt đầu với `months = 0` và tăng `months` thêm 1 ở mỗi bước đệ quy, dừng chậm nhất khi `months == 600` (trả về `600` nếu vừa kịp đạt mục tiêu, hoặc ném `ValueError` nếu chưa đạt). Do đó số tầng gọi tối đa là **601 tầng** (từ `months = 0` đến `months = 600`).
- Giới hạn đệ quy mặc định của Python (`sys.getrecursionlimit()`) là **1000 tầng** (trong đó đã bao gồm một số tầng gọi của `main()` và các hàm bao quanh).
- Vì `601 < 1000` với khoảng dự phòng gần 400 tầng, việc chặn ở `MAX_MONTHS = 600` đảm bảo hàm luôn dừng có kiểm soát bằng `ValueError` trước khi chạm giới hạn ngăn xếp của Python, tránh hoàn toàn lỗi `RecursionError`.
