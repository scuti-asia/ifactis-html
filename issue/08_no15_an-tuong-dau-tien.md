# #8 [High][Sales No.15] Ấn tượng đầu tiên: hiểu ngay site về dịch vụ gì
> 第一印象で用途を伝える / Clarify the first impression and surface solutions

| | |
|---|---|
| Issue | [scuti-asia/ifactis-service-site#8](https://github.com/scuti-asia/ifactis-service-site/issues/8) |
| Ưu tiên | High |
| Nhóm | Cách trình bày & mô tả sản phẩm |
| Phân loại | **B**: đưa sản phẩm lên gần hero làm được ngay; copy và ảnh hero chờ khách |
| Liên quan | #6 (No.03), #12 (No.05), #15 (No.08), #9 (No.17), #24 (No.25) |

## 1. Định nghĩa yêu cầu

**Vị trí:** Toàn site (ấn tượng đầu tiên)

**Hiện trạng (Sales báo):**
- Hero gồm ảnh thợ hàn, câu 「現場の職人知を、誰でも使える仕組みに。」 và 「製造業がつくった、製造業のためのソリューション」.
- Phần giới thiệu 一井グループ rất dày; danh sách sản phẩm nằm ở section thứ 4.

**Vấn đề (góc nhìn Sales):** Lần đầu nhìn vào thì hơi khó nắm "đây là site của dịch vụ gì". Ảnh công nhân và thông điệp "chúng tôi là nhà sản xuất" rất ấn tượng, nhưng có thể khiến site trông giống **trang giới thiệu công ty 一井グループ**.

**Đề xuất của Sales:**
1. Thêm vào hero một câu cho biết đây là dịch vụ gì, ví dụ 「工場の仕事を支える、9つの現場向けシステム」 (9 hệ thống cho hiện trường, hỗ trợ công việc nhà máy).
2. Đặt 9 sản phẩm ngay gần hero. Cách thể hiện bằng động từ như 「探す・組む・守る…」 trên thẻ "sản phẩm khác" ở các LP rất dễ hiểu, có thể tận dụng.
3. Nếu ảnh có cảnh dùng máy tính bảng hay màn hình thì người xem dễ hiểu đây là site về hệ thống.

**Cần xác nhận (từ Sales):** Định hướng copy cho hero.

**Hướng xử lý đề xuất trong issue:**
- Mở đầu bằng nhu cầu cụ thể ở hiện trường và cải thiện mang lại; câu phụ làm rõ loại dịch vụ và phạm vi.
- Số lượng sản phẩm chỉ là thông tin phụ để chọn, **không làm thông điệp chính** kiểu "9 sản phẩm".
- Preview phần tổng quan sản phẩm/giải pháp dễ đọc gần hero, cùng hình ảnh cho thấy cảnh sử dụng thật.
- Phối hợp No.3/5/8, **không làm nhiều phương án hero cạnh tranh nhau**.
- Giữ quan hệ với 一井 như thông tin phụ chính xác (ở phần phụ hoặc footer), không làm thông điệp chính của hero.

## 2. Hiện trạng trong code (01/12/2026)
- **Hero** ([index.html:150–198](../index.html#L150)):
  - Badge 「製造業がつくった、製造業のためのソリューション」.
  - H1 「現場の職人知を、誰でも使える仕組みに。」.
  - Animation hoán đổi 勘→判断基準, コツ→作業手順…
  - Lead ([index.html:175](../index.html#L175)): 「自動車部品メーカーの**一井グループ**が、自分たちの工場で困り、試し、磨いてきた製造業向けソリューションです。」
  - CTA: 業務改善を相談する / 製品・サービスを見る.
  - Ảnh nền: ảnh minh họa (có nhãn 「イメージ写真」).
- **Thứ tự section hiện tại:** Hero → Next event → Voices → 考え方 → 製造業から生まれた理由 → **工程別ソリューション** → 事例 → 実績 → Events/News → Contact.
- Không có danh sách sản phẩm gần hero.

## 3. Output cần đạt (điều kiện hoàn thành)
- [ ] Hero giải thích được giá trị cho hiện trường và loại dịch vụ, mà **không cần đọc phần lịch sử công ty**.
- [ ] Điều hướng tới giải pháp/sản phẩm dễ thấy, nằm gần phần mở đầu, giữ đủ 9 đích link.
- [ ] Ảnh/màn hình được mô tả đúng và đã duyệt. Không trình bày ảnh minh họa như thể là triển khai thật ở khách hàng.
- [ ] PR/preview ghi rõ thay đổi, kết quả kiểm tra PC/mobile và các điểm còn chờ. Không sửa LP.

## 4. Điểm chưa rõ: cần QA khách hàng

- **Q1.** Định hướng copy hero: giữ H1 hiện tại và thêm câu phụ mô tả dịch vụ (#12), hay thay luôn H1? Ai quyết định?
  JA: ヒーローのコピー方針について、現在のメインコピーを残してサブコピーでサービス内容を補足しますか（#12）、それともメインコピー自体を変更しますか。最終決定はどなたが行いますか。
- **Q2.** Có đưa con số "9つ" vào thông điệp không? (issue khuyến nghị chỉ dùng như thông tin phụ.) Số sản phẩm sau này có thể thay đổi không?
  JA: 「9つ」という製品数をコピーに入れますか（Issueでは補足情報としての扱いを推奨）。今後、製品数が変わる可能性はありますか。
- **Q3.** Hiển thị 9 sản phẩm gần hero dưới dạng một dải "icon + tên + động từ" ngay dưới hero có được không? Xin danh sách động từ chính thức (「探す・組む・守る…」) cho 9 sản phẩm.
  JA: ヒーロー直下に9製品を「アイコン＋製品名＋動詞」の帯で並べる案でよろしいですか。LPで使われている動詞（探す・組む・守る…）の9製品分の正式な一覧をいただけますか。
- **Q4.** Ảnh hero: có ảnh thật (cảnh dùng máy tính bảng/màn hình ở nhà máy 一井) không? Nếu vẫn dùng ảnh minh họa thì ghi chú 「イメージ写真」 như hiện tại có đủ không?
  JA: ヒーロー写真について、一井グループ工場でタブレットや画面を使っている実写真はありますか。イメージ写真のままの場合、現在の「イメージ写真」表記で問題ないでしょうか。
- **Q5.** Issue đề nghị đưa vai trò của 一井グループ xuống thông tin phụ. Có đồng ý bỏ hoặc giảm nhấn mạnh 一井 trong lead của hero không?
  JA: Issueでは一井グループとの関係を補足扱いにする方針です。ヒーローのリード文から一井グループの記載を外す（または弱める）ことに問題はありませんか。
- **Q6.** Có được thay đổi thứ tự section không (liên quan #15)?
  JA: セクションの並び替え（#15）を行ってもよろしいですか。

## 5. Ghi chú triển khai
- **Làm trước được:** dải 9 sản phẩm ngay dưới hero (dùng tạm nhãn hiện có), làm cùng #15 (đổi thứ tự) và #24 (CTA mobile).
- **Chờ:** câu chữ hero (#12), ảnh thật, bộ động từ chính thức.
