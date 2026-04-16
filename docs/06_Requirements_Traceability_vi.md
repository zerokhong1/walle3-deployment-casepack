# 06. Ma trận truy xuất yêu cầu (Requirements Traceability Matrix)

**Mục đích:** Đảm bảo mỗi Business Objective được cover bởi ít nhất 1 FR/NFR, mỗi FR/NFR được liên kết với KPI và bằng chứng kiểm thử.

---

## Ma trận RTM

| Business Objective | Functional / Non-Functional Req | User Story | KPI | Phương pháp kiểm chứng | Trạng thái |
|---|---|---|---|---|---|
| **BO-01** Giảm thời gian tìm hàng ≤ 120s | FR-01 Nhận lệnh NL | US-01, US-02 | Avg task time ≤ 120s | Đo thời gian từ lệnh → COMPLETED trong 100 task | To verify |
| **BO-01** | FR-02 Nhận dạng VLM | US-01 | Object recognition rate ≥ 80% | Thử nghiệm 50 đối tượng khác nhau, 3 lần/đối tượng | To verify |
| **BO-01** | FR-04 State machine | US-06 | Task completion rate ≥ 80% | Chạy 500 task tự động, log kết quả | To verify |
| **BO-01** | NFR-01a VLM inference ≤ 8s | US-03 | P95 inference latency ≤ 8s | Đo latency 100 lần inference, lấy P95 | To verify |
| **BO-02** Giảm lỗi < 5% | FR-02 Nhận dạng VLM | US-01, US-02 | False positive rate < 5% | Thử 20 cặp đối tượng giống nhau, đếm nhầm | To verify |
| **BO-02** | FR-05 Log đầy đủ | US-11 | 100% task có log entry | Kiểm tra DB/CSV sau 100 task | To verify |
| **BO-03** Zero re-configuration | FR-01 Nhận lệnh NL | US-01, US-03 | 0 giờ cấu hình khi thay đổi layout | Thay đổi layout 3 lần, đếm giờ IT | To verify |
| **BO-04** Zero collision | FR-03 Obstacle avoidance | US-05, US-07, US-08 | 0 collision / 500 task | Đặt 10 loại chướng ngại vật khác nhau, chạy 50 task mỗi loại | To verify |
| **BO-04** | NFR-03a Dừng ≤ 18cm | US-05 | Min stop distance ≥ 15cm | Đo khoảng cách dừng 30 lần với vật cản tĩnh | To verify |
| **BO-04** | NFR-03c E-stop hardware | US-07 | E-stop response ≤ 200ms | Bấm e-stop 20 lần, đo thời gian dừng motor | To verify |
| **BO-05** ROI ≤ 18 tháng | NFR-02a Uptime ≥ 90% | US-13 | Uptime % / ca | Monitor 10 ca 8h liên tiếp, log downtime | To verify |
| **BO-05** | NFR-04a Onboard ≤ 30 phút | US-14 | Onboard time | Đo thời gian training 3 người mới | To verify |

---

## Bảng tóm tắt Coverage

| Business Objective | Số FR/NFR liên kết | Số User Story | Covered? |
|---|---|---|---|
| BO-01 Giảm thời gian task | 4 | US-01, US-02, US-03, US-06 | ✅ |
| BO-02 Giảm lỗi định vị | 2 | US-01, US-02, US-11 | ✅ |
| BO-03 Zero re-configuration | 1 | US-01, US-03 | ✅ |
| BO-04 Zero collision | 3 | US-05, US-07, US-08 | ✅ |
| BO-05 ROI ≤ 18 tháng | 2 | US-13, US-14 | ✅ |

**Coverage rate: 5/5 Business Objectives được cover = 100%**

---

## Bảng truy xuất FR → Evidence

| FR ID | Tên | User Story | Module Code | Test Evidence |
|--------|-----|------------|-------------|---------------|
| FR-01 | Nhận lệnh NL | US-01, US-02, US-03, US-04 | `language_interface.py` | Integration test: 100 lệnh mẫu tiếng Việt + Anh |
| FR-02 | Nhận dạng VLM | US-01, US-02 | `vlm_planner.py`, `vlm_utils.py` | Benchmark: 150 scene × 3 điều kiện ánh sáng |
| FR-03 | Obstacle avoidance | US-05, US-06, US-08 | `wander.py` (safety loop) | Safety test: 10 loại chướng ngại vật |
| FR-04 | State machine | US-01–US-08 | `wander.py` | State transition test: 500 task end-to-end |
| FR-05 | Log đầy đủ | US-09, US-10, US-11 | Log node (ROS 2 bag / CSV) | Audit: export CSV sau 10 ca vận hành |
| FR-06 | Anti-stuck recovery | US-06 | `wander.py` (recovery logic) | Recovery test: 30 stuck scenarios |

---

## Bảng truy xuất NFR → Evidence

| NFR ID | Tên | Ngưỡng | Test Method | Expected Result |
|--------|-----|--------|-------------|-----------------|
| NFR-01a | VLM latency | ≤ 8s | `time.perf_counter()` quanh inference call | P95 ≤ 8s trên RTX 3060 |
| NFR-01b | Safety loop freq | ≥ 50 Hz | ROS 2 topic rate monitor | `ros2 topic hz /safety_status` ≥ 50 Hz |
| NFR-01c | Avg task time | ≤ 120s | Log timestamp IDLE→COMPLETED | Mean ≤ 120s trên 100 task |
| NFR-02a | Uptime | ≥ 90% | Uptime monitor script | 10 ca × 8h, downtime ≤ 48 phút/ca |
| NFR-02b | Task completion | ≥ 80% | Log COMPLETED vs FAILED | ≥ 400/500 task COMPLETED |
| NFR-03a | Stop distance | ≤ 18cm | LiDAR distance at stop event | Min distance ≥ 15cm trong tất cả log |
| NFR-03c | E-stop response | ≤ 200ms | Oscilloscope / timestamp | 20/20 lần ≤ 200ms |
| NFR-04a | Onboard time | ≤ 30 min | Đồng hồ bấm tay | 3 người mới ≤ 30 phút mỗi người |
| NFR-04b | Cold start | ≤ 3 min | `time run_walle.sh` | 5 lần khởi động ≤ 3 phút mỗi lần |
