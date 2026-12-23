## Lệnh

- Mở API để kiểm tra thủ công: `npm start`
- Chạy bộ test tự động: `npm test`
- Kiểm tra quy ước đặt tên: `node scripts/check_names.js`
- Chạy lệnh kiểm đầy đủ (test và kiểm tên): `npm run check`
- Bắt buộc phải chạy và đạt `npm run check` trước khi báo xong việc.

## Cấu trúc thư mục

- `src/server.js`: khởi tạo HTTP server và khai báo bảng `routes`.
- `src/routes/`: chứa các tệp xử lý route (ví dụ `src/routes/devices.js`).
- `src/store/device_store.js`: đọc/ghi dữ liệu thiết bị (`readDevices`, `writeDevices`).
- `src/lib/text.js`: hàm xử lý mã và tên dùng chung (`normalizeCode`, `compareCode`, `sameName`).
- `src/lib/reply.js`: hàm trả JSON chuẩn (`reply`, `replyError`, `readBody`).
- `test/`: chứa các tệp test (`*.test.js`), tự chép dữ liệu ra thư mục tạm khi chạy.
- `scripts/check_names.js`: script kiểm tra tên tệp, route và tên hàm xử lý.
- `data/devices.json`: sổ dữ liệu mượn thiết bị thật của nhóm.

## Quy ước code

- Tên tệp JS viết chữ thường nối bằng dấu gạch dưới, ví dụ `device_store.js` hoặc `devices.test.js` (không dùng `deviceStore.js` hay `device-store.js`).
- Đường dẫn API viết chữ thường nối bằng dấu gạch ngang, ví dụ `/devices/:code/borrow` (không viết hoa giữa chừng).
- Hàm xử lý route đặt tên bắt đầu bằng `on` + việc, ví dụ `onListDevices`, đặt trong `src/routes/` và đăng ký vào bảng `routes` của `src/server.js`.
- Khi xử lý mã hoặc tên thiết bị, gọi sẵn `normalizeCode`, `compareCode`, `sameName` từ `src/lib/text.js`, không tự viết lại.
- Trả kết quả thành công bằng `reply` dạng `{ "ok": true, "data": ... }` và trả lỗi bằng `replyError` dạng `{ "ok": false, "code", "message" }` từ `src/lib/reply.js`.

## Không được làm

- Không sửa tay `data/devices.json` và không để code test ghi vào tệp này vì đây là sổ mượn thiết bị thật của nhóm.
- Không sửa `scripts/check_names.js` để cho qua lỗi vì đây là luật đặt tên chung của nhóm; sai tên thì phải sửa tên.
- Không cài thêm gói npm ngoài vì dự án quy ước chỉ dùng Node thuần không phụ thuộc thư viện ngoài.
- Không tự ý chạy `git add` hay `git commit` thay Nam vì Nam cần tự đọc diff trước khi commit.
