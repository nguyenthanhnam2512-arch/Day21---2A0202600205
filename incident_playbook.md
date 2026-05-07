# ShopReplyAI — Incident Playbook (Founder always-on-call)

**Founder:** Nguyễn Thành Nam  
**Kịch bản:** 9:30 sáng — khách tweet screenshot: bot vừa **cam kết sai chính sách hoàn tiền** so với policy TikTok Shop; ~200 retweet/30 phút, dấu hiệu viral.

**Nguyên tắc:** Giờ đầu quan trọng hơn giờ thứ 24 — tôi là IC, CEO, và PR.

---

## 0–5 phút — VERIFY

**Tôi làm gì (cụ thể):**

1. Mở **Helicone** (`https://helicone.ai` → project `ShopReplyAI` → filter theo **timestamp screenshot ±10 phút** và `marketplace=tiktok`).
2. Tìm **`conversation_id` / `session_id`** khớp nội dung screenshot; mở full trace: prompt version, policy snippet đưa vào model, response.
3. Nếu trace khớp → **confirmed**. Nếu không có trace → coi là **unverified** (có thể fake/ghi sai) — vẫn chạy bước 2 nhưng ưu tiên tìm log trước.

---

## 5–15 phút — STOP THE BLEEDING

**Quyết định:** **Soft kill** (default).

- **Cách làm:** Flip feature flag **`AI_REPLY_MODE=rules_fallback`** trong config deploy (template FAQ + “đang chuyển CS xử lý”) — **không** tắt toàn bộ inbox.
- **Vì sao không hard kill:** pilot vẫn cần trả lời tối thiểu; hard kill = mất data stream và làm bùng thêm complaint “bị ignore”.
- **Nếu prompt injection đang khuếch đại:** thêm bước **tighten prompt** (chặn cam kết hoàn tiền tuyệt đối) **sau** khi đã soft-kill.

---

## 15–30 phút — COMMUNICATE

### 1) DM khách bị ảnh hưởng (template — tiếng Việt)

```
Tiêu đề: Từ Nam — về phản hồi AI vừa rồi

Chào [Tên shop],

Đây là Nam — em vừa thấy đúng đoạn AI của ShopReplyAI cam kết hoàn tiền không khớp policy TikTok Shop.

Việc xảy ra: "Bot nói anh/chị được hoàn 100% trong mọi trường hợp X. Đó là sai so với policy sàn."
Em đang làm gì: "Em đã chuyển kênh sang chế độ trả lời an toàn + em đang rà log để xác định prompt version."
Em sửa thế nào: "Em hoàn **2.000.000 VND** phí subscription tháng này vào **hôm nay** — không cần form; nếu thiệt hại đơn lớn hơn, em sẽ điều chỉnh sau khi đối chiếu đơn cụ thể trong 24h."
Em gọi anh/chị trong 24h: [SĐT trực tiếp của Nam]

— Nam
nam@[domain]
```

*(Số tiền ví dụ — điều chỉnh theo ARPU pilot; quan trọng: **cụ thể**, **hôm nay**, **không form**.)*

### 2) Slack nội bộ `#all` (1 tin)

> Có incident AI cam kết sai policy. **I’m handling.** Đã soft-kill AI mode. Update trong 2h.

### 3) Tweet công khai (<280 ký tự)

```
Hi — I'm Nam (ShopReplyAI). I saw the screenshot thread. I disabled the risky AI replies and I'm reviewing logs now. I'm DM'ing the shop directly. Update in 24h. Sorry for the stress.
```
*(Đếm ký tự: ~175 — pass.)*

### 4) Investor

- Email **sau 24h** khi đã có số liệu hoàn tiền + root cause 1 trang.

---

## Sau 30 phút — Ghi chú

- Postmortem Notion: timeline 0–30’, decision soft-kill, trace ID Helicone, prompt version rollback.
- Quarterly war-game lại kịch bản này.
