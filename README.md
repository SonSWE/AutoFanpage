# AutoFanpage — Hệ Thống Xây Dựng & Vận Hành Fanpage Bán Hoa (Tiệm Hoa Nhà Cuaa)

Dự án quản lý trọn vòng đời Fanpage **Tiệm Hoa Nhà Cuaa (`@nhacuaa.flora`)** — từ giai đoạn **xây nền (từ số 0 đến sẵn sàng chạy Ads)** cho đến **vận hành đăng bài bán hàng hằng ngày** lâu dài qua **Meta Graph API chính thống**.

---

## Project này có thể làm được những gì?

### 1. Xây nền Fanpage chuẩn trước khi chạy Ads (Giai đoạn 1)
- Theo dõi tiến độ toàn bộ 5 giai đoạn / 21 đầu việc và bảng kiểm Go/No-Go trước khi chạy Ads trong `01_Ke_Hoach_Va_Thong_Tin_Page/Checklist_Xay_Page_Ban_Hoa.xlsx`.
- Lưu trữ tập trung bộ nhận diện thương hiệu, kho ảnh/video hoa thật, album mẫu chia theo phân khúc giá để chốt đơn Inbox trong 1–2 phút, và trọn bộ 15 bài đăng nền.

### 2. Vận hành đăng bài bán hàng hằng ngày (Giai đoạn 2 — dùng lâu dài)
- **Tối ưu nội dung hằng ngày:** Chỉ cần gửi ảnh hoa tươi + giá/mẫu có sẵn trong ngày → AI tự tối ưu caption đúng giọng thương hiệu, rõ giá/thời gian giao, kèm bộ hashtag 3 tầng chống bẫy gõ Telex và lưu gọn vào thư mục `08_Bai_Dang_Hang_Ngay/`.
- **Đăng bài & đặt lịch công khai qua Meta Graph API chính thống:**
  - Hỗ trợ đăng bài chữ, 1 ảnh, **Album nhiều ảnh (2–10 ảnh)** và **hẹn lịch công khai** (từ 10 phút đến tối đa 30 ngày).
  - Bài đặt lịch tự đồng bộ vào **Meta Business Suite → Công cụ lập kế hoạch (Planner)**.
  - Không dùng bot điều khiển trình duyệt để đăng bài hằng ngày → tuân thủ 100% chính sách của Meta, an toàn cho Page.
- **Đọc chỉ số & theo dõi hiệu quả:** Lấy nhanh thông tin Page (followers, fans), danh sách bài đã đăng, link bài viết và chỉ số tương tác qua API; tự động cập nhật tiến độ vào file Excel khi cần.
- **Thiết kế nhanh ấn phẩm marketing:** Kết hợp Canva tạo Infographic, menu bảng giá, thiệp, banner lễ/Tết đồng bộ bảng màu thương hiệu.
- **Tự động nhớ ngữ cảnh ở mọi phiên làm việc mới:** File `GEMINI.md` lưu sẵn toàn bộ thông tin thương hiệu, bảng giá, quy ước giao hàng và quy trình gọi API — mở cuộc trò chuyện mới chỉ cần gửi ảnh và ra lệnh là chạy ngay.

---

## Quy trình đăng bài bán hàng hằng ngày (3 bước)

1. **Chuẩn bị ảnh:** Thả ảnh hoa thật hôm đó vào thư mục ngày (VD: `08_Bai_Dang_Hang_Ngay/2026-12-30_Bai_01/`) kèm giá/loại hoa.
2. **Tối ưu & duyệt:** AI viết/tối ưu caption và lưu file `caption.md` ngay cạnh ảnh để bạn xem trước.
3. **Đăng hoặc hẹn lịch:** Nhắn *"đăng bài này đi"* hoặc *"đặt lịch bài này lúc 20:00 hôm nay"* → hệ thống đẩy thẳng lên Fanpage qua Meta Graph API và trả về link xác nhận.

---

## Cấu trúc thư mục

- `GEMINI.md` — Quy tắc dự án, thông tin thương hiệu cố định và hướng dẫn vận hành Meta Graph API cho AI tự động nạp ở mọi cuộc trò chuyện mới.
- `01_Ke_Hoach_Va_Thong_Tin_Page/` — File `Checklist_Xay_Page_Ban_Hoa.xlsx` (3 sheet: Checklist Xây Page, Lịch 15 Bài Đăng Nền, Kiểm Tra Trước Khi Chạy Ads).
- `02_Nhan_Dien_Thuong_Hieu/`
  - `Avatar_Logo/` — Logo chuẩn 2048×2048px, nền sạch, logo mờ (watermark).
  - `Anh_Bia_Cover/` — Ảnh bìa tối ưu hiển thị Mobile + Desktop.
  - `Thiep_Banner_Khac/` — Mẫu thiệp viết tay, banner chúc mừng khai trương, menu bảng giá, infographic.
- `03_Kho_Anh_Video_Goc/`
  - `Anh_San_Pham_That/` — Ảnh hoa thật tự chụp ánh sáng tự nhiên.
  - `Video_Reels_Goc/` — Video quay thô chọn hoa, bó hoa, cận cảnh, đóng gói & giao shipper.
- `04_Album_Chot_Don_Theo_Gia/` — Ảnh mẫu chia sẵn theo tầm giá để gửi khách qua Inbox trong 1–2 phút (`Duoi_500k/`, `500k_Den_700k/`, `700k_Den_1tr/`, `Tren_1tr/`, `Ke_Lang_Khai_Truong/`).
- `05_Noi_Dung_15_Bai_Nen/` — Trọn bộ bài nền trước khi chạy Ads + bảng theo dõi `DANH_SACH_13_BAI_CHO_DANG.md`.
- `06_Kich_Ban_Inbox_Va_Chot_Don/` — Tin nhắn chào mừng tự động (Instant Reply), 4 câu hỏi FAQs, kịch bản tư vấn & chốt đơn nhanh.
- `07_Quang_Cao_Ads/` — Tài liệu & báo cáo chạy `Warm_Up/`, `Test_Ads_Tin_Nhan/`, `Bao_Cao_Hieu_Qua/`.
- `08_Bai_Dang_Hang_Ngay/` — Thư mục vận hành bán hàng hằng ngày, chia theo ngày (`YYYY-MM-DD_Bai_01/`) chứa ảnh hoa trong ngày + `caption.md` sẵn đăng.

---

## Lưu ý bảo mật

- File cấu hình Meta Graph API (`.config/nhacuaa_meta_api.json`) được đặt trong thư mục `.config/` của dự án để gọn gàng và tiện zip/chuyển máy, và **đã được chặn sẵn trong `.gitignore`** để không bao giờ bị đẩy lên Git/GitHub.
- Tuyệt đối không chia sẻ thư mục `.config/`, mật khẩu Facebook hay thông tin thẻ thanh toán ra ngoài hoặc đẩy lên kho lưu trữ công khai.
