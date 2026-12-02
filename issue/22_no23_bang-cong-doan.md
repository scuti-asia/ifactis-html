# #22 [Medium][Sales No.23] Bảng 工程別: dễ đọc hơn
> 工程別一覧の可読性を改善 / Improve the process-solution overview

| | |
|---|---|
| Issue | [scuti-asia/ifactis-service-site#22](https://github.com/scuti-asia/ifactis-service-site/issues/22) |
| Ưu tiên | Medium |
| Nhóm | Chữ, bố cục, cách ghi |
| Phân loại | **A**: làm được ngay (câu mô tả cuối cùng chờ #20) |
| Liên quan | #6 (No.03), #26 (No.14), #20 (No.18), #10 (No.21), #11 (No.22), #23 (No.24) |

## 1. Định nghĩa yêu cầu

**Vị trí:** 工程別ソリューション (bảng tổng hợp)

**Hiện trạng (Sales báo):**
- Chữ tiếng Anh dưới tên công đoạn (PLAN, SOURCE…) cỡ 10px.
- Mô tả sản phẩm 12px màu xám nhạt.
- Tag trong bảng cũng khá nhỏ.

**Vấn đề (góc nhìn Sales):** Nhìn được toàn bộ trong một bảng là rất tốt. Nhưng chữ nhỏ và nhiều thông tin, nên khó nắm nhanh "sản phẩm nào làm gì".

**Đề xuất của Sales:** Làm phần mô tả dưới tên sản phẩm (生産管理, 人員配置…) to và đậm hơn một chút; chữ tiếng Anh để khiêm tốn hơn.

**Cần xác nhận (từ Sales):** (để trống)

**Hướng xử lý đề xuất trong issue:**
- Dùng mô tả đã duyệt từ No.3/18 (#6, #20) và quy tắc cỡ chữ/tương phản từ No.21/22 (#10, #11).
- Xây dựng thứ bậc rõ: **công đoạn / vai trò bằng tiếng Nhật** là chính; giảm nhấn mạnh tiếng Anh và tag.
- Nếu bảng không vừa trên mobile thì dùng bố cục mobile riêng, dễ dùng, hoặc cuộn ngang rõ ràng, **không thu nhỏ chữ**.

## 2. Hiện trạng trong code: số đo thực tế (01/12/2026)

| Thành phần | Cỡ chữ (PC / mobile) | Tương phản | CSS |
|---|---|---|---|
| Nhãn EN công đoạn (PLAN…) | 10px / ẩn | 3.25:1 | `.pm-col small` [style.css:806](../assets/css/style.css#L806) |
| Số công đoạn (01…) | 14px / 12px | 3.50:1 | `.pm-col .pn` |
| Tên công đoạn tiếng Nhật (生産計画…) | 14px / 12.5px | 15.7:1 | `.pm-jp` |
| "iFactiS" trước tên sản phẩm | 11px | 3.50:1 | `.pm-pname small` |
| **Vai trò sản phẩm (生産管理…)** | **11.5px** | **3.43:1** | `.pm-pcat` [style.css:841](../assets/css/style.css#L841) |
| Pill theo công đoạn (受注・計画…) | 12.5px / 12px | đạt | `.pm-pill` [style.css:847](../assets/css/style.css#L847) |
| Ô góc PRODUCT / STAGE | 11px | 3.25:1 | `.pm-corner` |
| Chú giải (主な活用工程…) | 12.5px / 11.5px | đạt | `.pm-legend` |

**Hành vi hiện tại:**
- Bấm tên công đoạn sẽ **làm mờ** các dòng sản phẩm không liên quan (không ẩn), kèm dòng trạng thái và nút 「すべて表示」.
- Rê chuột vào một dòng thì công đoạn liên quan sáng lên; có hình thùng hàng chạy dọc theo dòng công đoạn.
- Mobile (≤ 767px): mỗi sản phẩm thành một thẻ xếp dọc. Hàng công đoạn thành dải pill **cuộn ngang nhưng thanh cuộn bị ẩn** (người xem có thể không biết là cuộn được).

## 3. Output cần đạt (điều kiện hoàn thành)
- [ ] Người xem nhận ra công đoạn, sản phẩm và vai trò theo một thứ bậc thị giác nhất quán.
- [ ] Mô tả và nhãn có ý nghĩa đạt mức cỡ chữ/tương phản đã thống nhất.
- [ ] Cả 9 link sản phẩm và điều khiển công đoạn dùng được trên PC/mobile, kể cả bàn phím và thao tác cuộn bảng (nếu có).
- [ ] PR/preview ghi rõ thay đổi, kết quả kiểm tra PC/mobile và các điểm còn chờ. Không sửa LP.

## 4. Điểm chưa rõ: cần QA khách hàng

- **Q1.** Thứ tự ưu tiên trong ô sản phẩm: (a) tên sản phẩm (EN) → vai trò tiếng Nhật to và đậm ở dưới; hay (b) vai trò tiếng Nhật đặt **trước** tên sản phẩm (đúng như #6: "công việc trước tên")?
  JA: 製品欄の表示順は、(a) 製品名（英語）の下に日本語の役割を大きく太く表示、(b) 日本語の役割を製品名の前に表示（#6の「業務を製品名より先に」の方針）、のどちらがよいですか。
- **Q2.** Nhãn tiếng Anh công đoạn (PLAN, SOURCE…): giữ nhỏ làm phụ, hay bỏ hẳn ở bản tiếng Nhật?
  JA: 工程名の下の英語表記（PLAN・SOURCEなど）は、控えめに残しますか、日本語版では削除しますか。
- **Q3.** Chữ nhỏ "iFactiS" trước tên sản phẩm có giữ không?
  JA: 製品名の前の小さな「iFactiS」表記は残しますか。
- **Q4.** Trong lúc chờ mô tả chuẩn (#20), có đồng ý cải thiện cỡ chữ và màu với text hiện tại trước không?
  JA: 正式な製品説明（#20）が決まるまでの間、現在の文言のまま文字サイズ・色の改善を先行してよろしいですか。
- **Q5.** Mobile: giữ dạng thẻ xếp dọc hiện tại (và thêm dấu hiệu "cuộn ngang được" cho dải công đoạn), hay đổi sang bảng cuộn ngang?
  JA: スマホでは、現在の製品ごとのカード表示（工程の帯に横スクロールできる目印を追加）を維持しますか、それとも表の横スクロール表示にしますか。
- **Q6.** Chú giải (主な活用工程 / 関連する工程 / 全工程を横断) có giữ không?
  JA: 凡例（主な活用工程／関連する工程／全工程を横断）は残しますか。

## 5. Ghi chú triển khai
- Làm cùng #10/#11: tăng `.pm-pcat` lên ≥ 14px, màu `--ink-2`; nhãn EN ≥ 13px hoặc ẩn; pill ≥ 13px.
- Kiểm tra lại chiều rộng cột (cột sản phẩm hiện 264px) sau khi chữ to lên.
- Câu hướng dẫn trùng lặp xử lý ở #26.
