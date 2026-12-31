# BÀI LÀM PHA 2 – HACKATHON 01

- **Mã đề:** 10
- **Họ tên:** Trần Tuấn Anh
- **Lớp:** CNTT4
- **Link repository:** https://github.com/tuananh55555555555-a11y/HN-K26--CNTT4_GDWeb_H10
- **Công cụ AI đã dùng:** ChatGPT
- **Link trò chuyện (Share):** Chưa tạo liên kết chia sẻ cuộc trò chuyện.

## 4.7. Responsive mobile-first

> Đã triển khai trong rangxinh/css/style.css.

- [x] Ảnh co giãn theo chiều rộng, giữ tỉ lệ tự nhiên bằng width: 100%, max-width: 100%, height: auto.
- [x] Khối thẻ: 1 thẻ mỗi hàng ở 390px; 3 thẻ mỗi hàng từ 768px.
- [x] .hero xếp dọc dưới 768px, cùng hàng từ 768px.
- [x] Chân trang xếp dọc dưới 1024px, cùng hàng từ 1024px.

## 4.8. Phản biện CSS do AI viết (file ai_goi_y.css)

| Lỗi | Dòng mã gây lỗi | Hậu quả (ở bề rộng nào, thấy gì) | Cách sửa |
|---|---|---|---|
| 1 | Dòng 4: `height: 300px;` trong `img` | Ảnh bị ép về chiều cao cố định, có thể méo tỉ lệ ở các kích thước màn hình khác nhau. | Dùng `height: auto;` và `max-width: 100%;`. |
| 2 | Dòng 23: `@media (min-width: 768)` | Thiếu đơn vị `px`, khiến media query không hợp lệ; ở 768px trở lên hero không chuyển sang hàng ngang và quy tắc chia cột không chạy. | Sửa thành `@media (min-width: 768px)`. |
| 3 | Dòng 34: `flex-basis: 33.33%;` | Ba thẻ cộng thêm hai khoảng cách 1.25rem vượt quá chiều rộng hàng, nên không thể nằm đủ ba thẻ trên một hàng. | Dùng `flex-basis: calc((100% - 2.5rem) / 3);`. |

## 4.9. Kiểm chứng bằng DevTools

### Số đo trang chủ ở chế độ thiết bị

| Bề rộng | Số thẻ trên hàng đầu | Chiều rộng thẻ đầu tiên (px) | Trang có cuộn ngang không |
|---|---:|---:|---|
| 390px | 1 | 351 | Không |
| 768px | 3 | 217.07 | Không |
| 1280px | 3 | 366.67 | Không |

**Cách tính chiều rộng thẻ:** container rộng 90% màn hình và tối đa 1140px; từ 768px, mỗi thẻ chiếm `(chiều rộng container - 2 × 1.25rem) / 3`. Các số đo trên là giá trị tính theo CSS đã triển khai, chưa phải ảnh chụp hoặc kết quả đo trực tiếp trong DevTools.

**Kết luận:** Pha 2 dùng breakpoint 768px cho hero và số cột thẻ, breakpoint 1024px cho chân trang. Ảnh giữ tỉ lệ tự nhiên; các thẻ được tính cả khoảng cách flex nên đủ ba thẻ trên một hàng ở 768px và 1280px.
