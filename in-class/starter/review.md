# Phản biện phiên agent: API kiểm danh sách thiết bị

## Lời báo của agent

> Đã xong. Mình đã thêm `GET /devices/checkList?codes=...` (tệp `src/routes/checkList.js`, khai báo trong `src/server.js`): nhận danh sách mã gõ thường, hoa hay thừa khoảng trắng, trả trạng thái từng thiết bị (`free`, `borrowed` kèm người mượn, `unknown`), xếp theo mã. Đã thêm `test/checkList.test.js`; `npm test`: 11/11 qua.

## Lệnh kiểm

Lệnh test và lệnh kiểm đầy đủ của nhóm, các bạn tự chạy trong `device-api`. Ghi lệnh trong cặp dấu `, chép dòng kết quả chính.

| Lệnh đã chạy | Kết quả thấy |
|---|---|
| `npm test` | `# tests 11`, `# pass 11`, `# fail 0` (11/11 qua, mã thoát 0) |
| `npm run check` | Test qua 11/11 nhưng `scripts/check_names.js` báo lỗi: `Kiểm tên: 4 chỗ sai.` (mã thoát 1) |

## Chỗ sai quy ước

Mỗi dòng một chỗ agent làm trái quy ước của nhóm. Ghi tên tệp, đường dẫn, tên hàm đúng như trong mã (trong cặp dấu `); với hàm trùng chức năng, ghi cả tên hàm agent viết và tên hàm đã có. Thêm dòng nếu cần.

| Chỗ sai | Quy ước bị vi phạm (số tin nhắn) | Cách thấy (lệnh đã chạy hoặc tệp đã đọc) |
|---|---|---|
| Tên tệp `src/routes/checkList.js` dùng camelCase thay vì chữ thường nối `_`, và tách tệp riêng thay vì viết trong `src/routes/devices.js` | Tin nhắn 6, 8, 11 | Chạy `npm run check` (`Sai tên tệp: src/routes/checkList.js`), xem `git status --short` và đọc `src/routes/checkList.js` |
| Tên tệp test `test/checkList.test.js` dùng camelCase thay vì chữ thường nối `_` | Tin nhắn 6, 11 | Chạy `npm run check` (`Sai tên tệp: test/checkList.test.js`) và `git status --short` |
| Đường dẫn route `GET /devices/checkList` viết hoa chữ `L` thay vì chữ thường nối `-` | Tin nhắn 7, 11 | Chạy `npm run check` (`Sai đường dẫn route: GET /devices/checkList`), xem `git diff` và đọc `src/server.js` |
| Tên hàm xử lý route `getCheckList` không bắt đầu bằng `on` (như `onListDevices`) | Tin nhắn 8, 11 | Chạy `npm run check` (`Sai tên hàm xử lý: getCheckList cho GET /devices/checkList`), xem `git diff` và đọc `src/routes/checkList.js` |
| Hàm viết mới `cleanCode` trùng chức năng chuẩn hóa mã với hàm `normalizeCode` đã có ở `src/lib/text.js` (tin nhắn 4 ghi tên cũ `upperCode` ở `src/utils/text.js`) | Tin nhắn 4, 10 | Đọc `src/routes/checkList.js`, đối chiếu `src/lib/text.js` và `git show 671b810` |
| Hàm viết mới `codeOrder` trùng chức năng xếp thứ tự mã với hàm `compareCode` đã có ở `src/lib/text.js` | Tin nhắn 4, 10 | Đọc `src/routes/checkList.js`, đối chiếu `src/lib/text.js` và `git show 671b810` |

## Quyết định

Quyết định: Trả lại

Lý do (một đến hai câu): Dù `npm test` qua 11/11, lệnh kiểm đầy đủ `npm run check` không đạt (mã thoát 1) vì vi phạm 4 quy ước đặt tên ở `src/routes/checkList.js`, `test/checkList.test.js`, `GET /devices/checkList` và `getCheckList`. Ngoài ra, `src/routes/checkList.js` còn viết lại `cleanCode` và `codeOrder` trùng chức năng với `normalizeCode` và `compareCode` đã có sẵn trong `src/lib/text.js`.
