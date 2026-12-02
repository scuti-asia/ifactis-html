# #15 [Medium][Sales No.08] Sắp lại thứ tự section để tới phần sản phẩm sớm hơn
> 製品までの情報順序を整理 / Shorten the path to product understanding

| | |
|---|---|
| Issue | [scuti-asia/ifactis-service-site#15](https://github.com/scuti-asia/ifactis-service-site/issues/15) |
| Ưu tiên | Medium |
| Nhóm | Cách trình bày & mô tả sản phẩm |
| Phân loại | **A**: làm được ngay sau khi khách đồng ý thứ tự |
| Liên quan | #5 (No.02), #7 (No.04), #8 (No.15) |

## 1. Định nghĩa yêu cầu

**Vị trí:** iFactiSの考え方 (cách nghĩ của iFactiS)

**Hiện trạng (Sales báo):** Phần BEFORE/AFTER và 3 nguyên tắc (現場から・職人と・簡単に: từ hiện trường, cùng người thợ, một cách đơn giản) giải thích dài.

**Vấn đề (góc nhìn Sales):** Nội dung rất tốt nhưng đường tới phần giới thiệu sản phẩm hơi dài. Người bận rộn có thể rời trang giữa chừng.

**Đề xuất của Sales:** Đổi thứ tự thành **Hero → Nỗi lo → Danh sách sản phẩm → Case study → Cách nghĩ / Lý do sinh ra từ ngành sản xuất → Liên hệ**, và tóm tắt phần "cách nghĩ" thành các ý chính.

**Cần xác nhận (từ Sales):** Có được thay đổi cấu trúc không (hỏi phụ trách thiết kế).

**Hướng xử lý đề xuất trong issue:**
- Review thứ tự section với phụ trách thiết kế/kỹ thuật.
- Đưa thông tin công việc/sản phẩm lên sớm hơn; tóm gọn phần triết lý bị lặp.
- **Giữ** hình ảnh nhà máy có ý nghĩa và điều hướng tới case, sự kiện, nội dung của site.
- Đây là đề xuất cấu trúc để preview, **không phải** lệnh sao chép LP hay xóa nội dung hữu ích. Phần case phụ thuộc #7.

## 2. Hiện trạng trong code (01/12/2026)

Thứ tự hiện tại:

| # | Section | Anchor |
|---|---|---|
| 1 | Hero + thanh số liệu | – |
| 2 | Next event (dải sự kiện) | – |
| 3 | Voices 現場の声 | – |
| 4 | Our Approach 考え方: flow BEFORE → iFactiS → AFTER, 3 keyword 現場・職人・簡単 kèm câu hỏi | `#about` |
| 5 | Born in the Factory 製造業から生まれた理由 + chu trình 困る→試す→磨く | – |
| 6 | **Solutions by Process 工程別ソリューション** | `#products` |
| 7 | Case Studies 導入事例 | `#cases` |
| 8 | Track Record 導入実績 | `#record` |
| 9 | Events / News | `#events`, `#news` |
| 10 | Contact | `#contact` |

Menu header: iFactiSとは (`#about`) · 製品・サービス · 導入事例 · ニュース · イベント · パートナー募集 · お問い合わせ.

**Thứ tự phía mình đề xuất (để preview):** Hero → Next event → Voices → **工程別ソリューション** → 導入事例 → (導入実績) → 考え方 (rút gọn) → 製造業から生まれた理由 → (導入の流れ #5 / FAQ #18) → Events/News → Contact.

## 3. Output cần đạt (điều kiện hoàn thành)
- [ ] Có tài liệu mô tả thứ tự đề xuất và nội dung/điều hướng được giữ lại để review.
- [ ] Người xem PC/mobile tới được thông tin giải pháp sớm hơn trong trang.
- [ ] Mọi anchor, menu, link xuống phần dưới và CTA sau khi di chuyển vẫn đúng. Không bịa nội dung case chưa công khai.
- [ ] PR/preview ghi rõ thay đổi, kết quả kiểm tra PC/mobile và các điểm còn chờ. Không sửa LP.

## 4. Điểm chưa rõ: cần QA khách hàng

- **Q1.** Có đồng ý thứ tự đề xuất ở mục 2 không? Muốn đặt 導入実績, Events/News, 導入の流れ (#5), FAQ (#18) ở đâu?
  JA: 上記の並び順案（ヒーロー→現場の声→工程別ソリューション→導入事例→考え方（要約）→製造業から生まれた理由→お問い合わせ）でよろしいですか。導入実績・イベント/ニュース・導入の流れ（#5）・FAQ（#18）の位置のご希望はありますか。
- **Q2.** Rút gọn phần 考え方 như thế nào? Ví dụ giữ flow BEFORE → AFTER và thu gọn 3 keyword 現場・職人・簡単 (bỏ câu hỏi đi kèm). Lưu ý: 3 keyword này là yêu cầu cốt lõi trong brief ban đầu. Có được thu gọn không?
  JA: 「考え方」の要約方法について、例えばBEFORE→AFTERの図は残し、3つのキーワード（現場・職人・簡単）は質問文を省いてコンパクトにする案はいかがでしょうか。3つのキーワードは当初のブリーフで重視された要素のため、縮小してよいか確認させてください。
- **Q3.** Menu header có đổi thứ tự theo trang không? Mục 「iFactiSとは」 vẫn trỏ tới phần 考え方 chứ?
  JA: ヘッダーメニューの並びもページ順に合わせますか。「iFactiSとは」のリンク先は引き続き「考え方」でよいですか。
- **Q4.** Dải "Next event" ngay dưới hero có giữ nguyên vị trí không?
  JA: ヒーロー直下の「NEXT EVENT」帯は現在の位置のままでよいですか。
- **Q5.** Có cần làm 2 phương án preview (hiện tại và đề xuất) để so sánh không?
  JA: 比較のため、現行順と新しい順の2パターンのプレビューを用意しますか。

## 5. Ghi chú triển khai
- Di chuyển khối HTML theo section. Kiểm tra lại các nền xen kẽ (`sec-soft`), animation khi cuộn tới, anchor và tracking.
- Làm cùng #8 (dải sản phẩm gần hero) để không phải sắp xếp hai lần.
