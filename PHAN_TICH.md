# Phân tích lỗi: bảng trạng thái xe

## 1. Chạy tay kịch bản (mã hiện tại)

`XE1001` và `XE1009` cùng rơi vào ô 5. Lệnh `put` thứ ba thêm `XE1002` vào ô khác nên ô 5 không thay đổi.

| Lệnh | Ô 5 sau lệnh | _size |
|---|---|---:|
| `put("XE1001", "Sẵn sàng")` | `[('XE1001', 'Sẵn sàng')]` | 1 |
| `put("XE1009", "Sẵn sàng")` | `[('XE1001', 'Sẵn sàng'), ('XE1009', 'Sẵn sàng')]` | 2 |
| `put("XE1002", "Đang sạc")` | `[('XE1001', 'Sẵn sàng'), ('XE1009', 'Sẵn sàng')]` | 3 |
| `put("XE1001", "Đang chở khách")` | `[('XE1001', 'Sẵn sàng'), ('XE1009', 'Sẵn sàng'), ('XE1001', 'Đang chở khách')]` | 4 |
| `put("XE1001", "Sẵn sàng")` | `[('XE1001', 'Sẵn sàng'), ('XE1009', 'Sẵn sàng'), ('XE1001', 'Đang chở khách'), ('XE1001', 'Sẵn sàng')]` | 5 |
| `put("XE1009", "Đang chở khách")` | `[('XE1001', 'Sẵn sàng'), ('XE1009', 'Sẵn sàng'), ('XE1001', 'Đang chở khách'), ('XE1001', 'Sẵn sàng'), ('XE1009', 'Đang chở khách')]` | 6 |

## 2. Gán pair = ... và phần tử trong ô

Trong `for pair in bucket`, `pair` là biến cục bộ đang tham chiếu đến phần tử hiện tại của ô. Lệnh `pair = [code, status]` chỉ làm biến `pair` tham chiếu sang list mới, không thay phần tử đang nằm trong `bucket`.

Trước phép gán:

```text
bucket[0] ─────┐
               v
             ('XE1001', 'Sẵn sàng')
pair ──────────┘
```

Sau `pair = [code, status]`:

```text
bucket[0] ───────> ('XE1001', 'Sẵn sàng')
pair ────────────> ['XE1001', 'Đang chở khách']
```

Phần tử trong ô vẫn là tuple cũ; chỉ tên biến `pair` đổi đối tượng được tham chiếu.

## 3. Vì sao thêm cặp mới mỗi lần cập nhật

Sau lệnh gán, vòng `for` tiếp tục rồi kết thúc. Hàm không có `return` hoặc `break`, nên luôn chạy `bucket.append((code, status))` và `self._size += 1`. Vì vậy mỗi lần cập nhật lại thêm một tuple mới và tăng số xe, dù mã xe đã tồn tại.

Cách sửa đúng là cập nhật trực tiếp `pair[1] = status` rồi `return`. Nếu duyệt hết ô mà không tìm thấy mã xe thì mới `bucket.append([code, status])` và tăng `_size`.

## 4. Vì sao get trả trạng thái cũ

`get` duyệt ô từ đầu và trả về ngay khi gặp cặp đầu tiên có mã trùng. Do các bản ghi cũ vẫn còn ở đầu ô, `get` trả trạng thái cũ.

Nếu đổi `get` để trả cặp cuối cùng khớp mã thì có thể đọc được trạng thái mới nhất, nhưng các cặp trùng, `_size` bị tăng sai và `count_status` vẫn đếm cả trạng thái cũ. Đây không phải cách sửa đúng vì dữ liệu trong bảng vẫn sai và tiếp tục phình ra.

## 5. Chỉ sửa một dòng thì lỗi gì xuất hiện

Nếu chỉ đổi `pair = [code, status]` thành `pair[1] = status` mà vẫn giữ cách thêm tuple hiện tại, khi cập nhật một xe đã có, `pair` vẫn tham chiếu tới tuple được thêm trước đó. Tuple không cho phép gán phần tử, nên Python báo:

```text
TypeError: 'tuple' object does not support item assignment
```

Vì vậy cần đồng thời lưu cặp dưới dạng list `[code, status]` ngay từ lúc thêm mới.

## 6. Số cặp mỗi xe; ô dài nhất trước và sau khi sửa

Sau khi sửa, mỗi mã xe chỉ chiếm đúng **một cặp list** trong bảng, bất kể được cập nhật bao nhiêu lần.

Ví dụ 100 mã liên tiếp `XE1000` đến `XE1099`, bảng có 8 ô và mỗi xe được cập nhật 100 lần:

- Mã hiện tại bị lỗi tạo 10.000 cặp. Với cách băm đang dùng, ô dài nhất có 14 mã khác nhau × 100 lần cập nhật = **1.400 cặp**.
- Sau khi sửa, ô dài nhất chỉ có **14 cặp**, tương ứng 14 mã xe khác nhau.

Số ô dài nhất phụ thuộc tập mã xe và `capacity`; con số trên dùng đúng dải mã ví dụ đã nêu và `capacity=8` mặc định.

## 7. Chi phí của count_status

`count_status` duyệt tất cả các ô và mọi cặp trong từng ô. Nếu bảng có `m` cặp đang lưu thì hàm duyệt đúng `m` cặp, độ phức tạp là `O(capacity + m)`; với số ô cố định có thể xem là `O(m)`.

Khi `put` bị lỗi, mỗi lần cập nhật lại tạo thêm cặp nên `m` tăng theo số lần cập nhật, không còn theo số xe khác nhau. Vì màn hình gọi `count_status` mỗi giây, hàm phải quét ngày càng nhiều cặp thừa và chậm dần trong ca.

## 8. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Sau khi sửa |
|---|---|---|
| Cập nhật `XE1001` lần lượt thành `Sẵn sàng`, `Đang sạc`, `Đang chở khách` | `size() = 1`, `get("XE1001") = "Đang chở khách"`, ô chỉ có `['XE1001', 'Đang chở khách']` | Đạt |
| Thêm `XE1001`, `XE1009` rồi cập nhật `XE1009` thành `Đang sạc` | Hai mã cùng ô 5, `size() = 2`, trạng thái lần lượt là `Sẵn sàng` và `Đang sạc`, ô có 2 cặp list | Đạt |
| Tra `XE9999` với `default="Không có"` | `get("XE9999", "Không có")` trả `Không có` | Đạt |
| Cập nhật nhiều lần 100 xe giữa hai trạng thái | `size() = 100`; mỗi xe có một cặp; `count_status` cộng lại bằng 100 (mỗi trạng thái 50 xe ở lượt cập nhật cuối) | Đạt |
