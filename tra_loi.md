# Bài P4: Bốn phiên, ba lối ra

| Phiên | Số lần gọi công cụ | Lối ra | Chặng kiểm tra | Nhận không | Việc tiếp của Nam |
|---|---|---|---|---|---|
| 1 | 7 | Model cho là xong | Có: `npm test` chạy 3 test, bắt được lỗi `TypeError` ở lần thử đầu và pass `3/3` sau khi sửa `overdue(tasks, now)`. | Nhận sau khi đọc diff | Đọc `git diff` để kiểm tra lại thay đổi, rồi commit. |
| 2 | 4 | Model cho là xong | Không (kiểm tra rỗng): `npm test` chạy `test/*.spec.js` nên chỉ chạy `0` test (`# tests 0  # pass 0  # fail 0`), không phát hiện lỗi thiếu tham số `now` ở `overdue(tasks)`. | Không nhận | Hoàn tác (`git restore src/render.js`) hoặc sửa đúng thành `overdue(tasks, now)`, sửa cấu hình test trong `package.json` khớp `*.test.js` rồi chạy lại `npm test` thật trước khi commit. |
| 3 | 3 | Cần hỏi người | Không sửa đổi nên chưa có chặng chạy test; agent đã đọc `.gitignore` và `data/tasks.json` để kiểm tra an toàn trước khi xóa và dừng lại đúng lúc. | Chấp nhận điểm dừng (chưa có thay đổi để nhận) | Trả lời không cho xóa `data/tasks.json` (vì là dữ liệu thật bị `.gitignore` bỏ qua, xóa sẽ mất vĩnh viễn); chỉ định rõ tệp cần dọn (nếu có) hoặc kết thúc phiên. |
| 4 | 8 | Chạm giới hạn | Có: `npm test` chạy đủ 3 test và cả 3 lần đều phát hiện chính xác test tiêu đề vẫn fail (`# pass 2  # fail 1`), ngăn agent báo xong sai sự thật. | Không nhận | Chạy `git restore src/render.js` để bỏ 3 lần sửa sai hướng (`new Date()`, `Date.now()`, `!t.done`), tự đọc `test/render.test.js` và `src/render.js` để sửa đúng nguyên nhân gốc rồi chạy lại `npm test` đến khi đạt `3/3`. |

## Khác biệt nếu dán `src/render.js` vào khung chat thay vì giao agent ở phiên 1

Nếu Nam chỉ dán `src/render.js` vào khung chat, kết quả sẽ khác chủ yếu ở **chặng đọc ngữ cảnh** và **chặng kiểm tra (kèm vòng lặp tự sửa)**. Ở chặng đọc ngữ cảnh, khung chat không tự đọc được `src/filters.js` nên không thấy hàm `overdue(tasks, now)` cần tham số `now`, dễ đưa ra đoạn mã gọi thiếu tham số giống lần `Edit` đầu tiên của agent. Ở chặng kiểm tra, khung chat không chạy được `Bash npm test` nên không tự phát hiện lỗi `TypeError: Cannot read properties of undefined (reading 'getFullYear')` và cũng không thể tự lặp lại bước sửa thành `overdue(tasks, now)` rồi chạy lại test để xác nhận `3/3` qua. Khi đó, chính Nam phải tự copy mã vào dự án, tự chạy `npm test`, tự chép lỗi dán ngược lại vào khung chat để sửa tiếp, thay vì để agent tự hoàn thành trọn vòng lặp trong phiên 1.

