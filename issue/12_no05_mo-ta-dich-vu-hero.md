# #12 [Medium][Sales No.05] Câu mô tả dịch vụ ở hero
> ヒーローのサービス説明 / Clarify the service in the hero

| | |
|---|---|
| Issue | [scuti-asia/ifactis-service-site#12](https://github.com/scuti-asia/ifactis-service-site/issues/12) |
| Ưu tiên | Medium |
| Nhóm | Cách trình bày & mô tả sản phẩm |
| Phân loại | **C**: chờ khách duyệt câu chữ và fact |
| Liên quan | #8 (No.15), #9 (No.17), #24 (No.25) |

## 1. Định nghĩa yêu cầu

**Vị trí:** Hero

**Hiện trạng (Sales báo):** Câu chính 「現場の職人知を、誰でも使える仕組みに。」 (biến tri thức tay nghề ở hiện trường thành cơ chế ai cũng dùng được).

**Vấn đề (góc nhìn Sales):** Câu hay và dễ nhớ. Nhưng người xem lần đầu khó hiểu đây là dịch vụ gì (hệ thống? tư vấn?).

**Đề xuất của Sales:** Bổ sung bằng câu phụ cụ thể, ví dụ:
> 「生産管理・作業指示・検査・在庫・出荷まで。工場の“人頼み”を減らす現場向けシステムを、自動車部品メーカーが自社工場で使い込んでから提供しています。」
> (Từ quản lý sản xuất, chỉ thị công việc, kiểm tra, tồn kho đến xuất hàng. Một nhà sản xuất linh kiện ô tô cung cấp các hệ thống cho hiện trường giúp giảm "phụ thuộc vào người", sau khi đã dùng kỹ trong chính nhà máy của mình.)

**Cần xác nhận (từ Sales):** (để trống)

**Hướng xử lý đề xuất trong issue:**
- Định hướng hero làm cùng No.15 (#8).
- Giữ vấn đề và kết quả cho hiện trường làm trung tâm; một câu phụ ngắn giải thích loại dịch vụ và phạm vi.
- Mọi câu nói về **ai phát triển, dùng ở đâu, dùng nhiều tới mức nào** phải được Murata/phụ trách sản phẩm xác nhận.
- Không biến câu mẫu thành tuyên bố kinh doanh đã xác minh.

## 2. Hiện trạng trong code (01/12/2026)
- Badge ([index.html:164](../index.html#L164)): 「製造業がつくった、製造業のためのソリューション」.
- H1: 「現場の職人知を、誰でも使える仕組みに。」.
- Lead ([index.html:175](../index.html#L175)): 「自動車部品メーカーの一井グループが、自分たちの工場で困り、試し、磨いてきた製造業向けソリューションです。」. Câu này đã có ý "nhà sản xuất làm ra", nhưng chưa nói đây là **hệ thống** và **phạm vi nghiệp vụ**.
- Trên mobile, hero đã gần chiếm hết màn hình đầu (xem #24). Câu phụ dài thêm sẽ đẩy CTA xuống dưới.

## 3. Output cần đạt (điều kiện hoàn thành)
- [ ] Hero (đã duyệt) giải thích được loại dịch vụ và công việc nó hỗ trợ.
- [ ] Các câu về "xuất phát từ nhà sản xuất" và "đang dùng thực tế" có nguồn fact rõ ràng.
- [ ] Câu chữ vẫn dễ đọc và CTA vẫn thấy được ở các kích thước mobile đã thống nhất.
- [ ] PR/preview ghi rõ thay đổi, kết quả kiểm tra PC/mobile và các điểm còn chờ. Không sửa LP.

## 4. Điểm chưa rõ: cần QA khách hàng

- **Q1.** Dùng nguyên câu phụ Sales đề xuất, hay viết lại? Ai viết và ai duyệt?
  JA: 営業案のサブコピー「生産管理・作業指示・検査・在庫・出荷まで。…」をそのまま使いますか、それとも書き直しますか。作成・承認はどなたが担当されますか。
- **Q2.** Xin xác nhận các fact trong câu:
  - (a) Dịch vụ là "現場向けシステム" (hệ thống). Có bao gồm tư vấn hay hỗ trợ triển khai không?
  - (b) "自社工場で使い込んでから提供": **tất cả** sản phẩm đều đã dùng ở nhà máy 一井 chưa?
  - (c) Phạm vi "生産管理・作業指示・検査・在庫・出荷" có đúng không?

  JA: 次の内容をご確認ください。(a) サービスは「現場向けシステム」ですか。導入支援・コンサルティングも含みますか。(b)「自社工場で使い込んでから提供」は全製品に当てはまりますか。(c)「生産管理・作業指示・検査・在庫・出荷」という対象業務の範囲は正しいですか。
- **Q3.** Câu phụ **thay** lead hiện tại hay **thêm** vào? Trên mobile CTA cần thấy ở màn hình đầu (#24), nên câu phụ dài tối đa bao nhiêu?
  JA: サブコピーは現在のリード文と差し替えますか、追加しますか。スマホでは最初の画面にボタンを収める必要があるため（#24）、文字数の上限も合わせてご相談させてください。
- **Q4.** Badge 「製造業がつくった、製造業のためのソリューション」 có giữ không?
  JA: バッジ「製造業がつくった、製造業のためのソリューション」は残しますか。
- **Q5.** Bản tiếng Anh của hero có cập nhật cùng lúc không?
  JA: ヒーローの英語版も同時に更新しますか。

## 5. Ghi chú triển khai
- Chỉ sửa text trong [index.html](../index.html) (và key tương ứng trong [i18n.js](../assets/js/i18n.js) nếu cập nhật EN). Kiểm tra lại vị trí CTA trên mobile sau khi đổi.
- **Chưa làm** cho tới khi có câu được duyệt.
