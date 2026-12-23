# Hệ Thống Đăng Ký & Quản Trị Sao Lưu Tự Động — Học Bổng Y Sĩ YHCT K04 (GEMS & LIMES) — v2.0

## 1. Cấu trúc bộ file v2.0 (Tách riêng 2 trang độc lập)

```text
├── index.html                  # Trang ĐĂNG KÝ công khai cho học viên K04 (3D Nước tinh khiết, GEMS Ocean Blue, không lộ link Quản trị)
├── quantri.html                # Cổng QUẢN TRỊ riêng biệt (bảo mật bằng mã PIN, đồng bộ đa nguồn, định dạng màu, xuất CSV)
├── config.js                   # Cấu hình URL Web App Apps Script (giữ nguyên URL đã dán nếu nâng cấp từ bản trước)
├── Code.gs                     # Backend Google Apps Script v2.0 (sao lưu đa nguồn, upsert an toàn, định dạng bảng màu dropdown)
├── appsscript.json             # Manifest quyền chuẩn Apps Script (đã bỏ quyền Google Forms)
├── assets/
│   ├── logo_gems_goc.png       # Logo chính thức Tập đoàn GEMS
│   └── logo_vien_limes_goc.png # Logo chính thức Viện Nghiên Cứu Y Học Sự Sống (LIMES)
└── README.md                   # Hướng dẫn triển khai & nâng cấp
```

## 2. Điểm mới nổi bật ở phiên bản v2.0

- **Tách hoàn toàn 2 trang riêng biệt**:
  - Trang đăng ký học viên: `https://tapdoangems-viennghiencuuyhocsusong.github.io/HocBongYSiYHocCoTruyen/`
  - Trang quản trị nội bộ (chỉ chia sẻ cho Ban Tổ Chức): `https://tapdoangems-viennghiencuuyhocsusong.github.io/HocBongYSiYHocCoTruyen/quantri.html`
- **Bỏ hẳn tính năng tạo Google Form liên kết** vì học viên đăng ký trực tiếp ngay trên giao diện GitHub Pages.
- **Giao diện nhận diện GEMS & hiệu ứng nước tinh khiết 3D**:
  - Sóng nước SVG 3D chuyển động đa lớp, bong bóng nước trong suốt nổi lên, ánh sáng khúc xạ tươi mát và thẻ kính mờ cao cấp.
  - Bảng màu chữ xanh nước biển GEMS (`#001F5C`, `#0057B8`, `#0098EB`) rõ nét, tương phản cao, dễ đọc trên cả điện thoại và máy tính.
- **Tự động điền & chuẩn hóa thông minh trên trang đăng ký**:
  - **63 tỉnh/thành Việt Nam (địa giới cũ)**: Gõ không dấu hoặc viết tắt (`HCM`, `HN`, `DN`, `SG`, `CT`...) tự gợi ý và điền nhanh, kết hợp ô địa chỉ chi tiết địa phương cũ (số nhà, đường, phường/xã, quận/huyện).
  - **Tự động IN HOA Họ và tên tiếng Việt** + **kiểm tra lỗi chính tả / thiếu dấu tiếng Việt** và đề xuất nút sửa nhanh 1 chạm.
  - **Kiểm tra thời gian thực đuôi `@gmail.com`** và số điện thoại Việt Nam (giữ nguyên số `0` đầu).
  - **Dropdown chọn nhanh & tự động gợi ý** cho trình độ tốt nghiệp, tiến độ 3 level Viện Nghiên Cứu YHSS và Team Tổng Đại Sứ / Đại Sứ (đồng bộ danh sách team thực tế từ bảng Master).

## 3. Hướng dẫn nâng cấp nhanh (2 bước)

### Bước 1: Cập nhật Backend Google Apps Script
1. Mở Google Sheet Master (`Master_QuanTri_SaoLuu_HocBong_K04`) → **Tiện ích mở rộng** → **Apps Script**.
2. Thay toàn bộ nội dung file `Code.gs` bằng file `Code.gs` (v2.0) trong gói này.
3. Trong mục **Cài đặt dự án** → bật **Hiển thị tệp kê khai "appsscript.json"** → thay nội dung bằng `appsscript.json` (v2.0).
4. Nhấn **Triển khai** → **Quản lý các bản triển khai** → nhấn biểu tượng bút chì (Chỉnh sửa) → chọn **Phiên bản mới** → **Triển khai** (giữ nguyên URL Web App cũ, không cần sửa `config.js`).

### Bước 2: Cập nhật giao diện lên GitHub Pages
1. Vào kho lưu trữ GitHub `HocBongYSiYHocCoTruyen`.
2. Tải lên đè các file: `index.html`, `quantri.html`, `README.md` (và đảm bảo thư mục `assets/` có đủ 2 logo).
3. **Lưu ý quan trọng**: Nếu `config.js` trên GitHub đã điền sẵn `APPS_SCRIPT_URL`, hãy **giữ nguyên file `config.js` hiện tại trên GitHub** (không cần tải đè file `config.js` mẫu).
4. Đợi 1–2 phút để GitHub Pages cập nhật, sau đó kiểm tra:
   - Trang đăng ký: `https://tapdoangems-viennghiencuuyhocsusong.github.io/HocBongYSiYHocCoTruyen/`
   - Trang quản trị: `https://tapdoangems-viennghiencuuyhocsusong.github.io/HocBongYSiYHocCoTruyen/quantri.html` (Mã PIN mặc định: `GEMS2026`, có thể đổi trong tab `CauHinh_HeThong`).
