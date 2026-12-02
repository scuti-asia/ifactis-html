# #21 [Medium][Sales No.20] Cải thiện xuống dòng tiếng Nhật trên site tổng hợp
> 総合サイトの日本語改行を改善 / Improve Japanese wrapping on the general site

| | |
|---|---|
| Issue | [scuti-asia/ifactis-service-site#21](https://github.com/scuti-asia/ifactis-service-site/issues/21) |
| Ưu tiên | Medium |
| Nhóm | Chữ, bố cục, cách ghi |
| Phân loại | **A**: làm được ngay (cần sheet 「改行チェック」 để đối chiếu đủ) |
| Liên quan | #10 (No.21), #22 (No.23), #23 (No.24), #24 (No.25) |

## 1. Định nghĩa yêu cầu

**Vị trí:** Toàn site (xuống dòng)

**Hiện trạng (Sales báo):** Một số tiêu đề và nút bị xuống dòng giữa chừng một từ. Hay gặp nhất ở **LP sản phẩm trên điện thoại**. Danh sách chi tiết nằm ở sheet 「改行チェック」.

**Vấn đề (góc nhìn Sales):** Có chỗ tiêu đề khó đọc, rất đáng tiếc. Nhiều người xem bằng điện thoại.

**Đề xuất của Sales:**
- Đặt cho toàn site cơ chế "xuống dòng theo cụm từ (文節)", ví dụ CSS `word-break: auto-phrase` hoặc BudouX, để cải thiện đồng loạt.
- Nút và link nên đặt không xuống dòng.
- Các chỗ chi tiết có trong sheet 「改行チェック」.

**Cần xác nhận (từ Sales):** Cách làm (phía sản xuất). `auto-phrase` có thể không chạy trên một số trình duyệt.

**Hướng xử lý đề xuất trong issue:**
- **Chỉ site tổng hợp.** Lấy các mục của site tổng hợp trong sheet 「改行チェック」 (sheet chưa được gửi kèm).
- Tự rà tiêu đề, nút, nhãn sản phẩm.
- Chọn cách ngắt dòng có ngữ nghĩa và có phương án dự phòng an toàn. `auto-phrase` hay BudouX chỉ là lựa chọn, không bắt buộc.
- **Tránh** đặt `nowrap` cho mọi thứ vì gây tràn ngang.

## 2. Hiện trạng trong code (01/12/2026)
- `word-break: auto-phrase` đã có nhưng **chỉ áp cho** `h1–h4, .voice-text, .va-main, .kw-quote, .tacit p` ([style.css:74](../assets/css/style.css#L74)). Chưa áp cho thân bài, pill, badge, bong bóng mascot, dòng seminar.
- `auto-phrase` hiện **chỉ Chrome/Edge hỗ trợ**; Safari (iPhone) và Firefox bỏ qua. Vì vậy cần phương án dự phòng (BudouX hoặc chèn `<wbr>`/`<br>` thủ công).
- `.btn` đã có `white-space: nowrap` ([style.css:100](../assets/css/style.css#L100)).
- **Ở 320px trang tràn ngang 6px** (rộng 326px): nhãn `.eyebrow` đặt `nowrap` quá dài.

**Các chỗ bị ngắt giữa từ, phát hiện tự động** (Chrome, so với ranh giới từ của `Intl.Segmenter`; cần kiểm tra lại bằng mắt):

| Độ rộng | Vị trí | Chỗ ngắt (｜) |
|---|---|---|
| 1440 | Keyword 職人: câu hỏi | 何を基準に｜していますか |
| 1440 | Bảng 工程: dòng 個別のご相談 | どの製品が合うか分からない方へ (dòng cuối chỉ có 2 ký tự) |
| 768 | Dải Next event | 生｜産管理セミナー / セミナ｜ー / 生産管｜理ご担当者向け |
| 768 | Pill bảng 工程 | 歩留｜まり / 検｜知 / 発｜行 |
| 390 | Dải Next event | 担｜当者向け |
| 320 | Badge hero | ソリュ｜ーション |
| 320 | Dải Next event | 生｜産管理ご担当 |
| 320 | Nhãn section (eyebrow) | Our Ap｜proach / iFacti｜S |

## 3. Output cần đạt (điều kiện hoàn thành)
- [ ] Ghi lại các chỗ trên site tổng hợp và cách ngắt dòng đã chọn. Loại bỏ các mục thuộc LP sản phẩm.
- [ ] Ở 320/390/768/1440px, tiêu đề và nút đọc được, không tràn ngang, không bị cắt, vùng bấm không chồng lên nhau.
- [ ] Kiểm tra cả khi trình duyệt không hỗ trợ ngắt theo cụm từ (Safari/Firefox). Thao tác bàn phím/chạm vẫn bình thường.
- [ ] PR/preview ghi rõ thay đổi, kết quả kiểm tra PC/mobile và các điểm còn chờ. Không sửa LP.

## 4. Điểm chưa rõ: cần QA khách hàng

- **Q1.** Xin quyền xem sheet 「改行チェック」 (phần site tổng hợp).
  JA: 「改行チェック」シート（総合サイト分）を共有いただけますか。
- **Q2.** Trình duyệt và thiết bị bắt buộc hỗ trợ là gì? Nếu cần cả iPhone Safari (không hỗ trợ `auto-phrase`): dùng thư viện **BudouX** (thư viện JavaScript của Google) hay chèn ngắt dòng thủ công cho từng chỗ?
  JA: 対応必須のブラウザ・端末を教えてください。iPhoneのSafariは`auto-phrase`非対応のため、BudouX（Google製のJavaScriptライブラリ）を導入する方法と、該当箇所に手動で改行位置を指定する方法のどちらがよいですか。
- **Q3.** Kiểm tra ở các độ rộng 320 / 390 / 768 / 1440px có đủ không? Có thiết bị cụ thể nào cần thêm không?
  JA: 確認する画面幅は320・390・768・1440pxでよろしいですか。追加で確認したい端末はありますか。
- **Q4.** Nút/link không xuống dòng: nếu text dài trên màn hình 320px thì cho phép giảm khoảng đệm hay cho phép xuống dòng ở ranh giới cụm từ?
  JA: ボタン・リンクは改行しない方針ですが、320px幅で収まらない場合、余白を詰める方法と文節区切りで改行を許容する方法のどちらを優先しますか。
- **Q5.** Bản tiếng Anh có cần rà tương tự không (từ tiếng Anh dài bị tràn)?
  JA: 英語版の改行（長い単語のはみ出しなど）も同様に確認しますか。

## 5. Ghi chú triển khai
- Mở rộng `auto-phrase` cho thân bài, pill, badge, bong bóng.
- Thêm phương án dự phòng (BudouX hoặc `<wbr>`) theo câu trả lời Q2.
- Sửa lỗi tràn ngang ở 320px (cho phép `.eyebrow` xuống dòng).
