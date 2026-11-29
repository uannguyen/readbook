# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Tổng quan

PWA đọc truyện cá nhân (hiện chỉ có bộ "Kiếm Lai"), không build step, không framework, không test. Nội dung cào từ truyenfull.live về dạng một file Markdown mỗi chương. Người dùng nói tiếng Việt; tài liệu và trả lời viết tiếng Việt có dấu.

## Lệnh thường dùng

```bash
# Chạy local (phải cd vào web/, nếu không sẽ 404). PWA/service worker cần localhost hoặc HTTPS
cd web && python3 -m http.server 8765

# Cào chương <từ>..<đến> -> web/chapters/<slug>/chuong-<n>.md (bỏ qua file đã có, nghỉ 1,5s/chương)
node scripts/scrape.mjs kiem-lai 583 600

# Dò lỗi văn phong theo style guide; --fix áp thay thế an toàn, --show in đoạn cần sửa tay
node scripts/style-lint.mjs 581 583 --fix

# Sinh lại index.json sau khi thêm/xóa chương
node scripts/build-index.mjs kiem-lai
```

Deploy: Vercel phục vụ thư mục `web/` (`vercel.json`). Trong sandbox của Claude, shell không có mạng; chạy script cào qua `ctx_execute` (JavaScript) thì fetch được.

## Kiến trúc

- `scripts/scrape.mjs`: lấy `div#chapter-c`, bỏ quảng cáo và chuỗi spam "truyenfull…", ghi `# Chương N: tiêu đề` rồi các đoạn cách nhau một dòng trống. Có retry khi lỗi mạng.
- `scripts/build-index.mjs`: đọc dòng đầu mỗi `chuong-*.md` để tạo `web/chapters/<slug>/index.json` (`{chapters:[{n,title}]}`). Reader dựa hoàn toàn vào file này để liệt kê và điều hướng chương, nên thiếu bước này thì chương mới không hiện.
- `web/app.js`: một file vanilla JS. Gồm cài đặt giao diện (lưu `localStorage` key `cfg2`, vị trí đọc key `pos`), renderer Markdown tối giản (heading, đoạn, đậm/nghiêng, hr) và logic mở chương. Hằng `STORY`/`BASE` đang gắn cứng `kiem-lai`.
- `web/style.css`: giao diện mô phỏng trang chương của truyenfull; màu/font/cỡ chữ điều khiển bằng CSS variables do `applyCfg()` gán. Sprite/nền ở `web/img/`.
- `web/sw.js`: cache-first + làm mới ngầm. **Khi sửa `app.js`, `style.css`, `index.html` hoặc danh sách `SHELL`, phải tăng `VERSION`**, nếu không máy đã cài vẫn dùng bản cũ.

## Biên tập bản dịch

Trước khi dịch hoặc sửa tên, bắt buộc đọc [danh sách tên nhân vật Kiếm Lai](./docs/nhan-vat-kiem-lai.md). Đây là nguồn chung cho tên chuẩn, biến thể sai và ngoại lệ; tên mới hoặc góp ý sửa tên được cập nhật tại đó.

Khi dịch, dịch lại hoặc biên tập chương từ bản Trung hay bản Việt có sẵn (do người dùng cung cấp hoặc trong repository), đều đọc và áp dụng [hồ sơ văn phong dịch Kiếm Lai](./docs/translation-profile-kiem-lai.md) và [style guide](./docs/style-guide-kiem-lai.md). Người dùng có thể yêu cầu dịch lại một bản Việt chưa ưng ý mà không cần cung cấp bản Trung. Lấy cách kể của chương 1–300 làm gốc và tuân thủ các quy ước của dự án. Khi có bản Trung, đối chiếu để giữ đúng nghĩa nguyên tác; khi chỉ có bản Việt, viết lại dựa trên nội dung bản đó, không tự thêm hay bỏ tình tiết, chỗ chưa rõ nghĩa thì đánh dấu `[?]`, không coi là đã xác minh với nguyên tác. Lưu bản thử trong `translations/kiem-lai/` để người dùng nhận xét; góp ý về dịch được ghi vào hồ sơ văn phong.

Bản dịch máy của các chương sau (từ 578) khó hiểu và dùng "anh/em/cô". Khi viết lại chương, dùng skill `rewrite-chapter` (`.agents/skills/rewrite-chapter/`): viết lại từ bản dịch máy tiếng Việt trong `raw/<slug>-vi/` (script `prep-chapter.mjs` sinh từ commit đầu tiên của chương, không commit), mỗi chương một subagent, theo giọng các chương mẫu, từng đợt tối đa 3 chương; `raw/<slug>/` là bản Trung đánh số theo bản Trung, xem `docs/mapping-chuong-kiem-lai.md`; không thêm hay bỏ tình tiết; chỗ đoán nghĩa thì đánh dấu `[?]`. Góp ý của người dùng được ghi vào hồ sơ truyện trong skill. Thay thế máy bằng `scripts/style-lint.mjs --fix` đã bị người dùng đánh giá là quá cứng nhắc. Tên riêng chỉ có ở 578+ cần xác minh; riêng Tùy Cảnh Trừng (隋景澄) đã được đối chiếu.
