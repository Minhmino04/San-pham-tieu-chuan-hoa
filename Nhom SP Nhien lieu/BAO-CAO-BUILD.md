# BÁO CÁO BUILD — NHÓM HỆ THỐNG NHIÊN LIỆU

- **Ngày:** 04/12/2026
- **File:** `EG-Danh muc SPTC - Nhom SP Nhien lieu R01.xlsx` — 43 sheet (5 sheet gốc + 38 sheet hồ sơ module), 16 sản phẩm.
- **Thiết kế module:** mỗi SP gồm module lõi (LK + Hóa đơn VT 7%) + module khung MOD-FRM (Khung giá) + module vật tư phụ MOD-EULT (VTP) khi DMTC có các cấu phần tương ứng. Nhân công + khấu hao cấp SP không tính vào giá module (ghi tham khảo ở Mục VI của module lõi).
- **Kiểm chứng:** recalc bằng LibreOffice — 0 lỗi công thức; hyperlink module đủ 100%; cột Ngày cập nhật giá đủ; ô "Số module trong thư viện" đếm đúng; giá SX từng SP khớp công thức đối chiếu DMTC (xem bảng dưới).

## Bảng ánh xạ sản phẩm → module → nguồn giá

| Mã final | Tên sản phẩm | Mã cũ (DMTC) | Giá SX (đ) | Module |
|---|---|---|---:|---|
| EG-GF0011 | Thiết bị đào tạo hệ thống nhiên liệu phun xăng điện tử cắt bổ | EG-GF2001 (dòng 1922) | 14.595.000 | MOD-FUL-001. MOD-FRM-023. MOD-EULT-021 |
| EG-DF0011 | Thiết bị đào tạo hệ thống nhiên liệu Diesel VE cắt bổ | — chưa có nguồn — | 0 | MOD-FUL-002 |
| EG-DF0021 | Thiết bị đào tạo hệ thống nhiên liệu Diesel PE cắt bổ | — chưa có nguồn — | 0 | MOD-FUL-003 |
| EG-DF0031 | Thiết bị đào tạo hệ thống nhiên liệu phun dầu điện tử cắt bổ | — chưa có nguồn — | 0 | MOD-FUL-004 |
| EG-GF0014 | Thiết bị đào tạo hệ thống nhiên liệu phun xăng điện tử hoạt động | EG-CT-GF2005 (dòng 1933) | 28.595.000 | MOD-FUL-005. MOD-FRM-024. MOD-EULT-022 |
| EG-DF0014 | Thiết bị đào tạo hệ thống nhiên liệu Diesel VE hoạt động | EG-CT-DF0304 (dòng 1957) | 21.315.000 | MOD-FUL-006. MOD-FRM-025. MOD-EULT-023 |
| EG-DF0024 | Thiết bị đào tạo hệ thống nhiên liệu Diesel PE hoạt động | EG-CT-DF0404 (dòng 1976) | 21.315.000 | MOD-FUL-007. MOD-FRM-026. MOD-EULT-024 |
| EG-DF0044 | Thiết bị đào tạo hệ thống nhiên liệu phun dầu điện tử hoạt động | EG-CT-DF1304 (dòng 1995) | 55.120.000 | MOD-FUL-008. MOD-FRM-027. MOD-EULT-025 |
| EG-GF0034 | Thiết bị đào tạo thực hành đào tạo vận hành. chẩn đoán hệ thống nhiên liệu trên động cơ xăng (phun xăng trực tiếp GDI) | EG-AE5241 (dòng 2026) | 55.820.000 | MOD-FUL-009. MOD-FRM-028. MOD-EULT-026 |
| EG-GF0022 | Các bộ phận tháo rời của hệ thống cung cấp nhiên liệu động cơ xăng dùng chế hòa khí | EG-GF0402 (dòng 2099) | 5.845.000 | MOD-FUL-010. MOD-FRM-029. MOD-EULT-027 |
| EG-GF0012 | Các bộ phận tháo rời của hệ thống phun xăng điện tử | EG-GF0002 (dòng 2105) | 9.055.000 | MOD-FUL-011. MOD-FRM-030. MOD-EULT-028 |
| EG-DF0042 | Các bộ phận tháo rời của hệ thống phun Diesel điện tử | EG-GF0602 (dòng 2111) | 19.220.000 | MOD-FUL-012. MOD-FRM-031. MOD-EULT-029 |
| EG-DF0012 | Các bộ phận tháo rời của hệ thống phun Diesel sử dụng bơm VE | — chưa có nguồn — | 0 | MOD-FUL-013 |
| EG-DF0022 | Các bộ phận tháo rời của hệ thống phun Diesel sử dụng bơm PE | — chưa có nguồn — | 0 | MOD-FUL-014 |
| EG-DF0122 | Bơm cao áp PE 4 xylanh cho tháo lắp - đo kiểm | EG-DF4502 (dòng 2117) | 4.175.000 | MOD-FUL-015. MOD-FRM-032. MOD-EULT-030 |
| EG-DF0112 | Bơm cao áp VE 4 xylanh cho tháo lắp - đo kiểm | EG-DF4402 (dòng 2122) | 4.175.000 | MOD-FUL-016. MOD-FRM-033. MOD-EULT-031 |

## Điểm còn treo

- **EG-DF0011** (Thiết bị đào tạo hệ thống nhiên liệu Diesel VE cắt bổ): DMTC không có sản phẩm tương ứng — đã lập hồ sơ module lõi (TSKT tham khảo từ TSKT CĐ CN BKHN nếu có), giá để trống chờ bổ sung dự toán/nguồn giá; không suy giá từ sản phẩm khác.
- **EG-DF0021** (Thiết bị đào tạo hệ thống nhiên liệu Diesel PE cắt bổ): DMTC không có sản phẩm tương ứng — đã lập hồ sơ module lõi (TSKT tham khảo từ TSKT CĐ CN BKHN nếu có), giá để trống chờ bổ sung dự toán/nguồn giá; không suy giá từ sản phẩm khác.
- **EG-DF0031** (Thiết bị đào tạo hệ thống nhiên liệu phun dầu điện tử cắt bổ): DMTC không có sản phẩm tương ứng — đã lập hồ sơ module lõi (TSKT tham khảo từ TSKT CĐ CN BKHN nếu có), giá để trống chờ bổ sung dự toán/nguồn giá; không suy giá từ sản phẩm khác.
- **EG-DF0012** (Các bộ phận tháo rời của hệ thống phun Diesel sử dụng bơm VE): DMTC không có sản phẩm tương ứng — đã lập hồ sơ module lõi (TSKT tham khảo từ TSKT CĐ CN BKHN nếu có), giá để trống chờ bổ sung dự toán/nguồn giá; không suy giá từ sản phẩm khác.
- **EG-DF0022** (Các bộ phận tháo rời của hệ thống phun Diesel sử dụng bơm PE): DMTC không có sản phẩm tương ứng — đã lập hồ sơ module lõi (TSKT tham khảo từ TSKT CĐ CN BKHN nếu có), giá để trống chờ bổ sung dự toán/nguồn giá; không suy giá từ sản phẩm khác.

## Ghi chú phương pháp

- BOM của từng module hiện ở mức tổng hợp theo cấu phần DMTC (1 dòng cấu phần + dòng 7% đối với module lõi); chi tiết TSKT của sản phẩm nằm tại Mục I và Mục III của hồ sơ module lõi. Chưa áp BOM chi tiết từng dòng vật tư từ các dự toán BKHN/Long An cho các hệ này (nhóm phanh đã áp ở mức chi tiết hơn nhờ có đủ bộ dự toán S-/M-/F-).
