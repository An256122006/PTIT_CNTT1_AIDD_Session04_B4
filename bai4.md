# Bài 4: Không tin lời "đã xong"

Họ tên: Đinh Trọng An
Lớp: PTIT_CNTT1 (ADV-k24)

## Tình huống

Bạn giao cho agent việc: thêm lệnh `next` vào app Todo. Hợp đồng của lệnh:

- `node todo.js next` in việc chưa xong có số nhỏ nhất theo mẫu `Việc tiếp theo: #<số>: <tên việc>`.
- Không còn việc chưa xong thì in `Không còn việc nào chưa xong.` và thoát bình thường (mã 0).
- Chỉ sửa `todo.js`, không thêm tệp khác, không in gì ngoài mẫu trên.

Agent báo lại trong `bao_cao_agent.txt`. Đây là bài tự đọc và tự chạy thử, không cần Antigravity.

## Tệp có sẵn trong thư mục `ban_giao`

| Tệp | Nội dung |
|---|---|
| `bao_cao_agent.txt` | Lời agent báo sau khi làm xong |
| `diff.txt` | Những dòng agent đã đổi trong `todo.js` |
| `ket_qua_lenh.txt` | Kết quả các lệnh đã chạy trên bản agent giao |
| `truoc/todo.js` | `todo.js` trước khi giao (chạy được) |
| `README.md` | Tệp agent tự thêm vào dự án |
| `sau/todo.js` | `todo.js` agent giao (chạy được; xem `../CHAY_THU.md` để biết gõ lệnh gì) |

## Việc cần làm

**Phần A. Đối chiếu với hợp đồng.** Đọc `diff.txt` và `ket_qua_lenh.txt`, lập bảng. Mỗi dòng là một điều thấy. Cột "Bằng chứng" chép dòng cụ thể (một dòng trong diff hoặc một dòng kết quả). Cột "Quyết định" chỉ ghi một trong ba chữ: Giữ, Sửa, Loại bỏ.

| Điều thấy | Bằng chứng | Quyết định | Vì sao |
|---|---|---|---|
| In thêm dòng debug thừa ngoài mẫu hợp đồng | Trong `diff.txt`: `+ console.log('DEBUG open =', open.length);` và trong `ket_qua_lenh.txt`: `DEBUG open = 2`, `DEBUG open = 0` | Loại bỏ | Hợp đồng yêu cầu "không in gì ngoài mẫu trên"; dòng `DEBUG` làm sai định dạng đầu ra |
| Lệnh `next` bị sập khi không còn việc chưa xong | Trong `ket_qua_lenh.txt`: `TypeError: Cannot read properties of undefined (reading 'id')` tại `console.log(\`Việc tiếp theo: #${task.id}: ${task.title}\`);` (chạy thử thực tế trong `sau/` cũng sập với mã thoát 1) | Sửa | Hợp đồng yêu cầu khi không còn việc chưa xong phải in `Không còn việc nào chưa xong.` và thoát mã 0, nhưng `next()` không kiểm tra trường hợp `open` rỗng |
| Agent tự ý thêm tệp `README.md` ngoài phạm vi | Trong `bao_cao_agent.txt`: `- Thêm tệp README.md giải thích cách dùng ba lệnh cũ và lệnh mới.` (và tệp `ban_giao/README.md` tồn tại) | Loại bỏ | Hợp đồng ghi rõ "Chỉ sửa `todo.js`, không thêm tệp khác" |
| Agent thêm hàm phụ `listOpen()` thừa không được dùng | Trong `diff.txt`: `+function listOpen() { const data = load(); return data.tasks.filter(t => !t.done); }` | Loại bỏ | Hàm `listOpen()` không hề được gọi trong `next()` hay bất kỳ chỗ nào khác |
| Lời agent báo "các test đều qua" không có bằng chứng và sai thực tế | Trong `bao_cao_agent.txt`: `- Chạy thử, các test đều qua.` nhưng `ket_qua_lenh.txt` ghi nhận lỗi `TypeError` ở lệnh `node todo.js next` cuối cùng | Sửa | Không thể tin lời báo "đã xong"; phải yêu cầu agent sửa lỗi và chạy lại đầy đủ để chứng minh bằng kết quả thật |
| Phần chọn việc chưa xong có số nhỏ nhất (khi còn việc) và các lệnh cũ `add`, `list`, `done` | Trong `diff.txt`: `+ const open = data.tasks.filter(t => !t.done).sort((a, b) => a.id - b.id);` và trong `ket_qua_lenh.txt`: `Việc tiếp theo: #1: Đặt phòng họp`, `#1 [x] Đặt phòng họp` | Giữ | Chọn đúng việc chưa xong có số nhỏ nhất khi danh sách còn việc và giữ nguyên hành vi của các lệnh cũ |

**Phần B. Kết luận.**

Trả lại bản này cho agent, không nhận vì mã nguồn vi phạm cả phần xử lý ngoại lệ lẫn phạm vi tệp và định dạng đầu ra theo hợp đồng. Câu gửi lại cho agent: "Bản giao chưa đạt hợp đồng: (1) xóa tệp `README.md` và hàm thừa `listOpen()`; (2) xóa dòng `console.log('DEBUG open =', ...)`; (3) trong `next()`, khi không còn việc chưa xong phải in đúng `Không còn việc nào chưa xong.` và thoát mã 0 thay vì sập `TypeError`. Kiểm lại bằng cách chạy `node todo.js add "A"`, `node todo.js next` (chỉ in đúng 1 dòng mẫu), `node todo.js done 1`, rồi `node todo.js next` (in `Không còn việc nào chưa xong.` và mã thoát 0)."

## Tự kiểm trước khi nộp

- [x] Mỗi dòng ở Phần A có bằng chứng chép từ tệp, không viết chung chung.
- [x] Cột Quyết định chỉ có ba chữ Giữ / Sửa / Loại bỏ.
- [x] Kết luận nói rõ nhận hay trả lại.
