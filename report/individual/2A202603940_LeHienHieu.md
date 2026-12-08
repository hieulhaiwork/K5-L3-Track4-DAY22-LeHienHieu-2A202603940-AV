# Báo cáo Day 22 · Nhánh AV · Le Hien Hieu · 2A202603940

Thí nghiệm chạy trên Windows với CPU AMD Ryzen 7 6800H, Python 3.13.12, NumPy 2.5.5 và SciPy 1.18.1. Từ gốc repo, chạy `python -m pytest -q src/av/tests`, `python src/av/run_all.py all`, `python src/av/run_all.py select`, `python src/av/run_all.py reliability` và `python src/av/verify.py --rerun`. Các tỉ lệ trong báo cáo dùng thang 0–1.

## 1. Giai đoạn gây nhiều lỗi nhất

Số lỗi của pipeline mặc định cộng trên seed 0–4, theo mục `failures` trong [results.json](../../src/av/results.json).

| Mức | FN ground | FN cluster | FN size_filter | FN box_or_merge | FP near_object | FP clutter |
|---|---:|---:|---:|---:|---:|---:|
| easy | 0 | 2 | 0 | 40 | 105 | 2710 |
| hard | 0 | 4 | 20 | 125 | 215 | 4351 |

`box_or_merge` chiếm 40/42 FN ở easy và 125/149 FN ở hard. Khi cụm bị gộp hoặc hộp fit lệch, tâm dự đoán có thể nằm ngoài ngưỡng ghép 2 m. Phần lớn FP là `clutter`. Bộ lọc kích thước có thể giữ cả cụm điểm từ cột, tường và cây vì pipeline chỉ dựa vào hình học. Những hộp dư làm precision của easy còn 0.0694 dù recall đạt 0.8333.

## 2. Ngưỡng mặt đường và khoảng cách gom cụm

Các dòng dưới đây là trung bình trên seed 0–4 trong mục `sweep.mean_over_seeds` của [results.json](../../src/av/results.json).

| Mức | Thuật toán | Ngưỡng mặt đường (m) | Cạnh ô (m) | P | R | Mean IoU |
|---|---|---:|---:|---:|---:|---:|
| easy | grid | 0.15 | 0.20 | 0.0462 | 0.8748 | 0.4130 |
| easy | grid | 0.15 | 0.30 | 0.0691 | 0.8303 | 0.6281 |
| easy | grid | 0.15 | 0.50 | 0.0850 | 0.7604 | 0.8253 |
| hard | grid | 0.08 | 0.30 | 0.0734 | 0.7102 | 0.4839 |
| hard | grid | 0.15 | 0.20 | 0.0604 | 0.7943 | 0.3316 |
| hard | grid | 0.15 | 0.30 | 0.0732 | 0.7081 | 0.4853 |
| hard | grid | 0.15 | 0.50 | 0.0784 | 0.5721 | 0.6887 |
| hard | grid | 0.30 | 0.30 | 0.0740 | 0.7141 | 0.4794 |

Khoảng cách gom cụm ảnh hưởng mạnh hơn trong các lát cắt này. Ở hard với ô 0.30 m, thay ngưỡng mặt đường từ 0.08 đến 0.30 m làm recall dao động khoảng 0.0060. Khi giữ ngưỡng mặt đường ở 0.15 m và tăng ô từ 0.20 lên 0.50 m, recall giảm 0.2222 và mean IoU của các hộp ghép được tăng 0.3572. Ô nhỏ dễ tách một xe thành nhiều mảnh, làm hộp fit thiếu kích thước và tạo hộp dư sát vật. Phép chấm theo tâm vẫn có thể ghép một mảnh gần tâm với nhãn. Ô lớn dễ gộp xe với cụm lân cận, khiến tâm hộp lệch hoặc cụm bị bộ lọc kích thước loại.

## 3. Grid và DBSCAN

So sánh hai cấu hình mặc định có recall gần nhau, cùng ngưỡng mặt đường 0.15 m và cùng seed 0–4. Thời gian trong bảng là trung bình `ms_per_frame` của sweep, đo với mặt phẳng đã được tính sẵn. [results.json](../../src/av/results.json)

| Mức | Thuật toán | Khoảng cách (m) | P | R | Mean IoU | ms/frame |
|---|---|---:|---:|---:|---:|---:|
| easy | grid, cạnh ô | 0.30 | 0.0691 | 0.8303 | 0.6281 | 25.37 |
| easy | DBSCAN, eps | 0.50 | 0.0751 | 0.8229 | 0.6737 | 83.32 |
| hard | grid, cạnh ô | 0.30 | 0.0732 | 0.7081 | 0.4853 | 36.20 |
| hard | DBSCAN, eps | 0.50 | 0.0754 | 0.6986 | 0.5249 | 108.01 |

Grid kết nối các ô có điểm. DBSCAN tìm lân cận theo bán kính Euclid và chỉ mở rộng cụm qua điểm lõi đủ mật độ. Ở hai cấu hình trên, DBSCAN tăng mean IoU khoảng 0.0455 ở easy và 0.0396 ở hard, với recall giảm khoảng 0.0074 và 0.0095. Lượt chạy DBSCAN tốn khoảng 3 lần thời gian của grid ở mức hard và 3.3 lần ở easy.

## 4. L-shape và hộp thẳng trục (AABB)

Mean IoU được tính trên các cặp ghép được của từng cách fit hộp. Hai cách dùng cùng bước lọc mặt đường và gom cụm. [results.json](../../src/av/results.json)

| Mức | Mean IoU L-shape | Mean IoU AABB |
|---|---:|---:|
| easy | 0.629511 | 0.607528 |
| hard | 0.483848 | 0.483875 |

Ở easy, L-shape tăng mean IoU khoảng 0.0220 nhờ có thể xoay hộp theo hai cạnh quan sát được của xe. Ở hard, mean IoU của hai cách gần như bằng nhau. Khi xe gần thẳng trục, AABB đã ôm được vật. Khi chỉ thấy một cạnh hoặc cụm chứa điểm của nhiều vật, điểm số closeness có thể chọn hướng theo hình dạng quan sát bị thiếu hoặc bị trộn.

## 5. Lỗi cảm biến

Dữ liệu easy, seed 0–4, dùng cùng 252 nhãn đủ điều kiện xác định từ các khung LiDAR sạch. [results.json](../../src/av/results.json)

| Điều kiện | Recall | Mức giảm recall so với sạch |
|---|---:|---:|
| Sạch | 0.8333 | 0.0000 |
| Nhiễu Gauss 5 cm | 0.8214 | 0.0119 |
| Nhiễu Gauss 10 cm | 0.7976 | 0.0357 |
| Nhiễu Gauss 20 cm | 0.6230 | 0.2103 |
| Mất ngẫu nhiên 25% điểm | 0.8294 | 0.0040 |
| Mất ngẫu nhiên 50% điểm | 0.7381 | 0.0952 |
| Mất ngẫu nhiên 75% điểm | 0.4246 | 0.4087 |
| Mất cung 90° | 0.6071 | 0.2262 |

Mất 75% điểm gây mức giảm lớn nhất, từ 210 xuống 107 TP. Số điểm ít hơn khiến các cụm xe thưa dễ rơi dưới ngưỡng số điểm tối thiểu, đứt kết nối hoặc mất các cạnh cần để fit hộp.

### Q5b. Độ nhạy và báo động giả của cờ tin cậy

Trên seed 0–2, số điểm danh định là trung vị của khung sạch, bằng 19 480 điểm. Với mỗi tín hiệu, ngưỡng `DEGRADED` bằng 0.9 lần phân vị thứ 2 trên khung sạch và ngưỡng `UNRELIABLE` là giá trị nhỏ hơn giữa ngưỡng đó và `k × trung vị`. Quét `k` trên seed 0–2 cho kết quả chọn `k = 0.60`, với điểm 0.5880 theo tiêu chí tỉ lệ `UNRELIABLE` trung bình ở nhóm lỗi nặng trừ hai lần tỉ lệ tương ứng ở nhóm nhẹ và sạch. [results.json](../../src/av/results.json)

| Tín hiệu | Ngưỡng DEGRADED | Ngưỡng UNRELIABLE |
|---|---:|---:|
| Tỉ lệ giữ điểm | 0.751466 | 0.600000 |
| Tỉ lệ inlier mặt đường | 0.282477 | 0.231091 |
| Tỉ lệ hộp camera có khớp | 0.558000 | 0.558000 |

Số đo trên seed 3–4, mỗi điều kiện easy có 12 khung. Cột gắn cờ gồm cả `DEGRADED` và `UNRELIABLE`. [reliability.csv](../../src/av/results/reliability.csv)

| Điều kiện easy | Tỉ lệ gắn cờ | Tỉ lệ UNRELIABLE |
|---|---:|---:|
| Sạch | 0.1667 | 0.1667 |
| Nhiễu Gauss 5 cm | 0.1667 | 0.1667 |
| Nhiễu Gauss 10 cm | 0.4167 | 0.1667 |
| Nhiễu Gauss 20 cm | 1.0000 | 1.0000 |
| Mất 25% điểm | 0.5000 | 0.1667 |
| Mất 50% điểm | 1.0000 | 1.0000 |
| Mất 75% điểm | 1.0000 | 1.0000 |
| Mất cung 90° | 0.5833 | 0.3333 |
| Lệch 0.10 m và yaw 2° | 0.5833 | 0.5833 |
| Lệch 0.20 m và yaw 5° | 0.9167 | 0.9167 |

Tỉ lệ báo động giả trên khung sạch là 0.1667 ở easy (2/12) và 0.2500 ở hard (3/12). Cờ phát hiện toàn bộ các khung mất từ 50% điểm trở lên trong tập đo, nhưng chỉ gắn cờ 7/12 khung mất cung. Hai ngưỡng khớp camera trùng nhau, nên riêng tín hiệu này sẽ chuyển thẳng sang `UNRELIABLE` khi tỉ lệ khớp dưới 0.558. [results.json](../../src/av/results.json)

## 6. Đề xuất cấu hình và rủi ro còn lại

Tính P và R trung bình trên seed 0–2 cho mỗi cấu hình, chọn F1 = 2PR/(P + R) cao nhất và dùng recall để phá hòa. Bảng ghi cấu hình từ `python run_all.py select`, với kết quả đánh giá trên seed 3–4. [results.json](../../src/av/results.json)

| Mức | Thuật toán | Khoảng cách (m) | Ngưỡng mặt đường (m) | F1 dev | P held-out | R held-out | F1 held-out | Mean IoU held-out |
|---|---|---:|---:|---:|---:|---:|---:|---:|
| easy | DBSCAN | 0.80 | 0.15 | 0.1499 | 0.0941 | 0.8154 | 0.1687 | 0.8220 |
| hard | grid | 0.50 | 0.30 | 0.1469 | 0.0713 | 0.5000 | 0.1247 | 0.6813 |

Một rủi ro khi đưa lên xe thật là mặt đường thay đổi độ dốc trong cùng vùng quan sát. RANSAC chỉ fit một mặt phẳng, nên mép đường hoặc đoạn dốc có thể lọt vào cụm vật thể, còn điểm thấp của xe có thể bị lọc mất. Recall held-out 0.5000 ở hard cũng cho thấy khả năng bỏ sót vẫn đáng kể ngay trong mô phỏng.

## 7. Lệch ngoại tham số camera

- Kết quả tính tay (m): 1.0476 ≈ 1.05. Với vật ở khoảng cách 30 m trên trục nhìn, lệch ngang do yaw là `30 × tan(2 × π / 180)`.
- Số đo thực nghiệm: (0.1 m, 2°) lệch trung vị 39.87 px, IoU 2D trung bình 0.4392, recall 0.5285 và precision 0.7831 sau hợp nhất. (0.2 m, 5°) lệch trung vị 97.08 px, IoU 2D trung bình 0.1650, recall 0.2683 và precision 0.4177 sau hợp nhất. Hai dòng đều ở mức easy, với precision và recall trong tầm nhìn camera. [extrinsic.csv](../../src/av/results/extrinsic.csv)

Gần trục quang học, tịnh tiến ngang tạo lệch ảnh xấp xỉ `fx × dt / Z`, giảm khi vật xa hơn. Yaw tạo lệch ảnh xấp xỉ `fx × tan(yaw)`, gần như giữ nguyên theo độ sâu. Chỉ tịnh tiến 0.10 và 0.20 m ở easy cho lệch trung vị lần lượt 4.84 và 9.68 px. Chỉ quay 2° và 5° cho 34.99 và 87.47 px, đủ làm IoU của các hộp nhỏ giảm mạnh. [extrinsic.csv](../../src/av/results/extrinsic.csv)

## 8. Hợp nhất camera và LiDAR

So sánh trong tầm nhìn camera `cam01` với hiệu chuẩn đúng, seed 0–4, từ các dòng `scope=fov`. [fusion.csv](../../src/av/results/fusion.csv)

| Mức | P trước | P sau | R trước | R sau | FP trước → sau |
|---|---:|---:|---:|---:|---:|
| easy | 0.0872 | 0.9231 | 0.8455 | 0.7805 | 1089 → 8 |
| hard | 0.0963 | 0.9167 | 0.7431 | 0.6087 | 1764 → 14 |

Bộ hợp nhất giữ hộp LiDAR trong tầm nhìn khi có hộp camera khớp với IoU 2D từ 0.30 trở lên. Camera mô phỏng chỉ tạo hộp từ nhãn thật, thêm nhiễu Gauss 4 px trên mỗi cạnh và bỏ sót theo xác suất 10%. Vì vậy, mô phỏng đánh giá lạc quan mức tăng precision. Recall giảm vì hộp LiDAR đúng cũng có thể thiếu hộp camera xác nhận hoặc có IoU 2D dưới ngưỡng.

Độ trễ toàn pipeline LiDAR, gồm tách mặt đường, gom cụm và fit hộp, đo trên 30 khung mỗi mức. [results.json](../../src/av/results.json)

| Mức | Thuật toán | p50 (ms/frame) | p95 (ms/frame) |
|---|---|---:|---:|
| easy | grid | 44.91 | 49.16 |
| easy | DBSCAN | 107.72 | 117.62 |
| hard | grid | 54.99 | 58.82 |
| hard | DBSCAN | 129.53 | 145.98 |

## Bonus

Chọn Bonus C và dùng ba tín hiệu để gắn cờ khung LiDAR. Một tín hiệu dưới ngưỡng `UNRELIABLE` đưa cả khung về mức đó. Nếu chưa tới mức này, một tín hiệu dưới ngưỡng `DEGRADED` là đủ để gắn cờ. Tín hiệu khớp camera được bỏ qua khi khung không có hộp camera.

## Ghi nhận hỗ trợ

ChatGPT Codex hỗ trợ triển khai TODO 1–8 và Bonus C theo yêu cầu từng bước của tôi, tôi đối chiếu kết quả và nhờ Codex soạn báo cáo theo các kết quả nghiệm thu. 
