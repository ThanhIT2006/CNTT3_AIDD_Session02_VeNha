# Nhật ký giao việc: màn hình việc theo trạng thái

Mỗi lượt gửi yêu cầu cho agent (phần A, B, C) ghi một dòng; cột Lượt đánh số 1, 2, 3... theo thứ tự gửi. Phần D tự làm: ghi một dòng, cột Lượt ghi `-`, cột Chế độ ghi `Không dùng agent`.

| Lượt | Phần | Commit trước khi giao | Chế độ | Tệp agent đổi | Kết quả npm test | Quyết định | Lý do và bằng chứng |
|---|---|---|---|---|---|---|---|
| 1 | A | `8939c65` | Hỏi trước (Manual) | `src/filters.js` | tests 14, pass 7, fail 7 | Giữ | Diff chỉ thêm thân hàm `filterByStatus` ở `src/filters.js`; 3 test phần A và 4 test cũ qua (`tests 14, pass 7, fail 7`); thử `node -e` với `' Done '`, `null`, `123`, `done: 'false'`, `done: 1` đều trả mảng mới đúng thứ tự |
| 2 | B | `8f0e973` | Hỏi trước (Manual) | `src/report.js` | tests 14, pass 9, fail 5 | Giữ | Diff chỉ thêm thân hàm `countOverdueByAssignee` ở `src/report.js`; 2 test phần B, 3 test phần A và 4 test cũ qua (`tests 14, pass 9, fail 5`); thử `node -e` với `00:30` ngày 08/12, múi giờ `TZ=UTC`/`America/New_York`, `now` không hợp lệ, `due` rỗng/`null`, `done: 'false'`, `assignee` thừa khoảng trắng đều đúng |
| 3 | C | `f7c51e6` | Hỏi trước (Manual) | `src/tasks.js` | tests 14, pass 12, fail 2 | Giữ | Diff chỉ thêm thân hàm `renameTask` ở `src/tasks.js`; 3 test phần C và 9 test trước qua (`tests 14, pass 12, fail 2`); thử `node -e` với `'   '`, `123`, `null`, chuỗi 61 ký tự, chuỗi 60 ký tự kèm khoảng trắng hai đầu và mã không tồn tại `T99` đều ném đúng thông báo lỗi và giữ nguyên `tasks` gốc |
| - | D | `d9cdd70` | Không dùng agent | `src/tabs.js` | tests 14, pass 14, fail 0 | Giữ | Tự cài đặt hàm `renderTabs` trong `src/tabs.js`; cả 14 test đều qua (`tests 14, pass 14, fail 0`); thử `node -e` với `'ACTIVE'`, `'  Done  '`, `null`, `123`, `done: 'false'` đều hiển thị đúng số lượng và dấu ngoặc vuông |

## Yêu cầu đã gửi

Chép nguyên văn từng yêu cầu đã gửi cho agent, mỗi lượt một mục `### Lượt n`.

### Lượt 1

Chỉ sửa `src/filters.js` để cài đặt hàm `filterByStatus(tasks, status)`. Quy ước chung: một việc đã xong khi và chỉ khi `done === true`; mọi giá trị khác (`false`, không có `done`, `'false'`, `1`) là chưa xong; không làm thay đổi mảng hoặc từng việc truyền vào. Với `status`: bỏ khoảng trắng hai đầu, không phân biệt hoa thường; `'done'` trả việc đã xong, `'active'` trả việc chưa xong, `'all'` hoặc mọi giá trị khác (kể cả không truyền, `null`, số) trả mọi việc, không báo lỗi. Luôn trả một mảng mới giữ nguyên thứ tự và giữ nguyên các hàm `todayLocal`, `overdue` đang có.

### Lượt 2

Chỉ sửa `src/report.js` để cài đặt hàm `countOverdueByAssignee(tasks, now)`. Trả về đối tượng đếm số việc quá hạn theo người phụ trách tại thời điểm `now` (chỉ gồm người có ít nhất 1 việc quá hạn; không có ai trả `{}`). Việc quá hạn là việc chưa xong (`done !== true`) và có `due` dạng `YYYY-MM-DD` trước ngày của `now` theo giờ máy (đúng ngày hôm nay chưa quá hạn; bỏ qua hạn `null`, chuỗi rỗng hoặc thiếu `due`). Tên người bỏ khoảng trắng hai đầu; rỗng, `null` hoặc thiếu thì ghi `'Chưa giao'`. Nếu `now` không phải `Date` hợp lệ thì ném `Error('Thời điểm không hợp lệ')`. Đảm bảo đúng ở mọi múi giờ của máy.

### Lượt 3

Chỉ sửa `src/tasks.js` để cài đặt hàm `renameTask(list, id, newTitle)` và giữ nguyên `tasks`, `markDone`. Trả về mảng mới với việc có mã `id` mang tiêu đề mới đã bỏ khoảng trắng hai đầu, giữ nguyên các trường khác và không sửa danh sách hay việc gốc. Nếu `newTitle` không phải chuỗi hoặc rỗng sau khi trim thì ném `Error('Tiêu đề phải là chuỗi khác rỗng')`; nếu dài hơn 60 ký tự sau khi trim thì ném `Error('Tiêu đề tối đa 60 ký tự')`; nếu không tìm thấy `id` thì ném `Error('Không có việc ' + id)`.
