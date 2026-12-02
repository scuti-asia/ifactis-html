# #13 [Medium][Sales No.06] Số liệu ở hero: căn cứ & cụ thể hơn
> 実績バーの根拠・具体性 / Verify and clarify hero statistics

| | |
|---|---|
| Issue | [scuti-asia/ifactis-service-site#13](https://github.com/scuti-asia/ifactis-service-site/issues/13) |
| Ưu tiên | Medium |
| Nhóm | Cách trình bày & mô tả sản phẩm (dữ liệu tạm) |
| Phân loại | **B**: ghi tên nước làm được ngay; số liệu mới chờ khách |
| Liên quan | #7 (No.04), #19 (No.12), #9 (No.17) |

## 1. Định nghĩa yêu cầu

**Vị trí:** Hero (thanh số liệu)

**Hiện trạng (Sales báo):** 「3ヵ国／4言語／自社工場」 (3 nước / 4 ngôn ngữ / nhà máy của chính mình).

**Vấn đề (góc nhìn Sales):** Khó thấy các con số này liên quan gì tới lợi ích của khách.

**Đề xuất của Sales:**
- Nếu được, dùng số cho thấy hiệu quả hoặc quy mô vận hành (ví dụ: vận hành ○ năm, đang chạy ở ○ cơ sở của công ty).
- Nếu khó thì chỉ cần ghi tên nước như 「3ヵ国（日本・ベトナム・インドネシア）」 cũng đã cụ thể hơn.

**Cần xác nhận (từ Sales):** Những con số thật có thể dùng.

**Hướng xử lý đề xuất trong issue:**
- Hỏi Murata/Sales về nguồn, thời điểm, định nghĩa và phạm vi được phép của từng chỉ số.
- Phân biệt: nước có thể cung cấp, nơi đang triển khai thật, ngôn ngữ giao diện, hỗ trợ theo từng sản phẩm.
- Nếu chưa có số về hiệu quả hay quy mô thì dùng câu giải thích đã xác minh. Không biến "có thể cung cấp" thành số khách hàng hay số hiệu quả.

## 2. Hiện trạng trong code (01/12/2026)
- **Thanh số liệu hero** ([index.html:184](../index.html#L184)):

| Nhãn | Giá trị | Phụ |
|---|---|---|
| 稼働している国 (nước đang vận hành) | **3** ヵ国 | chip JP · ID · VN |
| 現場画面の対応言語 (ngôn ngữ màn hình hiện trường) | **4** 言語 | chip JA · EN · ID · VI |
| 量産ラインで実証 (đã kiểm chứng trên dây chuyền sản xuất hàng loạt) | **自社工場** | – |

- Nhãn 「稼働している国」 ngầm hiểu là **đang vận hành thật**, cần xác nhận đúng nghĩa.
- **Section 導入実績** ([index.html:718](../index.html#L718)) cũng đang công khai số tạm: 累計導入社数 `000社＋`, 継続利用率 `00.0％以上`, danh sách ngành, logo giả, kèm ghi chú 「※数値・業界・ロゴはデザイン用の仮表示です。」. Điều kiện hoàn thành có nói "không để số mẫu xuất hiện công khai", nên phần này cũng liên quan.

## 3. Output cần đạt (điều kiện hoàn thành)
- [ ] Mọi con số hiển thị đều có nguồn, định nghĩa, phạm vi và đã được duyệt.
- [ ] Câu về nước/ngôn ngữ nói rõ đang đếm cái gì.
- [ ] Không có giá trị mẫu (○, 000…) hay số hiệu quả/quy mô chưa xác minh xuất hiện công khai.
- [ ] PR/preview ghi rõ thay đổi, kết quả kiểm tra PC/mobile và các điểm còn chờ. Không sửa LP.

## 4. Điểm chưa rõ: cần QA khách hàng

- **Q1.** Có số liệu thật về quy mô hoặc hiệu quả được phép đăng không (số năm vận hành, số nhà máy/dây chuyền, số người dùng…)? Xin kèm nguồn, thời điểm và định nghĩa.
  JA: 掲載可能な実数（運用年数・稼働拠点数/ライン数・利用者数など）はありますか。ある場合、出典・時点・定義もあわせて教えてください。
- **Q2.** "3ヵ国" đếm cái gì: nước đang **vận hành thật** (nhà máy 一井 ở JP/ID/VN?) hay nước **có thể hỗ trợ**? Áp dụng cho tất cả sản phẩm hay chỉ một số?
  JA: 「3ヵ国」は何を数えていますか。実際に稼働している国（一井グループの日本・インドネシア・ベトナム工場など）でしょうか、対応可能な国でしょうか。全製品が対象ですか。
- **Q3.** "4言語" (JA/EN/ID/VI) là ngôn ngữ giao diện màn hình hiện trường. Áp dụng cho cả 9 sản phẩm hay chỉ một số?
  JA: 「4言語（日本語・英語・インドネシア語・ベトナム語）」は、9製品すべての現場画面で対応していますか。一部の製品のみでしょうか。
- **Q4.** Nếu chưa có số mới, có đồng ý đổi chip mã nước thành tên đầy đủ 「日本・インドネシア・ベトナム」 không? Thứ tự nào?
  JA: 新しい数値がない場合、国コード（JP・ID・VN）を「日本・インドネシア・ベトナム」の国名表記に変更してよろしいですか。並び順のご希望はありますか。
- **Q5.** Section 導入実績 (000社, 00.0%, logo giả, ngành): có số thật không? Nếu chưa có thì có ẩn section này trước khi công khai không?
  JA: 「導入実績」セクション（000社・00.0%・ダミーロゴ・対応業界）は実数がありますか。ない場合、公開前に非表示にしますか。

## 5. Ghi chú triển khai
- **Làm trước được:** đổi chip sang tên nước (chờ khách đồng ý Q4). Chuẩn bị cách ẩn hoặc hiện section 導入実績 bằng một class/flag.
- **Không được làm:** đăng số chưa xác minh.
