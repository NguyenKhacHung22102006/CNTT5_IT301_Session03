# Phân tích lỗi: giao dịch lớn nhất tháng

## 1. largest([]) và cơ sở đúng

`largest([])` truy cập `transactions[0]` nhưng danh sách không có phần tử, nên gây `IndexError`. Cơ sở đầu tiên phải là danh sách rỗng và trả `None`; sau đó danh sách một phần tử mới trả phần tử đó.

```python
if not transactions:
    return None
if len(transactions) == 1:
    return transactions[0]
```

## 2. Cây lời gọi

| List | Số lời gọi |
|---|---|
| [1, 2, 3] (tăng dần) | Cây gọi đệ quy hai lần ở mỗi phần tử. Tổng: `1 + 2 + 4 = 7` lời gọi. |
| [3, 2, 1] (giảm dần) | Các lời gọi tăng dần theo cây: mã gọi phần còn lại một lần trong điều kiện, rồi vì điều kiện đúng không gọi lại ở câu lệnh trả về. Cây có `3` lời gọi: `[3,2,1]`, `[2,1]`, `[1]`. |

## 3. Số lời gọi đo được với list tăng dần

| Độ dài | Số lời gọi |
|---|---|
| 10 | `2^10 - 1 = 1023` |
| 15 | `2^15 - 1 = 32767` |
| 20 | `2^20 - 1 = 1048575` |

Vì sao list giảm dần nhanh: ở mỗi tầng, điều kiện so sánh đúng (phần tử đầu là phần tử lớn nhất của phần còn lại), vì vậy câu lệnh `return largest(transitions[1:])` ở nhánh cuối không được thực thi. Mỗi tầng chỉ còn một lời gọi để tính phần còn lại, nên số lời gọi giảm còn n.

## 4. Phần ghép mới; số lời gọi; Big-O

Phần còn lại chỉ được tính một lần và lưu trong biến:

```python
largest_rest = largest(transactions[1:])
if transactions[0] >= largest_rest:
    return transactions[0]
return largest_rest
```

Sau khi sửa, một list dài n có n lời gọi và so sánh. Thời gian đệ quy không tính chi phí lát cắt là O(n); bộ nhớ lời gọi đệ quy là O(n).

## 5. Chi phí sao chép lát cắt

Ở mỗi lời gọi, `transactions[1:]` tạo một lát cắt mới chứa các phần tử còn lại. Chi phí tạo lát cắt giảm dần từ n - 1, n - 2, ..., 1, nên tổng phần tử sao chép là:

`(n - 1) + (n - 2) + ... + 1 = n(n - 1)/2`

Do đó, tổng thời gian (bao gồm việc tạo lát cắt) là O(n²). Với chỉ vài trăm giao dịch vẫn có thể chấp nhận; nhưng có thể tránh bằng đầu chỉ mục nếu cần tối ưu hơn.

## 6. Bộ dữ liệu thử

| Đầu vào | Kết quả mong đợi | Kết quả sau khi sửa |
|---|---|---|
| `[]` | `None` | `None` |
| `[75000]` | `75000` | `75000` |
| `[10000, 20000, 30000]` | `30000` | `30000` |
| `[30000, 30000, 10000]` | `30000` | `30000` |
