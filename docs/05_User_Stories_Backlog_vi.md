# 05. User Stories & Backlog

**Framework:** Agile / Scrum  
**Định dạng:** As a [role], I want [goal] so that [benefit]  
**Estimation:** Story Points (Fibonacci: 1, 2, 3, 5, 8, 13)

---

## 1. Personas

| ID | Persona | Mô tả |
|----|---------|-------|
| P1 | **Vận hành viên kho** | Nhân viên trực tiếp ra lệnh cho robot, không có kỹ năng lập trình |
| P2 | **Quản lý kho** | Theo dõi hiệu suất, muốn báo cáo và KPI |
| P3 | **Kỹ sư hệ thống** | Cài đặt, bảo trì, debug hệ thống |
| P4 | **Nhân viên an toàn lao động** | Đảm bảo an toàn vận hành, compliance |

---

## 2. Epic và User Stories

### EPIC-01: Điều khiển robot bằng ngôn ngữ tự nhiên

| ID | User Story | SP | Priority | Acceptance Criteria |
|----|------------|----|----------|---------------------|
| US-01 | Là **vận hành viên**, tôi muốn ra lệnh bằng tiếng Việt để robot tìm đối tượng, để tôi không cần học cú pháp đặc biệt | 5 | Must | Robot phân tích đúng mục tiêu ≥ 85% lệnh thử nghiệm |
| US-02 | Là **vận hành viên**, tôi muốn ra lệnh bằng tiếng Anh, để có thể chuyển sang tiếng Anh khi cần | 2 | Must | Robot nhận lệnh tiếng Anh đúng ≥ 85% |
| US-03 | Là **vận hành viên**, tôi muốn nhận phản hồi ngay khi robot không hiểu lệnh, để tôi có thể ra lại lệnh nhanh | 3 | Must | Hệ thống trả phản hồi trong ≤ 3 giây khi lệnh không rõ |
| US-04 | Là **vận hành viên**, tôi muốn hủy nhiệm vụ đang chạy bằng 1 lệnh, để có thể xử lý tình huống khẩn cấp | 2 | Must | Lệnh "dừng" / "stop" hủy task trong ≤ 1 giây |

### EPIC-02: Điều hướng và an toàn

| ID | User Story | SP | Priority | Acceptance Criteria |
|----|------------|----|----------|---------------------|
| US-05 | Là **nhân viên an toàn**, tôi muốn robot tự dừng khi phát hiện chướng ngại vật < 18 cm, để tránh va chạm | 8 | Must | 0 va chạm trong 200 lần thử; dừng ≤ 18 cm |
| US-06 | Là **vận hành viên**, tôi muốn robot tự thoát khi bị kẹt, để không cần can thiệp thủ công mỗi lần | 5 | Should | Recovery thành công ≥ 70% trường hợp kẹt nhẹ |
| US-07 | Là **nhân viên an toàn**, tôi muốn có nút dừng khẩn cấp vật lý, để có thể tắt robot ngay lập tức nếu cần | 3 | Must | Nút e-stop dừng mọi động cơ trong ≤ 200 ms |
| US-08 | Là **vận hành viên**, tôi muốn robot di chuyển với tốc độ an toàn (≤ 0.5 m/s), để an toàn khi có người xung quanh | 3 | Must | Tốc độ đo được không vượt quá 0.5 m/s trong bất kỳ thử nghiệm nào |

### EPIC-03: Monitoring & Reporting

| ID | User Story | SP | Priority | Acceptance Criteria |
|----|------------|----|----------|---------------------|
| US-09 | Là **quản lý kho**, tôi muốn xem số task hoàn thành / thất bại mỗi ca, để đánh giá hiệu suất robot | 5 | Should | Dashboard hoặc CSV report có thể xuất sau mỗi ca |
| US-10 | Là **quản lý kho**, tôi muốn xem thời gian trung bình mỗi task, để so sánh với baseline thủ công | 3 | Should | Report có avg task time theo ngày/ca |
| US-11 | Là **kỹ sư hệ thống**, tôi muốn xem log chi tiết của mỗi task bao gồm state transitions, để debug nhanh khi có sự cố | 5 | Must | Log có timestamp, state, event, error (nếu có) cho mỗi task |
| US-12 | Là **quản lý kho**, tôi muốn nhận alert khi robot offline > 5 phút, để xử lý kịp thời | 3 | Could | Alert email/Slack khi heartbeat mất > 5 phút |

### EPIC-04: Cài đặt và vận hành hệ thống

| ID | User Story | SP | Priority | Acceptance Criteria |
|----|------------|----|----------|---------------------|
| US-13 | Là **kỹ sư hệ thống**, tôi muốn khởi động toàn bộ hệ thống bằng 1 script, để giảm thời gian setup | 3 | Must | `run_walle.sh` khởi động đầy đủ trong ≤ 3 phút |
| US-14 | Là **vận hành viên**, tôi muốn được đào tạo vận hành trong ≤ 30 phút, để nhanh chóng đưa vào sử dụng | 2 | Must | SOP 1 trang + thực hành 10 lệnh mẫu = đủ năng lực |
| US-15 | Là **kỹ sư hệ thống**, tôi muốn cập nhật VLM model mà không cần rebuild Docker, để giảm downtime | 5 | Should | Swap model weight file + restart node = done |
| US-16 | Là **kỹ sư hệ thống**, tôi muốn xem RViz2 visualization trong khi robot chạy, để debug điều hướng trực quan | 2 | Should | RViz2 hiển thị LiDAR scan, camera feed, và robot pose realtime |

---

## 3. Sprint Planning (Gợi ý 4 sprints × 2 tuần)

### Sprint 1 – Core Functionality (Tuần 1-2)
- US-01, US-02, US-03, US-04 (EPIC-01 cơ bản)
- US-13, US-14 (Setup & SOP)
- **Goal:** Robot nhận lệnh tiếng Việt/Anh và di chuyển đến mục tiêu trong môi trường đơn giản

### Sprint 2 – Safety & Reliability (Tuần 3-4)
- US-05, US-07, US-08 (An toàn bắt buộc)
- US-11 (Log hệ thống)
- **Goal:** Zero-collision trong 100 test case; e-stop hoạt động

### Sprint 3 – Robustness (Tuần 5-6)
- US-06 (Anti-stuck recovery)
- US-09, US-10 (Basic reporting)
- US-15, US-16 (Ops tools)
- **Goal:** Task completion rate ≥ 80% trong 200 test case

### Sprint 4 – Pilot Go-Live (Tuần 7-8)
- US-12 (Alert system)
- Hardening, bug fix, documentation
- Pilot acceptance testing (500 task)
- **Goal:** Pass tất cả AC trong BRD section 6

---

## 4. Definition of Done (DoD)

- [ ] Code reviewed và merge vào `main`
- [ ] Unit test hoặc integration test pass
- [ ] Log hoạt động bình thường
- [ ] SOP được cập nhật nếu ảnh hưởng đến vận hành
- [ ] Demo được record hoặc demo live cho stakeholder
