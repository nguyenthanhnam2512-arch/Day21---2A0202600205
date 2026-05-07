# ShopReplyAI — Risk Register (Workshop 2)

**Founder:** Nguyễn Thành Nam  
**Giả định quy đổi runway:** fixed cost vận hành trong mô hình tài chính **~200.000.000 VND/tháng** (tham chiếu Day 18). **1 tháng runway mất** ≈ **~200M VND** tiền mặt ròng bị tổn thất (phạt + hoàn tiền + legal gói gọn).

**Công thức:** If → Then → Leading to (đo bằng **tháng runway**).

---

## Risk 1 — Vendor (OpenAI / LLM API)

**If** OpenAI cắt rate limit 10× hoặc tăng giá input/output đột ngột trong tuần cao điểm campaign (11/11, Tết),  
**then** latency tăng, queue webhook TikTok/Shopee chồng, bot trả lời trễ hoặc fail silent,  
**leading to** **~2–3 tháng runway** (ước tính: mất ~400–600M VND MRR + bồi thường khách + chi phí khắc phục gấp, tương đương 2–3× monthly fixed cash shock trong kịch bản xấu).

- **Likelihood (1–5):** **3** (thay đổi giá/giới hạn API là realistic trong 1 quý seed).  
- **Impact (1–5) theo runway:** **3** (khoảng 3 tháng runway).  
- **Score (L × I):** **9** — *Watch / Mitigate*.

---

## Risk 2 — Customer-facing AI (policy & cam kết sai)

**If** bot hallucinate hoặc merge nhầm policy **hoàn/hủy/đổi** giữa Shopee vs TikTok và **cam kết** hoàn tiền sai cho **≥200 đơn**,  
**then** wave khiếu nại sàn + hoàn tiền + đóng băng shop tạm thời,  
**leading to** **~4–6 tháng runway** (ước tính tổn thất tiền mặt + cơ hội ~800M–1,2 tỷ VND trong kịch bản pilot 50 shop scale nhỏ nhưng burst).

- **Likelihood:** **4**  
- **Impact:** **4**  
- **Score:** **16** — **KILL ZONE**

---

## Risk 3 — Founder-bandwidth (single point of failure)

**If** tôi **ốm / nghỉ phép không liên lạc được 3 ngày** đúng lúc incident kênh TikTok (webhook flaky) + bug prompt mới,  
**then** không có người quyết định **soft-kill** hoặc rollback template,  
**leading to** **~2 tháng runway** (ước tính ~400M VND do churn pilot + phạt platform + support khẩn).

- **Likelihood:** **2**  
- **Impact:** **2**  
- **Score:** **4** — *Accept / có kế hoạch giảm dần*

---

## Ma trận nhanh (KILL ZONE)

| Risk | L | I | Score | Quadrant |
|------|---|---|-------|----------|
| Vendor API | 3 | 3 | 9 | Watch / Mitigate |
| Policy AI sai | 4 | 4 | **16** | **KILL ZONE** |
| Founder ốm 3 ngày | 2 | 2 | 4 | Accept + backup |

**Ưu tiên Workshop 3 (Incident Playbook):** Risk 2 — *Customer-facing policy AI sai*.
