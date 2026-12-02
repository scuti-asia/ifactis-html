# #5 [High][Sales No.02] Quy trình & thời gian triển khai
> 導入の流れ・期間の説明 / Explain rollout steps and timing

| | |
|---|---|
| Issue | [scuti-asia/ifactis-service-site#5](https://github.com/scuti-asia/ifactis-service-site/issues/5) |
| Ưu tiên | High |
| Nhóm | Luồng liên hệ & hướng dẫn triển khai |
| Phân loại | **B**: dựng được layout section; các bước và thời gian chờ khách duyệt |
| Liên quan | #15 (No.08), #18 (No.11) |

## 1. Định nghĩa yêu cầu

**Vị trí:** Toàn site (thiếu nội dung)

**Hiện trạng (Sales báo):** Không thấy thông tin về quy trình triển khai và thời gian để triển khai.

**Vấn đề (góc nhìn Sales):** Nếu hình dung được "sau khi liên hệ thì mọi việc diễn ra thế nào", khách lần đầu sẽ yên tâm liên hệ hơn.

**Đề xuất của Sales:**
- Thêm section 「導入の流れ」 (quy trình triển khai), ví dụ:
  **Tư vấn miễn phí → Khảo sát hiện trường → Bắt đầu nhỏ từ 1 công đoạn → Kiểm tra hiệu quả → Mở rộng sang công đoạn khác.**
- Kèm thời gian tham khảo để khách dễ hình dung hơn.

**Cần xác nhận (từ Sales):** Có đăng được thời gian triển khai tham khảo không?

**Hướng xử lý đề xuất trong issue:**
- Xác nhận với Murata/phụ trách sản phẩm: quy trình dịch vụ thực tế, buổi tư vấn đầu có miễn phí không, điều kiện để bắt đầu từ 1 công đoạn, khoảng thời gian có thể đăng.
- Chỉ dùng các bước đã được duyệt. Chuỗi bước Sales đưa ra chỉ là đề xuất, **không phải dịch vụ đã cam kết**.
- Không tự đặt ra thời gian chuẩn; nếu cần thì giải thích thời gian phụ thuộc vào yếu tố nào.

## 2. Hiện trạng trong code (01/12/2026)
- **Chưa có** section quy trình triển khai.
- Nội dung gần nghĩa đang nằm rải rác:
  - Thẻ tư vấn ở Contact ([index.html:852](../index.html#L852)): 「現場の状況を伺い、進め方をご提案します」「一部の工程・部署から小さく試せます」.
  - Keyword 01 ([index.html:367](../index.html#L367)): 「最初の打ち合わせで、私たちが聞くこと」.
  - Phần 製造業から生まれた理由 có chu trình 困る → 試す → 磨く. Đây là **cách phát triển sản phẩm**, không phải quy trình triển khai cho khách, nên dễ gây nhầm nếu đặt gần section mới.

## 3. Output cần đạt (điều kiện hoàn thành)
- [ ] Các bước đã được duyệt và người phụ trách từng bước được ghi nhận.
- [ ] Người xem tìm được "sau khi liên hệ thì chuyện gì xảy ra" và hành động tiếp theo của họ.
- [ ] Nếu đăng thời gian thì phải ghi rõ phạm vi và điều kiện tiền đề. Không hiển thị ngày hay cam kết chưa xác nhận.
- [ ] PR/preview ghi rõ thay đổi, kết quả kiểm tra PC/mobile và các điểm còn chờ. Không sửa LP.

## 4. Điểm chưa rõ: cần QA khách hàng

- **Q1.** Các bước triển khai chính thức là gì? Chuỗi Sales đề xuất (無料相談 → 現場の確認 → 1工程から小さく開始 → 効果確認 → 横展開) có đúng với thực tế không?
  JA: 正式な導入ステップを教えてください。営業案（無料相談→現場の確認→1工程から小さく開始→効果確認→横展開）は実際の進め方と合っていますか。
- **Q2.** Buổi tư vấn đầu có miễn phí không? Khảo sát hiện trường có mất phí không, có tới tận nơi (kể cả nhà máy ở nước ngoài) không?
  JA: 初回相談は無料と記載してよいですか。現場の確認（訪問調査）は有償・無償どちらですか。海外工場への訪問も対象ですか。
- **Q3.** Có đăng được thời gian tham khảo không? Nếu được thì tính từ bước nào tới bước nào (ví dụ từ tư vấn tới lúc bắt đầu chạy thử), cho sản phẩm nào, với điều kiện tiền đề gì (quy mô, số công đoạn, thiết bị…)?
  JA: 期間の目安は掲載できますか。掲載する場合、どの段階からどの段階まで（例：初回相談から試験運用開始まで）、どの製品について、どのような前提条件（規模・工程数・機器など）での目安でしょうか。
- **Q4.** "Bắt đầu từ 1 công đoạn" áp dụng cho mọi sản phẩm hay có giới hạn? Có gói dùng thử (トライアル/PoC) không?
  JA: 「1工程から小さく開始」はすべての製品で可能ですか。トライアル（PoC）の仕組みはありますか。
- **Q5.** Ai phụ trách từng bước (Sales, kỹ thuật, đối tác)? Có cần hiển thị trên site không?
  JA: 各ステップの担当（営業・技術・パートナー等）を教えてください。サイトへの記載は必要ですか。
- **Q6.** Có hỗ trợ sau triển khai (定着支援, bảo trì) không? Có đưa vào quy trình không?
  JA: 導入後のサポート（定着支援・保守）はありますか。流れの中に含めますか。
- **Q7.** Đặt section ở đâu? Đề xuất của mình: ngay trước phần Contact.
  JA: セクションの配置は、お問い合わせの直前でよろしいでしょうか。
- **Q8.** Có muốn gộp "Quy trình triển khai" và "FAQ" (#18) thành một khu vực không?
  JA: 「導入の流れ」と「よくある質問」（#18）を一つのまとまりとして配置しますか。

## 5. Ghi chú triển khai
- **Làm trước được:** layout timeline 5 bước (PC ngang, mobile dọc) với text tạm, chỉ để trên preview.
- **Lưu ý:** tách biệt rõ với chu trình 困る→試す→磨く để người xem không nhầm.
