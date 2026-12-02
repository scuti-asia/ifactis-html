# #16 [Medium][Sales No.09] Kênh liên hệ & thời gian phản hồi
> 問い合わせ窓口・返信目安 / Clarify contact channels and response expectations

| | |
|---|---|
| Issue | [scuti-asia/ifactis-service-site#16](https://github.com/scuti-asia/ifactis-service-site/issues/16) |
| Ưu tiên | Medium |
| Nhóm | Luồng liên hệ & hướng dẫn triển khai |
| Phân loại | **C**: chờ khách cung cấp thông tin vận hành |
| Liên quan | #4 (No.01), #17 (No.10), #9 (No.17) |

## 1. Định nghĩa yêu cầu

**Vị trí:** お問い合わせ (liên hệ)

**Hiện trạng (Sales báo):** Không có số điện thoại, giờ tiếp nhận và thời gian phản hồi dự kiến.

**Vấn đề (góc nhìn Sales):** Có cảm giác nhiều người trong ngành sản xuất thích liên hệ bằng điện thoại. Có thời gian phản hồi dự kiến thì khách yên tâm hơn.

**Đề xuất của Sales:** Ghi 「○営業日以内にご連絡します」 (sẽ liên lạc trong vòng ○ ngày làm việc), số điện thoại và giờ tiếp nhận, để khách dễ liên hệ hơn.

**Cần xác nhận (từ Sales):** Cách tổ chức tiếp nhận và đầu mối điện thoại.

**Hướng xử lý đề xuất trong issue:**
- Murata/Sales xác nhận: team phụ trách thực tế, số điện thoại được duyệt, giờ làm việc/múi giờ, ngày nghỉ, mục tiêu phản hồi khả thi.
- Chỉ hiển thị kênh thực sự hỗ trợ.
- Làm rõ mục tiêu phản hồi là **xác nhận đã nhận** hay **trả lời nội dung**, và có áp dụng cho yêu cầu tài liệu không.

## 2. Hiện trạng trong code (01/12/2026)
- Section Contact ([index.html:835](../index.html#L835)) có lead 「まずは、現場の話を聞かせてください。」 và 2 thẻ: 業務改善のご相談 / パートナー募集.
- Hai nút 「相談フォームへ」 và 「パートナー募集について」 đều là `href="#"`, **chưa có form**.
- Không có số điện thoại, email, giờ tiếp nhận hay thời gian phản hồi.

## 3. Output cần đạt (điều kiện hoàn thành)
- [ ] Mọi thông tin liên hệ và cam kết phản hồi đều có người phụ trách vận hành và đã được duyệt.
- [ ] Điện thoại, email, link form trỏ đúng kênh đã duyệt; link `tel:` hoạt động trên mobile.
- [ ] Không hiển thị số điện thoại, giờ làm việc hay cam kết thời gian phản hồi tự đặt ra.
- [ ] PR/preview ghi rõ thay đổi, kết quả kiểm tra PC/mobile và các điểm còn chờ. Không sửa LP.

## 4. Điểm chưa rõ: cần QA khách hàng

- **Q1.** Có công khai số điện thoại không? Số nào, của đơn vị nào? Có số riêng cho Việt Nam và Indonesia không?
  JA: 電話番号を掲載しますか。掲載する場合、番号と受付部署を教えてください。ベトナム・インドネシア向けの窓口番号はありますか。
- **Q2.** Giờ tiếp nhận, ngày nghỉ (cuối tuần, lễ, nghỉ hè/Tết) và múi giờ (JST?) là gì?
  JA: 受付時間・定休日（土日祝・夏季/年末年始休業）・タイムゾーン（日本時間）を教えてください。
- **Q3.** Mục tiêu phản hồi 「○営業日以内」 là bao nhiêu ngày? Là xác nhận đã nhận lần đầu hay trả lời nội dung? Có áp dụng cho yêu cầu tài liệu (#4) không?
  JA: 返信目安「○営業日以内」の日数を教えてください。初回の受付連絡と内容への回答のどちらを指しますか。資料請求（#4）にも同じ目安を適用しますか。
- **Q4.** Có công khai địa chỉ email liên hệ không?
  JA: お問い合わせ用のメールアドレスを掲載しますか。
- **Q5.** Hỗ trợ liên hệ bằng những ngôn ngữ nào (JA/EN/VI/ID)?
  JA: お問い合わせはどの言語（日本語・英語・ベトナム語・インドネシア語）で対応可能ですか。
- **Q6.** Team nào nhận cuộc gọi và inquiry?
  JA: 電話・問い合わせを受けるチーム（部署）はどちらですか。
- **Q7.** Form tư vấn dùng công cụ gì, URL nào? (link hiện tại là `#`)
  JA: 相談フォームはどのツールで、URLはどちらになりますか（現在リンク未設定）。

## 5. Ghi chú triển khai
- Chuẩn bị sẵn chỗ trong phần Contact (ví dụ dòng "電話でのお問い合わせ" + giờ + mục tiêu phản hồi), **chỉ bật khi có dữ liệu đã duyệt**.
- Mobile: số điện thoại dùng `<a href="tel:...">` và có `data-track`.
