# BÁO CÁO BUILD — NHÓM MODULE THỰC NGHIỆM

- **Ngày:** 04/12/2026
- **File:** `EG-Danh muc SPTC - Nhom SP Module thuc nghiem R01.xlsx` — 42 sheet (5 sheet gốc + 37 sheet hồ sơ module), 15 sản phẩm.
- **Thiết kế module:** mỗi SP gồm module lõi (LK + Hóa đơn VT 7%) + module khung MOD-FRM (Khung giá) + module vật tư phụ MOD-EULT (VTP) khi DMTC có các cấu phần tương ứng. Nhân công + khấu hao cấp SP không tính vào giá module (ghi tham khảo ở Mục VI của module lõi).
- **Kiểm chứng:** recalc bằng LibreOffice — 0 lỗi công thức; hyperlink module đủ 100%; cột Ngày cập nhật giá đủ; ô "Số module trong thư viện" đếm đúng; giá SX từng SP khớp công thức đối chiếu DMTC (xem bảng dưới).

## Bảng ánh xạ sản phẩm → module → nguồn giá

| Mã final | Tên sản phẩm | Mã cũ (DMTC) | Giá SX (đ) | Module |
|---|---|---|---:|---|
| EG-ES0017 | Module hệ thống phun xăng - đánh lửa điện tử | EG-044102 (dòng 2750) | 12.955.000 | MOD-EXP-001. MOD-FRM-043. MOD-EULT-041 |
| EG-ES0027 | Module hệ thống phun dầu điện tử CDI | EG-044110 (dòng 2766) | 16.095.000 | MOD-EXP-002. MOD-FRM-044. MOD-EULT-042 |
| EG-ES0037 | Module hệ thống điều khiển hộp số tự động AT | EG-044201 (dòng 2783) | 25.165.000 | MOD-EXP-003. MOD-FRM-045. MOD-EULT-043 |
| EG-ES0047 | Module hệ thống cung cấp điện | EG-044301 (dòng 2866) | 7.414.850 | MOD-EXP-004. MOD-FRM-046. MOD-EULT-044 |
| EG-ES0057 | Module hệ thống khởi động điện | EG-044305 (dòng 2885) | 3.914.850 | MOD-EXP-005. MOD-FRM-047. MOD-EULT-045 |
| EG-ES0067 | Module hệ thống tín hiệu chiếu sáng | EG-044310 (dòng 2903) | 4.909.500 | MOD-EXP-006. MOD-FRM-048. MOD-EULT-046 |
| EG-ES0077 | Module hệ thống gương điện | EG-044320 (dòng 2922) | 5.175.000 | MOD-EXP-007. MOD-FRM-049. MOD-EULT-047 |
| EG-ES0087 | Module hệ thống nâng - hạ cửa sổ điện | EG-044325 (dòng 2939) | 5.175.000 | MOD-EXP-008. MOD-FRM-050. MOD-EULT-048 |
| EG-ES0097 | Module hệ thống gạt nước - rửa kính | EG-044330 (dòng 2957) | 4.105.000 | MOD-EXP-009. MOD-FRM-051. MOD-EULT-049 |
| EG-ES0107 | Module hệ thống điều khiển khóa cửa và cảnh báo cửa mở | EG-044335 (dòng 2976) | 5.710.000 | MOD-EXP-010. MOD-FRM-052. MOD-EULT-050 |
| EG-ES0117 | Module hệ thống điều khiển ly hợp lốc lạnh và quạt điều hoà | EG-044401 (dòng 2997) | 5.140.000 | MOD-EXP-011. MOD-FRM-053. MOD-EULT-051 |
| EG-ES0127 | Module hệ thống bán dẫn không tiếp điểm | EG-ES0022 (dòng 262) — chỉ có giá tổng | 7.035.000 | MOD-EXP-012 |
| EG-ES0137 | Module hệ thống đánh lửa lập trình sử dụng CB điện từ | — chưa có nguồn — | 0 | MOD-EXP-013 |
| EG-ES0147 | Module hệ thống đánh lửa trực tiếp sử dụng bô bin đôi | — chưa có nguồn — | 0 | MOD-EXP-014 |
| EG-ES0157 | Module hệ thống đánh lửa trực tiếp sử dụng bô bin đơn | — chưa có nguồn — | 0 | MOD-EXP-015 |

## Điểm còn treo

- **EG-ES0127** (Module hệ thống bán dẫn không tiếp điểm): DMTC (dòng 262) chỉ có giá thành tiền 7.035.000 đ. không phân rã cấu phần — giá module lõi tạm lấy bằng thành tiền (đang gồm cả nhân công + khấu hao cấp SP). cần phân rã lại khi có dự toán.
- **EG-ES0137** (Module hệ thống đánh lửa lập trình sử dụng CB điện từ): DMTC không có sản phẩm tương ứng — đã lập hồ sơ module lõi (TSKT tham khảo từ TSKT CĐ CN BKHN nếu có), giá để trống chờ bổ sung dự toán/nguồn giá; không suy giá từ sản phẩm khác.
- **EG-ES0147** (Module hệ thống đánh lửa trực tiếp sử dụng bô bin đôi): DMTC không có sản phẩm tương ứng — đã lập hồ sơ module lõi (TSKT tham khảo từ TSKT CĐ CN BKHN nếu có), giá để trống chờ bổ sung dự toán/nguồn giá; không suy giá từ sản phẩm khác.
- **EG-ES0157** (Module hệ thống đánh lửa trực tiếp sử dụng bô bin đơn): DMTC không có sản phẩm tương ứng — đã lập hồ sơ module lõi (TSKT tham khảo từ TSKT CĐ CN BKHN nếu có), giá để trống chờ bổ sung dự toán/nguồn giá; không suy giá từ sản phẩm khác.
- **EG-ES0127** (Module bán dẫn không tiếp điểm): DMTC không có module 044 tương ứng; tạm đối chiếu EG-ES0022 dòng 262 (bộ tháo rời đánh lửa điện tử và bán dẫn, chỉ có giá tổng) — chờ xác nhận.
- DMTC còn 4 module 044 không nằm trong danh sách V3 (044205 Hybrid, 044240 ECAS, 044210 ABS/EBD/VSC, 044230 EPS) — không dựng vì ngoài phạm vi V3.

## Ghi chú phương pháp

- BOM của từng module hiện ở mức tổng hợp theo cấu phần DMTC (1 dòng cấu phần + dòng 7% đối với module lõi); chi tiết TSKT của sản phẩm nằm tại Mục I và Mục III của hồ sơ module lõi. Chưa áp BOM chi tiết từng dòng vật tư từ các dự toán BKHN/Long An cho các hệ này (nhóm phanh đã áp ở mức chi tiết hơn nhờ có đủ bộ dự toán S-/M-/F-).
