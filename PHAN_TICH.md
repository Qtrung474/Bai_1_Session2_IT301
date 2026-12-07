# Phân tích lỗi: tra cứu đơn hàng theo mã

## 1. Các giá trị của i với danh sách 4 đơn; đơn không bao giờ được xét

Danh sách today có 4 đơn nên len(orders) - 1 = 3. Với điều kiện i < 3 thì i chỉ chạy các giá trị 0, 1, 2.
Đơn không bao giờ được xét là đơn cuối ở vị trí 3, mã DH1004 (Đang giao).

## 2. Bảng chạy tay lần tra DH0903

| Lượt | i | checked | Đơn đang xét | Ghi chú |
|---|---|---|---|---|
| 1 | 1 | 1 | DH0901 (Đã giao) | Không phải Đã hủy, checked lên 1, khác mã nên i lên 1 |
| 2 | 1 | 1 | DH0902 (Đã hủy) | Gặp Đã hủy nên dính continue, bỏ qua checked += 1 và i += 1 |
| 3 | 1 | 1 | DH0902 (Đã hủy) | i vẫn là 1 nên xét lại DH0902 và dính continue tiếp |

Từ lượt 2 trở đi giá trị của i không đổi nữa (cứ bằng 1 mãi).

Vì sao vòng lặp không dừng: Khi gặp đơn Đã hủy thì lệnh continue nhảy thẳng lên đầu vòng while, bỏ qua dòng i += 1 nên i đứng yên ở 1, điều kiện i < 2 lúc nào cũng đúng nên vòng lặp không dừng được.

## 3. Dòng lệnh bỏ qua i += 1 và cách viết lại thân vòng lặp

Dòng lệnh bỏ qua i += 1 là lệnh continue nằm trong nhánh kiểm tra orders[i]["status"] == "Đã hủy".

Viết lại vòng lặp để lượt nào i cũng tăng:

```python
while i < len(orders):
    checked += 1
    if orders[i]["status"] != "Đã hủy":
        if orders[i]["code"] == code:
            return i, checked
    i += 1
```

## 4. Đơn đã hủy có được cộng vào checked không

Không, vì trong code cũ đoạn kiểm tra Đã hủy và continue nằm trước dòng checked += 1 nên gặp đơn hủy là bỏ qua luôn, không cộng vào checked.

## 5. Tra mã DH0902 phải trả về gì

Phải trả về (None, 3).
Không được trả về vị trí 1 vì theo đề đơn Đã hủy coi như không có nên vị trí phải là None, còn số đơn đã xét là 3 vì phải duyệt hết cả 3 đơn trong week.

## 6. Số đơn đã xét trong trường hợp tốt nhất và xấu nhất

- Tốt nhất: xét 1 đơn, khi đơn cần tìm nằm ngay đầu danh sách (vị trí 0) và chưa bị hủy.
- Xấu nhất: xét n đơn, xảy ra khi đơn cần tìm ở cuối danh sách, hoặc không có trong danh sách, hoặc là đơn đã hủy nên phải xét hết cả n đơn.
(Nếu danh sách rỗng thì xét 0 đơn.)

## 7. Ba bộ dữ liệu thử

| Bộ | Dữ liệu | Kết quả mong đợi | Kết quả sau khi sửa |
|---|---|---|---|
| Mã có | find_order(today, "DH1004") | (3, 4) | (3, 4) |
| Mã không có | find_order(today, "DH9999") | (None, 4) | (None, 4) |
| Danh sách rỗng | find_order([], "DH1001") | (None, 0) | (None, 0) |
