# Product Metrics Lab — Track 1 Day 23

## 00 — Phạm vi

**Dự án:** Internova — nền tảng hỗ trợ toàn bộ quá trình thực tập của sinh viên, bao gồm tìm kiếm và đánh giá cơ hội thực tập phù hợp với hồ sơ, hỗ trợ theo dõi quá trình thực tập và báo cáo; đồng thời cung cấp cho giảng viên công cụ quản lý sinh viên, theo dõi tiến độ thực tập và xem các báo cáo liên quan.

**Persona:** Sinh viên đại học đang tìm kiếm và thực hiện kỳ thực tập.

**Core job:** “Tôi muốn tìm được cơ hội thực tập phù hợp với hồ sơ và định hướng của mình, đồng thời có thể quản lý quá trình thực tập một cách rõ ràng để không bỏ lỡ những việc quan trọng trong kỳ thực tập.”

### Phạm vi use case của Product Metrics Lab

Mặc dù Internova phục vụ nhiều nhóm người dùng, bao gồm sinh viên và giảng viên, Product Metrics Lab này chỉ tập trung vào **một persona chính là sinh viên** theo yêu cầu của bài.

Use case được chọn để phân tích sâu là:

> **Sinh viên tìm kiếm và lựa chọn cơ hội thực tập phù hợp.**

Các chức năng dành cho giảng viên như quản lý sinh viên, theo dõi tiến độ và xem báo cáo thuộc một user journey khác và không được trộn vào Core Action của use case hiện tại.

## 01 — Core Action

### 1. Phân biệt bốn khái niệm

| Khái niệm                | Câu hỏi                                                 | Câu trả lời cho Internova                                                                                                                                                                                      |
| -------------------------- | --------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Core job**         | User đang cố hoàn thành việc gì?                    | Nhanh chóng tìm được cơ hội thực tập phù hợp với hồ sơ, kỹ năng và định hướng nghề nghiệp mà không phải mất quá nhiều thời gian tự tìm kiếm và so sánh từng tin tuyển dụng. |
| **Core action**      | User làm gì trong sản phẩm để tiến tới giá trị? | Lưu một cơ hội thực tập mà họ đánh giá là phù hợp vào danh sách quan tâm/shortlist.                                                                                                              |
| **Core value**       | User nhận được lợi ích gì?                         | Có được một danh sách tập trung các cơ hội phù hợp để tiếp tục so sánh và ứng tuyển, từ đó giảm thời gian tìm kiếm và giảm nguy cơ bỏ lỡ vị trí phù hợp.                      |
| **Core value event** | Sự kiện nào chứng minh value đã xảy ra?            | `internship_saved`                                                                                                                                                                                              |

### 2. Core Action Card

| Thành phần                | Câu trả lời                                                                                                                                                                                                                                   |
| --------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Target user**       | Sinh viên đại học đang tìm kiếm cơ hội thực tập phù hợp với hồ sơ, kỹ năng và định hướng nghề nghiệp.                                                                                                                   |
| **Core job**          | “Tôi muốn nhanh chóng tìm được cơ hội thực tập phù hợp với hồ sơ và định hướng của mình mà không phải mất quá nhiều thời gian tự tìm kiếm, đọc và so sánh từng tin tuyển dụng.”                        |
| **Core action**       | Sinh viên lưu một cơ hội thực tập mà họ đánh giá là phù hợp vào danh sách quan tâm/shortlist.                                                                                                                                  |
| **Object**            | Một cơ hội thực tập hoặc tin tuyển dụng thực tập (`internship`).                                                                                                                                                                     |
| **Preconditions**     | Cơ hội thực tập tồn tại và đang khả dụng; sinh viên đã xem được thông tin của cơ hội; người dùng đã đăng nhập để hệ thống có thể lưu trạng thái theo tài khoản; cơ hội chưa được lưu trước đó. |
| **Completion rule**   | Action được xem là hoàn tất khi thao tác lưu thành công và hệ thống ghi nhận mối quan hệ giữa`user_id` và `internship_id`, đồng thời cơ hội xuất hiện trong danh sách đã lưu của người dùng.                |
| **Core value**        | Sinh viên xây dựng được một shortlist gồm những cơ hội phù hợp nhất để tập trung xem xét và ứng tuyển, thay vì phải tìm lại hoặc ghi nhớ thủ công nhiều tin tuyển dụng khác nhau.                               |
| **Evidence of value** | Cơ hội được lưu thành công và xuất hiện trong danh sách đã lưu của sinh viên. Dấu hiệu mạnh hơn ở downstream là sinh viên quay lại xem cơ hội đó hoặc bắt đầu quá trình ứng tuyển.                          |
| **Candidate event**   | `internship_saved`                                                                                                                                                                                                                             |

### 3. Tự kiểm Core Action

#### Tiêu chí 1 — Gần core value

**Đạt.**

Khi sinh viên quyết định lưu một cơ hội thực tập, điều đó cho thấy cơ hội này đã đủ phù hợp hoặc đủ đáng quan tâm để được đưa vào shortlist.

Hành vi này đưa người dùng tiến gần trực tiếp tới mục tiêu tìm được vị trí thực tập phù hợp.

**Điểm: 1/1**

---

#### Tiêu chí 2 — Có thể lặp lại

**Đạt.**

Một sinh viên có thể tìm và lưu nhiều cơ hội thực tập khác nhau trong một phiên sử dụng hoặc quay lại sản phẩm vào những ngày khác để tiếp tục tìm kiếm.

Mỗi khi nhu cầu tìm thực tập xuất hiện, hành vi này có thể xảy ra lại.

**Điểm: 1/1**

---

#### Tiêu chí 3 — Có thể quan sát

**Đạt.**

Hệ thống có thể xác định chính xác thời điểm action hoàn tất khi thao tác lưu thành công và dữ liệu được ghi nhận với:

* `user_id`
* `internship_id`
* thời điểm lưu

Do đó hành vi có thể được tracking một cách rõ ràng.

**Điểm: 1/1**

---

#### Tiêu chí 4 — Có ý nghĩa

**Đạt.**

Số lượng sinh viên lưu được các cơ hội phù hợp tăng lên cho thấy sản phẩm đang giúp người dùng tìm thấy nhiều vị trí đáng cân nhắc hơn.

Metric này có ý nghĩa hơn các metric như số lần mở ứng dụng hoặc số câu hỏi gửi cho AI, vì những hành vi đó chưa chứng minh người dùng đã tìm được cơ hội thực tập có giá trị.

**Điểm: 1/1**

---

#### Tiêu chí 5 — Có thể tác động

**Đạt.**

Team có thể làm tăng khả năng Core Action xảy ra bằng cách:

* cải thiện chất lượng matching giữa CV và cơ hội thực tập;
* cải thiện ranking các cơ hội được đề xuất;
* cung cấp thông tin tuyển dụng đầy đủ và rõ ràng hơn;
* giải thích lý do một cơ hội phù hợp với hồ sơ;
* cải thiện trải nghiệm tìm kiếm và filtering;
* làm thao tác lưu cơ hội đơn giản và dễ nhận biết hơn.

Vì vậy đây là hành vi mà team sản phẩm có khả năng tác động trực tiếp.

**Điểm: 1/1**

---

### 4. Kết quả tự kiểm

| Tiêu chí           | Kết quả     |
| -------------------- | ------------- |
| Gần core value      | ✅ Đạt      |
| Có thể lặp lại   | ✅ Đạt      |
| Có thể quan sát   | ✅ Đạt      |
| Có ý nghĩa        | ✅ Đạt      |
| Có thể tác động | ✅ Đạt      |
| **Tổng**      | **5/5** |

Core Action vượt yêu cầu tối thiểu **4/5 tiêu chí**.

### 5. GATE 1 — Core action đứng vững

**Kết quả: PASS**

Core action được chọn là:

> **Sinh viên lưu một cơ hội thực tập mà họ đánh giá là phù hợp vào danh sách quan tâm/shortlist.**

Core action có đầy đủ:

* **Actor:** Sinh viên đang tìm thực tập.
* **Object:** Cơ hội thực tập.
* **Completion rule:** Cơ hội được lưu thành công và được ghi nhận trong danh sách đã lưu của sinh viên.
* **Candidate event:** `internship_saved`.

Core action này không phải là **“mở app”** vì việc mở ứng dụng chỉ cho biết người dùng truy cập sản phẩm, chưa chứng minh họ nhận được giá trị.

Core action này cũng không phải là **“hỏi AI”** vì AI có thể trả về một câu trả lời hoặc kết quả matching nhưng người dùng vẫn có thể không tìm thấy cơ hội nào thực sự phù hợp.

Việc người dùng chủ động **lưu một cơ hội thực tập** cung cấp tín hiệu mạnh hơn rằng sản phẩm đã giúp họ tìm thấy một lựa chọn có giá trị và đưa họ tiến gần hơn tới mục tiêu tìm được vị trí thực tập phù hợp.

## 02 — Nature & cadence

### 1. Action Nature Card

| Thành phần               | Câu trả lời                                                                                                                                                                                                                                                                                                                                                                                                        |
| -------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Actor**            | Sinh viên đại học đang trong giai đoạn tìm kiếm cơ hội thực tập. Hành vi được đo ở cấp**user**.                                                                                                                                                                                                                                                                                             |
| **Intent**           | Sinh viên muốn giữ lại những cơ hội thực tập mà họ đánh giá là phù hợp để có thể xem xét, so sánh và ứng tuyển sau đó mà không phải tìm lại từ đầu.                                                                                                                                                                                                                               |
| **Trigger**          | Chủ yếu do**user chủ động** khi tìm kiếm, xem recommendation hoặc xem kết quả matching giữa hồ sơ/CV và cơ hội thực tập. Ngoài ra, action có thể được kích thích bởi sự kiện bên ngoài như xuất hiện tin tuyển dụng mới hoặc deadline ứng tuyển sắp tới.                                                                                                              |
| **Effort**           | Mức effort thấp đến trung bình. Thao tác lưu chỉ mất vài giây, nhưng trước khi lưu sinh viên thường phải đọc thông tin vị trí, công ty, yêu cầu kỹ năng, thời gian thực tập và đánh giá mức độ phù hợp với hồ sơ của mình. Vì vậy effort chính nằm ở quá trình ra quyết định chứ không nằm ở thao tác bấm nút lưu.                                    |
| **Value timing**     | Giá trị xuất hiện**một phần ngay lập tức và một phần tích lũy**. Ngay sau khi lưu, sinh viên không phải tìm lại cơ hội đó. Khi nhiều cơ hội phù hợp được lưu, giá trị tăng lên vì sinh viên có một shortlist để so sánh và lựa chọn. Giá trị cuối cùng mạnh hơn khi sinh viên sử dụng shortlist để đi tới bước ứng tuyển.                        |
| **State**            | Hệ thống giữ lại trạng thái cơ hội đã được lưu gắn với`user_id` và `internship_id`, cùng thời điểm lưu. Cơ hội tiếp tục xuất hiện trong danh sách saved/shortlist cho đến khi user bỏ lưu hoặc cơ hội không còn khả dụng.                                                                                                                                                 |
| **Dependency**       | Action phụ thuộc vào việc hệ thống có nguồn cung cơ hội thực tập phù hợp và thông tin tuyển dụng đủ rõ để sinh viên đánh giá. Nó cũng phụ thuộc vào thời điểm tuyển dụng của doanh nghiệp, deadline ứng tuyển và mức độ phù hợp giữa cơ hội với hồ sơ của sinh viên. Không cần approval hay hành động của thành viên khác để hoàn tất việc lưu. |
| **Repeat condition** | Action có lý do xuất hiện lại khi có cơ hội thực tập mới, khi sinh viên tiếp tục một phiên tìm kiếm khác, khi recommendation/matching trả về cơ hội phù hợp mới, khi nhu cầu hoặc tiêu chí tìm kiếm thay đổi, hoặc khi sinh viên muốn xây dựng thêm lựa chọn trước khi quyết định ứng tuyển.                                                                         |

---

### 2. Phân loại dạng hành vi

Dạng hành vi được chọn:

> **Theo dự án — Project-based behavior**

Việc tìm kiếm thực tập không phải là một thói quen mà sinh viên cần thực hiện đều đặn mỗi ngày trong thời gian dài.

Thông thường, nhu cầu này xuất hiện mạnh trong một **giai đoạn tìm thực tập** cụ thể. Trong giai đoạn đó, sinh viên có thể thực hiện nhiều phiên tìm kiếm, xem nhiều cơ hội và lưu nhiều vị trí trong vài tuần trước khi bắt đầu ứng tuyển hoặc tìm được vị trí phù hợp.

Vì vậy, Core Action có thể xảy ra nhiều lần nhưng thường tập trung thành các đợt trong một khoảng thời gian nhất định.

---

### 3. Phân tích cadence tự nhiên

Không nên chọn **daily** làm cadence chính vì sinh viên không nhất thiết phải tìm và lưu internship mỗi ngày.

Một sinh viên có thể:

* ngày đầu tiên lưu 3 cơ hội;
* vài ngày sau không sử dụng sản phẩm;
* cuối tuần quay lại và lưu thêm 2 cơ hội;
* tuần tiếp theo tiếp tục tìm khi có job mới.

Trong trường hợp này, việc không thực hiện Core Action mỗi ngày **không có nghĩa sản phẩm thất bại**.

Ngược lại, frequency quá cao cũng không nhất thiết đồng nghĩa với value cao hơn.

Ví dụ, một sinh viên phải lưu 30–40 cơ hội mới tìm được vị trí phù hợp chưa chắc có trải nghiệm tốt hơn một sinh viên chỉ cần xem và lưu 5 cơ hội chất lượng cao rồi nhanh chóng chọn được vị trí phù hợp.

Với sản phẩm hỗ trợ bằng AI/matching, việc giúp người dùng **tìm đúng cơ hội với ít thao tác hơn** có thể là tín hiệu tốt hơn việc buộc họ sử dụng sản phẩm thường xuyên hơn.

---

### 4. Kết luận cadence

> **Đối với sinh viên đang trong giai đoạn tìm kiếm thực tập, core action lưu một cơ hội thực tập phù hợp vào shortlist thường xuất hiện nhiều lần trong một giai đoạn tìm kiếm kéo dài vài tuần vì sinh viên chỉ có lý do thực hiện action khi họ phát hiện một cơ hội mới đủ phù hợp để tiếp tục cân nhắc. Do đó, nhịp đo phù hợp là theo tuần (weekly) ở cấp user trong giai đoạn tìm kiếm thực tập đang active.**

---

### 5. Vì sao chọn weekly thay vì daily hoặc monthly?

#### Daily

Không phù hợp làm cadence chính.

Việc tìm internship không phải một daily habit. User không thực hiện action trong một ngày không đồng nghĩa họ đã churn hoặc không nhận được value.

#### Weekly

**Phù hợp nhất.**

Khoảng một tuần đủ dài để:

* có thêm internship mới;
* user quay lại tìm kiếm;
* recommendation/matching thay đổi;
* user lưu thêm các lựa chọn;
* quan sát được tiến trình xây dựng shortlist.

Đồng thời, một tuần vẫn đủ ngắn để team phát hiện thay đổi trong hành vi tìm kiếm của user.

#### Monthly

Có thể dùng cho reporting dài hạn nhưng quá rộng để làm nhịp chính của Core Action.

Nếu chỉ nhìn monthly, team có thể bỏ lỡ những thay đổi trong journey tìm internship diễn ra trong một vài tuần.

---

### 6. Đơn vị đo đề xuất

Đơn vị quan sát chính:

> **User × Week**

Ví dụ:

* User A — Week 1: lưu 3 internships.
* User A — Week 2: lưu 2 internships.
* User B — Week 1: lưu 0 internships.
* User B — Week 2: lưu 4 internships.

Điều này cho phép hệ thống sau này đo các metric như:

* số user có Core Action trong tuần;
* số internship được lưu trên mỗi active user trong tuần;
* tỷ lệ user tìm được ít nhất một internship đáng lưu;
* tỷ lệ user quay lại và tiếp tục Core Action ở tuần tiếp theo.

---

### 7. GATE 2 — Cadence từ nature, không từ dashboard

**Kết quả: PASS**

**Dạng hành vi:** Theo dự án — Project-based.

**Cadence:** Weekly.

**Cấp đo:** User.

**Phạm vi:** Trong giai đoạn user đang active tìm kiếm thực tập.

Lý do cadence này phù hợp là vì hành vi lưu internship không cần xảy ra hàng ngày mà xuất hiện khi sinh viên phát hiện thêm cơ hội phù hợp trong quá trình tìm kiếm kéo dài nhiều ngày hoặc nhiều tuần.

Cadence weekly vì vậy phản ánh nhịp nhu cầu tự nhiên của user tốt hơn daily, đồng thời đủ chi tiết để quan sát tiến trình tìm kiếm hơn monthly.

### Kết luận

> **Nature:** Project-based behavior
> **Natural cadence:** Weekly
> **Measurement grain:** User × Week
> **Core Action:** `internship_saved`

## 03 — Metric System

### 1. Activation Metric

Activation cần chứng minh sinh viên đã chạm vào **giá trị đầu tiên** của journey tìm kiếm internship, không chỉ đăng nhập hoặc sử dụng chatbot.

#### Start event

**Event:** `internship_search_started`

Start event xảy ra khi sinh viên lần đầu chủ động bắt đầu journey tìm kiếm internship trên Internova, ví dụ:

* thực hiện tìm kiếm internship;
* yêu cầu hệ thống gợi ý internship;
* hoặc bắt đầu xem danh sách internship được matching với hồ sơ.

Việc đăng nhập không được dùng làm start event vì user có thể đăng nhập nhưng chưa bắt đầu giải quyết core job.

---

#### Activation event

**Event:** `internship_saved`

Activation xảy ra khi sinh viên **lần đầu lưu thành công một cơ hội thực tập vào shortlist/danh sách quan tâm**.

Đây là first value vì user đã đi từ:

> tìm kiếm → xem xét → đánh giá → xác định được ít nhất một cơ hội đủ phù hợp để giữ lại.

Chỉ việc AI sinh recommendation chưa được xem là activation vì output của hệ thống chưa chứng minh user nhận được value.

---

#### Time window

> **Trong vòng 7 ngày kể từ `internship_search_started`.**

Lý do chọn 7 ngày:

* việc tìm internship không nhất thiết hoàn thành trong một phiên;
* sinh viên cần thời gian đọc và so sánh các vị trí;
* Phase 2 xác định cadence tự nhiên của hành vi là **weekly**;
* vì vậy cho phép một natural cycle để user chạm first value là hợp lý.

---

### Activation Definition

> **Một sinh viên được xem là activated cho journey tìm internship khi họ thực hiện ít nhất một `internship_saved` trong vòng 7 ngày kể từ `internship_search_started` đầu tiên.**

### Activation Rate

```text
Activation Rate
=
Số sinh viên có ≥ 1 internship_saved trong 7 ngày từ start
/
Số sinh viên bắt đầu internship_search_started
× 100%
```

Ví dụ:

* 100 sinh viên bắt đầu tìm internship.
* 62 sinh viên lưu được ít nhất một internship trong vòng 7 ngày.

```text
Activation Rate = 62 / 100 = 62%
```

---

### Active ≠ Activated

**Active user** chỉ có nghĩa user thực hiện một hoạt động nào đó trong khoảng thời gian đo.

Ví dụ:

* đăng nhập;
* mở trang internship;
* thực hiện search;
* hỏi AI.

Những hành vi này chưa chứng minh user đã tìm thấy value.

**Activated user** trong use case này phải chạm được first value:

> tìm thấy ít nhất một internship đủ đáng quan tâm để lưu lại.

Vì vậy:

```text
logged_in ≠ activated
search_started ≠ activated
ai_message_sent ≠ activated

internship_saved = first-value activation
```

Khi có đủ dữ liệu thực tế, team có thể tiếp tục kiểm chứng xem việc user lưu **2 hoặc nhiều qualified internships trong tuần đầu** có dự báo retention tốt hơn chỉ một lần save hay không.

---

## 2. Engagement Metrics

Chọn hai góc đo:

1. **Frequency**
2. **Depth**

---

### 2.1 Frequency — Core Action Frequency

Metric:

> **Qualified Internship Saves per Active Student per Week**

Đo số internship phù hợp trung bình được một active student lưu trong một tuần.

```text
Weekly Save Frequency
=
Tổng số qualified internship_saved trong tuần
/
Số active students trong journey tìm internship tuần đó
```

Ví dụ:

```text
120 qualified saves
40 active students

Weekly Save Frequency = 120 / 40 = 3
```

Tức là trung bình:

> **3 qualified internship saves / student / week**

Metric này phù hợp với cadence weekly đã xác định ở Phase 2.

Tuy nhiên frequency càng cao **không phải lúc nào cũng càng tốt**.

Ví dụ một sinh viên phải lưu 30 internship trước khi tìm được lựa chọn phù hợp có thể đang gặp trải nghiệm kém hơn một sinh viên nhanh chóng tìm được 3 internship chất lượng cao.

Do đó frequency phải được xem cùng quality threshold.

---

### 2.2 Depth — Saved Opportunity Follow-through Rate

Metric:

> **Tỷ lệ internship đã lưu được user tiếp tục xem lại hoặc tiến tới hành động sâu hơn.**

Ví dụ downstream events có thể bao gồm:

```text
saved_internship_revisited
```

hoặc khi sản phẩm có application workflow:

```text
internship_application_started
```

Công thức:

```text
Saved Opportunity Follow-through Rate
=
Số saved internships có downstream action
/
Tổng số internships được saved
× 100%
```

Ví dụ:

```text
100 internships được lưu
65 internship được xem lại hoặc bắt đầu application

Follow-through Rate = 65%
```

Depth giúp phân biệt giữa:

```text
Save rất nhiều internship nhưng không quan tâm thật
```

và:

```text
Save internship vì thực sự xem đó là lựa chọn phù hợp.
```

---

# 3. North Star Metric

## North Star Metric đề xuất

> **Weekly Students with ≥ 2 Qualified Internship Saves**

Tên ngắn:

```text
WQIS — Weekly Qualified Internship Savers
```

Metric đo:

> **Số sinh viên trong một tuần lưu ít nhất 2 cơ hội thực tập đạt quality threshold.**

---

### Thành phần 1 — Unit of value

**Unit of value:**

> Một sinh viên tìm được và lưu một internship phù hợp.

Đây là đơn vị giá trị vì mỗi qualified save đại diện cho một lựa chọn thực tập có khả năng giúp sinh viên tiến gần tới quyết định ứng tuyển.

---

### Thành phần 2 — Quality threshold

Không tính mọi `internship_saved` như nhau.

Một save được xem là **Qualified Internship Save** khi internship thỏa mãn quality condition.

Đề xuất cho lab:

> Internship có **match score ≥ 70/100** với hồ sơ/CV của sinh viên và được user chủ động lưu sau khi xem thông tin internship.

Logic:

```text
internship_saved
AND match_score >= 70
= qualified internship save
```

Ngưỡng `70/100` ở giai đoạn lab là **ngưỡng giả thuyết ban đầu**, không phải chân lý cố định.

Khi có dữ liệu thực tế, team cần kiểm tra xem mức match score nào thực sự liên quan đến:

* save;
* revisit;
* application;
* internship acceptance;

rồi điều chỉnh quality threshold.

---

### Thành phần 3 — Frequency

Frequency:

> **Ít nhất 2 qualified saves trong một tuần.**

Do Core Action có natural cadence là weekly nên NSM cũng sử dụng weekly window.

Một user phải đạt:

```text
qualified_internship_saved >= 2
trong một tuần
```

mới được tính vào NSM.

---

### Công thức NSM

```text
WQIS
=
COUNT(
    DISTINCT user_id
    WHERE qualified_internship_saved >= 2
    PER WEEK
)
```

Hay diễn giải:

> **Số sinh viên duy nhất mỗi tuần tìm thấy và lưu ít nhất hai cơ hội thực tập đạt quality threshold.**

---

### Vì sao NSM này phản ánh core value?

NSM không đo:

```text
số lượt mở app
```

không đo:

```text
số câu hỏi gửi AI
```

và cũng không chỉ đo:

```text
số recommendation AI sinh ra
```

Bởi vì tất cả các hành vi trên đều có thể tăng mà sinh viên vẫn không tìm thấy internship phù hợp.

NSM yêu cầu đồng thời:

```text
User nhận value
+
Internship đủ chất lượng
+
Value xảy ra với tần suất phù hợp
```

tương ứng với:

```text
Unit of value
+
Quality threshold
+
Frequency
```

---

# 4. Leading Indicators

Chọn tối đa ba leading indicators.

---

## Leading Indicator 1 — Search-to-Save Conversion Rate

Metric:

```text
Search-to-Save Conversion
=
Số user có internship_saved
/
Số user có internship_search_started
× 100%
```

### Vì sao tin metric này dự báo Core Action lặp lại?

Nếu một tỷ lệ lớn sinh viên bắt đầu tìm kiếm và nhanh chóng tìm được internship đáng lưu, điều đó cho thấy search, recommendation và matching đang đưa user tới value.

User đã tìm được value trong lần sử dụng đầu cũng có khả năng quay lại sản phẩm cao hơn khi cần tìm thêm lựa chọn.

---

## Leading Indicator 2 — Qualified Recommendation Rate

Metric:

> Tỷ lệ internship được recommendation cho user đạt quality threshold.

Ví dụ:

```text
Qualified Recommendation Rate
=
Recommendations có match_score >= 70
/
Tổng recommendations được hiển thị
× 100%
```

### Vì sao tin metric này dự báo Core Action lặp lại?

Nếu user thường xuyên nhận được các internship phù hợp với hồ sơ, xác suất họ:

```text
xem internship
→ lưu internship
→ quay lại tìm thêm
```

sẽ cao hơn.

Nếu recommendation chất lượng thấp, user có thể thực hiện nhiều search nhưng không tạo ra Core Action.

---

## Leading Indicator 3 — Time to First Save

Metric:

> Thời gian từ `internship_search_started` đầu tiên đến `internship_saved` đầu tiên.

Ví dụ:

```text
Time to First Save
=
timestamp(first internship_saved)
-
timestamp(first internship_search_started)
```

Theo dõi bằng:

> **Median Time to First Save**

### Vì sao tin metric này dự báo Core Action lặp lại?

Nếu Internova giúp sinh viên tìm thấy internship phù hợp nhanh hơn, user chạm first value sớm hơn.

Time to First Save giảm có thể cho thấy:

* recommendation tốt hơn;
* ranking tốt hơn;
* search hiệu quả hơn;
* thông tin internship dễ đánh giá hơn.

Từ đó tăng khả năng user tiếp tục sử dụng sản phẩm khi muốn tìm thêm internship.

---

# 5. Counter-metrics

Core Action tăng không có nghĩa sản phẩm chắc chắn tốt hơn.

Team cần đảm bảo việc tối ưu `internship_saved` không làm chất lượng recommendation hoặc trải nghiệm user xấu đi.

---

## Counter-metric 1 — Save Reversal Rate

Metric:

> Tỷ lệ internship được user bỏ lưu trong thời gian ngắn sau khi vừa lưu.

Ví dụ định nghĩa:

```text
Save Reversal Rate
=
Số internship bị unsave trong 24h sau khi save
/
Tổng internship_saved
× 100%
```

Metric này **không nên tăng** khi NSM tăng.

Nếu hệ thống khiến user save rất nhiều internship nhưng nhanh chóng bỏ lưu, điều đó có thể cho thấy:

* recommendation chưa chính xác;
* user bị thúc đẩy save quá mức;
* thông tin ban đầu gây hiểu nhầm;
* Core Action đang bị game.

---

## Counter-metric 2 — Low-quality Recommendation Rate

```text
Low-quality Recommendation Rate
=
Recommendations có match_score < quality threshold
/
Tổng recommendations
× 100%
```

Metric này không được xấu đi trong khi cố gắng tăng số lượt save.

Nếu team chỉ tăng số recommendation để tăng cơ hội user bấm save, nhưng phần lớn kết quả không phù hợp thì sản phẩm không thực sự tốt hơn.

---

## Metric System Summary

| Loại metric                      | Metric                                                                   |
| --------------------------------- | ------------------------------------------------------------------------ |
| **Activation**              | ≥ 1`internship_saved` trong 7 ngày từ `internship_search_started` |
| **Engagement — Frequency** | Qualified Internship Saves / Active Student / Week                       |
| **Engagement — Depth**     | Saved Opportunity Follow-through Rate                                    |
| **North Star Metric**       | Weekly Students with ≥ 2 Qualified Internship Saves                     |
| **Leading #1**              | Search-to-Save Conversion Rate                                           |
| **Leading #2**              | Qualified Recommendation Rate                                            |
| **Leading #3**              | Median Time to First Save                                                |
| **Counter #1**              | Save Reversal Rate                                                       |
| **Counter #2**              | Low-quality Recommendation Rate                                          |

---

# 04 — Retention Definition

Retention phải dựa trên natural cadence đã xác định ở Phase 2:

```text
Nature: Project-based
Natural cadence: Weekly
```

Do đó không sử dụng D1 hoặc D7 retention đơn lẻ như một retention metric chính.

---

## 1. Retention Definition Card

| Thành phần           | Định nghĩa                                                                                                                                                                                          |
| ---------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Unit**         | `User` — một sinh viên duy nhất đang sử dụng journey tìm kiếm internship.                                                                                                                   |
| **Cohort entry** | Lần đầu sinh viên được activated thông qua`internship_saved` trong vòng 7 ngày sau `internship_search_started`.                                                                          |
| **Return event** | Sinh viên thực hiện lại ít nhất một`qualified_internship_saved`.                                                                                                                              |
| **Window**       | Weekly lifecycle window. W1 = ngày 8–14 sau activation, W2 = ngày 15–21, W3 = ngày 22–28...                                                                                                      |
| **Threshold**    | Ít nhất**1 qualified internship save** trong window tương ứng.                                                                                                                              |
| **Segment**      | Sinh viên đã activated và vẫn đang trong giai đoạn chủ động tìm kiếm internship. Không tính user đã kết thúc journey vì đã có internship hoặc không còn nhu cầu tìm kiếm. |

---

# 2. Retention Definition đầy đủ

> **Weekly Retention của Internova đối với journey tìm internship là tỷ lệ sinh viên đã activated bằng việc lưu internship đầu tiên, sau đó quay lại thực hiện ít nhất một `qualified_internship_saved` trong lifecycle week tương ứng, áp dụng cho những sinh viên vẫn đang trong giai đoạn chủ động tìm kiếm internship.**

---

## 3. Cohort example

Giả sử sinh viên A activated vào:

```text
01/09
```

Các lifecycle windows sẽ là:

```text
W0: 01/09 – 07/09
W1: 08/09 – 14/09
W2: 15/09 – 21/09
W3: 22/09 – 28/09
```

Nếu sinh viên A có:

```text
01/09 → internship_saved
10/09 → qualified_internship_saved
20/09 → qualified_internship_saved
```

thì:

```text
W1 retained = YES
W2 retained = YES
```

---

# 4. Weekly Retention Formula

Ví dụ W1 retention:

```text
W1 Retention
=
Số activated users có ≥ 1 qualified_internship_saved ở W1
/
Tổng activated users đủ điều kiện quan sát W1
× 100%
```

Ví dụ:

```text
100 sinh viên activated

Trong W1:
42 sinh viên thực hiện lại qualified_internship_saved
```

Kết quả:

```text
W1 Retention = 42%
```

---

# 5. Vì sao không dùng D7 Retention?

Một metric như:

```text
D7 Retention = 35%
```

không đủ nghĩa.

Nó chưa cho biết:

* 35% của cohort nào?
* cohort entry bằng event nào?
* return event là gì?
* user phải làm action bao nhiêu lần?
* áp dụng cho segment nào?
* đúng ngày thứ 7 hay khoảng thời gian quanh ngày thứ 7?

Ngoài ra, internship search không phải daily habit.

Một sinh viên không quay lại chính xác ngày thứ 7 nhưng quay lại ngày thứ 9 và tìm được internship phù hợp vẫn có thể là một user healthy.

Vì vậy lifecycle weekly window phản ánh nature của sản phẩm tốt hơn exact-day retention.

---

# 6. Retention và project-based behavior

Internship search là một journey có điểm kết thúc tự nhiên.

Một sinh viên có retention thấp không phải lúc nào cũng là tín hiệu xấu.

Ví dụ:

```text
User tìm được internship phù hợp
→ ứng tuyển thành công
→ bắt đầu kỳ thực tập
→ không cần tiếp tục tìm internship
```

Trong trường hợp này, việc user ngừng thực hiện `internship_saved` có thể là **successful completion**, không phải churn.

Vì vậy retention phải được phân tích cùng trạng thái journey.

Có thể phân biệt:

```text
Stopped because successful
```

với:

```text
Stopped without receiving value
```

Khi hệ thống có đủ dữ liệu, nên theo dõi thêm trạng thái:

```text
internship_search_active
internship_application_started
internship_secured
internship_search_abandoned
```

để tránh hiểu sai retention.

---

# 7. Ba mốc để đánh giá Retention

Retention không nên được đánh giá dựa trên một con số cứng như:

> “Retention trên 40% là tốt.”

Thay vào đó, cần so sánh theo ba góc:

### 1. Natural cycle

So sánh retention với nhịp tự nhiên weekly của hành vi tìm internship.

### 2. Cohort đúng segment

So sánh những user có cùng điều kiện, ví dụ:

* sinh viên đang active tìm internship;
* cùng giai đoạn học;
* cùng thời điểm mùa tuyển dụng.

Không nên trộn user đã tìm được internship với user vẫn đang tìm.

### 3. Benchmark category

Nếu có dữ liệu benchmark, nên so với các sản phẩm cùng nhóm:

* internship/job discovery;
* career matching;
* recruitment marketplace;

thay vì so với những sản phẩm daily habit như social network hoặc messaging.

---

# 8. GATE 3 — Metric tính được, retention đủ nghĩa

**Kết quả: PASS**

### Activation

* **Start event:** `internship_search_started`
* **Activation event:** `internship_saved`
* **Time window:** ≤ 7 ngày

**PASS**

---

### Engagement

Hai góc đo:

1. Frequency — Qualified Saves / Student / Week
2. Depth — Saved Opportunity Follow-through Rate

**PASS**

---

### Retention

Đã xác định đủ 6 thành phần:

* Unit
* Cohort entry
* Return event
* Window
* Threshold
* Segment

Retention sử dụng **weekly cadence**, phù hợp với Nature & Cadence của Phase 2.

**PASS**

---

### North Star Metric

> **Weekly Students with ≥ 2 Qualified Internship Saves**

Có đủ:

```text
Unit of value
+
Quality threshold
+
Frequency
```

**PASS**

---

### Leading indicators

1. Search-to-Save Conversion Rate
2. Qualified Recommendation Rate
3. Median Time to First Save

**PASS**

---

### Counter-metrics

1. Save Reversal Rate
2. Low-quality Recommendation Rate

**PASS**

---

## Kết luận Phase 3

```text
CORE ACTION
internship_saved
        │
        ▼
ACTIVATION
≥1 save within first 7 days
        │
        ▼
ENGAGEMENT
Frequency + Depth
        │
        ▼
NORTH STAR
≥2 qualified saves / user / week
        │
        ▼
RETENTION
Return and perform qualified save
in subsequent lifecycle weeks
```

Metric system này đảm bảo team không tối ưu đơn thuần số lượt truy cập hoặc số lượt hỏi AI, mà tập trung vào việc giúp sinh viên thực sự tìm được những cơ hội internship phù hợp và tiếp tục tiến gần tới mục tiêu tìm được nơi thực tập.

## 05 — Product Loop

### 1. Product Loop chính

Core Action hiện tại:

> **Sinh viên lưu một cơ hội thực tập phù hợp vào shortlist — `internship_saved`.**

Loop không được xây từ notification, badge hoặc streak. Reason to return xuất phát từ chính nhu cầu tự nhiên của sinh viên: **họ vẫn đang trong quá trình tìm internship và cần tiếp tục xây dựng, đánh giá shortlist cho đến khi tìm được lựa chọn phù hợp.**

### Chu kỳ 1

```text
Natural trigger
Sinh viên bắt đầu hoặc tiếp tục nhu cầu tìm nơi thực tập
        ↓
Khám phá / xem các internship phù hợp với hồ sơ
        ↓
Core action
Lưu một internship phù hợp
`internship_saved`
        ↓
Immediate value
Không phải tìm lại internship đó và đã xác định được
một lựa chọn đáng cân nhắc
        ↓
Saved state / investment
Internship được giữ trong shortlist của sinh viên
        ↓
Sinh viên có một shortlist ban đầu để tiếp tục
so sánh và ra quyết định
```

### Chu kỳ 2

```text
Next natural trigger
Sinh viên vẫn cần thêm lựa chọn trước khi ứng tuyển
hoặc xuất hiện thêm internship phù hợp
        ↓
Sinh viên quay lại tiếp tục search / recommendation
        ↓
Xem một cơ hội phù hợp mới
        ↓
Core action tiếp theo
Lưu thêm internship phù hợp
`internship_saved`
        ↓
Repeat value
Shortlist trở nên đầy đủ hơn và sinh viên có thêm
lựa chọn chất lượng để so sánh
        ↓
Saved state / investment tăng
Shortlist + lịch sử lựa chọn của sinh viên được tích lũy
        ↓
Natural trigger tiếp theo
Sinh viên tiếp tục quá trình tìm kiếm cho đến khi
đủ thông tin để chuyển sang bước ứng tuyển
```

---

### 2. Loop dưới dạng đầy đủ

```text
NHU CẦU TÌM INTERNSHIP
        │
        ▼
Tìm kiếm / nhận recommendation
        │
        ▼
Xem internship phù hợp
        │
        ▼
internship_saved
        │
        ▼
Có thêm một lựa chọn chất lượng
        │
        ▼
SHORTLIST ĐƯỢC TÍCH LŨY
        │
        ▼
Vẫn cần thêm lựa chọn / có internship mới phù hợp
        │
        ▼
Quay lại tìm kiếm
        │
        ▼
Xem internship phù hợp tiếp theo
        │
        ▼
internship_saved
        │
        ▼
SHORTLIST TỐT HƠN
        │
        └──────────────→ tiếp tục cho tới khi user
                         sẵn sàng ứng tuyển
```

---

### 3. Loại Product Loop

**Loại loop chính: Project Loop — loop theo dự án/tiến trình.**

Lý do:

Việc tìm internship là một quá trình có mục tiêu và điểm kết thúc.

Sinh viên không cần thực hiện Core Action mãi mãi giống các sản phẩm habit-based.

Journey thường có dạng:

```text
Bắt đầu tìm internship
        ↓
Tìm lựa chọn
        ↓
Xây shortlist
        ↓
So sánh
        ↓
Ứng tuyển
        ↓
Tìm được nơi thực tập
        ↓
Journey kết thúc
```

Do đó product loop tồn tại mạnh trong thời gian **internship search project đang active**.

---

### 4. Reason to return

Nếu loại bỏ hoàn toàn notification, sinh viên vẫn có lý do quay lại vì:

* họ chưa hoàn thành mục tiêu tìm internship;
* shortlist hiện tại có thể chưa đủ lựa chọn;
* nguồn internship có thể thay đổi theo thời gian;
* sinh viên cần tiếp tục so sánh các vị trí;
* tiêu chí tìm kiếm có thể thay đổi;
* các internship mới phù hợp hơn có thể xuất hiện.

Do đó loop không phụ thuộc vào notification để tồn tại.

Notification nếu được sử dụng chỉ là **nurture mechanism**, không phải bản chất của loop.

---

### 5. Saved State / Investment

Investment chính trong loop là:

> **Shortlist các internship mà sinh viên đã đánh giá là đáng quan tâm.**

Mỗi lần thực hiện `internship_saved`, user tạo thêm một saved state có giá trị.

Ví dụ:

```text
Week 1
Shortlist:
- Internship A

        ↓

Week 2
Shortlist:
- Internship A
- Internship B
- Internship C
```

Việc đã xây dựng shortlist làm cho lần quay lại sau có giá trị hơn vì user không phải bắt đầu quá trình tìm kiếm từ đầu.

---

### 6. Metric Hypothesis

> **Nếu loop này hoạt động, metric Weekly Students with ≥ 2 Qualified Internship Saves sẽ tăng trong vòng 4 tuần quan sát, vì shortlist được tích lũy giúp sinh viên giữ lại giá trị từ lần sử dụng trước và nhu cầu tiếp tục tìm thêm các cơ hội phù hợp tạo ra lý do tự nhiên để quay lại thực hiện Core Action.**

Metric được sử dụng trong hypothesis:

```text
Weekly Students with ≥ 2 Qualified Internship Saves
```

Đây chính là North Star Metric đã xác định ở Phase 3.

---

### 7. Liên kết Product Loop với Metric System

```text
Natural trigger
        │
        ▼
internship_search_started
        │
        │
        ├── Search-to-Save Conversion
        └── Time to First Save
        │
        ▼
Recommendation phù hợp
        │
        └── Qualified Recommendation Rate
        │
        ▼
internship_saved
        │
        ├── Activation
        ├── Weekly Save Frequency
        ├── North Star Metric
        └── Weekly Retention
        │
        ▼
Shortlist
        │
        ▼
User quay lại xem cơ hội đã lưu
        │
        └── Saved Opportunity Follow-through Rate
        │
        ▼
Next natural trigger
        │
        ▼
Core Action lặp lại
```

---

# 06 — Tracking nhanh

## 1. Nguyên tắc tracking

Event chỉ được ghi nhận khi **một hành vi hoặc trạng thái thực sự đã xảy ra**.

Không track click chỉ vì user bấm một nút nếu hành động phía sau chưa hoàn tất.

Ví dụ:

```text
User click "Save"
```

chưa đủ để ghi:

```text
internship_saved
```

Event chỉ được gửi sau khi backend xác nhận internship đã được lưu thành công.

---

## 2. Core Events

### Event 1 — `internship_search_started`

| Trường                         | Nội dung                                                                                                                                                                                                  |
| -------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Tên event**             | `internship_search_started`                                                                                                                                                                              |
| **Ý nghĩa**              | Một sinh viên đã thực sự bắt đầu một phiên/journey tìm kiếm internship hợp lệ. Đây là start event của activation funnel.                                                                |
| **Thời điểm ghi nhận** | Event được ghi khi hệ thống chấp nhận một yêu cầu search/recommendation internship hợp lệ và bắt đầu xử lý hoặc trả kết quả cho user. Không ghi chỉ vì user mở trang internship. |
| **Metric sử dụng**       | Activation Rate, Search-to-Save Conversion Rate, Median Time to First Save.                                                                                                                                |

---

### Event 2 — `recommendation_displayed`

| Trường                         | Nội dung                                                                                                                                                            |
| -------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Tên event**             | `recommendation_displayed`                                                                                                                                         |
| **Ý nghĩa**              | Một internship recommendation đã thực sự được hiển thị cho sinh viên, kèm thông tin về mức độ phù hợp của recommendation tại thời điểm đó. |
| **Thời điểm ghi nhận** | Ghi khi recommendation được render thành công cho user, không ghi ngay khi backend mới tạo recommendation nhưng user chưa được nhìn thấy kết quả.   |
| **Metric sử dụng**       | Qualified Recommendation Rate và Low-quality Recommendation Rate.                                                                                                   |

Để phục vụ hai metric này, event cần giữ tối thiểu thông tin:

```text
user_id
internship_id
match_score
timestamp
```

Ví dụ:

```text
recommendation_displayed
match_score = 82
```

thì recommendation này đạt quality threshold:

```text
82 >= 70
```

---

### Event 3 — `internship_saved`

| Trường                         | Nội dung                                                                                                                                                                                    |
| -------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Tên event**             | `internship_saved`                                                                                                                                                                         |
| **Ý nghĩa**              | Sinh viên đã lưu thành công một internship vào shortlist. Đây là Core Action và Core Value Event chính của journey đang phân tích.                                          |
| **Thời điểm ghi nhận** | Chỉ ghi sau khi backend lưu thành công quan hệ giữa`user_id` và `internship_id` và trạng thái chuyển từ chưa lưu sang đã lưu. Không ghi khi user mới click nút Save. |
| **Metric sử dụng**       | Activation Rate, Weekly Save Frequency, North Star Metric, Search-to-Save Conversion Rate, Median Time to First Save và Weekly Retention.                                                   |

Để xác định Qualified Internship Save, event nên có:

```text
user_id
internship_id
match_score
timestamp
```

Logic:

```text
internship_saved
AND match_score >= 70
→ qualified_internship_saved
```

`qualified_internship_saved` ở đây có thể được tính từ event và property thay vì bắt buộc phải tạo thêm một event riêng.

---

### Event 4 — `internship_unsaved`

| Trường                         | Nội dung                                                                                                                      |
| -------------------------------- | ------------------------------------------------------------------------------------------------------------------------------ |
| **Tên event**             | `internship_unsaved`                                                                                                         |
| **Ý nghĩa**              | Sinh viên đã thực sự xóa một internship khỏi shortlist sau khi internship đó đang ở trạng thái saved.            |
| **Thời điểm ghi nhận** | Ghi sau khi backend cập nhật thành công trạng thái từ saved sang unsaved. Không ghi chỉ vì user click nút bỏ lưu. |
| **Metric sử dụng**       | Save Reversal Rate — đặc biệt kiểm tra internship bị unsave trong vòng 24 giờ sau`internship_saved`.                 |

Ví dụ:

```text
10:00 01/09
internship_saved

        ↓

15:00 01/09
internship_unsaved
```

Khoảng cách:

```text
5 giờ < 24 giờ
```

Do đó được tính vào Save Reversal Rate.

---

### Event 5 — `saved_internship_revisited`

| Trường                         | Nội dung                                                                                                                                                                                                 |
| -------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Tên event**             | `saved_internship_revisited`                                                                                                                                                                            |
| **Ý nghĩa**              | Sinh viên đã quay lại xem chi tiết một internship đã được lưu trước đó trong shortlist. Đây là tín hiệu cho thấy saved opportunity tiếp tục tạo value sau Core Action ban đầu. |
| **Thời điểm ghi nhận** | Chỉ ghi khi trang/thông tin chi tiết của một internship đang ở trạng thái saved được hiển thị thành công cho chính user đã lưu nó trước đó.                                      |
| **Metric sử dụng**       | Saved Opportunity Follow-through Rate — engagement depth.                                                                                                                                                |

Ví dụ:

```text
internship_saved
        ↓
Shortlist
        ↓
User quay lại
        ↓
saved_internship_revisited
```

cho tín hiệu mạnh hơn:

```text
Save xong rồi bỏ đó
```

---

## 3. Mapping Event → Metric

| Event                          | Activation | Engagement | Retention | NSM | Leading | Counter |
| ------------------------------ | ---------: | ---------: | --------: | --: | ------: | ------: |
| `internship_search_started`  |         ✅ |            |           |     |      ✅ |         |
| `recommendation_displayed`   |            |            |           |     |      ✅ |      ✅ |
| `internship_saved`           |         ✅ |         ✅ |        ✅ |  ✅ |      ✅ |         |
| `internship_unsaved`         |            |            |           |     |         |      ✅ |
| `saved_internship_revisited` |            |         ✅ |           |     |         |         |

Tất cả các event được tracking đều map tới ít nhất một metric đã định nghĩa ở Phase 3.

Không có event nào được thêm chỉ để track click hoặc vanity activity.

---

# 4. Acceptance Criteria

## AC1 — `internship_saved` chỉ ghi khi Save thực sự hoàn tất

> **Với mỗi cặp `user_id` và `internship_id`, hệ thống chỉ ghi `internship_saved` khi trạng thái của internship chuyển thành công từ `not_saved` sang `saved` trong persistent storage. Việc click nút Save nhưng request thất bại không được tạo event.**

Ví dụ đúng:

```text
User click Save
        ↓
API request
        ↓
Database update SUCCESS
        ↓
internship_saved
```

Ví dụ sai:

```text
User click Save
        ↓
internship_saved   ← SAI
        ↓
API request failed
```

---

## AC2 — Reload không tạo event Save trùng

> **Sau khi một cặp `user_id` và `internship_id` đã ở trạng thái saved, reload trang, render lại component hoặc retry request không được tạo thêm `internship_saved` nếu không có một state transition mới từ `not_saved` sang `saved`.**

Ví dụ:

```text
10:00
not_saved → saved
→ internship_saved       ✅

10:01
reload page
saved → saved
→ không tạo event        ✅

10:02
reload page
saved → saved
→ không tạo event        ✅
```

---

## AC3 — Retry request phải idempotent

> **Nếu client retry cùng một thao tác Save do timeout hoặc mất kết nối, backend phải đảm bảo một lần chuyển trạng thái chỉ tạo tối đa một `internship_saved`.**

Ví dụ:

```text
Request #1
Save internship 123
        ↓
Database SUCCESS
        ↓
Response timeout

Client retry

Request #2
Save internship 123
```

Kết quả phải là:

```text
Database:
saved = true

Tracking:
internship_saved = 1 event
```

không phải:

```text
internship_saved = 2 events
```

---

## AC4 — `recommendation_displayed` chỉ tính kết quả user thực sự được thấy

> **`recommendation_displayed` chỉ được ghi khi internship recommendation thực sự được hiển thị cho user. Recommendation chỉ được model/backend sinh ra nhưng không được render cho user không được tính vào Qualified Recommendation Rate.**

Điều này tránh trường hợp dashboard báo hệ thống tạo rất nhiều recommendation chất lượng nhưng user thực tế chưa bao giờ được nhìn thấy chúng.

---

# 5. Tracking Flow tổng thể

```text
USER BẮT ĐẦU TÌM INTERNSHIP
        │
        ▼
internship_search_started
        │
        ▼
Hệ thống tìm / matching
        │
        ▼
recommendation_displayed
        │
        │ match_score
        ▼
User đánh giá internship
        │
        ▼
Save request
        │
        ▼
Backend lưu thành công?
       / \
     NO   YES
     │     │
     │     ▼
     │ internship_saved
     │     │
     │     ▼
     │   SHORTLIST
     │     │
     │     ├───────────────┐
     │     │               │
     │     ▼               ▼
     │ User xem lại     User bỏ lưu
     │     │               │
     │     ▼               ▼
     │ saved_internship  internship_unsaved
     │ _revisited
     │
     ▼
Không tạo saved event
```

---

# 6. Event → Product Loop → Metric

```text
NATURAL TRIGGER
Sinh viên cần tìm internship
        │
        ▼
internship_search_started
        │
        ▼
recommendation_displayed
        │
        ▼
CORE ACTION
internship_saved
        │
        ▼
IMMEDIATE VALUE
Có một cơ hội phù hợp trong shortlist
        │
        ▼
SAVED STATE
Shortlist được giữ lại
        │
        ▼
NEXT NATURAL TRIGGER
User vẫn cần hoàn thiện quá trình tìm internship
        │
        ▼
saved_internship_revisited
hoặc search tiếp
        │
        ▼
internship_saved tiếp theo
        │
        ▼
REPEAT VALUE
Shortlist chất lượng hơn
```

---

# 7. GATE 4 — Loop nối metric, event nối loop

**Kết quả: PASS**

### Product Loop

Loop có ít nhất hai chu kỳ:

```text
Trigger
→ Core Action
→ Value
→ Saved State
→ Next Trigger
→ Core Action
→ Repeat Value
```

**PASS**

### Loop type

```text
Project Loop
```

Phù hợp với Nature đã xác định ở Phase 2.

**PASS**

### Metric Hypothesis

Metric hypothesis trỏ trực tiếp tới:

```text
Weekly Students with ≥ 2 Qualified Internship Saves
```

là North Star Metric của Phase 3.

**PASS**

### Tracking

Có 5 core events:

```text
internship_search_started
recommendation_displayed
internship_saved
internship_unsaved
saved_internship_revisited
```

Tất cả đều map được tới ít nhất một metric trong Phase 3.

**PASS**

### Acceptance Criteria

Đã xử lý hai lỗi tracking quan trọng nhất:

```text
Event chỉ bắn sau khi action hoàn tất
```

và:

```text
Reload / retry không tạo duplicate event
```

**PASS**

---

## Kết luận Phase 4

```text
CORE JOB
Tìm được internship phù hợp
        │
        ▼
CORE ACTION
internship_saved
        │
        ▼
NATURAL CADENCE
Weekly / Project-based
        │
        ▼
METRIC SYSTEM
Activation + Engagement + NSM + Retention
        │
        ▼
PRODUCT LOOP
Search → Save → Shortlist → Return → Save
        │
        ▼
TRACKING
Events phản ánh hành vi thực sự đã xảy ra
```

Product Loop và Tracking Plan hiện đã nối trực tiếp từ **core job → core action → metric → event**, thay vì bắt đầu từ các thao tác giao diện hoặc vanity metrics.

## 06 — Tracking 

### Core Events

| Tên event                     | Ý nghĩa                                                  | Thời điểm ghi nhận                                               | Metric sử dụng                                               |
| ------------------------------ | ---------------------------------------------------------- | -------------------------------------------------------------------- | -------------------------------------------------------------- |
| `internship_search_started`  | Sinh viên bắt đầu tìm internship                      | Khi search/recommendation hợp lệ bắt đầu                        | Activation Rate, Search-to-Save Conversion, Time to First Save |
| `recommendation_displayed`   | Internship recommendation đã được hiển thị cho user | Khi kết quả thực sự render cho user                              | Qualified Recommendation Rate, Low-quality Recommendation Rate |
| `internship_saved`           | Sinh viên lưu thành công internship vào shortlist     | Sau khi backend lưu thành công trạng thái`not_saved → saved` | Activation, Weekly Save Frequency, NSM, Retention              |
| `internship_unsaved`         | Sinh viên bỏ một internship khỏi shortlist             | Sau khi backend lưu thành công trạng thái`saved → unsaved`   | Save Reversal Rate                                             |
| `saved_internship_revisited` | Sinh viên quay lại xem internship đã lưu              | Khi chi tiết internship đã lưu được hiển thị                | Saved Opportunity Follow-through Rate                          |

### Properties chính

`internship_saved` và `recommendation_displayed` cần tối thiểu:

```text
user_id
internship_id
match_score
timestamp
```

Qualified internship:

```text
internship_saved
AND match_score >= 70
```

### Acceptance Criteria

**AC1 — Chỉ ghi event khi action hoàn tất**

> `internship_saved` chỉ được ghi khi backend lưu thành công internship vào shortlist. Click Save nhưng request thất bại không được tạo event.

**AC2 — Không ghi trùng**

> Reload, render lại hoặc retry request không được tạo thêm `internship_saved` nếu internship đã ở trạng thái saved.

**AC3 — Retry phải idempotent**

> Một lần chuyển trạng thái `not_saved → saved` chỉ được tạo tối đa một `internship_saved`.

### Event → Metric

| Event                          | Metric                                         |
| ------------------------------ | ---------------------------------------------- |
| `internship_search_started`  | Activation, Search-to-Save, Time to First Save |
| `recommendation_displayed`   | Recommendation quality                         |
| `internship_saved`           | Activation, Engagement, NSM, Retention         |
| `internship_unsaved`         | Counter-metric                                 |
| `saved_internship_revisited` | Engagement depth                               |

## 07 — Tự soi lỗi & nộp

| Tiêu chí tự kiểm                                    | Kết quả |
| ------------------------------------------------------- | --------- |
| Core action không phải thao tác UI/output hệ thống | ✅ Đạt  |
| Activation không phải login/onboarding                | ✅ Đạt  |
| Frequency phù hợp nhu cầu thực tế                  | ✅ Đạt  |
| Loop có reason to return ngoài notification           | ✅ Đạt  |
| Retention window khớp cadence weekly                   | ✅ Đạt  |
| Mọi event đều map về metric                         | ✅ Đạt  |
| Mọi metric đều có event để tính                  | ✅ Đạt  |

### Revision rationale

Không cần thay đổi lớn.

Giữ nguyên:

* **Core Action:** `internship_saved`
* **Nature:** Project-based
* **Cadence:** Weekly
* **Persona:** Sinh viên
* **Use case:** Tìm và lựa chọn internship phù hợp

Mặc dù Internova có cả giảng viên, lab này chỉ tập trung vào một persona là sinh viên để metric không bị trộn giữa hai user journey khác nhau.

## 07 — Revision

| Tiêu chí tự kiểm                                    | Kết quả |
| ------------------------------------------------------- | --------- |
| Core action không phải thao tác UI/output hệ thống | ✅ Đạt  |
| Activation không phải login/onboarding                | ✅ Đạt  |
| Frequency phù hợp nhu cầu thực tế                  | ✅ Đạt  |
| Loop có reason to return ngoài notification           | ✅ Đạt  |
| Retention window khớp cadence weekly                   | ✅ Đạt  |
| Mọi event đều map về metric                         | ✅ Đạt  |
| Mọi metric đều có event để tính                  | ✅ Đạt  |

### Revision rationale

Không cần thay đổi lớn.

Giữ nguyên:

* **Core Action:** `internship_saved`
* **Nature:** Project-based
* **Cadence:** Weekly
* **Persona:** Sinh viên
* **Use case:** Tìm và lựa chọn internship phù hợp

Mặc dù Internova có cả giảng viên, lab này chỉ tập trung vào một persona là sinh viên để metric không bị trộn giữa hai user journey khác nhau.

**GATE 5: PASS ✅**
