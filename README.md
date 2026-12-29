# EMS Recruitment — VIE ROLEPLAY

Website thi tuyển EMS, có thể lưu trữ giao diện tĩnh bằng **GitHub Pages**.
Phần chấm bài và gửi Discord chạy riêng trên **Google Apps Script**.

## Cấu trúc

- `index.html` — giao diện website (GitHub Pages).
- `google-apps-script/Code.gs` — máy chủ trung gian, gọi OpenAI và gửi bài/điểm lên Discord.
- `.nojekyll` — cấu hình GitHub Pages.

## 1. Cấu hình Google Apps Script

1. Tạo một dự án tại https://script.google.com/.
2. Dán toàn bộ nội dung `google-apps-script/Code.gs` vào trình soạn thảo.
3. Mở **Project Settings → Script properties** và thêm:

   | Property | Value |
   |---|---|
   | `OPENAI_API_KEY` | API key OpenAI của bạn |
   | `OPENAI_MODEL` | `gpt-4.1-mini` |
   | `DISCORD_WEBHOOK_URL` | URL webhook mới của kênh Discord nhận bài |

4. Không đưa API key hoặc webhook vào `index.html`, GitHub, hoặc gửi công khai.
5. Chọn hàm `testKetNoi` và Run để kiểm tra. Cấp quyền Google khi được hỏi.
6. Chọn **Deploy → New deployment → Web app**:
   - Execute as: **Me**
   - Who has access: **Anyone** (nếu website công khai cần gọi được; cân nhắc giới hạn/biện pháp chống spam)
7. Deploy và sao chép URL Web app kết thúc bằng `/exec`.

## 2. Kết nối website với Apps Script

Mở `index.html`, tìm dòng:

```js
const API='PASTE_YOUR_APPS_SCRIPT_WEB_APP_URL_HERE';
```

Thay phần trong dấu nháy bằng URL `/exec` vừa deploy. Không thêm dấu cách và không xóa dấu nháy.

## 3. Đưa website lên GitHub Pages

1. Tạo một repository GitHub mới.
2. Tải lên `index.html` và `.nojekyll` ở thư mục gốc repository.
3. Có thể giữ thư mục `google-apps-script` trong repository để lưu mã nguồn backend, nhưng GitHub Pages không chạy file `.gs`.
4. Vào **Settings → Pages**.
5. Chọn **Deploy from a branch**, branch `main`, folder `/ (root)`, rồi Save.
6. Chờ GitHub Pages xuất bản website và mở URL được cung cấp.

## 4. Kiểm tra sau khi xuất bản

- Mở trang GitHub Pages bằng HTTPS.
- Điền thông tin và làm thử bài kiểm tra.
- Nộp bài; kiểm tra Discord có nhận bài thi và báo cáo điểm.
- Nếu lỗi, xem **Apps Script → Executions** để đọc chi tiết.
- Khi thay đổi `Code.gs`, phải Deploy một version mới. Khi thay đổi `index.html`, commit/push lại repository.

## Lưu ý

- Thời gian làm bài trên giao diện được đặt là **50 phút**; hết giờ website khóa câu trả lời và gọi quy trình nộp tự động.
- Chấm điểm AI là điểm đề xuất trên thang 100 để giám khảo xem xét, không phải kết luận tuyệt đối.
- API OpenAI có thể phát sinh phí riêng; ChatGPT Free/Plus không đồng nghĩa có sẵn API credit.
- Webhook Discord/API key từng xuất hiện trong mã cũ cần được thu hồi và thay mới.
- GitHub Pages chỉ host giao diện tĩnh; không lưu bí mật. Tất cả bí mật phải ở Script Properties của Google Apps Script.
