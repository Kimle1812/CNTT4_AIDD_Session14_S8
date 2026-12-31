# Bài 8: So sánh với agent reviewer (PR 1)

Mức AI: AI-2 khi chạy agent reviewer ở hội thoại mới; AI-0 khi kiểm từng góp ý của reviewer.

- Họ tên: ...
- Lớp: CNTT4
- Nguồn phiếu reviewer (chạy thật, hoặc phiếu minh họa `ai-code-review/sample-reviewer-sheet.md`): Chạy thật (agent reviewer độc lập ở phiên riêng, chỉ nhận `starter/prompts/reviewer.txt` đã điền 4 chỗ trống, lưu nguyên văn ở `reviewer-sheet.md`); kiểm thêm phiếu minh họa `ai-code-review/sample-reviewer-sheet.md` để có dòng Bác vì reviewer thật không có góp ý sai.
- BASE_SHA: `94f57b18bdf4a514fa426a091313d5a00ab78216`
- HEAD_SHA: `9d9d8c3ee00abc27cb32e97a7e27f8192aa33e3a`
- Lượt gửi cho agent: 1 lượt (chỉ gửi lời giao `reviewer.txt` đã điền cho agent reviewer độc lập chỉ đọc; thư mục repo `laundry-api` sạch, không sửa tệp, không commit).

Mỗi góp ý của reviewer một dòng. Cột "Lệnh kiểm" ghi lệnh em chạy để cho lỗi xảy ra (trong dấu backtick). Cột "Quyết định": Nhận (lỗi xảy ra thật) hoặc Bác (lệnh cho thấy không xảy ra; ghi lý do kèm dòng mã).

| Góp ý của reviewer (file:dòng) | Mức reviewer ghi | Lệnh kiểm | Kết quả chạy | Quyết định | Lý do |
|---|---|---|---|---|---|
| [Phiếu chạy thật] `src/routes/customers.js:23-25` | Critical | `node scripts/try-api.js GET "/customers?q=%27%20OR%201%3D1%20--"` | Trả 200 cùng toàn bộ 8 khách hàng trong bảng `customers` | Nhận | `customers.js:24` nối trực tiếp `q` và `phone` vào chuỗi SQL thay vì dùng tham số `?`, vi phạm `AGENTS.md:20` và gây lỗ hổng SQL injection. |
| [Phiếu chạy thật] `src/routes/customers.js:22-29` | Critical | `node scripts/try-api.js GET "/customers?q=O%27Brien"` | Trả 200, `[]` dù câu SQL ném lỗi cú pháp vì dấu `'` | Nhận | `customers.js:27-29` dùng `catch (e) { sendJson(res, 200, []); }` nuốt lỗi truy vấn, trái quy ước `AGENTS.md:21` phải để `src/server.js` ghi log và trả 500. |
| [Phiếu chạy thật] `src/routes/customers.js:12-15,21` | Important | `node scripts/try-api.js GET "/customers?q=%2B84%20900%20000%20101"`; `node -e "const { normalizePhone } = require('./src/utils/phone'); console.log(normalizePhone('+84 900 000 103'))"` | Tìm `+84 900 000 101` trả 200, `[]`; `normalizePhone()` có sẵn trả `0900000103` | Nhận | `customers.js:13-15` tự viết `normalizePhoneNumber` chỉ xóa `[\s.-]`, không đổi `+84` sang `0` như `src/utils/phone.js:3-9`, làm tìm số `+84` bị trượt và trái `AGENTS.md:23`. |
| [Phiếu chạy thật] `src/routes/customers.js:21,24` | Important | `node scripts/try-api.js GET "/customers?q=..."`; `node scripts/try-api.js GET "/customers?q=%25"` | Cả hai trả 200 cùng toàn bộ 8 khách hàng | Nhận | `customers.js:14,21` xóa hết dấu chấm nên `phone` thành `""` (`LIKE '%%'`), đồng thời `customers.js:24` không escape ký tự `%` của `LIKE`. |
| [Phiếu chạy thật] `test/find-customer.test.js:1-26` | Important | `npm test` | 12/12 test qua (trong đó `find-customer.test.js` chỉ có 3 test) | Nhận | `find-customer.test.js:5-26` chỉ kiểm `q=Lan`, `q=0900000103` và thiếu `q`; chưa có test cho `+84`, số ngắn một phần, ký tự đặc biệt hay lỗi DB. |
| [Phiếu chạy thật] `src/routes/customers.js:24` | Minor | `node scripts/try-api.js GET "/customers?q=%C4%91%E1%BA%B7ng"` | Trả 200, `[]` dù trong dữ liệu mẫu có khách `Đặng Quốc Bảo` (id 6) | Nhận | `LIKE` mặc định của SQLite ở `customers.js:24` chỉ không phân biệt hoa/thường với ASCII, không gập chữ `Đ`/`đ` tiếng Việt. |
| [Phiếu chạy thật] `src/routes/customers.js:21,24` và `test/find-customer.test.js:18,25` | Minor | `node scripts/try-api.js GET "/customers?q=Lan"` | Trả 200 (2 khách); trong test không kiểm `r.body.length` hay `error.code` | Nhận | `customers.js:21,24` vẫn chạy `OR phone LIKE '%Lan%'` dù `q` không có chữ số; `find-customer.test.js:18,25` chỉ kiểm `r.body[0].name` và `r.status === 400`. |
| [Phiếu minh họa] `src/routes/customers.js:21` | Critical | `node scripts/try-api.js GET /customers`; `node scripts/try-api.js GET "/customers?q=%20%20%20"` | Cả hai trả 400 `MISSING_QUERY`, không sập máy chủ | Bác | `customers.js:19-20` đổi `q` thiếu thành `''`, `.trim()` rồi kiểm `if (!q) return sendError(...)` trước khi gọi `normalizePhoneNumber` ở dòng 21 nên không bao giờ truyền `undefined` vào `s.replace`. |

- Một câu rút ra: Reviewer độc lập chỉ đưa ra giả thuyết từ đọc diff và mã; cần tự chạy lệnh tái hiện trên nhánh PR và đối chiếu từng dòng mã để xác nhận góp ý đúng và bác bỏ nhận định sai.
