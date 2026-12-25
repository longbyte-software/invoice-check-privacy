# PageSafe PDF - Chính sách quyền riêng tư

PageSafe PDF (trong ứng dụng gọi là "PageSafe") có tên là Invoice Check cho đến phiên bản 1.0.1. Đây vẫn là cùng một ứng dụng.

[English](README.md) · [Deutsch](de.md) · [Español](es.md) · [Français](fr.md) · [Italiano](it.md) · [Nederlands](nl.md) · [Polski](pl.md) · [Português](pt.md) · **Tiếng Việt** · [日本語](ja.md)

**Nhà phát hành:** LongByte Software
**Cập nhật lần cuối:** 25 tháng 12 năm 2026
**Liên hệ:** longle.152.work@gmail.com

## Tệp của bạn

PageSafe mở và chỉnh sửa PDF, ảnh và hóa đơn ngay trên máy tính của bạn. Tệp, nội dung trang, mật khẩu, tên tệp, tên thư mục, tên nhà cung cấp, số tiền, thông tin ngân hàng và mã số VAT không bao giờ được gửi đi đâu cả.

Một số dữ liệu được lưu trên máy tính của bạn, trong thư mục riêng của ứng dụng (`%APPDATA%\com.invoicecheck.app`):

- thông tin ngân hàng mà bạn đã chọn tin cậy, theo từng nhà cung cấp;
- số hóa đơn và tổng tiền mà bạn đã kiểm tra, để phát hiện hóa đơn trùng lặp;
- số tệp bạn đã kiểm tra trong tháng này (gói Free);
- các cài đặt của bạn;
- đường dẫn của các tệp bạn mở gần đây (hiện trong danh sách gần đây; bạn có thể xóa danh sách này);
- các chữ ký bạn đã tạo (lưu dạng ảnh để dùng lại; bạn có thể xóa từng chữ ký trong ứng dụng);
- các trang bạn đã quét mà chưa lưu thành PDF, cùng thứ tự, góc xoay và phần cắt, để ứng dụng có bị tắt đột ngột cũng không mất (trong thư mục `scans`). Chúng bị xóa khi bạn lưu PDF hoặc xóa bản quét;
- máy quét và cài đặt quét bạn dùng lần cuối, và các máy quét bạn thêm bằng địa chỉ;
- bản sao các tệp hóa đơn đính kèm từ e-mail mà bạn đã kiểm tra, để có thể hiển thị chúng. Các bản sao này sẽ bị xóa vào lần khởi động ứng dụng tiếp theo.

Gỡ cài đặt ứng dụng sẽ xóa thư mục này.

## Quét giấy

Việc quét chỉ diễn ra giữa máy tính và máy quét của bạn. Khi màn hình quét đang mở, ứng dụng hỏi Windows về các máy quét đã cài và hỏi mạng nội bộ của bạn xem có máy quét nào (một câu hỏi mDNS thông thường mà các thiết bị trong cùng mạng có thể thấy). Sau đó ứng dụng nói chuyện trực tiếp với máy quét bạn chọn, để đọc khả năng của máy, bắt đầu quét và nhận các trang.

Ứng dụng chỉ kết nối tới địa chỉ trong mạng nội bộ của bạn và từ chối địa chỉ internet. Trang quét đi từ máy quét tới máy tính của bạn, không đi đâu khác. Trước khi bạn mở màn hình quét, ứng dụng không tìm máy quét.

## Kiểm tra VAT trực tuyến (tùy chọn, mặc định tắt)

Nếu bạn bật "Kiểm tra mã số VAT của EU trực tuyến (Check EU VAT numbers online (VIES))" trong phần Cài đặt, ứng dụng sẽ gửi các mã số VAT tìm thấy trên hóa đơn đến dịch vụ VIES của Ủy ban châu Âu để xem chúng có được đăng ký hay không. Không có thông tin nào khác được gửi đi: không tệp, không số tiền, không thông tin ngân hàng. Xem [tuyên bố về quyền riêng tư của VIES](https://ec.europa.eu/taxation_customs/vies/).

## Kiểm tra ABN trực tuyến (tùy chọn, mặc định tắt)

Nếu bạn bật "Kiểm tra ABN của Úc trực tuyến (Check Australian ABNs online (ABN Lookup))" trong phần Cài đặt, ứng dụng sẽ gửi các Mã số doanh nghiệp Úc (ABN) tìm thấy trên hóa đơn đến dịch vụ ABN Lookup của Cơ quan Đăng ký Doanh nghiệp Úc, để xem chúng còn hoạt động hay không và thuộc về ai. Không có thông tin nào khác được gửi đi. Xem [thông tin về quyền riêng tư của ABN Lookup](https://abr.business.gov.au/).

## Giao diện của hóa đơn

Để cảnh báo khi một hóa đơn trông khác với các hóa đơn trước đó của nhà cung cấp, ứng dụng lưu lại, theo từng nhà cung cấp, tên chương trình đã tạo ra từng hóa đơn, tên phông chữ và khổ giấy. Dữ liệu này được giữ trong thư mục của ứng dụng (hoặc thư mục dùng chung của bạn), giống như phần dữ liệu nhà cung cấp còn lại.

## Dòng lệnh (Pro)

Dòng lệnh hoạt động giống như ứng dụng: nó đọc các tệp trên máy tính của bạn và in hoặc lưu kết quả trên máy tính của bạn. Nó không gửi gì đi cả.

## Thư mục dùng chung (tùy chọn)

Nếu bạn chọn một thư mục dùng chung trong phần Cài đặt, thông tin ngân hàng tin cậy, lịch sử hóa đơn và ghi chú gọi lại sẽ được lưu trong thư mục đó thay vì chỉ trên máy tính này. Bất kỳ ai mở được thư mục đó đều có thể đọc chúng. Ứng dụng không tải thư mục lên bất kỳ nơi nào; dịch vụ đồng bộ của bạn (ví dụ OneDrive) sẽ làm việc đó, theo điều khoản riêng của dịch vụ này.

## Dữ liệu sử dụng ẩn danh (tùy chọn, mặc định tắt)

Ứng dụng sẽ hỏi trước khi gửi bất cứ điều gì. Nếu bạn đồng ý, ứng dụng sẽ gửi các sự kiện ẩn danh, chẳng hạn như "một lần kiểm tra đã hoàn tất", "một lần kiểm tra đã thất bại", "không thể mở bản xem trước", "một PDF đã được mở" (kèm số trang), "một công cụ đã được dùng" (kèm tên công cụ) hoặc "ứng dụng bị lỗi ở tệp X, dòng Y". Những sự kiện này giúp chúng tôi tìm và sửa lỗi.

Mỗi sự kiện có thể gồm: tên sự kiện, phiên bản ứng dụng, cài đặt ngôn ngữ của Windows, một số phiên ngẫu nhiên thay đổi mỗi lần ứng dụng khởi động, và các mã ngắn như màu kết quả, loại tệp (ví dụ `pdf`) hoặc mã lỗi.

Các sự kiện không bao giờ chứa nội dung tệp, tên tệp, đường dẫn, tên, số tiền, số ngân hàng hoặc số thuế. Ứng dụng loại bỏ mọi giá trị không giống một mã ngắn trước khi gửi.

Các sự kiện được gửi đến Aptabase ([aptabase.com](https://aptabase.com)), đặt tại EU hoặc Hoa Kỳ. Aptabase không sử dụng cookie hay mã định danh thiết bị.

Bạn có thể tắt tính năng này bất cứ lúc nào bằng công tắc "Gửi dữ liệu sử dụng ẩn danh (Send anonymous usage data)" ở phía dưới bên trái của ứng dụng.

## Cập nhật

Các bản cập nhật đến từ Microsoft Store. Ứng dụng có thể hỏi Store xem có bản cập nhật hay không. Tuyên bố về quyền riêng tư của chính Microsoft áp dụng cho việc này.

## Mua hàng

Việc mua hàng được thực hiện qua Microsoft Store. Chúng tôi không nhìn thấy thông tin thanh toán của bạn.

## Phản hồi

Nút "Phản hồi (Feedback)" mở ứng dụng e-mail của chính bạn, với tin nhắn của bạn, số sao bạn chấm, phiên bản ứng dụng và ngôn ngữ ứng dụng đã được điền sẵn. Không có gì được gửi đi cho đến khi bạn nhấn Gửi trong ứng dụng e-mail của mình. Không có hóa đơn hay tệp nào được đính kèm. Chúng tôi chỉ dùng e-mail của bạn để trả lời bạn và để cải thiện ứng dụng.

Nếu dữ liệu sử dụng ẩn danh đang bật, ứng dụng cũng ghi nhận rằng phản hồi đã được gửi, chỉ kèm số sao và chủ đề (ví dụ "ý tưởng"), tuyệt đối không kèm tin nhắn của bạn.

Xếp hạng và đánh giá được thực hiện qua Microsoft Store, theo điều khoản của Microsoft.

## Trẻ em

PageSafe không được tạo ra dành cho trẻ em. Chúng tôi không cố ý thu thập dữ liệu từ trẻ em.

## Thay đổi

Nếu chính sách này thay đổi, phiên bản mới sẽ được đăng tại địa chỉ này cùng với ngày mới.

## Liên hệ

Bạn có câu hỏi? Hãy viết cho chúng tôi theo địa chỉ longle.152.work@gmail.com.
