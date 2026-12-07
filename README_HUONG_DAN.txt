============================================================
  GAMELINK PRO v2.0 — BỘ APP CHƠI GAME RIÊNG (KHÔNG CẦN ADB)
============================================================

CẤU TRÚC THƯ MỤC:
- .github/workflows/build_apk.yml : Tự động biên dịch ra file .apk trên GitHub (miễn phí, ~3 phút).
- android_app/                    : Mã nguồn ứng dụng Android (Kotlin + MediaCodec H.264 + Accessibility).
- pc_client/                      : Ứng dụng PC chạy thuần Python Portable (WebCodecs GPU + Keymap + Tunnel).

PHẦN 1: XUẤT FILE .APK BẰNG GITHUB (KHÔNG CẦN ANDROID STUDIO / ADMIN)
------------------------------------------------------------
1. Tạo 1 kho chứa mới (Repository, để Private hay Public đều được) trên github.com.
2. Upload toàn bộ file và thư mục bên trong file ZIP này lên kho chứa đó
   (đảm bảo giữ nguyên ".github/workflows/build_apk.yml" và thư mục "android_app/").
3. Vào tab "Actions" trên GitHub -> chọn "Build GameLink Pro APK".
   (Nếu chưa tự chạy, bấm nút "Run workflow").
4. Chờ ~2-3 phút hiện dấu tích xanh -> cuộn xuống mục "Artifacts"
   -> bấm tải "GameLinkPro-Android-APK" -> giải nén lấy file app-debug.apk
   chép vào điện thoại cài đặt.

PHẦN 2: CHẠY APP TRÊN PC
------------------------------------------------------------
1. Mở thư mục pc_client/ -> nhấp đúp "Chay_GameLink_PC.bat".
2. Giao diện GameLink Pro v2 tự mở:
   - Hiện sẵn Mã PIN 6 số và Địa chỉ LAN (VD: 192.168.1.10:8766).
   - Nếu đang ở mạng công ty chặn LAN: bấm nút "Bật Tunnel" để tạo link
     https://xxxx.trycloudflare.com (không cần Admin, tự tải cloudflared).

PHẦN 3: KẾT NỐI TỪ ĐIỆN THOẠI XIAOMI / ANDROID
------------------------------------------------------------
1. Mở app GameLink Pro vừa cài trên điện thoại.
2. Bấm "1. Bật quyền Chạm" -> Ứng dụng đã tải xuống -> GameLink Pro -> Bật.
   (Tùy chọn: bấm "2. Quyền Xoay" nếu muốn PC ép xoay cảm biến ĐT).
3. Nhập Địa chỉ PC (hoặc link Tunnel) + Mã PIN 6 số -> bấm "BẮT ĐẦU KẾT NỐI CHƠI GAME"
   -> bấm "Bắt đầu ngay" ở bảng xác nhận ghi màn hình.
4. Trải nghiệm:
   - Chuột trái: Chạm / kéo vuốt trực tiếp.
   - Chuột phải: Back | Chuột giữa: Home.
   - Cột trái PC: Nút xoay Ngang/Dọc 0°/90°/180°/270° tức thì và bộ Gán phím (Keymap)!
