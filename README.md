# Hệ Thống Tự Động Sao Lưu, Đồng Bộ & Quản Trị Học Bổng K04 (GEMS – LIMES)

Bộ mã nguồn khởi tạo hoàn chỉnh gồm **Google Sheet Master trên Drive** + **Backend Google Apps Script (`Code.gs`)** + **Giao diện GitHub Pages (`index.html`, `config.js`, `assets/`)**.

## Cấu trúc thư mục
- `Code.gs` & `appsscript.json`: Backend Google Apps Script (tự động sao lưu đa nguồn, bảo vệ cột Admin đã sửa, API cho Form đăng ký & Cổng quản trị).
- `index.html`: Giao diện đăng ký Học bổng K04 (tương đồng 100% các trường của Google Form gốc) và Cổng Quản trị có xác thực PIN.
- `config.js`: Điểm cấu hình duy nhất (dán URL Web App Apps Script vào `APPS_SCRIPT_URL`).
- `assets/logo_gems_goc.png` & `assets/logo_vien_limes_goc.png`: 2 logo PNG tách nền chuẩn của Tập đoàn GEMS và Viện Nghiên Cứu Y Học Sự Sống.

## Hướng dẫn triển khai nhanh (3 bước)

### Bước 1: Gắn Backend Apps Script vào Google Sheet Master
1. Mở bảng tính **Master_QuanTri_SaoLuu_HocBong_K04** đã tạo sẵn trên Google Drive.
2. Vào **Tiện ích mở rộng (Extensions) → Apps Script**.
3. Dán toàn bộ nội dung file `Code.gs` vào trình soạn thảo và lưu lại.
4. (Khuyến nghị) Trong **Cài đặt dự án (Project Settings)**, tích chọn **Hiển thị tệp kê khai "appsscript.json"** rồi dán nội dung `appsscript.json`.
5. Chạy thử hàm `dongBoTatCaNguon` (cấp quyền lần đầu) để kéo toàn bộ dữ liệu từ file K04 gốc về tab `DanhSach_K04_Master`.
6. Chạy hàm `caiDatTriggerTuDong` (hoặc chọn trên menu **GEMS K04 - Quản Trị → Cài đặt tự động sao lưu định kỳ**) để hệ thống tự động sao lưu mỗi 15 phút.

### Bước 2: Triển khai Web App (API)
1. Trong Apps Script, bấm **Triển khai (Deploy) → Tùy chọn triển khai mới (New deployment)**.
2. Chọn loại **Ứng dụng web (Web app)**:
   - Thực thi dưới dạng (**Execute as**): **Tôi (Me)**
   - Ai có quyền truy cập (**Who has access**): **Bất kỳ ai (Anyone)**
3. Bấm **Triển khai**, sao chép **URL ứng dụng web** (`https://script.google.com/macros/s/.../exec`).

### Bước 3: Đưa lên GitHub Pages
1. Tạo repository mới trên GitHub và tải lên: `index.html`, `config.js`, và thư mục `assets/`.
2. Mở `config.js`, dán URL vừa sao chép vào dòng `APPS_SCRIPT_URL: '...'`.
3. Vào **Settings → Pages → Branch: main → Save** để bật giao diện công khai.
4. Vào tab `CauHinh_HeThong` trên Google Sheet Master để đổi mã `ADMIN_PIN` mặc định (`GEMS2026`) sang mã bảo mật riêng của bạn.
