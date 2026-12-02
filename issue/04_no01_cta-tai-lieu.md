# #4 [High][Sales No.01] Thêm CTA "Yêu cầu tài liệu"
> 資料請求CTAの追加 / Add a resource-request CTA

| | |
|---|---|
| Issue | [scuti-asia/ifactis-service-site#4](https://github.com/scuti-asia/ifactis-service-site/issues/4) |
| Ưu tiên | High |
| Nhóm | Luồng liên hệ & hướng dẫn triển khai |
| Phân loại | **B**: làm được nút/bố cục trước; việc phát tài liệu chờ khách (cần PDF) |
| Liên quan | #14 (No.07), #16 (No.09), #24 (No.25) |

## 1. Định nghĩa yêu cầu

**Vị trí:** Toàn site (thiết kế CTA)

**Hiện trạng (Sales báo):** CTA chỉ có loại "Tư vấn" (「相談する」…).

**Vấn đề (góc nhìn Sales):** Người còn ở giai đoạn tìm hiểu thông tin sẽ thấy "tư vấn" là bước hơi nặng.

**Đề xuất của Sales:**
- Thêm một nút dễ bấm như 「サービス資料ダウンロード」 (tải tài liệu dịch vụ) để có điểm chạm với khách còn đang cân nhắc. Vị trí: hero, dưới danh sách sản phẩm, dưới case study…
- Khi tải, yêu cầu nhập **tên công ty và email** để Sales dễ follow-up.

**Cần xác nhận (từ Sales):** Đã có tài liệu dịch vụ dạng PDF để phát chưa?

**Hướng xử lý đề xuất trong issue:**
- Xác nhận với Murata/Sales: file PDF, các trường bắt buộc, cách gửi, thông báo bảo mật, người follow-up.
- Giữ luồng "Tư vấn", thêm luồng phụ "Yêu cầu tài liệu".
- Chỉ hứa "tải về ngay" khi đã có file được duyệt và cơ chế gửi chạy thật. Nếu chưa có thì thống nhất câu chữ kiểu "yêu cầu tài liệu".
- Dùng lại form sẵn có nếu phù hợp. Phân biệt rõ "gửi tài liệu thật" với "chỉ hiển thị form".

## 2. Hiện trạng trong code (01/12/2026)

Các CTA hiện có, tất cả đều dẫn tới tư vấn hoặc xem sản phẩm:

| Vị trí | Text | Đích |
|---|---|---|
| Header | お問い合わせ | `#contact` |
| Hero | 業務改善を相談する / 製品・サービスを見る | `#contact` / `#products` |
| Bảng 工程別 (dòng 個別のご相談) | 相談する | `#contact` |
| Contact | 相談フォームへ / パートナー募集について | **`#` (chưa có form)** |
| Nút cố định mobile | 業務改善を相談する | `#contact` |

- Không có CTA tài liệu và chưa có form nào.
- Tag HubSpot đang để comment trong `<head>` của [index.html](../index.html).
- Mỗi CTA có `data-track` để đo click; nút mới cũng cần có.

## 3. Output cần đạt (điều kiện hoàn thành)
- [ ] File PDF được duyệt và cách yêu cầu/gửi tài liệu được ghi nhận **trước khi** đăng lời hứa "tải về".
- [ ] Người xem phân biệt được "Tư vấn" và "Yêu cầu tài liệu"; cả hai dẫn tới đúng đích trên PC và mobile.
- [ ] Đã kiểm tra theo quy trình test thống nhất: trường bắt buộc (tên công ty, email), validate, trạng thái thành công/lỗi, việc gửi tài liệu thực tế và luồng follow-up.
- [ ] PR/preview ghi rõ thay đổi, kết quả kiểm tra PC/mobile và các điểm kinh doanh còn chờ. Giữ nguyên điều hướng/form liên quan, không sửa LP sản phẩm.

## 4. Điểm chưa rõ: cần QA khách hàng

- **Q1.** Đã có PDF tài liệu dịch vụ được duyệt chưa? Nếu chưa thì khi nào có? Là 1 bộ chung cho cả series hay riêng từng sản phẩm?
  JA: 配布できるサービス資料（PDF）は承認済みのものがありますか。ない場合、いつ頃ご用意いただけますか。シリーズ共通の1冊でしょうか、製品ごとでしょうか。
- **Q2.** Cách gửi tài liệu: (a) tải ngay sau khi gửi form, (b) gửi link tự động qua email, hay (c) Sales gửi thủ công?
  JA: 資料の受け渡し方法は、(a) フォーム送信後にその場でダウンロード、(b) 自動メールでリンク送付、(c) 営業担当から個別送付、のどれを想定されていますか。
- **Q3.** Dùng công cụ form nào (HubSpot Forms hay công cụ khác)? Đã có tài khoản/portal chưa? Dữ liệu lead lưu ở đâu?
  JA: フォームはどのツール（HubSpotフォーム等）を使いますか。アカウントはご用意済みでしょうか。リード情報はどこで管理しますか。
- **Q4.** Trường nhập: chỉ tên công ty + email, hay thêm họ tên, số điện thoại, chức vụ, sản phẩm quan tâm…? Trường nào bắt buộc?
  JA: 入力項目は「会社名・メールアドレス」のみでよいですか。氏名・電話番号・役職・関心のある製品なども必要でしょうか。必須項目はどれですか。
- **Q5.** URL chính sách bảo mật là gì? Có cần checkbox đồng ý không?
  JA: プライバシーポリシーのURLと、同意チェックボックスの要否を教えてください。
- **Q6.** Ai follow-up sau khi có yêu cầu? Mail thông báo nội bộ gửi tới địa chỉ nào?
  JA: 資料請求後のフォロー担当はどなたですか。社内通知メールの送信先を教えてください。
- **Q7.** Đặt nút ở đâu: hero, dưới bảng sản phẩm, dưới case study, cuối phần Voices (#14), nút cố định mobile (#24)? Ở hero, nút tài liệu thay cho nút 「製品・サービスを見る」 hay thêm thành nút thứ 3?
  JA: ボタンの設置場所は、ヒーロー／製品一覧の下／導入事例の下／現場の声の後（#14）／スマホ固定ボタン（#24）のどこにしますか。ヒーローでは「製品・サービスを見る」と差し替えますか、それとも3つ目のボタンとして追加しますか。
- **Q8.** Text nút: 「サービス資料ダウンロード」 hay 「資料請求」 (nếu chưa gửi tự động được)?
  JA: ボタン文言は「サービス資料ダウンロード」と「資料請求」のどちらにしますか（即時ダウンロードができない場合は「資料請求」を想定）。
- **Q9.** Trong lúc chưa có PDF: có muốn đặt trước nút 「資料請求」 dẫn tới form liên hệ chung không, hay chờ đủ PDF mới làm?
  JA: PDFが揃うまでの間、「資料請求」ボタンを先に設置して共通の問い合わせフォームへつなぐ形にしますか。それともPDF準備後にまとめて公開しますか。

## 5. Ghi chú triển khai
- **Làm trước được:** style nút phụ (secondary), vị trí đặt trên preview, `data-track` mới (ví dụ `hero_resource`, `products_resource`).
- **Chưa được làm:** đăng câu "ダウンロード" khi chưa có file và cơ chế gửi thật.
