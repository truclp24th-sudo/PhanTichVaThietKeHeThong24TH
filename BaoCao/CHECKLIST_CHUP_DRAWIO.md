# Checklist chụp ảnh sơ đồ từ `SoDo_PawsCare_PTTKHTTT.drawio`

Mở file `SoDo_PawsCare_PTTKHTTT.drawio` bằng **draw.io Desktop** hoặc **https://app.diagrams.net**.
Với từng tab dưới đây: chọn **File → Export as → PNG** (Scale: `200%` hoặc `300%`, tích *Border width = 10px*, bỏ *Grid*, nền trắng), sau đó **thay thế đúng khung xanh đứt nét tương ứng** trong `BaoCao_PTTKHTTT_QuanLyChamSocThuCung.docx` (giữ nguyên dòng chú thích `Hình X.` ở ngay bên dưới khung).

| STT | Hình trong Word | Tên Tab trong `.drawio` | Nội dung cần kiểm tra trước khi xuất PNG | Đã chèn |
| :---: | :---: | :--- | :--- | :---: |
| 1 | Hình 1 | `01_BFD` | Sơ đồ phân cấp chức năng (BFD 2 cấp: 6 nhóm, 20 chức năng) | [ ] |
| 2 | Hình 2 | `02_DFD_NguCanh` | DFD mức ngữ cảnh (tiến trình 0 + 5 tác nhân ngoài) | [ ] |
| 3 | Hình 3 | `03_DFD_Muc0` | DFD mức 0 (6 tiến trình, 9 kho dữ liệu D1–D9, khớp luồng với Hình 2) | [ ] |
| 4 | Hình 4 | `04_DFD_Muc1_LichHen` | DFD mức 1 – tiến trình 2.0 (Quản lý lịch hẹn: 2.1–2.4) | [ ] |
| 5 | Hình 5 | `05_DFD_Muc1_DichVu` | DFD mức 1 – tiến trình 3.0 (Thực hiện dịch vụ & lưu trú: 3.1–3.5) | [ ] |
| 6 | Hình 6 | `06_ERD_Chen` | ERD ký hiệu Chen (18 thực thể + 3 hình thoi M:N, gạch chân PK) | [ ] |
| 7 | Hình 7 | `07_UC_TongQuat` | Use Case tổng quát (5 Actor, 20 Use Case UC01–UC20) | [ ] |
| 8 | Hình 8 | `08_UC_ChiTiet_LichHen_DV` | Use Case chi tiết: Đặt lịch & Thực hiện dịch vụ (`«include»`/`«extend»`) | [ ] |
| 9 | Hình 9 | `09_UC_ChiTiet_Kham_HD` | Use Case chi tiết: Khám tiêm, Hóa đơn & Kho (`«include»`/`«extend»`) | [ ] |
| 10 | Hình 10 | `10_ACT_DatLich_TiepNhan` | Activity Diagram Swimlane: Đặt lịch & Tiếp nhận thú cưng | [ ] |
| 11 | Hình 11 | `11_ACT_ChamSoc_ThanhToan` | Activity Diagram Swimlane: Thực hiện dịch vụ & Thanh toán | [ ] |
| 12 | Hình 12 | `12_SEQ_DatLichHen` | Sequence Diagram: Đặt và xác nhận lịch hẹn (UC05) | [ ] |
| 13 | Hình 13 | `13_SEQ_KhamVaTiemPhong` | Sequence Diagram: Khám sức khỏe và tiêm phòng (UC11, UC12) | [ ] |
| 14 | Hình 14 | `14_SEQ_LapHoaDonThanhToan` | Sequence Diagram: Lập hóa đơn và thanh toán (UC13, UC14) | [ ] |
| 15 | Hình 15 | `15_Class_Diagram` | Class Diagram (21 lớp 3 ngăn khớp 100% CSDL) | [ ] |
| 16 | Hình 16 | `16_Database_Schema` | Database Schema quan hệ (21 bảng Crow's Foot, 4 cụm) | [ ] |

> Ghi chú: Các hình **Hình 17 – Hình 26** (10 giao diện wireframe ở mục **2.5**) đã được **vẽ và nhúng sẵn trực tiếp** vào file Word, bố trí gọn 2 hình/trang — bạn không cần chụp thêm.

## 3 bước hoàn thiện cuối trước khi nộp bài
1. Điền thông tin cá nhân thay cho các ngoặc vuông trên **Trang bìa** và **Lời cảm ơn**: `[TÊN TRƯỜNG]`, `[TÊN KHOA]`, `[TÊN NGÀNH]`, `[Họ và tên giảng viên hướng dẫn]`, `[Họ và tên sinh viên]`, `[MSSV]`, `[Tên lớp / Khóa học]`.
2. Sau khi chèn đủ 16 ảnh sơ đồ vào khung xanh đứt nét (và xóa khung bảng cũ nếu muốn), **canh giữa** ảnh và đảm bảo chiều rộng ≤ `15.8 cm` để không tràn lề.
3. Nhấn **`Ctrl + A`** → nhấn **`F9`** → chọn **`Update entire table`** (cho Mục lục, Danh mục bảng biểu, Danh mục hình ảnh và toàn bộ số trang `SEQ`). Kiểm tra lại **không có trang trắng thừa** rồi mới xuất PDF nộp.
