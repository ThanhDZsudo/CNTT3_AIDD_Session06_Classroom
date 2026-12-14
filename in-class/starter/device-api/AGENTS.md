# device-api: quy ước dự án

API Node 22 thuần (`node:http`, không gói npm ngoài), dữ liệu JSON lưu tại `data/devices.json`.

## Lệnh
- `npm run check`: chạy toàn bộ test và `scripts/check_names.js` (bắt buộc thoát mã 0 trước khi báo xong)
- `npm test`: chạy các tệp test `test/*.test.js`
- `node scripts/check_names.js`: kiểm tên tệp, đường dẫn route và tên hàm xử lý
- `npm start`: mở API ở `http://localhost:3000` (chỉ dùng xem thử, không gửi POST khi chạy thử)

## Cấu trúc thư mục
- `src/server.js`: tạo máy chủ với `createServer` và bảng `routes` (đường dẫn cố định đặt trước đường dẫn có `:code`)
- `src/routes/devices.js`: các hàm xử lý route thiết bị (`onListDevices`, `onGetDevice`, `onBorrowDevice`, `onReturnDevice`)
- `src/lib/text.js`: hàm dùng chung cho mã và tên (`normalizeCode`, `compareCode`, `sameName`)
- `src/lib/reply.js`: hàm trả JSON và đọc thân yêu cầu (`reply`, `replyError`, `readBody`)
- `src/store/device_store.js`: nơi duy nhất đọc/ghi dữ liệu (`readDevices`, `writeDevices`, hỗ trợ biến `DEVICE_DATA` khi test)
- `data/devices.json`: sổ mượn thiết bị thật của nhóm
- `scripts/check_names.js`: script kiểm quy ước đặt tên
- `test/`: bộ test (`test/devices.test.js`, `test/text.test.js`); dùng `startServer` ở `test/start_server.js` để chép dữ liệu ra thư mục tạm

## Quy ước code
- Tên tệp `.js` trong `src/` và `test/` viết chữ thường, nối bằng dấu gạch dưới (`_`), ví dụ `device_store.js`, `start_server.js`, `devices.test.js`
- Đường dẫn route viết chữ thường, các từ nối bằng dấu gạch ngang (`-`), ví dụ `/devices/:code/borrow` (không viết hoa giữa chừng)
- Hàm xử lý route đặt tên bắt đầu bằng `on` kèm hành động (ví dụ `onListDevices`, `onBorrowDevice`), viết trong `src/routes/devices.js` và khai báo trong bảng `routes` của `src/server.js`
- Xử lý mã thiết bị và tên người phải gọi hàm có sẵn ở `src/lib/text.js`: `normalizeCode` (chuẩn hóa mã), `compareCode` (xếp mã, `LT-2` trước `LT-10`), `sameName` — không viết hàm mới trùng chức năng
- Trả kết quả bằng `reply` (`{ "ok": true, "data": ... }`) và trả lỗi bằng `replyError` (`{ "ok": false, "code", "message" }`) ở `src/lib/reply.js`

## Không được làm
- Không sửa tay hay để code/test ghi vào `data/devices.json`, không gửi `POST` tới API đang chạy (vì là sổ mượn thật của nhóm; khi test phải dùng `startServer` hoặc `DEVICE_DATA` trỏ bản sao tạm)
- Không sửa `scripts/check_names.js` để cho qua lỗi (vì là luật chung của nhóm: sai tên thì phải sửa lại tên trong mã)
- Không cài thêm gói npm hoặc chạy `npm install` (vì dự án chỉ dùng Node thuần `node:http`, không phụ thuộc ngoài)
- Không tự chạy `git commit` (vì người giao việc cần đọc diff trước khi commit)
