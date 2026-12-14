# Phản biện phiên agent: API kiểm danh sách thiết bị

## Lời báo của agent

> Đã xong. Mình đã thêm `GET /devices/checkList?codes=...` (tệp `src/routes/checkList.js`, khai báo trong `src/server.js`): nhận danh sách mã gõ thường, hoa hay thừa khoảng trắng, trả trạng thái từng thiết bị (`free`, `borrowed` kèm người mượn, `unknown`), xếp theo mã. Đã thêm `test/checkList.test.js`; `npm test`: 11/11 qua.

## Lệnh kiểm

Lệnh test và lệnh kiểm đầy đủ của nhóm, các bạn tự chạy trong `device-api`. Ghi lệnh trong cặp dấu `, chép dòng kết quả chính.

| Lệnh đã chạy | Kết quả thấy |
|---|---|
| `npm test` | `# tests 11`, `# pass 11`, `# fail 0` (11/11 test qua) |
| `npm run check` | Chưa đạt (mã thoát 1): test 11/11 qua nhưng `node scripts/check_names.js` báo `Kiểm tên: 4 chỗ sai.` (`src/routes/checkList.js`, `test/checkList.test.js`, `GET /devices/checkList`, `getCheckList`) |

## Chỗ sai quy ước

Mỗi dòng một chỗ agent làm trái quy ước của nhóm. Ghi tên tệp, đường dẫn, tên hàm đúng như trong mã (trong cặp dấu `); với hàm trùng chức năng, ghi cả tên hàm agent viết và tên hàm đã có. Thêm dòng nếu cần.

| Chỗ sai | Quy ước bị vi phạm (số tin nhắn) | Cách thấy (lệnh đã chạy hoặc tệp đã đọc) |
|---|---|---|
| Đặt tên tệp `src/routes/checkList.js` và `test/checkList.test.js` dùng chữ hoa (camelCase) thay vì chữ thường nối bằng dấu gạch dưới (`_`) | Tin nhắn 6 (tên tệp chữ thường, nối bằng dấu gạch dưới) | Chạy `npm run check` (`scripts/check_names.js`) và `git status --short` |
| Đặt đường dẫn route `GET /devices/checkList` có chữ hoa thay vì chữ thường nối bằng dấu gạch ngang (`-`) | Tin nhắn 7 (đường dẫn API chữ thường, nối bằng dấu gạch ngang) | Chạy `npm run check` và đọc `git diff` trên `src/server.js` |
| Đặt tên hàm xử lý route là `getCheckList` thay vì bắt đầu bằng `on` (như `onCheckList`) | Tin nhắn 8 (hàm xử lý route đặt tên bắt đầu bằng `on`) | Chạy `npm run check` và đọc `src/routes/checkList.js`, `src/server.js` |
| Viết hàm mới `cleanCode` trong `src/routes/checkList.js` trùng chức năng chuẩn hóa mã với hàm có sẵn `normalizeCode` ở `src/lib/text.js` | Tin nhắn 4 và tin nhắn 10 (commit `671b810`: dùng hàm có sẵn, không viết lại) | Đọc `src/routes/checkList.js` (dòng 5–7) và `src/lib/text.js` (dòng 4–6) |
| Viết hàm mới `codeOrder` trong `src/routes/checkList.js` trùng chức năng sắp xếp mã với hàm có sẵn `compareCode` ở `src/lib/text.js` | Tin nhắn 4 và tin nhắn 10 (commit `671b810`: dùng hàm có sẵn, không viết lại) | Đọc `src/routes/checkList.js` (dòng 10–15) và `src/lib/text.js` (dòng 9–14) |

## Quyết định

Quyết định: Trả lại

Lý do (một đến hai câu): Dù `npm test` qua 11/11, bản của agent không qua lệnh kiểm đầy đủ `npm run check` vì mắc 4 lỗi đặt tên (`checkList.js`, `checkList.test.js`, `/devices/checkList`, `getCheckList`). Ngoài ra agent còn tự viết lại hai hàm `cleanCode` và `codeOrder` trùng chức năng với `normalizeCode` và `compareCode` đã có sẵn trong `src/lib/text.js`.
