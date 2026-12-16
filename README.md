# CineHub — Movie App

Ứng dụng xem phim demo chạy trực tiếp trên trình duyệt (GitHub Pages), không cần cài đặt.

**Link chạy trực tiếp:** https://drteemo1998.github.io/cinehub-movie-app/

## Tính năng

- 🎞️ **Chất lượng 720p / 1080p / 1440p / 4K** — bộ chọn chất lượng giữ nguyên vị trí đang xem; sẵn sàng nối rendition thật từ CDN.
- 💬 **Vietsub** — phụ đề tiếng Việt WebVTT chuẩn HTML5, bật/tắt một chạm.
- 🌗 **Dark / Light** — hai giao diện, tự ghi nhớ lựa chọn.
- 📺 **Cast TV** — Remote Playback API (Chrome + Chromecast, Safari + AirPlay), có hướng dẫn dự phòng.
- 🔎 Tìm kiếm, lọc theo thể loại, yêu thích, xem tiếp từ vị trí đã dừng (localStorage).
- 📱 Responsive từ iPhone đến TV.

> Bản demo dùng phim mã nguồn mở của Blender Foundation (CC BY) và Google sample videos.
> Để lên production, thay `src` trong mảng `MOVIES` ở `index.html` bằng URL CDN của bạn
> (kèm các rendition 720p–4K và file `.vtt` Vietsub thật).

## Mở project trong VSCode

```bash
code cinehub-vscode
```

Chạy local: mở `index.html` bằng trình duyệt, hoặc dùng extension Live Server trong VSCode
(project đã kèm `.vscode/extensions.json` gợi ý extension).

## Đẩy lên GitHub + bật GitHub Pages

```bash
cd cinehub-vscode
git init
git add .
git commit -m "feat: build CineHub movie app (720p-4K, Vietsub, Dark/Light, Cast TV)"
git branch -M main
gh repo create cinehub-movie-app --public --source=. --remote=origin --push

# Bật GitHub Pages (thay {owner} bằng username của bạn, ví dụ DrTeemo1998)
gh api -X POST repos/DrTeemo1998/cinehub-movie-app/pages -f source[branch]=main -f source[path]=/
```

GitHub Pages phục vụ trực tiếp từ nhánh `main`, thư mục gốc `/` — mỗi lần push lên `main`
trang tự cập nhật, không cần workflow.

## Cấu trúc

```
cinehub-vscode/
├── index.html                  # Toàn bộ app (HTML/CSS/JS, không build step)
├── .nojekyll                   # Tắt Jekyll trên GitHub Pages
└── .vscode/                    # Gợi ý extension + settings cho VSCode
```
