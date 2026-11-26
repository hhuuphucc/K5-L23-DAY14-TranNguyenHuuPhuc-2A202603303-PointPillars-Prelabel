# Báo cáo Day 14 — Trần Nguyễn Hữu Phúc — 2A202603303

- Mã học viên dùng với `--student`: `303`
- `seed_tag` trong `frames_A.txt`: `82ac3100fd`

## 1. Dự đoán trước sweep (bước 5b)

Ghi **trước** khi chạy `scripts/pp_sweep.py`, rồi commit và push ngay (lịch sử commit là bằng chứng thời điểm viết). Không sửa phần này sau khi có kết quả.

- Tham số tôi nghĩ giảm công sửa nhiều nhất: `score_thr` (tăng lên mức vừa phải khoảng `0.3`–`0.4`, kết hợp cân nhắc `min_points`).
- Vì sao (nhìn ảnh BEV tập A: box thừa nhiều hay box sót nhiều?):
  - Trên 3 ảnh BEV tập A (`s01f36`, `s02f46`, `s05f24`), mô hình gốc (`score_thr=0.1`, `min_points=0`) sinh ra **117 box** nhưng chỉ **32 box** khớp nhãn tham chiếu (`GT = 38` trong 50 m), dẫn đến **85 box thừa cần xóa** (tốn `85 × 0.3 = 25.5` điểm, chiếm ~81% tổng chi phí gốc `31.5`), trong khi chỉ có **6 box bị sót cần thêm** (`6 × 1.0 = 6.0` điểm) và `0` box sửa.
  - Phần lớn các box thừa trên BEV là nhiễu ở hàng cây, dải phân cách, bụi rậm hoặc xe hai bánh dựng trên vỉa hè không có người lái (đặc biệt nhiều `Cyclist` giả ở `s01f36` và `Car` giả dọc dải phân cách ở `s02f46`). Do đó, tăng `score_thr` (và lọc nhẹ `min_points`) sẽ cắt mạnh được số box thừa (`-0.3`/box). Tuy nhiên, vì mỗi box thật bị sót phạt tới `1.0` điểm (gấp >3 lần box thừa), nếu tăng ngưỡng quá cao (ví dụ `0.5`) có thể làm rơi các xe/người thật ở xa hoặc ít điểm, nên mức trung bình (`~0.3`–`0.4`) nhiều khả năng đạt chi phí thấp nhất.

## 2. Tập A: sửa tay và tune

| Cấu hình | Xóa | Thêm | Sửa | Chi phí |
|---|---:|---:|---:|---:|
| Gốc | 85 | 6 | 0 | 31.5 |
| `best_config.json` | 13 | 13 | 0 | 16.9 |

- Tham số đã đổi trong `best_config.json`: `score_thr: 0.1 -> 0.5` (`min_points` giữ ở `0`; tại `score_thr = 0.5`, cả 3 mức `min_points = 0, 5, 10` đều cho cùng chi phí `16.9`).
- Kết quả leave-one-out (dán các dòng `scripts/pp_sweep.py` in ra):
  ```text
  s01f36: cấu hình chọn {'score_thr': '0.5', 'min_points': '0'} → 5.5 (tốt nhất có thể 5.5)
  s02f46: cấu hình chọn {'score_thr': '0.5', 'min_points': '0'} → 2.2 (tốt nhất có thể 2.2)
  s05f24: cấu hình chọn {'score_thr': '0.5', 'min_points': '0'} → 9.2 (tốt nhất có thể 8.0)
  ```
- Cấu hình có ổn định trên từng frame không? Vì sao tôi vẫn chọn (hoặc không chọn) nó:
  - Trên `s01f36` và `s02f46`, cấu hình `score_thr=0.5` đạt đúng mức tốt nhất có thể (`5.5` và `2.2`). Riêng trên `s05f24`, chi phí là `9.2` (kém hơn `oracle = 8.0` tại `score_thr=0.4` là `1.2` điểm) do ngưỡng `0.5` làm sót thêm một số vật thể thật ở frame đông đối tượng.
  - Tôi vẫn dùng `best_config.json` (`score_thr=0.5`) theo kết quả chọn tổng thể của `pp_sweep.py` vì nó đạt tổng chi phí thấp nhất trên cả 3 frame tập A (`16.9` so với `20.1` ở `0.4`), đồng thời ghi nhận giới hạn rủi ro bỏ sót ở các frame đông xe/xe máy khi sang tập B.

## 3. Trước/sau (bước 8)

![so sánh](../../d14_303/compare/s05f24.jpg)

- `scripts/pp_compare.py` báo **giảm 46%** công sửa trên tập A (từ `31.5` xuống `16.9`; từng frame: `s01f36` `10.0 → 5.5`, `s02f46` `10.2 → 2.2`, `s05f24` `11.3 → 9.2`).
- Dự đoán ở mục 1 đúng hay sai? Giải thích bằng số box xóa/thêm/sửa:
  - **Đúng về hướng và tham số quyết định nhất, nhưng lệch nhẹ ở mức ngưỡng tối ưu:** Dự đoán `score_thr` là tham số giảm chi phí mạnh nhất hoàn toàn chính xác (`min_points` chỉ giảm rất ít ở `score_thr` thấp và không đổi gì ở `score_thr >= 0.4`). Tuy nhiên ở bước 5b tôi đoán mức tối ưu khoảng `0.3–0.4`, trong khi thực tế `score_thr=0.5` lại cho tổng chi phí thấp hơn (`16.9` vs `20.1` tại `0.4`).
  - **Giải thích theo số đo:** Khi nâng `score_thr` từ `0.1` lên `0.5`, số hộp thừa cần **xóa giảm từ `85` xuống `13`** (giảm `72` hộp → tiết kiệm `72 × 0.3 = 21.6` điểm), lớn hơn phần phạt tăng thêm do số hộp bị sót phải **thêm tăng từ `6` lên `13`** (tăng `7` hộp → tăng `7 × 1.0 = 7.0` điểm; `sửa` giữ nguyên `0`), nên tổng chi phí vẫn giảm ròng `14.6` điểm. Riêng trên ảnh `s05f24.jpg` thấy rõ sự đánh đổi này: hộp đỏ cần xóa giảm từ `21 → 4`, nhưng hộp xanh dương bị sót tăng từ `5 → 8`.

## 4. Tập B

Số đo từ `scripts/pp_prelabel.py --frames d14_303/frames_B.txt --config d14_303/best_config.json --gt d14_303/ref_B.json`:

| Xóa | Thêm | Sửa | Chi phí |
|---:|---:|---:|---:|
| 36 | 18 | 0 | 28.8 |

*(Tổng trên 12 frame trong bán kính 50 m: `GT = 133`, dự đoán `151`, khớp `115`.)*

- Loại box tốn công sửa nhất ở tập B:
  - Xét tổng chi phí theo từng lớp, **`Car`** (`11.0` điểm: xóa `20`, thêm `5`) và **`Cyclist`** (`9.2` điểm: xóa `14`, thêm `5` — nhiều box thừa do xe máy/xe đạp dựng không có người hoặc nhiễu lề đường) chiếm phần lớn nhất.
  - Xét riêng nhóm thao tác đắt nhất là **thêm mới vật bị sót (`1.0` điểm/box, tổng `18.0` trên `28.8` điểm)**, đáng chú ý là toàn bộ **`4 Truck` + `3 Bus`** (`7.0` điểm) đều bị model bỏ sót do không có trong 3 lớp của KITTI, bên cạnh `5 Car`, `5 Cyclist` và `1 Pedestrian` bị rớt khi dùng ngưỡng `score_thr=0.5` (nặng nhất ở frame `s01f52` với `6` box phải thêm, chi phí `7.2`).

## 5. Giới hạn

- **Tập tune nhỏ (3 frame), dễ overfit ngưỡng điểm:** Kết quả leave-one-out trên tập A đã cho thấy `score_thr=0.5` không tối ưu trên `s05f24` (`9.2` so với `oracle = 8.0` tại `0.4`). Khi đưa sang 12 frame tập B, ngưỡng `0.5` cắt bớt được nhiều nhiễu nhưng làm tăng số vật thật bị sót (`18` box phải thêm, chiếm `62.5%` tổng chi phí tập B).
- **Lệch miền dữ liệu KITTI (64 tia, 3 lớp) → VF (40 tia, 5 lớp):** Model không học trực tiếp `Truck` và `Bus` (chỉ suy diễn từ box `Car` qua luật kích thước nên dễ bỏ sót hoặc không tách được xe lớn), đồng thời mật độ 40 tia thưa hơn và thói quen đậu xe máy sát lề đường khiến model vừa bỏ sót người/xe nhỏ vừa sinh nhiều `Cyclist` giả.
- **Chi phí chỉ là công thức quy ước, không phải thời gian sửa thật:** Trọng số `0.3·xóa + 1.0·thêm + 0.5·sửa` trong bán kính `50 m` dùng để so sánh tương đối giữa các cấu hình (và bỏ qua lỗi ngược đầu `180°` trong `edit`, dù trên CVAT vẫn phải xoay lại), không thể quy đổi thành "tiết kiệm X giờ công".
