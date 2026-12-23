# Nhật ký giữ - sửa - loại bỏ: trang Bình Giọt Sương

Họ tên: Nguyễn Ngọc Tú
Lớp: CNTT3

Mỗi dòng là một đoạn mã bạn đã soát (ghi tệp và dòng). Ít nhất 6 dòng, trong đó ít nhất 2 dòng "Giữ".
Cột bằng chứng ghi điều công cụ báo hoặc điều bạn đo được: tên mục của script, thông báo của trình kiểm W3C, quy tắc bị gạch ngang trong ngăn Styles, giá trị trong ngăn Computed (`position`, `top`, `height`...), số đo của hình hộp trong ngăn Computed, vị trí phần tử sau khi cuộn ở chế độ thiết bị 390 px.

| Đoạn mã (tệp, dòng) | Quyết định | Lý do | Bằng chứng |
|---|---|---|---|
| `* { box-sizing: border-box; margin: 0; padding: 0; }` (`css/style.css`, dòng 2 đến 6) | Giữ | Quy tắc khởi tạo đúng yêu cầu; thẻ rộng 20rem tính cả đệm và viền | Ngăn Computed của thẻ: `box-sizing: border-box`, hình hộp ghi bề rộng 320 |
| `.site-header { position: sticky; z-index: 10; ... top: 0; }` (`css/style.css`, dòng 17-24) | Giữ | Header dính trên cùng khi cuộn | Computed: `position: sticky`, `top: 0px`; cuộn 390px và 1280px bám đỉnh |
| `.product-list { position: relative; }` (`css/style.css`, dòng 71-73) | Sửa | Xóa để chuyển sang `.product-card`, tránh `.badge` chồng nhau ở góc danh sách | Computed `.badge` căn theo `.product-list`; 390px & 1280px thấy nhãn đè nhau |
| `.product-card { width: 20rem; height: 22rem; ... }` (`css/style.css`, dòng 76-85) | Sửa | Bỏ `height: 22rem`, thêm `position: relative` để không tràn chữ thẻ 3 và làm mốc cho `.badge` | Computed thẻ 3: `height: 352px` cố định, dòng giá tràn khỏi viền dưới |
| `<img ... width="280" height="175" alt="...">` (`index.html`, dòng 30, 38, 45) | Giữ | Đủ `alt`, `width`, `height` chuẩn | W3C: 0 lỗi, 0 cảnh báo |
| `<h1..h3>`, `<main>`, `<nav>`, `<footer>` (`index.html`, dòng 12-62) | Giữ | Cấu trúc ngữ nghĩa và thứ tự heading đúng | W3C: 0 lỗi, 0 cảnh báo |

## Công cụ nào thấy vấn đề nào

| Vấn đề (tệp, dòng) | Script | Trình kiểm W3C | DevTools (Styles, Computed, hình hộp) | So với yêu cầu ở 390 px và 1280 px, có cuộn trang |
|---|---|---|---|---|
| `.badge` chồng lên nhau do `position: relative` đặt nhầm ở `.product-list` (`css/style.css`, dòng 71-73, 76-85) | không | không | thấy | thấy |
| Tràn chữ/giá ở thẻ 3 do `height: 22rem` (`css/style.css`, dòng 78) | không | không | thấy | thấy |

## Việc dùng AI (bỏ trống nếu không dùng)

- Tôi đã hỏi: Lý do `.badge` bị chồng lên nhau và thẻ 3 bị tràn chữ
- Đề xuất tôi giữ, và cách tôi kiểm chứng: Chuyển `position: relative` sang `.product-card` và bỏ `height: 22rem`. Đã kiểm tra lại bằng DevTools và xem ở 390px, 1280px đều khớp yêu cầu
- Đề xuất tôi loại, và vì sao: Tăng cứng `height: 26rem` vì dễ tràn lại khi thêm chữ và làm 2 thẻ đầu thừa khoảng trắng
