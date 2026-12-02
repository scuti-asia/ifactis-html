# #9 [High][Sales No.17] Thống nhất tên đơn vị cung cấp trên site tổng hợp
> 総合サイトの提供元表記を統一 / Align provider wording on the general site

| | |
|---|---|
| Issue | [scuti-asia/ifactis-service-site#9](https://github.com/scuti-asia/ifactis-service-site/issues/9) |
| Ưu tiên | High |
| Nhóm | Case study & xác nhận đơn vị cung cấp |
| Phân loại | **C**: chờ khách cung cấp tên chính thức |
| Liên quan | #12 (No.05), #13 (No.06), #16 (No.09), #8 (No.15) |

## 1. Định nghĩa yêu cầu

**Vị trí:** Toàn site (cách ghi đơn vị vận hành)

**Hiện trạng (Sales báo):**
- Site ghi 「運営：一井グループ」 (vận hành: 一井グループ).
- LP sản phẩm ghi 「開発・提供：株式会社スクーティー（一井のグループ企業）」 (phát triển và cung cấp: Scuti, công ty thuộc tập đoàn 一井).

**Vấn đề (góc nhìn Sales):** Site và LP ghi đơn vị vận hành khác nhau nên một số khách có thể bối rối.

**Đề xuất của Sales:**
- Thống nhất cách ghi, ví dụ 「開発・提供：株式会社スクーティー（自動車部品メーカー一井のグループ企業）」.
- Việc sản phẩm đang được dùng ở nhà máy 一井 là điểm mạnh có thể đưa ra làm thành tích.

**Cần xác nhận (từ Sales):** Đơn vị cung cấp chính thức và đầu mối liên hệ.

**Hướng xử lý đề xuất trong issue:**
- Xác nhận với Murata/Sales cách ghi pháp lý/đơn vị cung cấp và người phụ trách tiếp nhận liên hệ, rồi **chỉ sửa site tổng hợp**.
- Quan hệ với 一井 để dạng ghi chú phụ (ví dụ ở footer).
- Cách ghi trên LP chỉ để tham chiếu cho thống nhất, không sửa LP trong issue này.
- Mọi câu nói về việc "đang sử dụng thực tế" phải được xác nhận riêng.

## 2. Hiện trạng trong code (01/12/2026)
- Footer ([index.html:890](../index.html#L890)): 「運営：一井グループ<br>（運営会社名・所在地は確定後に掲載）」.
- Lead hero ([index.html:175](../index.html#L175)) và section 製造業から生まれた理由 nhắc tới 一井グループ như đơn vị tạo ra iFactiS.
- Chưa có chỗ nào ghi 株式会社スクーティー.
- Copyright: 「© 2026 iFactiS」.

## 3. Output cần đạt (điều kiện hoàn thành)
- [ ] Murata duyệt cách ghi đơn vị cung cấp và đầu mối liên hệ.
- [ ] Mọi vị trí liên quan trên site tổng hợp dùng cùng một cách ghi, link tới trang tổ chức hợp lệ.
- [ ] Quan hệ công ty không lấn át thông điệp về hiện trường/dịch vụ. File LP không bị thay đổi.
- [ ] PR/preview ghi rõ thay đổi, kết quả kiểm tra PC/mobile và các điểm còn chờ.

## 4. Điểm chưa rõ: cần QA khách hàng

- **Q1.** Cách ghi chính thức là gì? Ví dụ 「開発・提供：株式会社スクーティー（自動車部品メーカー一井のグループ企業）」 có đúng và được duyệt không? Nên ghi 「一井」, 「一井グループ」 hay tên pháp nhân chính xác?
  JA: 正式な表記を教えてください。例「開発・提供：株式会社スクーティー（自動車部品メーカー一井のグループ企業）」で正しいでしょうか。「一井」「一井グループ」、または正式な法人名のどれで記載すべきですか。
- **Q2.** Có cần phân biệt "運営" (đơn vị vận hành site) và "開発・提供" (đơn vị phát triển/cung cấp sản phẩm) không? Ví dụ site do 一井 vận hành, còn sản phẩm do スクーティー cung cấp?
  JA: 「運営」（サイト運営者）と「開発・提供」（製品の提供元）を分けて記載する必要はありますか（例：サイト運営は一井、製品提供はスクーティー）。
- **Q3.** Tên công ty, địa chỉ và URL trang công ty (để đặt link) hiển thị ở footer là gì?
  JA: フッターに記載する会社名・所在地・会社サイトのURL（リンク先）を教えてください。
- **Q4.** Đơn vị chính thức tiếp nhận liên hệ là đơn vị nào? (liên quan #16)
  JA: 正式なお問い合わせ窓口（受付部署・会社）はどちらになりますか（#16と関連）。
- **Q5.** Hiển thị ở đâu: chỉ footer, hay cả gần hero hoặc phần Contact?
  JA: 提供元の表記はフッターのみでよいですか。ヒーロー付近やお問い合わせ欄にも記載しますか。
- **Q6.** Có được dùng câu "đang sử dụng ở nhà máy 一井" làm thành tích không? Phạm vi thế nào (nhà máy nào, nước nào, sản phẩm nào)?
  JA: 「一井の工場で実際に使用している」ことを実績として記載してよいですか。対象範囲（どの工場・国・製品か）を教えてください。
- **Q7.** Copyright 「© 2026 iFactiS」 giữ nguyên hay đổi thành tên công ty?
  JA: コピーライト表記「© 2026 iFactiS」はこのままでよいですか。会社名に変更しますか。

## 5. Ghi chú triển khai
- Chỉ cần sửa text (footer, có thể thêm 1 dòng gần Contact), kèm câu tiếng Anh tương ứng trong [i18n.js](../assets/js/i18n.js) nếu cập nhật bản EN.
- **Chưa làm** cho tới khi có câu chữ được duyệt.
