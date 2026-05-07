# ShopReplyAI — Rules, Rails, Ritual (v1)

**Last updated:** 07/05/2026 — **Founder:** Nguyễn Thành Nam  
**Risk focus hôm nay:** AI trả lời khách trên Shopee/TikTok **hứa sai chính sách hoàn/hủy/đổi hoặc SLA giao hàng** → khách khiếu nại hàng loạt / sàn phạt / mất uy tín (precedent kiểu Air Canada: lời chatbot = cam kết).

---

## RULES (1 trang — tôi viết, tôi chịu trách nhiệm)

### Không được làm

- **KHÔNG** copy toàn bộ hội thoại khách (PII, địa chỉ, SĐT, nội dung chat sàn) vào **ChatGPT consumer** (`chat.openai.com`) hoặc **Claude consumer** (`claude.ai`) để debug prompt.
- **KHÔNG** dán **API key OpenAI / secret TikTok-Shopee / webhook signing secret** vào Slack công khai, Google Doc chia sẻ ngoài team, hoặc ticket công khai.
- **KHÔNG** bật template auto-reply mới cho 100% traffic nếu chưa qua **pre-launch review 2 người** (PM + engineer) trong Notion checklist.

### Được làm (đường thay thế rõ ràng)

- **DÙNG OpenAI Business / Enterprise API** (đã onboard, data không dùng train model theo cấu hình tenant) — ~**$25–60/người/tháng** tùy gói; mọi debug prompt xử lý qua pipeline nội bộ + log.
- **DÙNG Helicone** (free tier ~100k req/tháng) để log `request_id`, prompt version, marketplace — **$0** đến khi vượt tier.
- Hỏi nhanh trong **Slack `#shopreplyai-safety`** hoặc **DM tôi** nếu không chắc có được paste log hay không.

### Hậu quả vi phạm

- Lần 1: tôi **talk 1–1**, ghi nhận vào Notion `people/{name}`.
- Lần 2: **stop quyền deploy** template/prompt cho đến khi review lại; nếu tái phạm cố ý → **let go**.

### Ai cập nhật RULES?

- **Tôi (founder)** — khi đổi vendor LLM, đổi kênh sàn, hoặc sau mỗi incident. Link sống: Notion page `ShopReplyAI / AI Safety Rules`.

---

## RAILS (stack < $500/tháng cho team ~5 người)

| Rail | Tool cụ thể | Chi phí ước tính | Chặn risk nào |
|------|-------------|------------------|----------------|
| **R1. Chặn leak secret lên git** | `git-secrets` (AWS Labs) + pre-commit hook | **$0** | Lộ key → bot bị hijack, phản hồi lạ |
| **R2. Log & trace mọi LLM call** | **Helicone** cloud, filter theo `shop_id` / `conversation_id` | **$0** (free tier) → ~**$50/mo** nếu scale | Verify incident trong 5 phút |
| **Tổng (2 rail bắt buộc trong doc workshop)** | | **< $500/tháng** | |

*(Nếu mở rộng sau: **NextDNS** ~**$20–40/tháng** để hạn chế truy cập LLM consumer từ máy nhân viên — vẫn trong budget.)*

---

## RITUAL (hành vi hàng tuần)

**Friday Risk Review — 30 phút (tôi + tech lead):**

1. Mở Helicone: top 20 request có **human escalation** hoặc **negative feedback** từ pilot.
2. Hỏi 1 câu cụ thể cho team: *“Tuần này có đoạn prompt nào khiến bot **cam kết hoàn tiền / đổi trả** mà policy sàn không cho phép không? Đưa ra 1 ví dụ thread ID.”*

**Customer Friday — 30 phút:**

- Tôi gọi **1 chủ shop pilot**: *“Trong 7 ngày qua, AI có trả lời sai **chính sách hoàn hàng** hoặc **thời gian giao** không? Anh/chị có screenshot không; lúc đó anh/chị xử lý thế nào?”*

---

## Self-check

- Tổng cost RAILS (2 tool trên): **dưới $500/tháng** — **Có.**  
- RITUAL triển khai trong 1 tuần không cần hire thêm — **Có.**
