# Phân tích lỗi: báo giá kỳ lưu trú theo giá từng đêm

## 1. Mảng cộng dồn hiện tại và mảng đúng

Với tuần mẫu, `build_prefix` hiện tại in ra:

```text
[800, 1600, 2550, 3750, 4950, 5750, 6500]
```

Mảng đúng là `[0, 800, 1600, 2550, 3750, 4950, 5750, 6500]`. Mảng hiện tại thiếu `0` ở đầu nên mọi vị trí bị lệch một; đồng thời thiếu phần tử tổng cuối cùng ở vị trí 7. Mảng cộng dồn cần có độ dài bằng số đêm cộng một.

## 2. stay_total(prefix, 2, 5) đang cộng những đêm nào

Với mảng hiện tại, `prefix[5] - prefix[2] = 5750 - 2550 = 3200`. Vì thiếu phần tử 0 đầu mảng, hai vị trí này tương ứng với tổng sáu đêm đầu trừ tổng ba đêm đầu: thực tế là đêm 3, 4 và 5, giá `1200 + 1200 + 800 = 3200`. Đáng lẽ khách ở đêm 2, 3 và 4, tổng là `950 + 1200 + 1200 = 3350`.

## 3. IndexError khi đặt cả tuần; ví dụ đúng do may mắn

Mảng hiện tại chỉ dài 7, vì vậy `prefix[7]` không tồn tại và `stay_total(prefix, 0, 7)` gây `IndexError`. Nhận 0 trả 1 vẫn chạy vì cả hai chỉ số 0 và 1 nằm trong mảng; phép trừ `prefix[1] - prefix[0] = 1600 - 800 = 800` tình cờ bằng giá đêm đầu khi hai đêm đầu đều có giá 800. Nếu đêm 1 có giá 950 (đêm 0 vẫn 800), dòng hiện tại sẽ in `Nhận 0, trả 1: 2 đêm, 950 nghìn đồng`: tiền đang tính nhầm đêm 1, trong khi số đêm cũng bị cộng thừa.

## 4. Lỗi số đêm

Trong `report`, dòng `nights = checkout - checkin + 1` làm số đêm thừa một; phải là `checkout - checkin`. Khách nhận 2 trả 5 ở các đêm 2, 3, 4, không tính đêm 5.

## 5. Chạy tay sau khi sửa

Mảng cộng dồn đúng có `prefix[5] = 4950`, `prefix[6] = 5750`, `prefix[0] = 0`, và `prefix[7] = 6500`:

- `stay_total(prefix, 5, 6) = prefix[6] - prefix[5] = 5750 - 4950 = 800`.
- `stay_total(prefix, 0, 7) = prefix[7] - prefix[0] = 6500 - 0 = 6500`.

## 6. 10.000 lượt báo giá trên 365 đêm

Nếu mỗi báo giá cộng trực tiếp toàn bộ 365 đêm trong trường hợp xấu nhất, cần khoảng `365 × 10.000 = 3.650.000` phép cộng. Với mảng cộng dồn, dựng mảng một lần cần khoảng 365 phép cộng; mỗi báo giá sau đó cần một phép trừ (10.000 phép trừ cho 10.000 lượt).

## 7. Độ phức tạp

`build_prefix` duyệt một lần qua n đêm nên có thời gian `O(n)`. `stay_total` chỉ thực hiện một phép trừ nên có thời gian `O(1)`. Mảng cộng dồn cần `n + 1` phần tử, tức bộ nhớ phụ `O(n)`.

## 8. Bộ dữ liệu thử

Các dòng sau đã được đối chiếu bằng kết quả chạy thật sau khi sửa:

| Nhận, trả | Kết quả mong đợi (cộng tay) | Kết quả sau khi sửa |
|---|---|---|
| 0, 1 (một đêm đầu tuần) | Đêm 0: 800; tổng 800, 1 đêm | `Nhận 0, trả 1: 1 đêm, 800 nghìn đồng` |
| 3, 4 (một đêm cuối tuần) | Đêm 3: 1200; tổng 1200, 1 đêm | `Nhận 3, trả 4: 1 đêm, 1200 nghìn đồng` |
| 0, 7 (cả tuần) | 800 + 800 + 950 + 1200 + 1200 + 800 + 750 = 6500, 7 đêm | `Nhận 0, trả 7: 7 đêm, 6500 nghìn đồng` |
| 6, 7 (đêm cuối cùng) | Đêm 6: 750; tổng 750, 1 đêm | `Nhận 6, trả 7: 1 đêm, 750 nghìn đồng` |
| 2, 4 (hai đêm giá khác nhau) | Đêm 2 và 3: 950 + 1200 = 2150, 2 đêm | `Nhận 2, trả 4: 2 đêm, 2150 nghìn đồng` |
