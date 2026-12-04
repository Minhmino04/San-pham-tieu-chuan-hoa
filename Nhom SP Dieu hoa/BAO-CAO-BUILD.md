# BÁO CÁO BUILD — NHÓM HỆ THỐNG ĐIỀU HÒA

- **Ngày:** 04/12/2026
- **File:** `EG-Danh muc SPTC - Nhom SP Dieu hoa R01.xlsx` — 17 sheet (5 sheet gốc + 12 sheet hồ sơ module), 4 sản phẩm.
- **Thiết kế module:** mỗi SP gồm module lõi (LK + Hóa đơn VT 7%) + module khung MOD-FRM (Khung giá) + module vật tư phụ MOD-EULT (VTP) khi DMTC có các cấu phần tương ứng. Nhân công + khấu hao cấp SP không tính vào giá module (ghi tham khảo ở Mục VI của module lõi).
- **Kiểm chứng:** recalc bằng LibreOffice — 0 lỗi công thức; hyperlink module đủ 100%; cột Ngày cập nhật giá đủ; ô "Số module trong thư viện" đếm đúng; giá SX từng SP khớp công thức đối chiếu DMTC (xem bảng dưới).

## Bảng ánh xạ sản phẩm → module → nguồn giá

| Mã final | Tên sản phẩm | Mã cũ (DMTC) | Giá SX (đ) | Module |
|---|---|---|---:|---|
| EG-AS0024 | Hệ thống điều hòa tự động | EG-AS0804 (dòng 2600) | 51.700.000 | MOD-ACN-001. MOD-FRM-012. MOD-EULT-010 |
| EG-AS0014 | Hệ thống điều hòa Thông thường | EG-AS0104 (dòng 2638) | 49.560.000 | MOD-ACN-002. MOD-FRM-013. MOD-EULT-011 |
| EG-AS0012 | Các bộ phận tháo rời của hệ thống điều hoà | EG-AS0202 (dòng 2735) | 11.395.000 | MOD-ACN-003. MOD-FRM-014. MOD-EULT-012 |
| EG-AS0112 | Máy nén điều hòa | EG-AS0702 (dòng 176) | 2.726.000 | MOD-ACN-004. MOD-FRM-015. MOD-EULT-013 |

## Điểm còn treo

- Không có điểm treo — toàn bộ SP có nguồn giá DMTC đầy đủ.

## Ghi chú phương pháp

- BOM của từng module hiện ở mức tổng hợp theo cấu phần DMTC (1 dòng cấu phần + dòng 7% đối với module lõi); chi tiết TSKT của sản phẩm nằm tại Mục I và Mục III của hồ sơ module lõi. Chưa áp BOM chi tiết từng dòng vật tư từ các dự toán BKHN/Long An cho các hệ này (nhóm phanh đã áp ở mức chi tiết hơn nhờ có đủ bộ dự toán S-/M-/F-).
