# Bài tập tuần 1 — Website bán cà phê trực tuyến

> Môn: Thiết kế hệ thống thương mại điện tử
> Nhóm: 3 thành viên
> Tài liệu tham khảo: Bài 1. Tổng quan về hệ thống TMĐT

---

## 1. Xác định hệ thống

Nhóm (3 thành viên) chọn xây dựng **website bán cà phê trực tuyến**, mô hình gần với Case Study xuyên suốt trong tài liệu (hệ thống bán hàng đồ uống trực tuyến). Khách hàng truy cập website, chọn cà phê (cà phê hạt, cà phê xay, cà phê hòa tan...) và đặt mua online.

Hệ thống có 2 Actors chính:

- **Khách hàng (Customer)**: xem, đặt mua cà phê, theo dõi đơn và đánh giá sản phẩm.
- **Quản trị viên (Admin)**: quản lý sản phẩm, đơn hàng, khách hàng và xem doanh thu.

Website chỉ là phần bề nổi (Frontend); bên dưới còn có Backend xử lý nghiệp vụ và Database lưu trữ dữ liệu sản phẩm, đơn hàng, khách hàng. Về cơ bản, hệ thống nhận đơn hàng thô (INPUT) → kiểm tra tồn kho, tính tiền (PROCESS) → trả ra đơn hàng xác nhận (OUTPUT).

---

## 2. Các chức năng chính

Dựa trên các yêu cầu chức năng (Functional Requirements) trong tài liệu, nhóm chọn 13 chức năng:

**Phía khách hàng:**

1. Đăng ký / Đăng nhập
2. Xem danh sách sản phẩm
3. Tìm kiếm sản phẩm
4. Xem chi tiết sản phẩm
5. Giỏ hàng
6. Đặt hàng
7. Thanh toán
8. Theo dõi đơn hàng
9. Đánh giá sản phẩm

**Phía Admin:**

10. Quản lý sản phẩm
11. Quản lý đơn hàng
12. Quản lý khách hàng
13. Thống kê doanh thu

---

## 3. Đánh giá mức độ khó

| STT | Chức năng | Mức độ | Giải thích |
|-----|-----------|--------|------------|
| 1 | Đăng ký / Đăng nhập | Dễ | Chỉ là form nhập thông tin, kiểm tra tài khoản trong Database rồi tạo phiên đăng nhập; xử lý đơn giản, ít dữ liệu. |
| 2 | Xem danh sách sản phẩm | Dễ | Chỉ đọc và hiển thị danh sách sản phẩm có sẵn trong Database, không có xử lý phức tạp. |
| 3 | Tìm kiếm sản phẩm | Dễ | Lọc sản phẩm theo tên từ bảng dữ liệu đã có, chỉ là một truy vấn đơn giản. |
| 4 | Xem chi tiết sản phẩm | Dễ | Hiển thị thông tin của 1 sản phẩm (tên, giá, mô tả, hình ảnh) theo ID, gần như không xử lý gì thêm. |
| 5 | Giỏ hàng | Trung bình | Có nhiều thao tác (thêm, sửa số lượng, xóa), phải giữ giỏ hàng theo phiên của từng người dùng và tính tiền tạm thời nên xử lý nhiều dữ liệu hơn các chức năng xem. |
| 6 | Đặt hàng | Trung bình | Gồm nhiều bước nối tiếp: tạo đơn hàng, kiểm tra và trừ tồn kho, gán trạng thái (Status) cho đơn; nhiều bước thực hiện và phải giữ dữ liệu nhất quán. |
| 7 | Thanh toán | Khó | Thanh toán online phải tích hợp với hệ thống bên ngoài (gọi API cổng thanh toán) và xử lý kết quả trả về, logic phức tạp hơn hẳn các chức năng còn lại. |
| 8 | Theo dõi đơn hàng | Dễ | Chỉ đọc và hiển thị lại trạng thái (Status) của các đơn người dùng đã đặt, không phát sinh xử lý mới. |
| 9 | Đánh giá sản phẩm | Trung bình | Lưu đánh giá (số sao, bình luận) vào Database và hiển thị ở trang chi tiết; cần thêm một bước kiểm tra "chỉ người đã mua mới được đánh giá" nên nhiều xử lý hơn chức năng xem thông thường. |
| 10 | Quản lý sản phẩm | Trung bình | Thêm / sửa / xóa sản phẩm và cập nhật tồn kho; mỗi thao tác đều ghi dữ liệu vào Database nên phải xử lý cẩn thận, dù logic không phức tạp. |
| 11 | Quản lý đơn hàng | Trung bình | Xem danh sách đơn và cập nhật trạng thái theo luồng Order → Payment → Delivery; phải cập nhật đúng Status của nhiều đơn hàng cùng lúc. |
| 12 | Quản lý khách hàng | Trung bình | Xem danh sách khách hàng, tìm kiếm và khóa / mở tài khoản; xử lý dữ liệu đơn giản nhưng phải ghi dữ liệu vào Database. |
| 13 | Thống kê doanh thu | Trung bình | Phải tổng hợp dữ liệu từ nhiều đơn hàng rồi tính tổng tiền theo ngày / tháng; xử lý nhiều dữ liệu nhưng phiên bản cơ bản (bảng thống kê + tổng doanh thu) vẫn làm được trong 1 tuần. |

**Tổng: 5 Dễ — 7 Trung bình — 1 Khó.**

---

## 4. Giải thích tổng quan

- Các chức năng mức **Dễ** (1, 2, 3, 4, 8) đều là chức năng hiển thị và tra cứu: người dùng chỉ đọc dữ liệu có sẵn từ Database nên ít xử lý, làm xong nhanh trong các ngày đầu tuần.
- Các chức năng mức **Trung bình** (5, 6, 9, 10, 11, 12, 13) bắt đầu xuất hiện Business Logic ở phía Backend: phải xử lý nhiều bước (giữ giỏ hàng, tạo đơn, trừ tồn kho, cập nhật trạng thái, tổng hợp doanh thu) và ghi dữ liệu vào Database nên tốn thời gian hơn.
- Chức năng mức **Khó** (7) là thanh toán, vì thanh toán online cần tích hợp với dịch vụ cổng thanh toán bên ngoài. Vì vậy phiên bản tuần 1 nhóm làm thanh toán khi nhận hàng (COD) làm phương án chính; nếu tiến độ tốt, nhóm có thể thử tích hợp cổng thanh toán online — theo đúng tinh thần Agile trong tài liệu: phát hành từng phần nhỏ có giá trị, không chờ hoàn thiện 100%.

So với phương án 1 người, nhóm không phình to hệ thống mà chỉ bổ sung các chức năng thuộc vòng đời mua hàng (theo dõi đơn, đánh giá), vẫn bám đủ luồng **Search → Product → Cart → Order → Payment** như tài liệu.

---

## 5. Phân công 3 thành viên (theo kiến trúc 4 lớp trong tài liệu)

| Thành viên | Vai trò | Chức năng đảm nhận |
|------------|---------|--------------------|
| Người 1 | Frontend (Surface) — giao diện khách hàng | Xem danh sách, tìm kiếm, chi tiết sản phẩm, giỏ hàng, theo dõi đơn hàng, hiển thị đánh giá |
| Người 2 | Backend (Engine) + API (Bridge) — luồng mua hàng | Đăng ký / đăng nhập, xử lý giỏ hàng, đặt hàng, trừ tồn kho, thanh toán COD |
| Người 3 | Database (Vault) + phần Admin | Thiết kế Database, quản lý sản phẩm / đơn hàng / khách hàng, thống kê doanh thu |

---

## 6. Lịch làm việc 1 tuần

Database đi trước vì là nền tảng (mọi chức năng đều đọc/ghi dữ liệu vào đó), nhưng 3 người không chờ tuần tự mà **chạy song song**:

| Ngày | Người 3 (Database + Admin) | Người 2 (Backend) | Người 1 (Frontend) |
|------|----------------------------|-------------------|--------------------|
| 1 | Thiết kế Database: bảng Users, Products, Orders, OrderDetails, Reviews | Dựng khung dự án + API | Dựng giao diện, dùng dữ liệu giả (chưa cần Database) |
| 2–3 | Làm trang Admin: quản lý sản phẩm | Viết API đọc sản phẩm, đăng ký/đăng nhập (nối vào Database vừa xong) | Gắn API vào các trang xem, tìm kiếm |
| 4–5 | Quản lý đơn hàng, khách hàng | Giỏ hàng, đặt hàng, trừ tồn kho, thanh toán COD | Trang giỏ hàng, đặt hàng |
| 6 | Thống kê doanh thu | API theo dõi đơn, đánh giá | Trang theo dõi đơn, đánh giá |
| 7 | **Cả nhóm hợp nhất, chạy thử toàn bộ luồng đặt hàng, sửa lỗi** | | |

---

## 7. Cách Frontend và Backend làm song song

**Frontend** là phần người dùng nhìn thấy và bấm vào; nó cần dữ liệu để hiển thị. **Backend** là phần xử lý phía sau (nhận yêu cầu, truy vấn Database, trả dữ liệu về). Hai phần này không phụ thuộc nhau lúc viết code, chỉ phụ thuộc vào một điểm chạm duy nhất: **API** — "hỏi gì thì trả gì".

Cách làm song song gồm 3 bước:

**Bước 1 — Thống nhất "hợp đồng" API trước (30 phút, cả nhóm ngồi lại):**

Ví dụ cho chức năng xem danh sách sản phẩm:

- Frontend sẽ gọi: `GET /api/products`
- Backend trả về dạng: `[{"ten": "Cà phê Robusta", "gia": 50000}, ...]`

**Bước 2 — Mỗi người làm phần của mình với dữ liệu tạm:**

- **Người 1 (Frontend)**: làm giao diện thẻ sản phẩm, gắn tạm **dữ liệu giả** (tự gõ mảng JSON vào code) → trang web chạy được ngay dù backend chưa tồn tại.
- **Người 2 (Backend)**: làm API thật đọc từ Database, trả về đúng dạng JSON đã thống nhất → API chạy được ngay dù giao diện chưa tồn tại (test bằng Postman hoặc trình duyệt).

**Bước 3 — Ghép lại (5 phút):**

Frontend xóa dữ liệu giả, thay bằng một dòng gọi API thật. Vì hai bên đã thống nhất dạng dữ liệu từ đầu nên cắm vào là khớp.

Nói nôm na: giống hai người làm **ổ điện** và **phích cắm** — thống nhất kích thước ổ cắm trước, mỗi người làm riêng chỗ của mình, cuối cùng cắm vào là chạy.

---

## 8. Kiểm tra lại bài

- [x] Yêu cầu 1 — Xác định hệ thống: mục 1
- [x] Yêu cầu 2 — Liệt kê chức năng: mục 2
- [x] Yêu cầu 3 — Đánh giá mức độ khó (Dễ / Trung bình / Khó): bảng ở mục 3
- [x] Yêu cầu 4 — Giải thích từng mức: cột Giải thích (mục 3) và mục 4

Toàn bộ thuật ngữ (Actors, Functional Requirements, Frontend / Backend / Database, Business Logic, tồn kho, Status, Call Payment API, Agile) đều lấy từ tài liệu "Bài 1. Tổng quan về hệ thống TMĐT". Các chức năng nâng cao (Order Routing, Inventory Sync, Tích điểm/Loyalty) được tài liệu xếp vào giai đoạn sau nên không đưa vào phạm vi tuần 1.
