# Phân tích lỗi: trung bình trượt lượt tìm kiếm

## 1. Chạy tay mã hiện tại với k = 3

Mã cũ tính tổng ba giờ đầu là 165, rồi mỗi vòng chỉ cộng thêm giờ mới. Vì vậy, `total` không còn là tổng của đúng ba giờ gần nhất.

| i | counts[i] | total sau vòng | Tổng đúng của cửa sổ |
|---:|---:|---:|---:|
| 3 | 120 | 285 | 245 |
| 4 | 90 | 375 | 280 |
| 5 | 60 | 435 | 270 |
| 6 | 30 | 465 | 180 |
| 7 | 85 | 550 | 175 |

Tổng đúng ở cột cuối lần lượt ứng với các cửa sổ `[55, 70, 120]`, `[70, 120, 90]`, `[120, 90, 60]`, `[90, 60, 30]` và `[60, 30, 85]`.

## 2. Vì sao tổng chỉ tăng?

Dòng `total += counts[i]` chỉ cộng lượt tìm kiếm của giờ mới. Nó thiếu thao tác trừ lượt tìm kiếm vừa rời khỏi cửa sổ, trái với bước B3 của giải thuật. Ở vòng `i = 3`, cần trừ `counts[i - k]`, tức `counts[0] = 40`. Do đó tổng mới là `165 + 120 - 40 = 245`.

## 3. Vì sao k = 8 vẫn cho kết quả đúng?

Với tám giờ và `k = 8`, chỉ có một cửa sổ. Hàm tính tổng ban đầu `sum(counts[:8])` đúng bằng 550 và vòng lặp không chạy, nên không lộ lỗi cập nhật cửa sổ. Bộ thử chỉ kiểm tra trường hợp một cửa sổ sẽ bỏ sót lỗi; cần có dữ liệu tạo ra nhiều lần trượt, chẳng hạn `k = 3`.

## 4. k lớn hơn số giờ

Với `k = 9`, lát cắt `counts[:9]` vẫn lấy được cả tám phần tử. Mã cũ tạo kết quả `[550]`, rồi `moving_average` chia 550 cho 9; vì thế dòng in ra là `TB 9 giờ: 61.1`.

Đặc tả yêu cầu trả `[]`, vì tám giờ không thể tạo thành cửa sổ đủ chín giờ. Danh sách rỗng biểu diễn đúng việc không có cửa sổ nào và cho phép `average_line` in `(không đủ dữ liệu)`. Trường hợp này khác với `k <= 0`, vốn là đầu vào không hợp lệ.

## 5. k = 0

`window_sums` cũ không từ chối `k = 0`: nó tạo các tổng cộng dồn, sau đó `moving_average` gặp phép chia cho 0 và phát sinh `ZeroDivisionError`. Nên kiểm tra `k` ngay trong `window_sums`, là nơi định nghĩa cửa sổ và được cả các hàm phía trên sử dụng. Báo `ValueError("k phải lớn hơn 0")` tại đó ngăn lỗi khó hiểu và giữ hành vi nhất quán.

## 6. Chạy tay sau khi sửa với k = 3

Mỗi lần trượt, tổng mới bằng tổng cũ cộng giờ mới rồi trừ giờ vừa ra khỏi cửa sổ:

`165 → 165 + 120 - 40 = 245 → 245 + 90 - 55 = 280 → 280 + 60 - 70 = 270 → 270 + 30 - 120 = 180 → 180 + 85 - 90 = 175`.

Sáu tổng là **165, 245, 280, 270, 180, 175**. Trung bình cao nhất là `280 / 3 = 93.3` (làm tròn một chữ số thập phân), ở ba giờ thứ 3–5 của dãy: 70, 120 và 90 lượt tìm kiếm.

## 7. Số phép tính và độ phức tạp

Với `n = 200.000` và `k = 50.000`, có `n - k + 1 = 150.001` cửa sổ. Tính lại từng cửa sổ cần khoảng `150.001 × 50.000 = 7.500.050.000` phép cộng, độ phức tạp `O(nk)`.

Cửa sổ trượt tính tổng đầu tiên bằng khoảng 50.000 phép cộng; 150.000 lần dịch tiếp theo mỗi lần cần một phép cộng và một phép trừ, tổng khoảng **350.000 phép toán số học**. Độ phức tạp là `O(n)`.

## 8. Bộ dữ liệu thử

Các kết quả chạy thật dưới đây được kiểm tra sau khi sửa:

| Dữ liệu thử | Kết quả mong đợi | Kết quả chạy thật |
|---|---|---|
| `counts = [7, 9, 12]`, `k = 1` | `[7, 9, 12]` | `[7, 9, 12]` |
| `counts = [7, 9, 12]`, `k = n = 3` | `[28]` | `[28]` |
| `counts = [7, 9, 12]`, `k = n + 1 = 4` | `[]` | `[]` |
| `counts = []`, `k = 1` | `[]` | `[]` |
| `counts = [7, 9, 12]`, `k = 0` | `ValueError("k phải lớn hơn 0")` | `ValueError("k phải lớn hơn 0")` |
