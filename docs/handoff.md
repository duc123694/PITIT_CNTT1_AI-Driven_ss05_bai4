# Bàn giao tính năng Đổi phòng (Hội thoại 1 → Hội thoại 2)

## 1. Bối cảnh & Mục tiêu
- **Bối cảnh:** Phòng Mai sắp sửa máy chiếu, nhiều người cần chuyển lịch đặt phòng sang phòng khác nhưng **giữ nguyên ngày và khung giờ**.
- **Hiện trạng ban đầu:** `starter-booking-app` mới chỉ có chức năng `Đổi giờ` (`PATCH /api/bookings/:id/reschedule`) và `Hủy lịch` (`PATCH /api/bookings/:id/cancel`) trong màn hình **Lịch của tôi**.
- **Phạm vi Hội thoại 1:** Đề xuất và dựng sẵn giao diện `Đổi phòng`, **chưa nối API / chưa lưu dữ liệu**.
- **Phạm vi Hội thoại 2:** Đọc bản bàn giao này, hoàn thiện API + nối lưu trên giao diện theo đúng quy tắc nghiệp vụ bên dưới, và kiểm thử đầy đủ **trường hợp thành công** lẫn **trường hợp trùng lịch** (kèm dữ liệu chứng minh).

---

## 2. Quy tắc nghiệp vụ (Bắt buộc — Mục 3)
1. **Đổi phòng không sửa dòng cũ:** Phải đánh dấu hủy dòng lịch cũ (`cancelled_at = new Date().toISOString()`) và **tạo dòng lịch mới** (`INSERT INTO bookings ...`) giữ nguyên `owner`, `title`, `date`, `start_time`, `end_time`, chỉ thay `room_id` sang phòng đích. Thực hiện trong một SQLite transaction (`BEGIN` / `COMMIT` / `ROLLBACK`), tương tự cách `PATCH /api/bookings/:id/reschedule` trong `server/index.js` đang làm.
2. **Kiểm tra trùng lịch ở phòng đích:** Nếu phòng đích đã có lịch chưa hủy (`cancelled_at IS NULL`) giao nhau về thời gian trong cùng ngày (`room_id = ? AND date = ? AND cancelled_at IS NULL AND start_time < ? AND end_time > ?`), phải trả lỗi `409 Conflict` (ví dụ: `{error: 'Phòng đã có người đặt trong giờ này'}`) và **giữ nguyên lịch cũ** (không cập nhật `cancelled_at`, không thêm dòng mới).
3. **Kiểm tra dữ liệu đầu vào:**
   - Lịch gốc (`id`) phải tồn tại và chưa bị hủy (`cancelled_at IS NULL`); nếu không trả `404`.
   - `roomId` đích phải hợp lệ, tồn tại trong bảng `rooms`, và khác `existing.room_id`; nếu không trả `400`.

---

## 3. Đã xong (và đã thử gì)

### Giao diện đã dựng (chưa lưu)
- **`src/MyBookings.jsx`**:
  - Tải song song `GET /api/bookings?owner=Nam` và `GET /api/rooms` khi mở màn hình **Lịch của tôi**.
  - Thêm nút **`Đổi phòng`** (`btn-secondary`) bên cạnh `Đổi giờ` và `Hủy lịch` trên mỗi thẻ lịch (`.booking-actions`).
  - Khi bấm `Đổi phòng`, mở form inline `.booking-edit-form` ngay dưới thẻ lịch (tự động đóng form `Đổi giờ` hoặc xác nhận `Hủy lịch` nếu đang mở trên thẻ khác):
    - Hiển thị tóm tắt ngày/giờ được giữ nguyên và phòng hiện tại (`.booking-change-room-meta`).
    - Dropdown **`Phòng mới`** lọc bỏ phòng hiện tại (`rooms.filter((room) => room.id !== booking.roomId)`), hiển thị tên phòng kèm sức chứa (ví dụ: `Phòng Sen (6 người)`, `Phòng Trúc (10 người)`).
    - Có sẵn vùng hiển thị lỗi (`roomChangeError`, class `.booking-edit-error`) để nối lỗi từ API ở Hội thoại 2.
    - Nút **`Lưu phòng`** (`btn-primary`) hiện gắn với `handleRoomChangePreview`: **không gọi API, không sửa state `bookings`, không ghi DB**, chỉ hiển thị thông báo tạm `roomChangeNotice` xác nhận đã chọn phòng (chưa lưu).
    - Nút **`Đóng`** đóng form inline và hiện lại nhóm nút thao tác.
- **`src/styles.css`**:
  - Bổ sung `flex-wrap: wrap` cho `.booking-actions`.
  - Thêm style `.booking-change-room-meta` và `.booking-edit-notice` đồng bộ với form `Đổi giờ`.
- **Backend (`server/index.js`, `server/db.js`)**: Chưa chỉnh sửa (giữ nguyên đúng yêu cầu chưa lưu).

### Đã thử gì
1. **Cài dependencies & build production:**
   - Chạy `npm install` và `npm run build` → Thành công (`dist/assets/index-*.js` và `index-*.css` build trong `887ms`, không lỗi cú pháp/import).
2. **Kiểm tra server API & Vite dev proxy:**
   - Khởi chạy đồng thời `npm run server` (port `5191`) và `npm run dev` (port `5190`).
   - Gọi `GET http://localhost:5190` → HTTP `200`.
   - Gọi `GET http://localhost:5190/api/rooms` → HTTP `200`, trả đúng 3 phòng (`Phòng Sen`, `Phòng Trúc`, `Phòng Mai`).
   - Gọi `GET http://localhost:5190/api/bookings?owner=Nam` → HTTP `200`, trả đúng 2 lịch của Nam (`id=1` Phòng Sen, `id=2` Phòng Mai).
3. **Kiểm tra dữ liệu DB chưa bị thay đổi:**
   - Chạy `npm run show:bookings` → Xác nhận DB `server/data.db` vẫn còn nguyên 3 dòng seed ban đầu, chưa có dòng nào bị hủy hay tạo mới:
     - `id=1`: `room_id=1` (Phòng Sen), `owner='Nam'`, `title='Họp nhóm tuần'`, `2026-12-14`, `09:00–10:00`, `cancelled_at=null`
     - `id=2`: `room_id=3` (Phòng Mai), `owner='Nam'`, `title='Demo cho khách'`, `2026-12-15`, `14:00–15:30`, `cancelled_at=null`
     - `id=3`: `room_id=2` (Phòng Trúc), `owner='Hà'`, `title='Phỏng vấn'`, `2026-12-14`, `13:30–14:30`, `cancelled_at=null`
4. **Lưu ý về kiểm thử trình duyệt tự động:**
   - Khi thử mở browser automation tới `http://localhost:5190`, Chrome trên máy chưa bật remote debugging (`DevToolsActivePort` không tồn tại) nên chưa chạy click tự động trên Chrome; toàn bộ logic state, filter phòng, và đóng/mở mutual exclusion đã được rà soát kỹ trong `src/MyBookings.jsx` và build sạch.

---

## 4. Việc cần làm tiếp ở Hội thoại 2

### Bước 1 — Backend (`server/index.js`)
- Thêm route `PATCH /api/bookings/:id/change-room` (hoặc tên tương đương, thống nhất với frontend):
  - Parse JSON body `{ roomId }`, ép kiểu số nguyên dương `Number(roomId)`.
  - Kiểm tra `roomId` hợp lệ và tồn tại trong bảng `rooms` (`SELECT id FROM rooms WHERE id = ?`).
  - Tìm booking gốc còn hiệu lực: `SELECT id, room_id, owner, title, date, start_time, end_time FROM bookings WHERE id = ? AND cancelled_at IS NULL` → không thấy trả `404`.
  - Nếu `targetRoomId === existing.room_id` → trả `400` (`{error: 'Vui lòng chọn phòng khác phòng hiện tại'}`).
  - Kiểm tra trùng giờ tại phòng đích:
    ```sql
    SELECT id FROM bookings
    WHERE room_id = ? AND date = ? AND cancelled_at IS NULL
      AND start_time < ? AND end_time > ?
    ```
    với tham số `(targetRoomId, existing.date, existing.end_time, existing.start_time)`. Nếu có → trả `409` (`{error: 'Phòng đã có người đặt trong giờ này'}`).
  - Mở transaction `BEGIN`:
    1. `UPDATE bookings SET cancelled_at = ? WHERE id = ? AND cancelled_at IS NULL`
    2. `INSERT INTO bookings (room_id, owner, title, date, start_time, end_time) VALUES (?, ?, ?, ?, ?, ?)` với `room_id = targetRoomId`, giữ nguyên `owner, title, date, start_time, end_time`.
    3. `COMMIT` (nếu lỗi thì `ROLLBACK`).
  - Query lại bản ghi mới bằng `BOOKING_SELECT` theo `newId` và trả `200` `{ok: true, booking}`.

### Bước 2 — Frontend (`src/MyBookings.jsx`)
- Thêm state `savingRoomId` (tương tự `savingId` của `Đổi giờ`) để disable nút `Lưu phòng` và `Đóng` khi đang gọi API.
- Thay `handleRoomChangePreview` bằng `saveRoomChange(event, id)` gọi `PATCH /api/bookings/${id}/change-room` với body `{roomId: Number(targetRoomId)}`:
  - Nếu `!response.ok`: hiển thị `result.error || 'Không thể đổi phòng'` vào `roomChangeError` (giữ form mở để người dùng chọn phòng khác).
  - Nếu thành công: cập nhật `bookings` bằng cách thay thế item có `item.id === id` bằng `result.booking` (giữ sắp xếp theo `date`, `startTime`), sau đó đóng form (`cancelChangingRoom()`).
- Có thể bỏ `roomChangeNotice` (vì chỉ là placeholder ở Hội thoại 1).

### Bước 3 — Kiểm thử bắt buộc (kèm dữ liệu)
Cần chạy cả server + kiểm chứng dữ liệu bằng `npm run show:bookings` (và API/UI) cho **2 trường hợp**:
1. **Trường hợp thành công:**
   - Ví dụ dùng lịch `id=2` (`Nam`, `Demo cho khách`, `Phòng Mai` `room_id=3`, `2026-12-15`, `14:00–15:30`) đổi sang `Phòng Trúc` (`room_id=2`).
   - Kết quả mong đợi: API trả `200` với `booking` mới (`roomId=2`, `roomName='Phòng Trúc'`, giữ nguyên `2026-12-15` `14:00–15:30`); trong `npm run show:bookings`, dòng cũ `id=2` có `cancelled_at` khác `null`, và xuất hiện dòng mới `id=4` với `room_id=2`, `cancelled_at=null`.
2. **Trường hợp trùng phòng/giờ:**
   - Tạo trước một lịch cản ở phòng đích trùng khung giờ (ví dụ: `POST /api/bookings` đặt `Phòng Sen` `room_id=1` ngày `2026-12-15` `14:30–15:00` cho `Hà`), sau đó thử đổi lịch `Demo cho khách` (ngày `2026-12-15` `14:00–15:30`) sang `Phòng Sen` (`room_id=1`).
   - Kết quả mong đợi: API trả `409` (`Phòng đã có người đặt trong giờ này`), UI báo lỗi đỏ ngay trong form, và trong `npm run show:bookings` lịch cũ vẫn còn nguyên (`cancelled_at=null`), không có dòng mới nào được tạo thêm.

---

## 5. Lệnh chạy nhanh
```powershell
npm run server         # Chạy API tại http://localhost:5191
npm run dev            # Chạy Vite frontend tại http://localhost:5190 (proxy /api -> 5191)
npm run build          # Kiểm tra build production
npm run show:bookings  # In toàn bộ bảng bookings trong server/data.db
```
