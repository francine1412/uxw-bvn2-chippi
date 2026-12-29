# Nhật ký thực hành: repo UXW

## Đề 1: Popup xác nhận huỷ đơn khi tài xế đã nhận đơn

### Lần 1

- Output:

  **Trường hợp 1 — Tài xế đã nhận đơn, chưa lấy món**
  - Title: Đơn này không tự huỷ được
  - Body: Quán đã nhận đơn, nên bạn cần gửi yêu cầu huỷ qua mục Hỗ trợ. Chippi có thể từ chối yêu cầu này. Nếu được duyệt, bạn mất toàn bộ tiền món, được hoàn phí giao hàng và không được trả lại voucher.
  - Nút: [Giữ đơn] [Gửi yêu cầu huỷ]

  **Trường hợp 2 — Tài xế đã lấy món**
  - Title: Tài xế đã lấy món, đơn không huỷ được
  - Body: Món đang trên đường tới chỗ bạn.
  - Nút: [Theo dõi đơn]

  **Bản cuối sau khi sửa (Trường hợp 1)**
  - Title: Huỷ đơn cần Chippi duyệt
  - Body: Tài xế đã nhận đơn nên bạn chỉ gửi được yêu cầu huỷ qua Hỗ trợ. Nếu được duyệt, bạn chỉ được hoàn phí giao hàng. Voucher đã dùng không được trả lại.
  - Nút: [Giữ đơn] [Gửi yêu cầu huỷ]

- File context đã đọc: `context/VOICE.md`, `context/GLOSSARY.md`, `context/PRODUCT-RULES.md`

- Lỗi phát hiện:
  1. Lẫn trạng thái quán và tài xế: đề nói "tài xế đã nhận đơn" nhưng body viết "Quán đã nhận đơn".
  2. Rule hoàn tiền viết mơ hồ: "được duyệt nhưng mất toàn bộ tiền món" nghe mâu thuẫn.
  3. Body quá dài dòng.
  4. Title chỉ nói điều không làm được, không nói điều làm được.
  5. Chưa sửa: "bạn chỉ được hoàn phí giao hàng" không đúng với đơn có dùng Chippi Xu, vì Chippi Xu đã dùng cũng được trả lại (PRODUCT-RULES mục 3).

### Tôi đã sửa gì trong file context

- File nào, sửa gì, vì sao:
  - `context/VOICE.md`, mục "Quy tắc thành phần":
    - Title phải nói điều người dùng làm được. Vì: lỗi 4.
    - Body popup tối đa 3 câu, không lặp ý của title. Vì: lỗi 3.
    - Hậu quả về tiền nói phần người dùng nhận lại, không nói phần bị mất. Vì: lỗi 2.
    - Gọi tên trạng thái theo sự kiện người dùng thấy trên màn hình. Vì: lỗi 1.
  - `context/PRODUCT-RULES.md`, mục 1:
    - Thêm bảng map sự kiện người dùng thấy sang dòng rule. Vì: lỗi 1.
    - Giải thích "mất 100% tiền món" là chỉ hoàn phí giao hàng. Vì: lỗi 2.
  - Mỗi quy tắc có kèm 1 ví dụ tệ → tốt. Commit `d37ca67`.

### Lần 2 (session mới)

- Output:
- Còn vấn đề gì:

### Nhận xét

- Điều học được:
