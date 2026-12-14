# Shopee Creator Stats Tracker

Dashboard theo dõi thống kê phiên live Shopee Creator — nhiều tài khoản, realtime.

## Cấu trúc

```
├── server.js          # Express server + Shopee API
├── firebase-config.js # Config Firebase (local only, không commit)
├── public/
│   └── index.html     # Frontend React
└── package.json
```

## Chạy local

```bash
npm install
node server.js
# → http://localhost:3000
```

## Deploy Railway

Xem hướng dẫn deploy bên dưới. Cần set các biến môi trường Firebase trong Railway dashboard.

## MongoDB (dùng cho 2 loại cookie)

`MONGODB_URI` — connection string MongoDB (vd MongoDB Atlas), dùng cho 2
loại cookie dán tay qua UI ("Mất Đã Thích" và "Gậy Vi Phạm", xem
`cookieModels.js`). Thiếu biến này thì các route liên quan 2 tính năng đó
sẽ trả lỗi 503, các tính năng khác của server vẫn hoạt động bình thường.

> Tính năng Live Cart Monitor (giỏ hàng live, `/api/live-cart`) đã được gỡ
> bỏ khỏi dashboard để giảm băng thông — route polling 15 giây/lần không
> cache là nguồn tốn băng thông Render lớn nhất.

## Cảnh báo email khi phiên live sắp/đã quá 24h

Cứ 10 phút server tự quét toàn bộ tài khoản (qua API Shopee Creator, giống
tab "Phiên Live"), phiên nào đang LIVE liên tục quá ngưỡng thì gửi 1 email
gộp danh sách — không gửi lặp lại cho cùng 1 phiên. Cần set:

- `SMTP_HOST`, `SMTP_PORT` (vd 587), `SMTP_USER`, `SMTP_PASS` — thông tin
  SMTP để gửi mail (vd dùng Gmail thì tạo "mật khẩu ứng dụng" trong Google
  Account, không dùng mật khẩu Gmail thường).
- `ALERT_EMAIL_TO` — email nhận cảnh báo, nhiều email cách nhau bằng dấu phẩy.
- `SMTP_FROM` — tuỳ chọn, mặc định lấy theo `SMTP_USER`.
- `LIVE_ALERT_HOURS` — tuỳ chọn, ngưỡng số giờ live liên tục để báo (mặc
  định 23).

Thiếu `SMTP_HOST`/`SMTP_USER`/`SMTP_PASS`/`ALERT_EMAIL_TO` thì tính năng tự
tắt (log cảnh báo lúc khởi động), không ảnh hưởng các tính năng khác.

Test ngay không cần chờ 10 phút: `GET /api/live-alerts/test`.