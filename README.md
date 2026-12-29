# 🧋 Milk Tea Query — Phòng Thi Thực Hành CSDL

Ứng dụng web luyện tập và thi thử thực hành Cơ sở dữ liệu (T-SQL) chạy trực tiếp trên trình duyệt, không cần cài đặt SQL Server.

## 🌐 Truy cập trực tuyến

**https://kazato-ce.github.io/milk-tea-query/**

## ✨ Tính năng nổi bật

- **6 bộ đề thực hành tích hợp sẵn** (chuyển nhanh 1 chạm):
  1. `UIT_DE03_DUOCPHAM` — Quản lý bán dược phẩm
  2. `UIT_DE04_CAYCANH` — Quản lý bán cây cảnh
  3. `UIT_CB02_BENCANG` — Quản lý bến cảng
  4. `UIT_KS01_KHACHSAN` — Quản lý đặt phòng khách sạn
  5. `UIT_TV02_THUVIEN` — Quản lý mượn trả sách thư viện
  6. `UIT_VX03_DIEUPHOIXE` — Quản lý điều phối xe & tài xế
- **Cải tiến bảng dữ liệu (Lược đồ) để làm bài dễ hơn**:
  - **Hiển thị đầy đủ dữ liệu thực tế** của từng bảng (hoặc thu gọn 3 dòng / bảng).
  - **Bấm để chèn nhanh** tên bảng và tên cột trực tiếp vào trình soạn thảo SQL.
  - **Nút `Xem (N)`** trên từng bảng để xem nhanh toàn bộ nội dung bảng ở khung kết quả mà không làm mất code nháp.
- **Trình thực thi & chấm điểm T-SQL tự động** (DDL, DML, CHECK, TRIGGER, DQL).
- **Theo dõi tiến độ làm bài** theo từng đề (lưu tự động trong `localStorage`).
- **Tự động phát hiện CTE (`WITH ... AS`)** theo quy định môn học.
- **Gợi ý từ khóa SQL (Autocomplete)** — bấm `Tab` để chèn, `Ctrl + Space` để mở nhanh.
- **Giao diện Sáng / Tối**, hẹn giờ 60 phút, chế độ Tự luyện & Thi thử (Ghost Tracer).
- **Hỗ trợ nạp thêm đề JSON** chuẩn `CoffeeQueryExam v1`.

## ⌨️ Phím tắt

| Phím tắt | Chức năng |
| --- | --- |
| `Ctrl + Enter` | Thực thi toàn bộ code hoặc đoạn code đang bôi đen |
| `Ctrl + S` | Lưu nháp câu hiện tại vào trình duyệt |
| `Ctrl + Space` | Mở gợi ý từ khóa / bảng / cột SQL |
| `Tab` | Chèn gợi ý đang chọn |
