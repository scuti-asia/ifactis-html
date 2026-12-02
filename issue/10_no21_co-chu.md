# #10 [High][Sales No.21] Tăng cỡ chữ thân bài & chữ phụ cho dễ đọc
> 本文・補足文字を読みやすく / Increase readable text sizes

| | |
|---|---|
| Issue | [scuti-asia/ifactis-service-site#10](https://github.com/scuti-asia/ifactis-service-site/issues/10) |
| Ưu tiên | High |
| Nhóm | Chữ, bố cục, cách ghi |
| Phân loại | **A**: làm được ngay (cần khách chốt mức chuẩn) |
| Liên quan | #21 (No.20), #11 (No.22), #22 (No.23), #23 (No.24) |

## 1. Định nghĩa yêu cầu

**Vị trí:** Toàn site (cỡ chữ)

**Hiện trạng (Sales báo):** Trên PC, thân bài khoảng 13–15px; nhãn và chú thích chủ yếu 10–12px.

**Vấn đề (góc nhìn Sales):** Tổng thể gọn gàng, đẹp. Nhưng người đọc là giám đốc nhà máy hay lãnh đạo, có thể lớn tuổi, nên thân bài hơi nhỏ.

**Đề xuất của Sales:** Thân bài khoảng **16px**; chú thích và nhãn **tối thiểu khoảng 13px**.

**Cần xác nhận (từ Sales):** (để trống)

**Hướng xử lý đề xuất trong issue:**
- Đo cỡ chữ thực tế (computed) trên phiên bản đã thống nhất **trước khi** sửa quy tắc chung.
- Lấy đề xuất (khoảng 16px thân bài, tối thiểu 13px cho chú thích/nhãn có ý nghĩa) làm mức chuẩn, sau đó chỉnh line-height và bố cục, rồi xác nhận với Murata.
- Số Sales báo là góp ý, không phải số đo lúc tạo issue.

## 2. Hiện trạng trong code: số đo thực tế (01/12/2026, Chrome, 1440px và 390px)

- `body` = 16px ([style.css:48](../assets/css/style.css#L48)), nhưng nhiều thành phần tự đặt cỡ nhỏ hơn.
- PC có **112 phần tử chữ < 13px**. Phân bố số phần tử theo cỡ chữ: 10px: 6 · 11px: 52 · 12px: 26 · 13px: 82 · 14px: 59 · 15px: 32 · 16px: 19.

**Các chữ < 13px có ý nghĩa (PC):**

| Cỡ | Vị trí | Ví dụ |
|---|---|---|
| 10px | Bảng 工程: nhãn EN dưới tên công đoạn | PLAN, SOURCE… |
| 11px | Keyword 考え方: nhãn câu hỏi | 最初の打ち合わせで、私たちが聞くこと |
| 11px | Bảng 工程: chữ "iFactiS" trước tên sản phẩm, ô góc | iFactiS, PRODUCT / STAGE |
| 11px | Badge (case, event, news), lịch sự kiện | Vision, 受付中, DEC / THU |
| 11.5px | Bảng 工程: vai trò sản phẩm | 生産管理, カメラによる見守り |
| 12px | Nhãn VOICE, nhãn BEFORE/AFTER, ghi chú ※ | 属人化, BEFORE, ※…サンプルです |
| 12.5px | Pill theo công đoạn, mô tả trong khối iFactiS, chú giải, người nói ở case | 受注・計画, 写真・動画で、順番どおりに |

**Thân bài 13–15px (PC):**
- 15px: mô tả keyword (`.kw-text`), mô tả ở thẻ Contact, news.
- 14.5px: mô tả chu trình 困る/試す/磨く.
- 14px: BEFORE/AFTER của case, mô tả dòng 個別のご相談.
- 13px: thông tin seminar, câu gợi ý lọc 工程, nhãn số liệu ở hero.

**Mobile (390px):** nhãn số liệu ở hero 10.5px; badge hero 12px; số công đoạn và pill 12px; ngành và nhãn ở phần 実績 12.5px.

Dữ liệu đo đầy đủ đang nằm ở file tạm của phiên làm việc; khi làm PR sẽ chạy lại và đưa vào mô tả PR.

## 3. Output cần đạt (điều kiện hoàn thành)
- [ ] Ghi lại cỡ chữ trước và sau cho: thân bài, mô tả sản phẩm, nhãn, chú thích có ý nghĩa.
- [ ] Đạt mức chuẩn đã thống nhất mà không ẩn nội dung hay thu nhỏ chỗ khác để bù.
- [ ] Ở 320/390/768/1440px và khi phóng to chữ, nội dung và nút vẫn đọc và thao tác được, không bị cắt, không tràn ngang.
- [ ] PR/preview ghi rõ thay đổi, kết quả kiểm tra PC/mobile và các điểm còn chờ. Không sửa LP.

## 4. Điểm chưa rõ: cần QA khách hàng

- **Q1.** Mức chuẩn "thân bài 16px, chú thích/nhãn tối thiểu 13px" có áp dụng cho cả PC và mobile không?
  JA: 「本文16px・補足/ラベル最低13px」の基準は、PC・スマホ共通でよろしいですか。
- **Q2.** Có ngoại lệ được phép nhỏ hơn 13px không? Ví dụ nhãn tiếng Anh trang trí (PLAN, VOICE 01, STEP 01), chú thích 「イメージ写真」, copyright. Hay tất cả đều phải ≥ 13px?
  JA: 13px未満を許容する例外はありますか（例：装飾的な英語ラベル PLAN・VOICE 01・STEP 01、「イメージ写真」の注記、コピーライト）。それともすべて13px以上にしますか。
- **Q3.** Chữ to hơn thì bảng 工程 và các thẻ sẽ cao hơn, một số chỗ phải xuống dòng. Có chấp nhận thay đổi chiều cao và bố cục không?
  JA: 文字を大きくすると、工程表やカードの高さが増え、一部で改行が増えます。レイアウトの変化は許容いただけますか。
- **Q4.** Có cần chỉnh cả tiêu đề lớn không, hay chỉ thân bài và nhãn?
  JA: 見出しのサイズも見直しますか。それとも本文・ラベルのみでよいですか。
- **Q5.** Có cần kiểm tra khi phóng to 200% (theo WCAG) không? Issue có nhắc "enlarged text".
  JA: ブラウザの200%拡大表示での確認（WCAG基準）も必要ですか。

## 5. Ghi chú triển khai
- Đặt các token cỡ chữ (body, small, label) dùng chung, thay cho các giá trị lẻ 10–12.5px rải rác.
- Làm cùng #11 (màu) và #22 (bảng 工程) để chỉ phải chỉnh bố cục một lần.
