# 07. Quản lý rủi ro & Tuân thủ (Risk Register & Compliance)

---

## 1. Risk Register

**Thang đánh giá:**
- **Khả năng (Likelihood):** 1=Hiếm, 2=Không chắc, 3=Có thể, 4=Rất có thể, 5=Gần như chắc
- **Tác động (Impact):** 1=Không đáng kể, 2=Nhỏ, 3=Trung bình, 4=Lớn, 5=Nghiêm trọng
- **Risk Score = Likelihood × Impact**
- **Mức độ:** Xanh (1-4), Vàng (5-12), Đỏ (13-25)

| ID | Danh mục | Mô tả rủi ro | L | I | Score | Mức | Biện pháp giảm thiểu | Kế hoạch dự phòng | Chủ sở hữu |
|----|----------|--------------|---|---|-------|-----|----------------------|-------------------|------------|
| R-01 | Kỹ thuật | VLM nhận dạng sai đối tượng do ánh sáng kém | 3 | 3 | 9 | Vàng | Cài đặt đèn LED bổ sung, test ở 3 mức ánh sáng | Fallback sang YOLOv8 detection | Kỹ sư hệ thống |
| R-02 | An toàn | Robot va chạm với người hoặc hàng hóa | 2 | 5 | 10 | Vàng | Safety loop 50Hz, giới hạn tốc độ 0.5m/s, e-stop vật lý | Dừng toàn bộ vận hành, điều tra nguyên nhân | An toàn lao động |
| R-03 | Kỹ thuật | GPU overheating dẫn đến throttling inference | 3 | 3 | 9 | Vàng | Giám sát nhiệt độ GPU, cài đặt alert > 80°C | Hạn chế tần suất inference tạm thời | Kỹ sư hệ thống |
| R-04 | Vận hành | Robot bị kẹt trong tình huống không lường trước | 3 | 2 | 6 | Vàng | Anti-stuck recovery logic, timeout + retry 3 lần | Vận hành viên can thiệp thủ công | Vận hành viên |
| R-05 | Kỹ thuật | Mất kết nối WiFi giữa robot và GPU workstation | 2 | 4 | 8 | Vàng | Watchdog timer, auto-reconnect, LAN cable backup | Robot dừng an toàn, chờ kết nối lại | Kỹ sư hệ thống |
| R-06 | Kinh doanh | Nhân viên phản đối do lo ngại mất việc | 3 | 3 | 9 | Vàng | Change management: truyền thông rõ robot hỗ trợ, không thay thế | Điều chỉnh scope sau phản hồi | Quản lý kho |
| R-07 | Pháp lý/Bảo mật | Camera ghi hình nhân viên vi phạm quyền riêng tư | 2 | 4 | 8 | Vàng | Không lưu trữ hình ảnh > 24h, thông báo nhân viên, buffer chỉ để inference | Xem xét lại policy lưu trữ | IT / Legal |
| R-08 | Phần cứng | Pin robot hết giữa ca vận hành | 4 | 2 | 8 | Vàng | Monitor pin, alert < 20%, trạm sạc dự phòng | Dừng task, về trạm sạc tự động | Vận hành viên |
| R-09 | Kỹ thuật | Qwen2.5-VL model lỗi thời so với yêu cầu mới | 2 | 2 | 4 | Xanh | Cơ chế swap model weight không cần rebuild | Fine-tune trên dữ liệu kho nội bộ | Kỹ sư AI |
| R-10 | Dự án | Pilot vượt thời gian 60 ngày | 3 | 2 | 6 | Vàng | Sprint planning chặt chẽ, buffer 1 sprint | Điều chỉnh scope Phase 1, dời Phase 2 | PM |

---

## 2. Risk Heatmap

```
          | Không đáng kể(1) | Nhỏ(2) | Trung bình(3) | Lớn(4) | Nghiêm trọng(5)
----------|-----------------|--------|---------------|--------|----------------
Hiếm(1)  |                 |        |               |        |
Ít xảy ra|                 |        |               |        |
Có thể(3)|                 | R-04   | R-01,R-03,    | R-05,  |
Rất có   |                 | R-08   | R-06,R-09*    | R-07   |
thể(4)   |                 |        |               |        |
Gần chắc |                 |        |               |        |

R-02 (2×5=10) = Vàng – cần ưu tiên xử lý nhất
R-09 (2×2=4) = Xanh – chấp nhận được
```

**Ưu tiên xử lý:** R-02 > R-01 = R-03 = R-05 = R-06 = R-07 > R-04 = R-08 = R-10

---

## 3. Tuân thủ (Compliance Checklist)

### 3.1 An toàn lao động & Thiết bị

| # | Yêu cầu | Trạng thái | Ghi chú |
|---|---------|------------|---------|
| CL-01 | Nút dừng khẩn cấp (E-stop) vật lý dễ tiếp cận | Cần thực hiện | Gắn trên robot + remote |
| CL-02 | Biển cảnh báo khu vực robot hoạt động | Cần thực hiện | "CAUTION: Autonomous Robot Operating" |
| CL-03 | Giới hạn tốc độ theo ANSI/RIA R15.08 (robot di động) | Cần xem xét | ≤ 0.5 m/s đã thực hiện |
| CL-04 | Ranh giới khu vực vận hành được đánh dấu rõ ràng | Cần thực hiện | Băng dính sàn màu vàng |
| CL-05 | Kiểm tra an toàn định kỳ hàng tuần | Cần thực hiện | Checklist tuần |

### 3.2 Bảo vệ dữ liệu cá nhân (PDPA / GDPR considerations)

| # | Yêu cầu | Trạng thái | Ghi chú |
|---|---------|------------|---------|
| CL-06 | Không lưu trữ hình ảnh có nhận diện được khuôn mặt > 24h | Cần thực hiện | Cấu hình rolling buffer |
| CL-07 | Thông báo nhân viên về camera thu thập dữ liệu | Cần thực hiện | Bảng thông báo + ký cam kết |
| CL-08 | VLM inference chỉ dùng frame hiện tại, không aggregate profile | Đã thực hiện | Local inference, no cloud |
| CL-09 | Log task không chứa thông tin nhận diện cá nhân | Cần kiểm tra | Chỉ log state, time, result |

### 3.3 An toàn phần mềm & Mạng

| # | Yêu cầu | Trạng thái | Ghi chú |
|---|---------|------------|---------|
| CL-10 | Không có kết nối internet trong quá trình inference | Đã thực hiện | Local model, no API calls |
| CL-11 | ROS 2 communication giới hạn trong LAN nội bộ | Cần thực hiện | Cấu hình firewall |
| CL-12 | Kiểm soát truy cập vật lý GPU workstation | Cần thực hiện | Tủ khóa server |
| CL-13 | Backup model weight và config định kỳ | Cần thực hiện | Weekly backup to NAS |

---

## 4. Kế hoạch ứng phó sự cố

### Kịch bản 1: Robot va chạm với người (R-02)
1. E-stop ngay lập tức – vận hành viên hoặc người hiện trường
2. Kiểm tra y tế cho người liên quan
3. Ghi nhận sự cố, chụp ảnh hiện trường
4. Đình chỉ vận hành cho đến khi điều tra xong
5. Review log safety loop, xác định root cause
6. Implement fix, test lại trước khi resume

### Kịch bản 2: Mất kết nối giữa ca (R-05)
1. Robot tự động dừng (watchdog timeout = 3s)
2. Vận hành viên thông báo kỹ sư hệ thống
3. Kỹ sư kiểm tra WiFi access point, restart nếu cần
4. Re-connect và resume task hiện tại hoặc ra lệnh mới

### Kịch bản 3: VLM inference rate cao bất thường (R-03)
1. GPU alert nhiệt độ > 80°C → hệ thống log warning
2. Kỹ sư giảm batch inference, tăng cooldown
3. Kiểm tra quạt GPU và airflow server room
4. Nếu > 90°C: shutdown để bảo vệ hardware
