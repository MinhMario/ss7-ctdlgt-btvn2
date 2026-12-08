# Phân tích và thiết kế: giá cổ phiếu SSI

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1. Thêm giá phiên mới | Giá đóng cửa (`str`, số nguyên `1.000..10.000.000`) | `Đã thêm phiên <n>.` | Ngoài khoảng hoặc không phải số nguyên: `Lỗi: Giá phải là số nguyên từ 1.000 đến 10.000.000` (danh sách giữ nguyên) |
| 2. Xem `k` phiên gần nhất | Số phiên `k` (`str`, số nguyên dương) | In `k` giá gần nhất theo thứ tự phiên và `Trung bình <m> phiên: <giá>` (làm tròn xuống; nếu `k > n` lấy tất cả) | `k` không phải số nguyên dương: `Lỗi: Số phiên phải là số nguyên dương`; danh sách rỗng: `Chưa có dữ liệu phiên nào.` |
| 3. Thời điểm mua bán tốt nhất | Không cần nhập | `Mua phiên <a>, bán phiên <b>: lãi <tiền> mỗi cổ phiếu.` (cùng lãi ưu tiên bán sớm nhất, rồi mua sớm nhất) | Rỗng, 1 phiên hoặc giá giảm dần (không có lãi): `Không có cách mua bán nào có lãi.` |
| 4. Đo hiệu năng | Không cần nhập | Bảng `best_trade` (ms) kèm tỉ lệ tăng và `sys.getsizeof` (byte) với `n = 50.000, 100.000, 200.000` | Không có bẫy đầu vào |
| Menu chính | Lựa chọn (`str`) | Thực hiện chức năng tương ứng; chọn `5` in `Lưu ý: số liệu chỉ để học, không phải khuyến nghị đầu tư. Tạm biệt!` và thoát | Menu sai: `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` |

## 2. Luồng chương trình

1. Khởi tạo danh sách 10 phiên mẫu của FPT bằng `prices = make_prices()`.
2. Lặp vô hạn hiển thị menu chính và đọc lựa chọn (`1`–`5`):
   - `1`: Đọc chuỗi giá, gọi `add_price(prices, text)` trong `try/except ValueError` để thêm hoặc in `Lỗi: ...`.
   - `2`: Đọc `k`, kiểm tra số nguyên dương; gọi `recent_average(prices, k)` rồi in danh sách giá và trung bình làm tròn xuống.
   - `3`: Gọi `best_trade(prices)` và in cặp phiên mua/bán tốt nhất hoặc thông báo không có lãi.
   - `4`: Gọi `benchmark((50000, 100000, 200000))` và in bảng thời gian (ms), tỉ lệ tăng và dung lượng `getsizeof` (byte).
   - `5`: In lời chào/lưu ý và dừng vòng lặp.
   - Khác: In `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.`

## 3. Thử mọi cặp và một lượt duyệt

| Cách | Số phép so sánh (theo `n`) | Big-O thời gian | Ước tính 500.000 phiên |
|---|---|---|---|
| Thử mọi cặp (`b < s`) | `n * (n - 1) / 2` (~`1,25 * 10^11` cặp với `n = 500.000`) | `O(n^2)` | Hàng giờ (~1–3 giờ trong Python) |
| Một lượt duyệt (`best_trade`) | `2 * (n - 1)` (~`10^6` phép so sánh với `n = 500.000`) | `O(n)` | Khoảng `0,03` giây (rất nhanh, dưới 1 giây) |

Chạy tay `best_trade` trên 10 phiên mẫu `[97500, 98200, 96800, 95400, 99100, 101300, 100200, 102800, 101900, 103500]`:

| Phiên | Giá | Phiên thấp nhất đến đây (`min_day`, `min_price`) | Lãi nếu bán hôm nay | Lãi tốt nhất (`buy`, `sell`, `profit`) |
|---|---|---|---|---|
| 1 | `97.500` | Phiên 1 (`97.500`) | — | `0` (chưa có) |
| 2 | `98.200` | Phiên 1 (`97.500`) | `700` | `(1, 2, 700)` |
| 3 | `96.800` | Phiên 3 (`96.800`) | `-700` | `(1, 2, 700)` |
| 4 | `95.400` | Phiên 4 (`95.400`) | `-1.400` | `(1, 2, 700)` |
| 5 | `99.100` | Phiên 4 (`95.400`) | `3.700` | `(4, 5, 3.700)` |
| 6 | `101.300` | Phiên 4 (`95.400`) | `5.900` | `(4, 6, 5.900)` |
| 7 | `100.200` | Phiên 4 (`95.400`) | `4.800` | `(4, 6, 5.900)` |
| 8 | `102.800` | Phiên 4 (`95.400`) | `7.400` | `(4, 8, 7.400)` |
| 9 | `101.900` | Phiên 4 (`95.400`) | `6.500` | `(4, 8, 7.400)` |
| 10 | `103.500` | Phiên 4 (`95.400`) | `8.100` | `(4, 10, 8.100)` |

Kết quả: **Mua phiên 4, bán phiên 10: lãi 8.100đ mỗi cổ phiếu.**

## 4. Số đo trên máy của bạn

Phiên bản Python, máy đo: **Python 3.9.13, Windows AMD64**.

| n | `best_trade` (ms) | `getsizeof` list giá (byte) |
|---|---|---|
| 50.000 | `3.46` | `444.376` |
| 100.000 | `6.57 (x1.9)` | `800.984` |
| 200.000 | `12.82 (x2.0)` | `1.624.056` |

Nhận xét:
- Khi `n` tăng gấp đôi, thời gian chạy `best_trade` tăng xấp xỉ **2 lần** (`x1.9`, `x2.0`) và kích thước list (`getsizeof`) cũng tăng xấp xỉ **2 lần** (~`8` byte/phần tử trên hệ 64-bit cộng thêm phần dự phòng cấp phát của mảng động), khớp với độ phức tạp thời gian `O(n)` và dung lượng `O(n)`.
- **`sys.getsizeof` của list giá có tính bộ nhớ của các số bên trong không?** **Không.** Trong Python, `list` chỉ lưu mảng các **tham chiếu (con trỏ 8 byte)** trỏ tới các đối tượng `int` nằm riêng trong heap. Do đó `sys.getsizeof(prices)` chỉ tính phần đầu (header) của `list` và mảng con trỏ đó, không cộng thêm dung lượng của từng đối tượng `int` (~28 byte mỗi số).
