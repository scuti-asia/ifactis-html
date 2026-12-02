# #14 [Medium][Sales No.07] Sau phần Voices: dẫn tới hành động tiếp theo
> 現場の声から次の行動へ / Add next steps after workplace concerns

| | |
|---|---|
| Issue | [scuti-asia/ifactis-service-site#14](https://github.com/scuti-asia/ifactis-service-site/issues/14) |
| Ưu tiên | Medium |
| Nhóm | Luồng liên hệ & hướng dẫn triển khai |
| Phân loại | **A/B**: nút "Tư vấn" làm được ngay; nút tài liệu chờ #4; link VOICE → sản phẩm chờ xác nhận |
| Liên quan | #4 (No.01), #6 (No.03), #25 (No.13) |

## 1. Định nghĩa yêu cầu

**Vị trí:** 現場の声 (VOICES)

**Hiện trạng (Sales báo):** Đưa ra 6 nỗi lo để tạo sự đồng cảm.

**Vấn đề (góc nhìn Sales):** Cấu trúc rất dễ đồng cảm. Nếu ngay lúc người xem đồng cảm có chỗ để bước tiếp thì càng tốt.

**Đề xuất của Sales:**
- Cuối section đặt câu dẫn 「1つでも当てはまったら」 (nếu thấy đúng dù chỉ 1 điều) kèm nút tới Tư vấn và Tải tài liệu, để người xem bước tiếp một cách tự nhiên.
- Mỗi VOICE có link tới sản phẩm liên quan sẽ giúp hiểu sản phẩm hơn.

**Cần xác nhận (từ Sales):** (để trống)

**Hướng xử lý đề xuất trong issue:**
- Gắn mỗi nỗi lo với sản phẩm hoặc tình huống sử dụng đã xác nhận.
- Thêm hành động tiếp theo rõ ràng sau section.
- Luồng tài liệu làm cùng No.1 (#4). Nếu PDF chưa có, có thể review trước với luồng Tư vấn đang chạy.
- 6 nỗi lo là **ví dụ**, không ngầm hiểu là lời khách hàng thật (testimonial).

## 2. Hiện trạng trong code (01/12/2026)
- Section Voices ([index.html:222](../index.html#L222)) gồm:
  - tiêu đề 「こんな声、あなたの工場でも聞きませんか。」;
  - bong bóng mascot 「うちの工場にも、ありそう…？」;
  - 6 VOICE (bảng dưới);
  - dải kết luận 「問題は「人」ではなく、「仕組み」にあります。」 ([index.html:281](../index.html#L281)).
- **Không có nút** nào trong section này.

| VOICE | Nhãn | Câu | Người nói |
|---|---|---|---|
| 01 | 属人化 | あの人が休むと、止まってしまう工程がある。 | 工場長 |
| 02 | 教育の負担 | 同じことを、何度も、何人にも教えている。 | 現場監督者 |
| 03 | 情報の分散 | 情報が、紙とExcelと口頭にバラバラにある。 | 生産管理 |
| 04 | 人のせいになる | 不具合が出ると、結局“人のミス”で片付けてしまう。 | 品質保証 |
| 05 | 技能伝承 | ベテランの技を、辞めてしまう前に会社に残したい。 | 経営者 |
| 06 | 管理の負担 | システムを入れたら、入力作業が増えただけだった。 | 現場リーダー |

## 3. Output cần đạt (điều kiện hoàn thành)
- [ ] Mỗi nỗi lo có link sẽ dẫn tới sản phẩm hoặc phần giải thích liên quan đã xác nhận.
- [ ] Section có hành động tiếp theo rõ ràng, hoạt động trên PC/mobile và bàn phím.
- [ ] Text CTA khớp với đích đến. Không hứa tải tài liệu khi chưa có.
- [ ] PR/preview ghi rõ thay đổi, kết quả kiểm tra PC/mobile và các điểm còn chờ. Không sửa LP.

## 4. Điểm chưa rõ: cần QA khách hàng

- **Q1.** Cuối section đặt câu dẫn 「1つでも当てはまったら」 cùng nút 「業務改善を相談する」 (→ phần Contact) có được không? Khi có tài liệu (#4) thì thêm nút 「資料請求」.
  JA: セクション末尾に「1つでも当てはまったら」＋「業務改善を相談する」ボタン（お問い合わせへ）を設置してよろしいですか。資料（#4）の準備後に「資料請求」ボタンも追加する想定です。
- **Q2.** Link từng VOICE tới sản phẩm: xin xác nhận bảng ứng dụng sau. **Bảng dưới là bản nháp do phía mình đề xuất, chưa được xác nhận.**

  | VOICE | Sản phẩm đề xuất (nháp) |
  |---|---|
  | 01 属人化 | WorkTag (chỉ thị công việc), TalentLine (bố trí nhân sự) |
  | 02 教育の負担 | WorkTag, Knowledge |
  | 03 情報の分散 | Nexus |
  | 04 人のせいになる | Vision |
  | 05 技能伝承 | Knowledge |
  | 06 管理の負担 | Không gắn sản phẩm cụ thể → dẫn tới 個別のご相談 |

  JA: 各VOICEから関連製品へのリンクについて、以下の対応案（当方の仮案・未確認）をご確認ください。01 属人化→WorkTag・TalentLine／02 教育の負担→WorkTag・Knowledge／03 情報の分散→Nexus／04 人のせいになる→Vision／05 技能伝承→Knowledge／06 管理の負担→特定製品ではなく個別相談へ。
- **Q3.** Có cần ghi chú để 6 câu VOICE không bị hiểu là lời khách thật không (ví dụ 「よくあるお悩みの例」)?
  JA: 6つの声が実際のお客様の発言と誤解されないよう、「よくあるお悩みの例」などの注記を入れますか。
- **Q4.** Đặt nút ngay **sau** dải kết luận 「仕組み」, hay **bên trong** dải?
  JA: ボタンは「問題は仕組みにあります」の帯の直後に置きますか、帯の中に組み込みますか。

## 5. Ghi chú triển khai
- **Làm trước được:** nút Tư vấn cuối section (dùng lại `.btn-red`, `data-track="voices_contact"`).
- Link từng VOICE chờ Q2. Nút tài liệu chờ #4.
- Câu trong bong bóng mascot làm cùng #25 để không lặp ý.
