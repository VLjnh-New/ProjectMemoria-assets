# ProjectMemoria-assets

Kho chứa toàn bộ ảnh tĩnh (khung Photobooth, icon bảng chọn, widget, sticker) tách riêng khỏi repo mã nguồn `ProjectMemoria` để giữ src gọn nhẹ.

## Cấu trúc

- `frames/` — 40 ảnh PNG khung viền & Photobooth
- `icons/` — 40 icon 160x160 cho bảng chọn filter
- `widget/` — ảnh widget & khung hằng ngày (`daily/`)
- `stickers/` — sticker dự phòng cho AI filter (`stk_*`)
- `assets-manifest.json` — danh sách path, dung lượng và SHA-256

## Đẩy lên GitHub

```bash
git remote add origin https://github.com/<USERNAME>/ProjectMemoria-assets.git
git push -u origin main
```

Sau khi push, đặt biến môi trường `ASSETS_REPO=<USERNAME>/ProjectMemoria-assets` trong `ProjectMemoria/dns-mitm/.env` để server và lệnh build/test tự tải ảnh về qua jsDelivr/GitHub raw.
