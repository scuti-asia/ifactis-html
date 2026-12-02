# #7 [High][Sales No.04] Case study: bộ thông tin & cách thể hiện hiệu quả
> 導入事例の情報項目・効果の見せ方 / Define case-study content and results

| | |
|---|---|
| Issue | [scuti-asia/ifactis-service-site#7](https://github.com/scuti-asia/ifactis-service-site/issues/7) |
| Ưu tiên | High |
| Nhóm | Case study & xác nhận đơn vị cung cấp |
| Phân loại | **B**: dựng được layout có ô số liệu; nội dung và số liệu chờ khách |
| Liên quan | #13 (No.06), #15 (No.08) |

## 1. Định nghĩa yêu cầu

**Vị trí:** 導入事例 (case study)

**Hiện trạng (Sales báo):** BEFORE/AFTER của case study chỉ có chữ, không có chỗ để đặt số liệu hiệu quả.

**Vấn đề (góc nhìn Sales):** Khi đi bán hàng, "con số" trong case study là thứ thuyết phục nhất. Có số liệu thì khách dễ nghĩ "chỗ mình cũng sẽ có hiệu quả".

**Đề xuất của Sales:** Trình bày case theo luồng **Vấn đề → Nội dung triển khai → Số liệu hiệu quả → Lời người ở hiện trường**, có ô hiển thị số thật to.

**Cần xác nhận (từ Sales):** Lấy số liệu hiệu quả (phỏng vấn phòng Đảm bảo chất lượng…).

**Hướng xử lý đề xuất trong issue:**
- Murata cùng Sales quyết định nội dung. Trước hết thống nhất một **fact sheet** gồm:
  - quyền đăng tên khách hàng;
  - ngành, địa điểm;
  - sản phẩm, công đoạn;
  - vấn đề ban đầu và cách sử dụng thực tế;
  - kết quả đo được và điều kiện đo;
  - trích dẫn thật kèm người nói;
  - ảnh/màn hình được phép dùng;
  - người duyệt.
- Phụ trách kỹ thuật có thể làm preview layout riêng (không công khai) song song.
- Chỉ đăng bằng chứng đã duyệt. Nếu không có số thì thống nhất mô tả định tính đúng sự thật, **không bịa số liệu**.

## 2. Hiện trạng trong code (01/12/2026)
- **Case chính** ([index.html:641](../index.html#L641)):
  - 一井グループ, sản phẩm Vision, 品質・検査, 日本・ベトナム.
  - BEFORE/AFTER chỉ có chữ.
  - Trích dẫn 「“あの人に聞かないと分からない”が、現場から減りました。」, người nói 「品質保証課 課長（**インタビュー内容は仮**）」.
  - Ảnh là placeholder 「撮影予定」; link 「事例を読む」 là `#`.
- **3 thẻ case A/B/C:** dữ liệu mẫu, có ghi chú 「※一井グループ以外の事例は、デザイン用のサンプルです。」. Link 「導入事例をすべて見る」 là `#`.
- **Chưa có ô số liệu.**
- Section 導入実績 ngay sau đang hiển thị `000社＋`, `00.0％以上` và logo giả (liên quan #13).

## 3. Output cần đạt (điều kiện hoàn thành)
- [ ] Murata/Sales duyệt bộ trường thông tin và ít nhất 1 case thật được phép đăng, **hoặc** ghi rõ nội dung còn đang chờ.
- [ ] Mọi con số ghi rõ đơn vị, giai đoạn, mốc so sánh (baseline) và nguồn. Trích dẫn và ảnh có sự cho phép và ghi người nói.
- [ ] Phần công khai chỉ chứa nội dung thật đã duyệt. Chỉ duyệt layout thì **chưa** tính là hoàn thành việc thu thập hay duyệt nội dung.
- [ ] PR/preview ghi rõ thay đổi, kết quả kiểm tra PC/mobile và các điểm còn chờ. Không sửa LP.

## 4. Điểm chưa rõ: cần QA khách hàng

- **Q1.** Case nào sẽ được đăng (tối thiểu 1 case thật)? Case 一井グループ × Vision có phải case chính thức không?
  JA: 掲載する事例はどれになりますか（最低1件の実事例）。一井グループ×Visionの事例を正式な事例として扱ってよいですか。
- **Q2.** Đồng ý bộ trường sau không: tên khách hàng (có được nêu tên?), ngành, quốc gia/địa điểm, sản phẩm/công đoạn, vấn đề ban đầu, nội dung triển khai, kết quả định lượng (đơn vị, giai đoạn, baseline, cách đo), lời khách (người nói, chức danh, có được phép), ảnh/màn hình, người duyệt?
  JA: 事例の掲載項目として、社名（実名可否）・業種・国/拠点・製品/工程・導入前の課題・導入内容・効果の数値（単位・期間・比較基準・測定方法）・お客様の声（発言者・役職・掲載許可）・写真/画面・承認者、でよろしいでしょうか。
- **Q3.** Số liệu hiệu quả đã có chưa, hay đang lấy từ 品質保証課? Khi nào có? Nếu không có số, có chấp nhận mô tả định tính không?
  JA: 効果の数値は取得済みでしょうか、品質保証課へのヒアリング中でしょうか。取得時期の目安と、数値がない場合は定性的な記載でよいかを教えてください。
- **Q4.** Trích dẫn hiện tại là tạm. Có lời phỏng vấn thật không?
  JA: 現在のお客様の声は仮のものです。実際のインタビュー内容はありますか。
- **Q5.** 3 case mẫu A/B/C: ẩn khi công khai cho tới khi có case thật, hay giữ kèm ghi chú 「サンプル」?
  JA: サンプル事例（A社・B社・C社）は、実事例が揃うまで非表示にしますか、それとも「サンプル」表記のまま残しますか。
- **Q6.** Có trang chi tiết case không (URL của 「事例を読む」 / 「導入事例をすべて見る」)? Hay toàn bộ nội dung hiển thị luôn trên trang TOP?
  JA: 事例の詳細ページ（「事例を読む」「導入事例をすべて見る」のリンク先）はありますか。それともTOPページ内にすべて掲載しますか。
- **Q7.** Lịch chụp ảnh nhà máy 一井 cho case (đang ghi 「撮影予定」)?
  JA: 事例用の一井グループ工場の写真撮影（「撮影予定」）はいつ頃でしょうか。
- **Q8.** Section 導入実績 (000社, 00.0%, logo giả, danh sách ngành): có số và logo thật không? Nếu chưa thì có ẩn section này trước khi công khai không?
  JA: 「導入実績」セクション（000社・00.0%・ダミーロゴ・業界一覧）は実数・実ロゴがありますか。ない場合、公開前に非表示にしますか。

## 5. Ghi chú triển khai
- **Làm trước được:** layout case theo 4 bước, có ô "số to" (KPI) để trống hoặc ẩn khi chưa có dữ liệu, chỉ trên preview.
- **Không được làm:** điền số ví dụ vào bản công khai.
