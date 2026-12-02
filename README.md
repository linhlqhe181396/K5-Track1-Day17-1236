# K5-Track1-Day17-1236

> **Danh sách thành viên:** Xem chi tiết tại file [`TEAM.md`](./TEAM.md)

---

## 1. Case đã chọn

* **Tên case:** Ví điện tử: Chuyển tiền bằng một câu
* **Mô tả nguyên văn (Solution Directive):** Trên ví điện tử có ô **“Nói hoặc gõ”**. Người dùng gõ hoặc nói một câu, ví dụ “chuyển 200 nghìn cho Lan tiền cơm hôm qua”. AI dùng câu đó, danh bạ và lịch sử chuyển tiền để: (1) Nhận ra người nhận, (2) Điền số tiền và lời nhắn, (3) Hiện màn xác nhận đã điền sẵn, (4) Chuyển tiền khi người dùng xác nhận bằng mã PIN hoặc vân tay.
* **Tiêu chí người tham gia phỏng vấn:** Người đã chuyển tiền cho bạn bè hoặc người thân bằng ví điện tử hoặc app ngân hàng trong **7 ngày gần đây**.

---

## 2. Problem Hypothesis Brief (Kết quả Chặng 1)

> Tất cả nhận định về người dùng trong phần này là giả thuyết trước phỏng vấn, chưa phải evidence thực tế.

### 2.1. Chuỗi phân tích Solution → Change → Actor

* **Capability trung tính (đã gỡ hình thức/tên feature):**
  Giúp người dùng chuyển ý định thanh toán thành một giao dịch có đầy đủ thông tin với ít công sức chuẩn bị hơn, đồng thời đảm bảo khả năng kiểm tra và kiểm soát giao dịch trước khi thực hiện.
* **Chuỗi thay đổi kỳ vọng (Change):**
  * Chuyển tiền bằng một câu → Giao dịch được điền sẵn thông tin (output) → Người dùng giảm thao tác tìm kiếm và nhập liệu, chuyển sang kiểm tra thông tin giao dịch (behavior change) → Giảm thời gian và công sức chuẩn bị mà không làm giảm độ chính xác (intermediate outcome) → Người dùng hoàn thành việc chuyển tiền thuận tiện, đúng người, đúng số tiền và đúng thời điểm (desired outcome).
  * **Các thay đổi hành vi/trạng thái kỳ vọng:**
    1. Người dùng giảm việc tìm kiếm và nhập thủ công từng thông tin giao dịch.
    2. Người dùng có thể dành ít thời gian và công sức hơn để hoàn thành giao dịch.
    3. Người dùng có thể thanh toán các khoản tiền cá nhân kịp thời mà vẫn cảm thấy an tâm.
  * **Giả định ngầm:** Việc tìm kiếm và nhập liệu hiện tại tạo ra ma sát đáng kể; người dùng sẵn sàng thay đổi cách thao tác; công sức kiểm tra và sửa thông tin được điền sẵn thấp hơn công sức thực hiện giao dịch theo cách hiện tại. Nếu những giả định này không đúng, output chưa chắc tạo ra outcome kỳ vọng.
* **Bảng phân tích Actor:**

| Actor | Họ đang làm gì? | Pain hoặc hậu quả có thể có | Họ hưởng lợi thế nào? |
| :--- | :--- | :--- | :--- |
| Người chuyển tiền | Thực hiện thanh toán cho bạn bè, người thân | Mất thời gian, gián đoạn công việc, lo chuyển nhầm | Chuyển tiền thuận tiện và chính xác hơn |
| Người nhận tiền | Chờ và kiểm tra khoản tiền được chuyển | Nhận tiền chậm, phải nhắc lại hoặc đối soát | Nhận đúng tiền, đúng thời điểm |
| Đơn vị cung cấp ví điện tử | Cung cấp và xử lý giao dịch | Giao dịch bị bỏ dở, khiếu nại, trải nghiệm không tốt | Tăng tỷ lệ hoàn thành giao dịch và sự hài lòng |
| Bộ phận hỗ trợ khách hàng | Xử lý các sự cố giao dịch | Tốn công xử lý trường hợp chuyển nhầm | Giảm sự cố và khiếu nại nếu độ chính xác được cải thiện |

* **Actor nhóm chọn điều tra trước:** Người chuyển tiền.
* **Lý do chọn:** Đây là actor trực tiếp thực hiện job, trực tiếp trải nghiệm quy trình chuyển tiền, có khả năng gặp pain và là người cần thay đổi hành vi để solution tạo ra giá trị. Họ cũng có thể cung cấp những câu chuyện thực tế gần đây để nhóm kiểm chứng giả thuyết.

### 2.2. Situation, Job & Pain Hypothesis

* **Mô tả Situation & Job:**
  Khi phát sinh khoản tiền cần hoàn trả cho bạn bè hoặc người thân, người chuyển tiền đang cố hoàn thành nghĩa vụ thanh toán bằng cách sử dụng ví điện tử hoặc ứng dụng ngân hàng để tìm người nhận, nhập thông tin và xác nhận giao dịch.
* **JTBD Hypothesis:**
  Khi cần hoàn trả một khoản tiền cho bạn bè hoặc người thân, tôi muốn thanh toán đúng người, đúng số tiền và đúng thời điểm, để có thể hoàn thành nghĩa vụ tài chính cá nhân mà không làm gián đoạn những việc khác đang thực hiện hoặc ảnh hưởng đến mối quan hệ.
* **Hai cách giải thích cạnh tranh cho Pain:**
  * **Pain Hypothesis A:** Khi cần chuyển tiền cho bạn bè hoặc người thân, đặc biệt trong lúc đang bận hoặc di chuyển, người dùng gặp khó khăn trong việc hoàn thành giao dịch vì phải tìm kiếm và nhập thông tin qua nhiều thao tác thủ công, dẫn đến mất thời gian, gián đoạn hoạt động đang thực hiện hoặc trì hoãn việc thanh toán.
  * **Pain Hypothesis B (cạnh tranh):** Khi cần chuyển tiền cho bạn bè hoặc người thân, người dùng gặp khó khăn trong việc hoàn thành giao dịch một cách an tâm vì không chắc chắn về danh tính người nhận, thông tin tài khoản hoặc số tiền cần chuyển, dẫn đến phải kiểm tra nhiều lần, hỏi lại người nhận hoặc trì hoãn giao dịch.
* **Giả thuyết chọn điều tra trước:** A — **Lý do:** Solution directive đang ngầm giả định rằng việc tìm kiếm và nhập thông tin thủ công là rào cản đáng kể của người dùng. Nhóm cần kiểm chứng giả định này trước khi đánh giá bất kỳ hướng giải quyết nào.
* **Điểm phân biệt A và B:** A tập trung vào công sức thao tác khi người dùng đã biết thông tin cần thiết; B tập trung vào sự thiếu chắc chắn về thông tin giao dịch. Cùng một hành vi trì hoãn có thể xuất phát từ hai nguyên nhân này hoặc nguyên nhân khác. Nhóm không mặc định A đúng và chấp nhận khả năng cả A và B đều không phải pain đáng kể.

### 2.3. Evidence Map & Chốt giả thuyết

| Cần kiểm tra | Evidence làm nhóm tin hơn | Evidence làm nhóm nghi ngờ hoặc bác bỏ |
| :--- | :--- | :--- |
| **Situation có thật** | Người dùng kể được một giao dịch gần đây, có bối cảnh và trình tự cụ thể, trong lúc đang bận hoặc cần thanh toán kịp thời | Tình huống bận rộn hoặc cần thanh toán ngay không xuất hiện trong các giao dịch được kể |
| **Pain có ý nghĩa** | Người dùng mô tả thao tác cụ thể gây mất công, gián đoạn hoặc khiến họ trì hoãn | Người dùng thực hiện các thao tác dễ dàng, không gặp bất tiện đáng kể |
| **Workaround tồn tại** | Đã chủ động lưu tài khoản, sao chép thông tin hoặc tìm cách giảm thao tác vì gặp bất tiện | Không cần tìm cách khác vì quy trình hiện tại đã đủ thuận tiện; dùng lối tắt nhưng không xuất phát từ pain đáng kể |
| **Consequence tồn tại** | Đã từng trì hoãn, bỏ dở giao dịch hoặc bị người nhận nhắc lại do bất tiện thao tác | Giao dịch vẫn hoàn thành thuận lợi, không có hậu quả đáng kể |
| **Pattern có lặp** | Ma sát tương tự xuất hiện trong nhiều giao dịch cụ thể | Chỉ xảy ra một lần do sự cố đặc biệt hoặc không lặp lại trong các tình huống được kể |
| **Phân biệt A và B** | Người dùng đã biết rõ người nhận và số tiền nhưng vẫn mất công tìm kiếm, nhập liệu | Phần lớn công sức nằm ở việc xác minh người nhận, hỏi lại số tiền hoặc nguyên nhân khác như thiếu tiền, quên thanh toán, lỗi kết nối |

* **Problem Hypothesis chốt mang sang Chặng 2:**
  > Khi phát sinh nhu cầu hoàn trả các khoản tiền cá nhân cho bạn bè hoặc người thân, đặc biệt trong những thời điểm đang bận hoặc cần thanh toán ngay, người dùng ví điện tử và ứng dụng ngân hàng có thể gặp khó khăn trong việc hoàn thành giao dịch do phải tìm kiếm và nhập nhiều thông tin thủ công, ngay cả khi đã biết rõ người nhận và số tiền. Điều này có thể làm gián đoạn hoạt động hiện tại, tiêu tốn công sức không cần thiết hoặc khiến người dùng trì hoãn việc thanh toán.
* **Điều gì phải đúng để giả thuyết đứng vững:**
  * Tình huống cần chuyển tiền trong lúc đang bận hoặc cần thanh toán kịp thời thực sự tồn tại.
  * Người dùng đã có đủ thông tin cần thiết để chuyển tiền; rào cản chính nằm ở việc tìm kiếm và nhập liệu chứ không phải xác minh thông tin.
  * Ma sát thao tác đủ đáng kể để gây mất công sức, gián đoạn hoặc trì hoãn giao dịch.
  * Vấn đề có tính lặp lại và đủ quan trọng đối với người dùng; hành vi tìm cách giảm thao tác, nếu có, là bằng chứng bổ sung.
* **Điều gì có thể khiến nhóm sửa hoặc bác bỏ giả thuyết:**
  * Người dùng đã quen với quy trình hiện tại và thực hiện giao dịch dễ dàng, không gặp bất tiện đáng kể.
  * Các cách hiện tại như quét QR, dùng danh sách người nhận gần đây hoặc mẫu giao dịch đã giải quyết tốt nhu cầu.
  * Nguyên nhân chính của việc mất thời gian hoặc trì hoãn là sự thiếu chắc chắn về thông tin, lo chuyển nhầm (ủng hộ B), hoặc nguyên nhân khác như thiếu tiền, quên thanh toán, lỗi kết nối.
  * Pain chỉ xảy ra trong tình huống hiếm gặp, mức độ nhỏ hoặc không gây hậu quả đáng kể.
  * Người dùng cần nhiều thời gian để kiểm tra vì ưu tiên độ chính xác; giảm thao tác nhập liệu không giải quyết được rào cản chính.

> Nhóm ưu tiên sự kiện, hành vi, workaround và hậu quả đã xảy ra. Ý kiến thích một tính năng hoặc lời hứa sẽ dùng tính năng không phải evidence xác nhận pain. Một cuộc phỏng vấn có thể giúp sửa hoặc thu hẹp giả thuyết, nhưng chưa đủ để kết luận cho toàn bộ nhóm người dùng.

### 2.4. Solution Parking Lot (Tối thiểu 5 hướng, ít nhất 1 hướng không dùng AI)

| STT | Hướng giải quyết có thể có | AI / Không sử dụng AI |
| :--- | :--- | :--- |
| 1 | Tạo lối tắt chuyển tiền cho những người nhận thường xuyên | Không sử dụng AI |
| 2 | Sử dụng mã QR chứa sẵn thông tin người nhận và số tiền | Không sử dụng AI |
| 3 | Cho phép lưu mẫu giao dịch và sử dụng lại | Không sử dụng AI |
| 4 | Rút gọn quy trình nhập thông tin trên cùng một màn hình | Không sử dụng AI |
| 5 | Chuyển tiền bằng câu lệnh văn bản hoặc giọng nói | AI |
| 6 | Gợi ý người nhận và số tiền dựa trên lịch sử giao dịch | AI |
| 7 | Trích xuất thông tin thanh toán từ tin nhắn hoặc hình ảnh do người dùng cung cấp | AI |

## 3. Conversation Guide (Phiên bản chuẩn bị cho Chặng 3)

> *Lưu ý: Đây là bản nháp chuẩn bị trước phỏng vấn (kết quả Chặng 2). Sau khi hoàn thành Chặng 3, nhóm sẽ cập nhật các chỉnh sửa thực tế vào mục 3.3.*

### 3.1. Big 3 — Ba điều quan trọng nhất cần học

| STT | Điều cần học (Gắn với Evidence Map & Giả thuyết A/B) | Evidence cần tìm | Điều gì khiến nhóm xem lại giả thuyết? |
| :--- | :--- | :--- | :--- |
| 1 | **Bối cảnh thực tế & Ma sát thao tác (Situation & Pain A):** Khi chuyển tiền cho bạn bè/người thân (đặc biệt lúc đang bận hoặc cần trả ngay), việc tìm người nhận và nhập thông tin thủ công có thực sự gây mất công sức hay gián đoạn không? | Người dùng kể được một giao dịch gần đây có trình tự thao tác cụ thể, chỉ ra được bước tốn thời gian/khó chịu khi đã biết rõ người nhận và số tiền. | Bối cảnh bận rộn hiếm khi xảy ra; hoặc người dùng thao tác rất nhanh gọn (nhờ danh sách gần đây, quét QR, lưu mẫu) và không thấy bất tiện đáng kể. |
| 2 | **Workaround & Hậu quả thực tế (Workaround & Consequence):** Người dùng đã phải dùng cách lách nào để giảm thao tác, và việc vướng mắc này đã từng dẫn đến hậu quả gì (trì hoãn, bỏ dở, bị nhắc nợ)? | Hành vi chủ động tối ưu có sẵn (ghim danh bạ, copy sẵn STK, lưu mẫu chuyển tiền) hoặc từng quên/trì hoãn thanh toán vì ngại thao tác lúc bận. | Người dùng không dùng bất kỳ workaround nào vì quy trình hiện tại đã đủ mượt; việc trì hoãn (nếu có) đến từ lý do khác như quên, chưa có tiền hoặc lỗi mạng. |
| 3 *(Câu hỏi "đáng sợ")* | **Phân biệt Pain A vs. Pain B (Thao tác vs. Độ an tâm):** Trong một giao dịch thực tế, đâu mới là phần khiến người dùng tốn công nhất — việc **nhập liệu thủ công (A)** hay việc **xác minh đúng người/số tiền để tránh chuyển nhầm (B)**? | Phần lớn thời gian và sự chú ý dồn vào việc tìm tên/STK, gõ số tiền và lời nhắn lặp đi lặp lại dù đã nắm chắc thông tin. | Phần lớn thời gian nằm ở việc nhắn tin hỏi lại số tiền/STK, dò từng chữ số để tránh chuyển nhầm, và họ cố tình làm chậm để kiểm tra kỹ (bác bỏ Pain A, nghiêng về Pain B). |

---

### 3.2. Kịch bản phỏng vấn

* **Tiêu chí tuyển người:** Người đã chuyển tiền cho bạn bè hoặc người thân bằng ví điện tử hoặc app ngân hàng trong vòng **7 ngày** gần đây.
* **Recruitment check:**
  > "Trong vòng 7 ngày qua, bạn có thực hiện giao dịch chuyển tiền nào cho bạn bè hoặc người thân qua ví điện tử hay app ngân hàng không? Lần gần nhất là vào hôm nào vậy?"
* **Lời mở đầu (Không nhắc solution/feature + Xin phép ghi âm):**
  > "Chào bạn, tụi mình đang làm một bài nghiên cứu nhỏ để tìm hiểu về thói quen và trải nghiệm thực tế khi mọi người chuyển tiền cho bạn bè, người thân qua điện thoại. Buổi trò chuyện này không có câu trả lời đúng hay sai, tụi mình chỉ muốn nghe lại câu chuyện thực tế bạn đã trải qua thôi. Để tiện ghi chép lại chính xác và không bỏ sót ý, mình xin phép ghi âm lại cuộc trao đổi này nhé? Bản ghi chỉ dùng nội bộ cho việc học tập của nhóm và hoàn toàn không chia sẻ công khai."
* **Story opener:**
  > "Bạn kể cho mình nghe chi tiết về **lần gần nhất** bạn chuyển tiền cho bạn bè hoặc người thân qua ví điện tử hoặc app ngân hàng nhé — lúc đó bạn đang ở đâu, đang làm gì và vì sao cần chuyển khoản tiền đó?"

* **3 Câu hỏi chính (Nối với Big 3):**
  1. **[Nối với Điều cần học 1 — Bối cảnh & Trình tự thao tác]:**
     > "Từ lúc mở điện thoại lên đến khi bấm xác nhận chuyển tiền thành công ở lần đó, bạn đã thao tác qua những bước nào? Có bước nào khiến bạn thấy vướng hoặc làm gián đoạn việc bạn đang làm lúc đó không?"
  2. **[Nối với Điều cần học 2 — Workaround & Hậu quả]:**
     > "Trước đây đã có lần nào bạn định chuyển tiền cho người quen mà phải tạm dừng lại, để sau mới chuyển, hoặc phải dùng mẹo gì đó để đỡ mất công thao tác chưa? Kể mình nghe một lần cụ thể gần đây nhất nhé."
  3. **[Nối với Điều cần học 3 ("Đáng sợ") — Phân biệt Thao tác (A) vs. Xác minh/An tâm (B)]:**
     > "Trong lần giao dịch vừa kể, phần nào khiến bạn tốn nhiều thời gian hoặc phải để tâm nhất: việc tìm người nhận và nhập thông tin, hay việc kiểm tra lại xem đã đúng người, đúng số tiền chưa?"

* **Probe bank (Dùng để đào sâu câu chuyện):**
  * "Lúc đó chuyện gì xảy ra tiếp theo?"
  * "Bạn đã làm gì ngay lúc đó?"
  * "Vì sao bạn lại chọn cách làm đó?"
  * "Phần nào khiến bạn thấy mất thời gian hoặc khó chịu nhất?"
  * "Bạn đã thử cách nào khác cho những lần chuyển tương tự chưa?"
  * "Việc chậm lại / để sau đó có kéo theo hậu quả gì không (ví dụ quên luôn hay bạn bè phải nhắc)?"
  * "Lần gần nhất trước đó bạn gặp tình huống tương tự là khi nào?"

* **Ba phản xạ điều hướng:**
  * **Lời khen → Deflect:** Cảm ơn ngắn gọn, không đào sâu, quay lại hỏi việc họ đang làm thực tế (*"Cảm ơn bạn, vậy quay lại giao dịch hôm trước thì lúc đó bạn đã xử lý bước đó như thế nào?"*).
  * **Câu chung chung / lời hứa tương lai → Anchor:** *"Lần gần nhất chuyện đó xảy ra với bạn là khi nào? Lúc đó cụ thể ra sao?"*
  * **Ý tưởng / Feature request → Dig:** *"Điều đó sẽ giúp bạn giải quyết được vướng mắc gì? Hiện tại khi chưa có cách đó thì bạn đang xoay xở ra sao?"*

---

> Các hướng này chỉ được ghi nhận để tránh đóng khung vấn đề theo directive ban đầu, chưa phải quyết định triển khai và không được pitch trong buổi phỏng vấn.

---
## AI Support log
## 5. AI Support Log

> *Nhóm tuân thủ quy định không sử dụng AI trong 15 phút đầu Chặng 1 và không dùng AI để tạo hay chỉnh sửa evidence phỏng vấn.*

| Thành viên | Chặng / Công việc | Cách đã dùng AI | Điểm AI làm sai / hời hợt | Cách nhóm tự kiểm tra & sửa lại |
| :--- | :--- | :--- | :--- | :--- |
| Hà Phan Đại Dương | Chặng 1 — Phân tích Solution → Evidence & Solution Parking Lot | Dùng AI gợi ý cách tách capability trung tính, viết 2 giả thuyết cạnh tranh (A & B) và brainstorm các hướng trong Parking Lot. | Ban đầu AI viết mô tả pain hơi dính dáng tới tính năng nhập liệu thông minh và gợi ý phần lớn giải pháp dùng AI. | Nhóm tự viết lại Pain A và Pain B theo hành vi thực tế của người dùng, đồng thời tự bổ sung 4 hướng giải quyết không dùng AI (QR, lối tắt, mẫu giao dịch, rút gọn màn hình). |
| Lê Quang Linh | Chặng 2 — Xây dựng Conversation Guide | Dùng AI soạn khung câu hỏi phỏng vấn theo Big 3 và kịch bản luyện tập đóng vai Interviewee. | Một số câu hỏi nháp của AI hơi dài, dễ khiến người được phỏng vấn trả lời chung chung ("thường thì...") thay vì kể sự kiện cụ thể. | Nhóm rút gọn câu hỏi, neo chặt vào *"lần gần nhất"* và bổ sung cụm phản xạ *Deflect / Anchor / Dig* để giữ đúng trọng tâm The Mom Test. |
| Lê Quang Linh | Chặng 3 & 4 — Bóc tách Interview Record & rà soát báo cáo | Dùng AI hỗ trợ tổng hợp bản ghi âm phỏng vấn thành bảng Interview Record và rà soát cấu trúc README.md. | AI có xu hướng diễn giải cảm xúc/suy nghĩ của người dùng gộp chung vào phần ghi chép hành vi. | Nhóm tự đối chiếu lại với băng ghi âm gốc, tách bạch rõ cột **Facts** (kèm exact quotes) khỏi phần **Diễn giải** của người phỏng vấn. |

# K5-Track1-Day19-1236
## 1. Khoá Hypothesis Problem
**Hypothesis Problem nhóm làm tiếp**: Khi cần chuyển tiền cho bạn bè hoặc người thân bằng cách nhập thông tin giao dịch thủ công trên ví điện tử hoặc ứng dụng ngân hàng, người dùng gặp khó khăn trong việc đảm bảo chuyển đúng người và đúng số tiền bởi vì thông tin người nhận có thể trùng tên và số tiền dễ bị nhập nhầm chữ số, dẫn đến mất thêm thời gian kiểm tra, phải thực hiện lại thao tác hoặc phát sinh giao dịch sai.

**Bằng chứng:**
- Đã xảy ra tình trạng chuyển nhầm người: “Rồi nhiều khi mà có những người bạn mà tên giống nhau ấy thì mình còn bị chuyển nhầm nữa.”
- Đã xảy ra tình trạng chuyển sai số tiền: “Có khi là chuyển thì bị chuyển thiếu, chuyển thừa. Ví dụ phải đếm lại số 0 nhưng mà chuyển đúng 500 như thế hay chuyển 5 triệu.”
- Cả hai người tham gia đều có hành vi kiểm tra lại số tiền trước khi xác nhận giao dịch. Trong đó, một người phải đếm lại các chữ số 0 và dò tên người nhận để tránh sai sót.

**Ẩn số then chốt chưa được chứng minh**
- Khó khăn trong việc xác định người nhận và số tiền có xảy ra thường xuyên và đủ nghiêm trọng đối với nhóm người dùng mục tiêu hay không?
- Các phương thức hiện tại như quét QR và danh sách người nhận gần đây đã giải quyết vấn đề ở mức nào?
- Người dùng có thể phát hiện và sửa thông tin sai trên giao dịch được chuẩn bị sẵn mà không phải bỏ ra nhiều công sức kiểm tra hơn cách hiện tại hay không?