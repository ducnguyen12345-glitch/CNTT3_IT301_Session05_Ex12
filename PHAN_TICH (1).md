# Phân tích và thiết kế: dọn danh sách đơn tại chỗ

## 1. Input / Output

| Hàm | Đầu vào (kiểu dữ liệu) | Trả về khi hợp lệ | Trả về trong các bẫy |
|---|---|---|---|
| `remove_cancelled` | orders: list chứa các tuple (mã đơn, trạng thái) | số đơn đã hủy và xóa khỏi list | Không có đơn hủy: trả 0; tất cả đơn bị hủy: trả số đơn ban đầu, list thành []; đơn hủy liền nhau vẫn xóa đủ |
| `keep_last` | orders: list; k: số nguyên | Số đơn đã bỏ, list chỉ còn k đơn cuối | k >= len(orders): trả 0; k <= 0: xóa hết và trả số đơn ban đầu |
| `cleanup_message` | orders: list; k: số nguyên | Chuỗi thông báo số đơn hủy, số đơn cũ bị bỏ và số đơn còn lại | List rỗng vẫn trả thông báo với các số liệu bằng 0 phù hợp |

## 2. Bản cũ: vì sao bỏ sót, số tham chiếu phải dịch
Giả sử bản cũ viết:
    for order in orders:
        if is_cancelled(order[1]):
            orders.remove(order)
Chạy tay:
| Lần | Đơn đang xét | Thao tác | List sau thao tác |
|---|---|---|---|
| 1 | GF1 |	Không xóa |	GF1, GF2, GF3, GF4 |
| 2 | GF2 |	Xóa GF2 | GF1, GF3, GF4 |
| 3 | GF4 |	Không xóa |	GF1, GF3, GF4 |
Vấn đề: Sau khi xóa GF2, GF3 dịch từ vị trí 2 sang vị trí 1. Nhưng vòng lặp chuyển sang vị trí tiếp theo nên GF3 bị bỏ qua. Mỗi lần remove() phải tìm phần tử cần xóa và dịch các phần tử phía sau sang trái.

Ví dụ xóa GF2:
- GF3 dịch sang trái 1 vị trí.
- GF4 dịch sang trái 1 vị trí.
Xóa GF3 tiếp theo nếu thực hiện riêng cũng phải tìm lại và dịch các phần tử phía sau
==> Cách cũ vừa dễ sai vừa tốn thời gian khi có nhiều đơn hủy

## 3. Cách dọn một lượt; chạy tay ví dụ
Sử dụng hai biến chỉ số:
- read_index: vị trí đang đọc đơn hàng.
- write_index: vị trí ghi đơn hàng hợp lệ tiếp theo.
Nguyên tắc:
1. Duyệt từng đơn bằng read_index
2. Nếu đơn chưa hủy, ghi nó vào vị trí write_index
3. Tăng write_index sau khi ghi
4. Nếu đơn đã hủy, bỏ qua
5. Kết thúc vòng lặp, xóa phần thừa từ write_index đến cuối list

| Bước | Chỉ số đọc | Chỉ số ghi | List |
|---|---|---|---|
| Ban đầu | - | 0 | GF1, GF2, GF3, GF4, GF5, GF6, GF7 |
| Đọc GF1 | 0 | 1 | GF1, GF2, GF3, GF4, GF5, GF6, GF7 |
| Đọc GF2 (hủy) | 1 | 1 | GF1, GF2, GF3, GF4, GF5, GF6, GF7 |
| Đọc GF3 (hủy) | 2 | 1 | GF1, GF2, GF3, GF4, GF5, GF6, GF7 |
| Đọc GF4 | 3 | 2 | GF1, GF4, GF3, GF4, GF5, GF6, GF7 |
| Đọc GF5 | 4 | 3 | GF1, GF4, GF5, GF4, GF5, GF6, GF7 |
| Đọc GF6 (hủy) | 5 | 3 | GF1, GF4, GF5, GF4, GF5, GF6, GF7 |
| Đọc GF7 | 6 | 4 | GF1, GF4, GF5, GF7, GF5, GF6, GF7 |
| Xóa phần thừa | - | 4 | GF1, GF4, GF5, GF7 |
==> Kết quả: xóa 3 đơn hủy, giữ lại 4 đơn theo đúng thứ tự


## 4. keep_last có ghi đè không
Không. Với 7 phần tử và k = 3, chỉ số đọc lần lượt là 4, 5, 6; chỉ số ghi lần lượt là 0, 1, 2. Ở mọi lần, chỉ số ghi nhỏ hơn chỉ số đọc. Thao tác ghi chỉ chạm vào vùng bên trái đã đọc xong, không ghi đè lên phần tử nguồn ở phía sau chưa đọc.

Sau khi dời xong, del orders[k:] xóa phần đuôi. Trường hợp k <= 0, xóa toàn bộ bằng del orders[:]; trường hợp k >= len(orders), không cần thay đổi list.

Một cách viết list comprehension như:
orders = [o for o in orders if not is_cancelled(o[1])]

tạo ra một đối tượng list mới. Nếu same = orders được gán trước đó, sau phép gán trên same is orders sẽ là False, vì same vẫn trỏ tới list cũ. Do đó cách này không đáp ứng yêu cầu sửa tại chỗ.

## 5. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Kết quả chạy thật |
|---|---|---|
| GF1 DONE, GF2 CANCELLED, GF3 cancelled, GF4 DONE | Xóa 2; còn GF1, GF4 | Xóa 2; còn GF1, GF4 |
| GF1 DONE, GF2 DONE | Xóa 0; giữ nguyên | Xóa 0; giữ nguyên |
| GF1 DONE, GF2 DONE, GF3 DONE; k = 5 | Bỏ 0; giữ cả 3 đơn | Bỏ 0; giữ cả 3 đơn |
| GF1 DONE, GF2 DONE, GF3 DONE; k = 0 | Bỏ 3; list rỗng | Bỏ 3; list rỗng |
| GF1 DONE, GF2 DONE, GF3 DONE; k = -2 | Bỏ 3; list rỗng | Bỏ 3; list rỗng |
| GF1 CANCELLED, GF2 cancelled | Xóa 2; list rỗng | Xóa 2; list rỗng |
| 7 đơn trong kịch bản; k = 3 | Xóa 3 đơn hủy; bỏ 1 đơn cũ; còn GF4, GF5, GF7 | Xóa 3 đơn hủy; bỏ 1 đơn cũ; còn GF4, GF5, GF7 |
| 200.000 đơn, trạng thái hủy khi chỉ số chia hết cho 3; k = 1000 | Xóa 66.667; bỏ 132.333; còn 1.000; đơn đầu GF198500 | Xóa 66.667; bỏ 132.333; còn 1.000; đơn đầu GF198500 |

Kiểm tra sửa tại chỗ:
    orders = [("GF1", "DONE")]
    same = orders

    remove_cancelled(orders)

    print(same is orders)  # True

Nếu viết: orders = [o for o in orders if not is_cancelled(o[1])]
thì list mới được tạo ra. Nếu gán lại biến cục bộ orders, biến same bên ngoài vẫn trỏ đến list cũ. Do đó, cách này không đáp ứng yêu cầu sửa tại chỗ

## 6. Độ phức tạp

| Cách | Thời gian | Bộ nhớ phụ |
|---|---|---|
| Bản cũ: duyệt và gọi remove | O(n^2) trong trường hợp xấu nhất do tìm kiếm và dịch phần tử lặp lại | O(1) |
| remove_cancelled | O(n): đọc mỗi đơn một lần, cắt đuôi tối đa một lần | O(1) |
| keep_last | O(n-k) khi 0 < k < n; trường hợp xấu nhất O(n) | O(1) |

Lệnh cắt đuôi:
del orders[write_index:]

Lệnh này xóa các phần tử từ write_index đến cuối list. Chi phí tối đa là O(n), nhưng không phải dịch các phần tử còn lại vì đây là phần đuôi. Do đó, tổng độ phức tạp vẫn là O(n).