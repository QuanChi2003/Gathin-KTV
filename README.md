# Gathin KTV

App karaoke cho Android TV / TV Box. Khách mở điện thoại quét mã QR trên TV để chọn bài — không cần cài app trên điện thoại, không cần Tailscale.

![Màn hình chính Gathin TV](demo-tv-home.png)

## Tải về

Tải ở mục [Releases](../../releases) (bản mới nhất: **v1.0.222**), gồm 2 bản trong 1 release:

| File | Phiên bản | Dành cho |
|---|---|---|
| `Gathin-KTV-6plus-222.apk` | 1.0.0-rust.18 (versionCode 222) | Android 6 trở lên |
| `Gathin-KTV-9plus-222.apk` | 1.0.222-android9 (versionCode 222) | Android 9 trở lên |

## Có gì mới (bản 222)

- Panel thêm tab **Karaoke** (5 tab: YouTube, Karaoke, Hàng chờ, Playlist, Cài đặt) — gõ tên bài là tự tìm bản karaoke, không cần gõ thêm chữ karaoke.
- Tab **YouTube** (tên cũ là Tìm bài) hiện video thịnh hành ở Việt Nam khi chưa tìm gì.
- Sửa lỗi màn hình đen sau khi cập nhật app: cập nhật xong TV ở yên màn hình chính, không nhảy vào màn hình phát trống nữa.

## Cài đặt

1. Tải file APK đúng với máy của bạn.
2. Cho phép cài đặt từ nguồn không xác định, rồi mở file APK để cài.
3. Mở app, quét mã QR trên TV bằng điện thoại để chọn bài hát.

## Mã nguồn

Mã nguồn decompiled của cả 2 bản được đính kèm trong release (file `GathinKTV-Android-6plus-222-source-decompiled.zip` và `GathinKTV-Android-9plus-222-source-decompiled.zip`, mổ ra từ APK bằng jadx 1.5.7, có ghi chú README-DECOMPILED.txt bên trong, không kèm khoá ký).
