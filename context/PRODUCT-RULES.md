# PRODUCT-RULES — Business rule

> **Giả định:** Mọi rule dưới đây là giả định cho bài thực hành. Không viết copy hứa hẹn điều gì ngoài file này.

## 1. Huỷ đơn

| Trạng thái đơn | Người dùng được làm | Phí | Hoàn tiền |
|---|---|---|---|
| Quán chưa nhận đơn | Tự huỷ trong app | Miễn phí | Hoàn đủ |
| Quán đã nhận, tài xế chưa lấy món | **Không** tự huỷ được. Chỉ gửi yêu cầu qua mục Hỗ trợ; Chippi có thể từ chối | Nếu được duyệt: mất 100% tiền món, hoàn phí giao hàng | Theo mục 2 |
| Tài xế đã lấy món | **Không** huỷ được, kể cả qua Hỗ trợ | — | — |

**Map sự kiện người dùng thấy → dòng rule:** trạng thái chia theo quán, nhưng màn hình theo dõi đơn hiện theo tài xế.

| Người dùng thấy | Áp dòng |
|---|---|
| Đang chờ quán nhận | Quán chưa nhận đơn |
| Quán đang chuẩn bị / Tài xế đã nhận đơn | Quán đã nhận, tài xế chưa lấy món |
| Tài xế đã lấy món / đang giao | Tài xế đã lấy món |

Tài xế nhận đơn luôn sau khi quán nhận. Copy gọi tên sự kiện người dùng thấy (xem VOICE.md, "Gọi tên trạng thái").
- Tệ: coi "tài xế đã nhận đơn" là trạng thái riêng, hoặc viết "Quán đã nhận đơn" khi màn hình đang báo tài xế → Tốt: áp dòng giữa, viết "Tài xế đã nhận đơn nên bạn chỉ gửi được yêu cầu huỷ qua Hỗ trợ."

**"Mất 100% tiền món" nghĩa là:** duyệt yêu cầu huỷ chỉ hoàn phí giao hàng; tiền món không hoàn vì quán đã nhận đơn. Voucher không trả lại (mục 4). Chippi Xu đã dùng được trả lại (mục 3).
- Tệ: "Nếu được duyệt, bạn mất toàn bộ tiền món, được hoàn phí giao hàng." → Tốt: "Nếu được duyệt, bạn chỉ được hoàn phí giao hàng."

## 2. Hoàn tiền

- Áp dụng cho đơn trả trước (thẻ, ví điện tử). Đơn tiền mặt không phát sinh hoàn tiền.
- Người dùng chọn 1 trong 2 kênh:
  - **Về phương thức thanh toán gốc:** 3–7 ngày làm việc.
  - **Về Chippi Xu:** ngay lập tức, 1đ = 1 Chippi Xu.
- Đã chọn kênh thì **không** đổi được.
- Hoàn tiền một phần (bỏ món hết hàng) đi theo cùng kênh người dùng chọn.

## 3. Chippi Xu

- Tích: 1% giá trị món, cộng sau khi đơn giao thành công. Không tích trên phí giao hàng.
- Dùng: 1 Chippi Xu = 1đ, tối đa 50% giá trị món của đơn.
- Hạn dùng: 6 tháng kể từ ngày nhận.
- **Không** đổi ra tiền mặt, **không** chuyển cho tài khoản khác.
- Đơn bị huỷ: Chippi Xu đã dùng được trả lại ngay, giữ nguyên hạn cũ.

## 4. Khuyến mãi (voucher)

- Mỗi đơn dùng tối đa 1 voucher. Được dùng chung voucher với Chippi Xu.
- Voucher có giá trị đơn tối thiểu và ngày hết hạn ghi trên voucher.
- Đơn huỷ khi quán chưa nhận: voucher được trả lại nếu còn hạn.
- Đơn huỷ sau khi quán nhận: voucher **không** được trả lại.
- Voucher hết hạn **không** gia hạn được.

## 5. Sự cố quán

| Sự cố | Chippi làm gì | Người dùng được làm |
|---|---|---|
| Quán không nhận đơn trong 10 phút | Tự huỷ đơn, hoàn đủ, trả voucher | Đặt lại ở quán khác |
| Quán hết 1 hoặc vài món | Báo người dùng, chờ chọn trong 5 phút | Bỏ món đó và giữ đơn **hoặc** huỷ cả đơn miễn phí. Không chọn trong 5 phút: tự bỏ món |
| Quán đóng cửa đột xuất | Tự huỷ đơn, hoàn đủ, trả voucher | Đặt lại ở quán khác |
| Giao trễ hơn 20 phút so với giờ dự kiến | Tự tặng voucher 15.000đ, hạn 7 ngày | Không huỷ được nếu tài xế đã lấy món |
