# Hướng dẫn cài đặt Acoustic Console lên iPhone (iOS)

Gói này đã được đóng gói đầy đủ gồm:
- `www/` — Bản ứng dụng hoàn chỉnh (đã tích hợp icon Retina iOS, `manifest.json`, Service Worker chạy ngoại tuyến, căn lề tai thỏ/Dynamic Island cho iPhone 13 Pro Max).
- `package.json` & `capacitor.config.json` — Cấu hình sẵn để biên dịch thành ứng dụng iOS gốc (`.ipa`) trên Xcode nếu bạn dùng máy Mac.

---

## Cách 1: Cài trực tiếp lên iPhone như App gốc (Khuyên dùng — 1 phút, không cần Mac, không hết hạn chứng chỉ)

iOS hỗ trợ cài Web App toàn màn hình (PWA) có icon riêng trên Màn hình chính, ẩn thanh địa chỉ Safari và chạy ngoại tuyến hoàn toàn:

1. Giải nén tệp `Acoustic-Console-iOS.zip`.
2. Đưa thư mục **`www`** lên một máy chủ HTTPS miễn phí bất kỳ:
   - **Nhanh nhất**: Mở [https://app.netlify.com/drop](https://app.netlify.com/drop) và kéo thả trực tiếp thư mục **`www`** vào.
   - Hoặc dùng **Cloudflare Pages** / **GitHub Pages** / **Vercel**.
3. Mở đường link HTTPS vừa tạo bằng trình duyệt **Safari** trên **iPhone 13 Pro Max**.
4. Chạm nút **Chia sẻ (Share)** ở cạnh dưới màn hình → chọn **Thêm vào MH chính (Add to Home Screen)** → bấm **Thêm**.
5. Mở biểu tượng **Acoustic Console** từ Màn hình chính:
   - Tự ẩn thanh địa chỉ Safari (toàn màn hình).
   - Tự lưu bộ nhớ đệm ngoại tuyến sau lần mở đầu tiên.
   - Hỗ trợ xoay ngang sang **Landscape Desk Mode**, chế độ Tối OLED, 3 tông màu OLED (`Hổ phách`, `McIntosh`, `Phosphor`) và điều khiển ngoài màn hình khóa.

---

## Cách 2: Biên dịch thành ứng dụng iOS gốc bằng Xcode (Capacitor — dành cho máy Mac)

Nếu bạn muốn đóng gói thành ứng dụng native cài qua cáp Lightning/USB hoặc TestFlight:

1. Mở Terminal tại thư mục `acoustic-console-ios` (cùng cấp với `package.json`).
2. Chạy lần lượt 3 lệnh:
   ```bash
   npm install
   npx cap add ios
   npx cap open ios
   ```
3. Trong **Xcode**:
   - Chọn **Signing & Capabilities** → chọn Apple ID / Team của bạn.
   - (Tùy chọn phát nhạc khi tắt màn hình) Bật **Background Modes** → tích chọn **Audio, AirPlay, and Picture in Picture**.
   - Chọn thiết bị **iPhone 13 Pro Max** và bấm **Run (⌘R)**.

---

## Lưu ý nhỏ khi nghe trên iPhone 13 Pro Max
- Gạt nút âm lượng bên hông về chế độ mở tiếng (tắt chế độ im lặng) nếu Web Audio không phát ra loa ngoài.
- Khi nghe loa ngoài iPhone, giữ preset mặc định **iPhone 13 Pro Max** (đã cắt siêu trầm LR4 tại `105 Hz` chống rè màng loa).
- Khi kết nối loa Bluetooth **Anker Soundcore Motion+**, chọn một trong 3 preset **Motion+** ở thanh cấu hình nhanh.
