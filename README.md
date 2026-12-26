# TFT Mobile 19.2b · Bàn giao cho Grok

[Tải gói 35 tệp](https://raw.githubusercontent.com/philongpham/xau-blind-human/tft-grok-19-2b/TFT-Grok-19.2b.zip)

Gói gồm bộ kiểm tra sau trận, mô hình OCR tiếng Việt và tiếng Anh, dữ liệu mẫu, 50 ca kiểm thử và hướng dẫn. Mã điều khiển ban đầu nằm trên máy Grok và cần được đối chiếu riêng.

```bash
set -eu
cd "$(mktemp -d)"
curl -fLsS 'https://raw.githubusercontent.com/philongpham/xau-blind-human/tft-grok-19-2b/TFT-Grok-19.2b.zip' -o 'TFT-Grok-19.2b.zip'
printf '%s  %s\n' '3d54c09f06ef9e49dd93a6d8b7a822ea4ae08318d5ca031d355891224fa074df' 'TFT-Grok-19.2b.zip' | sha256sum -c -
python3 -m zipfile -e 'TFT-Grok-19.2b.zip' .
cd tft-review
cat GROK.md
python3 -B start.py --project /workspace/tft-bot
```

Đọc GROK.md và PROJECT.md. Mã thoát 3 báo thiếu tệp dự án gốc. Lệnh trên không chạy ADB hay điều khiển điện thoại. Nhánh này chỉ dùng để chuyển tệp, không hợp nhất vào main.
