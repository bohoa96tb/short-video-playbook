# Short Video Playbook — SKILL (`v1.2`)

- **Phiên bản:** `v1.2` (Khởi tạo: 2026-12-28 · Cập nhật: 2026-12-29)
- **Thương hiệu áp dụng:** **Trạm Mẹo Hay** (`@trammeohay`)
- **Định hướng cốt lõi:** Kênh video ngắn **Không lộ mặt / Mẹo nhanh / Quy trình Trước–Sau** kết hợp **Chuỗi Series đánh số (Episodic Series)** nhằm tối ưu tỷ lệ **Lưu (Save)**, **Chuyển đổi Follow** và tăng trưởng bền vững đa nền tảng.

---

## 1. Quy tắc đã khóa `[LOCKED]`

- `[LOCKED]` **Định dạng hiển thị dọc 9:16:**
  - Độ phân giải `1080 × 1920`, `30 fps`, xuất `.mp4` (`H.264` + `AAC`, `-movflags +faststart`), **tuyệt đối không dính watermark**.
  - **Vùng an toàn (Safe Zone):**
    - Thanh tiến trình / nhãn Series / tiêu đề chính: `y = 140` đến `y = 480`.
    - Hộp phụ đề chính / CTA: đặt phía trên `y = 1480` (vùng an toàn tổng thể `y = 140..1480`, riêng chuẩn phụ đề Trạm Mẹo Hay co gọn trong `y = 140..1460`, chừa trống vùng nút phải) để không bị che bởi caption và cụm nút tương tác trên TikTok, YouTube Shorts và Facebook Reels.
  - **Thiết kế cho chế độ tắt tiếng (Muted):** Tiêu đề to rõ viền đậm + thẻ phụ đề tương phản cao, font tiếng Việt chuẩn dấu (`Noto Sans Bold`).
  - **Âm thanh:** Giọng đọc gốc (Voiceover) rõ nét + nhạc nền không lời nhẹ `12–15%`, fade-out `1,5s` cuối, chuẩn hóa `-14 LUFS` (vùng xanh `-16..-12 LUFS`).
- `[LOCKED]` **Cấu trúc kịch bản 15–30 giây:**
  - `0:00 – 0:03 (Hook)`: Chuyển động mạnh hoặc đưa thẳng kết quả Trước–Sau lên đầu. Tiêu đề ngắn gọn, rõ lợi ích.
  - `0:03 – 0:20 (Thân video — 1–3 ý)`: Cắt cảnh nhanh mỗi `2–4 giây`, hình ảnh khớp từng câu thoại.
  - `0:20 – 0:25 (CTA kéo Save & Follow)`: Gắn chặt với Series (vd: *"Lưu lại áp dụng — Follow xem Phần tiếp theo"*).
- `[LOCKED]` **Quy tắc phân phối 4 kênh (tách tài khoản riêng, KHÔNG trộn với kênh bán áo in):**
  1. **YouTube Shorts (Trụ cột 1):** Tiêu đề chuẩn SEO tìm kiếm, gắn đánh số Series (`Phần 1, 2...`), chọn Thumbnail rõ nét.
  2. **TikTok (Trụ cột 1):** Caption ngắn chứa từ khóa SEO + **3–4 hashtag** sát nội dung, ưu tiên âm thanh gốc; đẩy nháp qua Upload-to-Inbox và nhập tay số liệu retention trong app.
  3. **Facebook Fanpage Reels (Trụ cột 1):** Dùng file MP4 gốc không watermark; tối ưu xem không tiếng (85% người xem tắt tiếng); dùng Fanpage riêng cho kênh mới.
  4. **Threads (Kênh phụ):** Đổi caption thành **1–2 câu hỏi gợi thảo luận** (`<= 500` ký tự, không nhồi hashtag — bỏ hoặc tối đa 1 chủ đề); không copy nguyên caption TikTok.
- `[LOCKED]` **Chiến lược lõi:** Chuỗi Series đánh số + `3–4 hashtag` SEO + nhịp đều `1 video/ngày` (`6–7 bài/tuần`).

---

## 2. Biến đang thử nghiệm `[TEST]`

- `[TEST]` Hiệu suất giữa 3 phương án dựng: `cach1_ai` (AI Video thô + dán chữ) vs `cach2_mp4` (MP4 dựng sẵn zoompan + voice + sub) vs `hybrid_1_2` (cảnh nền AI chuyển động thật + ghép voice/sub FFmpeg).
- `[TEST]` Khung giờ đăng tối ưu theo tệp khán giả thực tế (cố định cùng 1 khung giờ trong 7 ngày đầu để dữ liệu sạch).
- `[TEST]` Thời lượng vàng thực tế của kênh (`15s` vs `24s` vs `35s`).
- `[TEST]` Hiệu quả kéo thảo luận & follow chéo từ **Threads** khi dùng caption dạng câu hỏi mở.

---

## 3. Ngưỡng đánh giá & Quy tắc Verdict (`WIN` / `TEST` / `DROP`)

| Chỉ số | Cột `metrics.csv` | Ngưỡng mục tiêu |
| --- | --- | --- |
| Giữ chân 3 giây đầu | `hold_3s_pct` | `>= 65%` |
| Tỷ lệ xem hết | `completion_pct` | `>= 30%` *(video <20s, hướng tới 70%+)* |
| Tỷ lệ xem lại | `rewatch_pct` | `>= 15–20%` |
| Tương tác sâu | `(saves + shares) / views` | `>= 2%` |
| Chuyển đổi Follow | `follow_per_1k` | `>= 5` (`round(new_followers / views * 1000, 2)`) |

- **View cao nhưng ít Follow:** Giữ format kéo reach, bổ sung dấu hiệu Series rõ hơn.
- **View vừa phải nhưng Save & Follow cao:** Giữ nguyên ngách, tập trung tối ưu lại 3 giây Hook đầu.
- **View thấp & Save/Follow thấp 3 tập liên tiếp:** Loại bỏ (`DROP`) format đó.
- **Tuần 2+:** Dành `60–70%` lịch đăng cho format thắng (`WIN`), `30–40%` test biến thể Hook/góc tiếp cận mới.

---

## 4. Quy tắc Sát Thực Tế & Chuẩn Sản Xuất Video (Trạm Mẹo Hay) `[LOCKED]`

1. **Đúng khoa học & đời thực 100%:**
   - Chỉ chia sẻ mẹo có cơ sở vật lý/hóa học rõ ràng hoặc trải nghiệm thực tế cho ra kết quả thật.
   - Tuyệt đối tránh các mẹo truyền miệng sai lệch (ví dụ: **KHÔNG** trộn baking soda + giấm cùng lúc vì phản ứng trung hòa axit–bazơ làm mất tác dụng tẩy rửa).
2. **Kết quả trung thực, không thổi phồng:**
   - Hình ảnh và lời thoại phản ánh đúng mức độ hiệu quả thực tế (ví dụ: sạch `80–90%`, vẫn còn vết xước sử dụng tự nhiên).
   - Không dùng ảnh bóng loáng kiểu AI giả tạo hay lời quảng cáo phóng đại kiểu *"sạch như mới tinh"*.
3. **Minh bạch thời gian & lưu ý an toàn bề mặt:**
   - Phân biệt rõ thời lượng xem video (`~30s`) với thời gian thao tác/ủ thực tế ngoài đời (ví dụ: ủ `15 phút`, chà `2–3 phút`).
   - Luôn kèm cảnh báo bề mặt áp dụng để tránh làm hỏng đồ của người xem (ví dụ: *chỉ dùng cho đáy inox, không dùng cho lớp chống dính*).
4. **Phong cách hình ảnh đời thường:**
   - Ưu tiên góc quay **POV không lộ mặt**, ánh sáng tự nhiên trong căn bếp/ngôi nhà thật như quay bằng điện thoại.
   - Tránh bố cục cắt đôi màn hình kiểu quảng cáo giả tạo.
5. **Chuẩn kỹ thuật xuất MP4 cho Trạm Mẹo Hay:**
   - Tỷ lệ dọc `9:16` (`1080 × 1920`, `30 fps`), phụ đề tiếng Việt có dấu sắc nét, tự co giãn vừa khung và nằm gọn trong **Safe Zone** (`y = 140..1460`, chừa trống vùng nút tương tác bên phải).
   - Âm lượng chuẩn hóa **`-14 LUFS`** (nằm gọn vùng xanh `-16..-12 LUFS` của Pre-Flight QA trên Studio).
   - Giữ đồng bộ nhận diện thương hiệu **Trạm Mẹo Hay** (`@trammeohay`).
