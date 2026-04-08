# Bài tập UX: Phân tích Chatbot NEO - Vietnam Airlines

**Thời gian:** 40 phút | **Cá nhân** | **Sản phẩm:** Chatbot NEO (Vietnam Airlines)
**Người thực hiện:** Lê Minh Tuấn

---

## Phần 1 — Khám phá (15 phút)

**Lời hứa từ Marketing:**
Chatbot NEO được Vietnam Airlines (VNA) định vị là một "trợ lý ảo thông minh", hoạt động 24/7 để hỗ trợ khách hàng các tác vụ như:
* Đặt vé máy bay.
* Tra cứu thông tin chuyến bay, mã đặt chỗ.
* Giải đáp các chính sách về hành lý, thủ tục trực tuyến, hoàn hủy vé.
* Mang đến trải nghiệm nhanh chóng, cá nhân hóa và chuyên nghiệp.

**Thực tế trải nghiệm (Sau quá trình thử nghiệm):**
* **Giao diện (UI):** Tích hợp trực tiếp trên website/app VNA, thiết kế quen thuộc, dễ tiếp cận.
* **Tương tác (AI Feature):** Khá máy móc. NEO thể hiện rõ bản chất là một Rule-based bot (bot theo kịch bản có sẵn) kết hợp NLP cơ bản, thay vì một Generative AI linh hoạt. Khi bị đưa vào các tình huống nhập nhằng, đổi ý liên tục hoặc hỏi các câu ngoài kịch bản, bot xử lý rất kém và thiếu tự nhiên. UI không thay đổi động (ví dụ: thiếu nút bấm điều hướng) khi bot gặp lỗi để hỗ trợ user gỡ rối.

---

## Phần 2 — Phân tích 4 Paths (10 phút)

Dưới đây là phân tích trải nghiệm của Chatbot NEO dựa trên framework 4 paths:

| Path | Câu hỏi cốt lõi | Phân tích trải nghiệm thực tế | Đánh giá |
| :--- | :--- | :--- | :--- |
| **1. Khi AI đúng (Happy Path)** | User thấy gì? Hệ thống confirm thế nào? | Khi hỏi đúng kịch bản (VD: "Quy định hành lý xách tay?"), bot trả lời khá mượt, đưa ra thông tin text rõ ràng hoặc cung cấp link dẫn đến bài viết trên website. **Tuy nhiên, hệ thống thiếu cơ chế confirm/feedback** (VD: hỏi "Câu trả lời này có giúp ích cho quý khách không?") để củng cố độ chính xác của AI. | **Chấp nhận được.** Thực hiện đúng chức năng cơ bản nhưng thiếu tính năng học hỏi (Flywheel). |
| **2. Khi AI không chắc** | Hệ thống xử lý thế nào? (Im lặng/Hỏi lại/Alternatives) | Bot NEO dường như không có trạng thái "không chắc chắn". Thay vì đặt câu hỏi làm rõ (Clarify) ý định của user, bot có xu hướng: 1) **Lạc đề (Hallucination nhẹ):** Trả lời một thông tin không liên quan. 2) **Rơi vào vòng lặp (Loop):** Lặp đi lặp lại một kịch bản cũ (VD: liên tục hỏi "Xác nhận hủy tra cứu?" dù user không yêu cầu). | **Rất yếu.** Hệ thống thiếu luồng Fallback (chuyển hướng dự phòng) để xử lý sự mập mờ trong ngôn ngữ. |
| **3. Khi AI sai** | User biết bằng cách nào? Sửa bằng cách nào? Bao nhiêu bước? | User nhận ra AI sai khi câu trả lời hoàn toàn trật lất hoặc bot bị kẹt trong vòng lặp vô nghĩa. **Điểm gãy:** Không có công cụ rõ ràng (VD: Nút "Bắt đầu lại", "Xóa ngữ cảnh") để sửa lỗi. User phải tự gõ các lệnh lách luật ("Bỏ qua", "Quay lại") nhưng bot thường không hiểu, dẫn đến bế tắc. | **Tệ nhất.** Đây là "điểm gãy" nghiêm trọng làm sụt giảm trải nghiệm người dùng. |
| **4. Khi user mất tin tưởng** | Có exit/fallback không? Dễ tìm không? | **Có fallback sang người thật (Tư vấn viên - TVV) nhưng rất vụng về.** Khi bot không xử lý được, hệ thống tự động đẩy sang TVV. Tuy nhiên, TVV lại phản hồi bằng Canned Response (câu trả lời mẫu) không sát ngữ cảnh. **Lỗi nghiêm trọng:** Khi TVV không giải quyết được, họ thường tự ý **đóng phiên chat**, cắt đứt hoàn toàn luồng giao tiếp. User không có tùy chọn (Exit path) để quay lại chat với bot NEO. | **Gãy luồng hoàn toàn.** Trải nghiệm bị đứt đoạn, user rơi vào ngõ cụt và có thể từ bỏ việc sử dụng dịch vụ. |

### Đánh giá chung:
* **Path xử lý tốt nhất:** Hầu như không có path nào thực sự nổi bật. Tạm gọi là Path 1 hoạt động ổn định nhất ở mức cơ bản.
* **Path yếu nhất:** Là sự kết hợp thảm họa giữa **Path 3 (Khi AI sai)** và **Path 4 (Khi user mất tin tưởng)**. Bot kẹt vòng lặp và tư vấn viên ngắt kết nối đột ngột là một lỗi UX rất lớn.
* **Gap giữa Marketing và Thực tế:** Khoảng cách rất lớn. Lời hứa về một "trợ lý thông minh, cá nhân hóa" không được đáp ứng. Thực tế là một hệ thống thiếu linh hoạt (Context Management kém) và xử lý ngoại lệ (Error Handling) cực kỳ yếu.

---

## Phần 3 — Sketch "Làm tốt hơn" (10 phút)

**Target Path:** Cải thiện Path 3 & Path 4 (Xử lý khi AI sai và luồng Handoff bị đứt gãy).
**Vấn đề cốt lõi:** User thiếu công cụ để tự cứu mình khi bot lỗi (reset context) và bị "bỏ rơi" khi luồng chat với người thật bị ngắt.

*(Lưu ý: Dưới đây là mô tả chi tiết để phác thảo lên giấy)*

### 1. Phác thảo (Sketch)

* **Bên trái (As-is): Trải nghiệm hiện tại - Bế tắc**
    * **Màn hình 1 (Bot kẹt):**
        * Bot: *"NEO xin quý khách xác nhận việc hủy tra cứu hoàn vé..."*
        * User: *"Không, tôi không muốn hủy"*
        * Bot: *"NEO xin quý khách xác nhận việc hủy tra cứu hoàn vé..."*
        * *Đánh dấu gãy:* Khung nhập liệu (Text input) bình thường, không có nút thoát hiểm. User bế tắc.
    * **Màn hình 2 (Handoff đứt đoạn):**
        * User (chat với Tư vấn viên): *"Nhờ bạn chuyển lại cho bot NEO"*
        * Tư vấn viên: *"Cảm ơn bạn đã liên hệ"*
        * *Đánh dấu gãy:* Khung nhập liệu bị mờ/khóa (Disabled). Mất kết nối hoàn toàn.

* **Bên phải (To-be): Trải nghiệm đề xuất - Kiểm soát & Linh hoạt**
    * **Màn hình 1 (Xử lý lỗi & Học hỏi):**
        * *Thay đổi 1 (Reset Tool):* Thêm icon 🔄 (Khởi động lại luồng) ở góc phải khung chat hoặc kế bên ô nhập text.
        * *Thay đổi 2 (Feedback Loop):* Dưới mỗi câu trả lời của bot, thêm hai nút phản hồi nhỏ: [👍 Đúng ý] | [👎 Sai ý]. Nếu user chọn 👎, hiển thị tooltip: *"NEO hiểu sai ý bạn ở đâu?"* (Dữ liệu này dùng để cải thiện model).
    * **Màn hình 2 (Handoff hai chiều - Human-in-the-loop):**
        * *Thay đổi 3 (Exit Path):* Khi đang trong luồng chat với Tư vấn viên, hiển thị một nút (Sticky Banner) nổi bật ở trên cùng: *"🔙 Kết thúc tư vấn & Quay lại chat tự động"*. Nút này cho phép user chủ động kiểm soát phiên làm việc.

### 2. Ghi chú Thay đổi (What changed?)
* **Thêm:**
    * Nút Feedback (👍/👎) để xây dựng Data Flywheel, giúp bot tự học.
    * Nút Reset (🔄) để user chủ động xóa memory bị lỗi của bot.
    * Nút "Quay lại chat tự động" khi đang nói chuyện với người thật.
* **Bớt:** Lược bỏ các Canned Responses không liên quan của Tư vấn viên; thay đổi quy trình để TVV không tự ý khóa khung chat.
* **Đổi:** Giao diện khi Handoff phải hiển thị rõ ràng trạng thái (Ai đang chat: Bot hay Người) và luôn giữ cho user quyền quyết định luồng đi tiếp theo.

---

## Phần 4 — Chuẩn bị Share + Vote (5 phút)

*(Kịch bản trình bày 30s)*:
"Sản phẩm mình phân tích là chatbot NEO của Vietnam Airlines. Lỗ hổng lớn nhất của NEO nằm ở Path 3 và 4: Khi bot hiểu sai, nó bị kẹt trong một vòng lặp vô nghĩa và user không có cách nào thoát ra (không có nút reset). Tệ hơn, khi chuyển sang người thật và người thật không giải quyết được, họ đóng luôn khung chat, đẩy user ra ngoài.

Giải pháp (To-be) của mình tập trung vào 3 điểm nhỏ nhưng thay đổi hoàn toàn cục diện: Thêm nút 👍/👎 để thu thập data sửa lỗi bot; thêm nút 🔄 (Reset) để người dùng tự gỡ rối; và quan trọng nhất, thêm nút 'Quay lại chat tự động' để user luôn nắm quyền chủ động, không bao giờ bị 'kẹt' hay bị 'khóa' khỏi hệ thống."

![1](./1.jpg)
![2](./2.jpg)
![3](./3.jpg)