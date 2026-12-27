# Phân tích và thiết kế: lọc sản phẩm theo giá Nguyễn Kim

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1. Xem danh mục | Chọn `1` (`str`) | Từng dòng `<stt>. <mã> \| <tên> \| <giá>` và `Có <n> sản phẩm` | Danh mục rỗng: `Có 0 sản phẩm` |
| 2. Lọc theo giá | Chọn `2`, chọn cách lọc `1`–`4`, mức giá (`str`) | Danh sách lọc và `Có <n> sản phẩm` | Khoảng rỗng: `Có 0 sản phẩm`. Khoảng ngược: `Lỗi: Khoảng giá không hợp lệ: <từ> - <đến>`. Giá sai: `Lỗi: Giá phải là số nguyên từ 0 đến 200000000`. Lựa chọn lọc sai: `Lỗi: Lựa chọn lọc phải từ 1 đến 4` |
| 3. Gợi ý theo ngân sách | Chọn `3`, ngân sách (`str`) | `Vừa túi tiền nhất: ...` và `Rẻ nhất vượt ngân sách: ...` | Ngân sách nhỏ/lớn hơn mọi giá hoặc danh mục rỗng: dòng không có ghi `không có` |
| 4. Thêm sản phẩm | Chọn `4`, giá (`str`), mã (`str`), tên (`str`) | `Đã thêm <mã> ở vị trí <i>` (`i` từ 1) | Giá sai: `Lỗi: Giá phải là số nguyên từ 0 đến 200000000`. Sai mã: `Lỗi: Mã sản phẩm phải có dạng NK và 4 chữ số`. Trùng mã: `Lỗi: Mã sản phẩm đã có: <mã>`. Tên sai: `Lỗi: Tên sản phẩm phải có từ 1 đến 40 ký tự` |
| 5. Thoát | Chọn `5` (`str`) | `Danh mục có <n> sản phẩm. Tạm biệt!` | Kết thúc chương trình |
| Lựa chọn khác | Chuỗi ngoài `1`–`5` | — | `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` |

## 2. Luồng chương trình và menu phụ

1. Khởi tạo `catalog = make_catalog()` và tập mã `codes = {item[1] for item in catalog}`.
2. Lặp vô hạn: in menu chính, đọc `choice`.
   - `1`: in toàn bộ `catalog` bằng `show_rows`.
   - `2`: gọi `filter_menu(catalog)`:
     - `1`: nhập giá từ, giá đến -> `in_range(catalog, low, high)` -> `show_rows`.
     - `2`: nhập mức giá -> `below(catalog, price)` -> `show_rows`.
     - `3`: nhập mức giá -> `at_least(catalog, price)` -> `show_rows`.
     - `4`: quay lại menu chính.
     - Khác: in `Lỗi: Lựa chọn lọc phải từ 1 đến 4`.
   - `3`: nhập ngân sách -> `suggest(catalog, budget)` -> in 2 dòng gợi ý.
   - `4`: nhập giá, mã, tên -> `add_product(...)` -> in `Đã thêm <mã> ở vị trí <pos + 1>`.
   - `5`: in `Danh mục có <n> sản phẩm. Tạm biệt!` rồi thoát.
   - Khác: in `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.`.
3. Mọi `ValueError` đều được bắt và in `Lỗi: <thông báo>`, chương trình không dừng.

## 3. Mốc tìm cho bisect; bảng vị trí trên dữ liệu mẫu

Trong Python, khi so sánh hai tuple khác độ dài, tuple ngắn hơn `(giá,)` luôn đứng **trước** mọi tuple cùng giá `(giá, mã, tên)`. Vì vậy `bisect_left(catalog, (giá,))` luôn trả vị trí đầu tiên có sản phẩm mang giá `>= giá`.

Mốc tìm cho từng hàm:
- `in_range(catalog, low, high)`: `start = bisect_left(catalog, (low,))`, `end = bisect_left(catalog, (high + 1,))`.
- `below(catalog, price)`: `end = bisect_left(catalog, (price,))`.
- `at_least(catalog, price)`: `start = bisect_left(catalog, (price,))`.
- `suggest(catalog, budget)`: `pos = bisect_left(catalog, (budget + 1,))`; `best = catalog[pos - 1]` (nếu `pos > 0`), `nxt = catalog[pos]` (nếu `pos < len(catalog)`).

Bảng vị trí trên dữ liệu mẫu (`n = 8`):

| Mốc giá | `bisect_left(catalog, (mốc,))` | Ý nghĩa |
|---|---|---|
| `3.990.000` | `1` | Đầu nhóm `NK1002`, `NK1005` |
| `4.000.000` | `3` | Ngay sau nhóm `3.990.000`, trước `NK1001` (`6.490.000`) |
| `8.990.000` | `4` | Đầu nhóm `NK1004`, `NK1008` |
| `9.000.000` | `6` | Ngay sau nhóm `8.990.000`, trước `NK1003` (`12.990.000`) |

## 4. Mốc "giá đến + 1"

- Dùng `bisect_left(catalog, (high + 1,))` giúp tìm đúng vị trí **ngay sau** mọi sản phẩm có giá `<= high`, nhờ giá là số nguyên.
- Nếu dùng `bisect_right(catalog, (high,))` thì sẽ **sai**: tuple ngắn `(high,)` nhỏ hơn `(high, mã, tên)`, nên `bisect_right(catalog, (high,))` trả về vị trí **đầu** nhóm giá `high`, làm loại bỏ hết sản phẩm có giá đúng bằng `high`.

## 5. Big-O

- `in_range`, `below`, `at_least`: `O(log n)` để tìm biên bằng `bisect_left`, cộng `O(k)` để sao chép lát cắt `k` phần tử trả về.
- `suggest`: `O(log n)`.
- `add_product`: `O(log n)` để tìm vị trí chèn bằng `bisect_left`, cộng `O(n)` để `insert` vào list.
