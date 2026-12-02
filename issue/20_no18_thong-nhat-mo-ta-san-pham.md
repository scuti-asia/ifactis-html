# #20 [Medium][Sales No.18] Thống nhất mô tả sản phẩm trên site tổng hợp
> 総合サイト内の製品説明を統一 / Standardize general-site product descriptions

| | |
|---|---|
| Issue | [scuti-asia/ifactis-service-site#20](https://github.com/scuti-asia/ifactis-service-site/issues/20) |
| Ưu tiên | Medium |
| Nhóm | Cách trình bày & mô tả sản phẩm |
| Phân loại | **C**: chờ khách cung cấp danh sách mô tả chuẩn cho 9 sản phẩm |
| Liên quan | #6 (No.03), #19 (No.12), #22 (No.23) |

## 1. Định nghĩa yêu cầu

**Vị trí:** Toàn site (thống nhất câu chữ)

**Hiện trạng (Sales báo):** Câu mô tả ngắn của cùng một sản phẩm khác nhau tùy chỗ. Ví dụ Vision: trên site là 「カメラによる見守り」 (giám sát bằng camera), còn ở footer LP Knowledge là 「顔認証と動作検知」 (nhận diện khuôn mặt và phát hiện động tác).

**Vấn đề (góc nhìn Sales):** Mô tả khác nhau tùy chỗ có thể khiến khách có ấn tượng khác nhau về sản phẩm.

**Đề xuất của Sales:** Thống nhất câu mô tả ngắn của từng sản phẩm để site, LP và tài liệu Sales đồng bộ.

**Cần xác nhận (từ Sales):** Câu chữ và mô tả sản phẩm chính thức.

**Hướng xử lý đề xuất trong issue:**
- Cùng Murata/phụ trách sản phẩm thống nhất **một vai trò tiếng Nhật chuẩn (ngắn) và mô tả chức năng đã xác minh** cho cả 9 sản phẩm.
- Áp dụng cho **mọi vị trí trên site tổng hợp** (thẻ, bảng 工程, nội dung liên quan).
- Ghi lại các chỗ khác biệt ở LP/tài liệu Sales để tham khảo, **không sửa** các tài liệu đó trong issue này.
- Làm cùng No.3 (#6). Không áp dụng chức năng chưa được hỗ trợ chỉ để khớp với câu cũ của Vision.

## 2. Hiện trạng trong code (01/12/2026)

Mô tả sản phẩm xuất hiện ở các chỗ sau:
- **Bảng 工程別ソリューション:** nhãn vai trò (`pm-pcat`) và pill theo công đoạn (xem bảng dưới).
- **Footer:** chỉ có tên sản phẩm (link LP), không có mô tả.
- **Bản tiếng Anh** ([i18n.js](../assets/js/i18n.js), các key `pr.*.cat`, `pm.*.*`): có bản dịch riêng của các nhãn này.
- **Case study:** badge sản phẩm (Vision, Nexus).

| Sản phẩm | Vai trò hiện tại trên site | Pill theo công đoạn |
|---|---|---|
| Nexus | 生産管理 | 受注・計画 / 材料手配 / 進捗・実績 / 納品・原価 |
| WorkTag | 生産計画・作業指示 | 生産計画 / 作業指示タグ |
| TalentLine | 人員配置 | 必要人数 / 人員配置 |
| StockCore | 材料・在庫管理 | 計量・置き場 / 使用量・歩留まり |
| Vision | **カメラによる見守り** (LP Knowledge: 顔認証と動作検知) | 作業の見守り / 検査抜けの検知 |
| Knowledge | ナレッジ検索 | 規格・報告書 / 異常時の初動 |
| MoveX | 自動搬送 | 空容器の供給 / 完成品の搬送 |
| LabelPro | 納入ラベル発行 | 納入ラベル発行 |
| SmartPackage | パレット・通い箱管理 | 生産情報と紐づけ / 出荷・返却の記録 |

## 3. Output cần đạt (điều kiện hoàn thành)
- [ ] Có danh sách câu chữ đã duyệt cho 9 sản phẩm.
- [ ] Mọi vị trí trên site tổng hợp dùng đúng ý nghĩa đã duyệt; nếu diễn đạt khác theo ngữ cảnh thì ghi lại.
- [ ] Không kèm thay đổi LP hay tài liệu Sales. Các khác biệt chéo giữa các site chưa giải quyết được liệt kê rõ.
- [ ] PR/preview ghi rõ thay đổi, kết quả kiểm tra PC/mobile và các điểm còn chờ.

## 4. Điểm chưa rõ: cần QA khách hàng

- **Q1.** Xin danh sách mô tả chuẩn cho 9 sản phẩm (vai trò 1 dòng + mô tả ngắn), kèm người duyệt. Dùng chung với câu hỏi Q1 của #6.
  JA: 9製品の正式な説明文（1行の役割＋短い説明）と承認者を教えてください（#6のQ1と共通）。
- **Q2.** Nguồn chuẩn lấy từ đâu: LP sản phẩm, tài liệu Sales, hay viết mới?
  JA: 正とする文言の出典は、製品LP・営業資料・新規作成のどれになりますか。
- **Q3.** Vision: mô tả đúng là gì? 「カメラによる見守り」, 「検査抜けの検知」 hay 「顔認証と動作検知」?
  JA: Visionの正しい説明はどれでしょうか（「カメラによる見守り」「検査抜けの検知」「顔認証と動作検知」など）。
- **Q4.** Pill theo công đoạn và việc phân "chính/liên quan" (main/rel) cũng phải theo bộ chuẩn. Ai xác nhận bảng ứng sản phẩm × công đoạn này?
  JA: 工程表の各セルの文言と「主な活用工程／関連する工程」の区分も正式な内容に合わせる必要があります。製品×工程の対応表はどなたに確認すればよいですか。
- **Q5.** Tên hiển thị: 「iFactiS Nexus」 hay 「Nexus」? Có tên tiếng Nhật (katakana) không?
  JA: 製品名の表記は「iFactiS Nexus」と「Nexus」のどちらが正式ですか。カタカナ表記はありますか。
- **Q6.** Issue yêu cầu ghi lại các khác biệt ở LP/tài liệu Sales (không sửa). Gửi danh sách đó cho ai?
  JA: Issueの指示どおり、LP・営業資料との表記の違いは一覧として記録します（修正はしません）。この一覧はどなたにお渡しすればよいですか。

## 5. Ghi chú triển khai
- Khi có danh sách chuẩn: cập nhật [index.html](../index.html) (bảng 工程 + nơi khác nếu có) và các key EN tương ứng trong [i18n.js](../assets/js/i18n.js) (nếu cập nhật EN).
- Đính kèm bảng "trước/sau và khác biệt với LP" vào mô tả PR.
