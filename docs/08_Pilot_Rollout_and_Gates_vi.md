# 08. Kế hoạch Pilot & Cổng kiểm soát (Pilot Rollout & Gates)

---

## 1. Tổng quan kế hoạch pilot

**Thời gian pilot:** 60 ngày (sau khi setup hoàn tất)  
**Địa điểm:** 1 khu staging nội bộ, bounded cell 8×8 m  
**Nhân sự:** 2–3 vận hành viên + 1 kỹ sư hệ thống giám sát  
**Mục tiêu:** Xác nhận robot đáp ứng tất cả Acceptance Criteria trong BRD

---

## 2. Các giai đoạn triển khai

### Phase 0 – Chuẩn bị (Tuần -2 đến 0, trước pilot)

| Hoạt động | Chủ sở hữu | Deadline |
|-----------|------------|----------|
| Setup GPU workstation, cài đặt dependencies | Kỹ sư hệ thống | T-10 ngày |
| Cấu hình mạng LAN nội bộ, firewall | IT | T-10 ngày |
| Lắp đặt robot, test phần cứng | Kỹ sư hệ thống | T-7 ngày |
| Đánh dấu ranh giới khu vực (băng sàn, biển cảnh báo) | An toàn lao động | T-5 ngày |
| Training vận hành viên (≤ 30 phút/người) | Kỹ sư hệ thống | T-3 ngày |
| Kiểm tra e-stop, safety loop, log system | Kỹ sư hệ thống | T-1 ngày |
| **Gate 0 Review:** Tất cả hạng mục chuẩn bị hoàn tất | PM | T-0 |

**Gate 0 Criteria (phải PASS để bắt đầu pilot):**
- [ ] GPU workstation ổn định, không lỗi khởi động
- [ ] E-stop hoạt động (kiểm tra 5 lần)
- [ ] Safety loop đo được ≥ 50 Hz
- [ ] Ít nhất 2 vận hành viên đã được training
- [ ] Log system ghi được đầy đủ

---

### Phase 1 – Controlled Testing (Ngày 1–14)

**Mục tiêu:** Kiểm chứng core functionality trong môi trường có kiểm soát chặt chẽ

| Hoạt động | Số lượng | Mô tả |
|-----------|----------|-------|
| Basic task test | 100 task | 5 loại đối tượng × 20 task/loại; kỹ sư giám sát trực tiếp |
| Safety stress test | 30 test | Đặt chướng ngại vật bất ngờ, đo khoảng cách dừng |
| Latency benchmark | 50 measurements | Đo VLM inference time, task completion time |
| Anti-stuck test | 20 test | Đẩy robot vào góc tường, xem recovery |

**Metrics thu thập hàng ngày:**
- Task completion rate
- Avg / P95 task time
- Safety events (near-miss, stop events)
- System uptime

**Gate 1 Criteria (ngày 14):**
- [ ] Task completion rate ≥ 75% (75/100 task)
- [ ] 0 collision trong toàn bộ Phase 1
- [ ] VLM inference P95 ≤ 10s (relaxed từ 8s trong phase đầu)
- [ ] Log system hoạt động 100% task
- [ ] Không có sự cố phần cứng nghiêm trọng

> Nếu Gate 1 FAIL: dừng 3 ngày để điều tra, implement fix, test lại trước khi tiếp tục

---

### Phase 2 – Supervised Operations (Ngày 15–35)

**Mục tiêu:** Vận hành bán tự động dưới giám sát, tích lũy dữ liệu thực tế

| Hoạt động | Số lượng | Mô tả |
|-----------|----------|-------|
| Daily operations | ~20 task/ngày | Vận hành viên ra lệnh thực tế, kỹ sư giám sát từ xa |
| Layout change test | 3 lần | Thay đổi vị trí đối tượng, đo thời gian adaptation |
| Multi-shift test | 5 ca × 8h | Liên tục 5 ca, đo uptime mỗi ca |
| NPS survey | Mid-point (ngày 25) | Khảo sát 3 vận hành viên về trải nghiệm |

**Gate 2 Criteria (ngày 35):**
- [ ] Task completion rate ≥ 78% (tích lũy toàn Phase 2)
- [ ] 0 collision
- [ ] Uptime ≥ 88% / ca 8h (ngưỡng nới rộng trước khi đạt 90%)
- [ ] NPS mid-point ≥ 6/10
- [ ] Không có regression so với Phase 1

---

### Phase 3 – Full Pilot (Ngày 36–60)

**Mục tiêu:** Vận hành độc lập, đủ data để quyết định go/no-go production

| Hoạt động | Số lượng | Mô tả |
|-----------|----------|-------|
| Independent operations | ~30 task/ngày | Vận hành viên vận hành độc lập |
| Adversarial test | 50 task | Đối tượng khó nhận dạng, ánh sáng thấp, nhiều người qua lại |
| End-to-end data collection | 500 task tổng | Milestone cuối pilot |
| Final NPS survey | Ngày 58 | 3 vận hành viên |
| ROI actual vs forecast | Ngày 60 | So sánh thực tế vs kịch bản base |

**Gate 3 / Go-Live Criteria (ngày 60 – Production Decision):**
- [ ] Task completion rate ≥ 80% (≥ 400/500 task)
- [ ] 0 collision toàn bộ 60 ngày
- [ ] Avg task time ≤ 120s
- [ ] Uptime ≥ 90% / ca (trong 10 ca cuối)
- [ ] NPS ≥ 7/10
- [ ] ROI actual nằm trong ±20% kịch bản base
- [ ] Compliance checklist hoàn tất 100%

> **PASS Gate 3:** Chuyển sang Production Phase, mở rộng sang khu 2  
> **FAIL Gate 3:** Điều tra chuyên sâu, quyết định tiếp tục / chấm dứt pilot

---

## 3. Tổ chức và vai trò

| Vai trò | Người | Trách nhiệm |
|---------|-------|-------------|
| Pilot Lead | TBD | Điều phối tổng thể, báo cáo Gate |
| Kỹ sư hệ thống | TBD | Vận hành kỹ thuật, debug, monitoring |
| Vận hành viên (2-3 người) | TBD | Ra lệnh, giám sát, phản hồi NPS |
| An toàn lao động | TBD | Giám sát safety, incident response |
| PM / Business Sponsor | TBD | Phê duyệt Gate, ngân sách |

---

## 4. Báo cáo và communication

| Báo cáo | Tần suất | Nội dung | Phân phối |
|---------|----------|----------|-----------|
| Daily Log | Hàng ngày | Task count, completion rate, events | Kỹ sư hệ thống |
| Weekly Summary | Hàng tuần | KPI trend, issues, actions | Pilot Lead → PM |
| Gate Review | Mỗi giai đoạn | Gate checklist, pass/fail, recommendation | Tất cả stakeholders |
| Final Pilot Report | Ngày 60 | Tổng hợp, ROI actual, go-live recommendation | PM + Leadership |

---

## 5. Ngân sách pilot (ước tính)

| Hạng mục | Chi phí (VND) | Ghi chú |
|----------|---------------|---------|
| GPU Workstation (RTX 3060) | 15,000,000 | Nếu chưa có |
| WallE3 hardware (chassis + sensors) | 12,000,000 | Tùy cấu hình |
| Phụ kiện an toàn (e-stop, barrier, biển) | 2,000,000 | |
| Cài đặt LAN, switches | 3,000,000 | |
| Nhân công kỹ sư (2 tháng × 0.5 FTE) | 10,000,000 | |
| Đào tạo vận hành viên | 1,000,000 | |
| Buffer (10%) | 4,300,000 | |
| **Tổng ước tính** | **47,300,000** | Trong ngưỡng CON-04 ≤ 50M |
