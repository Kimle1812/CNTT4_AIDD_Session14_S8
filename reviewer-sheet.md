# Phiếu Review PR: Thêm tìm kiếm khách hàng `GET /customers?q=...`

**Phạm vi xem xét**: diff `94f57b18bdf4a514fa426a091313d5a00ab78216..9d9d8c3ee00abc27cb32e97a7e27f8192aa33e3a` (`src/routes/customers.js`, `src/server.js`, `test/find-customer.test.js`), đối chiếu với `AGENTS.md`, `src/utils/phone.js`, `src/utils/http.js`, `src/server.js`, `data/sample-data.json` và yêu cầu của chị Ba.

---

## Critical

### 1. Lỗ hổng SQL Injection do nối trực tiếp chuỗi người dùng vào câu SQL
- **Tệp:dòng**: `src/routes/customers.js:23-25`
- **Sai gì**: Nối trực tiếp giá trị `q` và `phone` từ query string vào chuỗi câu lệnh SQL:
  `"SELECT id, name, phone, member FROM customers WHERE name LIKE '%" + q + "%' OR phone LIKE '%" + phone + "%' ORDER BY id"`.
- **Vì sao**:
  1. Tạo lỗ hổng bảo mật nghiêm trọng (SQL Injection): kẻ tấn công có thể chèn dấu nháy đơn `'` để phá cấu trúc truy vấn, đọc toàn bộ bảng `customers` hoặc dùng `UNION SELECT` để trích xuất dữ liệu từ bảng khác (ví dụ bảng `settings` chứa `counter_pin_code`).
  2. Vi phạm trực tiếp quy ước trong `AGENTS.md` (dòng 20): *"Câu SQL luôn dùng tham số `?` của node:sqlite ...; không nối chuỗi người gõ vào câu SQL"*.
- **Cách sửa**: Dùng câu SQL tham số hóa với `?` của `node:sqlite` (kết hợp escape ký tự wildcard `LIKE` với `ESCAPE '\\'`), ví dụ:
  ```js
  const rows = db.prepare(
    "SELECT id, name, phone, member FROM customers WHERE name LIKE ? ESCAPE '\\' OR phone LIKE ? ESCAPE '\\' ORDER BY id"
  ).all(`%${escapeLike(q)}%`, `%${escapeLike(phone)}%`);
  ```
  *(Lưu ý tách riêng nhánh `phone` khi có chữ số như nêu ở mục Important bên dưới).*
- **Cách tái hiện**:
  - Gửi `GET /customers?q=%27%20OR%201%3D1%20--` -> trả về `200` cùng toàn bộ 8 khách hàng.
  - Hoặc gửi `GET /customers?q=%27%20UNION%20SELECT%201%2C%20setting_key%2C%20setting_value%2C%200%20FROM%20settings%20--` -> trả về `200` kèm dữ liệu bảng `settings`.

### 2. Nuốt mọi lỗi DB/SQL trong `try/catch` và trả về `200 []`
- **Tệp:dòng**: `src/routes/customers.js:22-29`
- **Sai gì**: Bọc khối truy vấn database trong `try { ... } catch (e) { sendJson(res, 200, []); }`.
- **Vì sao**:
  1. Trái trực tiếp quy ước `AGENTS.md` (dòng 21): *"không nuốt lỗi: không để `catch` rỗng, không đổi lỗi thành mảng rỗng hay `null`; lỗi không lường trước thì để `src/server.js` ghi log và trả 500"*.
  2. Che giấu hoàn toàn lỗi hệ thống (DB hỏng/đã đóng, sai schema) và lỗi cú pháp SQL (như `q` chứa `'`). Ở quầy thu ngân, việc trả về `200 []` khi hệ thống lỗi khiến nhân viên tưởng khách chưa tồn tại và tạo khách mới bị trùng, đi ngược mục tiêu bài toán.
- **Cách sửa**: Xóa hoàn toàn khối `try / catch`, để ngoại lệ tự nổi lên cho lớp bọc chung trong `src/server.js:22-28` ghi log `[lỗi]` và trả `500 SERVER_ERROR`.
- **Cách tái hiện**:
  - Với mã hiện tại: gửi `GET /customers?q=O%27Brien` -> truy vấn SQL ném lỗi cú pháp vì dấu `'`, nhưng API trả về `200 []` thay vì `500`.
  - Hoặc trong test đóng DB trước khi gọi: `app.db.close(); await app.call('GET', '/customers?q=Lan')` -> vẫn nhận `200 []` thay vì `500 SERVER_ERROR`.

---

## Important

### 1. Không hỗ trợ tìm số điện thoại dạng `+84` / `84` và viết trùng hàm chuẩn hóa SĐT
- **Tệp:dòng**: `src/routes/customers.js:12-15,21`
- **Sai gì**: Tự định nghĩa hàm `normalizePhoneNumber(s)` chỉ xóa `[\s.-]` mà không chuyển đầu `+84` hoặc `84` sang `0`, đồng thời bỏ qua hàm `normalizePhone()` đã có sẵn tại `src/utils/phone.js`.
- **Vì sao**:
  1. Sai yêu cầu nghiệp vụ của chị Ba: *"Khách hay đọc số kiểu +84 hoặc có dấu chấm."* Trong DB (`data/sample-data.json` và `src/routes/orders.js:24-29`), số điện thoại đều được lưu chuẩn hóa dạng `0xxxxxxxxx`. Vì `normalizePhoneNumber('+84 900 000 101')` trả về `'+84900000101'`, biểu thức `phone LIKE '%+84900000101%'` không khớp với `'0900000101'`.
  2. Trái quy ước `AGENTS.md` (dòng 23): *"Số điện thoại chuẩn hóa bằng `normalizePhone()`; ... trước khi viết hàm mới, tìm trong `src/utils/` xem đã có chưa"*.
- **Cách sửa**:
  - Xóa `normalizePhoneNumber` và import `normalizePhone` từ `../utils/phone`.
  - Gọi `normalizePhone(q)` trước cho trường hợp nhập đủ số (sẽ tự đổi `+84` / `84` và bỏ `[\s.-]`).
  - Vì `normalizePhone()` trả `null` với số ngắn/một phần (và không nên sửa `normalizePhone()` vì `test/phone.test.js:8` yêu cầu `normalizePhone('12345') === null`), khi `normalizePhone(q)` là `null`, chuẩn hóa phần tìm kiếm một phần bằng cách bỏ `[\s.-]` và nếu bắt đầu bằng `+84` thì thay `+84` thành `0` (hoặc với chuỗi `84...` đủ dài/hợp lý), chỉ giữ khi phần còn lại là chữ số (`\d+`).
- **Cách tái hiện**:
  - Gửi `GET /customers?q=%2B84%20900%20000%20101` hoặc `GET /customers?q=%2B84900000101` hoặc `GET /customers?q=%2B84%20900.000` -> trả về `200 []` thay vì trả về khách id `1` (`Nguyễn Thị Lan`, `0900000101`).

### 2. Truy vấn `phone LIKE '%%'` khi `q` toàn dấu phân cách và chưa escape wildcard `LIKE` (`%`, `_`)
- **Tệp:dòng**: `src/routes/customers.js:21,24`
- **Sai gì**:
  1. Khi `q` chỉ gồm các ký tự bị `normalizePhoneNumber` xóa (như `.`, `-`, `...`, `---`), `q.trim()` khác rỗng nhưng `phone` trở thành chuỗi rỗng `""`, dẫn đến `phone LIKE '%%'` khớp với **mọi** dòng trong bảng `customers`.
  2. Ký tự đặc biệt của toán tử `LIKE` trong SQL là `%` và `_` trong `q` không được escape, nên `q=%` hoặc `q=_` cũng làm khớp toàn bộ hoặc sai lệch tập khách hàng.
- **Vì sao**: Người dùng gõ nhầm dấu chấm/gạch hoặc ký tự `%` sẽ làm API trả về toàn bộ danh sách khách hàng của tiệm, gây rò rỉ dữ liệu và nhiễu kết quả ở quầy.
- **Cách sửa**:
  - Viết hàm escape cho `LIKE`: `s.replace(/[\\%_]/g, '\\$&')` dùng cùng `ESCAPE '\\'`.
  - Chỉ thêm mệnh đề `OR phone LIKE ? ESCAPE '\\'` khi chuỗi số điện thoại sau chuẩn hóa không rỗng và chứa chữ số (ví dụ `/^\d+$/.test(phonePart)`). Nếu không có chữ số thì chỉ truy vấn theo `name LIKE ? ESCAPE '\\'`.
- **Cách tái hiện**:
  - Gửi `GET /customers?q=...` hoặc `GET /customers?q=---` -> trả về `200` với toàn bộ 8 khách hàng.
  - Gửi `GET /customers?q=%25` (tức `q=%`) -> trả về `200` với toàn bộ 8 khách hàng.

### 3. Thiếu nhiều ca kiểm thử quan trọng cho yêu cầu nghiệp vụ và an toàn
- **Tệp:dòng**: `test/find-customer.test.js:1-26`
- **Sai gì**: Tệp test mới chỉ có 3 test cơ bản (tên chính xác chữ `Lan`, SĐT đủ 10 số `0900000103`, không có `q`), bỏ sót hàng loạt kịch bản theo yêu cầu và quy ước.
- **Vì sao**: Chính vì thiếu test cho `+84`, tìm một phần SĐT, ký tự đặc biệt và lỗi DB nên các lỗi nghiêm trọng ở trên đã lọt qua.
- **Cách sửa**: Bổ sung các test case trong `test/find-customer.test.js`:
  1. Tìm theo vài số cuối/đầu của SĐT (ví dụ `q=0103`, `q=0900`).
  2. Tìm SĐT dạng `+84`, `84` và có dấu chấm/dấu cách/dấu gạch (ví dụ `+84 900 000 101`, `0900.000.101`, `+84 900.000`).
  3. Tìm không khớp khách nào (`q=KhôngTồnTại` -> `200 []`).
  4. `q` rỗng hoặc toàn khoảng trắng (`?q=`, `?q=%20%20`) trả `400` với `error.code === 'MISSING_QUERY'`.
  5. Đầu vào chứa ký tự đặc biệt SQL/`LIKE` (`' OR 1=1 --`, `O'Brien`, `%`, `...`) không gây lỗi và không trả toàn bộ danh sách.
  6. Lỗi DB (ví dụ sau khi `app.db.close()`) trả `500 SERVER_ERROR` thay vì nuốt thành `200 []`.
- **Cách tái hiện**: Đọc `test/find-customer.test.js:1-26`; hiện không có test nào gọi `+84`, số ngắn một phần, `0900.000.101`, hay ký tự `'`, `%`, `...`.

---

## Minor

### 1. Tìm tên tiếng Việt có chữ `Đ`/`đ` hoặc chữ cái Unicode hoa/thường có thể bị trượt
- **Tệp:dòng**: `src/routes/customers.js:24`
- **Sai gì**: Dựa vào `name LIKE ?` mặc định của SQLite để tìm theo tên không phân biệt hoa/thường.
- **Vì sao**: Toán tử `LIKE` mặc định trong SQLite chỉ không phân biệt hoa/thường với bảng chữ cái ASCII (`A-Z`), không gập được các chữ cái Unicode tiếng Việt như `Đ`/`đ`, `Ă`/`ă`, `Â`/`â`, `Ê`/`ê`, `Ô`/`ô`, `Ơ`/`ơ`, `Ư`/`ư`. Ví dụ trong `data/sample-data.json` có `"Phạm Văn Đức"` và `"Đặng Quốc Bảo"`; nếu nhân viên gõ chữ thường `đặng` hoặc `đức`, câu SQL `LIKE '%đặng%'` sẽ không tìm thấy khách.
- **Cách sửa**: Lọc theo tên bằng JS sau khi chuẩn hóa chữ thường tiếng Việt (`name.toLocaleLowerCase('vi')` hoặc `toLowerCase()`), hoặc lưu/so khớp theo chuỗi đã lower-case trong truy vấn (với quy mô bảng khách hàng tiệm giặt hoặc đăng ký hàm/so khớp Unicode phù hợp).
- **Cách tái hiện**: Gửi `GET /customers?q=%C4%91%E1%BA%B7ng` (`q=đặng`) hoặc `GET /customers?q=%C4%91%E1%BB%A9c` (`q=đức`) -> trả về `200 []` dù có khách `"Đặng Quốc Bảo"` (id 6) và `"Phạm Văn Đức"` (id 4).

### 2. Chạy điều kiện `phone LIKE` cả khi `q` không chứa chữ số và assertion trong test còn lỏng
- **Tệp:dòng**: `src/routes/customers.js:21,24` và `test/find-customer.test.js:18,25`
- **Sai gì**:
  - Ở `src/routes/customers.js:21,24`: Khi `q = 'Lan'`, code vẫn tạo `phone = 'Lan'` và chạy `OR phone LIKE '%Lan%'` một cách dư thừa.
  - Ở `test/find-customer.test.js:18`: Chỉ kiểm `assert.equal(r.body[0].name, 'Lê Thị Hoa')`, không kiểm `r.body.length === 1` hay cấu trúc object trả về.
  - Ở `test/find-customer.test.js:25`: Chỉ kiểm `assert.equal(r.status, 400)`, không kiểm `r.body.error.code === 'MISSING_QUERY'`.
- **Vì sao**: Làm test kém chặt chẽ (không phát hiện nếu endpoint trả thừa bản ghi hoặc sai mã lỗi theo chuẩn `sendError`) và câu truy vấn có nhánh so khớp vô nghĩa khi tìm theo tên.
- **Cách sửa**: Chỉ ghép điều kiện `phone LIKE` khi phần số trích xuất được là chữ số thực sự; trong test kiểm tra đầy đủ `r.body.length`, các trường JSON trả về (`id`, `name`, `phone`, `member`) và `r.body.error.code`.
- **Cách tái hiện**: Xem `test/find-customer.test.js:18` và `test/find-customer.test.js:25`; nếu `handleFindCustomer` trả về 8 khách với phần tử đầu là `'Lê Thị Hoa'` hoặc trả mã lỗi khác `'MISSING_QUERY'`, cả hai test này vẫn qua.

---

**Ready to merge?**: **No** — PR tồn tại lỗ hổng bảo mật nghiêm trọng (SQL Injection), nuốt lỗi trái quy ước `AGENTS.md`, và chưa đáp ứng được yêu cầu tìm số điện thoại định dạng `+84` cũng như xử lý an toàn các ký tự đặc biệt trong `LIKE`.
