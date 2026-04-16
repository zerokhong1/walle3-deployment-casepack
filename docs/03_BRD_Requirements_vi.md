# 03. Tài liệu yêu cầu kinh doanh (BRD – Business Requirements Document)

**Dự án:** WallE3-VLM Pilot Deployment  
**Phiên bản:** 1.0  
**Ngày:** 2026-04-17

---

## 1. Mục tiêu kinh doanh (Business Objectives)

| ID | Mục tiêu | Chỉ số đo lường |
|----|----------|-----------------|
| BO-01 | Giảm thời gian nhân viên đi tìm/lấy hàng trong staging zone | Thời gian task trung bình ≤ 120 giây |
| BO-02 | Giảm lỗi định vị thủ công (sai vị trí, sai đối tượng) | Tỷ lệ lỗi < 5% / 100 task |
| BO-03 | Không phát sinh chi phí waypoint re-configuration khi layout thay đổi | 0 giờ cấu hình lại / lần thay đổi layout |
| BO-04 | Đảm bảo an toàn cho người và hàng hóa trong khu vực | 0 va chạm / 100 task vận hành |
| BO-05 | Chứng minh ROI trong 18 tháng | Payback ≤ 18 tháng (kịch bản cơ sở) |

---

## 2. Yêu cầu chức năng (Functional Requirements)

### FR-01 – Nhận lệnh ngôn ngữ tự nhiên

| Trường | Nội dung |
|--------|----------|
| ID | FR-01 |
| Mô tả | Hệ thống phải nhận lệnh bằng văn bản hoặc giọng nói (tiếng Anh & Việt) để xác định đối tượng mục tiêu |
| Nguồn gốc | BO-03 |
| Độ ưu tiên | Phải có (Must Have) |
| Tiêu chí chấp nhận | Hệ thống phân tích đúng đối tượng mục tiêu từ lệnh trong ≥ 85% trường hợp thử nghiệm |

### FR-02 – Nhận dạng đối tượng bằng VLM

| Trường | Nội dung |
|--------|----------|
| ID | FR-02 |
| Mô tả | Hệ thống phải sử dụng camera RGB và Qwen2.5-VL để xác định bounding box của đối tượng mục tiêu trong scene |
| Nguồn gốc | BO-01, BO-02 |
| Độ ưu tiên | Phải có (Must Have) |
| Tiêu chí chấp nhận | Tỷ lệ nhận dạng đúng ≥ 80% trong điều kiện ánh sáng kho (300–500 lux) |

### FR-03 – Điều hướng tránh chướng ngại vật

| Trường | Nội dung |
|--------|----------|
| ID | FR-03 |
| Mô tả | Hệ thống phải phát hiện và tránh chướng ngại vật ≥ 18 cm sử dụng LiDAR 2D và camera thấp |
| Nguồn gốc | BO-04 |
| Độ ưu tiên | Phải có (Must Have) |
| Tiêu chí chấp nhận | 0 va chạm trong toàn bộ thử nghiệm pilot 60 ngày |

### FR-04 – State machine 6 trạng thái

| Trường | Nội dung |
|--------|----------|
| ID | FR-04 |
| Mô tả | Hệ thống phải điều phối nhiệm vụ qua 6 trạng thái: IDLE → PLANNING → SEARCHING → APPROACHING → CONFIRMING → COMPLETED |
| Nguồn gốc | BO-01 |
| Độ ưu tiên | Phải có (Must Have) |
| Tiêu chí chấp nhận | Mỗi trạng thái chuyển đổi đúng theo điều kiện; timeout recovery khi bị kẹt |

### FR-05 – Báo cáo trạng thái và log

| Trường | Nội dung |
|--------|----------|
| ID | FR-05 |
| Mô tả | Hệ thống phải ghi log đầy đủ cho mỗi task: trạng thái, thời gian, kết quả, lý do thất bại |
| Nguồn gốc | BO-02, BO-05 |
| Độ ưu tiên | Phải có (Must Have) |
| Tiêu chí chấp nhận | Log CSV/JSON có thể xuất được sau mỗi ca; retention ≥ 30 ngày |

### FR-06 – Anti-stuck recovery

| Trường | Nội dung |
|--------|----------|
| ID | FR-06 |
| Mô tả | Khi robot bị kẹt > 10 giây, hệ thống tự động thực hiện maneuver thoát và thử lại tối đa 3 lần |
| Nguồn gốc | BO-01 |
| Độ ưu tiên | Nên có (Should Have) |
| Tiêu chí chấp nhận | Recovery thành công ≥ 70% trường hợp kẹt nhẹ |

---

## 3. Yêu cầu phi chức năng (Non-Functional Requirements)

### NFR-01 – Hiệu năng (Performance)

| ID | Yêu cầu | Ngưỡng |
|----|---------|--------|
| NFR-01a | Thời gian VLM inference | ≤ 8 giây / lần |
| NFR-01b | Tần số safety loop | ≥ 50 Hz (20 ms cycle) |
| NFR-01c | Thời gian hoàn thành task trung bình | ≤ 120 giây từ lệnh → COMPLETED |

### NFR-02 – Độ tin cậy (Reliability)

| ID | Yêu cầu | Ngưỡng |
|----|---------|--------|
| NFR-02a | Uptime hệ thống | ≥ 90% trong ca 8 giờ |
| NFR-02b | Tỷ lệ task completion | ≥ 80% tổng task nhận được |
| NFR-02c | MTBF (Mean Time Between Failures) | ≥ 4 giờ |

### NFR-03 – An toàn (Safety)

| ID | Yêu cầu | Ngưỡng |
|----|---------|--------|
| NFR-03a | Khoảng cách dừng khẩn cấp | ≤ 0.18 m từ chướng ngại vật |
| NFR-03b | Tốc độ tối đa trong bounded cell | ≤ 0.5 m/s |
| NFR-03c | Emergency stop hardware | Nút dừng khẩn cấp vật lý bắt buộc |

### NFR-04 – Khả năng vận hành (Operability)

| ID | Yêu cầu | Ngưỡng |
|----|---------|--------|
| NFR-04a | Thời gian onboard vận hành viên | ≤ 30 phút |
| NFR-04b | Thời gian khởi động hệ thống (cold start) | ≤ 3 phút |
| NFR-04c | Khả năng vận hành không cần IT support | Vận hành viên không cần kỹ năng lập trình |

### NFR-05 – Bảo trì (Maintainability)

| ID | Yêu cầu | Ngưỡng |
|----|---------|--------|
| NFR-05a | Cập nhật model weight | Không cần rebuild Docker image |
| NFR-05b | Thời gian chẩn đoán lỗi | ≤ 15 phút với log hệ thống |
| NFR-05c | Tài liệu SOP | Đầy đủ cho 5 tình huống phổ biến nhất |

---

## 4. Ràng buộc (Constraints)

| ID | Loại | Mô tả |
|----|------|-------|
| CON-01 | Kỹ thuật | Chạy hoàn toàn offline – không có kết nối cloud inference |
| CON-02 | Phần cứng | GPU tối thiểu: NVIDIA RTX 3060 12 GB hoặc tương đương |
| CON-03 | Môi trường | Chỉ vận hành trong indoor, bounded cell, sàn phẳng |
| CON-04 | Ngân sách | Chi phí phần cứng pilot ≤ 50 triệu VND |
| CON-05 | Pháp lý | Không lưu trữ hình ảnh nhân viên quá 24 giờ (PDPA) |

---

## 5. Giả định (Assumptions)

| ID | Giả định |
|----|----------|
| ASS-01 | Khu vực staging đã được đánh dấu ranh giới rõ ràng (băng dính sàn / barrier) |
| ASS-02 | Các đối tượng mục tiêu có đặc trưng visual phân biệt được (màu sắc, hình dạng, nhãn) |
| ASS-03 | Ánh sáng kho ≥ 200 lux trong toàn bộ khu vực vận hành |
| ASS-04 | Có ít nhất 1 người vận hành giám sát trong ca |
| ASS-05 | Mạng LAN nội bộ khả dụng để kết nối GPU workstation và robot |

---

## 6. Tiêu chí chấp nhận pilot (Pilot Acceptance Criteria)

| ID | Tiêu chí | Pass/Fail |
|----|----------|-----------|
| AC-01 | Task completion rate ≥ 80% trong 500 task thử nghiệm | Pass nếu ≥ 80% |
| AC-02 | 0 va chạm trong toàn bộ thời gian pilot | Pass nếu = 0 |
| AC-03 | Thời gian task trung bình ≤ 120 giây | Pass nếu ≤ 120 s |
| AC-04 | Uptime ≥ 90% trong 10 ca vận hành liên tiếp | Pass nếu ≥ 90% |
| AC-05 | NPS vận hành viên ≥ 7/10 | Pass nếu ≥ 7 |
