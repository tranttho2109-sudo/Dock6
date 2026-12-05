# LiquidGlassDock6 (iOS 6 / armv7)

Tweak SpringBoard riêng cho **iPhone 4S chạy iOS 6**, tạo thanh **Dock kính nổi Liquid Glass bo tròn** ôm trọn 4 icon ở đáy màn hình mà vẫn giữ nguyên tính năng đổi hình nền trong Cài đặt.

## Tính năng (v1.0.2)
- Thanh Dock kính mờ trong suốt bo góc `24pt` với viền sáng phản chiếu hai lớp kiểu iOS 26.
- Căn giữa chuẩn pixel theo 4 icon dock (`76pt` cao, nổi gọn phía trên cạnh đáy).
- Tối ưu GPU (`shadowPath` + `shouldRasterize`), mượt 60 FPS trên iPhone 4S.

## Build tự động ra `.deb` trên GitHub Actions
1. Tạo 1 repo mới trên GitHub (ví dụ `LiquidGlassDock6`).
2. Upload toàn bộ các file trong thư mục `LiquidGlassDock6/` (gồm cả `.github/workflows/main.yml`) lên nhánh `main`.
3. Vào tab **Actions** → tải Artifact **`LiquidGlassDock6-deb`** → cài `.deb` trên iPhone 4S bằng iFile/Filza rồi **Respring**.
