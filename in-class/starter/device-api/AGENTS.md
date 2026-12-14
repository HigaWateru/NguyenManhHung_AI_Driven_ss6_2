## Lệnh

- Chạy API ở cổng 3000: `npm start`
- Chạy toàn bộ test: `npm test`
- Kiểm đầy đủ (chạy test và kiểm quy ước đặt tên): `npm run check`
- Chỉ kiểm quy ước đặt tên tệp, route và hàm xử lý: `node scripts/check_names.js`
- Xem các thay đổi chưa commit: `git status --short`

## Cấu trúc thư mục

- `src/server.js`: khởi tạo máy chủ `createServer` và bảng `routes`
- `src/routes/devices.js`: các hàm xử lý route (`onListDevices`, `onGetDevice`, `onBorrowDevice`, `onReturnDevice`)
- `src/store/device_store.js`: đọc và ghi dữ liệu thiết bị (`readDevices`, `writeDevices`)
- `src/lib/text.js`: hàm dùng chung xử lý mã và tên (`normalizeCode`, `compareCode`, `sameName`)
- `src/lib/reply.js`: hàm trả JSON thống nhất (`reply`, `replyError`, `readBody`)
- `data/devices.json`: sổ mượn thiết bị thật của nhóm
- `scripts/check_names.js`: script kiểm quy ước đặt tên tệp, route và hàm xử lý
- `test/start_server.js`: hàm `startServer` chép dữ liệu ra thư mục tạm cho `test/devices.test.js` và `test/text.test.js`

## Quy ước code

- Tên tệp trong `src/` và `test/` viết chữ thường nối bằng dấu gạch dưới (`_`), ví dụ `device_store.js`, `devices.test.js`.
- Đường dẫn route viết chữ thường nối bằng dấu gạch ngang (`-`), tham số dạng `:code`, ví dụ `/devices/:code/borrow`; đăng ký trong bảng `routes` của `src/server.js` và đặt đường dẫn cố định trước đường dẫn có `:code`.
- Tên hàm xử lý route bắt đầu bằng `on` theo sau là động từ viết hoa chữ đầu (ví dụ `onListDevices`), đặt trong `src/routes/devices.js`.
- Chuẩn hóa mã, xếp thứ tự mã và so tên người phải gọi lại `normalizeCode`, `compareCode`, `sameName` từ `src/lib/text.js`, không viết lại hàm mới.
- Trả kết quả bằng `reply` (`{ "ok": true, "data": ... }`) và trả lỗi bằng `replyError` (`{ "ok": false, "code", "message" }`) từ `src/lib/reply.js`.
- Viết bằng Node thuần (`node:http`, `node:fs`, `node:test`); tệp test phải dùng `startServer` từ `test/start_server.js` để tách khỏi dữ liệu thật.

## Không được làm

- Không sửa tay hoặc để code hay test ghi vào `data/devices.json`: đây là sổ mượn thật của nhóm (test đã tự chép sang bản tạm).
- Không sửa `scripts/check_names.js` để làm xanh kiểm tra: đây là luật chung của nhóm, sai tên phải sửa mã.
- Không cài thêm gói npm (`npm install`): dự án chạy bằng Node thuần, không dùng thư viện ngoài.
- Không tự `git commit` thay Nam: Nam cần đọc `git diff` trước khi commit.
- Không gửi yêu cầu `POST` tới API đang chạy bằng `npm start`: thao tác mượn/trả sẽ ghi thẳng vào `data/devices.json`.
