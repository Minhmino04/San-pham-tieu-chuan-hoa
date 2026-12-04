# BÁO CÁO BUILD — NHÓM HỆ THỐNG ĐIỆN

- **Ngày:** 04/12/2026
- **File:** `EG-Danh muc SPTC - Nhom SP Dien R01.xlsx` — 34 sheet (5 sheet gốc + 29 sheet hồ sơ module), 11 sản phẩm.
- **Thiết kế module:** mỗi SP gồm module lõi (LK + Hóa đơn VT 7%) + module khung MOD-FRM (Khung giá) + module vật tư phụ MOD-EULT (VTP) khi DMTC có các cấu phần tương ứng. Nhân công + khấu hao cấp SP không tính vào giá module (ghi tham khảo ở Mục VI của module lõi).
- **Kiểm chứng:** recalc bằng LibreOffice — 0 lỗi công thức; hyperlink module đủ 100%; cột Ngày cập nhật giá đủ; ô "Số module trong thư viện" đếm đúng; giá SX từng SP khớp công thức đối chiếu DMTC (xem bảng dưới).

## Bảng ánh xạ sản phẩm → module → nguồn giá

| Mã final | Tên sản phẩm | Mã cũ (DMTC) | Giá SX (đ) | Module |
|---|---|---|---:|---|
| EG-ES0014 | Sa bàn hệ thống smartkey | EG-CT-ES1075 (dòng 3130) | 129.390.000 | MOD-ELC-003. MOD-FRM-034. MOD-EULT-032 |
| EG-ES0024 | Hệ thống điện thân xe ô tô | EG-CT-ES0095 (dòng 3174) | 55.680.000 | MOD-ELC-004. MOD-FRM-035. MOD-EULT-033 |
| EG-ES0034 | Sa bàn hệ thống điện tổng hợp xe ô tô (liền khối) | EG-ES0254 (dòng 3194) | 64.680.000 | MOD-ELC-005. MOD-FRM-036. MOD-EULT-034 |
| EG-ES0044 | Sa bàn hệ thống điện tổng hợp xe ô tô (module) | EG-ES0254 (dòng 3194) | 64.680.000 | MOD-ELC-006. MOD-FRM-037. MOD-EULT-035 |
| EG-ES0054 | Pa nen mạch điện ô tô: Hệ thống chiếu sáng. đánh lửa. tín hiệu và khởi động | EG-ES0015 (dòng 3213) | 29.560.000 | MOD-ELC-007. MOD-FRM-038. MOD-EULT-036 |
| EG-ES0064 | Sa bàn hệ thống tín hiệu chiếu sáng - kiểm tra theo dõi trên xe ô tô | EG-ES0514 (dòng 3254) | 25.630.000 | MOD-ELC-008. MOD-FRM-039. MOD-EULT-037 |
| EG-ES0074 | Hệ thống âm thanh | EG-ES0695 (dòng 3262) | 11.350.000 | MOD-ELC-009. MOD-FRM-040. MOD-EULT-038 |
| EG-ES0012 | Các bộ phận của hệ thống điện ô tô (học cụ) | EG-ES0012 (dòng 210) | 26.684.000 | MOD-ELC-010. MOD-FRM-041. MOD-EULT-039 |
| EG-ES0022 | Các bộ phận tháo rời của hệ thống khởi động và đánh lửa | EG-ES0022 (dòng 240) | 27.379.500 | MOD-ELC-011. MOD-FRM-042. MOD-EULT-040 |
| EG-ES0032 | Các bộ phận tháo rời của hệ thống đánh lửa điện tử và bán dẫn | EG-ES0022 (dòng 262) — chỉ có giá tổng | 7.035.000 | MOD-ELC-012 |
| EG-ES0042 | Các bộ phận tháo rời của hệ thống chiếu sáng | EG-ES0102 (dòng 268) — chỉ có giá tổng | 11.917.500 | MOD-ELC-013 |

## Điểm còn treo

- **EG-ES0032** (Các bộ phận tháo rời của hệ thống đánh lửa điện tử và bán dẫn): DMTC (dòng 262) chỉ có giá thành tiền 7.035.000 đ. không phân rã cấu phần — giá module lõi tạm lấy bằng thành tiền (đang gồm cả nhân công + khấu hao cấp SP). cần phân rã lại khi có dự toán.
- **EG-ES0042** (Các bộ phận tháo rời của hệ thống chiếu sáng): DMTC (dòng 268) chỉ có giá thành tiền 11.917.500 đ. không phân rã cấu phần — giá module lõi tạm lấy bằng thành tiền (đang gồm cả nhân công + khấu hao cấp SP). cần phân rã lại khi có dự toán.
- **EG-ES0034 / EG-ES0044**: hai biến thể (liền khối / module) cùng dùng chung nguồn DMTC EG-ES0254 (dòng 3194) — giá hai SP hiện bằng nhau, chờ khách hàng xác nhận có tách giá riêng hay không.

## Ghi chú phương pháp

- BOM của từng module hiện ở mức tổng hợp theo cấu phần DMTC (1 dòng cấu phần + dòng 7% đối với module lõi); chi tiết TSKT của sản phẩm nằm tại Mục I và Mục III của hồ sơ module lõi. Chưa áp BOM chi tiết từng dòng vật tư từ các dự toán BKHN/Long An cho các hệ này (nhóm phanh đã áp ở mức chi tiết hơn nhờ có đủ bộ dự toán S-/M-/F-).
