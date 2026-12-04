# BÁO CÁO BUILD — NHÓM HỆ THỐNG TRUYỀN LỰC

- **Ngày:** 04/12/2026
- **File:** `EG-Danh muc SPTC - Nhom SP Truyen luc R01.xlsx` — 20 sheet (5 sheet gốc + 15 sheet hồ sơ module), 5 sản phẩm.
- **Thiết kế module:** mỗi SP gồm module lõi (LK + Hóa đơn VT 7%) + module khung MOD-FRM (Khung giá) + module vật tư phụ MOD-EULT (VTP) khi DMTC có các cấu phần tương ứng. Nhân công + khấu hao cấp SP không tính vào giá module (ghi tham khảo ở Mục VI của module lõi).
- **Kiểm chứng:** recalc bằng LibreOffice — 0 lỗi công thức; hyperlink module đủ 100%; cột Ngày cập nhật giá đủ; ô "Số module trong thư viện" đếm đúng; giá SX từng SP khớp công thức đối chiếu DMTC (xem bảng dưới).

## Bảng ánh xạ sản phẩm → module → nguồn giá

| Mã final | Tên sản phẩm | Mã cũ (DMTC) | Giá SX (đ) | Module |
|---|---|---|---:|---|
| EG-PS2012 | Bộ truyền động các đăng trên ô tô | EG-PS0672 (dòng 2488) | 8.450.000 | MOD-DRL-001. MOD-FRM-016. MOD-EULT-014 |
| EG-PS2022 | Hệ thống truyền lực | EG-PS0022 (dòng 2501) | 40.680.000 | MOD-DRL-002. MOD-FRM-017. MOD-EULT-015 |
| EG-PS2032 | Bộ ly hợp | EG-PS0202 (dòng 2497) | 6.145.000 | MOD-DRL-003. MOD-FRM-018. MOD-EULT-016 |
| EG-PS2042 | Biến mô thủy lực | EG-PS0292 (dòng 2534) | 2.220.000 | MOD-DRL-004. MOD-FRM-019. MOD-EULT-017 |
| EG-PS2021 | Mô hình hệ thống truyền lực cắt bổ | EG-PS0061 (dòng 2521) | 47.980.000 | MOD-DRL-005. MOD-FRM-020. MOD-EULT-018 |

## Điểm còn treo

- Không có điểm treo — toàn bộ SP có nguồn giá DMTC đầy đủ.

## Ghi chú phương pháp

- BOM của từng module hiện ở mức tổng hợp theo cấu phần DMTC (1 dòng cấu phần + dòng 7% đối với module lõi); chi tiết TSKT của sản phẩm nằm tại Mục I và Mục III của hồ sơ module lõi. Chưa áp BOM chi tiết từng dòng vật tư từ các dự toán BKHN/Long An cho các hệ này (nhóm phanh đã áp ở mức chi tiết hơn nhờ có đủ bộ dự toán S-/M-/F-).
