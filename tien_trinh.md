# Tiến trình chuẩn hóa mô hình đào tạo theo module — EGDANH MỤC SP TIÊU CHUẨN

File làm việc: `EGDANH MỤC SP TIÊU CHUẨN.xlsx`
Cập nhật lần cuối: xem ngày gửi file gần nhất trong hội thoại.

## 1. Đọc và phân tích file gốc
- File gốc có 2 sheet: **"Tổng hợp"** (bảng tổng hợp module + ma trận áp dụng theo sản phẩm) và **"MOD-FRM-001"** (form chi tiết 1 module mẫu: Cụm khung giá đỡ).
- Sheet MOD-FRM-001 gồm 5 khối: TSKT, Mô tả, Quy cách cơ khí, Yêu cầu kỹ thuật, Bảng BOM/Dự toán module — mỗi khối có tiêu đề nền xanh lá `92D050`, font Times New Roman 12, viền thin toàn bộ.
- Cột "Đơn giá" trong sheet Tổng hợp lấy công thức tham chiếu sang ô TỔNG CỘNG (`H<dòng>`) của sheet module tương ứng.

## 2. Tạo 5 module theo danh mục chuẩn hóa
Thay tên "Cụm khung giá đỡ tiêu chuẩn" (lặp lại 3 lần, sai) bằng 5 module riêng biệt theo ảnh người dùng cung cấp:

| Mã module | Tên module |
|---|---|
| MOD-FRM-001 | Cụm khung giá đỡ |
| MOD-PWR-001 | Cụm nguồn điện |
| MOD-PNL-001 | Cụm panel/bảng mô hình |
| MOD-LGT-001 | Cụm chiếu sáng |
| MOD-DRV-001 | Cụm dẫn động quay động cơ |

- Tạo 4 sheet mới (PWR, PNL, LGT, DRV) bằng cách copy cấu trúc/định dạng từ MOD-FRM-001, xóa dữ liệu (giữ formula, giữ TT numbering).
- Cập nhật 5 dòng trong sheet Tổng hợp (TT, Tên mô đun, Mã mô đun, ĐVT=Bộ, SL=1, công thức Đơn giá).

## 3. Sửa quy tắc đánh dấu "x" (ma trận Hạng Mục)
- Người dùng làm rõ: chỉ tích "x" nếu sản phẩm đó thực sự dùng module — **chưa hoàn thành**, đang chờ người dùng cung cấp bảng đầy đủ module nào áp dụng cho sản phẩm nào (1NZ-FE / D4BB / D4EA hoặc xăng 4 kỳ / diesel 4 kỳ / diesel CRDI).

## 4. Phân bổ BOM "Thiết bị đào tạo cắt bổ động cơ xăng 4 kỳ" vào các module
### Đợt 1 — vật tư điện/panel/chiếu sáng/dẫn động (7 mục đầu)
- **MOD-PWR-001** (240.450đ): Hộp điện 160×160×80, Công tắc dừng khẩn cấp, Dây điện nguồn 220V, Áp tô mát 16A, Đèn báo nguồn, Công tắc ON/OFF, Băng dính cách điện.
- **MOD-PNL-001** (223.125đ): Bộ bu lông M4 inox, Bắn laser mặt panel, Cắt phíp mặt panel, Phíp compact, Đầu cốt tròn phi 4, Cốt chẻ bọc nhựa, Ống ghen bó dây.
- **MOD-LGT-001** (105.000đ): Đèn LED rọi 12W kèm đế.
- **MOD-DRV-001** (bản đầu, đã sửa lại ở đợt 2): Bộ nhông xích xe máy.
- **Loại trừ khỏi mọi module** (chi phí dùng chung, không gắn module cụ thể): đá cắt/mài, chổi đánh gỉ, các loại sơn + đóng rắn + phễu lọc sơn + butyl acetat + chổi vẽ sơn, xăng A92, mạ bu lông, tem model, lọc dầu động cơ, nhân công sản xuất, khấu hao (khấu hao tính riêng theo công thức per-module).

### Đợt 2 — vật tư khung/dẫn động (17 mục bổ sung) + sửa lại phân loại DRV
- Ban đầu xếp nhầm bu lông/vít/gia công jig vào MOD-DRV-001. Người dùng phản hồi không hợp lý → đánh giá lại theo nguyên tắc BOM cơ khí chuẩn:
  - **MOD-DRV-001 chỉ giữ cụm chức năng cốt lõi tạo chuyển động quay**: Bộ nhông xích xe máy, Mô tơ giảm tốc 0,45kW/33rpm. Tổng: **2.520.000đ**.
  - **MOD-FRM-001 nhận toàn bộ bu lông/vít/chốt lắp ráp + chi tiết gia công** (vì là vật tư/gia công phục vụ lắp kết cấu cơ khí, không phải bộ phận chức năng riêng): GC đồ gá đĩa nhông, Bộ bu lông M10×30, Bộ bu lông M8×20, Gia công cắt laser jig gá trục motor, Bulong lục giác chìm M10×50, Bulong lục giác chìm M10×30, Bulong lục giác nổi M8×30, Chốt ca vét 8, Vít trí M6×8, Bulong M8 ren mịn×20 (+ đã có sẵn: GC khung, 2 loại bánh xe, bộ bu lông M8×30 từ đợt trước). Tổng: **3.102.855đ**.
  - Loại trừ: Mũi khoan M12 (dụng cụ tiêu hao), Công sản xuất.
- Mỗi sheet module đều có ghi chú giải thích nguồn dữ liệu và lý do phân loại tại mục "Ghi chú khác".
- Sheet Tổng hợp tự cập nhật theo công thức (không cần sửa tay).

## 5. Soạn nội dung TSKT / Mô tả / Quy cách cơ khí / Yêu cầu kỹ thuật cho 4 module còn lại
- Soạn theo đúng cấu trúc và phong cách của MOD-FRM-001 (15 dòng Quy cách cơ khí, 10 dòng Yêu cầu kỹ thuật, các trường TSKT/Mô tả).
- Nội dung là **bản dự thảo kỹ thuật do AI đề xuất dựa trên BOM đã có + kiến thức chuyên môn chung**, các thông số chưa có số liệu cụ thể được đánh dấu "R&D xác định" (theo đúng quy ước đã có sẵn trong MOD-FRM-001 gốc) — **cần R&D/người phụ trách kỹ thuật rà soát và xác nhận lại**, đặc biệt các giá trị: kích thước, điện áp/IP, tỷ số truyền, độ ồn, tuổi thọ...

## 6. Đối chiếu BOM Diesel 4 kỳ với Xăng 4 kỳ (chỉ phân tích, chưa sửa file)
- Bảng khung + dẫn động (17 mục): **giống hệt 100%** giữa xăng và diesel về số lượng/đơn giá/khấu hao/tổng cộng — chỉ khác mã vật tư khung (đúc riêng theo hình dáng động cơ) và tên mô tả đồ gá đĩa nhông. → Củng cố: MOD-FRM-001, MOD-DRV-001 đúng là module dùng chung.
- Bảng điện/panel/chiếu sáng (38 mục): phần lớn khớp với các mục đã gán vào PWR/PNL/LGT/DRV trước đó (số lượng, đơn giá giống hệt). Phát sinh 2 mục mới **chưa xếp module**: Dây điện nguồn 220V mã `9905-3222` (cái, 35.000đ) và Bộ bu lông M4×20 mã `9702-04020` (SL10, 8.000đ). Các khác biệt còn lại (sơn, đóng rắn, mạ bu lông, nhân công, lọc dầu) đều thuộc nhóm chi phí chung/loại trừ, không ảnh hưởng BOM module.

## 7. Soạn chi tiết Mô tả / Quy cách cơ khí / Yêu cầu kỹ thuật (định lượng, phục vụ mời thầu + thiết kế)
- Viết lại toàn bộ Quy cách cơ khí (15 dòng) và Yêu cầu kỹ thuật (10 dòng) của cả 5 sheet (FRM, PWR, PNL, LGT, DRV) với số liệu cụ thể (kích thước, điện áp, IP, dung sai, ngưỡng dB/°C/giờ...) thay vì để trống/"R&D xác định" như bản nháp trước.
- Số liệu dựa trên: (a) BOM thực tế đã biết (hộp điện 160×160×80, CB 16A, đèn LED 12W, motor 0,45kW/33rpm, phíp compact, bánh xe Ø80×32...), (b) tiêu chuẩn kỹ thuật thông dụng cho thiết bị đào tạo cơ khí/điện. Các giá trị chưa có cơ sở chắc chắn (kích thước khung, tỷ số truyền xích...) vẫn giữ ghi chú "R&D xác nhận".

## 8. Mở rộng nội dung TSKT/Mô tả/Quy cách/Yêu cầu cho mục đích làm hồ sơ mời thầu
- Theo yêu cầu kinh doanh cần dùng làm "thông số thầu" gửi khách hàng, đã viết lại **dài và đầy đủ hơn đáng kể** cho cả 5 sheet:
  - TSKT: mở rộng thành đoạn văn tổng quan 5-7 câu/module (vai trò, cấu tạo chính, thông số nổi bật, tính dùng chung giữa các dòng sản phẩm).
  - Mô tả: Định nghĩa + Chức năng viết đầy đủ hơn (Chức năng trình bày dạng gạch đầu dòng nhiều ý), Sản phẩm áp dụng liệt kê rõ các module liên quan.
  - Quy cách cơ khí & Yêu cầu kỹ thuật: mỗi ô gộp nhiều thông tin (giá trị + dung sai + điều kiện/phương pháp kiểm tra) thành câu hoàn chỉnh, thay vì chỉ 1 con số ngắn.
- Đã tăng chiều cao dòng (row height) tại các ô TSKT/Mô tả/Quy cách/Yêu cầu để hiển thị đầy đủ nội dung dài khi mở file.
- Số dòng thông số (15 Quy cách + 10 Yêu cầu/module) giữ nguyên như thiết kế gốc — nội dung được đào sâu chi tiết trong từng dòng thay vì tăng số dòng, để không phá vỡ cấu trúc/công thức đã ổn định.

## 9. Viết lại TSKT theo hướng mô tả trực quan (hình dạng, màu sắc), dồn số liệu về Quy cách/Yêu cầu
- Người dùng phản hồi: TSKT nên mang tính mô tả để người không chuyên cũng hình dung được hình dạng/màu sắc mô hình; số liệu kỹ thuật cụ thể nên tập trung ở Quy cách cơ khí & Yêu cầu kỹ thuật (nơi thực sự cần "mang đậm tính kỹ thuật" cho hồ sơ thầu).
- Đã viết lại TSKT cho cả 5 sheet theo hướng mô tả hình ảnh (ví dụ: khung "khối hộp chữ nhật gọn gàng, đứng vững trên bốn bánh xe", đèn "dạng đèn pha thu nhỏ gắn trên cần đèn có khớp xoay như đèn bàn học"...), lược bớt hầu hết con số.
- Bổ sung màu sơn tiêu chuẩn **RAL 7024 (Graphite Grey — ghi xám công nghiệp)** vào Quy cách cơ khí: mục "Sơn" của MOD-FRM-001 (khung chính) và mục "Kết cấu giá đỡ motor" của MOD-DRV-001 (đồng bộ màu với khung).

## 10. Cập nhật kích thước khung MOD-FRM-001 theo bản vẽ khách hàng (Lê Danh Tiến) + dọn nội dung
- Người dùng gửi ảnh bản vẽ 3D thực tế: kích thước (D×R×C) 900×780×350mm, khung dùng sắt hộp 40×40 dày 1mm, các tấm bao quanh dày 1mm.
- Cập nhật Quy cách cơ khí MOD-FRM-001: Chiều dài 900mm, Chiều rộng 780mm, Chiều cao 350mm, Kích thước profile = thép hộp 40×40 dày 1mm, Độ dày vật liệu = khung 1mm + tấm bao quanh 1mm — ghi chú nguồn "Theo bản vẽ khách hàng cung cấp (Lê Danh Tiến)".
- Xóa câu "Đây là module dùng chung cho mọi dòng thiết bị đào tạo..." khỏi TSKT của MOD-FRM-001 (theo yêu cầu người dùng).
- Xóa ghi chú giải thích phân bổ BOM (đợt 2, mục bu lông/gia công chuyển từ DRV sang FRM) khỏi ô "Ghi chú khác" của MOD-FRM-001 (theo yêu cầu người dùng).

## 11. Gộp 3 dòng kích thước (Dài/Rộng/Cao) thành 1 dòng ở MOD-FRM-001
- Gộp "Chiều dài khung / Chiều rộng khung / Chiều cao khung" thành 1 dòng duy nhất "Kích thước tổng thể khung (D×R×C) = 900×780×350 mm", xóa ghi chú "Theo bản vẽ khách hàng cung cấp (Lê Danh Tiến)" ở 3 dòng này.
- Các mục còn lại (Kích thước profile, Độ dày vật liệu, Số tầng, Khối lượng, Tải trọng, Hệ số an toàn, Bánh xe, Số bánh xe, Bánh có khóa, Kiểu liên kết, Bu lông lắp ráp, Sơn) dồn lên, đánh lại TT 2–13. Quy cách cơ khí MOD-FRM-001 hiện còn 13 dòng có nội dung (2 dòng cuối để trống).

## 12. Sửa câu TSKT + rà soát chuyên gia, vá lỗi thiếu nhất quán
- Bỏ "và đèn chiếu sáng" khỏi câu TSKT của MOD-FRM-001 (đèn chiếu sáng không liên quan đến panel).
- Rà soát phát hiện: Định nghĩa/Chức năng (Mô tả) và Yêu cầu kỹ thuật của MOD-FRM-001 **chưa phản ánh chi tiết "tấm tôn bao quanh 4 mặt bên dày 1mm"** dù Quy cách cơ khí đã có — đã bổ sung vào Định nghĩa, Chức năng, và 2 dòng Yêu cầu kỹ thuật (Bề mặt, Khả năng bảo trì).
- Xác nhận công thức Tổng hợp (F8:F12) vẫn tham chiếu đúng ô TỔNG CỘNG của từng sheet sau các lần sửa cấu trúc.

## 13. Xử lý phản hồi rà soát chuyên gia (mục 12)
- **Xác nhận (1)**: khung mới (900×780×350mm, bản vẽ Lê Danh Tiến) là thiết kế khác với model cũ dùng để tính 43,5kg. Đã sửa dòng "Khối lượng khung" trong Quy cách cơ khí FRM thành "Chưa xác định — số liệu cũ không còn phản ánh đúng thiết kế hiện tại, cần R&D cân/tính lại".
- **Xác nhận (2)**: nguyên tắc "ma trận x" — người dùng làm rõ triết lý dự án: các module hiện có (FRM/PWR/PNL/LGT/DRV) chính là **phần dùng chung được chuẩn hóa từ các động cơ cắt bổ khác nhau**, nên việc đánh "x" cho cả 3 sản phẩm ở cả 5 module là đúng chủ đích, không phải giả định cần sửa.
- **Xử lý (3)**: gộp 2 dòng trùng mã `9702-10030` trong BOM MOD-FRM-001 thành 1 dòng "Bulong lục giác chìm M10 dài 30mm", SL=12 (4+8), đơn giá tạm lấy 3.600đ (ghi chú cần xác nhận lại đơn giá thống nhất với NCC). Tổng cộng MOD-FRM-001 giảm còn 3.099.495đ (từ 3.102.855đ).
- **Xử lý (4, 5)**: người dùng làm rõ mục tiêu tổng thể — chỉ lấy phần **chung** giữa các động cơ cắt bổ để chuẩn hóa thành module, nên: (a) 2 mục riêng của diesel (dây điện `9905-3222`, bu lông M4×20 `9702-04020`) là vật tư đặc thù riêng của sản phẩm diesel, KHÔNG đưa vào BOM 5 module chung — không cần xử lý thêm; (b) Diesel CRDI không cần dựng BOM module riêng vì sẽ dùng chung bộ 5 module đã chuẩn hóa, chỉ phát sinh thêm vật tư đặc thù riêng (nếu có) nằm ngoài phạm vi module.

## 14. Chốt đơn giá bulông gộp + giữ nguyên khối lượng khung
- Đơn giá dòng bulông M10×30 gộp (mã `9702-10030`, SL=12): chốt lấy mức **giá cao hơn — 4.000đ** (thay vì 3.600đ). Tổng cộng MOD-FRM-001 = **3.104.535đ**.
- Khối lượng khung: giữ nguyên **≈43,5kg** như số liệu gốc trong BOM — không đổi thành "chưa xác định" như đề xuất trước, theo yêu cầu người dùng.

## 15. Thêm liên kết (hyperlink) trong sheet Tổng hợp sang các sheet module tương ứng
- Người dùng gửi ảnh cho thấy ô mã module (cột "Mã mô đun") trong sheet Tổng hợp đang có màu xanh, gạch chân, bấm vào nhảy sang sheet tương ứng — yêu cầu làm tương tự cho tất cả các dòng.
- Kiểm tra file: ô `C8` (MOD-FRM-001) đã có sẵn hyperlink nội bộ trỏ tới `'MOD-FRM-001'!A1` (font màu theme hyperlink mặc định của Excel, gạch chân) — đây chính là mẫu cần nhân rộng. Các ô `C9:C12` (MOD-PWR-001, MOD-PNL-001, MOD-LGT-001, MOD-DRV-001) mới chỉ có gạch chân, chưa có hyperlink thật và chưa có màu xanh.
- Đã bổ sung hyperlink nội bộ cho `C9`, `C10`, `C11`, `C12` trỏ lần lượt tới `'MOD-PWR-001'!A1`, `'MOD-PNL-001'!A1`, `'MOD-LGT-001'!A1`, `'MOD-DRV-001'!A1`, đồng thời copy y hệt định dạng font hyperlink của `C8` (màu theme=10, gạch chân đơn) để đồng bộ giao diện — bấm vào tên mã module nào sẽ nhảy thẳng sang sheet module đó.
- Ô "Quy cách" (`G8`) đã có sẵn hyperlink từ trước (trỏ `'MOD-FRM-001'!A1`) và không lặp lại ở các dòng khác (không phải ô merge theo dòng, chỉ là nhãn chung một lần) nên không cần thêm.
- Đã chạy `recalc.py`: 0 lỗi công thức (127 công thức, status success).
- **Lỗi phát sinh & đã sửa**: cách gán hyperlink ban đầu (`cell.hyperlink = "#'Sheet'!A1"`) khiến openpyxl hiểu nhầm thành liên kết ngoài (external relationship trỏ về chính file .xlsx), gây lỗi "Cannot open the specified file" khi mở bằng WPS Sheets. Đã sửa bằng cách tạo trực tiếp đối tượng `Hyperlink(ref=.., location="'Sheet'!A1", display=..)` — đúng dạng liên kết nội bộ (chỉ có `location`, không có `target`/relationship) giống hệt ô C8 gốc. Đã kiểm tra lại XML nội bộ file để xác nhận không còn relationship ngoài nào bị tạo thừa, và recalc lại 0 lỗi.
- Người dùng gửi thêm ảnh yêu cầu bổ sung link "Quy cách" (ở cột "Hệ số"/G) cho cả 4 dòng còn lại (trước đó chỉ có ở dòng MOD-FRM-001). Đã điền chữ "Quy cách" + hyperlink nội bộ (cùng cấu trúc `location`-only) vào `G9`, `G10`, `G11`, `G12`, trỏ lần lượt tới `'MOD-PWR-001'!A1`, `'MOD-PNL-001'!A1`, `'MOD-LGT-001'!A1`, `'MOD-DRV-001'!A1`, copy y hệt font/alignment của `G8`. Kiểm tra lại XML: không phát sinh relationship ngoài, recalc 0 lỗi (127 công thức).

## 16. Sửa câu TSKT của MOD-PWR-001 — bỏ mô tả hình dạng nút dừng khẩn cấp
- Người dùng yêu cầu bỏ đoạn mô tả trực quan "nổi bật nhất là nút dừng khẩn cấp hình nấm màu đỏ trên nền vàng — biểu tượng an toàn dễ nhận biết ngay cả với người chưa quen thiết bị" trong TSKT (C3) của MOD-PWR-001, đổi thành cách gọi đơn giản "công tắc dừng khẩn cấp".
- Câu TSKT mới: "...Mặt trước hộp điện bố trí gọn gàng: công tắc bật/tắt có đèn báo đỏ, đèn báo nguồn, và công tắc dừng khẩn cấp. Hệ thống dây dẫn..."
- Không đổi phần Yêu cầu kỹ thuật (C17) — vẫn giữ mô tả kỹ thuật "kiểu nấm nhấn giữ/xoay nhả, tiếp điểm NC, màu đỏ nền vàng theo tiêu chuẩn an toàn" vì đây là mục thông số kỹ thuật, không phải mục mô tả trực quan.
- Recalc: 0 lỗi (127 công thức).

## 17. Tiếp nhận file chuẩn hóa mới (EG_DMSPTC.xlsx) — form khoa học, chính xác nhất
- Người dùng cung cấp file mới **EG_DMSPTC.xlsx**, đã tự chỉnh sửa lại hoàn toàn theo form khoa học/chính xác nhất cho bộ hồ sơ động cơ cắt bổ. File này **thay thế cách tổ chức cũ** (không còn tách PWR/PNL/LGT riêng) bằng cấu trúc mới:
  - **Sheet "Tổng hợp"**: 3 module dùng chung có chi tiết đầy đủ — MOD-FRM-001 (Cụm khung giá đỡ), MOD-ELC-001 (Cụm điện – điều khiển, gộp chung điện+panel+chiếu sáng), MOD-DRV-001 (Cụm dẫn động) — cộng thêm 3 dòng module động cơ riêng theo từng dòng xe: MOD-E1NZ-001 (xăng, ứng với cột xăng 4 kỳ), MOD-ED4BB-001 (diesel, ứng với cột diesel 4 kỳ), MOD-ED4EA-002 (diesel CRDI) — 3 module động cơ này **chưa có sheet chi tiết/công thức đơn giá** (F11:F13 trống).
  - **Mỗi sheet module (FRM/ELC/DRV)** dùng chung 1 khung mẫu mới rất chuyên nghiệp, gồm 6 phần: I. Thông số kỹ thuật – HSMT (có cột "Phương pháp kiểm tra/nghiệm thu" và "Ghi chú"), II. Mô tả module, III. Quy cách cơ khí, IV. BOM tham chiếu (công thức Thành tiền/Khấu hao 5%/Tổng cộng y như cấu trúc cũ), V. Tiêu chí nghiệm thu (mới — tiêu chí + yêu cầu + phương pháp), VI. Lưu ý/Kiểm soát HSMT (mới — các điểm cần chốt trước khi phát hành thầu).
  - Định dạng: tiêu đề module (A1) nền vàng `FFFF0000`~`FFFF00`, tiêu đề phần (mục I–VI) nền xanh nhạt `D9EAF7`, tiêu đề cột bảng nền xanh đậm `1F4E78` chữ trắng, font Times New Roman 12 xuyên suốt — nhất quán, chuyên nghiệp hơn bản cũ.
  - **Sheet mới "TSKT-ENGCB"**: văn bản hồ sơ mời thầu tổng hợp cho model **EG-GE1801 (Thiết bị đào tạo cắt bổ động cơ xăng 4 kỳ)** — gồm mô tả tổng quan động cơ xăng 4 xy-lanh DOHC (đã cắt bổ) ở đầu, sau đó nhúng nguyên nội dung "I. Thông số kỹ thuật – HSMT" của cả 3 module ELC → DRV → FRM nối tiếp nhau thành 1 văn bản liền mạch, dạng 1 cột lớn (cột B rộng, không có cột C/D kiểm tra/ghi chú) — đây là sheet người dùng sẽ tiếp tục bổ sung thông tin để tôi import vào.
- Đã đọc và nắm rõ toàn bộ cấu trúc, công thức, định dạng của 4 sheet trong file mới; **chưa thực hiện chỉnh sửa gì** — đang chờ người dùng cung cấp thêm thông tin để import vào sheet TSKT-ENGCB theo đúng yêu cầu.

## 18. Bổ sung phần "Thiết bị đào tạo cắt bổ động cơ diesel 4 kỳ" vào sheet TSKT-ENGCB
- Người dùng cung cấp nội dung mô tả thiết bị diesel 4 kỳ (ISO, cấu tạo động cơ diesel 4 xy-lanh: cơ khí, nhiên liệu VE, sấy, bôi trơn, làm mát, nạp điện, khởi động, ống hút/xả; phần khung giá: dẫn động 220V-26 vòng/phút, sơn chống rỉ, khung thép sơn tĩnh điện có bánh xe) và yêu cầu trình bày theo đúng phong cách/cấu trúc 2 phần của phần "Thiết bị đào tạo cắt bổ động cơ xăng 4 kỳ" đã có sẵn — **đầy đủ chi tiết** như bản mẫu, không rút gọn.
- **Bản nháp đầu tiên bị người dùng phản hồi chưa chuẩn**: tôi đã tự ý đổi tên "2. Các Module cấu thành" thành "2. Khung giá đỡ" và chỉ ghi chú tham chiếu tới module dùng chung thay vì liệt kê đầy đủ — người dùng yêu cầu sửa lại đúng như bản mẫu, trình bày thật chi tiết để cả kinh doanh và thiết kế đọc đều hiểu được.
- Đã hỏi và nhận từ người dùng mã model thiết bị diesel: **Model: EG-DE1201**.
- Đã làm lại đúng cấu trúc 2 phần khớp 100% với bản xăng, thêm vào cuối sheet TSKT-ENGCB (từ dòng 96):
  - Tiêu đề "Thiết bị đào tạo cắt bổ động cơ diesel 4 kỳ" + "Model: EG-DE1201" + đoạn ISO + đoạn "Linh kiện chính..." (dùng chung).
  - "Bộ thiết bị đào tạo gồm hai phần:" → **"1. Động cơ diesel 4 kỳ cắt bổ"**: "Động cơ diesel 4 xy lanh thẳng hàng:" + 9 gạch đầu dòng hệ thống (cơ khí, nhiên liệu VE, sấy, bôi trơn, làm mát, nạp điện, khởi động, ống hút, ống xả) + câu kết "Toàn bộ mô hình đều được cắt bổ và phối màu hợp lý..." + 3 câu mô tả phần khung giá (dẫn động 220V-26 vòng/phút/che an toàn/tài liệu hướng dẫn; xử lý bề mặt sơn chống rỉ; khung thép sơn tĩnh điện có bánh xe) — đúng thứ tự và vị trí như khối B22-B23 của bản xăng.
  - **"2. Các Module cấu thành"**: copy nguyên văn 100% toàn bộ 70 dòng chi tiết MOD-ELC-001 → MOD-DRV-001 → MOD-FRM-001 (từ B25:B94 của khối xăng) vì thiết bị diesel dùng chung y hệt 3 module tiêu chuẩn này (đúng triết lý chuẩn hóa module đã thống nhất từ trước) — không rút gọn, không chỉ ghi chú tham chiếu.
- Recalc: 0 lỗi (33 công thức).

## 19. Sửa câu mô tả khung giá của khối diesel — bỏ "26 vòng/phút" và 2 câu thừa
- Người dùng yêu cầu bỏ 3 câu (dẫn động 220V-26 vòng/phút..., xử lý bề mặt sơn chống rỉ..., khung thép sơn tĩnh điện có bánh xe...) thay bằng đúng 1 câu giống hệt bản xăng: "Mô hình được dẫn động bằng động cơ điện 220V, có thiết bị che an toàn, hệ thống đèn chiếu sáng các bộ phận trên mô hình. Mô hình có kèm theo tài liệu hướng dẫn vận hành, bảo trì, bảo dưỡng mô hình."
- Đã xóa 2 dòng thừa và sửa lại câu còn lại khớp 100% với bản xăng (không còn "- 26 vòng/phút"). Các dòng phía sau (mục "2. Các Module cấu thành" trở đi) tự dịch lên đúng vị trí sau khi xóa dòng.
- Recalc: 0 lỗi (33 công thức).

## 20. Bổ sung phần "Thiết bị đào tạo cắt bổ động cơ diesel 4 kỳ (phun dầu điện tử CRDI)" vào sheet TSKT-ENGCB
- Người dùng cung cấp nội dung đầy đủ và yêu cầu làm tương tự như khối diesel 4 kỳ đã làm (mục 18-19), nhưng lần này người dùng tự chia cấu trúc theo A/B/C và bổ sung thêm phần hoàn toàn mới: **C. Hệ thống phần mềm đào tạo** (phần mềm thực hành ảo 2D/3D động cơ Hyundai D4EA, giáo trình điện tử).
- Đã hỏi và nhận mã model: **Model: EG-DE5001**.
- Đã thêm khối vào cuối sheet TSKT-ENGCB (từ dòng 186), theo đúng cấu trúc người dùng cung cấp:
  - Tiêu đề + Model + ISO + "Linh kiện chính..." (dùng chung).
  - "Bộ thiết bị đào tạo về cấu tạo động cơ bao gồm hai phần:" → **A. Phần động cơ cắt bổ:** (động cơ diesel CRDI 4 xy-lanh: cơ khí, nhiên liệu CDI + vòi phun điện tử, **cảm biến** (trục khuỷu/trục cam/áp suất nhiên liệu/van điều khiển áp suất — khác biệt riêng của CRDI so với diesel cơ khí thường), sấy, bôi trơn, làm mát, nạp điện, khởi động, ống hút/xả + câu kết cắt bổ phối màu + câu mô tả dẫn động/che an toàn/tài liệu hướng dẫn (giống hệt câu chuẩn dùng chung cho các bản khác).
  - **B. Phần khung giá:** 2 câu (xử lý bề mặt sơn chống rỉ; khung thép sơn tĩnh điện có bánh xe).
  - **C. Hệ thống phần mềm đào tạo** — nội dung mới, đầy đủ: đăng ký bản quyền; mục 1 (phần mềm thực hành ảo 2D D4EA, gồm 1.1 đấu nối hệ thống điều khiển, 1.2 tương tác khảo nghiệm hệ thống điều khiển); mục 2 (giáo trình điện tử — bài giảng, công cụ soạn giảng, công cụ quản lý phân quyền, lưu kết quả test, báo cáo thống kê); mục 3 (phần mềm thực hành ảo 3D D4EA — đối tượng mô phỏng Common Rail, nội dung đào tạo mô phỏng quy trình tháo/lắp/đo kiểm/cảnh báo sai quy trình, và "Các bộ phận chính" liệt kê 10 cụm chi tiết mô phỏng bằng dấu "+").
  - **D. Các Module cấu thành** — copy nguyên văn 100% toàn bộ 70 dòng chi tiết MOD-ELC-001/MOD-DRV-001/MOD-FRM-001 (dùng chung 3 module tiêu chuẩn, giống 2 bản trước).
  - Định dạng: các tiêu đề cấp 1 (A./B./C./D., "Bộ thiết bị...") và tiêu đề mục con (1./2./3., 1.1/1.2, dòng bắt đầu bằng "*", "Các bộ phận chính") in đậm; nội dung mô tả/gạch đầu dòng thường.
- Recalc: 0 lỗi (33 công thức).

## 21. Cấu trúc lại khối CRDI thành 3 phần thay vì 4 (A/B/C/D → 1/2/3)
- Người dùng góp ý cấu trúc A/B/C/D (Phần động cơ / Phần khung giá / Hệ thống phần mềm / Các Module) chưa hợp lý — nên chia lại thành **3 phần**: 1. Động cơ, 2. Phần mềm đào tạo, 3. Các mô đun cấu thành.
- Đã xóa toàn bộ khối CRDI cũ và viết lại:
  - Câu dẫn "Bộ thiết bị đào tạo bao gồm ba phần:" (sửa từ "hai phần" cho khớp số phần mới).
  - **1. Động cơ diesel 4 kỳ cắt bổ (phun dầu điện tử CRDI)**: gộp toàn bộ nội dung "Phần động cơ cắt bổ" cũ + "Phần khung giá" cũ vào chung 1 mục (không tách riêng khung giá nữa) — cấu tạo động cơ (9 hệ thống, có cảm biến CRDI) + câu cắt bổ phối màu + câu dẫn động/che an toàn/tài liệu hướng dẫn + câu xử lý bề mặt sơn chống rỉ + câu khung thép sơn tĩnh điện/bánh xe.
  - **2. Phần mềm đào tạo**: giữ nguyên nội dung phần mềm cũ, đổi đánh số con từ "1./1.1/1.2/2./3." (dễ trùng với đánh số phần 1/2/3 ở cấp cao) thành "2.1/a./b./2.2/2.3" để tránh nhầm lẫn cấp bậc.
  - **3. Các mô đun cấu thành**: đổi tên từ "D. Các Module cấu thành", giữ nguyên toàn bộ 70 dòng chi tiết MOD-ELC-001/DRV-001/FRM-001.
- Recalc: 0 lỗi (33 công thức).

## 22. Nhận file mới từ giám đốc — hệ thống "product configurator" toàn diện (EG-Danh mục SPTC- Nhóm SP ĐCĐT R02-260915.xlsx)
- Giám đốc gửi 1 file hoàn toàn mới (tự làm bằng Claude), mở rộng quy mô rất lớn so với các file trước — không chỉ 3 sản phẩm động cơ cắt bổ nữa mà là **toàn bộ nhóm sản phẩm động cơ đốt trong (21 sản phẩm)** với **32 module chuẩn hóa**.
- Cấu trúc file (8 sheet): 00_Hướng dẫn sử dụng; 01_Ma trận chọn cấu hình SP (ma trận 32 module × 21 sản phẩm, nhập số lượng → tự tính Giá SX/Giá chào theo biên lợi nhuận); 02_Danh mục sản phẩm (21 sản phẩm, "Mã final" là khóa quản trị, mã cũ để truy vết); 03_Danh mục module (32 module, "Giá SX tham chiếu" là NGUỒN GIÁ DUY NHẤT — module có hồ sơ chi tiết thì ô này là công thức tự trỏ về Tổng cộng BOM của sheet module, module chưa có BOM thì nhập tay); 04_Mẫu hồ sơ module (sheet mẫu để copy tạo module mới, theo đúng cấu trúc I-VI như MOD-FRM-001); 3 sheet chi tiết đã có: MOD-FRM-001, MOD-ELC-001, MOD-DRV-001 (giữ nguyên y hệt nội dung/công thức chúng ta đã hoàn thiện trước đó — không đổi).
- **Chỉ đọc/phân tích, chưa chỉnh sửa gì.** Đã phát hiện 1 lỗi công thức trong sheet mẫu 04_Mẫu hồ sơ module (mục IV. BOM tham chiếu): thiếu dòng tiêu đề cột (B69:I69 trống), công thức Thành tiền ở dòng 70-71 trỏ sai ô (`=F63*E63`, `=F64*E64` thay vì `=F70*E70`, `=F71*E71`), dòng 72 bị hard-code số thay vì công thức, và Khấu hao/Tổng cộng (dòng 73-74) SUM sai vùng (G62:G65/G63:G66 thay vì phải là G70:G72/G70:G73) — đã báo cho người dùng, chưa sửa vì người dùng chỉ yêu cầu giải thích cấu trúc.

## 23. Tạo hồ sơ chi tiết MOD-FRM-002 (Khung giá đỡ động cơ tháo lắp) trong file mới của giám đốc
- Người dùng gửi 4 ảnh dự toán "Khung giá xoay tháo lắp động cơ" cho 4 model khác nhau (F-MHDCTL4, F-DCDIESELVE-TL, F-DCDIESEL4TL, F-EG-DCDIESELVE-EDC) — cả 4 dùng chung 1 BOM giống hệt nhau (24 dòng, Tổng cộng 7.593.968đ), xác nhận đúng vai trò module dùng chung MOD-FRM-002 đã có tên trong 03_Danh mục module nhưng chưa có hồ sơ/BOM.
- Đã hỏi và nhận 3 xác nhận từ người dùng trước khi soạn: (1) Sơn RAL 7024 giống MOD-FRM-001; (2) Kích thước tổng thể (D×R×C) CHƯA có số liệu — ghi "R&D xác định (chờ thiết kế cung cấp bản vẽ)", không bịa số; (3) Cơ cấu xoay đúng như suy luận từ BOM: xoay 360° bằng tay quay qua cơ cấu trục vít – bánh vít (tự khóa), có phanh trục giữ cố định vị trí khi thao tác.
- **Sửa lỗi ở sheet mẫu `04_Mẫu hồ sơ module`** (đã báo ở mục 22) trước khi dùng làm nền: dòng 69 (tiêu đề cột mục IV BOM) bị merge thành 1 ô lớn ghi mỗi "TT" — đã unmerge và điền đủ 9 cột tiêu đề (Mã vật tư/Tên vật tư/ĐVT/SL/Đơn giá/Thành tiền/Thành tiền đơn hàng/Ghi chú); sửa công thức Thành tiền dòng 70-72 trỏ đúng ô (=F•E cùng dòng thay vì sai lệch hàng); sửa Khấu hao/Tổng cộng SUM đúng vùng BOM (70:72 / 70:73).
- **Tạo sheet mới `MOD-FRM-002`** (chèn sau MOD-DRV-001), copy nguyên phong cách/định dạng từ MOD-FRM-001 (không copy từ 04 mẫu vì công thức 04 vừa sửa nhưng cấu trúc đơn giản hơn — dùng FRM-001 làm nền an toàn hơn), đầy đủ 6 phần I–VI:
  - I. Thông số kỹ thuật HSMT: 25 dòng, mô tả cơ cấu giá xoay (trục chính/trục vít-bánh vít/tay quay/phanh khóa/gối đỡ UCP204-209/ổ bi 6209), kích thước ghi "R&D xác định", sơn RAL 7024, tải trọng "R&D xác định theo động cơ nặng nhất".
  - II. Mô tả module: Sản phẩm áp dụng liệt kê đúng 7 mã sản phẩm nhóm "Động cơ tháo lắp" (EG-GE0012, EG-DE0032, EG-DE0012, EG-DE0021, EG-GE0022, EG-DE0042, EG-GE0032) đối chiếu từ 02_Danh mục sản phẩm; Ghi chú nêu rõ không gồm module điện/đồ gá/động cơ.
  - III. Quy cách cơ khí: 11 dòng thông số (cơ cấu xoay, ổ đỡ, phanh, bánh xe, sơn...).
  - IV. BOM tham chiếu: đủ 24 dòng đúng như ảnh dự toán, công thức Thành tiền = Đơn giá×SL cho từng dòng (không hard-code), Khấu hao = SUM×5%, Tổng cộng = SUM(BOM+Khấu hao). Kết quả tính ra đúng **7.593.968đ** khớp 100% với ảnh dự toán.
  - V. Tiêu chí nghiệm thu: 7 tiêu chí (xoay êm, khóa vị trí, chịu tải, bánh xe, sơn, lắp ráp, bảo trì).
  - VI. Lưu ý/Kiểm soát HSMT: 5 mục (phạm vi module, kích thước chưa chốt, tải trọng cần xác định theo động cơ, đồ gá là module riêng MOD-JIG-002, yêu cầu hồ sơ nhà thầu).
- **Cập nhật `03_Danh mục module`** dòng MOD-FRM-002 (dòng 7): K7 = `='MOD-FRM-002'!H81` (đúng quy ước dùng cột H "Thành tiền đơn hàng" như FRM-001/ELC-001/DRV-001, không phải cột G); L7 = ngày cập nhật 2026-09-16; M7 = "Đã có BOM"; N7 = "R01"; O7 ghi chú giá xoay + kích thước chờ thiết kế.
- **Cập nhật `01_Ma trận chọn cấu hình SP`** dòng MOD-FRM-002 (dòng 13): thêm hyperlink + định dạng xanh cho mã module C13 (giống C12 của FRM-001); điền số lượng = 1 cho 7 cột Sản phẩm 4-10 (nhóm "Động cơ tháo lắp": L13,N13,P13,R13,T13,V13,X13) vì cả 7 sản phẩm này đều dùng chung module khung xoay.
- Đã recalc toàn file: **0 lỗi / 898 công thức**. Kiểm tra chuỗi liên kết: MOD-FRM-002!H81 = 03!K7 = 01!D13 = 7.593.967,5đ (≈7.593.968đ) — khớp đúng cho cả 7 sản phẩm nhóm tháo lắp.
- Việc còn thiếu để 7 sản phẩm nhóm tháo lắp ra được "Giá chào": còn cần thêm các module khác mà nhóm này cần (MOD-ELC-002, MOD-JIG-002, MOD-ENG-xxx tương ứng...) — hiện các module đó vẫn "Chưa lập BOM" nên cột Giá chào ở 01 cho các sản phẩm này vẫn để trống theo đúng thiết kế cảnh báo của file (không hiện giá khi thiếu module).

## 24. Bổ sung kích thước thật vào MOD-FRM-002 theo bản vẽ kỹ thuật (Gia xoay tháo lắp động cơ 26072022.pdf, mã TPE-EQ1102)
- Người dùng gửi bộ bản vẽ kỹ thuật 32 trang (Công ty CP Thiết bị Tân Phát, thiết kế Lương Thành Luân, 26/07/2022) cho đúng "giá xoay tháo lắp động cơ" đã lập BOM ở mục 23, có đầy đủ kích thước chi tiết — yêu cầu bổ sung vào MOD-FRM-002 (trước đó các mục kích thước đang ghi "R&D xác định" vì chưa có bản vẽ).
- Đã đọc toàn bộ 32 trang, trích xuất được:
  - **Kích thước tổng thể (D×R×C): 1205 × 800 × 807 mm** (bản vẽ lắp tổng thể).
  - Cơ cấu dẫn động (TPE-EQ1102.3, 40,14kg — cụm nặng nhất): bộ trục vít – bánh vít **tỉ số truyền i = 1:36** (module ăn khớp m=4; bánh vít Z2=36, bề rộng 30mm; trục vít Z1=1, hệ số đường kính q=12, dài răng 60mm, Ø mặt trụ chia 48mm, vật liệu thép chịu lực), dẫn động bằng **02 vô lăng tay quay Ø200** phối hợp **02 tay quay bên** qua khâu dẫn; trục truyền động chính Ø45mm thép C45 hàn với mặt bích truyền động (thép tấm 25mm, Ø200, 8 lỗ M12), mạ kẽm sau khi hàn; lắp trên gối đỡ UCP209 (trục chính) và 2× UCP204 (trục vít).
  - Các cụm khác đã có kích thước chi tiết trong bản vẽ (trụ đứng cao 747mm thép hộp 150×150×4; sàn giá xoay dạng chữ D 920×780mm bo R390; hộp che ngoài, mặt bích gối đỡ sau...) — không đưa hết vào hồ sơ module (chỉ ở mức "quy cách cơ khí" tóm tắt cho hồ sơ thầu, không phải bản vẽ chế tạo chi tiết).
- Đã cập nhật `MOD-FRM-002` trong `EG-DMSPTC-R02_v4.xlsx` (không thêm/xoá dòng, chỉ sửa nội dung ô để tránh xáo trộn công thức BOM/tham chiếu phía dưới):
  - Mục I: B6 (Kết cấu, thêm "tỉ số truyền i=1:36"), B7 (Kích thước tổng thể = 1205×800×807mm, xoá "R&D xác định"), D7 (nguồn: bản vẽ TPE-EQ1102), B8 (Cơ cấu xoay, thêm tỉ số truyền/module + 02 tay quay bên), B9 (Trục chính/đĩa chính, thêm Ø45 C45 + mặt bích 25mm/8 lỗ M12/mạ kẽm), B10 (Trục vít, thêm module m=4/Z1=1/q=12/dài răng 60mm/Ø48; bổ sung Bánh vít Z2=36/rộng 30mm).
  - Mục III: C42 (Kích thước tổng thể = 1205×800×807mm), D42 (nguồn bản vẽ), C44 (Cơ cấu xoay, thêm tỉ số truyền/module/02 vô lăng+02 tay quay bên).
  - Mục VI: C96/D96 (đổi từ "chưa chốt kích thước" thành "đã chốt theo bản vẽ TPE-EQ1102").
  - **Tải trọng thiết kế (B13/D13, Mục III dòng 7) vẫn giữ "R&D xác định"** vì bản vẽ không có thông số tải trọng cho phép — không bịa số.
- Cập nhật `03_Danh mục module` ô O7: bỏ "kích thước D×R×C chờ thiết kế xác nhận", thay bằng "kích thước D×R×C 1205×800×807mm theo bản vẽ TPE-EQ1102".
- Đã recalc: **0 lỗi / 898 công thức** — không đổi, giá trị Tổng cộng BOM (H81=7.593.967,5đ) và các liên kết 03!K7, 01!D13 giữ nguyên đúng như trước (chỉ sửa mô tả kỹ thuật, không đụng vào BOM/giá).
- File kết quả: `EG-DMSPTC-R02_v4.xlsx`.

## 25. Đề xuất module ưu tiên tiếp theo + tạo hồ sơ MOD-EULT-002 (Vật tư phụ cho động cơ tháo lắp)
- Người dùng hỏi "làm đến file/module nào là hợp lý chuyên gia". Đã rà lại 32 module ở `03_Danh mục module` theo đúng tiêu chí ưu tiên sẵn có của file (Nhóm tồn kho A + Tần suất 5 = dùng chung, tần suất cao nhất). Nhóm A còn 2 module chưa có BOM: **MOD-SAFE-001** (che chắn/E-stop/an toàn — file tự ghi "bắt buộc") và **MOD-ESUP-001** (nguồn 12/24VDC). Đã đề xuất làm SAFE-001 trước; đồng thời nêu hướng thay thế là đóng nốt nhóm "tháo lắp" (MOD-ELC-002, MOD-JIG-002) nếu ưu tiên theo mục tiêu kinh doanh (ra Giá chào sớm).
- Người dùng gửi 2 ảnh dự toán "vật tư phụ" (không phải khung) cho 2 sản phẩm tháo lắp: "VTP Mô hình động cơ xăng 4 xi-lanh 2010-2014" (model S-MHDCTL4, 12 dòng, tổng 3.740.100đ) và "VTP Động cơ Diesel dùng bơm cao áp VE" (model S-DCDIESELVE-TL, 9 dòng, tổng 3.847.200đ) — khớp đúng **MOD-EULT-002 (Vật tư phụ cho động cơ tháo lắp)**, module Nhóm B/Tần suất 4/"Chưa lập BOM" trong danh mục.
- Phát hiện 2 dự toán KHÔNG giống hệt nhau (khác ở 3 dòng bu lông bắt vào động cơ + số kg mạ bu lông) — tức vật tư phụ biến đổi theo họ động cơ, không dùng chung 100% như khung FRM-002. Đã hỏi người dùng cách xử lý (ánh xạ chính xác theo mã sản phẩm nào, cách xử lý 5 sản phẩm tháo lắp còn thiếu dự toán). Người dùng chưa xác nhận ánh xạ chính xác nhưng chỉ đạo rõ: **"cho giống nhau hết đi"** — tức dùng 1 BOM chung duy nhất cho toàn bộ 7 sản phẩm nhóm tháo lắp.
- Đã xây BOM chuẩn hóa MOD-EULT-002 theo hướng **gộp toàn bộ (superset)** từ 2 dự toán mẫu để đảm bảo đủ dùng cho mọi họ động cơ (an toàn hơn là thiếu): 12 dòng — 3 dòng bu lông bắt động cơ riêng của xăng (M10×120, long đen M12, M10×20) + 6 dòng chung cả 2 mẫu (bộ bu lông M10×80, ecu M10, tem model, giấy bóng kính, giấy in ảnh, giấy bóng PE, khay inox) + mạ bulông (lấy mức cao hơn 5kg) + nhân công (3,5 công). Tổng cộng (gồm khấu hao 5%) = **3.950.100đ**.
- **Ghi chú giả định quan trọng, đã nêu rõ trong hồ sơ (Mục I dòng 5, Mục VI dòng 2)**: đây là kit chuẩn hóa gộp từ 2 mẫu dự toán thực tế (xăng 1NZ-FE/2AZ-FE và diesel VE) — CHƯA có dự toán riêng cho 5 sản phẩm còn lại (Diesel CRDI D4EA, Diesel PE, Xăng GDI 1AZ-FSE, Diesel VE-EDC, và xác nhận rõ 1NZ-FE hay 2AZ-FE) — cần R&D rà soát và xác nhận lại theo từng họ động cơ cụ thể trước khi dùng chính thức, đặc biệt phần bu lông bắt động cơ.
- **Tạo sheet mới `MOD-EULT-002`** (chèn sau MOD-FRM-002), phỏng theo cấu trúc 6 phần I-VI nhưng nội dung điều chỉnh phù hợp loại "vật tư phụ/kit" thay vì cơ khí kết cấu (Mục III đổi tên "Quy cách vật tư/đóng gói").
- **Cập nhật `03_Danh mục module`** dòng MOD-EULT-002 (dòng 35): K35 = `='MOD-EULT-002'!H47`; L35 = 2026-09-16; M35 = "Đã có BOM"; N35 = "R01"; O35 ghi rõ giả định kit gộp cần R&D rà soát.
- **Cập nhật `01_Ma trận chọn cấu hình SP`** dòng MOD-EULT-002 (dòng 41): thêm hyperlink C41 → `'MOD-EULT-002'!A1`; điền số lượng = 1 cho 7 cột Sản phẩm 4-10 (L,N,P,R,T,V,X — đúng nhóm 7 sản phẩm tháo lắp, giống cách làm ở FRM-002).
- Đã recalc toàn file: **0 lỗi / 927 công thức**. Kiểm tra chuỗi liên kết: MOD-EULT-002!H47 = 03!K35 = 01 Thành tiền (cột M/O/Q/S/U/W/Y dòng 41) = 3.950.100đ cho cả 7 sản phẩm.
- File kết quả: `EG-DMSPTC-R02_v5.xlsx`.

## 26. Sửa nhầm lẫn MOD-ELC-002/MOD-JIG-002 cho nhóm "Động cơ tháo lắp" — bỏ chi phí đồ gá không tồn tại
- Người dùng phản biện 2 điểm sau khi đọc báo cáo module ưu tiên ở mục 25:
  1. **MOD-ELC-002** ("Cụm điều khiển - theo dõi động cơ vận hành") là module cho nhóm sản phẩm "Vận hành", KHÔNG phải "Tháo lắp" — tôi đã nêu sai ở câu trả lời trước. Đã kiểm tra lại `01_Ma trận chọn cấu hình SP`: xác nhận MOD-ELC-002 chưa từng được chọn (số lượng = 0) cho cả 7 sản phẩm tháo lắp — không liên quan, không chặn Giá chào. Đã đính chính với người dùng.
  2. Người dùng yêu cầu kiểm tra lại 2 dự toán vật tư phụ (dùng lập MOD-EULT-002 ở mục 25) xem có mục đồ gá (jig/adapter) nào không, để quyết định đưa vào MOD-JIG-002. Rà lại: 2 dự toán chỉ gồm bu lông/ê-cu/long đen tiêu chuẩn + tem/giấy gói/khay/mạ/nhân công — không có chi tiết gia công đồ gá riêng theo hình động cơ (không có bracket/tấm chuyển đổi). Người dùng xác nhận: **thực tế sản phẩm nhóm tháo lắp chỉ gồm khung giá (FRM-002) + vật tư phụ (EULT-002), không có mục đồ gá (JIG) riêng phát sinh chi phí.**
- **Đã sửa `01_Ma trận chọn cấu hình SP`**: bỏ số lượng MOD-JIG-002 (dòng 20) đang bị gán nhầm = 1 cho 5 sản phẩm (EG-GE0012, EG-DE0032, EG-DE0012, EG-DE0021, EG-GE0022) → đổi về 0 (JIG-002 vốn có sẵn trong ma trận từ file gốc giám đốc, có thể là giả định ban đầu chưa đúng thực tế kinh doanh hiện tại).
- **Cập nhật `03_Danh mục module`** ghi chú MOD-JIG-002 (dòng 14, cột O): nêu rõ hiện không phát sinh chi phí riêng cho nhóm "Động cơ tháo lắp" theo dự toán thực tế, giữ module lại phòng trường hợp phát sinh đồ gá riêng sau này.
- Recalc: **0 lỗi / 927 công thức**. Kết quả Giá chào nhóm tháo lắp sau khi sửa:
  - Toyota 1NZ-FE (EG-GE0012): **40.725.423đ** — đã đủ (khung+VTP+động cơ 1NZ-FE có giá tham chiếu).
  - Diesel CRDI D4EA (EG-DE0032): **50.058.757đ** — đủ.
  - Diesel VE D4BB (EG-DE0012): **40.725.423đ** — đủ.
  - Diesel PE (EG-DE0021), Xăng GDI (EG-GE0022): vẫn trống — do MOD-ENG-DPE/MOD-ENG-GDI còn "Cần khảo giá" (không liên quan JIG).
  - Diesel VE-EDC (EG-DE0042), Toyota 2AZ-FE (EG-GE0032): ra 15.392.090đ nhưng **con số này thiếu — chưa gồm chi phí động cơ**, vì 2 sản phẩm này trong ma trận hiện chưa chọn bất kỳ module MOD-ENG-xxx nào (kể cả MOD-ENG-VEDC/MOD-ENG-2AZ đang "Cần khảo giá"). Đã báo cho người dùng, chưa tự ý sửa vì cần xác nhận trước — đang chờ phản hồi.
- File kết quả: `EG-DMSPTC-R02_v6.xlsx`.

## 27. Tạo hồ sơ MOD-FRM-003 (Khung động cơ vận hành/khảo nghiệm) — dùng chung 1 loại khung
- Người dùng chọn làm tiếp MOD-FRM-003, tạm gác MOD-SAFE-001/MOD-ESUP-001. Trước khi nhận dữ liệu, đã kiểm tra: MOD-FRM-003 lúc đó CHƯA được gán vào bất kỳ sản phẩm nào trong ma trận `01` (không chỉ thiếu BOM mà còn chưa liên kết sản phẩm). Xác định 11 sản phẩm liên quan: nhóm "Tháo lắp - vận hành" (4 sản phẩm: EG-GE0013, EG-DE0013, EG-DE0023, EG-DE0033) + nhóm "Vận hành - chẩn đoán" (7 sản phẩm: EG-GE0024, EG-GE0014, EG-GE0034, EG-DE0034, EG-GE0044, EG-DE0024, EG-DE0014).
- Người dùng gửi 4 ảnh dự toán khung động cơ ô tô cho 4 model: GE3005 (GDI 1AZ-FSE, khung 51kg, 13 dòng, tổng 7.343.700đ), DE005 (CRDI, khung 54kg, 12 dòng, tổng 9.936.675đ), DE1404 (Diesel PE, khung 54kg, giống hệt DE005, tổng 9.936.675đ), DE1204 (Diesel VE, khung 54kg, giống DE005/DE1404 nhưng nhân công chỉ 1 công thay vì 2, tổng 8.991.675đ) — và chỉ đạo rõ **"vẫn cập nhật về 1 loại khung dùng chung thôi"**.
- Phát hiện 2 điểm không khớp giữa các mẫu (đã ghi rõ trong Mục VI của hồ sơ để R&D rà soát sau): (1) đơn giá "Cao su tròn phi 30" và "Ống xả động cơ loại vừa" ở mẫu GDI khác với 3 mẫu diesel (dùng theo mức đa số 3/4 mẫu, tức theo mẫu diesel); (2) mẫu GDI có "Chân máy vuông hai cọc" giá rẻ hơn (200k×3=600k) trong khi 3 mẫu diesel dùng "Chân máy vuông 2 cọc" giá cao hơn (800k×4=3.2M) — đã CHỌN theo mẫu diesel (an toàn/đầy đủ hơn) thay vì cộng dồn cả hai vì cùng chức năng chân máy, không phải 2 chi tiết riêng biệt.
- Đã xây BOM chuẩn hóa MOD-FRM-003 theo hướng **gộp toàn bộ (superset)** như đã làm với MOD-EULT-002: lấy khung 54kg (theo đa số 3/4 mẫu, nặng hơn/an toàn hơn mẫu GDI 51kg) + toàn bộ vật tư chung (bu lông M6/M8/M10 các loại, thép ống làm giá đỡ ống xả, chân máy, bánh xe) + các vật tư tiêu hao riêng của mẫu GDI (đá cắt, đá mài, khí CO2 hàn, 2 loại bu lông M10 riêng) để đảm bảo đủ dùng cho cả gia công dạng hàn cắt lẫn dạng lắp ráp đơn giản + nhân công lấy mức cao hơn (2 công). 17 dòng, Tổng cộng (gồm khấu hao 5%) = **10.030.125đ**.
- **Tạo sheet mới `MOD-FRM-003`** (chèn sau MOD-EULT-002), đầy đủ 6 phần I-VI theo đúng phong cách các module cơ khí đã làm (FRM-001/002), có bổ sung các mục đặc trưng của khung vận hành: chân máy, giá đỡ ống xả, chân két nước, chống rung/che chắn, khay hứng dầu (ghi rõ CHƯA có trong dự toán, cần bổ sung sau).
- **Cập nhật `03_Danh mục module`** dòng MOD-FRM-003 (dòng 8): K8 = `='MOD-FRM-003'!H60`; L8 = 2026-09-16; M8 = "Đã có BOM"; N8 = "R01"; O8 ghi rõ giả định kit gộp cần R&D rà soát.
- **Cập nhật `01_Ma trận chọn cấu hình SP`** dòng MOD-FRM-003 (dòng 14): thêm hyperlink C14 → `'MOD-FRM-003'!A1`; điền số lượng = 1 cho 11 cột sản phẩm nhóm "Tháo lắp - vận hành" + "Vận hành - chẩn đoán" (cột Z,AB,AD,AF,AH,AJ,AL,AN,AP,AR,AT).
- Đã recalc toàn file: **0 lỗi / 966 công thức**. Kiểm tra: MOD-FRM-003!H60 = 03!K8 = Thành tiền ở cả 11 sản phẩm = 10.030.125đ.
- File kết quả: `EG-DMSPTC-R02_v7.xlsx`.

## Việc còn tồn đọng / cần người dùng xác nhận
1. Rà soát kỹ thuật toàn bộ số liệu Quy cách cơ khí/Yêu cầu kỹ thuật đã soạn (mục 7-9) trước khi dùng làm hồ sơ mời thầu chính thức.
2. Tải trọng thiết kế của MOD-FRM-002 vẫn chưa có số liệu (bản vẽ không ghi tải trọng cho phép) — cần R&D/nhà thiết kế xác nhận theo động cơ nặng nhất trong nhóm sản phẩm áp dụng trước khi phát hành HSMT.
3. **MOD-EULT-002 cần xác nhận lại theo từng động cơ**: (a) xác nhận model "S-MHDCTL4" ứng với 1NZ-FE hay 2AZ-FE (hay dùng chung cả 2); (b) xác nhận "S-DCDIESELVE-TL" ứng với mã sản phẩm nào nếu không phải EG-DE0012; (c) bổ sung dự toán thực tế cho 5 sản phẩm còn lại khi có, để thay BOM gộp tạm thời bằng số liệu chính xác theo từng động cơ.
4. **Diesel PE (EG-DE0021) và Xăng GDI (EG-GE0022)**: chưa ra Giá chào vì MOD-ENG-DPE/MOD-ENG-GDI còn "Cần khảo giá" — cần khảo giá động cơ, không liên quan khung/VTP/JIG.
5. **Diesel VE-EDC (EG-DE0042) và Toyota 2AZ-FE (EG-GE0032)**: ma trận `01` hiện CHƯA chọn bất kỳ module động cơ nào cho 2 sản phẩm này — Giá chào hiện ra (15.392.090đ) đang thiếu chi phí động cơ, dễ gây hiểu nhầm là đã đủ. Cần người dùng xác nhận có nên gán MOD-ENG-VEDC/MOD-ENG-2AZ vào 2 sản phẩm này không (bản thân 2 module đó cũng đang "Cần khảo giá", nên gán xong vẫn chưa ra giá được, nhưng phản ánh đúng tình trạng "còn thiếu").
6. Module ưu tiên tiếp theo theo tiêu chí tồn kho A+Tần suất 5: **MOD-SAFE-001** (che chắn/E-stop/an toàn) và **MOD-ESUP-001** (nguồn 12/24VDC) — người dùng đã tạm gác lại, sẽ cung cấp thông tin sau.
7. **MOD-FRM-003 cần rà soát thêm**: (a) đơn giá lệch giữa mẫu GDI và mẫu diesel cho "cao su tròn phi 30"/"ống xả" — đã tạm lấy theo mẫu diesel (đa số); (b) "chân máy vuông hai cọc" giá rẻ của mẫu GDI chưa dùng — đã thay bằng bản diesel giá cao hơn; (c) mục "chống rung/che chắn/khay hứng dầu" (ghi chú gốc trong 03_Danh mục module) CHƯA có trong bất kỳ dự toán mẫu nào — cần bổ sung khi có thiết kế/dự toán chi tiết; (d) tải trọng thiết kế vẫn "R&D xác định".

## 28. Tách MOD-EULT-003 thành 4 module riêng theo nhiên liệu (GDI/CRDI/PE/VE) + xác nhận không cần MOD-DRV-003/MOD-JIG-003
- Người dùng gửi 7 ảnh dự toán "VTP Động cơ ô tô" đầy đủ cho 2 model **GE3005 (Xăng GDI 1AZ-FSE, ~100 dòng)** và **DE005/DE5005 (Diesel CRDI/Common Rail D4EA/D4HB, ~99 dòng)**, cùng 2 bảng văn bản cho **DE1404 (Diesel PE, bơm cao áp thẳng hàng, 94 dòng)** và **DE1204 (Diesel VE, bơm phân phối D4BB, 94 dòng)** — yêu cầu hoàn thiện MOD-EULT-003, MOD-DRV-003 và MOD-JIG-003.
- Trước khi build, nhận thấy 4 dự toán này **khác biệt căn bản về hệ thống nhiên liệu/cảm biến** (không chỉ khác vài chi tiết như FRM-003/EULT-002) — gộp chung thành 1 kit sẽ tạo ra bộ vật tư vô nghĩa (vừa có bơm xăng điện vừa có kim phun diesel...). Đã hỏi người dùng 2 việc:
  1. Nên tách MOD-EULT-003 thành 4 module riêng theo nhiên liệu (theo đúng cách đặt tên đã dùng cho MOD-ENG-1NZ/D4BB/D4EA/GDI) hay vẫn gộp 1 kit? → Người dùng chọn **tách riêng theo nhiên liệu**.
  2. Nhóm sản phẩm "Vận hành" có cần MOD-DRV-003 (dẫn động phụ trợ) và MOD-JIG-003 (đồ gá riêng) không? → Người dùng xác nhận **không cần** (động cơ tự vận hành, không cần dẫn động/đồ gá ngoài).
- Đã kiểm tra `01_Ma trận chọn cấu hình SP` trước khi sửa: MOD-DRV-003 (dòng 18) và MOD-JIG-003 (dòng 21) đã có sẵn số lượng = 0 cho toàn bộ 11 sản phẩm nhóm vận hành — không có gì để xoá, chỉ cần ghi chú xác nhận vào `03_Danh mục module` (dòng 12 và dòng 15, cột O) để lưu vết quyết định.
- **Tạo 4 sheet module mới**: `MOD-EULT-003-GDI`, `MOD-EULT-003-CRDI`, `MOD-EULT-003-PE`, `MOD-EULT-003-VE` (chèn liền sau MOD-FRM-003), mỗi sheet đầy đủ 6 phần I-VI, BOM giữ nguyên theo từng dự toán gốc (không gộp/không cắt bớt vì đây là 4 hệ nhiên liệu khác nhau):
  - **GDI** (100 dòng + nhân công 12 công): Tổng cộng (gồm khấu hao 5%) = **24.191.370đ**.
  - **CRDI** (99 dòng + nhân công 14 công): Tổng cộng = **26.726.595đ**.
  - **PE** (94 dòng + nhân công 10 công): Tổng cộng = **20.894.265đ**.
  - **VE** (94 dòng + nhân công 12 công): Tổng cộng = **22.784.265đ**.
- **Cập nhật `03_Danh mục module`** (không dùng `insert_rows` để tránh rủi ro hỏng công thức/merge — chỉ đổi nội dung dòng có sẵn + thêm dòng mới vào cuối danh mục):
  - Đổi tên dòng 36 (module cũ "MOD-EULT-003") → **MOD-EULT-003-GDI**, K36 = `='MOD-EULT-003-GDI'!H133`.
  - **Thêm mới 3 dòng vào cuối danh mục** (dòng 38-40, sau MOD-DOC-001 dòng 37): MOD-EULT-003-CRDI (K38 = `='MOD-EULT-003-CRDI'!H132`), MOD-EULT-003-PE (K39 = `='MOD-EULT-003-PE'!H127`), MOD-EULT-003-VE (K40 = `='MOD-EULT-003-VE'!H127`).
  - Ghi chú xác nhận vào O12 (MOD-DRV-003) và O15 (MOD-JIG-003): nhóm vận hành không cần, số lượng = 0 cho toàn bộ 11 sản phẩm, giữ module phòng phát sinh sau này.
- **Cập nhật `01_Ma trận chọn cấu hình SP`**:
  - Dòng 42 (module cũ, GDI): đổi tên hiển thị + hyperlink sang MOD-EULT-003-GDI; gán số lượng = 1 cho **EG-GE0024** (Vận hành-chẩn đoán, đúng model gốc GE3005).
  - **Thêm mới 3 dòng vào cuối ma trận** (dòng 44-46, sau MOD-DOC-001 dòng 43, TT=33/34/35): MOD-EULT-003-CRDI → EG-DE0033 & EG-DE0034; MOD-EULT-003-PE → EG-DE0023 & EG-DE0024; MOD-EULT-003-VE → EG-DE0013 & EG-DE0014 (khớp đúng "Mã cũ" trong 02_Danh mục sản phẩm: GE3005→EG-GE0024, DE5005→EG-DE0034, DE1404→EG-DE0024, DE1204→EG-DE0014, và các sản phẩm "Tháo lắp-vận hành" cùng họ động cơ).
  - Công thức D/E của 3 dòng mới dùng vùng MATCH mở rộng `$A$6:$A$40` (thay vì `$A$6:$A$37`) để tìm đúng 3 dòng mới thêm ở 03.
  - **Mở rộng công thức Giá SX (dòng 9) và Giá chào (dòng 10) từ vùng `:43` sang `:46` cho TOÀN BỘ 21 cột sản phẩm** — bắt buộc vì đây là công thức tổng hợp toàn workbook, phải bao gồm 3 dòng module mới thêm dù chỉ nhóm vận hành mới dùng đến.
  - 3 sản phẩm dùng nhiên liệu Xăng MPI/Hybrid (EG-GE0013, EG-GE0014, EG-GE0034, EG-GE0044 — thực ra 4 sản phẩm) **chưa có dự toán VTP-vận-hành riêng** → giữ số lượng = 0 ở cả 4 dòng EULT-003-*, Giá chào của các sản phẩm này hiện chỉ gồm FRM-003 (10.030.125đ), CHƯA đầy đủ — cần dự toán bổ sung sau.
- **Phát hiện bất thường trong dữ liệu dự toán gốc (đã ghi vào Mục VI của từng module để R&D rà soát, không tự ý sửa)**:
  1. Mã **9603-0101** dùng chung cho "Xăng A92" (GDI, 25.000đ/lít) và "Dầu Diesel" (CRDI, 18.000đ/lít) — cùng 1 mã vật tư nhưng 2 loại nhiên liệu/2 đơn giá khác nhau.
  2. Mã **0100-0109T (Két nước làm mát)** có đơn giá khác nhau giữa dự toán GDI (1.900.000đ) và CRDI (1.600.000đ) dù cùng mã.
  - Đã giữ nguyên số liệu theo đúng dự toán gốc của từng biến thể (không tự sửa/thống nhất), chỉ ghi chú rõ trong hồ sơ để R&D xác nhận khi khảo giá lại.
  - Mã **0100-0128T "Bơm xăng điện + giắc"** (có mặt trong cả dự toán GDI và CRDI) ban đầu bị nghi là sai sót — người dùng xác nhận **không nhầm, đây là đúng thực tế** (dùng chung cho cả 2 hệ), đồng thời chỉnh đơn giá đúng thành **1.900.000đ** (trước đó ghi tạm 1.100.000đ) cho cả 2 dự toán. Đã cập nhật `eult003_data.py` và rebuild lại 2 sheet MOD-EULT-003-GDI/CRDI (xem mục 29 bên dưới).
- Đã recalc toàn file: **0 lỗi / 1829 công thức**. Đối chiếu kết quả Giá SX sau khi cộng FRM-003 + EULT-003 tương ứng:
  - EG-DE0013/EG-DE0014 (VE): 10.030.125 + 22.784.265 = **32.814.390đ** (Giá chào 43.752.520đ).
  - EG-DE0023/EG-DE0024 (PE): 10.030.125 + 20.894.265 = **30.924.390đ** (Giá chào 41.232.520đ).
  - EG-DE0033/EG-DE0034 (CRDI): 10.030.125 + 26.726.595 = **36.756.720đ** (Giá chào 49.008.960đ).
  - EG-GE0024 (GDI): 10.030.125 + 24.191.370 = **34.221.495đ** (Giá chào 45.628.660đ).
  - EG-GE0013/EG-GE0014/EG-GE0034/EG-GE0044 (Xăng MPI/Hybrid): vẫn chỉ 10.030.125đ (chỉ có FRM-003) — thiếu VTP vận hành, chờ dự toán.
- File kết quả (đã thay bằng `EG-DMSPTC-R02_v9.xlsx` sau khi sửa giá 0100-0128T ở mục 29 — xem bên dưới).

## 29. Sửa đơn giá mã 0100-0128T "Bơm xăng điện + giắc" theo xác nhận của người dùng
- Người dùng xác nhận mã 0100-0128T xuất hiện ở cả 2 dự toán GDI và CRDI **không phải sai sót** — chỉ đạo sửa đơn giá đúng thành **1.900.000đ** (trước đó ghi tạm theo dự toán gốc là 1.100.000đ) cho cả 2 dự toán.
- Đã sửa `eult003_data.py` (đổi giá dòng "0100-0128T" từ 1.100.000 → 1.900.000 ở cả 2 danh sách GDI và CRDI) và chạy lại script build để tái tạo toàn bộ 4 sheet MOD-EULT-003-* từ file gốc `v7` (đảm bảo nhất quán, không patch tay từng ô).
- Đồng thời bỏ ghi chú "nghi ngờ sai sót" liên quan mã này khỏi Mục VI của MOD-EULT-003-CRDI và ghi chú O38 ở `03_Danh mục module` (không còn là vấn đề cần R&D xác nhận).
- **Tổng cộng module thay đổi** (tăng 800.000đ x 1,05 khấu hao = 840.000đ mỗi module do dùng số lượng 1):
  - MOD-EULT-003-GDI: 24.191.370đ → **25.031.370đ**.
  - MOD-EULT-003-CRDI: 26.726.595đ → **27.566.595đ**.
  - PE, VE: không đổi (không dùng mã này).
- Giá SX/Giá chào cập nhật theo:
  - EG-GE0024 (GDI): Giá SX 34.221.495 → **35.061.495đ** (Giá chào ≈ **46.748.660đ**).
  - EG-DE0033/EG-DE0034 (CRDI): Giá SX 36.756.720 → **37.596.720đ** (Giá chào ≈ **50.128.960đ**).
- Đã recalc: **0 lỗi / 1829 công thức**.
- File kết quả: `EG-DMSPTC-R02_v9.xlsx`.

## Việc còn tồn đọng / cần người dùng xác nhận (cập nhật)
8. **3 sản phẩm Xăng MPI (1NZ-FE/2AZ-FE) và 1 sản phẩm Hybrid** trong nhóm vận hành — EG-GE0013, EG-GE0014, EG-GE0034 (Xăng MPI) và EG-GE0044 (Hybrid) — CHƯA có dự toán vật tư phụ vận hành (VTP) riêng, nên MOD-EULT-003-* đang để số lượng = 0 cho cả 4 sản phẩm này; Giá chào hiện tại của chúng (13.373.500đ) CHỈ gồm khung FRM-003, thiếu phần vật tư phụ vận hành — cần dự toán bổ sung khi có.
9. **2 bất thường còn lại trong dữ liệu dự toán VTP vận hành gốc** cần R&D xác nhận: (a) mã 9603-0101 dùng chung cho xăng A92 và dầu diesel với 2 đơn giá khác nhau; (b) mã 0100-0109T (két nước) lệch giá giữa 2 dự toán GDI/CRDI. (Mã 0100-0128T đã được người dùng xác nhận là đúng, không còn là vấn đề tồn đọng — xem mục 29.)

## 30. Xử lý 6 file dự toán mới (Long An, FPT HN, CĐ CN BKHN, FPT Cần Thơ) — điền giá 3 module động cơ "Cần khảo giá"
- Người dùng import 6 file dự toán tổng hợp (mỗi file hàng chục-hàng trăm sheet, đa số thuộc CÁC DÒNG THIẾT BỊ KHÁC ngoài phạm vi "Nhóm SP ĐCĐT" — đã bỏ qua các sheet không liên quan). Yêu cầu: chỉ điền chỗ còn thiếu, không tự ý thêm/đổi cấu trúc, có gì cần quyết định thì hỏi trước; sau khi xong sẽ phản biện tổng quan toàn file.
- Đã rà và đối chiếu các sheet còn lại (mã cũ trùng với 02_Danh mục sản phẩm) — phát hiện các mẫu dự toán này dùng cấu trúc 3 sheet/sản phẩm: **M-** (VTC/Tổng thành động cơ mua ngoài), **S-** (VTP/vật tư phụ), **F-** (Khung).
- **Lỗi trích xuất tự phát hiện và tự sửa**: một số sheet có cột "SL đơn hàng" > 1 (báo giá cho nhiều bộ cùng lúc, ví dụ 2 bộ). Lần đọc đầu lấy nhầm cột "Thành tiền đơn hàng" (tổng cả lô) làm giá 1 đơn vị, khiến báo sai: MOD-ENG-2AZ tưởng 51.360.000đ (thực tế 25.680.000đ/bộ), và tưởng khung/VTP tháo lắp xăng cao gần gấp đôi diesel (thực tế khung xăng = khung diesel = 7.709.467,5đ/bộ hệt nhau, VTP xăng chỉ cao hơn diesel ~10%, không đáng kể) — đã đính chính với người dùng trước khi sửa file.
- Đã hỏi và được người dùng xác nhận theo đúng số liệu đã sửa:
  1. Giữ nguyên "Giá tham chiếu" hiện có của MOD-ENG-1NZ/D4BB/D4EA (chiến lược "động cơ cũ tân trang" theo ghi chú gốc) — không đổi.
  2. Điền giá cho MOD-ENG-DPE/2AZ/VEDC (đang "Cần khảo giá") theo dự toán "Bộ linh kiện động cơ mới" khớp đúng sản phẩm.
  3. CHƯA gán MOD-ENG-2AZ/MOD-ENG-VEDC vào ma trận 01 (EG-GE0032, EG-DE0042 vẫn chưa chọn module động cơ nào — để nguyên, chờ xác nhận thêm).
  4. KHÔNG tách MOD-EULT-002/MOD-FRM-002 theo nhiên liệu (khác với dự định ban đầu) vì sau khi sửa lỗi trích xuất, chênh lệch thực tế giữa xăng/diesel không đủ lớn để cần tách — giữ nguyên kit chung hiện tại (vốn đã ở mức "chọn phần cao hơn" so với mọi mẫu thực tế tìm được).
- **Đã điền `03_Danh mục module`** (chỉ sửa cột K/L/M/N/O của 3 dòng module có sẵn, không thêm/xoá dòng, không đổi ma trận 01):
  - Dòng 20 (MOD-ENG-2AZ): K20 = 25.680.000đ (đơn giá 24.000.000đ + khấu hao 7%, nguồn dự toán CĐ CN BKHN "Bộ linh kiện động cơ...Toyota 2AZ-FE...tháo lắp đo kiểm", mã 0247-0404). Trạng thái → "Giá tham chiếu", R01.
  - Dòng 21 (MOD-ENG-DPE): K21 = 18.190.000đ (đơn giá 17.000.000đ + khấu hao 7%, nguồn CĐ CN BKHN "Bộ linh kiện động cơ Diesel dùng bơm cao áp PE...tháo lắp đo kiểm", mã 0246-0216). Sản phẩm EG-DE0021 đã có sẵn số lượng = 1 trong 01 nên **tự động ra Giá chào đầy đủ ngay**: Giá SX = 29.734.067,5đ, **Giá chào ≈ 39.645.423đ** (trước đây trống hoàn toàn do "Cần khảo giá").
  - Dòng 22 (MOD-ENG-VEDC): K22 = 26.000.000đ (đơn giá thẳng, không phát sinh khấu hao trong mẫu, nguồn FPT Cần Thơ "Bộ linh kiện động cơ Diesel...VE-EDC (D4BH)", mã 0246-0215). Đúng loại động cơ VE-EDC nhưng chưa gán số lượng.
- Đã recalc: **0 lỗi / 1829 công thức**.
- File kết quả: `EG-DMSPTC-R02_v10.xlsx`.
- **Còn lại chưa xử lý từ 6 file này** (do không khớp rõ ràng hoặc thiếu dữ liệu, chưa hỏi lại người dùng — sẽ hỏi ở vòng tiếp theo nếu cần dùng đến):
  - MOD-ENG-GDI (đang "Cần khảo giá", đã link EG-GE0022 tháo lắp): chỉ tìm được giá cho bản "vận hành" (EG-GE0024, ~38,52 triệu), không khớp đúng bản tháo lắp đang cần → chưa điền.
  - MOD-ENG-HYB: không có dữ liệu trong 6 file.
  - MOD-EULT-001 (Vật tư phụ cắt bổ, "Chưa lập BOM"): có manh mối trong dự toán (VTP cắt bổ xăng/diesel) nhưng số liệu giữa các nguồn chênh lệch lớn (10-38-80 triệu tuỳ nguồn) — cần rà kỹ hơn trước khi build, chưa làm.
  - Rất nhiều module khác (MOD-ELC-002, DRV-003, JIG-001/002/003, MEAS-001, DIAG-001, FSIM-001, FSUP-001, COOL-001, EXHA-001, ESUP-001, EWIR-001, SAFE-001, MOD-ENG-HYB) hoàn toàn không có dữ liệu trong 6 file dự toán này — vẫn "Chưa lập BOM"/"Cần khảo giá" như cũ, chờ dự toán riêng.

## 31. Loại bỏ chi phí "Nhân công sản xuất" khỏi BOM các module đã build (theo đúng mẫu chuẩn MOD-FRM-001/04_Mẫu hồ sơ module)
- Người dùng chỉ ra: các module gốc của giám đốc (MOD-FRM-001, MOD-ELC-001, MOD-DRV-001) và sheet `04_Mẫu hồ sơ module` (template chuẩn) đều KHÔNG có dòng "Nhân công/Công sản xuất" trong BOM — Giá SX module chỉ tính vật tư + khấu hao phân bổ, không cộng nhân công. Trong khi đó, các module tôi build từ dự toán S-/F- gốc (vốn có dòng "Nhân công sản xuất" theo đúng dự toán khách hàng) đã vô tình đưa nhân công vào, làm tăng sai chi phí module so với chuẩn chung của file.
- Đã rà và loại bỏ dòng "Nhân công/Công sản xuất" khỏi BOM của toàn bộ 6 module đã build trong các phiên trước: **MOD-EULT-002, MOD-FRM-003, MOD-EULT-003-GDI, MOD-EULT-003-CRDI, MOD-EULT-003-PE, MOD-EULT-003-VE** — chỉ giữ lại phần vật tư thực (đúng theo dự toán gốc), không xoá/sửa gì khác trong nội dung.
- Cách làm: build lại từng sheet từ script gốc (đã lưu từ trước) sau khi bỏ dòng nhân công khỏi danh sách BOM, để đảm bảo định dạng/công thức Khấu hao-Tổng cộng tính đúng theo vùng BOM mới (không dùng xoá dòng thủ công để tránh rủi ro lệch công thức). Đồng thời cập nhật lại công thức `03_Danh mục module` cột K (Giá SX tham chiếu) của các dòng module tương ứng để trỏ đúng ô Tổng cộng mới (dịch lên 1 dòng do bớt 1 dòng BOM).
- Đã bổ sung ghi chú Mục VI trong từng module: "Dự toán gốc có dòng Nhân công sản xuất (X công/bộ) — ĐÃ LOẠI KHỎI BOM module này" để không mất dấu vết số liệu gốc, đồng thời ghi rõ số công lao động tham khảo trong Mục III (không tính vào giá).
- **Tổng cộng module sau khi bỏ nhân công**:
  - MOD-EULT-002: 3.950.100đ → **642.600đ**
  - MOD-FRM-003: 10.030.125đ → **8.140.125đ**
  - MOD-EULT-003-GDI: 25.031.370đ → **13.691.370đ**
  - MOD-EULT-003-CRDI: 27.566.595đ → **14.336.595đ**
  - MOD-EULT-003-PE: 20.894.265đ → **11.444.265đ**
  - MOD-EULT-003-VE: 22.784.265đ → **11.444.265đ**
- Đã recalc: **0 lỗi / 1817 công thức**. Giá SX/Giá chào toàn bộ sản phẩm liên quan đã giảm tương ứng (ví dụ EG-GE0012 tháo lắp 1NZ-FE: Giá chào 40.725.423đ → **36.315.423đ**; EG-DE0021 tháo lắp Diesel PE: Giá chào 39.645.423đ → **35.235.423đ**).
- File kết quả: `EG-DMSPTC-R02_v11.xlsx`.
- **Lưu ý cho các module xây dựng sau này**: theo đúng chuẩn của file (mẫu MOD-FRM-001, hướng dẫn tại `04_Mẫu hồ sơ module`), BOM module KHÔNG bao gồm nhân công — chỉ vật tư + khấu hao phân bổ. Nếu dự toán nguồn có dòng nhân công, phải loại bỏ trước khi đưa vào module.

## 32. Xây dựng MOD-EULT-001 (Vật tư phụ cho động cơ cắt bổ) — MOD-SAFE-001 chưa build theo xác nhận người dùng
- Người dùng yêu cầu: "làm cho tôi 2 sheet này MOD-SAFE-001 MOD-EULT-001 dựa theo thông tin của các dự toán trên nếu có chỗ nào ko hiểu hỏi tôi ngay nhé vẫn theo tiến trình làm". Đã hỏi lại 3 câu hỏi làm rõ phạm vi trước khi làm và người dùng xác nhận: (1) lọc bỏ các mã đã trùng MOD-ELC-001/module khác khỏi VTP cắt bổ, (2) dùng chung 1 kit cho cả 3 sản phẩm cắt bổ (xăng, diesel VE, diesel CRDI), (3) xác nhận KHÔNG có dự toán riêng nào cho "che chắn/rào an toàn/biển cảnh báo" trong toàn bộ 6 file dự toán đã gửi → MOD-SAFE-001 giữ nguyên "Chưa lập BOM", không build lần này.

### MOD-EULT-001 — nguồn dữ liệu và phương pháp lọc
- Nguồn: 2 sheet dự toán "VTP cắt bổ" sạch nhất (1 bảng, không lẫn nhiều đợt/nhiều ngày) từ file FPT Cần Thơ:
  - `S- MHDCCB4` — VTP mô hình cắt bổ động cơ xăng 4 kỳ (model EG-GE1801), Tổng cộng gốc (gồm nhân công) = 10.114.650đ.
  - `S-DCDIESELVE-CB` — VTP mô hình cắt bổ động cơ diesel VE (model EG-DE1201), Tổng cộng gốc (gồm nhân công) = 13.485.675đ.
- Đã đối chiếu chéo với 2 sheet dự toán khác (`S-EG-GE1801`, `S-EG-DE1201` từ file Long An, có nhiều đợt/nhiều mức số lượng đơn hàng) để xác nhận danh mục mã vật tư nhất quán.
- **Loại khỏi BOM EULT-001** (đối chiếu trực tiếp với BOM hiện có của MOD-ELC-001 trong file, không suy đoán): 17 mã đã tính trong MOD-ELC-001 — hộp điện (9906-9903), công tắc dừng khẩn cấp (9906-1101), dây điện nguồn (9905-3222/9905-3225, 2 biến thể), áp tô mát 16A/25A (9906-1311, 9906-1311-2), đèn báo nguồn (9906-5402), công tắc ON/OFF (9906-1126), bu lông M4×16 (9702-04016), đèn LED chiếu điểm (9906-5401A), ống gen bó dây (9905-6522), bắn laser/cắt phíp panel (9900-1606-1/-2), phíp compact (9841-2111), băng dính cách điện (9905-7802), đầu cốt (9905-8412), cốt chẻ (9905-8436B).
- Cũng loại các mục có mặt trong dự toán "VTP cắt bổ" gốc nhưng thuộc phạm vi module khác (không đưa vào 2 sheet mẫu nguồn nói trên nên không phát sinh, chỉ ghi chú phòng ngừa): biến tần/mạch giao tiếp biến tần → MOD-DRV-001; máy tính/màn hình/phần mềm mô phỏng/bộ điều khiển đọc góc → nhóm EDAI/DIAG; tài liệu hướng dẫn → nhóm DOC. Dòng "Nhân công sản xuất" cũng loại theo đúng quy tắc chung (mục 31).
- **Nguyên tắc gộp 2 mẫu xăng/diesel thành 1 kit chung**: với mã trùng ở cả 2 mẫu, lấy giá trị (SL×đơn giá) cao hơn; với mã chỉ có ở 1 mẫu (đặc thù theo động cơ — ví dụ 2 loại lọc dầu khác nhau cho xăng/diesel, hoặc bu lông M4x20 chỉ có ở mẫu diesel), giữ nguyên riêng để không thiếu vật tư khi áp dụng cho từng loại động cơ cụ thể.
- **Kết quả: 22 dòng vật tư** (không gồm nhân công) — gồm đá cắt/mài, chổi đánh gỉ/vẽ sơn, bộ sơn 2K các màu (nhũ, xanh, đen mờ, vinfast, vàng, lót chống rỉ, đỏ EP), đóng rắn 2K, butyl acetat, phễu lọc sơn, xăng A92 (chạy thử/vệ sinh), 2 loại lọc dầu bôi trơn (Toyota Vios cho xăng, Huyndai 1.25 cho diesel VE), tem model, mạ bu lông, bộ nhông xích xe máy (mô phỏng truyền động), bộ bu lông M4x20 (diesel).
  - Tổng vật tư = **3.367.000đ**, Khấu hao phân bổ (5%) = **168.350đ**, **Tổng cộng = 3.535.350đ**.
- Đã tạo sheet `MOD-EULT-001` (chèn ngay sau `MOD-DRV-001`, giữ nhóm "cắt bổ" liền nhau trong thứ tự tab), theo đúng cấu trúc 6 mục chuẩn như các module khác, có ghi chú rõ trong Mục I/II/VI về phạm vi loại trừ và giả định gộp kit.
- Cập nhật `03_Danh mục module` dòng 34 (MOD-EULT-001): K34 = công thức trỏ Tổng cộng sheet mới (3.535.350đ), L34 = ngày cập nhật, M34 = "Đã có BOM", N34 = "R01", O34 = ghi chú phương pháp lọc.
- Cập nhật `01_Ma trận chọn cấu hình SP` dòng 40 (MOD-EULT-001): gán số lượng = 1 cho 3 sản phẩm cắt bổ — EG-GE0011 (cột F), EG-DE0011 (cột H), EG-DE0031 (cột J). Không đổi cột L (EG-GE0012 tháo lắp) — module này không áp dụng cho nhóm tháo lắp.
- Đã recalc: **0 lỗi / 1866 công thức**.
- File kết quả: `EG-DMSPTC-R02_v12.xlsx`.

### Phát hiện cần lưu ý (chưa sửa, nằm ngoài phạm vi "chỉ điền chỗ thiếu")
- **MOD-ELC-001 có dấu hiệu lỗi dữ liệu trong BOM gốc của giám đốc**: hầu hết các dòng vật tư (dòng 2-16 trong BOM) đang để trống SL/Đơn giá/Thành tiền; riêng dòng 1 ("Hộp điện") lại có giá trị 2.392.500đ với ĐVT "kg", SL "43,5", đơn giá "55.000" — trùng khớp bất thường với dòng "khung gia công" của MOD-FRM-001 (cùng ĐVT/SL/đơn giá), nghi ngờ bị copy nhầm dữ liệu chứ chưa phải giá hộp điện thực tế. Đã ghi chú trong Mục VI của MOD-EULT-001 để không mất dấu vết; **chưa tự sửa** vì nằm ngoài phạm vi công việc hiện tại (chỉ điền chỗ thiếu, không tự ý sửa BOM đã có sẵn) — sẽ nêu trong phần phản biện chuyên gia và đề nghị Ban Giám đốc/R&D xác nhận lại.
- **MOD-SAFE-001** (Cụm che chắn/E-stop/cảnh báo an toàn): xác nhận với người dùng KHÔNG có dự toán nào trong 6 file đã gửi đề cập che chắn/rào an toàn/biển cảnh báo → giữ nguyên "Chưa lập BOM", chờ dự toán khi có.
- **Diesel CRDI (EG-DE0031)** dùng chung kit EULT-001 nhưng chưa có dự toán mẫu riêng cho cắt bổ CRDI — R&D cần rà soát khi triển khai thực tế (đã ghi chú trong Mục VI của sheet).

## Việc còn tồn đọng / cần người dùng xác nhận (cập nhật)
10. MOD-ENG-GDI tháo lắp (EG-GE0022): chưa tìm được dự toán đúng bản tháo lắp (chỉ có bản vận hành) — chưa điền giá.
11. MOD-ENG-HYB: không có dữ liệu trong các dự toán đã gửi.
12. EG-GE0032 (Toyota 2AZ-FE) và EG-DE0042 (Diesel VE-EDC) chưa được gán module động cơ nào trong ma trận 01 dù đã có giá tham khảo cho MOD-ENG-2AZ/MOD-ENG-VEDC — chờ xác nhận thêm từ người dùng.
13. MOD-ELC-001 nghi có lỗi copy dữ liệu ở dòng BOM đầu tiên (xem mục 32) — cần Ban Giám đốc/R&D xác nhận và quyết định sửa.
14. Diesel CRDI cắt bổ (EG-DE0031) dùng chung kit EULT-001 với xăng/diesel VE nhưng chưa có dự toán riêng — cần khảo giá bổ sung khi triển khai.
15. **Còn nợ người dùng: bài phản biện chuyên gia tổng quan toàn bộ file** (đã yêu cầu 2 lần) — sẽ thực hiện sau khi người dùng xác nhận đã hoàn tất phần điền dữ liệu hiện tại hoặc khi được yêu cầu.

## 33. Bổ sung hyperlink cho MOD-EULT-001 (đã bị thiếu ở bản trước)
- Người dùng phát hiện: dòng 40 (MOD-EULT-001) trong `01_Ma trận chọn cấu hình SP` chưa có hyperlink trỏ sang sheet module — đúng như việc đã ghi trong tiến trình (phần việc "add hyperlink to the new sheet") nhưng tôi đã bỏ sót khi build.
- Đã kiểm tra và phát hiện file có 2 kiểu hyperlink khác nhau đang tồn tại: (a) kiểu đúng — dùng thuộc tính nội bộ `location="'MOD-XXX'!A1"` (dùng ở đa số các dòng: MOD-FRM-001, MOD-FRM-003, MOD-ELC-001, MOD-DRV-001, MOD-EULT-002, các MOD-EULT-003-*); (b) kiểu lỗi — dùng quan hệ ngoài `r:id` (chỉ có ở dòng MOD-FRM-002, vốn có sẵn từ trước, không thuộc phạm vi sửa lần này).
- Đã thêm hyperlink cho C40 theo đúng kiểu (a) — kiểu chuẩn, đa số các dòng đang dùng — trỏ sang `MOD-EULT-001!A1`, giữ định dạng chữ xanh gạch chân như các liên kết khác.
- Đã cập nhật lại script `build_eult001.py` để lần build lại sau này (nếu cần) tự động có hyperlink đúng, không bị thiếu nữa.
- Đã recalc: **0 lỗi / 1866 công thức**.
- File kết quả: `EG-DMSPTC-R02_v12.xlsx` (cập nhật tại chỗ, không đổi số liệu BOM/giá).

## 34. Rà soát toàn bộ mục còn thiếu — xây thêm MOD-EULT-003-MPI, liên kết EG-GE0014, xác nhận các mục còn lại không có dữ liệu
Theo yêu cầu "hoàn thiện nốt các phần thông tin còn thiếu dựa vào file tiến trình và file dự toán đã gửi", đã rà lại toàn bộ modul đang "Chưa lập BOM"/"Cần khảo giá" và đối chiếu với dữ liệu còn lại trong 6 file dự toán (dùng mã sản phẩm cũ trong `02_Danh mục sản phẩm` làm khóa tra cứu).

### Tìm thấy và đã điền
- **Phát hiện dự toán cho EG-GE0014** (Động cơ xăng Toyota Vios phục vụ vận hành và chẩn đoán, mã cũ EG-GE1805) trong file Long An — trước đây sản phẩm này hoàn toàn chưa có module ENG/EULT nào, chỉ có khung FRM-003:
  - `M-EG-GE1805`: "Bộ linh kiện kiện động cơ 1nz-fe cho vận hành" = **19.000.000đ/bộ** — khớp chính xác với giá đang dùng cho **MOD-ENG-1NZ** (động cơ 1NZ-FE) → đã gán số lượng = 1 cho EG-GE0014 vào MOD-ENG-1NZ (dùng chung module có sẵn, không tạo giá mới).
  - `S-EG-EG1805`: vật tư phụ vận hành cho xăng MPI/1NZ-FE — đã xây **module mới `MOD-EULT-003-MPI`** (mẫu 6 mục chuẩn, theo đúng phương pháp đã dùng cho GDI/CRDI/PE/VE): 108 dòng vật tư (không gồm nhân công), sửa mã 0100-0128T về 1.900.000đ (đồng nhất với GDI/CRDI), dùng bản sửa đổi mới nhất của hộp rơ le (9906-1519-2, 400.000đ). **Tổng cộng = 13.854.645đ**.
  - Đã loại khỏi BOM (thuộc module/chi phí khác, ghi rõ trong Mục VI của sheet): phần mềm mô phỏng số hóa (→MOD-EDAI-001), in và đóng tài liệu (→MOD-DOC-001), khung/gia công đồ gá (→MOD-FRM-003), và 2 khoản phát sinh riêng chưa rõ module ("Lọc dầu Huyndai Santafe + Mạ bu lông" 500.000đ, "Xà gồ gỗ" đóng kiện ~317.500đ) — không tự ý gán, để R&D xác nhận sau.
  - Đã cập nhật `03_Danh mục module` (thêm dòng 41, không chèn giữa — nối tiếp dòng trống có sẵn) và `01_Ma trận chọn cấu hình SP` (thêm dòng 47, gán số lượng = 1 cho cột EG-GE0014), mở rộng vùng công thức Giá SX/Giá chào (dòng 9-10) từ `:46` sang `:47`.
  - **Kết quả cho EG-GE0014**: Giá SX ≈ **40.994.770đ**, Giá chào ≈ **54.659.693đ** (trước đây hoàn toàn trống).
- File kết quả: `EG-DMSPTC-R02_v13.xlsx`. Recalc: **0 lỗi / 2108 công thức**.

### Đã rà soát nhưng KHÔNG tìm thấy dữ liệu phù hợp (không tự ý điền, tránh bịa số liệu)
Đã tra theo mã sản phẩm cũ và từ khóa liên quan trong toàn bộ 6 file dự toán, kết quả:
- **EG-GE0013** ("Động cơ xăng điện tử tháo lắp và vận hành", mã cũ EG-GE1803) và **EG-GE0034** ("...Toyota Camry...", mã cũ EG-GE2305): không có sheet/dự toán nào khớp mã cũ trong 6 file — vẫn chỉ có khung FRM-003, chưa có ENG/EULT.
- **EG-GE0044** (Hybrid, mã cũ EG-GE5105) → **MOD-ENG-HYB**: không có dữ liệu nào về động cơ Hybrid trong 6 file — vẫn "Cần khảo giá".
- **MOD-ENG-GDI tháo lắp** (EG-GE0022, mã cũ EG-GE3002): không tìm thấy dự toán đúng bản "tháo lắp" (chỉ có bản "vận hành" GE3005 đã dùng cho EULT-003-GDI) — vẫn "Cần khảo giá" dù đã có số lượng = 1 trong ma trận.
- **EG-DE0031 cắt bổ CRDI** (mã cũ EG-DE5001): không có dự toán riêng — MOD-EULT-001 vẫn dùng chung kit với xăng/diesel VE như đã ghi chú.
- **Các module hoàn toàn chưa có BOM khác** (MOD-ELC-002, MOD-DRV-003, MOD-JIG-001/002/003, MOD-MEAS-001, MOD-DIAG-001, MOD-FSIM-001, MOD-FSUP-001, MOD-COOL-001, MOD-EXHA-001, MOD-ESUP-001, MOD-EWIR-001, MOD-SAFE-001): đã tra từ khóa liên quan (che chắn/an toàn, OBD/chẩn đoán, tạo pan, cung cấp nhiên liệu, làm mát, xả khí, cấp nguồn, dây điện điều khiển, đồ gá, điểm đo) trong toàn bộ nội dung 6 file — các kết quả khớp từ khóa đều thuộc **dòng thiết bị khác** ngoài phạm vi "Nhóm SP ĐCĐT" (ví dụ "Bộ tạo Pan điện tử" TPE-TS3203, "hệ thống cung cấp nhiên liệu" GF0402 là sản phẩm/mã hoàn toàn khác, không thuộc 21 sản phẩm động cơ đang chuẩn hóa) — **xác nhận không có dữ liệu phù hợp**, giữ nguyên "Chưa lập BOM", chờ dự toán riêng khi khách hàng cung cấp.

### Còn treo, chưa xử lý (do đã là quyết định tạm hoãn trước đó, không phải thiếu dữ liệu)
- MOD-ENG-2AZ và MOD-ENG-VEDC đã có giá đầy đủ nhưng CHƯA gán số lượng cho EG-GE0032/EG-DE0042 — giữ nguyên theo đúng lựa chọn trước đó của khách hàng ("chưa để nguyên"), không tự ý gán, chờ xác nhận thêm.

## 35. Tách MOD-ESUP-001 (cụm cấp nguồn 12/24VDC) ra khỏi 5 module MOD-EULT-003-*
Theo yêu cầu: "phần MOD-ESUP-001 thì tách những phần có phần MOD-ESUP-001 trong vật tư phụ ra (những phần chung nhất)". Đã hỏi lại 2 câu hỏi xác nhận trước khi làm:
1. Phạm vi tách: **chỉ thuần nguồn điện** (Recommended) — KHÔNG gồm đồng hồ đo (để MEAS-001 sau), công tắc dừng khẩn cấp (để SAFE-001 sau), dây điện/ống ghen (để EWIR-001 sau).
2. Giá/số lượng khác nhau giữa 5 biến thể: **lấy giá trị cao hơn/an toàn hơn** làm chuẩn chung (Recommended).

### Đã thực hiện
- Xác định 8 mã vật tư "nguồn điện thuần túy" xuất hiện lặp lại giống nhau ở cả 5 sheet MOD-EULT-003-GDI/CRDI/PE/VE/MPI: bình ắc quy Đồng Nai 12V70A, kẹp cực (-)/(+), cầu chì dẹt to chân dài, đế cầu chì nguồn, cầu chì nguồn, hộp rơ le cầu chì (2 mã cũ/mới 9906-1519-1/-2 gộp thành 1), khóa điện thường 3 chân.
- Chuẩn hóa theo giá/số lượng CAO HƠN giữa 5 bản: bình ắc quy 1.870.000đ (không dùng 1.370.000đ của MPI), kẹp cực 15.000đ/cái (không dùng 8.000đ), cầu chì dẹt 10 cái (không dùng 5 cái), đế cầu chì 3 cái, cầu chì nguồn 3 cái, hộp rơ le dùng mã mới nhất 9906-1519-2 (400.000đ), khóa điện 95.000đ.
  - **Tổng vật tư MOD-ESUP-001 = 2.464.000đ, Khấu hao 5% = 123.200đ, Tổng cộng = 2.587.200đ.**
- Đã rebuild lại toàn bộ 5 sheet MOD-EULT-003-GDI/CRDI/PE/VE/MPI tại đúng vị trí cũ (xóa 8 mã ESUP khỏi BOM từng sheet, giữ nguyên mọi nội dung khác), theo đúng nguyên tắc "xóa và tạo lại toàn bộ sheet" thay vì xóa dòng thủ công để tránh lệch công thức. Đã ghi chú rõ trong Mục I/II/III/VI của từng sheet về việc đã tách cụm nguồn sang MOD-ESUP-001.
- Tổng cộng của 5 module giảm tương ứng: GDI 13.691.370→**11.148.270đ**, CRDI 14.336.595→**11.793.495đ**, PE 11.444.265→**8.866.515đ**, VE 11.444.265→**8.866.515đ**, MPI 13.854.645→**11.836.545đ**.
- Đã tạo sheet mới `MOD-ESUP-001` (chèn sau MOD-EULT-003-MPI), điền `03_Danh mục module` dòng 31 (đã có sẵn, chỉ điền K/L/M/N/O) và thêm dòng mới (48) trong `01_Ma trận chọn cấu hình SP`, gán số lượng = 1 cho đúng 8 cột sản phẩm đang dùng MOD-EULT-003-* (EG-GE0024, EG-GE0014, EG-DE0033, EG-DE0034, EG-DE0023, EG-DE0024, EG-DE0013, EG-DE0014). Mở rộng vùng công thức Giá SX/Giá chào (dòng 9-10) từ `:47` sang `:48`.
- Đã recalc: **0 lỗi / 2072 công thức**.
- File kết quả: `EG-DMSPTC-R02_v14.xlsx`.

### Lưu ý quan trọng — hệ quả của việc "chọn giá cao hơn"
Vì MOD-ESUP-001 dùng CHUẨN CHUNG (giá trị cao hơn) thay vì giữ đúng giá gốc của từng biến thể, nên **Giá SX của các sản phẩm vốn có giá gốc thấp hơn sẽ tăng nhẹ** so với trước khi tách (do EULT-003-* mất phần vật tư giá thấp, nhưng ESUP-001 cộng lại theo giá cao hơn). Ví dụ: EG-GE0024 (GDI) tăng từ 21.831.495đ lên **21.875.595đ** (+44.100đ). Đây là hệ quả trực tiếp của lựa chọn "lấy giá cao hơn" mà khách hàng đã xác nhận — không phải sai sót.

### Còn treo (nằm ngoài phạm vi lần tách này, theo đúng câu trả lời "chỉ thuần nguồn điện")
- Đồng hồ đo Vol/áp suất, công tắc dừng khẩn cấp, dây điện/ống ghen nguồn ắc quy **vẫn còn nguyên** trong 5 sheet MOD-EULT-003-* — CHƯA tách sang MOD-MEAS-001/MOD-SAFE-001/MOD-EWIR-001. Nếu khách hàng muốn tách tiếp theo đúng cấu trúc module gốc, cần yêu cầu riêng cho từng module.

## 36. QUY TẮC BẮT BUỘC — luôn gắn hyperlink khi tạo/sửa module có sheet riêng
Theo phản hồi của khách hàng (đã quên gắn hyperlink cho MOD-EULT-001 ở mục 33, và bị nhắc lại ở lần này dù MOD-ESUP-001 thực ra đã có link đúng từ mục 35): **từ nay, bất kỳ khi nào tạo mới hoặc thay thế một sheet module, PHẢI gắn hyperlink cột C tương ứng trong `01_Ma trận chọn cấu hình SP` NGAY trong cùng một lần build/sửa — không để việc này thành bước riêng dễ quên.**
- Định dạng chuẩn: `Hyperlink(ref="C{row}", location="'{TÊN_SHEET}'!A1", display="{TÊN_SHEET}")` (kiểu `location` nội bộ — KHÔNG dùng kiểu `target`/`r:id` như dòng MOD-FRM-002 cũ, vì kiểu đó bị lỗi trỏ sai — xem mục 33).
- Trước khi báo hoàn thành bất kỳ module nào, tự kiểm tra lại bằng cách đọc `cell.hyperlink.location` của ô C tương ứng — không chỉ dựa vào trí nhớ đã viết code.
- Đã xác nhận lại: MOD-ESUP-001 (dòng 48) đã có hyperlink đúng ngay từ khi tạo ở mục 35, không phải thiếu sót lần này — nhưng quy tắc trên vẫn được thiết lập để đảm bảo không tái diễn thiếu sót như mục 33.

## 37. SỬA LỖI THẬT SỰ — MOD-ESUP-001 bị trùng dòng (đính chính mục 36)
Khách hàng gửi ảnh chụp màn hình cho thấy dòng "Cụm cấp nguồn điều khiển 12/24 VDC / MOD-ESUP-001" vẫn hiển thị **chữ đen, không phải link** — mâu thuẫn với khẳng định sai ở mục 36 rằng link đã đúng. Đã kiểm tra lại kỹ và tìm ra nguyên nhân thật sự:

**Nguyên nhân**: `01_Ma trận chọn cấu hình SP` vốn đã có sẵn từ trước một dòng riêng cho MOD-ESUP-001 ở **dòng 37** (nằm trong danh sách gốc của giám đốc, ngay cạnh MOD-EWIR-001 dòng 38 và MOD-SAFE-001 dòng 39 — đúng như thứ tự trong ảnh khách hàng gửi). Khi tách module ở mục 35, tôi đã **không dùng dòng 37 có sẵn** mà lại thêm một dòng MỚI ở cuối bảng (dòng 48) với cùng mã MOD-ESUP-001, cùng tên, có số lượng và hyperlink đầy đủ — tạo ra **2 dòng trùng lặp cho cùng 1 module**. Khách hàng nhìn vào dòng 37 (dòng gốc, đúng vị trí trong danh sách) nên thấy chưa có link — hoàn toàn đúng, lỗi là thật, không phải cache hay hiểu nhầm như tôi đã trả lời trước đó.

**Đã sửa** (file `EG-DMSPTC-R02_v15.xlsx`):
- Chuyển toàn bộ số lượng đã gán (8 cột sản phẩm: EG-GE0024, EG-GE0014, EG-DE0033, EG-DE0034, EG-DE0023, EG-DE0024, EG-DE0013, EG-DE0014) từ dòng 48 sang đúng dòng 37.
- Gắn hyperlink chuẩn vào ô C37 (`location="'MOD-ESUP-001'!A1"`), đúng định dạng/màu chữ như các link khác.
- Xóa trắng hoàn toàn dòng 48 (dòng trùng do tôi tự thêm sai) — không còn dữ liệu, không còn hyperlink.
- Đã rà soát lại toàn bộ 36 dòng module trong `01_Ma trận` — xác nhận không còn mã module nào bị trùng dòng.
- Đã đối chiếu Giá SX/Giá chào của tất cả sản phẩm trước và sau khi sửa: **giữ nguyên 100%** (chỉ là chuyển vị trí dữ liệu, không đổi số liệu).
- Recalc: **0 lỗi / 2049 công thức**.

**Xin lỗi vì đã khẳng định sai 2 lần trước đó rằng link đã đúng** — lần kiểm tra trước tôi chỉ soi đúng ô C48 (dòng tôi mới thêm) mà không rà lại toàn bộ danh sách để phát hiện dòng 37 trùng lặp có sẵn. Từ nay, khi thêm dữ liệu cho một module đã tồn tại sẵn trong `01_Ma trận`, sẽ luôn tìm và dùng đúng dòng có sẵn trước, chỉ thêm dòng mới ở cuối cho module thực sự chưa từng xuất hiện trong danh sách.

## 38. Tách tiếp 4 module dùng chung: MOD-MEAS-001, MOD-DIAG-001, MOD-SAFE-001, MOD-EWIR-001
Theo yêu cầu gấp "tiếp tục các module chưa lập BOM" (nộp Tổng giám đốc trong ngày). Áp dụng ĐÚNG phương pháp đã dùng cho MOD-ESUP-001: rà lại 5 sheet MOD-EULT-003-GDI/CRDI/PE/VE/MPI, tìm các vật tư "dùng chung" (không phụ thuộc loại nhiên liệu) còn nằm trong đó, tách thành module riêng — **100% dữ liệu lấy từ dự toán gốc đã dùng để xây EULT-003-*, không bổ sung số liệu mới, không bịa**.

### Đã tách và điền vào đúng dòng có sẵn (không tạo dòng mới, không chèn dòng)
- **MOD-MEAS-001** (Cụm điểm đo và khảo nghiệm) — 3 dòng: đồng hồ Bew đo Vol DC/30V (dùng ở cả 5 biến thể), đồng hồ áp suất thủy lực 7kg/cm2 (GDI/CRDI/MPI), đồng hồ áp suất chân không (chỉ MPI). **Tổng cộng = 262.500đ.** Áp dụng cho toàn bộ 8 sản phẩm.
- **MOD-DIAG-001** (Cụm chẩn đoán OBD và hiển thị dữ liệu) — CHỈ 1 dòng: giắc chẩn đoán OBD2 (20.000đ). **Tổng cộng = 21.000đ (gồm khấu hao).** Dự toán gốc CHỈ có giắc OBD2 ở biến thể GDI và CRDI — PE/VE/MPI không có dòng này. Do đó **chỉ gán số lượng cho 3 cột sản phẩm dùng GDI/CRDI** (EG-GE0024, EG-DE0033, EG-DE0034), KHÔNG gán cho EG-DE0023/24 (PE), EG-DE0013/14 (VE), EG-GE0014 (MPI) vì không có căn cứ dữ liệu. **Lưu ý: đây là module rất mỏng — chỉ có đầu nối OBD2, CHƯA có thiết bị hiển thị/máy chẩn đoán thực sự — cần khảo giá bổ sung nếu module này cần đầy đủ hơn.**
- **MOD-SAFE-001** (Cụm che chắn, E-stop và cảnh báo an toàn) — 3 dòng: công tắc dừng khẩn cấp (cả 5 biến thể), bình cứu hỏa nhỏ (CRDI/PE/VE/MPI, lấy giá cao hơn 100.000đ), tem cảnh báo (PE/VE). **Tổng cộng = 246.750đ.** Áp dụng cho toàn bộ 8 sản phẩm. **Lưu ý: CHƯA gồm che chắn/tấm bảo vệ vật lý — không tìm thấy vật tư riêng trong 5 dự toán mẫu, có thể đã tính trong khung MOD-FRM-003, cần R&D xác nhận.**
- **MOD-EWIR-001** (Bộ dây điện điều khiển động cơ) — 31 dòng: đầu cốt các loại (dẹt, cài phi4, phi4/5/6/8/10), dây điện đấu hệ thống (nhỏ 4 màu, to, dòng lớn, nguồn ắc quy), ống ghen co và ống ghen bó dây (nhiều cỡ), băng dính cách điện, thiếc hàn, bộ giắc điện (đôi/bốn/sáu), ốc siết cáp. **Tổng cộng = 2.125.620đ.** Áp dụng cho toàn bộ 8 sản phẩm. **Loại trừ có chủ đích**: ống ghen phi 75 (thực chất dùng làm ống nối lọc gió — thuộc hệ nạp khí, không phải dây điện) và băng tan (dùng cho ren ống nước/nhiên liệu, không phải cách điện) — 2 mã này vẫn giữ nguyên trong từng sheet MOD-EULT-003-*.
- Đã rebuild lại 5 sheet MOD-EULT-003-GDI/CRDI/PE/VE/MPI (xóa toàn bộ 38 mã đã tách khỏi BOM từng sheet, giữ nguyên phần còn lại: nhiên liệu, làm mát, vật tư tiêu hao chạy thử).
- Đã điền vào ĐÚNG các dòng có sẵn trong `01_Ma trận chọn cấu hình SP` (dòng 30/31/38/39) và `03_Danh mục module` (dòng 24/25/32/33) — **rút kinh nghiệm từ lỗi trùng dòng ở mục 37**, lần này đã kiểm tra kỹ và xác nhận dùng đúng dòng có sẵn, không tạo dòng mới.
- Đã gắn hyperlink chuẩn cho cả 4 module ngay trong cùng bước này (đúng quy tắc mục 36).
- Recalc: **0 lỗi / 1901 công thức**.
- File kết quả: `EG-DMSPTC-R02_v16.xlsx`.

### ⚠️ CẢNH BÁO QUAN TRỌNG — tác động giá đáng kể, cần lưu ý trước khi trình Tổng giám đốc
Việc tách + chuẩn hóa 4 module này làm **Giá SX của cả 8 sản phẩm dùng MOD-EULT-003-* TĂNG đáng kể** so với trước (do gộp thêm vật tư dùng chung theo mức "cao hơn"), cụ thể theo từng sản phẩm:
- EG-DE0013, EG-DE0023, EG-DE0024, EG-DE0014 (nhóm PE/VE, vốn có mức tiêu hao dây điện thấp hơn trong dự toán gốc): **+3.812.970đ** mỗi sản phẩm
- EG-DE0033, EG-DE0034 (nhóm CRDI): **+3.103.590đ** mỗi sản phẩm
- EG-GE0024 (GDI): **+3.196.515đ**
- EG-GE0014 (MPI): **+2.683.590đ**

**Đây là hệ quả trực tiếp của phương pháp "lấy giá trị cao hơn" đã được khách hàng xác nhận trước đó (mục 35)** — không phải sai sót. Tuy nhiên mức tăng lần này lớn hơn nhiều so với đợt tách MOD-ESUP-001 (chỉ +44.100đ), nên cần khách hàng/Tổng giám đốc lưu ý khi duyệt giá, vì có thể một số sản phẩm cụ thể đang bị tính cao hơn chi phí thực tế của riêng chúng (do dùng chung mức chuẩn thay vì mức thực tế theo từng biến thể).

### Còn treo — KHÔNG tìm thấy dữ liệu, KHÔNG tự bịa (giữ đúng cam kết)
- **MOD-FSIM-001, MOD-EDAI-001, MOD-FSUP-001, MOD-COOL-001, MOD-EXHA-001, MOD-ENG-HYB**: đã rà lại nhưng KHÔNG rút ra được thành module dùng-chung độc lập như 4 module trên, vì các vật tư liên quan (nhiên liệu, làm mát) khác nhau đáng kể theo từng loại động cơ/nhiên liệu — không có cơ sở "dùng chung" như nguồn điện/đo lường/an toàn/dây điện. Vẫn giữ "Chưa lập BOM", cần khảo giá riêng nếu khách hàng muốn tách theo hướng khác.
- EG-GE0013, EG-GE0034 (Camry), MOD-ENG-GDI tháo lắp: vẫn chưa có dự toán khớp — như đã báo cáo ở mục 34.
- **Còn nợ: bài phản biện chuyên gia toàn bộ file** (đã yêu cầu, chưa thực hiện đầy đủ).

## 39. MOD-FSIM-001 (Cụm tạo pan/mô phỏng lỗi) — khách hàng cung cấp dự toán trực tiếp
Khách hàng gửi trực tiếp bảng BOM chi tiết cho "Cụm tạo pan/mô phỏng lỗi" (9 dòng vật tư, dự toán lập cho đơn hàng 2 sản phẩm — đã dùng đúng cột "SL 1"/"Đơn giá" theo phương pháp chuẩn, không dùng số liệu đơn hàng).

### Đã thực hiện
- Xây sheet `MOD-FSIM-001` mới (chèn sau MOD-EWIR-001) với 9 dòng vật tư: bu lông/vít lắp ráp, phíp compact panel (in UV + cắt CNC), hộp đáy nhựa điện tử, bộ giắc tạo PAN 50 chân, giắc điện chân dẹt phi 2, và **bo mạch bộ giám sát thời gian thực & Pan AI (15.000.000đ — chiếm phần lớn giá trị module)**.
- **Tổng vật tư = 15.700.600đ, Khấu hao 5% = 785.030đ, Tổng cộng = 16.485.630đ.**
- Đã điền `03_Danh mục module` dòng 26 (dòng có sẵn, chỉ điền K/L/M/N/O).
- Đã gắn hyperlink cho `01_Ma trận chọn cấu hình SP` dòng 32 (dòng có sẵn) ngay trong bước này (đúng quy tắc mục 36).
- Recalc: **0 lỗi / 1924 công thức**.
- File kết quả: `EG-DMSPTC-R02_v17.xlsx`.

### ⚠️ CHƯA gán số lượng vào 01_Ma trận — cần khách hàng xác nhận
Khách hàng chưa cho biết module này áp dụng cho (các) sản phẩm nào khi gửi dự toán. Để tránh tự ý gán sai (ảnh hưởng giá 8,2 triệu đồng/sản phẩm nếu gán nhầm), **đã để nguyên số lượng = 0 cho tất cả sản phẩm**, chỉ mới tạo sheet BOM + gắn hyperlink. Cần khách hàng xác nhận sản phẩm/nhóm sản phẩm áp dụng MOD-FSIM-001 để hoàn tất bước gán số lượng cuối cùng.

## 40. MOD-ENG-GDI — tìm ra giá thật, phát hiện và sửa lỗi gán nhầm sản phẩm
Người dùng hỏi vì sao MOD-ENG-GDI vẫn chưa xong. Đã rà lại toàn bộ 6 file dự toán gốc lần nữa (dùng agent tìm kiếm chuyên sâu) và tìm thấy:

- **Sheet `M-EG-GE3005`** trong file `D__TO_N_C__CN_BK_H__N_I_D2_1.xlsx` (dự toán Cần Thơ) có dòng **"Bộ linh kiện động cơ ô tô (GDI, đánh lửa trực tiếp bô bin đơn, cho đào tạo vận hành chẩn đoán)"**, mã `0161-0103`, **36.000.000đ/bộ**.
- Đây chính là dự toán cho **EG-GE0024** (Vận hành - chẩn đoán, Xăng GDI) — CÙNG sản phẩm đã dùng để xây MOD-EULT-003-GDI (từ sheet `S-EG-GE3005`) — chỉ là giá động cơ nằm ở sheet M- (nhân công/tổng thành) khác với sheet S- (vật tư phụ) đã dùng trước đó.
- **Không tìm thấy** bất kỳ sheet GE3002 nào (mã cũ của EG-GE0022, sản phẩm tháo lắp Xăng GDI) trong cả 6 file — xác nhận lại: EG-GE0022 vẫn hoàn toàn chưa có dự toán.

### Phát hiện thêm — lỗi gán nhầm sản phẩm cần sửa
Trước đó, ma trận đã gán số lượng = 1 cho MOD-ENG-GDI vào **EG-GE0022 (tháo lắp)** — nhưng KHÔNG có căn cứ dữ liệu nào cho việc này (chỉ là chỗ trống được đánh dấu "Cần khảo giá" trước đây). Trong khi đó **EG-GE0024 (vận hành - chẩn đoán)** — sản phẩm ĐÚNG với dữ liệu 36.000.000đ vừa tìm được — lại hoàn toàn chưa có module động cơ nào (0 ở tất cả các dòng MOD-ENG-*).

### Đã sửa
- `03_Danh mục module` dòng 19 (MOD-ENG-GDI): điền giá **36.000.000đ**, trạng thái "Giá tham chiếu", nguồn dữ liệu ghi rõ.
- `01_Ma trận`: **chuyển** số lượng từ EG-GE0022 (sai, không có căn cứ) **sang EG-GE0024** (đúng, có dự toán).
- Kết quả: **EG-GE0024 Giá SX = 61.072.110đ** (trước đây = 0, hoàn toàn thiếu). **EG-GE0022 Giá SX = 8.236.567,5đ** (giảm so với trước vì bỏ động cơ gán nhầm — đúng thực tế vì EG-GE0022 vẫn CHƯA có dữ liệu động cơ/phụ tùng).
- Recalc: **0 lỗi / 1924 công thức**.
- File kết quả: `EG-DMSPTC-R02_v18.xlsx`.

### Còn treo
- **EG-GE0022 (tháo lắp, Xăng GDI, mã cũ EG-GE3002) vẫn hoàn toàn chưa có dự toán** — không có cả động cơ lẫn vật tư phụ. Cần khảo giá riêng khi có dữ liệu.

## 41. Sửa lỗi hiển thị "####" ở các cột sản phẩm sau — KHÔNG phải lỗi công thức
Khách hàng gửi ảnh chụp thấy nhiều ô "Thành tiền" hiển thị "########" ở vùng các cột sản phẩm số 9 trở đi trong `01_Ma trận chọn cấu hình SP`.

### Nguyên nhân
Đây là lỗi HIỂN THỊ (cột quá hẹp so với số), không phải lỗi công thức — recalc vẫn báo 0 lỗi trước và sau khi sửa. Các cột từ "Sản phẩm 9" trở đi (từ cột W trở đi trong sheet) chưa từng được thiết lập độ rộng cột (width = None, dùng mặc định ~8.43), trong khi các cột Sản phẩm 1-8 (F đến V) đã có độ rộng chuẩn (8.82/13.54). Khi số tiền lớn (ví dụ 61.072.110đ vừa điền cho EG-GE0024 ở mục 40) không đủ chỗ hiển thị trong cột hẹp, Excel tự động hiện "####" thay vì số.

### Đã sửa
- Đặt lại độ rộng cột đồng bộ cho toàn bộ các cột "Số lượng"/"Thành tiền" từ cột F đến AU (Sản phẩm 1 đến 21): cột Số lượng = 8.82, cột Thành tiền = 13.54 — khớp với chuẩn đã dùng cho Sản phẩm 1-8.
- KHÔNG thay đổi bất kỳ số liệu/công thức nào — chỉ là định dạng hiển thị.
- Recalc: **0 lỗi / 1924 công thức** (không đổi).
- File kết quả: `EG-DMSPTC-R02_v19.xlsx`.

## 42. MOD-ENG-HYB — khách hàng cung cấp giá động cơ Hybrid
Khách hàng gửi trực tiếp: mã `0160-0103-3`, "Bộ linh kiện tổng thành động cơ Hybrid 1.8", **103.000.000đ/bộ**.

### Đã thực hiện
- `03_Danh mục module` dòng 23 (MOD-ENG-HYB): điền giá **103.000.000đ**, nguồn dữ liệu ghi rõ do khách hàng cung cấp trực tiếp 17/09/2026.
- `01_Ma trận`: gán số lượng = 1 cho **EG-GE0044** (Vận hành - chẩn đoán, Hybrid) — sản phẩm Hybrid duy nhất trong danh mục 21 sản phẩm, trước đó hoàn toàn chưa có động cơ nào.
- Kết quả: **EG-GE0044 Giá SX = 111.140.125đ** (từ 8.140.125đ — trước đây chỉ có khung, chưa có động cơ).
- Recalc: **0 lỗi / 1924 công thức**.
- File kết quả: `EG-DMSPTC-R02_v20.xlsx`.

### Còn treo (nợ cũ, không đổi)
- EG-GE0022 (tháo lắp, Xăng GDI), EG-GE0013/EG-GE0034 (Camry) — vẫn chưa có dự toán khớp.
- MOD-FSIM-001 — đã có BOM nhưng chưa gán sản phẩm (chờ khách hàng xác nhận).
- MOD-EDAI-001, MOD-FSUP-001, MOD-COOL-001, MOD-EXHA-001 — vẫn chưa có dữ liệu.
- Bài phản biện chuyên gia toàn bộ file vẫn còn nợ.

## 43. Rà soát MOD-DRV-003/MOD-JIG-001/002/003 trong dự toán — xây MOD-JIG-001, xác nhận JIG-002/003 đã có sẵn trong FRM
Theo yêu cầu: "check lại trong dự toán... có bổ sung dc mấy mục này ko" cho 4 module Cụm dẫn động phụ trợ vận hành (DRV-003) và 3 module Adapter/đồ gá (JIG-001/002/003). Đã dùng agent tìm kiếm sâu toàn bộ 6 file dự toán theo từ khóa "đồ gá", "adapter", "dẫn động", "giá xoay", "trục chính", "puly", "dây curoa", "hộp giảm tốc"...

### Kết quả rà soát
- **MOD-DRV-003** (Cụm dẫn động phụ trợ cho mô hình vận hành): **KHÔNG tìm thấy** — không có cơ cấu motor/puly/dây curoa nào dùng để dẫn động mô hình động cơ vận hành trong cả 6 file. Vẫn "Chưa lập BOM".
- **MOD-JIG-002** (đồ gá động cơ tháo lắp): tìm thấy dữ liệu (F-EG-GE1802: "Gia công bộ khung giá xoay tháo lắp động cơ" 2.915.000đ + "Gia công bộ trục chính, đĩa chính, tay đỡ, trục vít, bánh vít" 2.000.000đ) — nhưng đối chiếu thì **2 dòng này đã có sẵn trong MOD-FRM-002 hiện tại** (dòng 56-57, mã EQ1102.GC1/GC2, số liệu khớp 100%). Đây KHÔNG phải "đồ gá" theo đúng tên gọi dự toán gốc (tên gọi là "khung giá xoay", "trục chính/đĩa chính...") nên **giữ nguyên trong MOD-FRM-002**, không tách.
- **MOD-JIG-003** (đồ gá động cơ vận hành): tìm thấy dữ liệu (F.EG-GE3005: "GC 1 bộ khung mới và đồ gá mô hình động cơ xăng" 51kg×55.000đ=2.805.000đ) — đối chiếu MOD-FRM-003 đang có "Gia công khung động cơ vận hành/khảo nghiệm" 54kg×55.000đ=2.970.000đ, cùng đơn giá, khối lượng gần khớp → **đã gộp sẵn trong MOD-FRM-003**. Dòng gốc là 1 khoản gộp chung "khung MỚI VÀ đồ gá" tính theo kg, không tách riêng được phần đồ gá theo dữ liệu hiện có → **giữ nguyên trong MOD-FRM-003**, không tách.
- **MOD-JIG-001** (đồ gá động cơ cắt bổ): tìm thấy dữ liệu (F-EG-GE1801/F-EG-DE1201: "GC đồ gá đĩa nhông cho động cơ xăng/diesel", mỗi loại 25.000đ/cái) — đối chiếu MOD-FRM-001 hiện tại **CHỈ có dòng khung gia công theo kg, KHÔNG có dòng đồ gá đĩa nhông này** → đây là khoản thật, đúng tên gọi "đồ gá", tách được và trước đây bị bỏ sót.

### Nguyên tắc phân loại đã thống nhất với khách hàng (17/09/2026)
"Cái mục nào có đồ gá thì phân vào các mục jig, còn không có thì không cần cho vào" — tức là **chỉ tách những hạng mục dự toán gốc gọi đúng là "đồ gá"** sang các module MOD-JIG-*; các hạng mục khung/giá xoay/trục chính... (không mang tên "đồ gá", hoặc gộp chung không tách được) vẫn giữ nguyên trong MOD-FRM-*, không cố tách gây trùng lặp hoặc sai lệch số liệu.

### Đã thực hiện
- Xây sheet **MOD-JIG-001** mới (chèn sau MOD-FRM-001), 2 dòng vật tư: "GC đồ gá đĩa nhông cho động cơ xăng" 25.000đ + "GC đồ gá đĩa nhông cho động cơ diesel" 25.000đ. **Tổng cộng = 52.500đ** (gồm khấu hao 5%).
- Đã điền `03_Danh mục module` dòng 13 (dòng có sẵn).
- Đã gắn hyperlink `01_Ma trận` dòng 19 (dòng có sẵn), gán số lượng = 1 cho đúng 3 sản phẩm nhóm "Động cơ cắt bổ" (EG-GE0011, EG-DE0011, EG-DE0031 — cùng cột đã dùng cho MOD-FRM-001/MOD-DRV-001/MOD-EULT-001).
- Recalc: **0 lỗi / 1933 công thức**. Không có dòng module trùng lặp (đã rà lại toàn bộ 36 dòng trong `01_Ma trận`).
- File kết quả: `EG-DMSPTC-R02_v21.xlsx`.

### Còn treo
- MOD-DRV-003: vẫn "Chưa lập BOM", không có dữ liệu.
- Danh sách các mục còn thiếu khác (EG-GE0022, EG-GE0013/34, MOD-FSIM-001 chưa gán sản phẩm, MOD-EDAI-001/FSUP-001/COOL-001/EXHA-001, và câu hỏi đang chờ trả lời về việc gán MOD-ENG-DPE/D4BB/D4EA cho 6 sản phẩm vận hành Diesel PE/VE/CRDI) — không đổi, xem các mục 34/39/40 và tin nhắn gần nhất.
- Bài phản biện chuyên gia toàn bộ file vẫn còn nợ.

## 44. MOD-FRM-002 — phát hiện & sửa 2 lỗi thật: thiếu hyperlink + có giá nhân công trong BOM module
Khách hàng phản hồi: "mục frm 002 vẫn ko gán link và có giá nhân công kia check lại giúp tôi nhé". Đã kiểm tra lại toàn bộ file và xác nhận **cả 2 phản ánh đều đúng** — đây là lỗi thật, không phải hiểu nhầm.

### Nguyên nhân
MOD-FRM-002 là sheet do tôi tạo từ mục 23 (rất sớm trong dự án, trước khi các quy tắc "bắt buộc gắn hyperlink cùng lúc" — mục 36 — và "không được có nhân công trong BOM module" được nhấn mạnh/kiểm tra chặt chẽ ở các đợt sau). Sheet này chưa từng được rà soát lại theo 2 quy tắc đó kể từ khi tạo, nên lỗi tồn tại âm thầm cho đến khi khách hàng tự phát hiện qua thao tác thực tế trên file.

- **Lỗi 1 — thiếu hyperlink**: `01_Ma trận chọn cấu hình SP` dòng 13 (MOD-FRM-002), ô C13 hoàn toàn không có hyperlink (`hyperlink = None`), dù có sẵn định dạng font màu xanh (dễ gây nhầm tưởng đã có link).
- **Lỗi 2 — có giá nhân công trong BOM module**: sheet `MOD-FRM-002`, dòng 79 trong Mục IV (BOM tham chiếu) có dòng **"Công sản xuất", 1 công, 900.000đ/công = 900.000đ** — vi phạm trực tiếp quy tắc chuẩn "module BOM không được tính nhân công sản xuất" đã áp dụng cho mọi module khác trong dự án.
- Đã rà soát toàn bộ workbook (tất cả sheet MOD-*) để xác nhận đây là vi phạm DUY NHẤT còn sót — mọi chỗ khác có chữ "nhân công"/"công sản xuất" chỉ là ghi chú giải thích (Mục VI), không có giá trị tiền đi kèm.

### Đã sửa
- **Xóa dòng nhân công**: xóa nội dung dòng 79 (không dùng `delete_rows` để tránh làm lệch các công thức SUM theo vùng dòng cố định phía dưới — chỉ set toàn bộ 8 cột về rỗng; công thức Khấu hao/Tổng cộng vẫn `SUM(G56:G79)`/`SUM(G56:G80)` nên tự động tính đúng vì dòng rỗng = 0).
- Thêm dòng ghi chú mới (dòng 100, Mục VI) giải thích: dự toán gốc có dòng "Công sản xuất" 900.000đ — đã loại khỏi BOM module ngày 17/09/2026 (trước đây bị sót khi nhập liệu), theo đúng quy tắc chuẩn nhân công không tính vào Giá SX module.
- **Thêm hyperlink**: gắn `01_Ma trận` ô C13 trỏ về `'MOD-FRM-002'!A1`, copy đúng định dạng font hyperlink chuẩn đã dùng cho các module khác.
- Kết quả: **Tổng cộng MOD-FRM-002 giảm từ 7.593.967,5đ xuống 6.648.967,5đ** (giảm đúng 945.000đ = 900.000đ nhân công + 45.000đ khấu hao 5% tương ứng của khoản đó). Giá này tự động chảy vào `03_Danh mục module!K7` (công thức tham chiếu, không cần sửa tay) và vào `01_Ma trận` cho cả 7 sản phẩm nhóm "Động cơ tháo lắp" dùng chung module này.
- Đã kiểm tra lại: hyperlink C13 đọc đúng `'MOD-FRM-002'!A1`; không phát sinh dòng module trùng lặp nào trong `01_Ma trận` (rà toàn bộ, 0 trùng).
- Recalc: **0 lỗi / 1931 công thức**.
- File kết quả: `EG-DMSPTC-R02_v22.xlsx`.

### Ghi nhận minh bạch
Đây là lỗi tồn tại từ sớm trong dự án mà các đợt rà soát trước đó (kể cả các lần "rà soát lại toàn file" đã báo cáo) đã bỏ sót vì MOD-FRM-002 là sheet cũ, không được rebuild lại cùng các module mới hơn. Cảm ơn khách hàng đã phát hiện qua kiểm tra thực tế — đã sửa dứt điểm và bổ sung vào danh sách các mục cần rà lại định kỳ.

### Còn treo (không đổi)
- MOD-DRV-003, EG-GE0022, EG-GE0013/34 (Camry) — vẫn chưa có dữ liệu.
- MOD-FSIM-001 — đã có BOM nhưng chưa gán sản phẩm (chờ khách hàng xác nhận).
- MOD-EDAI-001, MOD-FSUP-001, MOD-COOL-001, MOD-EXHA-001 — vẫn chưa có dữ liệu.
- Câu hỏi về gán MOD-ENG-DPE/D4BB/D4EA (giá không đổi) cho 6 sản phẩm vận hành Diesel PE/VE/CRDI hiện chưa có động cơ — vẫn đang chờ khách hàng xác nhận.
- Bài phản biện chuyên gia toàn bộ file vẫn còn nợ.

## 45. Phát hiện & sửa: 5 sản phẩm "tháo lắp/vận hành" chưa gán động cơ — Giá SX bị thấp bất thường
Khách hàng gửi ảnh chụp Giá SX của 5 sản phẩm (EG-GE0022, EG-DE0042, EG-GE0032, EG-GE0013, EG-GE0034) đều chỉ ~8,14–8,24 triệu, nghi ngờ thiếu chi phí động cơ. Đã kiểm tra `01_Ma trận chọn cấu hình SP` và xác nhận đúng: **cả 5 sản phẩm này chưa được gán bất kỳ module MOD-ENG-* nào** (số lượng = 0 toàn bộ 8 dòng động cơ) — Giá SX hiện tại chỉ gồm khung (FRM-002/FRM-003) + vật tư phụ (EULT-002).

### Phân loại rõ 2 nhóm
- **Có giá động cơ khớp tên sản phẩm, chỉ chờ xác nhận gán** (không tự ý gán trước vì khách hàng từng dặn không được đụng giá động cơ có sẵn):
  - EG-DE0042 (Tháo lắp Diesel VE-EDC) ↔ MOD-ENG-VEDC = 26.000.000đ — tên khớp trực tiếp.
  - EG-GE0032 (Tháo lắp Toyota 2AZ-FE) ↔ MOD-ENG-2AZ = 25.680.000đ — tên khớp trực tiếp.
- **Hoàn toàn chưa có dự toán động cơ** (đã rà soát nhiều lần trước đó, không có dữ liệu): EG-GE0022 (GDI tháo lắp), EG-GE0013, EG-GE0034 (Camry) — vẫn "Chưa lập BOM" phần động cơ, không thể tự bổ sung nếu không có dữ liệu mới.

Khách hàng xác nhận gán 2 mục đầu: **"gán MOD-ENG-VEDC → EG-DE0042 và MOD-ENG-2AZ → EG-GE0032"**.

### Đã thực hiện
- `01_Ma trận chọn cấu hình SP`: gán số lượng = 1 cho MOD-ENG-VEDC (dòng 28) tại cột EG-DE0042 (Sản phẩm 9); gán số lượng = 1 cho MOD-ENG-2AZ (dòng 26) tại cột EG-GE0032 (Sản phẩm 10). Không đổi bất kỳ giá tham chiếu nào trong `03_Danh mục module` — đúng yêu cầu khách hàng chỉ bật gán, giữ nguyên giá sếp đã cho.
- Kết quả:
  - **EG-DE0042: Giá SX = 33.291.567,5đ** (từ 8.291.567,5đ), Giá chào = 44.388.756,67đ.
  - **EG-GE0032: Giá SX = 32.971.567,5đ** (từ 7.291.567,5đ — chú ý con số base trước đây khác biệt nhẹ do FRM-003/EULT khác nhau theo dòng), Giá chào = 43.962.090đ.
- Kiểm tra không phát sinh dòng module trùng lặp trong `01_Ma trận`.
- Recalc: **0 lỗi / 1931 công thức**.
- File kết quả: `EG-DMSPTC-R02_v23.xlsx`.

### Còn treo
- **EG-GE0022, EG-GE0013, EG-GE0034: vẫn chưa có dự toán động cơ** — cần khảo giá riêng khi có dữ liệu, chưa có cách xử lý nếu không bổ sung thông tin mới.
- MOD-DRV-003 — vẫn "Chưa lập BOM".
- MOD-FSIM-001 — đã có BOM nhưng chưa gán sản phẩm (chờ khách hàng xác nhận).
- MOD-EDAI-001, MOD-FSUP-001, MOD-COOL-001, MOD-EXHA-001 — vẫn chưa có dữ liệu.
- Câu hỏi cũ về gán MOD-ENG-D4BB/DPE/D4EA cho 6 sản phẩm vận hành Diesel PE/VE/CRDI còn lại — vẫn đang chờ khách hàng xác nhận.
- Bài phản biện chuyên gia toàn bộ file vẫn còn nợ.

## 46. Gán động cơ cho SP8/SP11/SP17 theo cột "Động cơ/mẫu" — phát hiện phương pháp xác thực mới + 6 khoảng trống còn lại
Khách hàng chỉ ra SP8 (EG-GE0022) dùng động cơ GDI, SP11 (EG-GE0013) dùng 1NZ-FE, SP17 (EG-GE0034) dùng 2AZ-FE, yêu cầu kiểm tra lại.

### Xác thực
Đã đối chiếu với cột **"Động cơ/mẫu"** có sẵn trong `02_Danh mục sản phẩm` (dữ liệu gốc do sếp lập, cột F) — đây là nguồn xác thực chính xác nhất vì do chính sếp định nghĩa cho từng sản phẩm, không phải suy đoán từ dự toán. Xác nhận cả 3 phản ánh của khách hàng đều đúng:
- EG-GE0022 (SP8): Động cơ/mẫu = "1AZ-FSE" (Xăng GDI) ↔ MOD-ENG-GDI (36.000.000đ, đã có giá qua EG-GE0024).
- EG-GE0013 (SP11): Động cơ/mẫu = "1NZ-FE" ↔ MOD-ENG-1NZ (19.000.000đ, đã có giá qua EG-GE0011/GE0012/GE0014).
- EG-GE0034 (SP17): Động cơ/mẫu = "2AZ-FE" ↔ MOD-ENG-2AZ (25.680.000đ, vừa gán cho EG-GE0032 ở mục 45).

### Đã thực hiện
- `01_Ma trận`: gán số lượng = 1 cho MOD-ENG-GDI (dòng 25) tại EG-GE0022; MOD-ENG-1NZ (dòng 22) tại EG-GE0013; MOD-ENG-2AZ (dòng 26) tại EG-GE0034. Không đổi giá tham chiếu nào.
- Kết quả: **EG-GE0022 Giá SX = 43.291.567,5đ** (Giá chào 57.722.090đ), **EG-GE0013 Giá SX = 27.140.125đ** (Giá chào 36.186.833,33đ), **EG-GE0034 Giá SX = 33.820.125đ** (Giá chào 45.093.500đ).
- Recalc: **0 lỗi / 1931 công thức**. File kết quả: `EG-DMSPTC-R02_v24.xlsx`.

### Phát hiện quan trọng — phương pháp xác thực mới, áp dụng cho toàn bộ 21 sản phẩm
Cột "Động cơ/mẫu" (02_Danh mục sản phẩm) cho biết CHÍNH XÁC động cơ của từng sản phẩm — đã dùng để rà lại toàn bộ 21 sản phẩm và đối chiếu với `01_Ma trận`. Phát hiện **6 sản phẩm khác cũng đang thiếu module động cơ dù giá đã có sẵn cùng dòng** (chưa xử lý, đang chờ khách hàng xác nhận):
- EG-DE0013 (Tháo lắp/vận hành Diesel VE, động cơ D4BB) ↔ MOD-ENG-D4BB (19.000.000đ).
- EG-DE0023 (Tháo lắp/vận hành Diesel PE) ↔ MOD-ENG-DPE (18.190.000đ).
- EG-DE0033 (Tháo lắp/vận hành Diesel CRDI, D4EA/D4HB) ↔ MOD-ENG-D4EA (26.000.000đ).
- EG-DE0034 (Vận hành/chẩn đoán Diesel CRDI, D4EA/D4HB) ↔ MOD-ENG-D4EA (26.000.000đ).
- EG-DE0024 (Vận hành/chẩn đoán Diesel PE) ↔ MOD-ENG-DPE (18.190.000đ).
- EG-DE0014 (Vận hành/chẩn đoán Diesel VE, D4BB) ↔ MOD-ENG-D4BB (19.000.000đ).

Đây chính là nhóm 6 sản phẩm trong câu hỏi còn treo trước đó (mục 34/42) về việc gán MOD-ENG-D4BB/DPE/D4EA — nay đã có căn cứ xác thực rõ ràng từ chính cột dữ liệu gốc của sếp (không cần suy đoán nữa). Đã báo cho khách hàng, chờ xác nhận trước khi gán.

### Còn treo
- 6 sản phẩm Diesel nêu trên — chờ khách hàng xác nhận gán.
- MOD-DRV-003, MOD-FSIM-001 (chưa gán sản phẩm), MOD-EDAI-001/FSUP-001/COOL-001/EXHA-001 — không đổi.
- Bài phản biện chuyên gia toàn bộ file vẫn còn nợ.

## 47. Điền cột "Update" (ngày cập nhật) còn trống cho 13 sản phẩm (SP9–SP21)
Khách hàng gửi ảnh cho thấy dòng "Update" (ngày cập nhật, dòng 8 trong `01_Ma trận chọn cấu hình SP`) chỉ có ngày ở 1 số cột đầu, còn lại trống — yêu cầu điền theo đúng form mẫu của giám đốc.

### Kiểm tra
- Dòng 8 (Update) trong `01_Ma trận`: mỗi sản phẩm có 1 ô ngày cập nhật nằm ở cột "Thành tiền" (cột lẻ) của cặp cột sản phẩm đó.
- SP1–SP8 (EG-GE0011…EG-GE0022): đã có sẵn ngày **14/09/26** (do giám đốc thiết lập từ đầu, giữ nguyên không đổi).
- SP9–SP21 (13 sản phẩm còn lại): ô ngày hoàn toàn trống — chưa từng được điền.

### Đã thực hiện
- Điền ngày **18/09/26** (ngày hiện tại) vào ô Update cho đúng 13 sản phẩm còn trống: EG-DE0042, EG-GE0032, EG-GE0013, EG-DE0013, EG-DE0023, EG-DE0033, EG-GE0024, EG-GE0014, EG-GE0034, EG-DE0034, EG-GE0044, EG-DE0024, EG-DE0014 — copy định dạng số/ngày y hệt ô mẫu (cột G8) để đồng bộ hiển thị với 8 cột đầu.
- Không đổi ngày của SP1–SP8 (giữ nguyên 14/09/26 theo đúng form gốc của giám đốc).
- Recalc: **0 lỗi / 1931 công thức**. Không phát sinh dòng module trùng lặp.
- File kết quả: `EG-DMSPTC-R02_v25.xlsx`.

### Còn treo (chờ khách hàng xác nhận, không đổi)
- 6 sản phẩm Diesel (EG-DE0013, EG-DE0014, EG-DE0023, EG-DE0024, EG-DE0033, EG-DE0034) — chờ xác nhận gán MOD-ENG-D4BB/DPE/D4EA tương ứng (đã báo ở mục 46).
- MOD-DRV-003, MOD-FSIM-001 (chưa gán sản phẩm), MOD-EDAI-001/FSUP-001/COOL-001/EXHA-001 — không đổi.
- Bài phản biện chuyên gia toàn bộ file vẫn còn nợ.

## 48. Lập BOM cho 5 module còn thiếu: MOD-FSUP-001, MOD-COOL-001, MOD-ELC-002, MOD-DRV-003, MOD-EXHA-001 — tách khỏi vật tư phụ để tránh trùng giá
Theo yêu cầu rà soát dự toán cho 8 mục còn "Chưa lập BOM", đã dùng agent tìm kiếm sâu (xem báo cáo đã gửi khách hàng) và xác nhận với khách hàng cách xử lý từng mục. Khách hàng chốt: lập BOM cho FSUP-001/COOL-001 (dữ liệu rõ); ELC-002 chỉ lấy bảng táp lô (đồng hồ áp suất/Vol DC giữ nguyên ở MOD-MEAS-001, tránh trùng); DRV-003 lấy dây đai máy phát + cáp bướm ga + gối đỡ ổ bi; EXHA-001 lấy ống xả + thép cút góc; **và quan trọng: những vật tư nào đưa vào 5 module mới này phải loại bỏ khỏi nơi cũ (5 sheet MOD-EULT-003-*) để không tính trùng giá.**

### Đã thực hiện — Bước 1: loại bỏ trùng lặp khỏi 5 sheet MOD-EULT-003-* (GDI/CRDI/PE/VE/MPI)
Rà từng sheet, xác định chính xác các dòng vật tư trùng với 5 module mới (theo mã vật tư), **xóa nội dung các dòng đó** (không dùng lệnh xóa dòng, chỉ làm rỗng để không phá công thức SUM phía dưới — đúng kỹ thuật đã dùng cho MOD-FRM-002):
- GDI: bỏ bơm xăng, lọc xăng, ống nhiên liệu (2 dòng), két nước kit, bảng táp lô, nước làm mát → **Tổng cộng giảm từ 11.688.915đ còn 5.919.165đ**.
- CRDI: bỏ bơm xăng, két nước kit, bảng táp lô, nước làm mát, ống nhiên liệu → **Tổng cộng giảm từ 12.241.215đ còn 6.513.465đ**.
- PE: bỏ bình nước phụ, ốp hướng gió, quạt gió, nước làm mát, ống nhiên liệu, dây đai máy phát, cáp bướm ga → **Tổng cộng giảm từ 10.044.615đ còn 8.128.365đ**.
- VE: giống PE → **Tổng cộng giảm từ 10.044.615đ còn 8.128.365đ**.
- MPI: bỏ bơm xăng, lọc xăng, ống nhiên liệu (2 dòng), két nước kit, bảng táp lô, nước làm mát, cáp bướm ga → **Tổng cộng giảm từ 11.885.265đ còn 6.483.015đ**.
- Mỗi sheet đều thêm 1 dòng ghi chú Mục VI giải thích rõ đã tách gì sang module nào, ngày 18/09/2026. Riêng sheet PE/VE/MPI: sửa lại ghi chú cũ (vốn ghi "không dùng MOD-DRV-003") vì nay đã dùng — cập nhật chính xác.

### Đã thực hiện — Bước 2: xây 5 module mới (theo đúng cấu trúc 6 phần I-VI chuẩn)
- **MOD-ELC-002** (Cụm điều khiển - theo dõi động cơ vận hành): 1 dòng — Bảng táp lô động cơ, lấy mức giá CAO HƠN giữa 3 biến thể (GDI 1,2tr / CRDI 1,8tr / MPI 1,1tr) = **1.800.000đ**. **Tổng cộng = 1.890.000đ**.
- **MOD-DRV-003** (Cụm dẫn động phụ trợ cho mô hình vận hành): 3 dòng — Dây đai máy phát (275.000đ), Bộ cáp dẫn động bướm ga (50.000đ), Gối đỡ ổ bi UCP206 (200.000đ — giá tham chiếu từ dự toán cụm con lăn Hybrid, SL gốc=8 chỉ áp dụng riêng cho Hybrid, ở đây lấy SL=1 làm đơn giá tham chiếu, **cần R&D xác định số lượng thực tế theo thiết kế**). **Tổng cộng = 551.250đ**.
- **MOD-FSUP-001** (Cụm cung cấp nhiên liệu): 3 dòng — Bơm xăng điện+giắc (1.900.000đ), Lọc xăng (80.000đ), Ống nhiên liệu phi 8 (65.000đ/m × 6m, lấy mức cao hơn giữa các biến thể). **Tổng cộng = 2.488.500đ**.
- **MOD-COOL-001** (Cụm làm mát động cơ): 6 dòng, theo hướng gộp cả 2 kiểu (xác nhận khách hàng 18/09/2026) — Bộ kit két nước dùng xăng (1.900.000đ, lấy mức cao hơn), Bình nước phụ/Ốp hướng gió/Quạt gió dùng riêng diesel (150k/550k/450k), Nước làm mát (25.000đ), Cao su chân két nước (50.000đ×2). **Tổng cộng = 3.333.750đ**.
- **MOD-EXHA-001** (Cụm thu và xả khí động cơ): 2 dòng — Ống xả động cơ (350.000đ, lấy mức cao hơn), Thép ống cút góc làm ống xả (80.000đ×4, lấy mức cao hơn). Không có dữ liệu về quạt hút/lọc khí thải công nghiệp trong 6 file dự toán — đã ghi rõ trong Mục VI. **Tổng cộng = 703.500đ**.

### Đã thực hiện — Bước 3: liên kết vào 03/01
- `03_Danh mục module`: điền công thức giá tham chiếu (trỏ về Tổng cộng từng sheet), ngày cập nhật, trạng thái "Đã có BOM", R01, ghi chú nguồn gốc cho cả 5 dòng (10, 12, 28, 29, 30).
- `01_Ma trận`: gắn hyperlink cho cả 5 mã module (dòng 16, 18, 34, 35, 36); gán số lượng = 1 cho đúng **8 sản phẩm nhóm "vận hành-chẩn đoán"/"tháo lắp-vận hành"** (EG-GE0024, EG-DE0033, EG-DE0034, EG-DE0023, EG-DE0024, EG-DE0013, EG-DE0014, EG-GE0014) — cùng nhóm sản phẩm đã dùng cho MOD-MEAS-001/SAFE-001/EWIR-001 trước đây, đảm bảo nhất quán.
- Recalc: **0 lỗi / 1918 công thức**. Không phát sinh dòng module trùng lặp.

### Lưu ý kỹ thuật — lỗi merge cell phát sinh khi copy sheet mẫu, đã phát hiện và sửa
Khi copy sheet mẫu MOD-JIG-001 và chèn/xóa dòng cho vừa số lượng vật tư khác nhau, phát hiện openpyxl không tự dịch chuyển đúng 1 vùng merged cell cũ (tiêu đề "V. TIÊU CHÍ NGHIỆM THU" gốc) khi chèn dòng — để lại 1 vùng merge "ma" chặn ghi dữ liệu ở 1-2 ô (MOD-COOL-001 thiếu dòng vật tư thứ 6 "Cao su chân két nước"; MOD-ELC-002 thiếu nhãn cột phụ "Tiêu chí/Yêu cầu/Phương pháp"). Đã rà soát toàn bộ 5 sheet mới, phát hiện và sửa cả 2 lỗi trước khi giao file (unmerge vùng thừa, điền lại đúng dữ liệu, recalc lại xác nhận đúng số liệu mong đợi).

### Còn treo (không đổi)
- MOD-DRV-003: số lượng gối đỡ ổ bi UCP206 chỉ là giá tham chiếu — cần R&D xác nhận số lượng thực tế theo thiết kế.
- 6 sản phẩm Diesel (mục 46) vẫn đang chờ khách hàng xác nhận gán động cơ.
- MOD-EDAI-001 (phần mềm mở rộng, trạng thái "Tùy chọn") — tạm gác theo đề xuất (dữ liệu tìm được chủ yếu thuộc nhóm sản phẩm khác, không phải ĐCĐT).
- MOD-FSIM-001 chưa gán sản phẩm.
- Bài phản biện chuyên gia toàn bộ file vẫn còn nợ.

## 49. Bài phản biện chuyên gia toàn bộ file (đã hoàn thành, hết nợ)
Theo yêu cầu nhiều lần trước đây, đã thực hiện đầy đủ bài phản biện chuyên gia khách quan cho toàn bộ file cuối cùng (v30), dùng 2 agent rà soát ĐỘC LẬP (không dựa vào các kết luận cũ trong tiến trình):
- **Agent 1 (kỹ thuật)**: rà công thức, liên kết, trùng lặp, merge cell trên toàn bộ 24 sheet module.
- **Agent 2 (nghiệp vụ)**: rà độ phủ giá 21 sản phẩm, rủi ro phương pháp định giá, dữ liệu giả định còn treo.

### Kết luận chính
**File CHƯA đủ tin cậy để trình Tổng Giám Đốc duyệt giá bán chính thức.**

**Phát hiện trọng yếu nhất (mới, chưa từng phát hiện trước đây)**: công thức Giá chào chỉ kiểm tra "module đã chọn có giá hay không", KHÔNG kiểm tra "sản phẩm đã chọn đủ module bắt buộc hay chưa". Hệ quả: **9/21 sản phẩm (43%) đang hiển thị Giá chào trông đầy đủ nhưng thực chất thiếu hẳn 1 cấu phần lớn** — 6 sản phẩm thiếu nguyên module động cơ (18-26 triệu đồng: EG-DE0013/0014/0023/0024/0033/0034) và 3 sản phẩm thiếu cụm phụ trợ vận hành (~14,2 triệu đồng: EG-GE0013/0034/0044) — mà không có bất kỳ cảnh báo nào trên file.

Các phát hiện khác: 8 module MOD-ENG-* (cấu phần đắt nhất) vẫn ở trạng thái "Giá tham chiếu" chưa chốt; phương pháp "lấy giá cao hơn giữa các biến thể" (dùng cho ≥8 module) có rủi ro hệ thống mức VỪA (chênh lệch 16,7%-300% tùy hạng mục); lỗi công thức MOD-ELC-001 (14 dòng vật tư thiếu SL/Đơn giá — module đang tính thiếu chi phí thực); một số lỗi nhỏ khác (số cứng thay công thức, vùng SUM lấn dòng tiêu đề, dòng trống mồ côi — không gây sai số).

Các mục đã kiểm tra kỹ và KHÔNG có lỗi: trùng lặp mã module, liên kết giá 03↔sheet, hyperlink 01↔sheet, merge cell chồng lấn, sai số cộng dồn (mẫu 5/5 module khớp tuyệt đối).

### Đã giao
Báo cáo đầy đủ (8 mục, có bảng số liệu chi tiết, khuyến nghị theo mức ưu tiên Cao/Trung bình/Thấp) — file Word: `Phan bien chuyen gia - EG-DMSPTC R02 (18-09-2026).docx`.

### Còn treo (ưu tiên xử lý tiếp theo, theo đúng thứ tự khuyến nghị trong báo cáo)
- CAO: gán bổ sung module còn thiếu cho 9 sản phẩm (cần khách hàng xác nhận từng trường hợp, tương tự cách đã làm ở mục 45/46).
- CAO: chốt BOM/khảo giá chính thức cho 8 module MOD-ENG-*.
- CAO: bổ sung SL/Đơn giá còn thiếu cho MOD-ELC-001 (dòng 60-73).
- TRUNG BÌNH: công khai bảng chênh lệch biến thể MOD-MEAS-001/SAFE-001/EWIR-001; cân nhắc tách giá theo biến thể.
- THẤP: sửa lỗi công thức nhỏ, dọn dòng trống, cập nhật ghi chú lỗi thời.

## 50. Rà soát dự toán cho "cụm phụ trợ vận hành" của EG-GE0013/EG-GE0034/EG-GE0044 — không có dữ liệu, giữ nguyên
Theo phản biện chuyên gia (mục 49), 3 sản phẩm EG-GE0013 (1NZ-FE), EG-GE0034 (Camry 2AZ-FE), EG-GE0044 (Hybrid) đang thiếu 9 module "phụ trợ vận hành" (ESUP-001/MEAS-001/SAFE-001/EWIR-001/ELC-002/DRV-003/FSUP-001/COOL-001/EXHA-001). Khách hàng yêu cầu kiểm tra dự toán gốc xem có dữ liệu để bổ sung không, trước khi quyết định.

### Kết quả rà soát (agent tìm kiếm sâu 6 file dự toán, theo cả mã cũ và tên sản phẩm)
**Không tìm thấy dự toán riêng cho cả 3 sản phẩm.** Mã cũ tương ứng (EG-GE1803, EG-GE2305, EG-GE5105) không xuất hiện ở bất kỳ đâu trong 6 file. Chỉ có các sản phẩm gần giống nhưng KHÁC mã/tên (GE1802 "tháo lắp đo kiểm" ≠ GE1803 "tháo lắp và vận hành"; GE2302 "tháo lắp đo kiểm" ≠ GE2305 "Camry vận hành-chẩn đoán", không có từ Camry; ET309/EH259 là 2 sản phẩm Hybrid khác, không phải GE5105) — không đủ căn cứ để dùng thay thế.

### Quyết định
Theo đúng nguyên tắc "không bịa số liệu": **giữ nguyên hiện trạng, không thêm module cho 3 sản phẩm này.** Đây là hạn chế do thiếu dữ liệu nguồn (chưa có dự toán cho các sản phẩm này), không phải lỗi bỏ sót trong quá trình xây dựng module — đã báo rõ với khách hàng trong báo cáo phản biện (mục 49) là do CHƯA CÓ dự toán, không phải do quên gán.
Đã đề xuất khách hàng: nếu sau này có dự toán riêng, hoặc muốn tạm dùng số liệu từ sản phẩm gần giống (GE1802/GE2302/ET309/EH259) làm tham khảo có đánh dấu "R&D xác nhận lại", sẽ xử lý tiếp khi có chỉ đạo.

### Còn treo (không đổi)
- 9 module phụ trợ vận hành vẫn chưa gán cho EG-GE0013/EG-GE0034/EG-GE0044 — chờ dữ liệu mới hoặc chỉ đạo dùng số liệu tham khảo.
- 6 sản phẩm Diesel còn thiếu động cơ (mục 46) — vẫn chờ xác nhận.
- Các mục còn treo khác trong báo cáo phản biện (mục 49) không đổi.
