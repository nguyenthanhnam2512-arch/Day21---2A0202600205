# ShopReplyAI — Risk Register v2 (AI-augmented)

**Founder:** Nguyễn Thành Nam  
**Ngữ cảnh:** Seed ~5 người, sản phẩm **auto-reply đa kênh** (Shopee + TikTok Shop), roadmap: realtime webhook, policy layer theo sàn.  
**Quy đổi:** **~200M VND** ≈ **1 tháng runway** (tham chiếu fixed cost/tháng trong mô hình Day 18 — dùng làm thước đo tương đối).

**Nguồn:** merge Workshop 2 + audit CRO-style (Lab 4).  
**Rủi ro do AI gợi ý mà tôi ban đầu miss** — xem **RISK A2, RISK A7** (reflection ở cuối mỗi mục).

---

## RISK 1 — OpenAI rate limit / outage burst

- **Type:** Vendor  
- **If:** Peak traffic campaign + batch replay webhook TikTok, **then** 429/timeout cascade, **leading to** **~2 tháng runway** (SLA pilot + hoàn phí gói).  
- **L:** 3 · **I:** 3 · **Score:** 9  
- **Mitigation (chọn):** (1) Queue + exponential backoff + dead-letter dashboard (**$0**). (2) Secondary model route (GPT‑4o mini) cho draft chờ duyệt (**<$200/mo** API). (3) Status internal page + auto-alert Slack (**$0**).

---

## RISK 2 — TikTok/ Shopee đổi ToS API hoặc khóa quyền chat

- **Type:** Vendor  
- **If:** Sàn đổi endpoint/quyền reply, **then** reply fail hàng loạt, **leading to** **~3 tháng runway**.  
- **L:** 3 · **I:** 3 · **Score:** 9  
- **Mitigation:** (1) Theo dõi changelog sàn 2x/tuần + owner. (2) Feature flag **per marketplace**. (3) Runbook “disable TikTok only” trong 15 phút (**$0**).

---

## RISK 3 — Bot cam kết sai hoàn/đổi trả (Air Canada-class)

- **Type:** Customer-facing  
- **If:** Prompt thiếu policy layer, **then** cam kết sai cho nhiều đơn, **leading to** **~4–6 tháng runway**.  
- **L:** 4 · **I:** 4 · **Score:** **16 (KILL)**  
- **Mitigation:** (1) Policy JSON theo sàn + unit test 20 case (**$0**). (2) Helicone log 100% (**$0–50**). (3) Soft-kill flag pre-wired (**$0**).

---

## RISK 4 — Prompt injection → bot “chửi” brand / leak system prompt (DPD-class)

- **Type:** Reputational  
- **If:** User nhúng instruction độc, **then** tweet viral, **leading to** **~3 tháng runway** (brand + churn).  
- **L:** 3 · **I:** 3 · **Score:** 9  
- **Mitigation:** (1) Output filter + deny-list hành vi. (2) Cap độ dài + strip markdown lạ. (3) War-game quarterly (**$0**).

---

## RISK 5 — Founder bandwidth: không ai quyết định lúc crisis

- **Type:** Founder-bandwidth  
- **If:** Tôi unreachable 72h, **then** không rollback, **leading to** **~2 tháng runway**.  
- **L:** 2 · **I:** 2 · **Score:** 4  
- **Mitigation:** (1) **Deputy IC** (tech lead) có quyền flip flag + SĐT tôi backup. (2) Playbook 1 trang in trong Notion. (3) Quarterly drill 60’ (**$0**).

---

## RISK 6 — Nhân viên CS paste log vào ChatGPT consumer

- **Type:** Customer-facing / data leak  
- **If:** PII leak, **then** complaint + đình chỉ pilot, **leading to** **~2 tháng runway**.  
- **L:** 3 · **I:** 2 · **Score:** 6  
- **Mitigation:** (1) RULES + onboarding 15’. (2) `git-secrets` + DLP nhẹ (block pastebin). (3) Helicone chỉ share **masked** ID (**$0**).

---

## RISK 7 — **(AI-found)** Marketplace **freeze payout** vì vi phạm SLA phản hồi

- **Type:** Regulatory / platform policy *(gần regulatory sàn — tính là regulatory trong gói seed)*  
- **If:** Bot spam reply vi phạm rule anti-spam sàn, **then** shop bị hạn chế, **leading to** **~3 tháng runway**.  
- **Reflection:** *Tôi miss vì tôi tập trung “đúng nội dung” mà quên **tần suất/giới hạn** anti-spam của sàn.*  
- **L:** 2 · **I:** 3 · **Score:** 6  
- **Mitigation:** (1) Rate limit reply theo shop. (2) Template chờ duyệt khi risk score cao. (3) Log cảnh báo Helicone (**$0**).

---

## RISK 8 — EU customer / xuyên biên giới → GDPR + khung AI VN

- **Type:** Regulatory  
- **If:** Lưu chat EU without basis **hoặc** không có nhãn/minh bạch đủ cho chatbot theo **GDPR** + xu hướng **Luật AI VN / nghĩa vụ minh bạch** (áp dụng dần với bot tương tác khách), **then** khiếu nại / xử phạt tail-risk, **leading to** **~5 tháng runway** (worst-case nhỏ nhưng fat-tail).  
- **L:** 2 · **I:** 4 · **Score:** 8  
- **Mitigation:** (1) Data map 1 trang: field lưu ở đâu. (2) DPA với OpenAI Business. (3) Cho phép xóa shop data trong 7 ngày + footer “Được hỗ trợ bởi AI — có thể sai, vui lòng xác nhận với chủ shop” (**$0** engineering time).

---

## RISK 9 — **(AI-found)** Embedding / tokenizer vendor drift làm retrieval sai policy

- **Type:** Vendor  
- **If:** Đổi embedding model, **then** RAG trả chunk policy cũ, **leading to** **~2 tháng runway**.  
- **Reflection:** *Tôi miss vì tôi assume “policy file” là đủ; không hình dung **vector drift** khi upgrade.*  
- **L:** 2 · **I:** 2 · **Score:** 4  
- **Mitigation:** (1) Version `policy_embedding_vN`. (2) Golden tests 10 câu hỏi policy. (3) Rollback index trong 1 click (**$0**).

---

## RISK 10 — Auth provider (Clerk/Auth0) downtime → admin không rollback prompt

- **Type:** Vendor  
- **If:** IdP down, **then** không vào dashboard, **leading to** **~1 tháng runway**.  
- **L:** 2 · **I:** 1 · **Score:** 2  
- **Mitigation:** (1) Break-glass local flag qua signed CLI. (2) Cached session 24h read-only. (3) Status page vendor (**$0**).

---

## RISK 11 — Brand tone loãng khi nhiều người sửa prompt tay

- **Type:** Reputational  
- **If:** Không version control, **then** message “lạ” public, **leading to** **~2 tháng runway**.  
- **L:** 3 · **I:** 2 · **Score:** 6  
- **Mitigation:** (1) Git cho prompt + PR 1 reviewer. (2) Chỉ admin deploy. (3) Diff alert Slack (**$0**).

---

## Top 5 KILL ZONE & hành động (founder, <1 tuần, <$500/mo)

| Risk | Score | Tôi sẽ làm (best pick) |
|------|-------|-------------------------|
| R3 Policy sai | 16 | Policy JSON theo sàn + test 20 case + Helicone full log |
| R8 GDPR tail | 8 | Data map + DPA + flow xóa dữ liệu |
| R1 API burst | 9 | Queue/backoff + route model rẻ cho draft |
| R4 Injection | 9 | Filter output + war-game |
| R2 Sàn đổi API | 9 | Changelog watch + flag per marketplace |

---

## Quality gate (tự chấm)

- [x] ≥ 10 risks  
- [x] Đủ 5 type (Vendor / Customer / Founder / Regulatory / Reputational)  
- [x] If–Then–Leading to + tháng runway  
- [x] ≥ 2 risks AI tìm ra (R7, R9) + reflection  
- [x] Top 5 có mitigation founder-implementable <1 tuần  
- [x] Mitigation cost < **$500/tháng** (API biến đổi gói nhỏ)  
- [x] ≥ 1 regulatory (R8 GDPR; R7 platform policy)
