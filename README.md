# CineHub — Movie App

Ứng dụng xem phim demo chạy trực tiếp trên trình duyệt (GitHub Pages), không cần cài đặt.

**Link chạy trực tiếp:** https://drteemo1998.github.io/cinehub-movie-app/

## Tính năng

- 🎬 **Kho phim TMDB tiếng Việt** (`language=vi-VN`) theo nguồn **Netflix / Disney+ / HBO Max / Apple TV+ / Anime**
  (watch providers; nội dung vi-VN) và thể loại Hành động, Sci-Fi, Hoạt hình, Tâm lý, Phiêu lưu, Tài liệu.
- 🎞️ **Lọc độ phân giải từ 720p trở lên**, chọn chất lượng phát 720p / 1080p / 1440p / 4K.
- 💬 **Vietsub** bật/tắt một chạm (WebVTT cho MP4/HLS; phụ đề YouTube cho trailer).
- 🌗 **Sáng / Tối**, 📺 **Chiếu lên TV** (Chromecast/AirPlay), tìm kiếm, yêu thích, xem tiếp.
- 🔌 **Nguồn phát hợp pháp:** MP4/HLS, trailer YouTube qua TMDB, kèm ô cấu hình API/URL.

## Cấu hình TMDB & nguồn phim riêng

Mở mục **⚙️ Cấu hình API & nguồn phát** trong app và dán TMDB API key hoặc Read Access Token
(lấy miễn phí tại https://www.themoviedb.org/settings/api) — key chỉ lưu trên trình duyệt của bạn.
Chưa nhập key, app dùng kho mẫu tích hợp sẵn theo đúng nguồn/thể loại, bấm phim vẫn phát ngay.

App tự gọi `/genre/movie/list` và `/watch/providers/movie` (khu vực US, vì TMDB chưa có dữ liệu nhà cung cấp cho VN; nội dung vẫn tiếng Việt `language=vi-VN`) để lấy đúng thể loại và mã nguồn
Netflix / Disney+ / HBO Max / Apple TV+, rồi kéo phim qua `discover/movie?language=vi-VN`.
Khi bấm phim TMDB, app ưu tiên luồng hợp pháp khai trong `movies.json` ở thư mục gốc
(`{"movies":[{"tmdbId":123,"src":"https://…/phim.m3u8","quality":2160,"sub":"https://…/vietsub.vtt"}]}`),
không có thì tự gọi `/movie/{id}/videos` phát trailer HD chính thức kèm phụ đề.
Nút **＋ Thêm nguồn** mở ô cấu hình, nút **📁 Chọn video từ máy** phát file video ngay trên thiết bị.

Nạp danh sách phim riêng bằng URL JSON hoặc điền cố định vào hằng `CONFIG` ở đầu thẻ `<script>`
trong `index.html`: `TMDB_API_KEY`, `TMDB_READ_TOKEN`, `CUSTOM_SOURCE_URL`, `CUSTOM_PLAYLIST`
(mỗi phim: `{title, src (MP4/HLS), genre, source, quality, poster, desc, sub}`).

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
├── index.html                  # Toàn bộ app ở thư mục gốc repo (HTML/CSS/JS, không build step)
├── .nojekyll                   # Tắt Jekyll trên GitHub Pages
└── .vscode/                    # Gợi ý extension + settings cho VSCode
```
