# 09. Nguồn tham khảo & Ghi chú (Sources and Notes)

---

## 1. Nguồn kỹ thuật chính

| # | Nguồn | Liên kết | Sử dụng trong |
|---|-------|----------|---------------|
| 1 | WallE3-VLM GitHub Repository | https://github.com/zerokhong1/walle3-vlm | Toàn bộ casepack |
| 2 | Qwen2.5-VL Model Card (HuggingFace) | https://huggingface.co/Qwen/Qwen2.5-VL-3B-Instruct | Thông số kỹ thuật VLM |
| 3 | ROS 2 Jazzy Documentation | https://docs.ros.org/en/jazzy/ | Kiến trúc hệ thống |
| 4 | Gazebo Harmonic Documentation | https://gazebosim.org/docs/harmonic/ | Môi trường mô phỏng |
| 5 | BitsAndBytes INT4 Quantization | https://github.com/TimDettmers/bitsandbytes | Kỹ thuật tối ưu VRAM |

---

## 2. Tham chiếu tiêu chuẩn & framework

| # | Tiêu chuẩn / Framework | Áp dụng vào |
|---|------------------------|-------------|
| 1 | ANSI/RIA R15.08 – Industrial Mobile Robots Safety | NFR-03, Risk R-02, Compliance CL-03 |
| 2 | ISO 10218 – Robot Safety for Industrial Environments | Compliance checklist tổng quát |
| 3 | PDPA (Vietnam) / GDPR (EU) considerations | Compliance CL-06, CL-07, Risk R-07 |
| 4 | Agile / Scrum framework | Cấu trúc User Stories, Sprint planning |
| 5 | Business Requirements Document (BRD) format (IIBA BABOK) | Cấu trúc doc 03 |
| 6 | BPMN 2.0 notation | Sơ đồ process flow doc 04 |

---

## 3. Benchmark & dữ liệu so sánh thị trường

| # | Nguồn | Dữ liệu sử dụng |
|---|-------|-----------------|
| 1 | Warehouse robotics market report (MHI Annual Industry Report 2024) | Tỷ lệ adoption, ROI benchmark |
| 2 | Boston Dynamics Spot pricing (public information) | So sánh chi phí hardware trong Executive Summary |
| 3 | Warehouse worker productivity benchmarks (WERC DC Measures survey) | Baseline thời gian pick/locate task (60–120s) |

---

## 4. Giả định tổng hợp (Synthetic Assumptions)

> **Lưu ý quan trọng:** Các con số ROI, chi phí, và năng suất trong casepack này là **giả định tổng hợp** dùng cho mục đích lập kế hoạch kịch bản (scenario planning). Chúng không đại diện cho kết quả thực tế của bất kỳ doanh nghiệp cụ thể nào.

| Giả định | Giá trị | Cơ sở |
|----------|---------|-------|
| Lương nhân viên kho | 8,000,000 VND/tháng | Tham chiếu mức lương thị trường VN 2025 |
| Số task/ca nhân viên | 50 task × 8h ca | Ước tính thực tế kho quy mô vừa |
| Thời gian tiết kiệm/task | 30–45 giây | (90s thủ công) - (60s robot avg) |
| Chi phí GPU workstation | 15,000,000 VND | RTX 3060 12GB market price |
| Chi phí robot hardware | 12,000,000 VND | BOM ước tính dựa trên components |
| Uptime mục tiêu | 90%/ca | Benchmark robot warehouse industry |
| Thời gian onboard | 30 phút | Conservative estimate cho non-technical user |

---

## 5. Giới hạn và điều kiện (Limitations & Caveats)

1. **Hiệu suất VLM phụ thuộc vào điều kiện ánh sáng** – kết quả trong môi trường ánh sáng < 200 lux chưa được kiểm chứng đầy đủ.

2. **State machine hiện tại chưa có multi-robot coordination** – casepack này chỉ áp dụng cho 1 robot đơn lẻ.

3. **Chưa có integration với WMS/ERP** – Phase 1 vận hành độc lập, không kết nối hệ thống quản lý kho hiện có.

4. **Mô hình VLM có thể fail với đối tượng trông giống nhau** – cần thêm contextual information (ví dụ: vị trí tương đối, số hiệu thùng).

5. **Chi phí fine-tuning VLM trên dữ liệu kho nội bộ chưa được tính vào ROI model** – đây là chi phí tiềm ẩn nếu accuracy không đạt target.

---

## 6. Lịch sử tài liệu

| Phiên bản | Ngày | Tác giả | Thay đổi |
|-----------|------|---------|----------|
| 0.1 | 2026-04-17 | Deployment Casepack Team | Khởi tạo toàn bộ casepack |
| 1.0 | 2026-04-17 | Deployment Casepack Team | Hoàn thiện Phase 1 |
