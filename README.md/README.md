<div align="center">

# 🎤 Gathin KTV

**Ứng dụng karaoke cho Android TV và TV Box — khách quét QR là hát, không cần cài app, không cần tài khoản.**

[![Latest release](https://img.shields.io/github/v/release/QuanChi2003/Gathin-KTV?label=latest%20release)](https://github.com/QuanChi2003/Gathin-KTV/releases)
[![Downloads](https://img.shields.io/github/downloads/QuanChi2003/Gathin-KTV/total?label=downloads)](https://github.com/QuanChi2003/Gathin-KTV/releases)
[![Platform](https://img.shields.io/badge/platform-Android%206%2B-green)](https://github.com/QuanChi2003/Gathin-KTV/releases)
[![Stars](https://img.shields.io/github/stars/QuanChi2003/Gathin-KTV?style=social)](https://github.com/QuanChi2003/Gathin-KTV/stargazers)

⭐ **Nếu thấy hữu ích, hãy bấm Star ở góc trên để ủng hộ dự án!**

</div>

![Màn hình chính Gathin TV](demo-tv-home.png)

## Gathin KTV là gì?

Gathin KTV biến chiếc TV hoặc TV Box thành một dàn karaoke hoàn chỉnh cho quán. TV chạy app và hiển thị mã QR trên màn hình chính; khách trong quán chỉ cần mở camera điện thoại quét mã là vào ngay trang chọn bài (panel) qua đường link công khai — chọn bài, xếp hàng chờ, xem playlist, **không phải cài thêm bất cứ thứ gì, không cần tài khoản, không cần Tailscale**.

Mọi thao tác điều khiển đều diễn ra trên điện thoại của khách, TV chỉ việc phát. Quán không cần đầu karaoke riêng, không cần đĩa, không cần nhân viên bấm bài hộ.

## Vì sao chọn Gathin KTV?

| | Gathin KTV | Cách truyền thống |
|---|---|---|
| Khách chọn bài | Quét QR bằng điện thoại của khách | Bấm remote, bấm đầu máy |
| Cài đặt trên điện thoại khách | Không cần | Cần app riêng / cần tài khoản |
| Tìm bài karaoke | Gõ tên bài là ra bản karaoke | Gõ mã số bài trong quyển catalog |
| Thịnh hành | Xem ngay video thịnh hành ở Việt Nam | Không có |
| Chi phí | TV Box + app miễn phí | Đầu karaoke + ổ cứng nhạc |

## Tính năng chính

### 📱 Panel chọn bài qua QR — không cần cài đặt
- Quét mã QR trên TV là vào panel ngay trong trình duyệt điện thoại.
- Giao diện 5 tab rõ ràng: **YouTube, Karaoke, Hàng chờ, Playlist, Cài đặt**.
- Nhiều khách cùng mở panel, cùng xếp bài chờ.

### 🔍 Tìm bài YouTube và Karaoke
- **Tab YouTube:** tìm video YouTube bất kỳ, phát ngay hoặc thêm vào hàng chờ. Mở tab khi chưa tìm gì sẽ thấy ngay **video thịnh hành ở Việt Nam**.
- **Tab Karaoke:** chỉ cần gõ tên bài, app tự tìm bản karaoke — không cần gõ thêm chữ "karaoke". Khi chưa tìm gì, tab hiện 8 gợi ý karaoke phổ biến để bấm là hát.
- Xem trước kết quả, phát tất cả, cuộn tải thêm kết quả.

### 📋 Hàng chờ và Playlist
- Xếp nhiều bài vào hàng chờ; hết bài đang phát, bài tiếp theo tự phát.
- Xem, đổi thứ tự, xóa bài trong hàng chờ.
- Lưu playlist dùng lại cho buổi sau, mở lại chỉ bằng một lần bấm.

### 🖥️ Màn hình chính Gathin TV
- Đồng hồ lớn đặt giữa màn hình, chữ trắng mờ vừa đủ để nhìn xuyên nền.
- Ngày tháng và thời tiết 3 hàng gọn bên cạnh đồng hồ (thứ, ngày tháng, nhiệt độ và thời tiết).
- Trạng thái mạng hiển thị tên Wi-Fi thật, hoặc **LAN** khi dùng mạng dây.
- Mã QR chọn bài lớn, rõ, đặt trong thẻ riêng; 4 ô app phía dưới (Karaoke, YouTube, 4K, Tailscale).
- Cập nhật app xong TV ở yên màn hình chính, không nhảy vào màn hình phát trống nữa.

## Tải về

Tải ở mục [Releases](../../releases) (bản mới nhất: **v1.0.223**). Một release gồm 2 bản — chọn đúng bản cho máy của bạn:

| File | Phiên bản | Dành cho |
|---|---|---|
| `Gathin-KTV-6plus-223.apk` | 1.0.0-rust.19 (versionCode 223) | Android 6 trở lên — TV cũ, TV Box đời cũ |
| `Gathin-KTV-9plus-223.apk` | 1.0.223-android9 (versionCode 223) | Android 9 trở lên — TV Box, điện thoại, máy tính bảng |

Cả 2 bản dùng chung một chữ ký nên cài đè lên nhau được. Chọn đúng bản theo Android của máy để app chạy ổn định nhất.

### Kiểm tra toàn vẹn file

| File | SHA-256 |
|---|---|
| `Gathin-KTV-6plus-223.apk` | `676516484e531205a2ed3d839428279a5968542d063fe1a278aca1139c815170` |
| `Gathin-KTV-9plus-223.apk` | `9e38231111a0ab29e89095ffe23365000d60c0615c0a05c304357a199b5f3264` |

## Yêu cầu hệ thống

- TV hoặc TV Box chạy **Android 6.0 trở lên** (bản 6+) hoặc **Android 9 trở lên** (bản 9+).
- Kết nối mạng: Wi-Fi hoặc LAN.
- Điện thoại của khách mở được link công khai của quán (trình duyệt bất kỳ, không cần cài app).

## Cài đặt nhanh

1. **Tải APK** đúng với máy của bạn ở mục [Releases](../../releases) (xem bảng trên).
2. **Cho phép cài từ nguồn không xác định** trên TV/Box: Cài đặt → Bảo mật → Nguồn không xác định, rồi mở file APK để cài.
3. **Mở app**, đợi màn hình chính hiện mã QR.
4. **Quét mã QR** bằng camera điện thoại để mở panel chọn bài — xong, không cần làm thêm gì nữa.

## Hướng dẫn sử dụng

### Cho khách — chọn bài bằng điện thoại
1. Mở camera điện thoại, quét mã QR trên màn hình TV.
2. Ở tab **YouTube**, gõ tên bài hoặc tên ca sĩ để tìm; ở tab **Karaoke**, chỉ cần gõ tên bài.
3. Bấm **Phát** để phát ngay, hoặc **+Chờ** để xếp vào hàng chờ.
4. Xem bài đang chờ ở tab **Hàng chờ**; mở lại danh sách đã lưu ở tab **Playlist**.

### Cho chủ quán — vận hành hằng ngày
- Màn hình chính luôn hiển thị QR, giờ, ngày, thời tiết và trạng thái mạng — nhìn một cái là biết quán đang mở panel hay không.
- Tab **Cài đặt** trong panel chứa các tùy chọn của app và launcher Gathin TV (ví dụ bật/tắt hình nền video).
- Mỗi TV/Box dùng một link panel riêng; không dùng chung link của máy khác.

## Có gì mới (bản 223)

- Icon app mới (mic vàng) và banner Android TV mới (chữ nhật, mic vàng + chữ KARAOKE): icon vuông dùng cho launcher điện thoại/máy tính bảng, banner chữ nhật hiện trên màn hình chính Android TV.
- Panel thêm tab **Karaoke** (tổng 5 tab: YouTube, Karaoke, Hàng chờ, Playlist, Cài đặt) — gõ tên bài là tự tìm bản karaoke, không cần gõ thêm chữ karaoke.
- Tab **YouTube** (tên cũ là Tìm bài) hiện video thịnh hành ở Việt Nam khi chưa tìm gì.
- Sửa lỗi màn hình đen sau khi cập nhật app: cập nhật xong TV ở yên màn hình chính, không nhảy vào màn hình phát trống nữa.

## Câu hỏi thường gặp

**Quét QR mà panel không mở được?**
Kiểm tra lại mạng của TV/Box (Wi-Fi hoặc LAN), rồi quét lại mã QR trên màn hình chính. Mỗi máy dùng một link riêng, đừng dùng link của máy khác.

**Cài bản nào cho máy của tôi?**
TV Box hoặc TV chạy Android 6–8 thì cài bản 6+; Android 9 trở lên thì cài bản 9+. Cài sai bản app có thể không chạy được.

**Cập nhật app xong TV có bị đen màn hình không?**
Từ bản 222 lỗi này đã được sửa: cập nhật xong TV ở yên màn hình chính, panel vẫn hoạt động bình thường.

**Mã QR trên TV có đổi không?**
QR chỉ đổi khi link panel bị reset hoặc thay đổi; bình thường QR giữ nguyên, khách quen quét một lần là nhớ.

**Hình nền video trên màn hình chính bật ở đâu?**
Trong panel: Cài đặt → Launcher Gathin TV → "Hình nền video". Mặc định đang tắt.

## Mã nguồn

Mã nguồn decompiled của cả 2 bản được đính kèm trong release **v1.0.222**, phục vụ tham khảo và chia sẻ (bản 223 chỉ khác 222 ở icon và banner nên không mổ lại):

- `GathinKTV-Android-6plus-222-source-decompiled.zip` — mã nguồn khôi phục từ APK 222 (Android 6+) bằng jadx 1.5.7; chứa `sources/` + `resources/` và ghi chú `README-DECOMPILED.txt` bên trong.
- `GathinKTV-Android-9plus-222-source-decompiled.zip` — mã nguồn khôi phục từ APK 222 (Android 9+) bằng jadx 1.5.7; chứa `sources/` + `resources/` và ghi chú `README-DECOMPILED.txt` bên trong.

Các file này **không kèm khoá ký**, không dùng để build lại bản phát hành chính thức.

## Đóng góp

Mọi góp ý, báo lỗi và pull request đều được hoan nghênh — cứ mở [Issue](../../issues) mô tả rõ máy (TV/Box, Android mấy), bản app đang dùng và lỗi gặp phải, kèm ảnh chụp màn hình nếu có.

---

<div align="center">

**Gathin KTV — Quét QR là hát. 🎤**

Nếu dự án này hữu ích với quán của bạn, hãy bấm ⭐ **Star** để ủng hộ nhé!

</div>
