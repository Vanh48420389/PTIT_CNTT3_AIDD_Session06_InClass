# Quy ước dự án `device-api`

## Lệnh
- `npm start`: chạy API tại cổng 3000 (`http://localhost:3000/devices`).
- `npm test`: chạy toàn bộ kiểm thử tự động trong thư mục `test/`.
- `npm run check`: chạy lệnh kiểm đầy đủ của nhóm (chạy test và kiểm tên bằng `scripts/check_names.js`, thay cho `npm run all` đã bỏ).

## Cấu trúc thư mục
- `src/server.js`: khởi tạo máy chủ HTTP và khai báo bảng `routes`.
- `src/routes/devices.js`: các hàm xử lý route thiết bị (`onListDevices`, `onGetDevice`, `onBorrowDevice`, `onReturnDevice`).
- `src/store/device_store.js`: đọc và ghi dữ liệu thiết bị.
- `src/lib/text.js`: hàm dùng chung `normalizeCode`, `compareCode`, `sameName`.
- `src/lib/reply.js`: hàm trả JSON `reply`, `replyError` và `readBody`.
- `data/devices.json`: sổ mượn thiết bị thật của nhóm.
- `scripts/check_names.js`: script kiểm tra quy ước đặt tên tệp, route và hàm xử lý.
- `test/devices.test.js`, `test/text.test.js`, `test/start_server.js`: bộ test dùng thư mục tạm.

## Quy ước code
- Tên tệp mã nguồn và tệp test viết chữ thường, nối bằng dấu gạch dưới (`_`), ví dụ `device_store.js`, `devices.test.js` (không dùng camelCase hay dấu `-`).
- Đường dẫn route API viết chữ thường, nối bằng dấu gạch ngang (`-`), ví dụ `/devices/:code/borrow` (không viết hoa giữa chừng).
- Tên hàm xử lý route bắt đầu bằng `on` cộng tên việc, ví dụ `onListDevices`, `onGetDevice`, và khai báo trong bảng `routes` ở `src/server.js` (route cố định đặt trước route có `:code`).
- Chuẩn hóa mã thiết bị, xếp mã và so sánh tên người bắt buộc dùng hàm có sẵn `normalizeCode`, `compareCode`, `sameName` trong `src/lib/text.js`, không viết hàm mới trùng chức năng.
- Mọi route trả JSON bằng `reply` (dạng `{"ok": true, "data": ...}`) và trả lỗi bằng `replyError` (dạng `{"ok": false, "code": "...", "message": "..."}`) trong `src/lib/reply.js`.

## Không được làm
- Không sửa tay `data/devices.json` và không để code test ghi vào tệp này (vì đây là sổ mượn thật của nhóm; test phải dùng bản sao ở thư mục tạm).
- Không sửa `scripts/check_names.js` để vượt qua kiểm tra (vì đây là luật chung của nhóm; sai tên phải sửa lại tên trong mã).
- Không cài thêm gói npm bên ngoài (vì dự án chỉ dùng mô-đun chuẩn của Node).
- Không tự chạy `git commit` thay người quản lý repo (vì Nam cần đọc diff và duyệt trước khi commit).
