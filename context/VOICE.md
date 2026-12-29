# VOICE — Giọng văn in-app Chippi

> **Giả định:** Tài liệu tự đặt cho bài thực hành. Áp dụng cho mọi microcopy trong app người dùng Chippi.

## Nguyên tắc

1. **Ngắn gọn, súc tích, chuyên nghiệp.** Mỗi câu chỉ chứa 1 ý.
2. **Mở đầu bằng hành động hoặc thông tin chính.** Người dùng đọc 3 chữ đầu là hiểu chuyện gì xảy ra.
3. **Bỏ từ đệm và từ lịch sự thừa:** "xin", "vui lòng", "nhé", "ạ", "giây lát", "quý".
4. **Vẫn đủ ngữ pháp.** Câu có chủ ngữ/vị ngữ rõ, không viết cụt kiểu điện báo.
5. **Xưng "bạn".** Không dùng "quý khách", "anh chị", "khách hàng". Chippi không tự xưng "em"/"chúng tôi" trừ khi bắt buộc.

## Từ cấm

| Không dùng | Lý do |
|---|---|
| Rất tiếc | Xin lỗi chung chung, không giúp gì |
| Đã xảy ra lỗi | Không nói lỗi gì, không nói làm gì |
| Vui lòng thử lại sau | Đẩy việc cho người dùng, không có mốc |
| Hệ thống | Đổ lỗi cho thứ người dùng không thấy |

## Quy tắc thành phần

- **Title:** ≤ 40 ký tự, không dấu chấm than. Nói điều người dùng **làm được** hoặc điều kiện để làm, không chỉ nói điều bị chặn.
  - Tệ: "Đơn này không tự huỷ được" → Tốt: "Huỷ đơn cần Chippi duyệt"
- **Body popup:** tối đa 3 câu, mỗi câu 1 ý. Không lặp lại ý đã có ở title. Bỏ câu giải thích nội bộ người dùng không cần để quyết định.
  - Tệ: "Quán đã nhận đơn, nên bạn cần gửi yêu cầu huỷ qua mục Hỗ trợ. Chippi có thể từ chối yêu cầu này. Nếu được duyệt, bạn mất toàn bộ tiền món, được hoàn phí giao hàng và không được trả lại voucher." → Tốt: "Tài xế đã nhận đơn nên bạn chỉ gửi được yêu cầu huỷ qua Hỗ trợ. Nếu được duyệt, bạn chỉ được hoàn phí giao hàng. Voucher đã dùng không được trả lại."
- **Hậu quả về tiền:** nói phần người dùng **nhận lại**, không nói phần bị mất. Câu "được duyệt nhưng mất tiền" nghe mâu thuẫn.
  - Tệ: "Nếu được duyệt, bạn mất toàn bộ tiền món, được hoàn phí giao hàng." → Tốt: "Nếu được duyệt, bạn chỉ được hoàn phí giao hàng."
- **Gọi tên trạng thái:** dùng sự kiện người dùng đang thấy trên màn hình theo dõi đơn (tài xế đã nhận đơn, tài xế đã lấy món), không dùng tên trạng thái nội bộ trong rule.
  - Tệ (khi màn hình báo tài xế đã nhận): "Quán đã nhận đơn nên…" → Tốt: "Tài xế đã nhận đơn nên…"
- **Nút:** động từ cụ thể, ≤ 16 ký tự. Không dùng "OK", "Đồng ý", "Huỷ", "Xác nhận".
- **Popup 2 lựa chọn:** mỗi nút nói rõ hậu quả. Không dùng cặp Có/Không.
- **Thông báo lỗi:** nói chuyện gì xảy ra + việc người dùng làm được ngay.
- **Emoji:** không dùng trong microcopy in-app.

## 5 cặp tệ → tốt

| # | Tệ | Tốt |
|---|---|---|
| 1 | Rất tiếc, đã xảy ra lỗi. Vui lòng thử lại sau. | Không tải được thực đơn. Kéo xuống để tải lại. |
| 2 | Quý khách có chắc chắn muốn huỷ đơn hàng không? [Có] [Không] | Huỷ đơn này? [Huỷ đơn] [Giữ đơn] |
| 3 | Hệ thống đang xử lý yêu cầu, xin vui lòng chờ trong giây lát. | Đang xác nhận thanh toán. |
| 4 | Đơn hàng của bạn đã được shipper nhận! | Tài xế đã lấy món và đang tới chỗ bạn. |
| 5 | Thanh toán fail. Thử lại. | Thanh toán chưa thành công. Bạn hãy kiểm tra số dư rồi thử lại. |

Cặp 5 minh hoạ lỗi ngược: quá cụt, thiếu ngữ pháp, chêm tiếng Anh.
