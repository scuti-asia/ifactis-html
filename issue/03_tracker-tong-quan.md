# #3 Tracker: Cải thiện site tổng hợp theo 23 góp ý của Sales
> 総合サイト改善23件 / General-site improvements (Japanese + English)

| | |
|---|---|
| Issue | [scuti-asia/ifactis-service-site#3](https://github.com/scuti-asia/ifactis-service-site/issues/3) |
| Người tạo / ngày | muratak-scuti · 27/11/2026 |
| Site mục tiêu | https://ifactis-html.vercel.app/ |
| Repo code | https://github.com/scuti-asia/ifactis-html (repo này) |
| Ngày đối chiếu code | 01/12/2026 (local = `origin/master`, commit `a4eab2a init`) |

---

## 1. Định nghĩa yêu cầu (bản dịch)

### Mục đích
Quản lý 23 góp ý của Sales cho **site tổng hợp tiếng Nhật**. Mỗi issue con ghi: nguyên văn tiếng Nhật, bản dịch tiếng Anh, phương án đề xuất, điểm cần xác nhận và điều kiện hoàn thành. Làm từ mục High trước.

### Cách tổ chức công việc
- Issue con được tách ra **chỉ để truy vết** nguyên văn góp ý và điều kiện hoàn thành. **Không** yêu cầu 23 luồng việc riêng hay 23 PR.
- Tiến độ và câu hỏi chung ghi ở #3. Toàn bộ thay đổi của site tổng hợp có thể gộp vào **1 PR**.
- 4 nhóm công việc (vẫn ưu tiên High trước):

| Nhóm | Sales No |
|---|---|
| Cách trình bày & mô tả sản phẩm | 3, 5, 6, 8, 12, 15, 18 |
| Luồng liên hệ & hướng dẫn triển khai | 1, 2, 7, 9, 10, 11, 25 |
| Case study & xác nhận đơn vị cung cấp | 4, 17 |
| Chữ, bố cục, cách ghi | 13, 14, 20, 21, 22, 23, 24 |

- Mô tả PR phải liệt kê **các Sales No đã xử lý và kết quả kiểm tra**. Mục còn chờ số liệu, tài liệu hay case study được duyệt thì **ghi rõ là chưa xong, không đánh dấu hoàn thành**. Không cần cập nhật tiến độ ở từng issue con, chỉ tổng hợp ở #3.

### Phạm vi
- Repo `ifactis-service-site` (private) chỉ là nơi quản lý góp ý, **không phải nơi sửa code**. Nơi sửa là repo public `ifactis-html`. Không nhầm với app EmDash/CMS trong repo private.
- **Chỉ site tổng hợp.** Loại No.16 và No.19 (chỉ liên quan LP sản phẩm). No.17/18/20 có nhắc tới LP nhưng chỉ sửa phía site tổng hợp. Không sửa LP, không coi PR #20 phía LP là đã xong các mục này.

### Phân vai
- **村田さん (Murata):** xác nhận ý định câu chữ tiếng Nhật và mức ưu tiên; tổng hợp xác nhận fact từ Sales và phụ trách sản phẩm; cùng Sales quyết định nội dung case study.
- **Phụ trách kỹ thuật:** thống nhất với Canh. Những sửa đổi rõ ràng có thể làm trước. Spec mơ hồ, số liệu hay cam kết chưa chốt thì phải xác nhận rồi mới đăng. Assignee và lịch trên GitHub chưa được set.
- Tổng: High 8, Medium 13, Low 2. Các mục chồng nhau (No.5/15, No.3/18/23) có thể chung PR nhưng vẫn kiểm tra theo điều kiện riêng của từng mục. **Đề xuất trong issue không phải là chức năng hay cam kết kinh doanh đã được duyệt.**

### Nguồn
- Google Sheet góp ý của Sales (25 dòng). Sheet **「改行チェック」 chưa lấy được**.
- Phần "hiện trạng" là do Sales báo, không phải số đo độc lập lúc tạo issue.

### Bước đầu
- No.3/15/21/22: chuẩn bị preview (mô tả sản phẩm, hero, độ dễ đọc) song song với việc xác nhận câu chữ.
- No.1 (PDF và cách phát), No.2 (quy trình, thời gian triển khai), No.4 (bằng chứng case study), No.17 (tên đơn vị cung cấp) cần phía kinh doanh xác nhận; Murata tổng hợp. Bố cục có thể review tách riêng khỏi việc duyệt fact.

---

## 2. Hiện trạng code (đối chiếu 01/12/2026)
- Chưa có nhánh làm việc; local đang trùng `origin/master`.
- Đo nhanh bằng Chrome headless:
  - 112 chỗ chữ < 13px; 77 chỗ chữ không đạt độ tương phản 4.5:1 (chi tiết ở #10, #11).
  - `word-break: auto-phrase` chỉ áp cho tiêu đề ([style.css:74](../assets/css/style.css#L74)).
  - Ở 320px trang tràn ngang 6px.
  - Nút CTA ở hero bị khuất dưới màn hình đầu ở 320×568.
- Site có **bản tiếng Anh** (chuyển ngữ bằng [assets/js/i18n.js](../assets/js/i18n.js)), trong khi issue chỉ nói tới tiếng Nhật.
- Đang công khai nhiều **dữ liệu tạm**:
  - Phần 導入実績 ghi `000社＋`, `00.0％以上`, logo giả.
  - Case A/B/C là mẫu; news mẫu; sự kiện 「名称仮」.
  - Footer 「運営会社名・所在地は確定後に掲載」.
  - Nhiều link `href="#"` (form tư vấn, partner, SNS, 事例を読む, 一覧へ).

---

## 3. Output cần đạt (toàn bộ đợt)
- [ ] 1 PR vào `ifactis-html`. Mô tả PR liệt kê từng Sales No: đã làm gì và kết quả kiểm tra PC/mobile (320 / 390 / 768 / 1440px).
- [ ] Mục còn chờ phía kinh doanh giữ OPEN, ghi rõ đang chờ thông tin gì.
- [ ] Không sửa LP sản phẩm. Không đăng số liệu hay cam kết chưa được duyệt.
- [ ] Cập nhật tiến độ tổng hợp ở #3.

---

## 4. Bảng tổng hợp 23 mục

Phân loại:
- **A**: làm được ngay, không cần chờ khách (có thể cần khách chọn phương án).
- **B**: làm được khung/bố cục trước, nội dung chờ khách duyệt.
- **C**: chờ khách cung cấp thông tin mới làm được.

| Issue | Sales No | Ưu tiên | Nội dung | Phân loại | File |
|---|---|---|---|---|---|
| #4 | 01 | High | Thêm CTA "Yêu cầu tài liệu" | B | [04_no01_cta-tai-lieu.md](04_no01_cta-tai-lieu.md) |
| #5 | 02 | High | Quy trình & thời gian triển khai | B | [05_no02_quy-trinh-trien-khai.md](05_no02_quy-trinh-trien-khai.md) |
| #6 | 03 | High | Chọn sản phẩm theo vấn đề hiện trường | B | [06_no03_chon-san-pham-theo-van-de.md](06_no03_chon-san-pham-theo-van-de.md) |
| #7 | 04 | High | Case study: bộ thông tin & số liệu hiệu quả | B | [07_no04_case-study.md](07_no04_case-study.md) |
| #8 | 15 | High | Ấn tượng đầu tiên: hiểu ngay site về dịch vụ gì | B | [08_no15_an-tuong-dau-tien.md](08_no15_an-tuong-dau-tien.md) |
| #9 | 17 | High | Thống nhất tên đơn vị cung cấp | C | [09_no17_don-vi-cung-cap.md](09_no17_don-vi-cung-cap.md) |
| #10 | 21 | High | Tăng cỡ chữ thân bài & chữ phụ | A | [10_no21_co-chu.md](10_no21_co-chu.md) |
| #11 | 22 | High | Tăng độ tương phản chữ xám | A | [11_no22_do-tuong-phan.md](11_no22_do-tuong-phan.md) |
| #12 | 05 | Medium | Câu mô tả dịch vụ ở hero | C | [12_no05_mo-ta-dich-vu-hero.md](12_no05_mo-ta-dich-vu-hero.md) |
| #13 | 06 | Medium | Số liệu ở hero: căn cứ & cụ thể hơn | B | [13_no06_so-lieu-hero.md](13_no06_so-lieu-hero.md) |
| #14 | 07 | Medium | Sau phần Voices: dẫn tới hành động tiếp theo | A/B | [14_no07_hanh-dong-sau-voices.md](14_no07_hanh-dong-sau-voices.md) |
| #15 | 08 | Medium | Sắp lại thứ tự section để tới sản phẩm sớm hơn | A | [15_no08_thu-tu-section.md](15_no08_thu-tu-section.md) |
| #16 | 09 | Medium | Kênh liên hệ & thời gian phản hồi | C | [16_no09_kenh-lien-he.md](16_no09_kenh-lien-he.md) |
| #17 | 10 | Medium | Ưu tiên luồng liên hệ của khách hàng | A | [17_no10_uu-tien-lien-he-khach-hang.md](17_no10_uu-tien-lien-he-khach-hang.md) |
| #18 | 11 | Medium | Thêm FAQ trước khi triển khai | B | [18_no11_faq.md](18_no11_faq.md) |
| #19 | 12 | Medium | Cụ thể hóa cách dùng AI theo sản phẩm | C | [19_no12_ung-dung-ai.md](19_no12_ung-dung-ai.md) |
| #20 | 18 | Medium | Thống nhất mô tả sản phẩm trên site | C | [20_no18_thong-nhat-mo-ta-san-pham.md](20_no18_thong-nhat-mo-ta-san-pham.md) |
| #21 | 20 | Medium | Cải thiện xuống dòng tiếng Nhật | A | [21_no20_xuong-dong-tieng-nhat.md](21_no20_xuong-dong-tieng-nhat.md) |
| #22 | 23 | Medium | Bảng 工程別: dễ đọc hơn | A | [22_no23_bang-cong-doan.md](22_no23_bang-cong-doan.md) |
| #23 | 24 | Medium | Nhãn section: tiếng Nhật làm chính | A | [23_no24_nhan-section-tieng-nhat.md](23_no24_nhan-section-tieng-nhat.md) |
| #24 | 25 | Medium | Mobile: thấy CTA ngay màn hình đầu | A | [24_no25_cta-hero-mobile.md](24_no25_cta-hero-mobile.md) |
| #25 | 13 | Low | Chỉnh giọng câu hỏi ở phần Voices | A (chờ duyệt câu) | [25_no13_cau-hoi-voices.md](25_no13_cau-hoi-voices.md) |
| #26 | 14 | Low | Bỏ câu hướng dẫn trùng ở bảng 工程 | A | [26_no14_huong-dan-trung-lap.md](26_no14_huong-dan-trung-lap.md) |

---

## 5. Điểm chưa rõ chung: cần QA khách hàng

- **Q1. Bản tiếng Anh:** Site có chế độ tiếng Anh. Khi sửa câu chữ hoặc cấu trúc tiếng Nhật, có cập nhật bản tiếng Anh cùng lúc không? Ai dịch và duyệt bản tiếng Anh?
  JA: 本サイトには英語表示もあります。日本語の文言・構成を変更する際、英語版も同時に更新しますか。英語の翻訳・確認はどなたが担当されますか。
- **Q2. Review & deploy:** Ai review/duyệt PR và preview? Sau khi duyệt, ai merge và deploy lên `ifactis-html.vercel.app`?
  JA: PR・プレビューの確認はどなたが行いますか。承認後、`ifactis-html.vercel.app` への反映（マージ・デプロイ）はどなたが行いますか。
- **Q3. Sheet 「改行チェック」:** Xin cấp quyền xem (phần liên quan site tổng hợp) để xử lý #21.
  JA: 「改行チェック」シート（総合サイト分）の閲覧権限をいただけますか（#21 対応のため）。
- **Q4. Dữ liệu tạm đang công khai:** 000社, logo giả, case mẫu A/B/C, news mẫu, sự kiện 「名称仮」, link `#`. Có muốn ẩn đi cho tới khi có dữ liệu thật không?
  JA: 現在、仮の数値（000社など）・ダミーロゴ・サンプル事例・サンプルニュース・「名称仮」のイベント・リンク未設定（#）が公開状態です。実データが揃うまで非表示にしますか。
- **Q5. Thời hạn:** Có deadline hoặc mốc phát hành không (ví dụ trước seminar ngày 10/12)?
  JA: 対応の期限や公開の目標日はありますか（例：12月10日のセミナー前など）。
- **Q6. Form & công cụ đo:** Form tư vấn / partner / yêu cầu tài liệu sẽ dùng công cụ gì (HubSpot Forms…)? Đã có tài khoản chưa? GA4, HubSpot, Clarity hiện đang để comment trong `<head>`; khi nào gắn ID thật?
  JA: 相談・パートナー・資料請求の各フォームはどのツール（HubSpotフォーム等）を使いますか。アカウントは用意済みでしょうか。また、GA4・HubSpot・Clarityのタグ（現在は未設定）の正式IDはいつ頃いただけますか。
- **Q7. Ảnh:** Ảnh hero và các ảnh 「イメージ写真」 hiện là ảnh minh họa. Có lịch chụp ảnh thật ở nhà máy 一井 không (ảnh 「撮影予定」)?
  JA: ヒーローや「イメージ写真」は現在仮の写真です。一井グループ工場での撮影予定（「撮影予定」の箇所）はいつ頃でしょうか。
