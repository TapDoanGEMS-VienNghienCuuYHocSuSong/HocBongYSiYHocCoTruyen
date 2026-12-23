# Hệ Thống Đăng Ký & Quản Trị Sao Lưu Tự Động — Học Bổng Y Sĩ YHCT K04 (GEMS & LIMES) — v2.1

## 1. Cấu trúc bộ file v2.1

```text
├── index.html                  # Trang ĐĂNG KÝ công khai K04 (3D Nước tinh khiết, GEMS Ocean Blue, tự động đối chiếu kết quả thi 3 Level)
├── quantri.html                # Cổng QUẢN TRỊ riêng biệt (PIN, đồng bộ đa nguồn, đối chiếu thi 3 Level, định dạng màu, xuất CSV)
├── config.js                   # Cấu hình URL Web App Apps Script (giữ nguyên URL đã dán nếu nâng cấp từ bản trước)
├── Code.gs                     # Backend Google Apps Script v2.1 (tích hợp tra cứu & đối chiếu 3 file kết quả thi LIMES)
├── appsscript.json             # Manifest quyền chuẩn Apps Script
├── assets/
│   ├── logo_gems_goc.png       # Logo chính thức Tập đoàn GEMS
│   └── logo_vien_limes_goc.png # Logo chính thức Viện Nghiên Cứu Y Học Sự Sống (LIMES)
└── README.md                   # Hướng dẫn triển khai & nâng cấp
```

## 2. Tính năng mới ở phiên bản v2.1 (Tự động đối chiếu 3 file kết quả thi LIMES)

- **Kết nối Zero-Code với 3 file kết quả thi chính thức** (cấu hình trong tab `CauHinh_HeThong` của Master Sheet):
  - `EXAM_SHEET_L1_ID`: `LIMES_KET_QUA_THI_LEVEL_1` (quét tất cả tab `TU_SI_LEVEL_1`, `CONG_DONG_LEVEL_1`, `KHAC_LEVEL_1`, bỏ qua tab lỗi).
  - `EXAM_SHEET_L2_ID`: `LIMES_KET_QUA_THI_LEVEL_2` (quét tất cả tab `TU_SI_LEVEL_2`, `CONG_DONG_LEVEL_2`, `KHAC_LEVEL_2`).
  - `EXAM_SHEET_L3_ID`: `LIMES_KET_QUA_THI_LEVEL_3` (quét tất cả tab `TU_SI_LEVEL_3`, `CONG_DONG_LEVEL_3`, `KHAC_LEVEL_3`).
- **Ngay trên trang Đăng ký (`index.html`)**:
  - Khi học viên nhập **Số điện thoại** hoặc **Email (@gmail.com)** (hoặc bấm nút **Kiểm tra kết quả thi 3 Level**), hệ thống tự động đối chiếu 3 file thi và hiển thị 3 thẻ kết quả **Level 1 – Level 2 – Level 3** (điểm `%`, số chứng nhận, link xem chứng nhận PDF).
  - Tự động chọn đúng tiến độ 3 Level trong dropdown và tự động điền thông tin còn trống (Họ tên, Email, SĐT, Mã GEMS) nếu khớp.
  - Khi bấm gửi đăng ký, backend tự động ghi kết quả xác thực vào 2 cột `KetQua_DoiChieu_3Level` (cột X) và `ChiTiet_Diem_3Level` (cột Y) trong Master Sheet.
- **Ngay trên Cổng Quản trị (`quantri.html`) & Google Sheet Master**:
  - Nút **Đối chiếu thi 3 Level** quét lại toàn bộ danh sách chỉ với 1 chạm, cập nhật KPI **Đạt đủ 3 Level**, bộ lọc theo kết quả thi và xuất kèm đầy đủ trong file CSV.

## 3. Hướng dẫn nâng cấp nhanh (2 bước)

### Bước 1: Cập nhật Backend Google Apps Script
1. Mở Google Sheet Master (`Master_QuanTri_SaoLuu_HocBong_K04`) → **Tiện ích mở rộng** → **Apps Script**.
2. Thay toàn bộ nội dung `Code.gs` bằng file `Code.gs` (v2.1).
3. Nhấn **Triển khai** → **Quản lý các bản triển khai** → nhấn biểu tượng bút chì (Chỉnh sửa) → chọn **Phiên bản mới** → **Triển khai** (giữ nguyên URL Web App cũ, không cần sửa `config.js`).

### Bước 2: Cập nhật giao diện lên GitHub Pages
1. Vào kho lưu trữ GitHub `HocBongYSiYHocCoTruyen`.
2. Tải lên đè 3 file: `index.html`, `quantri.html`, `README.md` (**giữ nguyên file `config.js` hiện tại trên GitHub** nếu đã dán sẵn `APPS_SCRIPT_URL`).
3. Đợi 1–2 phút và kiểm tra:
   - Trang đăng ký: `https://tapdoangems-viennghiencuuyhocsusong.github.io/HocBongYSiYHocCoTruyen/`
   - Trang quản trị: `https://tapdoangems-viennghiencuuyhocsusong.github.io/HocBongYSiYHocCoTruyen/quantri.html`
