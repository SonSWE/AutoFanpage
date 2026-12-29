# Hướng Dẫn Dự Án — Tiệm Hoa Nhà Cuaa (Fanpage Bán Hoa)

> File này được Antigravity tự động nạp trong mọi cuộc trò chuyện thuộc workspace `d:\AutoFanpage`.

---

## 1. Thông tin thương hiệu chuẩn (cố định)

- **Tên Fanpage:** Tiệm Hoa Nhà Cuaa *(tên phụ chống bẫy gõ Telex: Nhà Cuâ)*
- **URL / Username:** `https://www.facebook.com/nhacuaa.flora` (`@nhacuaa.flora` — đồng bộ Facebook, Instagram, Threads, TikTok)
- **Page ID:** `1603599409493476`
- **Danh mục chính:** Người bán hoa (`Florist`) · Mua sắm & bán lẻ
- **Slogan:** *"Lời thương chưa nói, hoa gói thay lòng."* *(bản rút gọn 4 chữ: "Hoa gói thay lòng")*
- **Địa chỉ thật:** Ngách 49/32 Đỗ Đức Dục, Mễ Trì, Nam Từ Liêm, Hà Nội
- **Hotline / Zalo:** `0329.512.204`
- **Email:** `cuaaflora@gmail.com`
- **Giờ mở cửa / nhận đơn:** Luôn mở cửa

### Bảng giá 4 phân khúc chuẩn
1. **Bó Hoa Nhỏ Dịu Nhẹ** *(tự thưởng, tặng bạn/đồng nghiệp)*: `199k – 299k`
2. **Bó Hoa Tiêu Chuẩn** *(sinh nhật, kỷ niệm, tặng mẹ & người thương)*: `350k – 550k`
3. **Bó Hoa Thiết Kế Riêng** *(phối màu theo câu chuyện)*: `600k – 900k`
4. **Giỏ / Bình Hoa Sang Trọng** *(chúc mừng, khai trương, tặng đối tác)*: `Từ 750k`

### Quy ước vận hành & nội dung
- **Giao hàng:** Có cả 2 hình thức tùy loại hoa & bài đăng:
  - Hoa tươi có sẵn trong ngày → **giao trong ngày sau 1–2h** kể từ khi chốt đơn.
  - Mẫu thiết kế riêng / đặt theo yêu cầu → **đặt trước (Pre-order) 1–2 ngày**.
- **Đặt cọc & phí ship:** Chưa niêm yết cố định trên bài công khai (tuyệt đối không để dấu `[Điền sau]`); luôn mời khách nhắn địa chỉ để báo rõ phí ship trước khi chốt.
- **Giọng văn:** Dịu nhẹ, chân thật, gần gũi, tôn trọng cảm xúc người tặng; không dùng văn phong giật tít hay hối thúc thô bạo.
- **Bộ Hashtag 3 tầng (chống bẫy gõ Telex — gắn cuối mọi bài đăng):**
  ```
  #tiemhoanhacuaa #nhacuaa #cuaaflora #tiemhoanhacuâ #nhacuâ #hoatuoimetri #hoatuoihanoi #goitronchantinh #loithuongchuanoi
  ```

---

## 2. Cấu trúc thư mục & theo dõi tiến độ

- `01_Ke_Hoach_Va_Thong_Tin_Page/Checklist_Xay_Page_Ban_Hoa.xlsx` — File Excel theo dõi tiến độ tổng thể (3 sheet: `Checklist Xây Page`, `Lịch 15 Bài Đăng Nền`, `Kiểm Tra Trước Khi Chạy Ads`).
  - Các trạng thái hợp lệ ở cột `Trạng thái`: `Hoàn thành`, `Đang làm`, `Chưa làm`.
  - Sau mỗi lần đăng bài thành công từ lịch 15 bài nền, **cập nhật trạng thái thành `Hoàn thành` và điền link bài viết** vào sheet `Lịch 15 Bài Đăng Nền`.
- `05_Noi_Dung_15_Bai_Nen/` — Lưu trọn bộ 13 bài nền còn lại (Bài 3 → Bài 15) + bảng tổng hợp `DANH_SACH_13_BAI_CHO_DANG.md`.
- `08_Bai_Dang_Hang_Ngay/` *(tạo theo ngày khi vào giai đoạn bán hàng hằng ngày, VD: `2026-12-30_Bai_01/`)* — Chứa ảnh hoa thật ngày hôm đó + file `caption.md` đã tối ưu để người dùng duyệt trước khi đăng.

---

## 3. Đăng bài & đặt lịch chính thống qua Meta Graph API

### Thông tin kết nối (lưu trong project, bị chặn bởi `.gitignore`)
- File cấu hình chứa `page_id`, `page_access_token` (loại Never-expiring) và `api_version` được lưu trong thư mục cấu hình của project:
  `.config/nhacuaa_meta_api.json` *(dùng đường dẫn tương đối để khi zip/chuyển sang máy khác vẫn chạy ngay)*.
- **Bảo mật bắt buộc:**
  - Tuyệt đối **không** in hoặc lộ `page_access_token` ra màn hình chat, không copy token sang các file nội dung/code khác, và **không** commit/push `.config/nhacuaa_meta_api.json` lên Git (đã chặn sẵn trong `.gitignore`).
  - Tuyệt đối **không** dùng bot điều khiển Chrome để đăng bài hằng ngày (tránh vi phạm chính sách tự động hóa của Meta); luôn ưu tiên gọi **Meta Graph API** chính thức.
  - **Luôn chờ người dùng duyệt** nội dung + ảnh và ra lệnh rõ ràng (VD: *"đăng bài này đi"*, *"đặt lịch bài này lúc 20:00 hôm nay"*) trước khi gọi API đăng bài.
  - Khi chạy lệnh Python để gọi Graph API hoặc cập nhật Excel, chạy trực tiếp qua stdin (`@' ... '@ | python -`) để **không để lại bất kỳ file mã nguồn tạm nào** trong thư mục làm việc.

### Cách gọi Meta Graph API khi người dùng yêu cầu đăng / đặt lịch
Đọc `page_id`, `page_access_token`, `api_version` (mặc định `v21.0`) từ `.config/nhacuaa_meta_api.json` tại thư mục workspace:

1. **Bài chỉ có chữ (Text only):**
   - `POST https://graph.facebook.com/{api_version}/{page_id}/feed`
   - Params: `message`, `access_token`
2. **Bài có 1 ảnh:**
   - `POST https://graph.facebook.com/{api_version}/{page_id}/photos` (multipart upload file `source`)
   - Params: `caption`, `access_token`
3. **Bài có Album nhiều ảnh (2–10 ảnh):**
   - Bước A: Upload từng ảnh lên `/{page_id}/photos` với `published=false` để lấy danh sách `photo_id`.
   - Bước B: Gọi `POST /{page_id}/feed` với `message` và `attached_media[0]={"media_fbid":"<id1>"}`, `attached_media[1]={"media_fbid":"<id2>"}`, ...
4. **Đặt lịch công khai (Schedule Post — cách thời điểm hiện tại từ 10 phút đến tối đa 30 ngày):**
   - Thêm 2 tham số vào bước đăng bài cuối cùng:
     - `published=false`
     - `scheduled_publish_time=<Unix timestamp tính theo giờ Việt Nam UTC+7>`
   - Lưu ý: Bài hẹn lịch qua API sẽ tự hiển thị trong **Meta Business Suite → Công cụ lập kế hoạch (Planner)** để người dùng xem lại/chỉnh giờ bất cứ lúc nào.
5. **Đọc chỉ số / kiểm tra bài đã đăng:**
   - `GET /{page_id}/posts?fields=id,message,created_time,permalink_url`
   - `GET /{page_id}?fields=id,name,username,category,followers_count,fan_count`

### Quy trình chuẩn khi người dùng gửi ảnh & bảo đăng bài hằng ngày
1. Tối ưu caption (ngắn gọn, rõ giá/loại hoa hôm nay, đúng giọng Nhà Cuaa, kèm hashtag 3 tầng) và lưu vào folder bài đăng cùng ảnh.
2. Cho người dùng xem trước caption + danh sách ảnh (trừ khi người dùng đã chốt sẵn và bảo đăng luôn).
3. Gọi Meta Graph API đăng ngay hoặc đặt lịch theo giờ người dùng yêu cầu.
4. Trả về link bài viết (hoặc xác nhận lịch đã hẹn) và cập nhật [Checklist_Xay_Page_Ban_Hoa.xlsx](file:///d:/AutoFanpage/01_Ke_Hoach_Va_Thong_Tin_Page/Checklist_Xay_Page_Ban_Hoa.xlsx) nếu thuộc bộ 15 bài nền.
