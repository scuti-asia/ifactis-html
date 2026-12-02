# #17 [Medium][Sales No.10] Ưu tiên luồng liên hệ của khách hàng
> 顧客向け問い合わせを主導線に / Prioritize customer inquiries

| | |
|---|---|
| Issue | [scuti-asia/ifactis-service-site#17](https://github.com/scuti-asia/ifactis-service-site/issues/17) |
| Ưu tiên | Medium |
| Nhóm | Luồng liên hệ & hướng dẫn triển khai |
| Phân loại | **A**: làm được ngay (cần khách chọn phương án) |
| Liên quan | #4 (No.01), #16 (No.09) |

## 1. Định nghĩa yêu cầu

**Vị trí:** お問い合わせ (liên hệ)

**Hiện trạng (Sales báo):** Thẻ 「業務改善のご相談」 (tư vấn cải thiện nghiệp vụ, cho khách hàng) và thẻ 「パートナー募集」 (tuyển đối tác) to bằng nhau, đặt song song.

**Vấn đề (góc nhìn Sales):** Mục đích chính là nhận tư vấn từ khách hàng. Hai thẻ bằng nhau dễ làm người xem phân tâm.

**Đề xuất của Sales:** Làm thẻ khách hàng to hơn, thẻ đối tác khiêm tốn hơn, hoặc tách đối tác sang trang riêng.

**Cần xác nhận (từ Sales):** (để trống)

**Hướng xử lý đề xuất trong issue:**
- Tư vấn của khách hàng là luồng chính; tuyển đối tác là luồng phụ, gắn nhãn rõ ràng.
- Dùng lại đích đến đối tác hợp lệ nếu có. Trang riêng là **tùy chọn**, không mặc định nằm trong phạm vi.
- Khi đổi thứ bậc hiển thị, phải giữ cả hai đích đến hoạt động.

## 2. Hiện trạng trong code (01/12/2026)
- `.contact-grid` ([index.html:849](../index.html#L849), CSS `grid-template-columns: 1fr 1fr`) gồm 2 thẻ bằng nhau:
  - FOR MANUFACTURERS 「業務改善のご相談」: nút đỏ 「相談フォームへ」 (`#`).
  - FOR PARTNERS 「パートナー募集」: nút xanh 「パートナー募集について」 (`#`).
- Mascot ở giữa có câu 「どちらからでも、お気軽にどうぞ！」 (từ bên nào cũng được, cứ thoải mái), câu này đang nhấn ý "hai bên ngang nhau".
- Menu header có mục 「パートナー募集」 → `#contact`.

## 3. Output cần đạt (điều kiện hoàn thành)
- [ ] Trên PC/mobile, luồng tư vấn của khách hàng là luồng chính về mặt thị giác.
- [ ] Tuyển đối tác vẫn tìm thấy được và dẫn tới đúng đích đến đang hoạt động.
- [ ] Thứ tự bàn phím, nhãn và việc định tuyến form khớp với đúng đối tượng.
- [ ] PR/preview ghi rõ thay đổi, kết quả kiểm tra PC/mobile và các điểm còn chờ. Không sửa LP.

## 4. Điểm chưa rõ: cần QA khách hàng

- **Q1.** Chọn phương án nào: (a) giữ trong cùng section, thẻ khách hàng to và đối tác thu nhỏ thành dải hoặc link phía dưới; (b) tách đối tác sang trang riêng?
  JA: (a) 同じセクション内で顧客向けを大きくし、パートナー募集は下部の小さな帯・リンクにする、(b) パートナー募集を別ページにする、のどちらがよいですか。
- **Q2.** Nếu chọn trang riêng: nội dung trang đối tác (điều kiện, lợi ích, quy trình…) và URL do ai cung cấp?
  JA: 別ページにする場合、掲載内容（条件・メリット・流れ等）とURLはどなたからいただけますか。
- **Q3.** Đích đến chính thức của nút 「パートナー募集について」 và form đối tác là gì? (hiện đang là `#`)
  JA: 「パートナー募集について」ボタンとパートナー用フォームの正式なリンク先を教えてください（現在未設定）。
- **Q4.** Có giữ mục 「パートナー募集」 trên menu header không?
  JA: ヘッダーメニューの「パートナー募集」は残しますか。
- **Q5.** Form tư vấn và form đối tác tách riêng, hay dùng chung một form có ô chọn loại liên hệ?
  JA: 相談フォームとパートナー用フォームは別々にしますか、それとも1つのフォームで種別を選ぶ形にしますか。
- **Q6.** Câu mascot 「どちらからでも、お気軽にどうぞ！」 đổi thành câu hướng về khách hàng có được không?
  JA: マスコットの吹き出し「どちらからでも、お気軽にどうぞ！」を、顧客向けの文言に変更してよろしいですか。

## 5. Ghi chú triển khai
- Phương án (a) chỉ cần sửa HTML/CSS trong section Contact: thẻ khách hàng chiếm toàn chiều rộng, đối tác thành một dòng phụ.
- Giữ `data-track="contact_partner"`.
