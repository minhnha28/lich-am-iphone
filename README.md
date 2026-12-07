# Âm lịch Việt Nam cho iPhone 🌙

Lịch đăng ký **iCalendar (.ics)** hỗ trợ Apple Calendar:

- Hiển thị ngày âm Việt Nam cho mỗi ngày từ **01/01/2025 đến 31/12/2050** (UTC+7), bao gồm tháng nhuận.
- 🌑 **Mùng 1**, 🌕 **Rằm**, 🌙 các ngày âm khác.
- 🎉 **28/09**, **26/11**, **17/12** là ngày **dương lịch**, lặp lại mỗi năm bằng `RRULE:FREQ=YEARLY`.
- Tất cả sự kiện là **cả ngày**, không đánh dấu bận và không cài đặt thông báo.

## Đường dẫn

- Trang chủ: https://minhnha28.github.io/lich-am-iphone/
- File đăng ký: https://minhnha28.github.io/lich-am-iphone/lich-am-viet-nam.ics
- Tệp gốc trên GitHub: https://raw.githubusercontent.com/minhnha28/lich-am-iphone/main/lich-am-viet-nam.ics

**Lưu ý:** GitHub Pages cần được bật tại **Settings → Pages → Deploy from a branch → main / (root)**. Trước khi bật Pages, đường dẫn trang chủ và file .ics qua github.io chưa hoạt động.

## Thêm lịch trên iPhone

Mở **Lịch (Calendar) → Calendars → Add Calendar → Add Subscription Calendar**, nhập URL `.ics` ở trên, chọn tài khoản iCloud nếu muốn đồng bộ với các thiết bị Apple, rồi xác nhận.

Nếu muốn tự động cập nhật khi file trên GitHub được thay đổi, hãy **đăng ký lịch**, không chọn **import .ics** một lần.

## Tùy chỉnh

Thông tin ba ngày kỷ niệm và khoảng năm nằm trong `cau-hinh.json`. Khi sửa cấu hình, phải tạo lại `lich-am-viet-nam.ics`, vì ứng dụng Calendar chỉ đọc dữ liệu từ file .ics, không đọc JSON.

Lịch được tính bằng thuật toán âm dương lịch Việt Nam dựa trên ngày sóc, kinh độ Mặt Trời và múi giờ +07:00. Dữ liệu trong .ics đã được tạo sẵn để dùng, không cần chạy ứng dụng hoặc máy chủ.

Lịch đăng ký là lịch chỉ đọc. Các kỷ niệm được hiển thị bằng nhãn chung; repository public nên bất kỳ ai có link cũng xem được.

**Giới hạn:** Dữ liệu ngày âm dừng ở 31/12/2050; ngày kỷ niệm lặp lại hằng năm nhờ RRULE, kể cả sau năm 2050.
