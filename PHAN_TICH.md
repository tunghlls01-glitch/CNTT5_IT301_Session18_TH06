# Phân tích danh sách chờ nâng hạng Vietnam Airlines

## 1. Input và Output

| Chức năng | Dữ liệu nhập | Kết quả hợp lệ | Trường hợp lỗi |
|---|---|---|---|
| Xem ưu tiên | Chọn 1 | In danh sách mới theo thứ tự ưu tiên | Danh sách rỗng thì báo đang trống |
| Thêm | Chọn 2, nhập mã, tên, hạng, điểm, giờ dưới dạng chuỗi | Thêm vào cuối, in `Đã thêm <mã>` | Kiểm tra mã, trùng mã, tên, hạng, điểm, giờ theo thứ tự. Báo lỗi đầu tiên và giữ nguyên danh sách |
| Cấp ghế | Chọn 3, nhập số ghế | In người được nâng hạng và `Còn <n> hành khách chờ` | Danh sách trống báo đang trống. Số ghế sai hoặc ngoài 1 đến số người chờ thì báo `Số ghế phải từ 1 đến <n>` |
| Thoát | Chọn 4 | In `Tạm biệt!` và kết thúc | Lựa chọn khác được báo không hợp lệ rồi hiện lại menu |

## 2. Luồng chương trình

1. Tạo danh sách mẫu bằng `make_waitlist()`.
2. In menu và đọc lựa chọn.
3. Nếu chọn 1, gọi `priority_list` và in các dòng. Danh sách gốc giữ nguyên.
4. Nếu chọn 2, đọc thông tin và gọi `add_passenger`. Chỉ thêm khi mọi trường hợp lệ.
5. Nếu chọn 3, gọi `upgrade`. Hàm kiểm tra số ghế, lấy k người đầu danh sách ưu tiên và xóa họ khỏi danh sách chờ. Những người còn lại giữ thứ tự đăng ký.
6. Nếu chọn 4, kết thúc. Khi có lỗi dữ liệu, in thông báo và quay lại menu.

## 3. Khóa tuple và chạy tay

| Mã | Tên | Khóa |
|---|---|---|
| VN1001 | An | `(3, -52000, "06:40", "VN1001")` |
| VN1002 | Bình | `(1, -88000, "06:55", "VN1002")` |
| VN1003 | Chi | `(0, -150000, "07:20", "VN1003")` |
| VN1004 | Dũng | `(1, -88000, "06:30", "VN1004")` |
| VN1005 | Giang | `(2, -61000, "06:10", "VN1005")` |
| VN1006 | Hà | `(4, 0, "06:05", "VN1006")` |
| VN1007 | Khánh | `(1, -120000, "07:05", "VN1007")` |

## 4. Hai cách làm sai

- Nếu xếp riêng tên hạng bằng chuỗi giảm dần, thứ tự là Vàng, Titan, Thường, Bạch kim, Bạc. Thứ tự này khác bảng hạng thẻ.
- Nếu dùng khóa `(-TIER_RANK[p[2]], p[3], p[4])` với `reverse=True`, hạng và điểm đúng chiều nhưng giờ bị đảo. Trong mẫu, VN1002 đứng trước VN1004 dù check-in muộn hơn. Khóa này cũng thiếu mã để xử lý khi cùng giờ.

## 5. Độ phức tạp

- `priority_list` tạo khóa cho n người rồi sắp xếp. Thời gian trường hợp xấu nhất O(n log n), bộ nhớ phụ O(n).
- `upgrade` gọi `priority_list`, lấy k người và tạo tập mã được chọn. Lọc danh sách chờ mất O(n) trung bình. Tổng thời gian O(n log n), bộ nhớ phụ O(n).
- `TIER_RANK` là dict tra theo tên hạng. Tra cứu có thời gian trung bình O(1), giúp lấy số thứ tự mà không duyệt các hạng.
- `add_passenger` duyệt danh sách để tìm mã trùng nên mất O(n) trong trường hợp phải duyệt hết.
