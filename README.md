<div align="center">
<h1>🌐 tuiBrowser</h1>
<p>
<img src="https://img.shields.io/badge/Platform-Android_5.0--16-3DDC84?style=for-the-badge&logo=android&logoColor=white" alt="Platform" />
<img src="https://img.shields.io/badge/Core-Rust_%2B_WebView-DEA584?style=for-the-badge&logo=rust&logoColor=white" alt="Core" />
<img src="https://img.shields.io/github/v/release/dinoking-iot/tuiBrowser?style=for-the-badge&label=Version&color=blue&display_name=release" alt="Version" />
<img src="https://img.shields.io/badge/Target_SDK-36_(v1+v2+v3)-brightgreen?style=for-the-badge" alt="Target SDK" />
<img src="https://img.shields.io/badge/Arch-Universal_4_ABIs-orange?style=for-the-badge" alt="Arch" />
</p>
</div>

> EN: A lightweight open-source Android browser combining a Rust filtering core with system WebView; (versionCode) fixes site compatibility, overlay false positives, and diagnostic logging.

> VI: Trình duyệt web mã nguồn mở gọn nhẹ cho Android kết hợp lõi lọc Rust và WebView hệ thống; x.x.x (versionCode) sửa lỗi mở trang, giảm chặn nhầm overlay và thêm log chẩn đoán.

---

## 📱 Screenshots / Giao diện thực tế

<p align="center">
<img src="./1.png" width="300" alt="tuiBrowser Screenshot 1" />
<img src="./2.png" width="300" alt="tuiBrowser Screenshot 2" />
<img src="./3.png" width="300" alt="tuiBrowser Screenshot 3" />
<img src="./4.png" width="300" alt="tuiBrowser Screenshot 4" />
<img src="./5.png" width="300" alt="tuiBrowser Screenshot 5" />
<img src="./6.png" width="300" alt="tuiBrowser Screenshot 6" />
</p>

---

## 📊 Technical Specs / Thông số kỹ thuật

• Release / Bản phát hành: x.x.x (versionCode, `tuiBrowser-x.x.x-universal-signed.apk`)

• Signing & SDK / Ký & SDK: v1+v2+v3 signed, `targetSdkVersion 36`

• Architecture / Kiến trúc: Universal 4 ABIs (`arm64-v8a`, `armeabi-v7a`, `x86`, `x86_64`)

• Source Bundle / Mã nguồn: `tuiBrowser-x.x.x-source.zip` (147 entries, no APK/.so/keystore)

---

## ✨ Key Highlights / Điểm nổi bật

• Standard User-Agent / UA chuẩn WebView: Auto and Mobile modes keep the default Android System WebView UA without appending `tuiBrowser`; Desktop mode stays unchanged. (Chế độ Tự động và Điện thoại giữ UA mặc định của WebView, giảm nguy cơ bị chặn nhầm bởi chống bot.)

• Targeted Resource Filtering / Thu hẹp bộ lọc tài nguyên: Checks known tracker/ad hosts and clear ad signals before Rust filtering, dropping overly broad `analytics`/`pixel`/`beacon`/`tracker` drops. (Chỉ lọc nhóm host/tín hiệu quảng cáo rõ trước lõi Rust, tránh hủy nhầm tài nguyên trang thường.)

• Smarter Overlay Guard / Chống lớp phủ chính xác hơn: Stops hiding links/buttons just for `.apk` or `mod`/`premium`/`unlocked` keywords, targeting high-z/fixed/overlay ad or scam layers. (Giảm ẩn nhầm nút tải hoặc nội dung; chỉ nhắm vào lớp phủ quảng cáo/lừa đảo rõ ràng.)

• Diagnostic Logging / Log chẩn đoán chi tiết: Adds `[web] http-error`, `[filter] blocked`, `[safety] page/navigation`, and `[safety] safe-browsing hit` logs without blanking pages on Safe Browsing warnings. (Ghi log lỗi HTTP, bộ lọc và cảnh báo an toàn; không thay thế trang trắng khi gặp cảnh báo.)

• Background Media Continuity / Giữ phát nền: Retains YouTube SPA tracking, playback state recovery, and foreground service with audio focus, MediaSession, wake lock, and Wi-Fi lock. (Giữ theo dõi SPA YouTube, khôi phục trạng thái phát và dịch vụ nền có khóa âm thanh/mạng.)

---

## 🚀 Installation Guide / Hướng dẫn cài đặt

1. Download Package / Tải gói cài đặt: Grab `tuiBrowser-x.x.x-universal-signed.apk` from the Releases section on the right sidebar. (Tải `tuiBrowser-x.x.x-universal-signed.apk` ở mục Releases phía cột bên phải.)

2. Verify & Test / Kiểm tra mở trang: Open target sites (e.g. `https://google.com`), browse articles, and check 24-hour logs for `[web] pageStarted`, `[web] pageFinished`, HTTP errors, or safety warnings. (Mở trang thử nghiệm, bấm bài viết và đối chiếu log 24 giờ.)

3. Downloads & Background / Tải tệp & chạy nền: If `.apk` downloads do not start on cellular data, disable Wi-Fi-only download in site settings; attach `[web] spa https://m.youtube.com/watch?...` logs if background audio needs debugging. (Tắt tải chỉ qua Wi-Fi khi dùng 4G/5G; gửi log SPA `/watch` nếu cần kiểm tra nhạc nền.)

---

<div align="center">
<a href="https://github.com/dinoking-iot/tuiBrowser/releases/latest">
<img src="https://img.shields.io/badge/DOWNLOAD_LATEST_APK-GitHub_Releases-2ea44f?style=for-the-badge&logo=github&logoColor=white" alt="Download Latest APK" />
</a>
</div>

---

🤝 Community & Feedback / Cộng đồng & Phản hồi

• Developer / Tác giả: dinoking

• Issue Reports / Báo cáo sự cố: Share 24-hour logs (including `[web]`, `[filter]`, `[safety]`, and YouTube SPA lines) with the community at facebook.com/biglinuxviet. (Chia sẻ log 24 giờ kèm các dòng chẩn đoán cho nhóm hỗ trợ trên Facebook.)

---

If you find this project helpful, please click Star at the top to support future updates! / Nếu thấy dự án hữu ích, hãy nhấn Star ở góc trên để ủng hộ các bản cập nhật tiếp theo!
