# #11 [High][Sales No.22] Tăng độ tương phản của chữ màu xám nhạt
> 薄い文字のコントラストを改善 / Improve text contrast

| | |
|---|---|
| Issue | [scuti-asia/ifactis-service-site#11](https://github.com/scuti-asia/ifactis-service-site/issues/11) |
| Ưu tiên | High |
| Nhóm | Chữ, bố cục, cách ghi |
| Phân loại | **A**: làm được ngay |
| Liên quan | #10 (No.21), #22 (No.23), #23 (No.24) |

## 1. Định nghĩa yêu cầu

**Vị trí:** Toàn site (màu chữ)

**Hiện trạng (Sales báo):** Một phần nhãn, chú thích và mô tả có màu xám nhạt trên nền trắng, độ đậm dưới mức khuyến nghị thông thường. Ví dụ:
- dòng seminar 「オンライン開催・参加無料｜工場長・生産管理ご担当者向け」;
- câu 「工程名を押すと〜」;
- mô tả sản phẩm trong danh sách;
- câu 「最初の打ち合わせで、私たちが聞くこと」.

**Vấn đề (góc nhìn Sales):** Những thông tin muốn người xem đọc như "参加無料" (tham gia miễn phí) hay mô tả sản phẩm lại có màu nhạt, rất đáng tiếc. Xem bằng điện thoại ngoài trời hoặc trong nhà máy càng khó đọc.

**Đề xuất của Sales:** Làm màu xám đậm hơn một bậc. Riêng 「参加無料」 là điểm thu hút mạnh, có thể làm nổi bằng màu hoặc chữ đậm.

**Cần xác nhận (từ Sales):** (để trống)

**Hướng xử lý đề xuất trong issue:**
- Đo màu chữ/nền thực tế trên site tổng hợp, kể cả opacity và chữ đè lên ảnh.
- Mục tiêu WCAG 2.2 SC 1.4.3: chữ thường **≥ 4.5:1**; chữ lớn đủ điều kiện **≥ 3:1**.
- Giữ màu thương hiệu. Phân biệt việc "nhấn mạnh" với việc làm mọi chữ cùng độ đậm.
- Trước khi nhấn mạnh thông tin sự kiện/phí, xác nhận nội dung đó vẫn đúng.
- Tham khảo: https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum.html

## 2. Hiện trạng trong code: số đo thực tế (01/12/2026)

**Nguyên nhân chính:** token `--ink-3: #7c8aa1` ([style.css:24](../assets/css/style.css#L24)) chỉ đạt **3.50:1** trên nền trắng và **3.25:1** trên nền `--bg-soft #f4f7fb`. PC có **77 phần tử chữ** không đạt.

| Tương phản | Vị trí | Ví dụ |
|---|---|---|
| 3.50 | Next event: dòng thông tin | オンライン開催・参加無料｜工場長・生産管理ご担当者向け |
| 3.50 | Bảng 工程: câu gợi ý | 工程名を押すと、その工程で使える製品にしぼり込めます。 |
| 3.43 | Bảng 工程: vai trò sản phẩm | 生産管理, カメラによる見守り… |
| 3.25 | Keyword: nhãn câu hỏi | 最初の打ち合わせで、私たちが聞くこと… |
| 3.25–3.50 | Bảng 工程: số và nhãn EN công đoạn, "iFactiS", ô góc | 01, PLAN, PRODUCT |
| 3.50 | Voices: số thứ tự | VOICE 01… |
| 3.25 | Nhãn BEFORE (flow, case) | BEFORE |
| 3.50 | Chu trình: nhãn EN | STRUGGLE / TRY / REFINE |
| 3.50 | Ngày tháng news/event, thứ trong lịch | 2026.11.10, THU |
| 3.25–3.50 | Ghi chú ※ và người nói ở case | ※…サンプルです, 品質保証課 課長 |
| 4.44 | Footer: copyright | © 2026 iFactiS |
| 2.47 | Footer: ngôn ngữ chưa hỗ trợ (disabled) | ID / VI |
| 2.46 | 実績: logo giả | COMPANY A |
| 1.19 | Ô góc bảng: dấu "/" (trang trí) | / |

**Phương án đề xuất:** đổi `--ink-3` sang khoảng `#5f6c83`. Kết quả: **5.30:1** trên nền trắng và **4.94:1** trên nền nhạt, sửa được gần hết chỉ bằng một token. Màu thương hiệu #044197 / #1bdef3 / #c20e12 giữ nguyên.

## 3. Output cần đạt (điều kiện hoàn thành)
- [ ] Ghi lại selector/vị trí bị ảnh hưởng, màu trước/sau và tỉ lệ tương phản đo được.
- [ ] Chữ thông tin thường đạt 4.5:1. Mức 3:1 chỉ dùng cho chữ lớn đủ điều kiện.
- [ ] Ảnh chụp PC/mobile xác nhận nhãn và mô tả nhìn rõ trên nền thực tế; trạng thái link và focus vẫn phân biệt được.
- [ ] PR/preview ghi rõ thay đổi, kết quả kiểm tra PC/mobile và các điểm còn chờ. Không sửa LP.

## 4. Điểm chưa rõ: cần QA khách hàng

- **Q1.** Đồng ý lấy WCAG 2.2 AA làm mục tiêu cho toàn site không (chữ thường 4.5:1, chữ lớn 3:1)?
  JA: サイト全体の基準をWCAG 2.2 AA（通常の文字4.5:1以上、大きな文字3:1以上）としてよろしいですか。
- **Q2.** Có đồng ý đổi màu xám phụ trên toàn site (#7c8aa1 → khoảng #5f6c83) không? Ba màu thương hiệu giữ nguyên.
  JA: 補足用のグレー（#7c8aa1）を、サイト全体で一段濃い色（#5f6c83程度）に変更してよろしいですか。ブランドカラー3色は変更しません。
- **Q3.** Thông tin seminar 10/12 (「オンライン開催・参加無料」, đối tượng 「工場長・生産管理ご担当者向け」) có còn đúng không? Có đồng ý nhấn mạnh 「参加無料」 bằng màu đỏ hoặc chữ đậm không?
  JA: 12月10日セミナーの「オンライン開催・参加無料」「工場長・生産管理ご担当者向け」は現在も正しいですか。「参加無料」を赤字や太字で強調してよろしいですか。
- **Q4.** Phần tử disabled (ID/VI 「準備中」 ở footer) và chữ trang trí (dấu "/", logo giả) có cần đạt chuẩn không? WCAG miễn trừ cho trạng thái disabled và trang trí.
  JA: 無効状態の表示（フッターのID/VI「準備中」）や装飾的な文字（「/」・ダミーロゴ）も基準の対象にしますか（WCAGでは対象外）。
- **Q5.** Chữ đè trên ảnh hero có cần đo và đảm bảo không? Ảnh thay đổi thì tương phản cũng thay đổi theo.
  JA: ヒーロー写真の上の文字も確認対象としますか（写真を差し替えるとコントラストも変わります）。

## 5. Ghi chú triển khai
- Bước 1: đổi token `--ink-3` rồi đo lại toàn trang.
- Bước 2: xử lý riêng các chỗ còn lại (logo giả, disabled, chữ trên nền tối ở 実績/起源 dùng `rgba(255,255,255,.7)`).
- Thêm style nhấn mạnh cho 「参加無料」 sau khi khách xác nhận Q3.
