# Báo cáo bản thử nghiệm đầu tiên (theo issue #27): trước / sau

- Ngày: 01/12/2026
- Nhánh: `feature/issue27-first-version`, **chưa commit, chưa push, chưa deploy**
- "Trước" = commit `a4eab2a` (master). "Sau" = working tree hiện tại.
- Xem so sánh: mở [index.html](index.html) trong trình duyệt. Ảnh gốc nằm trong [before/](before/) và [after/](after/), số đo trong `before/metrics.json` và `after/metrics.json`.

## Cách làm

Theo đề xuất của Murata ở [#27](https://github.com/scuti-asia/ifactis-service-site/issues/27): phía dev làm trước một bản chạy được, dựa trên thông tin đang có. Sales và phụ trách sản phẩm xác nhận dữ kiện song song.

Thông tin chưa có thì điền **ví dụ** và gắn nhãn vàng nét đứt trên trang để Sales nhìn là biết:

| Nhãn | Ý nghĩa | Số chỗ |
|---|---|---|
| `確認中` | Dữ kiện đang chờ Murata, Sales hoặc phụ trách sản phẩm xác nhận | 8 |
| `回答案` | Câu trả lời FAQ là bản nháp | 6 |
| `例` | Giá trị ví dụ (thời gian phản hồi, giờ tiếp nhận…) | 4 |
| `プレビュー` | Form demo, không gửi dữ liệu | 1 |
| `掲載イメージ` | Case A/B/C là công ty giả, chỉ để xem layout | 3 |

Khi chốt nội dung chỉ cần tìm `class="tbd"` để thay hoặc xóa.

**Ngoại lệ:** #27 yêu cầu rõ *"Omit fictional quotes, placeholder figures and logos"*. Vì vậy mình **không** điền ví dụ cho: con số hiệu quả, lời trích dẫn của khách, logo khách hàng và số điện thoại. Mấy chỗ này để ô `確認中` hoặc bỏ hẳn.

## Số liệu đo (Chrome, cùng một script cho cả hai bản)

| Chỉ số | 1440 | 768 | 390 | 320 |
|---|---|---|---|---|
| Chữ < 13px | 117 → 22 | 110 → 22 | 128 → 22 | 128 → 22 |
| Không đạt tương phản AA | 98 → 0 | 98 → 0 | 90 → 0 | 90 → 0 |
| Ngắt giữa từ | 2 → 1* | 7 → 0 | 2 → 1* | 3 → 1* |
| Tràn ngang | – | – | – | 326px → không |

- 22 chỗ còn dưới 13px đều là nhãn phụ tiếng Anh, luôn có tiếng Nhật đi kèm.
- \* Chỗ còn lại là ranh giới 文節 hợp lệ, công cụ tách từ báo nhầm.
- Nút CTA ở hero thấy được ngay màn hình đầu ở cả 4 kích thước. Trước đó nút bị khuất ở 320×568. Mép dưới nút: 390×844: 660 → 568, 375×667: 655 → 523, 320×568: 671 → 507.

## Thay đổi theo từng issue

| Issue | Đã làm | Còn chờ (ai) |
|---|---|---|
| #4 Tài liệu | Nút 「サービス資料を請求する」 ở Voices, dưới danh sách sản phẩm, menu mobile, CTA cố định và phần liên hệ. Form demo (công ty, tên, email bắt buộc; công đoạn tùy chọn; đồng ý chính sách), có kiểm tra trường bắt buộc, không gửi. Dùng chữ "請求" thay vì "ダウンロード". | File PDF, nơi nhận, người follow-up, chính sách bảo mật (S1, S2, P1). Nối với form thật (HubSpot?). |
| #5 Quy trình | Section mới 5 bước, không đăng thời gian cụ thể. | Nội dung bước, người phụ trách, phạm vi miễn phí (S3, S4). |
| #6 Chọn theo vấn đề | Tab 「お悩みから探す」 với 9 thẻ 「こんな課題に」, cả thẻ là một link sang LP. Bảng công đoạn chuyển sang tab 2. Chip công đoạn ở hero bấm vào sẽ lọc bảng. | Câu mô tả 9 sản phẩm do mình viết từ thông tin site đang có (P3). |
| #7 Case | Case 一井 có bảng thông tin và luồng 課題 → 取り組み → 効果 → 現場の声. Bỏ câu trích dẫn tạm. Case A/B/C gắn nhãn 掲載イメージ. | Case thật, số liệu, ảnh, lời khách, quyền đăng (S5). |
| #8 Hero | Câu phụ về dịch vụ, chip 「工程から探す」. Quan hệ với 一井 thành dòng phụ dưới CTA. | Ảnh thật (S5). |
| #9 Đơn vị cung cấp | Footer dùng câu Sales đề xuất 「開発・提供：株式会社スクーティー（自動車部品メーカー一井のグループ企業）」, gắn 確認中. | Cách ghi chính thức, địa chỉ (P1). |
| #10 Cỡ chữ | Thân bài 16px (mobile 15 → 16). Nhãn có nghĩa ≥ 13px. Mô tả trong bảng 11.5 → 13.5px. | – |
| #11 Tương phản | `--ink-3` #7c8aa1 → #5a6880 (trên nền trắng 3.5 → 5.6:1). Dòng sự kiện, gợi ý và chú thích đậm hơn. 「参加無料」 có viền đỏ. | Thông tin sự kiện có đúng không (P4). |
| #12 Câu phụ hero | 「生産管理・作業指示・検査・在庫・出荷まで。工場の“人頼み”を減らす現場向けのシステムを、いちばん困っている工程から導入できます。」 | Phạm vi dịch vụ (S3, P2, P3). |
| #13 Số liệu | Ghi rõ tên nước và tên ngôn ngữ. Bỏ section Track record (000社＋, 00.0％, logo giả). | Định nghĩa "稼働" và phạm vi theo sản phẩm (P2, S5). |
| #14 Sau Voices | Link sản phẩm cho từng VOICE theo bảng tạm. Ghi chú 「よくあるお悩みの例」. Khối 「ひとつでも当てはまったら」 với 2 nút. | Bảng ghép VOICE với sản phẩm (P3). |
| #15 Thứ tự | Hero → Voices → Sản phẩm → Case → Cách nghĩ → Nguồn gốc → Sự kiện/Tin tức → Quy trình → FAQ → Liên hệ. Menu cập nhật theo. | Feedback từ preview. |
| #16 Kênh liên hệ | Tách "xác nhận đã nhận" với "liên lạc trả lời", có giờ tiếp nhận và ngôn ngữ, đều gắn `例`. Không đăng số điện thoại. | Team phụ trách, thời gian phản hồi, giờ làm, điện thoại (S2). |
| #17 Ưu tiên khách | Thẻ tư vấn là luồng chính, tuyển đối tác thành hàng phụ. Menu header bỏ パートナー募集. | Đích đến cho đối tác (S2). |
| #18 FAQ | 7 câu dạng mở/đóng. Câu trả lời 1–6 gắn `回答案`. | Câu trả lời chính thức (S3, S4, P1, P3). |
| #19 AI | Ô 「AIの使いどころ」 chỉ có ở Vision và Knowledge (gắn 確認中), lấy theo ví dụ trong góp ý của Sales. | Chức năng AI thật và giới hạn (P3). |
| #20 Mô tả thống nhất | Một bộ "vai trò" dùng chung cho thẻ, bảng và form. | Duyệt câu chữ (P3). |
| #21 Xuống dòng | Chrome/Edge dùng `auto-phrase`. Safari/Firefox dùng `keep-all` + `<wbr>`, có `overflow-wrap: anywhere` làm lưới an toàn. Nhãn section bỏ `nowrap`. Nút được xuống dòng theo 文節 khi màn hình ≤ 360px. | Sheet 「改行チェック」 để đối chiếu. **Chưa test trên Safari thật.** |
| #22 Bảng công đoạn | Vai trò sản phẩm 13.5px đậm, pill 13.5px, chữ tiếng Anh dưới tên công đoạn để phụ, ô góc bảng dùng tiếng Nhật, có `<wbr>` cho pill. | – |
| #23 Nhãn tiếng Nhật | Nhãn section: tiếng Nhật 16px đậm làm chính, tiếng Anh 12px làm phụ. Kicker ở phần liên hệ cũng vậy. | – |
| #24 CTA mobile | Thu gọn khoảng trống hero, ẩn animation khi màn hình thấp. CTA cố định 2 nút, hiện khi nút hero nằm ngoài màn hình, ẩn ở phần liên hệ và footer. | Danh sách màn hình mục tiêu. |
| #25 Câu Voices | 「ひとつでも、当てはまりますか？」 (phương án b), không lặp với H2. | Murata duyệt. |
| #26 Hướng dẫn trùng | Chỉ còn một câu 「工程名を押すと、その工程で使える製品が分かります。」. Lead rút gọn, bong bóng đổi sang câu không mang tính hướng dẫn. | – |

Bản tiếng Anh: đã thêm bản dịch cho mọi key mới. Kiểm tra ở 1440/390/320 không còn chữ Nhật lọt vào, ngoại trừ các chữ trang trí có chủ ý từ trước (現場・職人・簡単・困る・試す・磨く). Có sửa thêm một lỗi tràn ngang ở footer bản EN tại 320px, lỗi này có sẵn từ bản gốc.

## Đã kiểm tra

- Không có lỗi hay cảnh báo console (JA/EN × 1440/390/320).
- Tab: chuyển bằng chuột và bàn phím được.
- Chip 「品質管理」 ở hero: mở tab công đoạn, lọc ra 2 sản phẩm, làm mờ 7.
- Form: báo lỗi khi bỏ trống, báo đã kiểm tra khi nhập đủ.
- CTA cố định ở 320×568 và 390×844: ẩn lúc đầu (nút hero đang hiện), hiện khi cuộn giữa trang, ẩn khi tới phần liên hệ.

## Chưa làm / cần quyết định

- Chưa commit, push hay deploy preview Vercel. Bước 1 của #27 cần URL preview để Sales xem.
- Chưa test trên Safari/iPhone thật. Ảnh chụp đều từ Chrome headless.
- Nút 「相談フォームへ」 và link パートナー vẫn là `#`, vì repo chưa có form thật.
