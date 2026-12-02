# #24 [Medium][Sales No.25] Mobile: thấy CTA ngay ở màn hình đầu tiên
> スマホの初期画面でCTAを見せる / Keep the mobile hero CTA visible

| | |
|---|---|
| Issue | [scuti-asia/ifactis-service-site#24](https://github.com/scuti-asia/ifactis-service-site/issues/24) |
| Ưu tiên | Medium |
| Nhóm | Luồng liên hệ & hướng dẫn triển khai |
| Phân loại | **A**: làm được ngay (cần khách chốt các kích thước màn hình mục tiêu) |
| Liên quan | #4 (No.01), #12 (No.05), #8 (No.15), #21 (No.20), #10 (No.21) |

## 1. Định nghĩa yêu cầu

**Vị trí:** Hero (điện thoại)

**Hiện trạng (Sales báo):** Trên điện thoại, ảnh và copy gần như lấp đầy màn hình đầu; nút 「業務改善を相談する」 nằm sát mép dưới màn hình.

**Vấn đề (góc nhìn Sales):** Copy to và ấn tượng. Nhưng nếu nút hiện rõ ngay màn hình đầu thì người xem dễ bấm hơn.

**Đề xuất của Sales:**
- Trên điện thoại, thu gọn khoảng trống phía trên và phần animation 「勘」 để nút nằm trọn trong màn hình đầu.
- Cũng có thể cố định nút 「相談する」 ở đáy màn hình.

**Cần xác nhận (từ Sales):** (để trống)

**Hướng xử lý đề xuất trong issue:**
- Thống nhất các **chiều cao** màn hình mobile đại diện, không chỉ chiều rộng.
- Trước hết chỉnh khoảng cách, media và animation của hero, vẫn giữ copy dễ đọc. Nút cố định là **tùy chọn**, chỉ dùng nếu giúp tiếp cận tốt hơn mà không che nội dung.
- Phối hợp No.1/5/15. **Không ép chữ nhỏ đi** chỉ để vừa màn hình đầu.

## 2. Hiện trạng trong code: số đo thực tế (01/12/2026, Chrome)

| Viewport | Vị trí nút 「業務改善を相談する」 (top–bottom) | Kết quả |
|---|---|---|
| 390 × 844 | 602–660px | Thấy trọn |
| 375 × 667 | 597–655px | Thấy trọn (sát mép dưới) |
| 320 × 568 | 613–671px | **Bị khuất dưới màn hình đầu** |

- Số đo trên không tính thanh công cụ của trình duyệt thật (Safari, Chrome mobile), nên thực tế còn thiếu chỗ hơn.
- Hero mobile gồm: badge → H1 3 dòng → animation hoán đổi 勘→判断基準… (`.fv-swap`) → lead → 2 nút.
- **Nút cố định ở đáy màn hình đã có** (`.sp-cta`, [index.html:960](../index.html#L960)) nhưng chỉ hiện sau khi cuộn quá 640px ([main.js:16](../assets/js/main.js#L16)).

## 3. Output cần đạt (điều kiện hoàn thành)
- [ ] Ở các viewport mobile đã thống nhất (gồm chiều rộng 320/390px), nút CTA chính thấy trọn ngay màn hình đầu, không bị chồng hay cắt.
- [ ] Đã tính tới text dài hơn, thanh trình duyệt và vùng an toàn (safe area). Nút cố định (nếu dùng) không che nội dung, ô form hay footer.
- [ ] Link tư vấn hoạt động bằng chạm và bàn phím. Animation tôn trọng cài đặt giảm chuyển động.
- [ ] PR/preview ghi rõ thay đổi, kết quả kiểm tra PC/mobile và các điểm còn chờ. Không sửa LP.

## 4. Điểm chưa rõ: cần QA khách hàng

- **Q1.** Danh sách viewport mục tiêu: 320×568 (iPhone SE đời 1) có cần hỗ trợ không? Ngoài ra 375×667 (SE 2/3), 390×844 (iPhone 12–15), 360×800 (Android phổ biến)? Có tính cả thanh trình duyệt không?
  JA: 対象とする画面サイズを教えてください。320×568（初代iPhone SE）も対象ですか。その他、375×667（iPhone SE 第2/3世代）・390×844（iPhone 12〜15）・360×800（一般的なAndroid）でよろしいですか。ブラウザのアドレスバー等を含めた実表示領域で判断しますか。
- **Q2.** Chọn phương án: (a) thu gọn khoảng trống và animation trong hero, (b) cho nút cố định hiện ngay từ đầu (không chờ cuộn 640px), hay (c) cả hai?
  JA: 対応方法は、(a) ヒーローの余白・アニメーションを詰める、(b) 画面下の固定ボタンを最初から表示する（現在は640pxスクロール後に表示）、(c) 両方、のどれがよいですか。
- **Q3.** Nút cố định: chỉ 1 nút 「相談」, hay 2 nút (相談 + 資料請求 khi có #4)? Có ẩn khi tới phần Contact hoặc footer không?
  JA: 固定ボタンは「相談」の1つのみですか、資料請求（#4）準備後は2つにしますか。お問い合わせ欄やフッター表示時には隠しますか。
- **Q4.** Trên màn hình nhỏ, có chấp nhận rút gọn hoặc ẩn animation 「勘→判断基準」 không?
  JA: 小さい画面では「勘→判断基準」のアニメーションを簡略化・非表示にしてもよろしいですか。
- **Q5.** Nút thứ hai 「製品・サービスを見る」 cũng phải thấy ở màn hình đầu, hay chỉ cần nút tư vấn?
  JA: 2つ目のボタン「製品・サービスを見る」も最初の画面に収める必要がありますか。相談ボタンのみでよいですか。

## 5. Ghi chú triển khai
- Đo lại sau khi có câu phụ hero (#12) vì text dài thêm sẽ đẩy nút xuống.
- Thêm `padding-bottom: env(safe-area-inset-bottom)` cho nút cố định và kiểm tra lại footer không bị che.
