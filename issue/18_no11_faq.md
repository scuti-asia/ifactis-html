# #18 [Medium][Sales No.11] Thêm FAQ trước khi triển khai
> 導入前FAQの追加 / Add pre-sales FAQs

| | |
|---|---|
| Issue | [scuti-asia/ifactis-service-site#18](https://github.com/scuti-asia/ifactis-service-site/issues/18) |
| Ưu tiên | Medium |
| Nhóm | Luồng liên hệ & hướng dẫn triển khai |
| Phân loại | **B**: dựng được khung FAQ; câu trả lời chờ khách |
| Liên quan | #5 (No.02), #16 (No.09), #19 (No.12) |

## 1. Định nghĩa yêu cầu

**Vị trí:** Toàn site (thiếu nội dung)

**Hiện trạng (Sales báo):** Không có FAQ.

**Vấn đề (góc nhìn Sales):** Nếu trả lời sẵn trên site những câu Sales hay bị hỏi, khách sẽ yên tâm hơn và việc liên hệ cũng suôn sẻ hơn.

**Đề xuất của Sales:** FAQ cho các câu hỏi sau:
1. Nhà máy quy mô vừa và nhỏ có dùng được không?
2. Có liên kết với hệ thống hiện tại hoặc Excel không?
3. Cần những thiết bị gì?
4. Bảo mật thế nào?
5. Có hỗ trợ nhà máy ở nước ngoài không?
6. Hỗ trợ sau triển khai thế nào?
7. Chỉ triển khai cho một vài công đoạn có được không?

**Cần xác nhận (từ Sales):** Nội dung từng câu trả lời (Murata, phía phát triển).

**Hướng xử lý đề xuất trong issue:**
- Kiểm tra site tổng hợp đã có FAQ chưa; nếu có thì mở rộng.
- Xin Murata/phụ trách sản phẩm câu trả lời đã duyệt cho 7 chủ đề. Phân biệt chức năng/điều kiện **riêng từng sản phẩm** với tuyên bố **chung cả series**.
- Dùng danh sách dễ đọc hoặc dạng đóng/mở có hỗ trợ truy cập (accessible). Không quy định framework.

## 2. Hiện trạng trong code (01/12/2026)
- **Chưa có FAQ** trên site.
- Một số ý trả lời đang nằm rải rác:
  - 「一部の工程・部署から小さく試せます」 và 「海外工場（インドネシア・ベトナムなど）もご相談ください」 ở thẻ tư vấn;
  - 「大きなボタン、写真の見本、母国語の表示」 ở keyword 簡単.

## 3. Output cần đạt (điều kiện hoàn thành)
- [ ] 7 chủ đề được trả lời bằng câu chữ đã duyệt, **hoặc** ghi rõ đang chờ câu trả lời từ phía kinh doanh trước khi công khai.
- [ ] Câu trả lời không đưa cam kết chung chung về liên kết, bảo mật hay hỗ trợ nếu thực tế chỉ áp dụng cho một số sản phẩm hoặc hợp đồng.
- [ ] FAQ dễ đọc trên PC/mobile. Nếu có đóng/mở thì thao tác được bằng bàn phím và có trạng thái mở/đóng cho trình đọc màn hình.
- [ ] PR/preview ghi rõ thay đổi, kết quả kiểm tra PC/mobile và các điểm còn chờ. Không sửa LP.

## 4. Điểm chưa rõ: cần QA khách hàng

- **Q1.** Xin câu trả lời đã duyệt cho 7 câu hỏi dưới đây. Câu nào khác nhau theo sản phẩm thì ghi rõ khác ở điểm nào.
  JA: 以下7つの質問について、承認済みの回答をいただけますか。製品によって回答が異なる場合は、その違いもあわせて教えてください。
  1. 中小規模の工場でも使えますか。
  2. 今使っているシステムやExcelと連携できますか。
  3. 必要な機器（端末・カメラ・ネットワーク等）は何ですか。
  4. セキュリティ（データの保管場所・通信・権限管理）はどうなっていますか。
  5. 海外工場（インドネシア・ベトナム等）のサポートはありますか。
  6. 導入後のサポート内容を教えてください。
  7. 一部の工程だけでも導入できますか。
- **Q2.** Có thêm câu hỏi nào khác không? Ví dụ về giá: site chủ trương không đăng giá, vậy có câu FAQ kiểu "Giá bao nhiêu? → Xin liên hệ" không? Hoặc thời gian triển khai (#5)?
  JA: 他に追加したい質問はありますか。例えば価格について（サイトでは価格を掲載しない方針のため「お問い合わせください」と案内する形）や、導入期間（#5）などはいかがでしょうか。
- **Q3.** FAQ đặt trên trang TOP (trước Contact) hay làm trang riêng? Nếu trên TOP thì tối đa bao nhiêu câu?
  JA: FAQはTOPページ（お問い合わせの前）に置きますか、別ページにしますか。TOPに置く場合、掲載する質問数の上限はありますか。
- **Q4.** Hiển thị dạng đóng/mở (accordion) hay liệt kê toàn bộ?
  JA: 表示形式は開閉式（アコーディオン）と、すべて展開した一覧のどちらがよいですか。
- **Q5.** FAQ có cần bản tiếng Anh không?
  JA: FAQの英語版も必要ですか。

## 5. Ghi chú triển khai
- **Làm trước được:** component FAQ dùng `<details>/<summary>` (chạy được bằng bàn phím, có trạng thái mở/đóng sẵn), chỉ trên preview.
- Có thể đặt cạnh section quy trình triển khai (#5).
