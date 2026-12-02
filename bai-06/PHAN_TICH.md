# Phân tích và thiết kế: sổ quỹ Circle K

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1 (2 cách xem) | chon (str: "1", "2")<br>k (int > 0, khi chọn "2") | 1: in toàn bộ dạng `GD001 \| THU \| 450.000đ \| số dư 2.450.000đ`<br>2: in k giao dịch mới nhất trước (k > n in hết) | k sai: `Lỗi: Số giao dịch phải là số nguyên dương.` |
| 2 | loai (str: THU/CHI)<br>so_tien (int > 0) | Tự sinh mã tiếp theo, ghi vào cuối sổ, in:<br>`Đã ghi <mã>. Số dư: <tiền>.` | Loại sai / tiền sai: thông báo lỗi từ `add_tx`<br>Chi > số dư: `Lỗi: Không đủ tiền trong quỹ: số dư <tiền>` |
| 3 (2 báo cáo) | chon (str: "1", "2") | 1: in tổng thu, tổng chi, số dư hiện tại<br>2: in top 3 khoản chi lớn nhất (bằng nhau giữ thứ tự sổ) | Chưa có khoản chi: `Chưa có khoản chi nào.` |
| 4 | Không có | Bảng đo thời gian (ms) và `sys.getsizeof` với n = 20000, 40000, 80000 | Không có |
| Menu chính, menu phụ | Menu chính: str ("1".."5")<br>Menu phụ: str ("1", "2") | 1..4: chạy chức năng<br>5: `Chốt ca với số dư <tiền>. Tạm biệt!` | Menu chính sai: `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.`<br>Menu phụ sai: `Lựa chọn không hợp lệ.` |

## 2. Luồng chương trình

1. Gọi `make_book()` lấy 6 giao dịch mẫu ban đầu, quỹ đầu ca `OPENING = 2000000`.
2. Lặp menu chính (1-5):
   - Nhập 1: Hiện menu phụ (1-2). Chọn 1 thì cộng dồn số dư từ quỹ đầu ca qua 1 lượt duyệt và in từng dòng; chọn 2 thì nhập k (kiểm tra nguyên dương), lấy k giao dịch cuối đảo ngược và in.
   - Nhập 2: Nhập loại (THU/CHI) và số tiền (nguyên dương). Nếu CHI vượt số dư hiện tại thì báo lỗi, giữ nguyên sổ; hợp lệ thì tự tạo mã GD tiếp theo, thêm vào sổ và in số dư mới.
   - Nhập 3: Hiện menu phụ (1-2). Chọn 1 tính tổng thu, tổng chi, số dư; chọn 2 lọc các khoản CHI, xếp giảm dần (giữ nguyên thứ tự sổ nếu bằng nhau) và lấy tối đa 3 khoản đầu.
   - Nhập 4: Chạy `benchmark()` với n = 20.000, 40.000, 80.000 và in bảng thời gian + dung lượng list sổ.
   - Nhập 5: Tính số dư cuối, in câu chốt ca và thoát.
   - Nhập khác: Báo lỗi chọn từ 1 đến 5 và lặp lại.

## 3. Hai cách tính số dư từng dòng

| Cách | Số phép cộng với n giao dịch | Big-O | Ước tính với 40.000 |
|---|---|---|---|
| Cộng lại từ đầu cho mỗi dòng | n(n + 1) / 2 | O(n²) | ~800 triệu phép cộng, chạy mất vài chục giây (đứng hình) |
| Một lượt duyệt | n | O(n) | 40.000 phép cộng, chạy dưới 5 ms |

## 4. Số đo trên máy của bạn

Phiên bản Python, máy đo: Python 3.14, Windows PC

| n | Tính số dư (ms) | getsizeof list sổ (byte) |
|---|---|---|
| 20.000 | 0.78 | 173016 |
| 40.000 | 1.55 (x2.0) | 351064 |
| 80.000 | 3.18 (x2.1) | 711960 |

Nhận xét:
- Khi n gấp đôi, thời gian tính số dư tăng khoảng 2.0–2.1 lần (khớp O(n)), kích thước `getsizeof` của list sổ cũng tăng xấp xỉ gấp đôi (do mảng con trỏ bên trong list phải cấp phát thêm vùng nhớ).
- `sys.getsizeof(list_so)` chỉ đo dung lượng của vỏ list ngoài và mảng tham chiếu tới các phần tử, không tính dung lượng của các list con `[mã, loại, tiền]` bên trong.