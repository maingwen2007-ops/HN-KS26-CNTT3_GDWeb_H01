# BÀI LÀM PHA 2 – HACKATHON 01

- **Mã đề:** 02
- **Họ tên: Lê Anh Duy**
- **Lớp: CNTT3**
- **[Link repository](https://github.com/maingwen2007-ops/HN-KS26-CNTT3_GDWeb_H01)**
- **Công cụ AI đã dùng (ChatGPT/Claude/Gemini): Gemini**
- **Link trò chuyện (Share), mỗi cuộc trò chuyện một dòng: https://share.gemini.google/f2MxWHqrplFa**

## 4.7. Responsive mobile-first

> Chấm trực tiếp trên file luami/css/style.css.

- [x] Ảnh co giãn
- [x] Khối thẻ 1 / 2 / 3 thẻ mỗi hàng
- [x] Header xếp dọc dưới 768px, một hàng từ 768px

## 4.8. Phản biện CSS do AI viết (file ai_goi_y.css)

| Lỗi | Dòng mã gây lỗi | Hậu quả (ở bề rộng nào, thấy gì) | Cách sửa |
|---|---|---|---|
| 1 | Dòng 2–5: img { width: 100%; height: 300px; } | Ở mọi bề rộng (320px–1400px), tất cả ảnh đều bị ép rộng 100% khung chứa và cố định chiều cao 300px, làm ảnh mất tỉ lệ gốc, bị méo (dẹt hoặc kéo dài) và ảnh nhỏ bị phóng to vỡ nét. | Đổi thành max-width: 100%; height: auto; để ảnh co giãn không vượt quá khung chứa và giữ nguyên tỉ lệ gốc. |
| 2 | Dòng 18: @media (min-width: 768) { | Thiếu đơn vị px nên trình duyệt bỏ qua toàn bộ khối media query này. Từ 768px trở lên, header (.header-inner) không xếp thành một hàng ngang mà vẫn xếp dọc; riêng trong khoảng 768px–1023px, khối thẻ không chia 2 cột mà vẫn chỉ hiện 1 thẻ/hàng. | Thêm đơn vị px thành @media (min-width: 768px) {. |
| 3 | Dòng 12–16 (@media (min-width: 1024px)) đặt trước dòng 18–27 (@media (min-width: 768px)) | Sai thứ tự mobile-first. Sau khi sửa lỗi thiếu px, ở bề rộng từ 1024px trở lên, cả hai media query đều khớp nhưng quy tắc 768px viết sau sẽ ghi đè .card { flex-basis: 31%; } bằng 48%, khiến trang chỉ hiện 2 thẻ/hàng thay vì 3 thẻ/hàng. | Đảo thứ tự: đặt @media (min-width: 768px) lên trước và @media (min-width: 1024px) xuống sau. |

## 4.9. Kiểm chứng bằng DevTools

### Số đo trang chủ của bạn (DevTools, chế độ thiết bị)

| Bề rộng | Số thẻ trên hàng đầu | Chiều rộng thẻ đầu tiên (px) | Trang có cuộn ngang không |
|---|---|---|---|
| 390px | 1 | Bên dưới | Không |
| 768px | 2 | Bên dưới | Không |
| 1280px | 3 | Bên dưới | Không |

Nếu số đo khác yêu cầu ở Mục 4.7, ghi chỗ sai và nguyên nhân:
