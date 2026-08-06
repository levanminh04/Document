# TÀI LIỆU XƯƠNG SỐNG THIẾT KẾ KIẾN TRÚC — FlashTicket

> **Phiên bản:** 1.0
> **Ngày:** 2026-08-06
> **Trạng thái:** Bản nháp đang hiệu lực — chưa qua cổng chốt (bước 13)
> **Phạm vi:** Thiết kế kiến trúc hệ thống, phục vụ đồng thời đồ án tốt nghiệp PTIT 2026

---

## 0. CÁCH DÙNG TÀI LIỆU NÀY

### 0.1 Tài liệu này LÀ gì

- Nguồn sự thật duy nhất cho mọi quyết định kiến trúc
- Đầu vào trực tiếp cho chương "Thiết kế hệ thống" của báo cáo
- Danh sách thí nghiệm của luận văn (mục 10 — QAS)

### 0.2 Tài liệu này KHÔNG phải gì

- **Không phải chân lý.** Nhiều kết luận dựa trên ước lượng chưa đo, và trên phán đoán của một người. Mục 14 liệt kê đầy đủ chỗ yếu.
- Không phải tài liệu API, không phải hướng dẫn triển khai.

### 0.3 Quy ước

| Ký hiệu | Nghĩa |
|---|---|
| ✅ | Đã hoàn tất, đã kiểm chứng chéo |
| 🟡 | Có bản nháp, cần kiểm chứng lại |
| ❌ | Chưa làm |
| ⚠️ **Tự phản biện** | Khối chỉ ra lỗ hổng của chính lập luận vừa nêu |
| 🔥 | Hot spot — quyết định nghiệp vụ chưa chốt |

### 0.4 Nguyên tắc sửa đổi

Mọi thay đổi với mục 3 (chính sách), 7 (bất biến), 11 (service) **bắt buộc** kèm một ADR mới trong `docs/adr/`. Các mục khác sửa trực tiếp, ghi vào changelog mục 18.

---

## 1. TRỤC CHÍNH — CHUỖI TRUY VẾT

Toàn bộ tài liệu tổ chức quanh một chuỗi khép kín:

```
①  CHÍNH SÁCH NGHIỆP VỤ          ← CHỦ QUAN. Phải khai báo, không được giấu.
         ↓
②  BẤT BIẾN + mức nhất quán       ← nguyên tử / nhất quán cuối cùng
         ↓
③  AGGREGATE                      ← ranh giới giao dịch — RÀNG BUỘC CỨNG
         ↓    + Bounded Context + 8 lực + mô hình tải
④  SERVICE                        ← ranh giới triển khai
         ↓
⑤  CẠNH vắt ngang                 ← đếm được = số cầu phải xây
         ↓
⑥  SAGA + bù trừ + idempotency
         ↓
⑦  CHẾ ĐỘ LỖI
         ↓
⑧  QAS — kịch bản đo được
         ↓
⑨  BENCHMARK + JOB ĐỐI SOÁT
         │
         └──────→ quay lại xác nhận ①
```

**Quy tắc vàng:** mọi quyết định phải truy ngược được lên một chính sách ở ①, và truy xuôi xuống được một phép đo ở ⑨. Cái gì không truy được cả hai chiều thì hoặc thừa, hoặc đang giấu một giả định.

### 1.1 Vì sao chọn trục này

Vì artifact thiết kế **đồng thời là** artifact nghiên cứu:

| Bước | Vai trò thiết kế | Vai trò luận văn |
|---|---|---|
| ② Bất biến | Quyết định ranh giới | Trọng tài xác minh benchmark |
| ⑤ Cạnh | Đếm saga phải xây | Chỉ số coupling định lượng |
| ⑦ Chế độ lỗi | Nhánh code phải viết | Kịch bản chaos test |
| ⑧ QAS | Tiêu chí nghiệm thu | Thí nghiệm của luận văn |

> ⚠️ **Tự phản biện mục 1**
>
> **Lỗ hổng 1 — Trục này giả định chuỗi nhân quả một chiều, nhưng thực tế có vòng lặp.** Bước ③④ (Aggregate ↔ Bounded Context) tinh chỉnh lẫn nhau; bước ⑨ có thể buộc sửa ①. Sơ đồ tuyến tính che mất điều đó. **Giảm nhẹ:** đã đánh dấu vòng lặp ở mục 15 (bước 6–7–8) và mũi tên hồi tiếp ⑨→①.
>
> **Lỗ hổng 2 — "Truy vết được" không đảm bảo "đúng".** Một chuỗi truy vết hoàn hảo xuất phát từ một chính sách sai vẫn cho ra kiến trúc sai. Trục này bảo đảm *tính nhất quán nội tại*, không bảo đảm *tính đúng đắn với thực tế*. Cách duy nhất kiểm chứng ① là đối chiếu với nghiệp vụ thật và với các nền tảng đang vận hành.
>
> **Lỗ hổng 3 — Việc artifact dùng chung cho hai mục đích có mặt trái.** Nếu bảng bất biến vừa là thiết kế vừa là tiêu chí chấm điểm, có động cơ ngầm viết bất biến sao cho dễ đạt. Cần ý thức tách bạch: bất biến viết theo nghiệp vụ, không viết theo cái mình đo được.

---

## 2. BƯỚC 0 — PHẠM VI VÀ NGÀY ĐÓNG BĂNG

### 2.1 Trong phạm vi

Bán vé sự kiện có ghế đánh số và vé đứng · giữ chỗ có thời hạn · thanh toán qua VNPay · phát hành vé QR · check-in tại cổng (có chế độ offline) · hoàn tiền một đơn · kiểm duyệt sự kiện · sổ cái đối soát chỉ đọc · phòng chờ (giai đoạn sau).

### 2.2 Ngoài phạm vi — có lý do

| Bỏ | Lý do |
|---|---|
| Chuyển nhượng / bán lại vé | Nghiệp vụ thương mại, không liên quan trục nghiên cứu |
| Định giá động, vé theo mùa, đa tiền tệ, tích điểm | Như trên |
| Chi tiền thật cho nhà tổ chức (giải ngân) | VNPay sandbox không hỗ trợ; chỉ làm sổ cái |
| Hóa đơn VAT | Yêu cầu pháp lý, phạm vi rất lớn, không đóng góp nghiên cứu |
| Hoàn tiền một phần, chargeback, tranh chấp | Tần suất thấp, chi phí cài đặt cao |
| Hủy sự kiện + hoàn tiền hàng loạt | Ứng viên cắt đầu tiên nếu chậm tiến độ |

### 2.3 Ngày đóng băng thiết kế

> **🔥 CHƯA ĐIỀN — phải chốt trước khi làm gì tiếp.**
>
> Sau ngày này, mọi phát hiện mới đi vào mục "Hướng phát triển" của báo cáo, **không** đi vào phạm vi thực thi. Không có ngày này thì phương pháp sẽ tiếp tục sinh ra phát hiện mới vô hạn.

> ⚠️ **Tự phản biện mục 2**
>
> Danh sách "ngoài phạm vi" được lập **sau khi** đã chạy khám phá nghiệp vụ, nên nó chỉ chứa những thứ đã nghĩ ra. Những thứ chưa nghĩ ra thì không nằm trong cả hai danh sách — chúng sẽ xuất hiện sau và tạo áp lực mở rộng. Ngày đóng băng là cơ chế duy nhất chống lại điều này.

---

## 3. CHÍNH SÁCH NGHIỆP VỤ (①) — CÁC LỰA CHỌN CHỦ QUAN

**Đây là mục quan trọng nhất tài liệu.** Mọi thứ phía sau suy ra từ đây. Các lựa chọn này **không phải chân lý kỹ thuật** — chúng là quyết định kinh doanh, và phải được khai báo như vậy.

| # | Chính sách | Lựa chọn | Phương án bị loại | Vì sao chọn |
|---|---|---|---|---|
| **P1** | Xử lý bán vượt vé | **Ngăn chặn tuyệt đối** | (a) Phát hiện + đền bù<br>(b) Cố tình bán vượt (như hàng không) | Ghế đánh số không thể đền bù — không thể mời khán giả đã ngồi rời chỗ. Thiệt hại thương hiệu vượt xa lợi ích lấp chỗ trống |
| **P2** | Giữ chỗ hết hạn | **Tự động nhả, TTL 10 phút** | Giữ vô hạn tới khi user bỏ | Cân bằng giữa thời gian thanh toán và tỉ lệ quay vòng ghế |
| **P3** | Tiền về sau khi đơn hết hạn | **Tự động hoàn tiền** | Giữ tiền, cấp vé bù | Không thể cấp vé vì ghế đã bán cho người khác |
| **P4** | Phát hành vé lỗi sau khi thu tiền | **Can thiệp thủ công, KHÔNG tự hoàn** | Tự động hoàn tiền | Có thể đã phát hành một phần; tự hoàn tạo ra vừa có vé vừa được hoàn tiền |
| **P5** | Check-in offline trùng lặp | **Phát hiện khi đồng bộ, KHÔNG ngăn** | Chặn check-in khi mất mạng | Không ngăn được về mặt lý thuyết (phân hoạch mạng). Chặn thì cổng tê liệt khi rớt mạng |
| **P6** | Sửa sơ đồ sau khi mở bán | **Đóng băng cấu trúc khi publish** | Cho sửa, đồng bộ ngược | Biến bất biến vắt ngang service thành quy tắc cục bộ — rẻ hơn nhiều |
| **P7** | Giới hạn vé mỗi người | **Có, theo sự kiện** | Không giới hạn | Chống đầu cơ — chuẩn mực ngành |
| **P8** | Kiểm duyệt sự kiện | **Bắt buộc duyệt trước khi mở bán** | Tự động publish | Chống nội dung lừa đảo — chuẩn mực ngành |
| **P9** | Chi trả cho nhà tổ chức | **Chỉ tính toán + báo cáo, chi thủ công** | Tự động giải ngân | Ngoài phạm vi kỹ thuật của đồ án |

### 3.1 P1 là gốc của toàn bộ luận văn

Cần nói rõ vì đây là mắt xích quan trọng nhất:

```
P1 = "ngăn chặn tuyệt đối"
   → A1 phải NGUYÊN TỬ
     → Inventory tách khỏi Order ⇒ mất transaction ACID cục bộ
       → bắt buộc dùng khóa phân tán + saga
         → sinh ra toàn bộ bài toán nghiên cứu
```

**Nếu chọn phương án (a) — phát hiện + đền bù — thì toàn bộ phần khó biến mất.** Không cần Redisson, không cần khóa hai tầng, không cần thứ tự khóa toàn cục.

Cách phát biểu đúng khi bảo vệ:

> *"Nhóm chọn chính sách ngăn chặn tuyệt đối vì với vé có ghế đánh số việc đền bù là không khả thi. Luận văn đo cái giá phải trả cho lựa chọn đó trong kiến trúc phân tán."*

**Không** phát biểu: *"vì bất biến quy định phải nguyên tử"* — đó là lập luận vòng tròn.

> ⚠️ **Tự phản biện mục 3**
>
> **Lỗ hổng 1 — Chín chính sách này do nhóm tự chọn, không qua khảo sát người dùng hay chuyên gia nghiệp vụ.** DDD chuẩn đòi hỏi làm việc với domain expert; ở đây không có. Rủi ro: một chính sách sai lệch so với thực tế ngành sẽ kéo theo cả kiến trúc sai. **Giảm nhẹ:** P1, P5, P7, P8 đối chiếu được với hành vi quan sát được của các nền tảng bán vé lớn. P2, P3, P4, P6, P9 là suy luận nội bộ, rủi ro cao hơn.
>
> **Lỗ hổng 2 — P1 có thể được đo cả hai phương án, nhưng tài liệu đang mặc định chỉ làm một.** Nếu thời gian cho phép, cài cả (a) và (b) sau một công tắc cấu hình sẽ cho ra kết quả mạnh nhất của cả luận văn: *"đây là cái giá chính xác của việc chọn ngăn chặn thay vì đền bù"*. Hiện chưa đưa vào kế hoạch — đây là cơ hội bị bỏ lỡ, cần cân nhắc.
>
> **Lỗ hổng 3 — P5 là giới hạn lý thuyết, nhưng chính sách xử lý xung đột thì chưa chốt** (🔥 mục 5.3). Chưa chốt thì không code được.

---

## 4. DOMAIN EVENTS (①) — TRẠNG THÁI

**~85 sự kiện**, chia 12 pha, đầy đủ ở phụ lục A (chưa tách file — hiện nằm trong lịch sử thiết kế).

| Pha | Số sự kiện | Pivotal |
|---|---|---|
| 1. Định danh & onboarding | 9 | |
| 2. Soạn sự kiện | 14 | |
| 3. Kiểm duyệt | 3 | |
| **⭐ Sự kiện đã được xuất bản** | | **Pivotal 1** |
| 4. Xuất bản (hệ thống) | 7 | |
| 5. Duyệt & khám phá | 3 | |
| 6. Hàng chờ | 4 | |
| 7. Mua vé | 20 | |
| 8. Sau khi mua | 9 | |
| 9. Thay đổi vòng đời sự kiện | 6 | |
| **⭐ Sự kiện đã diễn ra** | | **Pivotal 2** |
| 10. Check-in | 12 | |
| 11. Đối soát | 7 | |
| 12. Vận hành & toàn vẹn | 3 | |

**Kiểm chứng chéo:** hai Pivotal Event chia trục thời gian thành ba giai đoạn, và ranh giới đó **trùng khớp** với Bounded Context ở mục 5 (Catalog trước Pivotal 1 · Inventory/Ordering/Payment giữa hai mốc · Ticketing từ Pivotal 2 · Settlement sau đó).

> ⚠️ **Tự phản biện mục 4**
>
> **Lỗ hổng nghiêm trọng:** danh sách này mới qua **Chaotic Exploration** (bước 1). Chưa chạy **Enforce the Timeline** (bước 2) và **Reverse Narrative** (bước 3) — hai bước mà theo phương pháp chuẩn mới là nơi tính đầy đủ nổi lên.
>
> Bằng chứng cho thấy danh sách hiện tại **chắc chắn còn thiếu**: một lượt reverse narrative thử nghiệm trên nhánh check-in đã lòi ra ngay 2 sự kiện thiếu (*"Tài khoản nhân viên soát vé đã được tạo"*, *"Nhân viên đã được phân công cho sự kiện"*) — ảnh hưởng trực tiếp tới app mobile. Ước tính còn **10–20 sự kiện** chưa phát hiện, tập trung ở khâu chuẩn bị và phân quyền.
>
> **Việc bắt buộc:** chạy bước 2–3 trong khung 3 ngày, chỉ trên đường tới hạn (đặt vé / thanh toán / check-in).
>
> **Cảnh báo về sự tự tin:** lần trước danh sách "đầy đủ" 35 sự kiện hóa ra thiếu **cả một Bounded Context** (đối soát). Không nên tin rằng lần này đã đủ.

---

## 5. BOUNDED CONTEXT (③)

Phép thử: **một từ mang nhiều nghĩa → nhiều context.**

| Context | "Seat" | "Ticket" | "Price" | Ngôn ngữ riêng |
|---|---|---|---|---|
| **Catalog** | hình học (hàng, số, toạ độ) | định nghĩa hạng vé | giá niêm yết | venue, layout, sector, organizer |
| **Inventory** | đơn vị khả dụng (còn/giữ/bán) | — | — | hold, capacity, TTL |
| **Ordering** | dòng hàng đã chọn | — | giá đã chụp | cart, order, promo redemption |
| **Payment** | — | — | số tiền giao dịch | transaction, refund, gateway, IPN |
| **Ticketing** | — | chứng từ có QR | — | check-in, attendee, gate, scan |
| **Settlement** | — | — | doanh thu, hoa hồng | kỳ đối soát, giữ lại, chi trả |
| **Notification** | — | — | — | template, channel, recipient |
| **Identity** | — | — | — | user, organizer, role |

"Seat" mang **3 nghĩa**, "Price" mang **3 nghĩa**, "Ticket" mang **2 nghĩa** → tám context này là ranh giới ngôn ngữ thật.

### 5.3 Hot spots chưa chốt

| 🔥 | Câu hỏi | Ảnh hưởng |
|---|---|---|
| H1 | Chính sách hoàn tiền do nền tảng áp đặt hay organizer tự đặt trong khung? | P3, mô hình Event |
| H2 | Xung đột check-in offline: ưu tiên đồng hồ thiết bị hay thứ tự đồng bộ? | P5, không code được nếu chưa chốt |
| H3 | Tỉ lệ giữ lại phòng hoàn tiền và mốc mở kỳ đối soát (T+mấy ngày)? | P9, Settlement |

> ⚠️ **Tự phản biện mục 5**
>
> **Lỗ hổng 1 — Phép thử đa nghĩa được áp bởi cùng người vẽ ra bảng.** Nếu vô thức muốn 8 context, sẽ vô thức tìm ra 8 chỗ đa nghĩa. Kiểm chứng thật phải do người khác chạy độc lập.
>
> **Lỗ hổng 2 — "Trùng khớp với Pivotal Events" (mục 4) yếu hơn vẻ ngoài.** Cả hai đều do một người dựng, trên cùng hiểu biết. Đây là *kiểm tra chéo bằng lăng kính khác*, **không phải** *xác nhận độc lập*. Phát biểu đúng: "một khung, ba lăng kính, cùng tác giả".

---

## 6. AGGREGATE (③)

Định nghĩa dùng ở đây (Evans, ch.6): cụm Entity + Value Object được đối xử như **một đơn vị khi thay đổi dữ liệu**; có đúng một **Root**; chỉ Root được tham chiếu từ ngoài; **bất biến phải đúng tại lúc commit**.

Bốn quy tắc Vernon: mô hình hóa bất biến **thật** · thiết kế **nhỏ** · tham chiếu aggregate khác **bằng ID** · ngoài ranh giới dùng **nhất quán cuối cùng**.

| Aggregate | Root | Bên trong | Bất biến | Bảng | Service |
|---|---|---|---|---|---|
| Event | Event | images, categories | F1, F3 | `events`, `event_images` | event |
| EventLayout | Layout | Sector | F4 | `event_layouts`, `event_sectors` | event |
| TicketType | TicketType | — | giá, tên | `ticket_types` | event |
| Promotion | Promotion | điều kiện | định nghĩa | `promotions` | event |
| **SeatInventory** | trạng thái 1 ghế | — | A2–A5 | `event_seat_inventory` | **inventory** |
| **TicketTypeInventory** | bộ đếm | — | A1 (chế độ GA) | counter | **inventory** |
| Hold | Hold | seat refs | A2, A3 | `reservations` | inventory |
| Order | Order | OrderItem, OrderItemSeat | B1, B2, B4 | `orders`, `order_items` | order |
| PromoRedemption | bộ đếm/promo | — | E1, E2 | `promotion_usages` | order |
| Transaction | Transaction | **Refund** | C2, C3, C5 | `transactions`, `refunds` | payment |
| Ticket | Ticket | — | D1, D3, D4 | `tickets` | ticket |
| Settlement | kỳ đối soát | dòng doanh thu | S1, S2 | *(chưa có)* | payment |

### 6.1 Hai quyết định aggregate quan trọng

**(a) `event_seats` không thuộc aggregate nào.** Nếu đặt trong EventLayout thì aggregate chứa ~5.000 đối tượng — vi phạm quy tắc 2 của Vernon. Nhờ chính sách **P6 (đóng băng cấu trúc)**, sau khi publish nó thành **dữ liệu tham chiếu bất biến**: không thay đổi ⇒ không có bất biến cần bảo vệ ⇒ không cần aggregate.

**(b) Với ghế đánh số, A1 được thỏa mãn tự động nhờ A2.** Nếu mỗi ghế chỉ bán một lần thì không thể bán quá số ghế tồn tại — vì số ghế **chính là** capacity. Do đó aggregate là **một ghế**, không phải cả sector ⇒ tranh chấp phân mảnh tự nhiên thay vì khóa nguyên sector.

Điều này giải thích vì sao thiết kế khóa hiện tại trong code là đúng: `lock:seat:{eventId}:{seatId}` và `lock:tickettype:{id}` chính là **hai aggregate root cho hai chế độ bán**.

**(c) Sai lệch có chủ đích — giữ nhiều ghế trong một transaction.** User chọn 3 ghế = 3 aggregate bị sửa trong một transaction, vi phạm quy tắc "một aggregate mỗi transaction". Chấp nhận vì cả 3 cùng service, cùng database. Đây là lý do bắt buộc phải có **thứ tự khóa toàn cục** (sắp theo UUID) để tránh deadlock — đúng như `acquireGlobalLocks` đang làm. **Phải ghi ADR.**

> ⚠️ **Tự phản biện mục 6**
>
> **Lỗ hổng 1 — Danh sách này suy từ BẤT BIẾN, không suy từ HÀNH VI.** Event Storming xác định aggregate là "cái nhận command và quyết định". Cách làm ở đây đi tắt. Rủi ro: bỏ sót aggregate chỉ lộ ra qua hành vi (ví dụ một aggregate điều phối nào đó chưa nhận ra). **Bắt buộc:** chạy bước 5–6 rồi đối chiếu.
>
> **Lỗ hổng 2 — Chưa làm bước 7 (Entity / Value Object).** Đây là rủi ro **schema**, không chỉ rủi ro mô hình: mô hình nhầm một Value Object thành Entity sẽ sinh ra một bảng có khóa chính không nên tồn tại, và sửa sau khi có dữ liệu là rất đắt. **Giảm nhẹ:** làm bước 7 cho **Inventory và Order** (hai chỗ schema đắt nhất), chấp nhận rủi ro ở các aggregate ngoại vi.
>
> **Lỗ hổng 3 — Aggregate Settlement chưa có bảng, chưa có bất biến chi tiết.** Mới là ý tưởng, chưa phải thiết kế.

---

## 7. BẤT BIẾN (②) — CÓ KHAI BÁO CHÍNH SÁCH

Cột **"Vì sao nguyên tử"** là bắt buộc: nó ngăn lập luận vòng tròn *"nguyên tử vì bất biến quy định thế"*.

### A. Trạng thái ghế / tồn kho

| # | Bất biến | Mức | Chủ sở hữu | Vì sao |
|---|---|---|---|---|
| A1 | bán + giữ ≤ capacity | Nguyên tử | Inventory | **P1** — ngăn chặn tuyệt đối |
| A2 | 1 ghế ↔ 1 hold/order đang hoạt động | Nguyên tử | Inventory | **P1** |
| A3 | Hold hết hạn → ghế về AVAILABLE | Nguyên tử + hẹn giờ | Inventory | **P2** |
| A4 | Ghế nhả về đúng pool ticket type gốc | Nguyên tử | Inventory | Sai → tồn kho lệch âm thầm |
| A5 | Nhả ghế idempotent | Nguyên tử | Inventory | Bù trừ saga chạy lại là bình thường |
| A6 | Bộ đếm và trạng thái từng ghế không mâu thuẫn | Nguyên tử | Inventory | Hai nguồn thẩm quyền = bug không debug được |

**Quy tắc A6:** mỗi chế độ **một** nguồn sự thật. Ghế đánh số → trạng thái từng ghế; GA → bộ đếm. **Không bao giờ cả hai.**

### B. Đơn hàng

| # | Bất biến | Mức | Chủ | Vì sao |
|---|---|---|---|---|
| B1 | Tổng đơn = tổng dòng hàng sau giảm giá | Nguyên tử | Order | Sổ sách phải cân |
| B2 | Giá là giá **chụp lúc đặt** | Nguyên tử | Order | Organizer đổi giá không được ảnh hưởng đơn cũ |
| B3 | Đơn chỉ chứa ghế nó đang giữ hold | **Cuối cùng + saga** | Order | **CẠNH** — deps {Order, Inventory} |
| B4 | Đơn hết hạn không được chuyển PAID | Nguyên tử | Order | **P2, P3** |
| B5 | ≤ N vé/user/sự kiện | Nguyên tử | Order | **P7** — chống đầu cơ |

### C. Thanh toán

| # | Bất biến | Mức | Chủ | Vì sao |
|---|---|---|---|---|
| C1 | 1 giao dịch thành công ↔ đúng 1 đơn PAID | **Cuối cùng + saga** | Payment | **CẠNH** — deps {Payment, Order} |
| C2 | Tổng hoàn ≤ đã thu | Nguyên tử | Payment | Không được hoàn quá số tiền nhận |
| C3 | Số tiền khớp tổng đơn lúc khởi tạo | Nguyên tử | Payment | Chống thao túng số tiền |
| C4 | Không có đơn PAID thiếu giao dịch | **Đối soát** | — | **CẠNH** — vé miễn phí là lỗ hổng bảo mật |
| C5 | Callback lặp chỉ ghi nhận 1 lần | Nguyên tử | Payment | VNPay retry là hành vi bình thường |

### D. Vé & check-in

| # | Bất biến | Mức | Chủ | Vì sao |
|---|---|---|---|---|
| D1 | 1 vé check-in tối đa 1 lần | Nguyên tử (online) | Ticket | Chống dùng lại vé |
| D2 | Đơn PAID → đúng N vé | **Cuối cùng + đối soát** | Ticket | **CẠNH** — deps {Ticket, Order} |
| D3 | Đúng sự kiện, đúng khung giờ | Nguyên tử | Ticket | |
| D4 | QR không giả mạo được | Nguyên tử (chữ ký) | Ticket | |
| D5 | Offline: **phát hiện**, không ngăn | Phát hiện | Ticket | **P5** — giới hạn lý thuyết |

### E. Khuyến mãi

| # | Bất biến | Mức | Chủ | Vì sao |
|---|---|---|---|---|
| E1 | Lượt dùng ≤ giới hạn tổng | Nguyên tử | Order | **Mã giới hạn lượt LÀ một dạng tồn kho** |
| E2 | Lượt dùng ≤ giới hạn theo user | Nguyên tử | Order | |
| E3 | Mã còn hiệu lực **tại thời điểm thanh toán** | Nguyên tử | Order | Không phải chỉ lúc áp vào giỏ |

### F. Sự kiện

| # | Bất biến | Mức | Chủ | Vì sao |
|---|---|---|---|---|
| F1 | Publish cần ≥1 ticket type + layout hợp lệ + **đã duyệt** | Nguyên tử | Event | **P8** |
| F2 | Không giảm capacity dưới số đã bán | **Né bằng P6** | Event | Đóng băng ⇒ không thành cạnh |
| F3 | Chỉ organizer sở hữu mới sửa được | Nguyên tử | Event | |
| F4 | Tổng capacity sector ≤ sức chứa venue | Nguyên tử | Event | |

### S. Đối soát *(mới, chưa chi tiết)*

| # | Bất biến | Mức | Vì sao |
|---|---|---|---|
| S1 | Chi trả ≤ thu − hoàn − hoa hồng | Đối soát | **P9** — sổ sách phải cân |
| S2 | Không chi trả trước khi hết hạn hoàn tiền | Nguyên tử | Tránh chi rồi phải đòi lại |

> ⚠️ **Tự phản biện mục 7**
>
> **Lỗ hổng 1 — Cột "vì sao" của A4, A5, A6, B1, C3 là lý do KỸ THUẬT, không phải chính sách nghiệp vụ.** Đúng ra chúng là hệ quả của P1 chứ không phải chính sách độc lập. Cách ghi hiện tại hơi lẫn hai loại. Không nghiêm trọng nhưng cần ý thức khi trình bày.
>
> **Lỗ hổng 2 — Danh sách này chỉ đầy đủ tương ứng với danh sách domain event ở mục 4, mà mục 4 tự nhận là còn thiếu 10–20 sự kiện.** Bất biến mới sẽ xuất hiện sau bước 2–3. Nhóm S là ví dụ: nó chỉ xuất hiện khi phát hiện Bounded Context đối soát.
>
> **Lỗ hổng 3 — Chưa có bất biến nào cho Identity/phân quyền** (ai được tạo tài khoản soát vé, ai được phân công cổng). Đây chính là lỗ hổng mà reverse narrative đã chỉ ra.

---

## 8. ĐỒ THỊ CẠNH (⑤) VÀ CHỈ SỐ ĐỊNH LƯỢNG

### 8.1 Định nghĩa

- `owner(I)` = aggregate mà trạng thái phải đổi để I được thỏa mãn
- `deps(I)` = tập aggregate phải **đọc hoặc khóa** để kiểm tra I
- `deps(I) ⊆ {owner(I)}` → **cục bộ**, miễn phí (một transaction ACID)
- `deps(I) ⊄ {owner(I)}` → **vắt ngang**, giá = 1 saga + bù trừ + idempotency + job đối soát

### 8.2 Đồ thị

```
        Event
          │ F2  (né được bằng P6)
      Inventory
          │ B3
        ORDER ──────── Payment
          │   C1, C4
          │ D2
        Ticket

     Notification   (0 cạnh)
     Settlement     (chưa phân tích đủ)
```

**4 cạnh, 3 cạnh thật** sau khi P6 loại bỏ F2.

**Hệ quả suy ra được, không phải ý kiến:**
1. Order có 3 cạnh — nhiều nhất ⇒ **Order là saga orchestrator**. Đặt ở đâu khác đều thêm chặng mạng thừa.
2. Notification 0 cạnh ⇒ tách miễn phí, không bao giờ được chặn ai.
3. Số cạnh = **ngân sách saga**.

### 8.3 Chỉ số định lượng cho phân rã

**Coupling** `C(D)` = số cạnh trong phân rã D.
**Heterogeneity** `H(D)` = với mỗi service, tỉ lệ RPS thao tác cao nhất / thấp nhất; lấy giá trị lớn nhất trên toàn hệ.

| Phương án | C (cạnh) | H (ước lượng) | Nhận xét |
|---|---|---|---|
| Monolith (1 service) | **0** | **~2500:1** | 25.000 RPS đọc chung chỗ với 10 RPS thanh toán |
| 4 service | 2 | ~500:1 | |
| **6 service (chọn)** | **3** | **~83:1** | Vẫn cao ở Inventory ⇒ lý do phải tách đường đọc (mục 9.2) |
| 10 service (chia nhỏ) | ~8 | thấp nhất | Chi phí saga tăng vọt, lợi ích cận biên nhỏ |

Vẽ C và H lên cùng đồ thị → chứng minh 6 service nằm ở **điểm gãy** bằng số thay vì bằng lời.

> ⚠️ **Tự phản biện mục 8**
>
> **Lỗ hổng 1 — H chưa có định nghĩa chặt và số liệu là ƯỚC LƯỢNG, chưa đo.** "83:1" tính từ bảng tải giả định ở mục 9, không phải từ đo thật. Trước khi đưa vào báo cáo phải đo lại bằng k6.
>
> **Lỗ hổng 2 — C bị monolith tối ưu hóa tầm thường** (luôn = 0). Chỉ số này chỉ có nghĩa khi đi cặp với H. Nếu chỉ trình bày C, kết luận sẽ là "monolith tốt nhất".
>
> **Lỗ hổng 3 — Cặp (C, H) là chỉ số tự đề xuất, chưa qua bình duyệt.** Cần neo vào **Service Cutter** (Gysel et al., ESOCC 2016) — công trình bình duyệt dùng tiêu chí ghép nối + phân cụm đồ thị — và trình bày (C,H) như một biến thể rút gọn, không phải phát minh mới.
>
> **Lỗ hổng 4 — Phương án "4 service" và "10 service" chưa được định nghĩa cụ thể**, nên số C của chúng chỉ là ước tính thô. Muốn đưa vào báo cáo phải định nghĩa rõ từng phương án chia thế nào.

---

## 9. MÔ HÌNH TẢI (④)

Kịch bản chuẩn: **50.000 người tranh 5.000 ghế, mở bán 12:00:00.**

| Thao tác | Đỉnh (60s đầu) | Loại | Tranh chấp | Trễ |
|---|---|---|---|---|
| **Theo dõi trạng thái ghế** | **~25.000 RPS** | Đọc | Không | Lỏng |
| Tải trang / sơ đồ | ~3.000 RPS | Đọc | Không | Lỏng |
| **Giữ ghế** | ~300 RPS | **Ghi** | **4:1** | **<1s** |
| Tạo đơn | ~80 RPS | Ghi | Thấp | <1s |
| Thanh toán + callback | **~10 RPS** | Ghi | Không | <3s |
| Phát hành vé | ~50 RPS dồn cục | Ghi | Không | — |
| Email | 5.000/15 phút | — | Không | — |
| Check-in | ~20 RPS | Ghi | Thấp | <500ms |

### 9.1 Ba kết luận kiến trúc

1. **Tải chủ đạo là ĐỌC**, gấp ~80 lần ghi. Toàn bộ thiết kế chống oversell giải quyết bài toán ghi — không tự động giải quyết bài toán đọc.
2. **Scale ngang KHÔNG giảm tranh chấp.** Thêm instance inventory không làm giảm số người giành cùng một ghế. Demo scale chỉ chứng minh chịu tải đọc và tải kết nối. *(Phát biểu trước đây trong lịch sử thiết kế là sai, đã sửa.)*
3. **Payment / Ticket / Notification tách KHÔNG vì tải** (~10 RPS) mà vì cô lập lỗi, bảo mật, lệch pha thời gian.

### 9.2 Lỗ hổng bắt buộc phải vá: đường đọc Inventory

25.000 RPS đọc đập vào database đang bị khóa liên tục sẽ giết hệ thống **bằng đọc**, trong khi bài toán thật là ghi.

| Mức | Cách làm | Đủ cho |
|---|---|---|
| 1 | Cache trạng thái ghế trong Redis | ~10k RPS |
| **2 (chọn)** | **Đẩy thay vì hỏi** — SSE phát `SeatStatusChangedEvent` | ~50k client, giảm ~90% request |
| 3 | Read model riêng (CQRS nhẹ) | Nếu cần hơn |

Codebase đã có `SeatStatusCacheListener` và `SeatStatusChangedEvent` — nền sẵn cho mức 2.

**Hệ quả cần ghi ADR:** với mô hình đẩy, user có thể thấy ghế trống rồi bấm và bị từ chối. Đây là **UI lạc quan có chủ đích**, không phải bug. Không ghi ADR thì sẽ có người "sửa" bằng cách khóa ghế lúc hiển thị và phá vỡ toàn bộ mô hình.

> ⚠️ **Tự phản biện mục 9**
>
> **Lỗ hổng 1 — Toàn bộ bảng là ƯỚC LƯỢNG dựa trên một kịch bản giả định.** Chưa có số đo thật, chưa có dữ liệu lịch sử. Con số 25.000 RPS xuất phát từ giả định "50k user polling mỗi 2 giây" — nếu client polling 5 giây thì còn 10.000. **Kết luận định tính (đọc >> ghi) vững; con số tuyệt đối thì không.**
>
> **Lỗ hổng 2 — Kịch bản 50.000 người tranh 5.000 ghế là tự đặt ra**, chưa đối chiếu với quy mô thật của thị trường sự kiện Việt Nam. Nếu quy mô thật nhỏ hơn nhiều thì cả lập luận về tải yếu đi.
>
> **Lỗ hổng 3 — Chưa tính tải của phòng chờ.** Nếu có admission control, hình dạng tải đổi hoàn toàn (queue hứng cú sốc, downstream phẳng). Bảng này mô tả trạng thái **không có** queue.

---

## 10. QUALITY ATTRIBUTE SCENARIOS (⑧)

Định dạng theo Bass, Clements, Kazman — *Software Architecture in Practice*. **Tám scenario này đồng thời là tám thí nghiệm của luận văn.**

| # | Kích thích | Môi trường | Thước đo |
|---|---|---|---|
| **QAS-1** | 20.000 người giành 5.000 ghế trong 60s | Mở bán | **oversell = 0** (xác minh bằng truy vấn invariant), p99 < 1s, lỗi < 1% |
| **QAS-2** | 50.000 client theo dõi trạng thái ghế | Mở bán | Lan truyền < 2s; đường ghi **không** suy giảm |
| **QAS-3** | VNPay gửi lặp 1 IPN 100 lần | Bất kỳ | Đúng 1 transaction, đúng 1 đơn PAID |
| **QAS-4** | Giết payment-service giữa luồng | Tải cao | Duyệt/chọn ghế vẫn 200; **0 đơn thất lạc**; phục hồi < 60s |
| **QAS-5** | Giết order-service giữa "đã trả tiền" và "đã phát vé" | Tải cao | Sau restart: mọi đơn PAID có vé < N phút; **0 saga kẹt** |
| **QAS-6** | 5.000 lượt quét ở 3 cổng / 30 phút, 50 lượt trùng | Ngày sự kiện, online | Mọi lượt trùng bị từ chối; p99 < 500ms |
| **QAS-7** | Thiết bị mất mạng 10 phút, quét 200 vé | Ngày sự kiện, offline | Ghi đủ 200; đồng bộ 100%; trùng được **phát hiện và báo cáo** |
| **QAS-8** | Cùng tải QAS-1, bản tách vs bản gộp | So sánh | Throughput đạt mục tiêu với **% tài nguyên** thấp hơn |

**Ánh xạ trục nghiên cứu:** QAS-1/2/8 → hiệu năng · QAS-3/4/5 → độ tin cậy · QAS-6/7 → mobile.

> ⚠️ **Tự phản biện mục 10**
>
> **Lỗ hổng 1 — Các ngưỡng (p99 < 1s, < 500ms, < 60s) là ĐOÁN, chưa có cơ sở.** Phải chạy đo baseline rồi mới đặt ngưỡng, nếu không sẽ rơi vào một trong hai: ngưỡng quá dễ (vô nghĩa) hoặc quá khó (không đạt được, phải hạ giữa chừng — mất uy tín).
> **Việc cần:** đo trước, đặt ngưỡng sau, và **ghi rõ trong báo cáo là ngưỡng được đặt sau khi đo baseline** — trung thực hơn giả vờ đặt trước.
>
> **Lỗ hổng 2 — QAS-8 so sánh gộp vs tách có nhiễu biến không loại bỏ được** (network hop, transaction boundary, data locality đổi cùng lúc). Phải thừa nhận trong báo cáo và kiểm soát những gì kiểm soát được: cùng phần cứng, cùng dữ liệu, cùng profile tải, cùng cấu hình JVM/pool.
>
> **Lỗ hổng 3 — Thiếu QAS cho các chức năng Tầng 0 mới thêm** (kiểm duyệt, hoàn tiền, sổ cái đối soát). Chúng chưa có tiêu chí đo nào.

---

## 11. PHÂN RÃ SERVICE (④)

### 11.1 Tám lực

Aggregate (**ràng buộc cấm**) · Bounded Context (**đơn vị mặc định**) · Throughput · Latency · Cô lập lỗi · Bảo mật · Team ownership · Nhịp deploy.

**Chuỗi đúng:**
```
Bất biến → Aggregate → RÀNG BUỘC CỨNG "không xé aggregate qua 2 service"
Ngôn ngữ → Bounded Context → ĐƠN VỊ MẶC ĐỊNH
6 lực còn lại → ĐIỀU CHỈNH
                    ↓
                 SERVICE
```

*(Chuỗi rút gọn `Invariant → Aggregate → Service` dùng trong lịch sử thiết kế là **sai** — thiếu tầng Bounded Context và 6 lực.)*

### 11.2 Ma trận — lực nào thật sự chống đỡ quyết định nào

✓✓ = lực quyết định · ✓ = có đóng góp · — = không liên quan

| Service | Aggregate | BC | Throughput | Latency | Cô lập lỗi | Bảo mật | Team | Deploy |
|---|---|---|---|---|---|---|---|---|
| **event** | ✓ | ✓✓ | ✓ đọc nhiều | — | — | — | BE | ✓ đổi nhiều |
| **inventory** | **✓✓** | ✓✓ | ✓✓ 25k đọc | ✓✓ | ✓ | — | BE | đóng băng sau benchmark |
| **order** | ✓✓ | ✓✓ | — | ✓ | ✓✓ hub | ✓ | BE | ✓ |
| **payment** | ✓ | ✓✓ | **— chỉ 10 RPS** | — | **✓✓** | **✓✓** | BE | thấp |
| **ticket** | ✓ | ✓✓ | — **lệch pha thời gian** | ✓✓ | **✓✓** | **✓✓** | **✓✓ Mobile** | ✓ |
| **notification** | **không có** | ✓ | ✓ bùng nổ async | — | ✓✓ | — | BE | thấp |

Đọc được từ ma trận: **payment tách KHÔNG vì tải** · **ticket có hai lực độc lập cùng chống đỡ** (lệch pha + team) · **notification không sở hữu aggregate nào** mà vẫn tách hợp lệ.

### 11.3 Danh sách chốt

**Nghiệp vụ:** `event` · `inventory` · `order` · `payment` · `ticket` · `notification`
**Giữ nguyên:** `user-service` (Mongo) · `discovery-service` (AI/RAG)
**Nền tảng:** `apigateway` · `config-server` · `eureka`
**Giai đoạn sau:** `queue-service` (admission control — 0 cạnh, thêm bất cứ lúc nào)

### 11.4 KHÔNG tạo — và vì sao

| Đừng tạo | Lý do |
|---|---|
| Cart Service | Phá vỡ B5; cart = Order trạng thái DRAFT |
| Promotion Service | Phá vỡ B1; sinh bài toán oversell thứ hai |
| Seat Service | Gộp nhầm cấu trúc với trạng thái — hai hồ sơ tải ngược nhau |
| Saga/Workflow Service | Chính là god service; saga thuộc về Order |
| Search Service | `discovery-service` đã đảm nhiệm |

> ⚠️ **Tự phản biện mục 11**
>
> **Lỗ hổng 1 — nghiêm trọng nhất trong tài liệu.** Kết luận 6 service **trùng khớp với đề xuất trực giác ban đầu**. Hai cách giải thích không phân biệt được từ bên trong: (a) trực giác đúng — hợp lý, vì đây là hình dạng gần chuẩn mực ngành; (b) phân tích bị lái về kết luận có sẵn.
> **Bằng chứng nghiêng về (a):** phân tích đã **bác bỏ đề xuất ban đầu ở 4 chỗ** — gộp Cart vào Order, tách đôi Promotion, tách đôi khái niệm ghế, phát hiện Bounded Context đối soát bị bỏ sót. Một phân tích thuần xác nhận sẽ không tự lôi ra những thứ đó.
> **Nhưng không loại trừ được hoàn toàn.** Kiểm chứng thật: để người khác (GVHD hoặc thành viên khác) tự chạy bảng bất biến mà **không xem kết quả này**, rồi so.
>
> **Lỗ hổng 2 — Ma trận 8 lực do một người chấm, thang ✓/✓✓ không có tiêu chí định lượng.** Cần neo vào Service Cutter để có chính danh.
>
> **Lỗ hổng 3 — Chưa xét phương án "modular monolith"** (một codebase, hai chế độ triển khai). Với ràng buộc thời gian nó có thể là lựa chọn tốt hơn, nhưng chưa được phân tích nghiêm túc ở đây.

---

## 12. HỢP ĐỒNG GIAO TIẾP VÀ SAGA (⑥)

### 12.1 Sáu luật

| # | Luật | Lý do |
|---|---|---|
| R1 | **Không service nào đọc DB của service khác** | Đọc chéo phá vỡ mọi ranh giới |
| R2 | **Không distributed transaction.** Chỉ saga | 2PC khóa xuyên service — chết ở flash sale |
| R3 | REST đồng bộ **chỉ khi user đang chờ và cần đáp án dứt khoát ngay** | Giữ ghế buộc phải đồng bộ |
| R4 | Mọi thứ sau một quyết định đã commit → bất đồng bộ | Phát vé, gửi mail: không ai đứng chờ |
| R5 | Dữ liệu cho quyết định cục bộ phải **sao chép sẵn** | Check-in không được gọi mạng sang event-service |
| R6 | Mọi message mang `message_id`, `saga_id`, `trace_id`, `causation_id` | Thiếu là mất dấu vết |

**Ngoại lệ R3** — lệnh đồng bộ có đổi trạng thái, chỉ khi thỏa cả 4: idempotent · timeout ngắn · có bù trừ · trên đường user chờ. Chỉ có **hai** lệnh như vậy: giữ ghế và nhả ghế.

### 12.2 Bản đồ

**Đồng bộ — đúng 3 đường:**
```
order → inventory   POST /holds            (giữ ghế)
order → inventory   DELETE /holds/{id}     (nhả ghế — bù trừ)
order → payment     POST /transactions     (tạo giao dịch)
```
Xuất hiện đường thứ tư = dấu hiệu ranh giới đang rò.

**Bất đồng bộ:** `payment.succeeded` → order · `order.paid` → ticket, notification · `ticket.issued` → order, notification · `order.expired` → inventory, notification · `order.cancelled` → inventory, ticket, payment · `event.published` → inventory, discovery · `event.updated` → ticket

### 12.3 Command vs Event

| | Command | Event |
|---|---|---|
| Ngữ pháp | Mệnh lệnh `ticket.issue` | Quá khứ `order.paid` |
| Người nhận | **Đúng một** | Bất kỳ ai quan tâm |
| Ai dùng | Saga orchestrator | Fan-out ngoại vi |
| Thêm consumer | Phải sửa saga | **Không đụng gì** |

**Luật tiến hóa schema: chỉ thêm field, không xóa/đổi tên.** Consumer bỏ qua field lạ. Cần phá vỡ tương thích → `type` mới + `version` mới, chạy song song.

### 12.4 Saga mua vé

```
DRAFT → SEATS_HELD → PAYMENT_PENDING → PAID → TICKETS_ISSUED → COMPLETED
          ↓bù trừ        ↓bù trừ                   ↓bù trừ
      DELETE /holds   hủy GD + nhả ghế         vô hiệu vé

Nhánh lỗi: EXPIRED · CANCELLED · FAILED · NEEDS_MANUAL_INTERVENTION
```

**Bốn chi tiết quyết định đúng/sai:**

1. **TTL Inventory PHẢI DÀI HƠN TTL Order.** Hold 12 phút, order `expires_at` 10 phút. Ngược lại sẽ có khoảnh khắc order tin mình giữ ghế trong khi ghế đã bán → **oversell**.
2. **Ghi ý định trước khi gọi ra ngoài.** Commit `PAYMENT_PENDING` **trước** khi gọi VNPay. Sập giữa chừng thì biết "có thể đã gọi rồi" và đi đối soát thay vì gọi lại → tránh trừ tiền 2 lần.
3. **Tiền về sau khi đơn hết hạn** → tự động đẩy sang luồng hoàn tiền (P3). Không được để nằm im.
4. **Phát hành vé lỗi sau khi thu tiền → KHÔNG tự động hoàn** (P4). Retry có backoff, hết số lần → `NEEDS_MANUAL_INTERVENTION`.

### 12.5 Danh sách saga đầy đủ

| # | Saga | Cạnh đi qua | Ưu tiên |
|---|---|---|---|
| 1 | Mua vé | B3 → C1 → D2 | Bắt buộc |
| 2 | Hoàn tiền một đơn | ngược D2 → C1 → B3 | Bắt buộc |
| 3 | **Xuất bản sự kiện** | Event → Inventory → Discovery → Notification | **Bắt buộc** |
| 4 | Hủy sự kiện (hoàn hàng loạt) | lặp saga 2 × N | Cắt được |
| 5 | Đối soát | Order → Payment → Settlement | Bản rút gọn |
| 6 | Onboarding organizer | User → Notification | Đã có một phần |

**Saga 3 dễ bị bỏ sót nhưng là vấn đề tính đúng đắn:** sinh 5.000 dòng tồn kho, chết ở dòng 3.000 → sự kiện "đã mở bán" nhưng 2.000 ghế không tồn tại. Bắt buộc: sinh tồn kho **idempotent**, và chỉ chuyển `PUBLISHED` **sau khi** xác nhận đủ.

**Saga 4 KHÔNG phải "chạy saga 2 nhiều lần"** — nó là saga dạng batch có checkpoint, chịu rate-limit của VNPay, phải tiếp tục được sau khi chết.

### 12.6 Job đối soát

| Job | Truy vấn | Bất biến |
|---|---|---|
| Đơn PAID không có giao dịch | `orders.status=PAID` LEFT JOIN transactions | **C4** |
| Giao dịch thành công, đơn chưa PAID | chiều ngược | **C1** |
| Đơn PAID nhưng số vé ≠ số dòng hàng | đếm tickets vs order_items | **D2** |
| Ghế đang giữ, không có đơn hoạt động | holds LEFT JOIN orders | **A2** |
| Saga kẹt quá X phút | `saga_state` non-terminal | tất cả |
| Chi trả > thu − hoàn − hoa hồng | settlement | **S1** |

Bốn job đầu ứng với đúng bốn cạnh. **Không thừa, không thiếu** — được suy ra, không phải nghĩ ra.

> ⚠️ **Tự phản biện mục 12**
>
> **Lỗ hổng 1 — Chưa xét hết chế độ lỗi của bên thứ ba** (nguyên liệu #7 chưa làm): VNPay retry mấy lần, cách nhau bao lâu, có API tra cứu trạng thái giao dịch không. Bước "đi đối soát" ở 12.4(2) **giả định có API tra cứu** — nếu không có thì thiết kế này không chạy được.
>
> **Lỗ hổng 2 — Trace ID qua RabbitMQ không tự động.** MDC không đi qua message header nếu không cấu hình. Bỏ qua thì correlation **âm thầm fail ở nửa bất đồng bộ** mà không ai biết.
>
> **Lỗ hổng 3 — Retry của RabbitMQ khuếch đại số đếm.** Một lỗi logic retry 3 lần = 3 event. Cần dedupe theo `(fingerprint + message_id)`.
>
> **Lỗ hổng 4 — `@Scheduled` chạy trên MỌI instance.** Khi scale order-service lên 3 instance để demo, cả 3 cùng quét đơn hết hạn → nhả ghế nhiều lần. Cần ShedLock hoặc `SELECT ... FOR UPDATE SKIP LOCKED`.

---

## 13. NỢ KỸ THUẬT ĐÃ BIẾT TRONG CODE HIỆN TẠI

| # | Vấn đề | Vị trí | Mức |
|---|---|---|---|
| 1 | **Redis lock ở IPN biến "chờ rồi xử lý đúng" thành "báo thành công giả"** | `VNPayIPNService.java:98` | **Nghiêm trọng — mất tiền thật** |
| 2 | `@Scheduled` không an toàn khi nhiều instance | `OrderExpirationService.java:55` | Cao (lộ ra khi scale) |
| 3 | Thiếu idempotency tầng client (`Idempotency-Key`) | gateway | Trung bình |
| 4 | Thiếu inbox pattern cho message giữa service | toàn hệ | Cao khi tách service |
| 5 | Chưa propagate trace_id qua RabbitMQ header | toàn hệ | Cao |

**Chi tiết #1:** IPN lần 1 → Thread 1 chiếm Redis lock, crash, rollback → VNPay retry → IPN lần 2 vào trong cửa sổ TTL → `isFirst = false` → **trả về SUCCESS "00"** → VNPay ngừng retry vĩnh viễn → transaction vẫn PENDING, ghế bị nhả. **Khách trả tiền, không có vé.**

Trớ trêu: **bỏ Redis lock đi thì code tự đúng** — `SELECT FOR UPDATE` vốn đã serialize hai IPN đồng thời.

---

## 14. LỖ HỔNG VÀ RỦI RO — TỔNG HỢP

| # | Lỗ hổng | Mức | Giảm nhẹ |
|---|---|---|---|
| G1 | **Bước 2–3 (Timeline, Reverse Narrative) chưa chạy** → danh sách sự kiện chắc chắn còn thiếu 10–20 | **Cao** | 3 ngày, đóng khung, chỉ đường tới hạn |
| G2 | **Bước 7 (Entity/VO) chưa làm** → rủi ro schema | **Cao** | Làm cho Inventory + Order |
| G3 | Aggregate suy từ bất biến, không từ hành vi | Trung bình | Chạy bước 5–6 rồi đối chiếu |
| G4 | **Ba lăng kính không độc lập** — cùng một người chạy | **Cao** | Nhờ người khác chạy lại độc lập |
| G5 | Kết luận 6 service trùng trực giác ban đầu | Trung bình | 4 điểm bác bỏ là bằng chứng ngược; vẫn cần kiểm chứng ngoài |
| G6 | Số liệu tải là ước lượng, chưa đo | **Cao** | Đo baseline trước khi chốt ngưỡng QAS |
| G7 | Ngưỡng QAS là đoán | Trung bình | Đặt sau khi đo, ghi rõ trong báo cáo |
| G8 | Chưa có bảng chế độ lỗi bên thứ ba | **Cao** | 1 ngày, làm trước khi code saga |
| G9 | Chỉ số (C,H) tự đề xuất, chưa bình duyệt | Trung bình | Neo vào Service Cutter |
| G10 | 3 hot spot nghiệp vụ chưa chốt (H1–H3) | **Cao** | Chốt trước khi code phần liên quan |
| G11 | Chưa có ngày đóng băng | **Cao** | Chốt ngay tuần này |
| G12 | Chưa xét modular monolith như phương án | Thấp | Ghi ADR nếu loại bỏ |
| G13 | Không có domain expert — 9 chính sách là tự quyết | Trung bình | Đối chiếu nền tảng lớn cho P1,P5,P7,P8 |

**Đánh giá rủi ro thay đổi kiến trúc sau khi hoàn tất bước 2, 3, 7:**

| Kịch bản | Xác suất | Lý do |
|---|---|---|
| Không đổi danh sách service | Cao | Mọi phát hiện gần đây đều rơi gọn vào 6 service, không thêm cạnh |
| Thêm/tách aggregate trong một service | Trung bình | Bước 7 chưa làm |
| Phải tách service mới | Thấp | Chỉ khi lộ ra Bounded Context hoàn toàn mới |
| Phải vẽ lại đồ thị cạnh | Thấp | Bất biến mới gần đây đều cục bộ |

*Lưu ý về lập luận: "xác suất thấp" **không** kéo theo "không đáng phân tích thêm". Giá trị kỳ vọng = xác suất × chi phí; chi phí phát hiện thiếu sót sau khi đã code lớn hơn chi phí 3 ngày phân tích nhiều lần. Nhưng nó biện minh cho **một lượng** phân tích, không phải vô hạn — nên phải đóng khung thời gian.*

---

## 15. QUY TRÌNH 13 BƯỚC

| # | Bước | Trạng thái |
|---|---|---|
| **0** | Phạm vi + **ngày đóng băng** | ❌ |
| 1 | Chaotic Exploration (domain events) | ✅ 2 vòng |
| 2 | **Enforce the Timeline** | ❌ 3 ngày |
| 3 | **Reverse Narrative** | ❌ (chung 3 ngày) |
| 4 | Failure-path (*hỏng? 2 lần?*) | 🟡 |
| 5 | Commands + Actors + Hot Spots | 🟡 |
| 6 | Aggregate **theo hành vi** ↺ | 🟡 |
| 7 | **Entity / Value Object** ↺ | ❌ chỉ Inventory+Order |
| 8 | Bounded Context ↺ | ✅ |
| 9 | Bất biến — **pha kiểm chứng** | ✅ |
| 10 | Workload + QAS | ✅ |
| 11 | Service (8 lực + Service Cutter) | ✅ |
| 12 | Hợp đồng giao tiếp + saga | ✅ |
| **13** | **Cổng chốt — đóng băng thiết kế** | ❌ |

*↺ = bước 6–7–8 lặp cho tới ổn định*

**Bất thường cần ý thức:** Giai đoạn III (10–12) đã xong trong khi Giai đoạn II (6–8) còn dở. Bình thường phải ngược lại. Rủi ro đã đánh giá ở mục 14.

---

## 16. NGUỒN TÀI LIỆU

| Nguồn | Dùng cho | Loại |
|---|---|---|
| **Garcia-Molina & Salem, "Sagas", ACM SIGMOD 1987** | ⑥ | **Bình duyệt** ✓ |
| **Gysel, Kölbener, Giersche, Zimmermann, "Service Cutter", ESOCC 2016** | ④⑤ | **Bình duyệt** ✓ |
| Bass, Clements, Kazman — *Software Architecture in Practice* (SEI/CMU) | ⑧ | Giáo trình |
| Evans — *Domain-Driven Design* (2003), ch.1–2, 5–6, 14 | ①②③ | Sách thực hành |
| Vernon — *Effective Aggregate Design* (2011); *IDDD* (2013) | ③ | Sách thực hành |
| Richardson — *Microservices Patterns* (2018) | ④⑥ | Sách thực hành |
| Hohpe & Woolf — *Enterprise Integration Patterns* (2003) | ⑥ | Sách thực hành |
| Brandolini — *EventStorming* (Leanpub, **chưa hoàn thành**) | ① | Thực hành cộng đồng |
| Skelton & Pais — *Team Topologies* (2019) | ④ | Sách thực hành |
| arc42 · ISO/IEC 25010 | tài liệu hóa | Chuẩn/mẫu |

**Lưu ý trung thực về chính danh học thuật:** chỉ có 2 nguồn bình duyệt (Sagas 1987, Service Cutter 2016) cộng 1 giáo trình (Bass et al.). Phần còn lại là **thông lệ ngành**, và sách của Brandolini **chưa hoàn thành** nên mô tả các pha Event Storming có khác biệt tùy nguồn. Phải khai báo điều này trong báo cáo thay vì trình bày như chuẩn thống nhất.

---

## 17. ADR CẦN VIẾT

| ADR | Chủ đề | Ưu tiên |
|---|---|---|
| 001 | P1 — Chính sách ngăn chặn bán vượt tuyệt đối | **Cao** |
| 002 | Database per service, cấm join xuyên schema | **Cao** |
| 003 | Saga orchestration (Order làm nhạc trưởng), không choreography | **Cao** |
| 004 | Promotion tách đôi: định nghĩa ở Event, bộ đếm ở Order | Cao |
| 005 | Cart = Order trạng thái DRAFT | Trung bình |
| 006 | P6 — Đóng băng cấu trúc khi publish | Cao |
| 007 | Sai lệch có chủ đích: nhiều aggregate trong một transaction (giữ nhiều ghế) + thứ tự khóa toàn cục | **Cao** |
| 008 | UI lạc quan với mô hình đẩy SSE | Trung bình |
| 009 | TTL Inventory > TTL Order | **Cao** |
| 010 | P9 — Đối soát chỉ đọc, không giải ngân | Trung bình |
| 011 | Loại bỏ modular monolith (hoặc chấp nhận) | Trung bình |
| 012 | P5 — Chính sách xung đột check-in offline *(chờ chốt H2)* | Cao |

---

## 18. CHANGELOG

| Ngày | Phiên bản | Thay đổi |
|---|---|---|
| 2026-08-06 | 1.0 | Bản đầu. Tổng hợp toàn bộ quá trình thiết kế, bao gồm các lần tự sửa: bỏ chuỗi rút gọn `Invariant→Aggregate→Service`; bỏ phát biểu "ba phương pháp độc lập"; sửa phát biểu về demo scale; thêm cột "vì sao nguyên tử"; thêm mục chính sách nghiệp vụ; thêm mô hình tải và QAS; thêm chỉ số (C,H) |

---

## 19. BA VIỆC LÀM NGAY

1. **Điền ngày đóng băng** (mục 2.3) — không có nó thì mọi thứ khác vô nghĩa
2. **`git tag v0-monolith`** trên trạng thái hiện tại — trước khi đụng dòng code nào
3. **Chốt 3 hot spot H1–H3** (mục 5.3) — quyết định nghiệp vụ, không code được nếu chưa có

Sau đó: chạy bước 2–3 trong khung 3 ngày, rồi viết ADR 001, 002, 003, 007, 009.
