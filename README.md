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

> Các hướng này chỉ được ghi nhận để tránh đóng khung vấn đề theo directive ban đầu, chưa phải quyết định triển khai và không được pitch trong buổi phỏng vấn.

---

## 3. Conversation Guide (Phiên bản cuối sau khi sửa)

> **Trạng thái:** Bản nháp chuẩn bị cho Chặng 2, dựa trên Problem Hypothesis. Chưa có dữ liệu Chặng 3 để xác nhận đây là phiên bản cuối sau phỏng vấn.

### 3.1. Big 3 — Ba điều quan trọng nhất cần học

| STT | Điều cần học (Gắn với Evidence Map) | Evidence cần tìm | Điều gì khiến nhóm xem lại giả thuyết? |
| :--- | :--- | :--- | :--- |
| 1 | Bối cảnh, job và quy trình chuyển tiền thực tế (Situation có thật) | Một giao dịch trong 7 ngày gần đây; lý do chuyển, thời điểm, hoạt động đang làm, thông tin đã có, các bước thực hiện từ khi phát sinh nhu cầu đến khi hoàn thành | Các tình huống được kể không có áp lực thời gian hoặc công sức; quy trình thực tế khác đáng kể so với giả định |
| 2 | Mức độ ma sát, workaround, hậu quả và sự lặp lại (Pain, Workaround, Consequence, Pattern) | Bước cụ thể phát sinh công sức nếu có; việc người dùng đã làm để xử lý; thời gian hoặc công sức phát sinh; hậu quả đã xảy ra; các giao dịch tương tự trước đó | Quy trình hiện tại dễ dàng, cách xử lý sẵn có đã đủ tốt, không có hậu quả đáng kể hoặc sự bất tiện chỉ xuất hiện trong trường hợp cá biệt |
| 3 *(Câu hỏi “đáng sợ”)* | Ma sát thao tác có thực sự là rào cản chính hay người dùng đang gặp vấn đề khác (Phân biệt A và B) | Câu chuyện về một giao dịch diễn ra thuận lợi để đối chiếu; việc tìm kiếm, nhập liệu so với xác minh thông tin; các nguyên nhân khác khiến giao dịch mất công hoặc chưa hoàn thành | Người dùng chuyển tiền dễ dàng dù thực hiện thủ công; công sức chủ yếu do thiếu thông tin, lo chuyển nhầm hoặc nguyên nhân khác; không có pain đủ quan trọng để thay đổi quy trình |

### 3.2. Kịch bản phỏng vấn

* **Tiêu chí tuyển người:** Người đã chuyển tiền cho bạn bè hoặc người thân bằng ví điện tử hoặc app ngân hàng trong vòng **7 ngày** gần đây.
* **Recruitment check:**
  > Trong 7 ngày vừa qua, bạn có lần nào chuyển tiền cho bạn bè hoặc người thân bằng ví điện tử hay app ngân hàng không? Lần gần nhất là khi nào?
* **Lời mở đầu (Không nhắc solution/feature + Xin phép ghi âm):**
  > Chào bạn, cảm ơn bạn đã dành thời gian. Nhóm mình đang tìm hiểu cách mọi người chuyển tiền cho bạn bè và người thân trong cuộc sống hằng ngày. Mình muốn nghe về những lần bạn thực sự đã chuyển tiền, dù trải nghiệm đó thuận lợi hay bất tiện. Không có câu trả lời đúng hay sai. Bạn có đồng ý để mình ghi âm cuộc trò chuyện nhằm ghi chép chính xác và phục vụ bài tập học tập của nhóm không? Bản ghi sẽ chỉ được chia sẻ trong phạm vi học tập đã thống nhất với bạn. Bạn có thể bỏ qua bất kỳ câu hỏi nào hoặc yêu cầu dừng ghi âm bất cứ lúc nào. Bạn không cần cung cấp số tài khoản, mã PIN, OTP hay thông tin tài chính riêng tư.
  * Chỉ ghi âm khi người tham gia đồng ý. Thống nhất phạm vi chia sẻ và lưu giữ bản ghi với họ trước khi phỏng vấn.
* **Story opener:**
  > Kể mình nghe về lần gần nhất bạn chuyển tiền cho bạn bè hoặc người thân qua ví điện tử/app ngân hàng?
* **3 Câu hỏi chính (Nối với Big 3):**
  1. **[Điều cần học 1 — Bối cảnh, job và quy trình]** Bạn có thể kể lại lần đó từ lúc phát sinh nhu cầu chuyển tiền cho đến khi giao dịch hoàn tất không?
  2. **[Điều cần học 2 — Ma sát, workaround và hậu quả]** Trong quá trình đó, có bước nào diễn ra khác với những gì bạn dự tính không? Nếu có, chuyện gì đã xảy ra và bạn đã xử lý thế nào?
  3. **[Điều cần học 3 — Câu hỏi “đáng sợ”]** Bạn hãy kể thêm một lần chuyển tiền gần đây khác. So với lần vừa kể, lần đó diễn ra như thế nào?
     * Probe trung tính để đối chiếu: Lúc bắt đầu, bạn đã có những thông tin gì? Bạn đã làm gì với những thông tin đó? Bạn có cần tìm thêm hoặc kiểm tra lại gì không? Điều gì khác nhau giữa hai lần? Nếu cả hai lần đều thuận lợi, ghi nhận thay vì cố tìm pain.
* **Probe bank (Dùng để đào sâu câu chuyện):**
  * “Lúc đó bạn đang ở đâu hoặc đang làm gì?”
  * “Lúc đó chuyện gì xảy ra tiếp theo?”
  * “Bạn đã làm gì?”
  * “Vì sao bạn chọn cách đó?”
  * “Có bước nào bạn phải dành nhiều thời gian hoặc công sức hơn không?”
  * “Bạn có nhớ bước đó mất khoảng bao lâu không?”
  * “Bạn đã thử cách nào khác chưa? Nếu có, kể mình nghe về lần đó.”
  * “Sau đó giao dịch kết thúc như thế nào?”
  * “Việc đó có ảnh hưởng gì đến bạn hoặc người nhận không?”
  * “Lần gần nhất trước đó xảy ra chuyện tương tự là khi nào?”
  * “Có lần nào bạn làm việc đó mà không gặp vấn đề gì không? Bạn kể lại lần đó được không?”
  * Chỉ sử dụng probe phù hợp với chi tiết người tham gia vừa kể, không đọc toàn bộ như bảng khảo sát. Không gợi ý sẵn các nguyên nhân hay workaround trước khi họ tự mô tả.
* **Ba phản xạ điều hướng:**
  * **Lời khen → Deflect:** Cảm ơn ngắn gọn, không đào sâu lời khen, quay lại hỏi việc họ đang làm thực tế. Ví dụ: “Cảm ơn bạn. Quay lại lần chuyển tiền vừa rồi, bạn đã làm những gì?”
  * **Câu chung chung / lời hứa tương lai → Anchor:** *“Lần gần nhất chuyện đó xảy ra là khi nào?”*
  * **Ý tưởng / Feature request → Dig:** *“Điều đó giúp bạn làm được gì? Hiện tại bạn đang xử lý việc đó ra sao?”*
* **Lời kết:**
  > Có điều gì khác về trải nghiệm chuyển tiền gần đây mà mình chưa hỏi tới nhưng bạn muốn chia sẻ không? Cảm ơn bạn đã kể lại trải nghiệm của mình.

### 3.3. Lịch sử chỉnh sửa Guide sau Chặng 3 (Phỏng vấn)

> **Chưa thực hiện / chưa có bản ghi phỏng vấn được cung cấp.** Chỉ điền sau khi đối chiếu với ghi chép hoặc bản ghi thực tế. Việc rà soát câu hỏi bằng AI trước phỏng vấn không được tính là chỉnh sửa dựa trên trải nghiệm Chặng 3.

* **Điểm đã sửa 1:** [TODO: Ghi câu hỏi cũ → câu hỏi mới dựa trên tình huống đã xảy ra trong phỏng vấn.]
  * **Lý do sửa (từ trải nghiệm phỏng vấn):** [TODO: Nêu phản ứng/câu trả lời thực tế hoặc mốc thời gian trong bản ghi khiến nhóm sửa.]
* **Điểm đã sửa 2:** [TODO: Ghi phần đã sửa sau khi phỏng vấn.]
  * **Lý do sửa:** [TODO: Nêu bằng chứng thực tế và mục đích của thay đổi.]

---

## 4. Practice Reflection (Chặng 4)

> **Chờ dữ liệu thực tế:** Chưa có danh sách thành viên, mã học viên, ghi chép hoặc bản ghi âm được cung cấp. Mỗi thành viên cần tự phản ánh dựa trên buổi phỏng vấn của mình; không dùng AI để tạo câu chuyện, trích dẫn hay evidence giả.

### Thành viên 1: [Họ và Tên] — Mã HV: [Mã học viên]

* **File ghi chép & bản ghi:** [`interview/[MãHV1]-notes.md`](./interview/[MãHV1]-notes.md) | [TODO: Link/File ghi âm thực tế]

1. **Câu hỏi nào đã giúp user kể một tình huống cụ thể?**
   * [TODO: Ghi nguyên câu hỏi đã sử dụng và tình huống thực tế người tham gia kể được.]
2. **Chỗ nào mình cần làm tốt hơn ở lần phỏng vấn thật?**
   * [TODO: Nêu một điểm cụ thể trong cách hỏi, lắng nghe, probe hoặc điều hướng; dẫn ví dụ từ buổi phỏng vấn.]
3. **Sau khi phỏng vấn, nhóm đã sửa Conversation Guide ở đâu và vì sao?**
   * [TODO: Ghi câu hỏi trước/sau khi sửa và lý do dựa trên trải nghiệm phỏng vấn.]

### Thành viên 2: [Họ và Tên] — Mã HV: [Mã học viên]

* **File ghi chép & bản ghi:** [`interview/[MãHV2]-notes.md`](./interview/[MãHV2]-notes.md) | [TODO: Link/File ghi âm thực tế]

1. **Câu hỏi nào đã giúp user kể một tình huống cụ thể?**
   * [TODO: Ghi nguyên câu hỏi đã sử dụng và tình huống thực tế người tham gia kể được.]
2. **Chỗ nào mình cần làm tốt hơn ở lần phỏng vấn thật?**
   * [TODO: Nêu một điểm cụ thể trong cách hỏi, lắng nghe, probe hoặc điều hướng; dẫn ví dụ từ buổi phỏng vấn.]
3. **Sau khi phỏng vấn, nhóm đã sửa Conversation Guide ở đâu và vì sao?**
   * [TODO: Ghi câu hỏi trước/sau khi sửa và lý do dựa trên trải nghiệm phỏng vấn.]

---

## 5. AI Support Log
