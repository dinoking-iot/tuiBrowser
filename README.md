# 🌐 tuiBrowser — Lightweight, Ultra-Stable Ad-Blocking Android Browser (Rust Core + Native WebView) / — Trình Duyệt Android Siêu Nhẹ, Chặn Quảng Cáo & Ổn Định Tuyệt Đối (Lõi Rust + WebView Thuần)

>English:
Tired of bloated browsers eating up your RAM, crashing on older devices, or drowning your screen in invasive ads? Meet tuiBrowser — an open-source Android browser engineered for maximum compatibility, rock-solid stability, and instant usability without root or ADB. Powered by a high-speed Rust ad-blocking & security core paired with a pure Android WebView + Java UI, it strips away heavy external frameworks so your device stays fast, cool, and clutter-free.

>Tiếng Việt:
Bạn đã quá ngán ngẩm với những trình duyệt nặng nề ngốn sạch RAM, hay văng ứng dụng trên các dòng máy cũ hoặc ngập tràn quảng cáo phiền phức? Hãy trải nghiệm tuiBrowser — trình duyệt Android mã nguồn mở được tối ưu hóa cho độ tương thích cao nhất, vận hành mượt mà và dùng được ngay mà không cần root hay ADB. Kết hợp lõi chặn quảng cáo và bảo mật viết bằng Rust siêu tốc cùng giao diện Android WebView + Java thuần túy, ứng dụng loại bỏ hoàn toàn các thư viện cồng kềnh để thiết bị của bạn luôn nhanh, mát và gọn nhẹ. 

---

✨ Why Choose tuiBrowser? / ✨ Tại Sao Nên Chọn tuiBrowser?

---

• 🚀 Zero-Bloat Architecture / Kiến Trúc Tinh Gọn, Chống Văng App:

	• EN: Built with pure Java Framework + Android WebView instead of heavy Qt/QML wrappers, preventing startup crashes and running smoothly on devices from Android 5.0 (SDK 21) up to Android 16 (SDK 36).
  
	• VI: Sử dụng giao diện Java thuần kết hợp WebView hệ thống thay cho lớp vỏ Qt/QML nặng nề, loại bỏ tình trạng văng app khi khởi động và chạy tốt từ Android 5.0 (SDK 21) đến Android 16 (SDK 36). 
  
• 🛡️ Rust-Powered Ad & Tracker Blocker / Lõi Rust Chặn Quảng Cáo & Theo Dõi:

	• EN: Integrates a Brave/uBO-style Rust adblock engine with bundled filter lists (youtube.txt, tracking.txt, extra_ads.txt) to block network ads, trackers, and annoying pop-ups (window.open / pop-unders) right out of the box.
  
	• VI: Tích hợp engine adblock chuẩn uBO/AdGuard viết bằng Rust cùng bộ lọc tích hợp sẵn (youtube.txt, tracking.txt, extra_ads.txt), chặn đứng quảng cáo mạng, trình theo dõi và cửa sổ bật lên (popup/pop-under) ngay khi cài đặt. 
  
• ▶️ Smart YouTube Ad Killer & Background Audio / Chặn Quảng Cáo YouTube & Phát Nhạc Nền:

	• EN: Automatically hides known ad overlays, clicks the "Skip" button the moment it appears without breaking the video player, and includes quick shortcuts to lightweight Piped/Invidious frontends. Plus, keep web audio playing in the background when you minimize the app.
  
	• VI: Tự động ẩn khung quảng cáo và nhấn nút "Bỏ qua" (Skip) ngay khi xuất hiện mà không làm đứng hay đen màn hình video, kèm lối tắt mở nhanh giao diện nhẹ Piped/Invidious. Hỗ trợ Phát nền giúp giữ âm thanh trang web tiếp tục chạy khi thu nhỏ ứng dụng. 
  
• 🧠 Offline AI Performance Assistant & Anti-Freeze / Trợ Lý Hiệu Năng Offline & Chống Treo Máy:

	• EN: Features a local heuristic monitor (PerfMonitor) that tracks real-time FPS, RAM (PSS), and blocked requests to give one-tap optimization tips. Automatically caps tabs at 12 by closing the oldest non-incognito tab so your phone never overheats or freezes.
  
	• VI: Tích hợp bộ giám sát cục bộ (PerfMonitor) đo FPS thực tế, dung lượng RAM và số yêu cầu đã chặn để đưa ra gợi ý tối ưu một chạm. Tự động giới hạn trần 12 tab (đóng tab thường cũ nhất khi vượt ngưỡng) giúp điện thoại không bao giờ bị treo hay nóng máy. 
  
• 🔒 Privacy-First & Safe Browsing / Bảo Mật Toàn Diện & Lướt Web An Toàn:

	• EN: Local Rust phishing/malware URL scanner, PIN app lock (SHA-256), Do Not Track (DNT), Incognito tabs that wipe DOM/cookies on close, and zero unnecessary storage permissions.
  
	• VI: Quét liên kết độc hại/lừa đảo cục bộ qua lõi Rust, khóa ứng dụng bằng mã PIN (SHA-256), bật tín hiệu chống theo dõi (DNT), tab Bí mật tự xóa sạch dữ liệu khi đóng và không đòi hỏi quyền truy cập bộ nhớ thừa thãi. 
  
• 🧩 Userscript Support & Power Tools / Hỗ Trợ Userscript & Bộ Công Cụ Đa Năng:

	• EN: Install .user.js scripts directly from links or paste code to customize websites. Includes a 2-page Quick Action Panel with Force Dark Mode, Desktop UA toggle, Sharp Video mode, QR Code generator, Full-page translation, HTML Source Viewer, and Lite Rendering for older GPUs.
  
	• VI: Cài đặt nhanh .user.js trực tiếp từ liên kết hoặc dán mã nguồn. Trang bị Bảng thao tác nhanh 2 trang với chế độ Ép nền tối, giả lập Máy tính bàn, Video sắc nét, tạo mã QR, Dịch toàn trang, Xem mã nguồn HTML và chế độ Render nhẹ dành riêng cho các dòng máy có GPU đời cũ. 

---

🔥 What's New & Improved / 🔥 Điểm Nổi Bật Trong Bản Cập Nhật Mới

---

• EN:

	• Smoother YouTube Playback: Removed heavy MutationObserver loops and forced playbackRate hacks that caused black screens on low-end devices—now cleanly hides ad cards and auto-clicks Skip.
  
	• Smarter Tab & Address Bar Recovery: Auto-reattaches active WebViews, resumes timers, selects the full URL on a single tap, and automatically recovers crashed renderers without fatal error screens.
  
	• Clean Cosmetic Filtering: Generic element-hiding CSS is strictly scoped to YouTube so regular websites never lose legitimate layout blocks.
  
	• Bilingual UI: Switch seamlessly between English and Tiếng Việt in Settings with instant live updates. 
  
• VI:

	• Phát YouTube Mượt Mà Hơn: Loại bỏ các vòng lặp MutationObserver nặng nề và thao tác ép tốc độ phát gây lỗi đen màn hình trên máy yếu — giờ đây chỉ ẩn khung quảng cáo chuẩn xác và tự bấm Skip.
  
	• Khôi Phục Tab & Thanh Địa Chỉ Thông Minh: Tự động gắn lại WebView đang hoạt động, chạm một lần vào thanh địa chỉ để bôi đen toàn bộ URL, và tự phục hồi tab nếu renderer bị hệ thống dừng mà không văng màn hình lỗi.
  
	• Lọc Giao Diện Chuẩn Xác: Chỉ áp dụng CSS ẩn phần tử chung trên YouTube, tránh ẩn nhầm nội dung trên các trang web thông thường.
  
	• Giao Diện Song Ngữ: Chuyển đổi tức thì giữa English và Tiếng Việt ngay trong phần Cài đặt. 

---

📦 Technical Specs & Installation / 📦 Thông Số Kỹ Thuật & Cài Đặt

---

• Architecture / Kiến trúc CPU: Universal APK supporting all 4 ABIs (arm64-v8a, armeabi-v7a, x86_64, x86)

• Compatibility / Tương thích: Android 5.0+ (minSdk 21, targetSdk 36), signed with v1 + v2 + v3 schemes

• Requirements / Yêu cầu: No root, no ADB; only requires standard Android System WebView or Chrome installed on the device 

Quick Start / Hướng Dẫn Nhanh:

1. EN: Download tuiBrowser-x.x.x-universal-signed.apk from the Releases section (uninstall any older test versions first).

VI: Tải tệp tuiBrowser-x.x.x-universal-signed.apk tại mục Releases (gỡ bỏ bản cũ nếu đã cài trước đó).

---

download
https://github.com/dinoking-iot/tuiBrowser/releases/tag/tuiBrowser0.6.6

2. EN: Allow installation from unknown sources when prompted and install the APK.

VI: Cho phép cài đặt ứng dụng từ nguồn không xác định khi được hỏi và tiến hành cài đặt.

3. EN: Open tuiBrowser and enjoy fast, ad-free browsing! (Tip: If a legacy ROM shows a black screen on heavy pages, enable Settings → Website → Lite Render / Memory Saver).

VI: Mở tuiBrowser và tận hưởng trải nghiệm lướt web mượt mà, sạch quảng cáo! (Mẹo: Nếu máy đời quá cũ bị nền đen ở trang nặng, hãy bật Cài đặt → Trang web → Render nhẹ / tiết kiệm bộ nhớ). 

---

![Mô tả ảnh](Screenshot_20261224_181659_tuiBrowser.png)


![Mô tả ảnh](Screenshot_20261224_181712_tuiBrowser.png)


🎨 Credits & Community / 🎨 Tác Giả & Cộng Đồng

• Design & Development / Thiết kế & Phát triển: dinoking

• Community / Cộng đồng hỗ trợ: facebook.com/biglinuxviet

• Bug Reports / Báo lỗi không cần Root: Go to Settings → Device Issues → Copy Report to grab full device/ABI logs and share them with us. / Vào Cài đặt → Sự cố trên thiết bị → Sao chép báo cáo để lấy đầy đủ thông tin thiết bị và gửi phản hồi cho nhóm. 

⭐ If you find tuiBrowser useful, give this repository a Star to support future updates! / Nếu thấy tuiBrowser hữu ích, hãy tặng dự án một ngôi sao (Star) để ủng hộ các bản cập nhật tiếp theo nhé!
