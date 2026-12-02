# #25 [Low][Sales No.13] Chỉnh giọng câu hỏi ở phần Voices
> 現場の声の問いかけを調整 / Refine the tone of the VOICES prompt

| | |
|---|---|
| Issue | [scuti-asia/ifactis-service-site#25](https://github.com/scuti-asia/ifactis-service-site/issues/25) |
| Ưu tiên | Low |
| Nhóm | Chữ, bố cục, cách ghi |
| Phân loại | **A**: sửa 1 dòng, chờ Murata duyệt câu |
| Liên quan | #14 (No.07), #23 (No.24) |

## 1. Định nghĩa yêu cầu

**Vị trí:** 現場の声 (VOICES)

**Hiện trạng (Sales báo):** 「うちの工場にも、ありそう…？」 (Nhà máy mình chắc cũng có nhỉ…?)

**Vấn đề (góc nhìn Sales):** Tùy sở thích, nhưng với site B2B thì câu này hơi suồng sã.

**Đề xuất của Sales:** Có thể dùng 「あなたの工場にも、当てはまりませんか？」 (Nhà máy của quý vị có điều nào đúng không?).

**Cần xác nhận (từ Sales):** (để trống)

**Hướng xử lý đề xuất trong issue:**
- So sánh câu gốc và câu đề xuất trong ngữ cảnh; Murata xác nhận giọng điệu phù hợp.
- Giữ ý gần gũi, hướng về hiện trường.
- Chỉ sửa đúng câu này trên site tổng hợp, không viết lại diện rộng.

## 2. Hiện trạng trong code (01/12/2026)
- Câu nằm trong **bong bóng của mascot** (đang "suy nghĩ") ở đầu section Voices ([index.html:230](../index.html#L230)): 「うちの工場にも、<br>ありそう…？」. Có `aria-hidden="true"` nên trình đọc màn hình bỏ qua.
- Ngay bên cạnh là tiêu đề H2: 「こんな声、あなたの工場でも聞きませんか。」 (Những tiếng nói như thế này, nhà máy của quý vị có nghe thấy không?).
  → Câu Sales đề xuất 「あなたの工場にも、当てはまりませんか？」 **gần trùng ý và cùng chữ 「あなたの工場」** với H2, nên đặt cạnh nhau sẽ bị lặp.
- Bản tiếng Anh có key `mascot.think` trong [i18n.js](../assets/js/i18n.js).

## 3. Output cần đạt (điều kiện hoàn thành)
- [ ] Murata duyệt câu tiếng Nhật được chọn.
- [ ] Câu hợp với section xung quanh và đọc tự nhiên trên PC/mobile, không xuống dòng kỳ cục.
- [ ] PR/preview ghi rõ thay đổi, kết quả kiểm tra PC/mobile và các điểm còn chờ. Không sửa LP.

## 4. Điểm chưa rõ: cần QA khách hàng

- **Q1.** Chọn câu nào? Lưu ý câu đề xuất bị lặp với H2 ngay cạnh. Các phương án:
  - (a) 「あなたの工場にも、当てはまりませんか？」 (đề xuất của Sales);
  - (b) 「ひとつでも、当てはまりますか？」 (nối với 「1つでも当てはまったら」 ở #14);
  - (c) 「御社の現場にも、思い当たることはありませんか？」;
  - (d) bỏ bong bóng, chỉ giữ H2.

  JA: 吹き出しの文言をお選びください。営業案は隣の見出し「こんな声、あなたの工場でも聞きませんか。」と表現が重なるため、以下の案もご検討ください。(a)「あなたの工場にも、当てはまりませんか？」（営業案）／(b)「ひとつでも、当てはまりますか？」（#14の「1つでも当てはまったら」とつながる形）／(c)「御社の現場にも、思い当たることはありませんか？」／(d) 吹き出しを削除し見出しのみ残す。
- **Q2.** Nếu chọn (a), có đổi tiêu đề H2 để tránh lặp không?
  JA: (a)を採用する場合、重複を避けるため見出しの文言も調整しますか。
- **Q3.** Bản tiếng Anh của bong bóng có cập nhật cùng không?
  JA: 吹き出しの英語版も合わせて更新しますか。

## 5. Ghi chú triển khai
- Sửa 1 dòng HTML (và key EN nếu cập nhật). Kiểm tra lại xuống dòng trong bong bóng ở PC/mobile.
