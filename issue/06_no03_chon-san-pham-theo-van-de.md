# #6 [High][Sales No.03] Chọn sản phẩm theo vấn đề hiện trường
> 課題から製品を選べる説明 / Explain products through workplace problems

| | |
|---|---|
| Issue | [scuti-asia/ifactis-service-site#6](https://github.com/scuti-asia/ifactis-service-site/issues/6) |
| Ưu tiên | High |
| Nhóm | Cách trình bày & mô tả sản phẩm |
| Phân loại | **B**: làm được bố cục; câu mô tả 9 sản phẩm chờ duyệt (chung với #20) |
| Liên quan | #8 (No.15), #20 (No.18), #22 (No.23) |

## 1. Định nghĩa yêu cầu

**Vị trí:** 工程別ソリューション (giải pháp theo công đoạn)

**Hiện trạng (Sales báo):** 9 sản phẩm chỉ có tên tiếng Anh và mô tả ngắn. Bấm tên sản phẩm sẽ tới từng LP trên `lp.ifactis.com`.

**Vấn đề (góc nhìn Sales):** Chỉ nhìn tên sản phẩm thì người xem lần đầu khó hình dung sản phẩm nào làm gì.

**Đề xuất của Sales:**
- Thêm cho mỗi sản phẩm một câu 「こんな課題に」 (dành cho vấn đề nào) hoặc chức năng chính. Ví dụ Vision: 「検査抜け・作業ミスをカメラで検知」 (dùng camera phát hiện sót kiểm tra, lỗi thao tác).
- Thêm cách **tìm sản phẩm từ vấn đề** đang gặp.

**Cần xác nhận (từ Sales):** Mô tả chính thức của từng sản phẩm (Murata / phụ trách sản phẩm).

**Hướng xử lý đề xuất trong issue:**
- Thống nhất cho 9 sản phẩm một câu ngắn đã duyệt về vai trò/tình huống sử dụng (làm cùng #20).
- Hiển thị **công việc hoặc cải thiện mong muốn trước tên sản phẩm**. Giữ nguyên đích link của từng sản phẩm.
- Chức năng Sales đề xuất cho Vision cần phụ trách sản phẩm xác nhận.

## 2. Hiện trạng trong code (01/12/2026)

Section `#products` ([index.html:440](../index.html#L440)) là bảng ma trận 9 sản phẩm × 6 công đoạn. Có thể lọc bằng cách bấm tên công đoạn. Hiện chưa có cách tìm theo vấn đề.

| Sản phẩm | Nhãn ngắn hiện tại (`pm-pcat`) | Pill theo công đoạn (main = chính, rel = liên quan) | Link |
|---|---|---|---|
| Nexus | 生産管理 | 生産計画: 受注・計画 (main) · 調達: 材料手配 (rel) · 製造: 進捗・実績 (main) · 出荷: 納品・原価 (rel) | /nexus/ |
| WorkTag | 生産計画・作業指示 | 生産計画 (main) · 作業指示タグ (main) | /worktag/ |
| TalentLine | 人員配置 | 必要人数 (rel) · 人員配置 (main) | /talentline/ |
| StockCore | 材料・在庫管理 | 計量・置き場 (main) · 使用量・歩留まり (rel) | /stockcore/ |
| Vision | カメラによる見守り | 作業の見守り (rel) · 検査抜けの検知 (main) | /vision/ |
| Knowledge | ナレッジ検索 | 規格・報告書 (rel) · 異常時の初動 (main) | **/knowledge/20260911/** |
| MoveX | 自動搬送 | 空容器の供給 (rel) · 完成品の搬送 (main) | /movex/ |
| LabelPro | 納入ラベル発行 | 納入ラベル発行 (main) | /labelpro/ |
| SmartPackage | パレット・通い箱管理 | 生産情報と紐づけ (rel) · 出荷・返却の記録 (main) | /smartpackage/ |

- Nhãn ngắn hiện đang cỡ 11.5px, màu xám, tương phản 3.43:1 nên khó đọc (xem #22).
- Link của Knowledge khác định dạng với 8 sản phẩm còn lại (có ngày trong URL).

## 3. Output cần đạt (điều kiện hoàn thành)
- [ ] Cả 9 sản phẩm có câu mô tả ngắn **đã xác nhận**, gắn với công việc hoặc vấn đề cụ thể.
- [ ] Mô tả thống nhất trong toàn site tổng hợp và trỏ đúng tới LP hiện có.
- [ ] Trên PC/mobile, link sản phẩm thao tác được bằng chuột, chạm và bàn phím; không có vùng link lồng nhau hay mơ hồ.
- [ ] PR/preview ghi rõ thay đổi, kết quả kiểm tra PC/mobile và các điểm còn chờ. Không sửa LP.

## 4. Điểm chưa rõ: cần QA khách hàng

- **Q1.** Xin danh sách mô tả chính thức cho 9 sản phẩm: (a) một câu 「こんな課題に」 về vấn đề giải quyết, (b) chức năng chính. Ai duyệt? (dùng chung với #20)
  JA: 9製品それぞれについて、(a)「こんな課題に」の一言、(b) 主な機能、の確定文言をいただけますか。承認者はどなたでしょうか（#20と共通）。
- **Q2.** Câu ví dụ cho Vision 「検査抜け・作業ミスをカメラで検知」 có đúng chức năng không? Hiện site ghi 「カメラによる見守り」, còn footer LP Knowledge ghi 「顔認証と動作検知」.
  JA: Visionの例「検査抜け・作業ミスをカメラで検知」は実際の機能として正しいですか。現在、本サイトは「カメラによる見守り」、Knowledge LPのフッターは「顔認証と動作検知」となっています。
- **Q3.** Có muốn thêm cách lọc sản phẩm theo vấn đề không, ví dụ dùng 6 vấn đề ở phần Voices (属人化, 教育の負担, 情報の分散, 人のせいになる, 技能伝承, 管理の負担)? Nếu có, ai xác nhận việc vấn đề nào ứng với sản phẩm nào?
  JA: 「お悩みから製品を探す」機能を追加しますか（例：現場の声の6つの課題「属人化・教育の負担・情報の分散…」から選ぶ形）。追加する場合、課題と製品の対応はどなたに確認すればよいですか。
- **Q4.** Hình thức hiển thị: giữ bảng ma trận và thêm câu mô tả vào, hay chuyển sang thẻ (card) cho từng sản phẩm và giữ bảng làm thông tin phụ?
  JA: 表示形式は、現在の工程×製品の表に説明文を追加する形と、製品ごとのカード形式に変更（表は補足として残す）する形の、どちらがよいですか。
- **Q5.** Câu mô tả dài tối đa bao nhiêu ký tự? (để bố cục mobile không vỡ)
  JA: 説明文の文字数の上限はありますか（スマホ表示の崩れ防止のため、目安として全角20〜30文字程度を想定）。
- **Q6.** URL LP Knowledge `https://lp.ifactis.com/knowledge/20260911/` có phải URL chính thức lâu dài không?
  JA: Knowledge LPのURL（/knowledge/20260911/）は正式な恒久URLでしょうか。
- **Q7.** Bộ động từ trên LP (「探す・組む・守る…」, xem #8): có dùng chung cho site tổng hợp không? Xin danh sách chính thức cho 9 sản phẩm.
  JA: LPの「他の製品」カードの動詞表現（探す・組む・守る…）を総合サイトでも使いますか。9製品分の正式な一覧をいただけますか。

## 5. Ghi chú triển khai
- **Làm trước được:** bố cục mới cho ô sản phẩm (vai trò bằng tiếng Nhật đặt to, trước tên), dùng tạm text hiện có cho tới khi có bản duyệt.
- **Lưu ý:** bảng hiện có `<a>` bao quanh logo và tên. Khi thêm mô tả không được lồng link.
