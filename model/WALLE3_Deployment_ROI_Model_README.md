# WALLE3 Deployment ROI Model

> File Excel `WALLE3_Deployment_ROI_Model.xlsx` cần được tạo bằng spreadsheet tool (Excel / LibreOffice Calc / Google Sheets).  
> File này mô tả cấu trúc và công thức để bạn tạo lại.

---

## Cấu trúc workbook (4 sheets)

### Sheet 1: Assumptions

| Parameter | Conservative | Base | Optimistic | Unit |
|-----------|-------------|------|------------|------|
| Số robot triển khai | 1 | 1 | 2 | robot |
| Số ca vận hành/ngày | 1 | 2 | 2 | ca |
| Ngày vận hành/năm | 250 | 250 | 250 | ngày |
| Task/ca hiện tại (thủ công) | 50 | 50 | 50 | task |
| Thời gian/task hiện tại | 90 | 90 | 90 | giây |
| Task completion rate robot | 78% | 82% | 87% | % |
| Thời gian/task robot | 110 | 95 | 80 | giây |
| Lương nhân viên kho | 8,000,000 | 8,000,000 | 8,000,000 | VND/tháng |
| % thời gian tiết kiệm được dùng cho việc khác | 60% | 75% | 85% | % |
| Chi phí hardware (1 lần) | 27,000,000 | 27,000,000 | 54,000,000 | VND |
| Chi phí vận hành hàng năm | 5,000,000 | 4,000,000 | 8,000,000 | VND/năm |
| Chi phí bảo trì hàng năm | 2,000,000 | 1,500,000 | 3,000,000 | VND/năm |

### Sheet 2: Annual Savings Calculation

```
Công thức tính tiết kiệm hàng năm:

Tasks/năm = Tasks/ca × Ca/ngày × Ngày/năm × Completion rate
Thời gian tiết kiệm/task = Thời gian thủ công - Thời gian robot
Thời gian tiết kiệm tổng (giờ) = Tasks/năm × Thời gian tiết kiệm/task / 3600
Giá trị tiết kiệm = Thời gian tiết kiệm × (Lương/giờ) × % productive reuse

Lương/giờ = Lương tháng / (22 ngày × 8 giờ)
```

| Metric | Conservative | Base | Optimistic |
|--------|-------------|------|------------|
| Tasks/năm | 12,500 | 33,200 | 76,440 |
| Thời gian tiết kiệm/task (s) | 20 | 35 | 55 |
| Tổng thời gian tiết kiệm (giờ/năm) | ~70 | ~323 | ~1,168 |
| Lương/giờ (VND) | ~45,455 | ~45,455 | ~45,455 |
| Giá trị tiết kiệm/năm (VND) | ~1,900,000 | ~11,000,000 | ~45,000,000 |

### Sheet 3: ROI Model (5-year projection)

| Năm | Conservative | Base | Optimistic |
|-----|-------------|------|------------|
| Year 0 (Investment) | -27,000,000 | -27,000,000 | -54,000,000 |
| Year 1 | +1,900,000 | +11,000,000 | +45,000,000 |
| Year 2 | +1,900,000 | +11,000,000 | +45,000,000 |
| Year 3 | +1,900,000 | +11,000,000 | +45,000,000 |
| Year 4 | +1,900,000 | +11,000,000 | +45,000,000 |
| Year 5 | +1,900,000 | +11,000,000 | +45,000,000 |
| **Payback Period** | **~24 tháng** | **~14 tháng** | **~9 tháng** |
| **5-year NPV (10% discount)** | **-18.8M** | **+14.7M** | **+116.8M** |

### Sheet 4: Sensitivity Analysis

Bảng phân tích độ nhạy (Sensitivity) theo 2 biến:
- X-axis: Task completion rate (60% → 95%)
- Y-axis: Số ca/ngày (1 → 3)
- Value: Payback period (tháng)

---

## Ghi chú quan trọng

- Tất cả số liệu là **giả định tổng hợp** dùng cho scenario planning
- Không phản ánh kết quả thực tế của bất kỳ deployment cụ thể nào
- Điều chỉnh Sheet 1 (Assumptions) theo dữ liệu thực tế của tổ chức bạn
- NPV tính với discount rate 10%/năm; điều chỉnh theo WACC thực tế của công ty
