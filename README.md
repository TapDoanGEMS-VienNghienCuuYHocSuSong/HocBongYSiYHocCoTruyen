# Hệ Thống Đăng Ký & Quản Trị Đa Khóa — Học Bổng Toàn Phần Y Sĩ Y Học Cổ Truyền (GEMS & LIMES) — v3.0 (Quy mô 200.000 học viên)

## 1. Kiến trúc chịu tải cao & chống mất dữ liệu (v3.0)

1. **Tự động phân vùng lưu trữ (Auto-Sharding mỗi 50.000 dòng)**:
   - Khi tab chính chạm 50.000 hồ sơ, hệ thống tự động tạo phân vùng tiếp theo (`DanhSach_HocBong_P2`, `P3`, `P4`...) để đảm bảo không bao giờ chạm giới hạn 10 triệu ô của Google Sheets hay bị chậm bảng tính.
2. **Xác minh kết quả thi 3 Level siêu tốc — không làm nghẽn Apps Script**:
   - Chỉ mục Hash phân mảnh lưu trong `CacheService` (10 phút) + trigger làm mới định kỳ mỗi 10 phút giúp tra cứu mất `< 50ms`, **không mở 3 file Google Sheet ngoài** trong lúc cao điểm đăng ký.
   - Trên trình duyệt học viên có bộ nhớ đệm phiên (`EXAM_SESSION_CACHE`) và khóa chống bấm liên tục — tránh gọi Apps Script nhiều lần cho cùng một SĐT/Email.
3. **Cơ chế chống mất dữ liệu học viên 3 lớp**:
   - **Lớp 1 (Lưu tạm trên máy học viên)**: Trước khi gửi, toàn bộ nội dung hồ sơ được lưu tạm an toàn trên trình duyệt; nếu rớt mạng 4G/Wi-Fi, thanh **Khôi phục thông tin** tự hiện ra để gửi lại chỉ bằng 1 chạm.
   - **Lớp 2 (Tự động gửi lại có giãn cách)**: Nếu máy chủ đang đông lượt đăng ký, hệ thống tự động thử lại tối đa 3 lần (1.5s → 3s → 5s) kèm mã định danh `clientRequestId` (Idempotency Key) đảm bảo **không ghi trùng, không mất đơn**.
   - **Lớp 3 (Kiểm tra trùng SĐT bằng `TextFinder` C++ gốc + Cache O(1))**: Chỉ giữ `LockService` đúng lúc ghi dòng (`< 200ms`), tăng gấp 10 lần khả năng chịu tải đồng thời.
4. **Nền nước tinh khiết 3D chân thật (HTML5 Canvas 60FPS)**:
   - Hiệu ứng dải ánh sáng khúc xạ mặt nước (caustics), bọt khí đa tầng chiều sâu và gợn sóng đồng tâm tương tác nhẹ theo con trỏ/chạm màn hình.

## 2. Hướng dẫn cập nhật nhanh (2 bước)

1. **Apps Script**: Dán nội dung `Code.gs` (v3.0) → **Triển khai → Quản lý các bản triển khai → Chỉnh sửa → chọn Phiên bản mới → Triển khai**. Sau đó trong menu Google Sheet Master: **GEMS Học Bổng - Quản Trị → Cài đặt tự động sao lưu & làm mới Cache** (để Cache 3 file thi luôn nóng sẵn).
2. **GitHub Pages**: Tải đè `index.html`, `quantri.html`, `README.md` lên kho `HocBongYSiYHocCoTruyen` (**giữ nguyên `config.js`** hiện tại trên GitHub).
