# #23 [Medium][Sales No.24] Nhãn section: tiếng Nhật làm chính
> 日本語を主役にした見出し / Make Japanese section labels primary

| | |
|---|---|
| Issue | [scuti-asia/ifactis-service-site#23](https://github.com/scuti-asia/ifactis-service-site/issues/23) |
| Ưu tiên | Medium |
| Nhóm | Chữ, bố cục, cách ghi |
| Phân loại | **A**: làm được ngay (sửa 1 component dùng chung) |
| Liên quan | #25 (No.13), #21 (No.20), #10 (No.21), #11 (No.22), #22 (No.23) |

## 1. Định nghĩa yêu cầu

**Vị trí:** Nhãn tiêu đề của từng section

**Hiện trạng (Sales báo):** Tiếng Anh đứng trước như 「VOICES」「OUR APPROACH」「SOLUTIONS BY PROCESS」. Tiếng Nhật (現場の声, 工程別ソリューション…) nhỏ và màu nhạt.

**Vấn đề (góc nhìn Sales):** Trông sành điệu, nhưng với người trong ngành sản xuất Nhật thì tiếng Nhật dễ đập vào mắt hơn.

**Đề xuất của Sales:** Làm nhãn tiếng Nhật to hơn một chút, tiếng Anh chỉ làm phụ.

**Cần xác nhận (từ Sales):** (để trống)

**Hướng xử lý đề xuất trong issue:**
- Tạo thứ bậc nhất quán: **tiếng Nhật chính, tiếng Anh phụ**; vẫn giữ tiếng Anh khi có ích.
- Phối hợp với việc chỉnh cỡ chữ/tương phản, **không thêm tầng tiêu đề mới**.
- Giữ cấp heading (h1/h2…) và anchor ID có nghĩa.

## 2. Hiện trạng trong code (01/12/2026)
- Component `.eyebrow` ([style.css:126–134](../assets/css/style.css#L126)): tiếng Anh 13px, in hoa, màu xanh brand, đứng trước; tiếp theo dấu 「/」 và tiếng Nhật 13px màu `--ink-2`.
- Dùng cho **7 section:**

| Section | Tiếng Anh | Tiếng Nhật |
|---|---|---|
| Voices | VOICES | 現場の声 |
| Approach | OUR APPROACH | iFactiSの考え方 |
| Origin | BORN IN THE FACTORY | 製造業から生まれた理由 |
| Products | SOLUTIONS BY PROCESS | 工程別ソリューション |
| Cases | CASE STUDIES | 導入事例 |
| Record | TRACK RECORD | 導入実績 |
| Contact | CONTACT | お問い合わせ |

- Events/News dùng kiểu khác: `<h2><small>EVENTS</small><span>イベント情報</span></h2>`, trong đó chữ Nhật đã là chính.
- Ở chế độ tiếng Anh, phần tiếng Nhật bị ẩn ([style.css:1485](../assets/css/style.css#L1485)).
- Ở 320px, `.eyebrow` gây tràn ngang (xem #21).

## 3. Output cần đạt (điều kiện hoàn thành)
- [ ] Mọi section liên quan trên site tổng hợp nhấn mạnh tiêu đề tiếng Nhật một cách nhất quán.
- [ ] Tiếng Anh chỉ là phụ; các nhãn mang thông tin đạt mức dễ đọc đã thống nhất.
- [ ] Thứ bậc heading, anchor điều hướng và xuống dòng trên PC/mobile vẫn đúng.
- [ ] PR/preview ghi rõ thay đổi, kết quả kiểm tra PC/mobile và các điểm còn chờ. Không sửa LP.

## 4. Điểm chưa rõ: cần QA khách hàng

- **Q1.** Kiểu hiển thị: tiếng Nhật to (khoảng 15–16px, đậm) đứng trước, tiếng Anh nhỏ phía sau hoặc phía dưới? Có cần 2 phương án preview để chọn không?
  JA: 表示形式は、日本語を大きく（15〜16px程度・太字）先頭に置き、英語は小さく後ろ（または下）に置く形でよろしいですか。2パターンのプレビューで比較しますか。
- **Q2.** Events/News (EVENTS / イベント情報) có thống nhất theo cùng kiểu không?
  JA: イベント情報・ニュースの見出しも同じ形式にそろえますか。
- **Q3.** Tiếng Anh giữ làm phụ hay bỏ hẳn ở bản tiếng Nhật?
  JA: 日本語版では、英語ラベルを補助として残しますか、削除しますか。
- **Q4.** Bản tiếng Anh vẫn chỉ hiện nhãn tiếng Anh như hiện tại, đúng không?
  JA: 英語版は現在どおり英語ラベルのみの表示でよろしいですか。

## 5. Ghi chú triển khai
- Đổi thứ tự trong markup: `<p class="eyebrow"><span class="jp">現場の声</span><span class="en">Voices</span></p>` (7 chỗ) và cập nhật CSS `.eyebrow`. Bản tiếng Anh ẩn `.jp` như cũ.
- Làm cùng #21 để hết tràn ngang ở 320px.
