# 02. Ưu tiên hóa Use Case (Use Case Prioritization)

**Phương pháp:** Ma trận tính điểm có trọng số (Weighted Scoring Matrix)  
**Phạm vi đánh giá:** 6 use case ứng viên cho WallE3-VLM

---

## 1. Tiêu chí và trọng số

| # | Tiêu chí | Trọng số |
|---|----------|----------|
| C1 | Giá trị kinh doanh (Business Value) | 25% |
| C2 | Khả thi kỹ thuật trong 60 ngày (Technical Feasibility) | 25% |
| C3 | Mức độ sẵn sàng của hệ thống hiện tại (Readiness) | 20% |
| C4 | Rủi ro triển khai thấp (Low Deployment Risk) | 15% |
| C5 | Thời gian hoàn vốn (Payback Speed) | 15% |

**Thang điểm:** 1 (thấp) → 5 (cao)

---

## 2. Ma trận tính điểm

| Use Case | C1 ×0.25 | C2 ×0.25 | C3 ×0.20 | C4 ×0.15 | C5 ×0.15 | **Tổng** |
|----------|-----------|-----------|-----------|-----------|-----------|----------|
| **UC-01** Tìm & tiếp cận đối tượng trong staging zone | 5×0.25=1.25 | 5×0.25=1.25 | 5×0.20=1.00 | 4×0.15=0.60 | 4×0.15=0.60 | **4.70** |
| **UC-02** Hộ tống (escort) nhân viên theo tuyến cố định | 3×0.25=0.75 | 4×0.25=1.00 | 3×0.20=0.60 | 4×0.15=0.60 | 3×0.15=0.45 | **3.40** |
| **UC-03** Kiểm kê hàng hóa tự động (inventory audit) | 4×0.25=1.00 | 3×0.25=0.75 | 2×0.20=0.40 | 3×0.15=0.45 | 3×0.15=0.45 | **3.05** |
| **UC-04** Phân phối nội bộ (intra-facility delivery) | 4×0.25=1.00 | 3×0.25=0.75 | 2×0.20=0.40 | 2×0.15=0.30 | 3×0.15=0.45 | **2.90** |
| **UC-05** Giám sát an toàn & phát hiện bất thường | 3×0.25=0.75 | 3×0.25=0.75 | 2×0.20=0.40 | 3×0.15=0.45 | 2×0.15=0.30 | **2.65** |
| **UC-06** Hướng dẫn khách tham quan khu vực sản xuất | 2×0.25=0.50 | 4×0.25=1.00 | 2×0.20=0.40 | 3×0.15=0.45 | 2×0.15=0.30 | **2.65** |

---

## 3. Phân tích chi tiết – Use Case được chọn: UC-01

### 3.1 Mô tả use case

**Tên:** Tìm kiếm và tiếp cận đối tượng trong khu vực staging  
**Actor:** Nhân viên kho / vận hành viên  
**Kích hoạt:** Lệnh ngôn ngữ tự nhiên  
**Kết thúc:** Robot tiếp cận đối tượng mục tiêu trong vòng 0.5 m và xác nhận

**Luồng cơ bản:**
1. Nhân viên nói hoặc gõ: *"Đi đến thùng màu xanh bên trái"*
2. `language_interface.py` nhận lệnh và gửi đến VLM planner
3. VLM phân tích hình ảnh camera → xác định bounding box mục tiêu
4. State machine chuyển sang SEARCHING → APPROACHING
5. Safety loop 50 Hz liên tục kiểm tra LiDAR và camera
6. Robot dừng khi còn 0.5 m từ mục tiêu → state CONFIRMING → COMPLETED
7. Hệ thống thông báo hoàn thành (âm thanh + log)

**Luồng thay thế:**
- A1: Không nhận dạng được mục tiêu → state SEARCHING, robot quét 360°, thử lại 2 lần
- A2: Phát hiện chướng ngại vật → tạm dừng, tìm đường vòng
- A3: Sau 3 lần thất bại → state IDLE, yêu cầu lệnh mới từ người dùng

### 3.2 Tại sao UC-01 phù hợp nhất

| Lý do | Chi tiết |
|-------|----------|
| Hệ thống đã sẵn sàng | State machine 6 trạng thái + VLM planner + safety loop đã được implement trong `walle3-vlm` |
| Phạm vi rõ ràng | Bounded cell, không cần tích hợp WMS hay multi-floor navigation |
| Dễ đo lường | Task completion rate, collision count, task duration là KPI trực tiếp |
| Rủi ro thấp | Môi trường có kiểm soát, không có người đi lại không có kế hoạch |
| ROI nhanh | Tiết kiệm thời gian nhân viên ngay từ ngày đầu vận hành |

---

## 4. Lộ trình use case (Use Case Roadmap)

```
Phase 1 (0-3 tháng):   UC-01 ← CHỌN
Phase 2 (3-6 tháng):   UC-03 (inventory audit – cần thêm cảm biến barcode)
Phase 3 (6-12 tháng):  UC-04 (delivery – cần tích hợp WMS API)
Phase 4 (12+ tháng):   UC-05 (monitoring – cần multi-robot coordination)
```

---

## 5. Use case loại bỏ và lý do

| Use Case | Lý do loại bỏ |
|----------|---------------|
| UC-02 Escort | Giá trị kinh doanh thấp hơn, không khai thác được VLM |
| UC-05 Giám sát | Cần thêm camera coverage, không nằm trong hardware hiện tại |
| UC-06 Hướng dẫn khách | Scope không liên quan đến logistics / warehouse operations |
