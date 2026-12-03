# Phân tích lỗi: điểm thưởng chuỗi ngày điểm danh

## 1. Ba câu hỏi kiểm tra cho streak_points (mã hiện tại)

| Câu hỏi | Trả lời | Đúng / Sai | Dòng lệnh |
|---|---|---|---|
| 1. Cơ sở trả đúng chưa? | Cơ sở chỉ có `n == 1`, nên mã thiếu cơ sở `n == 0` và còn trả sai 1 ngày là `0` thay vì `100`. | Sai | `if n == 1: return 0` |
| 2. Phần ghép đúng chưa? | `+ n` cộng số nguyên thường, không cộng `100 * n` cho điểm của ngày thứ n. | Sai | `streak_points(n - 1) + n` |
| 3. Có tiến về cơ sở không? | Với `n >= 1`, lời gọi giảm `n` có tiến tới cơ sở. Với `n == 0`, không gặp cơ sở nên gọi `n = -1, -2, ...` mãi. | Sai với n = 0 | `streak_points(n - 1)` |

## 2. Chạy tay streak_points(3)

| Lời gọi | Gọi tiếp | Giá trị trả về |
|---|---|---|
| `streak_points(3)` | `streak_points(2)` | `streak_points(2) + 3 = 5` |
| `streak_points(2)` | `streak_points(1)` | `streak_points(1) + 2 = 2` |
| `streak_points(1)` | không gọi nữa | `0` |
| kết quả | quay lên `2 + 3` | `2 + 3 = 5` |

`streak_points(3)` ra 5 vì mã cộng `3 + 2 + 0`, tức cộng các chỉ số ngày thay vì cộng `300 + 200 + 100`.

## 3. streak_points(0) và cách sửa trường hợp cơ sở

Với `streak_points(0)`, điều kiện `n == 1` sai; mã gọi `streak_points(-1)`, rồi tiếp tục gọi `streak_points(-2)`, `streak_points(-3)`, ... và không bao giờ gặp cơ sở. Cần thêm:

```python
if n == 0:
    return 0
```

Sau đó giữ cơ sở `n == 1: return 100`.

## 4. Phần ghép đúng

Ngày thứ n được `100 * n` điểm. Vì vậy:

```python
return streak_points(n - 1) + 100 * n
```

## 5. Ba câu hỏi kiểm tra cho count_digits

| Câu hỏi | Trả lời |
|---|---|
| Cơ sở trả đúng chưa? | Cơ sở cũ `if n < 10: return 0` sai: số có một chữ số phải trả `1`. |
| Phần ghép đúng chưa? | Bỏ chữ số cuối bằng `n // 10` rồi cộng `1` cho chữ số vừa bỏ là đúng. |
| Có tiến về cơ sở không? | Có, vì `n // 10 < n` và cuối cùng đạt `n < 10`. |

Cấu trúc cơ sở đã sửa: số có một chữ số, kể cả `n = 1` hoặc `n = 9`, trả `1`.

## 6. Số lần gọi đệ quy và Big-O

Với chuỗi n ngày, `streak_points(n)` gọi n lần đệ quy xuống các tầng `n, n - 1, ..., 1, 0`. Số tầng và số phép cộng là O(n); không gian lời gọi chồng chéo cũng O(n).

## 7. Bộ dữ liệu thử

| Hàm | Đầu vào | Kết quả mong đợi | Kết quả sau khi sửa |
|---|---|---|---|
| `streak_points` | `0` | `0` | `0` |
| `streak_points` | `1` | `100` | `100` |
| `streak_points` | `7` | `2800` | `2800` |
| `count_digits` | `7` | `1` | `1` |
| `count_digits` | `45000` | `5` | `5` |
| `count_digits` | `1250000` | `7` | `7` |
