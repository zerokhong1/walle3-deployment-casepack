# 01. Tóm tắt điều hành (Executive Summary)

**Dự án:** WallE3-VLM – Robot hỗ trợ kho bãi bằng ngôn ngữ tự nhiên  
**Phiên bản tài liệu:** 1.0  
**Ngày:** 2026-04-17  
**Tác giả:** Deployment Casepack Team

---

## 1. Bối cảnh

WallE3-VLM là một robot tự hành (autonomous ground robot) được xây dựng trên nền tảng ROS 2 Jazzy, tích hợp mô hình thị giác-ngôn ngữ (VLM) **Qwen2.5-VL-3B-Instruct** chạy hoàn toàn local trên GPU. Hệ thống cho phép vận hành robot thông qua lệnh ngôn ngữ tự nhiên (tiếng Anh và tiếng Việt) mà **không cần lập trình waypoint thủ công**.

Repo kỹ thuật gốc: [walle3-vlm](https://github.com/zerokhong1/walle3-vlm)

---

## 2. Vấn đề kinh doanh (Business Problem)

| # | Vấn đề | Tác động |
|---|--------|----------|
| 1 | Nhân viên kho mất thời gian di chuyển để tìm/lấy hàng trong khu vực staging | Giảm thông lượng (throughput) và tăng mệt mỏi lao động |
| 2 | Waypoint-based robots đòi hỏi cấu hình cứng, mất linh hoạt khi layout thay đổi | Chi phí tái cấu hình cao và downtime tăng |
| 3 | Chi phí triển khai robot thương mại (Boston Dynamics, ABB) vượt ngưỡng ngân sách SME | Rào cản tiếp cận tự động hóa cho doanh nghiệp vừa và nhỏ |

---

## 3. Giải pháp đề xuất

**Phạm vi Phase 1:** Triển khai WallE3 trong **khu vực kho/staging có ranh giới rõ ràng** (bounded cell, 6×6 m đến 12×12 m) để thực hiện nhiệm vụ **tìm kiếm và tiếp cận đối tượng** theo lệnh ngôn ngữ tự nhiên.

**Cơ chế hoạt động cốt lõi:**
1. Người dùng ra lệnh: *"Đi đến thùng màu cam"* / *"Go to the orange box"*
2. VLM phân tích scene từ camera → xác định mục tiêu
3. Safety loop 50 Hz kiểm tra LiDAR và camera → phát hiện chướng ngại vật
4. State machine 6 trạng thái điều phối di chuyển và xác nhận

**Điểm khác biệt so với giải pháp thị trường:**

| Tiêu chí | WallE3-VLM | Robot waypoint truyền thống |
|----------|------------|-----------------------------|
| Cấu hình ban đầu | Lệnh ngôn ngữ tự nhiên | Mapping + waypoint setup |
| Thích nghi layout | Tự động (VLM re-plan) | Tái cấu hình thủ công |
| Chi phí hardware | GPU consumer-grade (~$400) | Industrial PLC/sensor suite |
| Ngôn ngữ điều khiển | Tiếng Anh & Việt | Phần mềm độc quyền |

---

## 4. Phạm vi Phase 1 (In/Out of Scope)

### Trong phạm vi
- Tìm kiếm và tiếp cận đối tượng theo nhận dạng visual (màu sắc, hình dạng, nhãn)
- Điều hướng tránh chướng ngại vật (LiDAR + camera thấp)
- Giao tiếp lệnh bằng ngôn ngữ tự nhiên
- Báo cáo trạng thái đơn giản (hoàn thành / thất bại / cần trợ giúp)

### Ngoài phạm vi (Phase 2+)
- Thao tác vật lý (pick & place)
- Tích hợp WMS / ERP
- Vận hành đa robot đồng thời (multi-agent)
- Điều hướng ngoài trời / đa tầng

---

## 5. Chỉ số thành công Phase 1

| KPI | Baseline | Mục tiêu Phase 1 | Cách đo |
|-----|----------|------------------|---------|
| Tỷ lệ hoàn thành nhiệm vụ | N/A (thủ công) | ≥ 80% | Số task COMPLETED / tổng task |
| Thời gian tìm đối tượng | ~90 giây (người) | ≤ 120 giây (robot) | Thời gian từ lệnh → COMPLETED |
| Số lần va chạm | N/A | 0 va chạm/100 task | Log safety loop |
| Uptime hệ thống | N/A | ≥ 90%/ca 8h | Monitoring node |
| Thời gian onboard vận hành viên | N/A | ≤ 30 phút | Checklist đào tạo |

---

## 6. Tóm tắt ROI (3 kịch bản)

| Kịch bản | Giả định | Payback Period |
|----------|----------|----------------|
| Thận trọng (Conservative) | 1 robot, 1 ca, hiệu quả +15% | 24 tháng |
| Cơ sở (Base) | 1 robot, 2 ca, hiệu quả +25% | 14 tháng |
| Lạc quan (Optimistic) | 2 robot, 2 ca, hiệu quả +35% | 9 tháng |

> Chi tiết: xem [model/WALLE3_Deployment_ROI_Model.xlsx](../model/WALLE3_Deployment_ROI_Model.xlsx)

---

## 7. Khuyến nghị

1. **Triển khai pilot 60 ngày** tại 1 khu staging nội bộ với 2–3 vận hành viên.
2. Đặt **GPU workstation** (RTX 3060 12 GB trở lên) làm on-premise inference node.
3. Thiết lập **KPI dashboard** để theo dõi task completion rate và safety events theo ca.
4. Sau pilot, đánh giá khả năng mở rộng tích hợp WMS (Phase 2).
