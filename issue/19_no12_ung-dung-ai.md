# #19 [Medium][Sales No.12] Cụ thể hóa cách dùng AI theo từng sản phẩm
> AIの用途を製品ごとに具体化 / Describe verified AI use cases

| | |
|---|---|
| Issue | [scuti-asia/ifactis-service-site#19](https://github.com/scuti-asia/ifactis-service-site/issues/19) |
| Ưu tiên | Medium |
| Nhóm | Cách trình bày & mô tả sản phẩm |
| Phân loại | **C**: chờ phụ trách sản phẩm xác nhận chức năng AI |
| Liên quan | #6 (No.03), #13 (No.06), #20 (No.18) |

## 1. Định nghĩa yêu cầu

**Vị trí:** Toàn site (truyền tải việc ứng dụng AI)

**Hiện trạng (Sales báo):** Site có lập trường 「AIで何ができるか、からは始めません」 (chúng tôi không bắt đầu từ việc "AI làm được gì").

**Vấn đề (góc nhìn Sales):** Lập trường rất tốt. Nhưng với người đang tìm sản phẩm có dùng AI, nếu thấy được AI được dùng ở đâu thì sẽ hấp dẫn hơn.

**Đề xuất của Sales:** Với sản phẩm có dùng AI, giới thiệu cụ thể chỗ dùng. Ví dụ: nhận dạng hình ảnh để phát hiện sót kiểm tra, tìm tài liệu bằng ngôn ngữ tự nhiên…

**Cần xác nhận (từ Sales):** Từng sản phẩm có dùng AI không. **Danh sách của Sales có cả phần do Claude suy đoán nên cần xác nhận.**

**Hướng xử lý đề xuất trong issue:**
- Lập bảng do phụ trách sản phẩm xác nhận: sản phẩm → chức năng AI thực tế → công việc hỗ trợ → giới hạn.
- Giữ thông điệp "hiện trường trước"; AI chỉ là phương tiện, mô tả ở chỗ phù hợp.
- **Không suy đoán** khả năng nhận diện khuôn mặt, phân tích hình ảnh hay AI tạo sinh chỉ từ tên sản phẩm, ảnh chụp màn hình hoặc ví dụ trong góp ý.

## 2. Hiện trạng trong code (01/12/2026)
- Keyword 01 ([index.html:366](../index.html#L366)): 「…「AIで何ができるか」からは始めません。」
- Không có mô tả AI trong bảng sản phẩm.
- Các sản phẩm có thể liên quan (**chỉ là phỏng đoán, chưa xác nhận**):
  - Vision: 「カメラによる見守り」, pill 「検査抜けの検知」;
  - Knowledge: 「ナレッジ検索」.
- Footer LP Knowledge ghi Vision là 「顔認証と動作検知」 (nhận diện khuôn mặt và phát hiện động tác). Câu này mâu thuẫn với site (xem #20).

## 3. Output cần đạt (điều kiện hoàn thành)
- [ ] Mọi câu nói về AI được công khai đều đã xác nhận cho đúng sản phẩm/phiên bản.
- [ ] Mô tả gắn chức năng với công việc cụ thể ở hiện trường và nêu giới hạn liên quan.
- [ ] Sản phẩm không dùng AI không bị gắn nhãn AI. Loại bỏ các ví dụ chưa được hỗ trợ.
- [ ] PR/preview ghi rõ thay đổi, kết quả kiểm tra PC/mobile và các điểm còn chờ. Không sửa LP.

## 4. Điểm chưa rõ: cần QA khách hàng

- **Q1.** Trong 9 sản phẩm, sản phẩm nào thực sự dùng AI? Với từng sản phẩm, xin cho biết: chức năng AI cụ thể, công việc được hỗ trợ, giới hạn (độ chính xác, điều kiện môi trường…).
  JA: 9製品のうち、実際にAIを使っている製品はどれですか。製品ごとに、具体的なAI機能・支援する業務・制約（精度・利用環境の条件など）を教えてください。
- **Q2.** Các ví dụ của Sales có đúng không: (a) Vision: 「画像認識で検査抜けを検知」 (dùng nhận dạng hình ảnh phát hiện sót kiểm tra), (b) Knowledge: 「資料を自然な言葉で検索」 (tìm tài liệu bằng ngôn ngữ tự nhiên)?
  JA: 営業案の例は正しいでしょうか。(a) Vision「画像認識で検査抜けを検知」、(b) Knowledge「資料を自然な言葉で検索」。
- **Q3.** Vision có chức năng nhận diện khuôn mặt (「顔認証」) không? Nếu có, có lưu ý gì khi đăng (quyền riêng tư) không?
  JA: Visionに顔認証機能はありますか。ある場合、掲載時の注意点（プライバシー面など）はありますか。
- **Q4.** Hiển thị ở đâu: trong mô tả từng sản phẩm (bảng 工程), hay một khối riêng 「AIの使いどころ」?
  JA: AIの活用内容は、各製品の説明（工程表）の中に記載しますか、「AIの使いどころ」として別のまとまりを設けますか。
- **Q5.** Có gắn nhãn "AI" cho sản phẩm có dùng AI không?
  JA: AIを使っている製品に「AI」のラベルを付けますか。
- **Q6.** Câu 「「AIで何ができるか」からは始めません。」 có giữ nguyên không?
  JA: 「『AIで何ができるか』からは始めません。」の一文はそのまま残しますか。

## 5. Ghi chú triển khai
- Làm cùng #6/#20 sau khi có bảng sản phẩm → chức năng đã duyệt.
- **Không thêm** bất kỳ câu nào về AI khi chưa được xác nhận.
