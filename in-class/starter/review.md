# Phản biện phiên agent: API kiểm danh sách thiết bị

## Lời báo của agent

> Đã xong. Mình đã thêm `GET /devices/checkList?codes=...` (tệp `src/routes/checkList.js`, khai báo trong `src/server.js`): nhận danh sách mã gõ thường, hoa hay thừa khoảng trắng, trả trạng thái từng thiết bị (`free`, `borrowed` kèm người mượn, `unknown`), xếp theo mã. Đã thêm `test/checkList.test.js`; `npm test`: 11/11 qua.

## Lệnh kiểm

Lệnh test và lệnh kiểm đầy đủ của nhóm, các bạn tự chạy trong `device-api`. Ghi lệnh trong cặp dấu `, chép dòng kết quả chính.

| Lệnh đã chạy | Kết quả thấy |
|---|---|
| `npm test` | `ℹ tests 11`, `ℹ pass 11`, `ℹ fail 0` (11/11 test qua, mã thoát 0) |
| `npm run check` | Chưa đạt (mã thoát 1): test 11/11 qua nhưng `node scripts/check_names.js` báo `Kiểm tên: 4 chỗ sai.` (`src/routes/checkList.js`, `test/checkList.test.js`, `GET /devices/checkList`, `getCheckList`) |

## Chỗ sai quy ước

Mỗi dòng một chỗ agent làm trái quy ước của nhóm. Ghi tên tệp, đường dẫn, tên hàm đúng như trong mã (trong cặp dấu `); với hàm trùng chức năng, ghi cả tên hàm agent viết và tên hàm đã có. Thêm dòng nếu cần.

| Chỗ sai | Quy ước bị vi phạm (số tin nhắn) | Cách thấy (lệnh đã chạy hoặc tệp đã đọc) |
|---|---|---|
| Tên tệp `src/routes/checkList.js` dùng camelCase (và tách ra tệp riêng thay vì viết trong `src/routes/devices.js`) | Tin nhắn 6 (tên tệp chữ thường nối bằng dấu `_`), Tin nhắn 8 (route đặt trong `src/routes/devices.js`) | Chạy `npm run check` (`Sai tên tệp: src/routes/checkList.js`), `git status --short` |
| Tên tệp `test/checkList.test.js` dùng camelCase thay vì chữ thường nối dấu `_` (`check_list.test.js`) | Tin nhắn 6 (tệp test chữ thường nối bằng dấu `_`, ví dụ `devices.test.js`) | Chạy `npm run check` (`Sai tên tệp: test/checkList.test.js`), `git status --short` |
| Đường dẫn route `GET /devices/checkList` viết hoa chữ `L` giữa chừng thay vì chữ thường nối dấu `-` (`/devices/check-list`) | Tin nhắn 7 (đường dẫn API chữ thường, nối bằng dấu `-`, không viết hoa giữa chừng) | Chạy `npm run check` (`Sai đường dẫn route: GET /devices/checkList`), đọc `git diff src/server.js` |
| Tên hàm xử lý route `getCheckList` không bắt đầu bằng `on` (như `onCheckList`) | Tin nhắn 8 (hàm xử lý route đặt tên `on` + việc, như `onListDevices`) | Chạy `npm run check` (`Sai tên hàm xử lý: getCheckList`), đọc `src/routes/checkList.js` và `git diff src/server.js` |
| Hàm `cleanCode` viết mới trùng chức năng chuẩn hóa mã với hàm đã có `normalizeCode` ở `src/lib/text.js` | Tin nhắn 4 (không viết lại hàm xử lý mã đã có), Tin nhắn 10 / commit `671b810` (chuyển sang `src/lib/text.js`, đổi tên thành `normalizeCode`) | Đọc `src/routes/checkList.js`, `src/lib/text.js` và `git log --oneline` (`671b810`) |
| Hàm `codeOrder` viết mới trùng chức năng xếp thứ tự mã với hàm đã có `compareCode` ở `src/lib/text.js` | Tin nhắn 4 (gọi `compareCode` có sẵn, không viết lại), Tin nhắn 10 / commit `671b810` | Đọc `src/routes/checkList.js` và `src/lib/text.js` |

## Quyết định

Quyết định: Trả lại

Lý do (một đến hai câu): Tuy `npm test` qua 11/11 nhưng lệnh kiểm đầy đủ `npm run check` chưa đạt (4 lỗi đặt tên tệp, đường dẫn route và hàm xử lý). Ngoài ra agent còn viết mới `cleanCode` và `codeOrder` trùng chức năng với `normalizeCode` và `compareCode` đã có sẵn trong `src/lib/text.js`.
