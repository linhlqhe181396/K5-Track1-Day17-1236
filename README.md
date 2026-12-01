# K5-Track1-Day17-[TênNhóm]

> **Danh sách thành viên:** Xem chi tiết tại file [`TEAM.md`](./TEAM.md)

---

## 1. Case đã chọn
* **Tên case:** Ví điện tử: Chuyển tiền bằng một câu
* **Mô tả nguyên văn (Solution Directive):** Trên ví điện tử có ô **“Nói hoặc gõ”**. Người dùng gõ hoặc nói một câu, ví dụ “chuyển 200 nghìn cho Lan tiền cơm hôm qua”. AI dùng câu đó, danh bạ và lịch sử chuyển tiền để: (1) Nhận ra người nhận, (2) Điền số tiền và lời nhắn, (3) Hiện màn xác nhận đã điền sẵn, (4) Chuyển tiền khi người dùng xác nhận bằng mã PIN hoặc vân tay.
* **Tiêu chí người tham gia phỏng vấn:** Người đã chuyển tiền cho bạn bè hoặc người thân bằng ví điện tử hoặc app ngân hàng trong **7 ngày gần đây**.

---

## 2. Problem Hypothesis Brief (Kết quả Chặng 1)

### 2.1. Chuỗi phân tích Solution → Change → Actor
* **Capability trung tính (đã gỡ hình thức/tên feature):**
  * [Điền khả năng cốt lõi mà không dùng tên nút, màn hình hay AI action]
* **Chuỗi thay đổi kỳ vọng (Change):**
  * `Solution` → [Mắt xích 1] → [Mắt xích 2] → `Outcome`
  * **Các thay đổi hành vi/trạng thái kỳ vọng:**
    1. [Thay đổi 1]
    2. [Thay đổi 2]
    3. [Thay đổi 3]
* **Bảng phân tích Actor:**

| Actor | Họ đang làm gì? | Pain hoặc hậu quả có thể có | Họ hưởng lợi thế nào? |
| :--- | :--- | :--- | :--- |
| [Actor 1 - VD: Người chuyển tiền] | | | |
| [Actor 2 - VD: Người nhận tiền] | | | |
| [Actor 3 - VD: Ví điện tử / App] | | | |

* **Actor nhóm chọn điều tra trước:** [Tên Actor]
* **Lý do chọn:** [Giải thích ngắn gọn]

### 2.2. Situation, Job & Pain Hypothesis
* **Mô tả Situation & Job:**
  > Khi **[tình huống/trigger]**, **[actor]** đang cố **[việc cần hoàn thành]** bằng cách **[cách họ đang làm hiện tại]**.
* **JTBD Hypothesis:**
  > Khi **[situation]**, tôi muốn **[progress]**, để có thể **[desired outcome]**.
* **Hai cách giải thích cạnh tranh cho Pain:**
  * **Pain Hypothesis A:** Khi **[situation]**, **[actor]** gặp khó khăn trong việc **[job]** vì **[barrier A]**, dẫn đến **[consequence A]**.
  * **Pain Hypothesis B (cạnh tranh):** Khi **[situation]**, **[actor]** gặp khó khăn trong việc **[job]** vì **[barrier B]**, dẫn đến **[consequence B]**.
* **Giả thuyết chọn điều tra trước:** [A hoặc B] — **Lý do:** [Giải thích]

### 2.3. Evidence Map & Chốt giả thuyết
| Cần kiểm tra | Evidence làm nhóm tin hơn | Evidence làm nhóm nghi ngờ hoặc bác bỏ |
| :--- | :--- | :--- |
| **Situation có thật** | | |
| **Pain có ý nghĩa** | | |
| **Workaround tồn tại** | | |
| **Consequence tồn tại** | | |
| **Pattern có lặp** | | |

* **Problem Hypothesis chốt mang sang Chặng 2:**
  > [Viết lại giả thuyết hoàn chỉnh của nhóm]
* **Điều gì phải đúng để giả thuyết đứng vững:**
  * [Điều kiện 1]
  * [Điều kiện 2]
* **Điều gì có thể khiến nhóm sửa hoặc bác bỏ giả thuyết:**
  * [Điều kiện bác bỏ 1]
  * [Điều kiện bác bỏ 2]

### 2.4. Solution Parking Lot (Tối thiểu 5 hướng, ít nhất 1 hướng không dùng AI)
| STT | Hướng giải quyết có thể có | AI / Không sử dụng AI |
| :--- | :--- | :--- |
| 1 | | Không sử dụng AI |
| 2 | | |
| 3 | | |
| 4 | | |
| 5 | | |

---

## 3. Conversation Guide (Phiên bản cuối sau khi sửa)

### 3.1. Big 3 — Ba điều quan trọng nhất cần học
| STT | Điều cần học (Gắn với Evidence Map) | Evidence cần tìm | Điều gì khiến nhóm xem lại giả thuyết? |
| :--- | :--- | :--- | :--- |
| 1 | | | |
| 2 | | | |
| 3 *(Câu hỏi "đáng sợ")* | | | |

### 3.2. Kịch bản phỏng vấn
* **Tiêu chí tuyển người:** Người đã chuyển tiền cho bạn bè hoặc người thân bằng ví điện tử hoặc app ngân hàng trong vòng **7 ngày** gần đây.
* **Recruitment check:**
  > "[Câu hỏi xác nhận họ thực sự vừa trải qua tình huống trên]"
* **Lời mở đầu (Không nhắc solution/feature + Xin phép ghi âm):**
  > "[Lời chào, mục đích học hỏi về thói quen chuyển tiền, xin phép ghi âm phục vụ học tập và cam kết bảo mật]"
* **Story opener:**
  > "Kể mình nghe về lần gần nhất bạn chuyển tiền cho bạn bè hoặc người thân qua ví điện tử/app ngân hàng?"
* **3 Câu hỏi chính (Nối với Big 3):**
  1. **[Nối với Điều cần học 1]:** [Câu hỏi]
  2. **[Nối với Điều cần học 2]:** [Câu hỏi]
  3. **[Nối với Điều cần học 3]:** [Câu hỏi]
* **Probe bank (Dùng để đào sâu câu chuyện):**
  * "Lúc đó chuyện gì xảy ra tiếp theo?"
  * "Bạn đã làm gì?"
  * "Vì sao bạn chọn cách đó?"
  * "Phần nào khó nhất / mất thời gian nhất?"
  * "Bạn đã thử cách nào khác chưa?"
  * "Việc đó kéo theo hậu quả gì?"
  * "Lần gần nhất trước đó là khi nào?"
* **Ba phản xạ điều hướng:**
  * **Lời khen → Deflect:** Cảm ơn ngắn gọn, không đào sâu, quay lại hỏi việc họ đang làm thực tế.
  * **Câu chung chung / lời hứa tương lai → Anchor:** *"Lần gần nhất chuyện đó xảy ra là khi nào?"*
  * **Ý tưởng / Feature request → Dig:** *"Điều đó giúp bạn làm được gì? Hiện tại bạn đang xử lý việc đó ra sao?"*

### 3.3. Lịch sử chỉnh sửa Guide sau Chặng 3 (Phỏng vấn)
* **Điểm đã sửa 1:** [Mô tả câu hỏi/phần đã sửa]
  * **Lý do sửa (từ trải nghiệm phỏng vấn):** [Vì sao sửa — ví dụ: câu cũ hơi chung chung hoặc dễ dẫn dắt]
* **Điểm đã sửa 2:** [Mô tả câu hỏi/phần đã sửa]
  * **Lý do sửa:** [Giải thích]

---

## 4. Practice Reflection (Chặng 4)

### Thành viên 1: [Họ và Tên] — Mã HV: [Mã học viên]
* **File ghi chép & bản ghi:** [`interview/[MãHV1]-notes.md`](./interview/[MãHV1]-notes.md) | [Link/File ghi âm]
1. **Câu hỏi nào đã giúp user kể một tình huống cụ thể?**
   * [Câu trả lời của Thành viên 1]
2. **Chỗ nào mình cần làm tốt hơn ở lần phỏng vấn thật?**
   * [Câu trả lời của Thành viên 1]
3. **Sau khi phỏng vấn, nhóm đã sửa Conversation Guide ở đâu và vì sao?**
   * [Câu trả lời của Thành viên 1]

### Thành viên 2: [Họ và Tên] — Mã HV: [Mã học viên]
* **File ghi chép & bản ghi:** [`interview/[MãHV2]-notes.md`](./interview/[MãHV2]-notes.md) | [Link/File ghi âm]
1. **Câu hỏi nào đã giúp user kể một tình huống cụ thể?**
   * [Câu trả lời của Thành viên 2]
2. **Chỗ nào mình cần làm tốt hơn ở lần phỏng vấn thật?**
   * [Câu trả lời của Thành viên 2]
3. **Sau khi phỏng vấn, nhóm đã sửa Conversation Guide ở đâu và vì sao?**
   * [Câu trả lời của Thành viên 2]

---

## 5. AI Support Log
> *Lưu ý: Nhóm tuân thủ quy định không dùng AI trong 15 phút đầu Chặng 1 và không dùng AI để bịa hoặc "làm sạch" evidence phỏng vấn.*

| Thành viên sử dụng | Chặng / Công việc | Cách đã dùng AI (Prompt / Mục đích) | Điểm AI làm sai, chung chung hoặc hời hợt | Cách nhóm tự kiểm tra và sửa lại |
| :--- | :--- | :--- | :--- | :--- |
| [Tên TV / Cả nhóm] | [VD: Chặng 1 - Brainstorm Parking Lot] | [Mô tả cách dùng] | [VD: AI gợi ý toàn giải pháp dùng AI hoặc viết pain chứa tên feature] | [VD: Nhóm tự bổ sung hướng không dùng AI và viết lại pain theo hành vi thực tế] |
| [Tên TV] | [VD: Chặng 2 - Rà soát câu hỏi] | [Mô tả cách dùng] | [Mô tả điểm chưa ổn] | [Cách nhóm sửa] |
