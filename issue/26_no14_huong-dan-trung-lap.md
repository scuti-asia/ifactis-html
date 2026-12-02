# #26 [Low][Sales No.14] Bỏ câu hướng dẫn bị trùng ở bảng công đoạn
> 工程表の重複説明を整理 / Remove duplicate process-table instructions

| | |
|---|---|
| Issue | [scuti-asia/ifactis-service-site#26](https://github.com/scuti-asia/ifactis-service-site/issues/26) |
| Ưu tiên | Low |
| Nhóm | Chữ, bố cục, cách ghi |
| Phân loại | **A**: làm được ngay (cần khách chọn câu giữ lại) |
| Liên quan | #6 (No.03), #22 (No.23) |

## 1. Định nghĩa yêu cầu

**Vị trí:** 工程別ソリューション

**Hiện trạng (Sales báo):** Hai câu giải thích bị trùng ý:
- 「工程ごとに、役立つサービスをご案内します！」 (chúng tôi giới thiệu dịch vụ hữu ích cho từng công đoạn!)
- 「工程名を押すと〜」 (bấm tên công đoạn thì…)

**Vấn đề (góc nhìn Sales):** Cách dùng bảng được giải thích ở 2 chỗ nên người xem có thể hơi bối rối.

**Đề xuất của Sales:** Gộp thành một câu cho gọn.

**Cần xác nhận (từ Sales):** (để trống)

**Hướng xử lý đề xuất trong issue:**
- Giữ **một** câu hướng dẫn ngắn, mô tả đúng thao tác thực tế (chuyển, cuộn hay điều hướng).
- Kiểm tra tương tác thật trước khi chọn câu chữ. Giữ hướng dẫn hữu ích cho người dùng cảm ứng và bàn phím.

## 2. Hiện trạng trong code (01/12/2026)

Đầu section có **3 câu** cùng nói về cách dùng bảng:

| # | Vị trí | Câu |
|---|---|---|
| 1 | Lead của section ([index.html:446](../index.html#L446)) | 「製造の各工程で、どのサービスが役立つかを一覧で確認できます。すべてを一度に変える必要はありません。いちばん困っている工程から、小さく始められます。」 |
| 2 | Bong bóng mascot ([index.html:451](../index.html#L451)), `aria-hidden` | 「工程ごとに、役立つサービスを<br>ご案内します！」 |
| 3 | Câu gợi ý trên bảng ([index.html:457](../index.html#L457)) | 「工程名を押すと、その工程で使える製品にしぼり込めます。」 (13px, tương phản 3.5:1) |

**Thao tác thực tế** ([main.js:66–100](../assets/js/main.js#L66)):
- Bấm tên công đoạn (nút có `aria-pressed`) sẽ **làm mờ** các sản phẩm không dùng ở công đoạn đó (không ẩn).
- Hiện dòng trạng thái kèm số sản phẩm và nút 「すべて表示」.
- Bấm lại vào công đoạn đang chọn thì bỏ lọc.

Vì sản phẩm chỉ bị làm mờ chứ không ẩn, chữ 「しぼり込めます」 (lọc lại) trong câu 3 hơi khác với hành vi thật.

## 3. Output cần đạt (điều kiện hoàn thành)
- [ ] Chỉ còn một câu hướng dẫn trong ngữ cảnh của bảng.
- [ ] Câu chữ khớp với việc bấm tên công đoạn thực tế làm gì trên PC/mobile và bàn phím.
- [ ] Tab, anchor và link sản phẩm hiện có vẫn hoạt động.
- [ ] PR/preview ghi rõ thay đổi, kết quả kiểm tra PC/mobile và các điểm còn chờ. Không sửa LP.

## 4. Điểm chưa rõ: cần QA khách hàng

- **Q1.** Đề xuất của mình: giữ câu gợi ý thao tác (câu 3, đặt ngay trên bảng) và đổi bong bóng mascot sang câu không mang tính hướng dẫn (hoặc bỏ bong bóng). Có đồng ý không?
  JA: 表の直上にある操作説明（「工程名を押すと〜」）を残し、マスコットの吹き出しは操作説明ではない一言に変更（または削除）する案でよろしいですか。
- **Q2.** Câu 3 nói 「しぼり込めます」 nhưng thực tế sản phẩm không liên quan chỉ bị làm mờ. Đổi thành 「工程名を押すと、その工程で使える製品が分かります。」 (bấm tên công đoạn sẽ thấy sản phẩm dùng được ở công đoạn đó) có được không? Hay muốn đổi hành vi thành ẩn hẳn?
  JA: 現在は工程名を押すと対象外の製品が薄く表示される（非表示にはならない）動きのため、「しぼり込めます」より「工程名を押すと、その工程で使える製品が分かります。」の方が実際の動きに合います。この文言でよろしいですか。それとも対象外の製品を非表示にする動きに変更しますか。
- **Q3.** Câu lead của section (câu 1) cũng nói "xem được trong một bảng". Có rút gọn luôn không, chỉ giữ ý 「いちばん困っている工程から、小さく始められます」?
  JA: セクションのリード文も「一覧で確認できます」と説明が重なっています。リード文は「いちばん困っている工程から、小さく始められます。」の要点のみに短くしてよろしいですか。
- **Q4.** Câu hướng dẫn dùng chữ 「押す」 (bấm, dùng được cho cả chuột và chạm) có ổn không, hay muốn tách 「クリック」/「タップ」 theo thiết bị?
  JA: 操作説明は「押す」（マウス・タップ共通）の表現でよろしいですか。端末ごとに「クリック／タップ」で出し分けますか。

## 5. Ghi chú triển khai
- Sửa text trong [index.html](../index.html) (và key EN nếu cập nhật). Câu giữ lại cũng phải đạt cỡ chữ/tương phản theo #10/#11.
