# 04. Sơ đồ quy trình (Process Flows – BPMN & UML style)

**Công cụ mô tả:** Mermaid Diagram (render trong GitHub / Obsidian / VS Code)

---

## 1. As-Is Process – Quy trình tìm kiếm thủ công hiện tại

```mermaid
flowchart LR
    A([Nhân viên nhận yêu cầu]) --> B[Ghi nhớ vị trí cần tìm]
    B --> C[Di chuyển đến khu staging]
    C --> D{Tìm thấy đối tượng?}
    D -- Không --> E[Quét tiếp khu vực]
    E --> D
    D -- Có --> F[Xác nhận đúng đối tượng]
    F --> G[Báo cáo vị trí / lấy hàng]
    G --> H([Kết thúc])

    style A fill:#f9f,stroke:#333
    style H fill:#f9f,stroke:#333
    style D fill:#fff3cd,stroke:#ffc107
```

**Vấn đề As-Is:**
- Thời gian trung bình: 60–120 giây (di chuyển + tìm kiếm mắt thường)
- Phụ thuộc vào trí nhớ và kinh nghiệm nhân viên
- Tỷ lệ lỗi: ~10–15% (nhầm đối tượng, nhầm vị trí)
- Không có audit trail tự động

---

## 2. To-Be Process – Quy trình với WallE3-VLM

```mermaid
flowchart TD
    A([Vận hành viên ra lệnh]) --> B[language_interface.py\nnhận lệnh văn bản/giọng nói]
    B --> C[VLM Planner\nQwen2.5-VL phân tích]
    C --> D{Nhận dạng\nđối tượng?}
    D -- Không rõ --> E[Yêu cầu lệnh lại\nhoặc quét 360°]
    E --> C
    D -- Thành công --> F[State: SEARCHING\nRobot bắt đầu tìm kiếm]
    F --> G{Safety Loop 50Hz\nLiDAR + Camera OK?}
    G -- Chướng ngại vật --> H[Dừng khẩn cấp\nTìm đường vòng]
    H --> G
    G -- An toàn --> I[State: APPROACHING\nDi chuyển đến mục tiêu]
    I --> J{Khoảng cách\n≤ 0.5 m?}
    J -- Không --> G
    J -- Có --> K[State: CONFIRMING\nXác nhận visual]
    K --> L{Đúng đối tượng?}
    L -- Không --> F
    L -- Có --> M[State: COMPLETED\nThông báo + Log]
    M --> N([Kết thúc task])

    style A fill:#d4edda,stroke:#28a745
    style N fill:#d4edda,stroke:#28a745
    style D fill:#fff3cd,stroke:#ffc107
    style G fill:#fff3cd,stroke:#ffc107
    style J fill:#fff3cd,stroke:#ffc107
    style L fill:#fff3cd,stroke:#ffc107
```

---

## 3. Sequence Diagram – Luồng tương tác giữa các thành phần

```mermaid
sequenceDiagram
    actor User as Vận hành viên
    participant LI as language_interface
    participant VP as vlm_planner
    participant SM as wander (State Machine)
    participant SL as Safety Loop (50Hz)
    participant HW as Robot Hardware

    User->>LI: "Đi đến thùng màu cam"
    LI->>VP: parse_command(text)
    VP->>VP: VLM inference (Qwen2.5-VL)\n~5-8 giây
    VP-->>SM: target_bbox, target_description
    SM->>SM: state = SEARCHING
    loop Safety Loop
        SL->>HW: read LiDAR + camera
        HW-->>SL: distance_map, low_obstacle_flag
        SL->>SM: safety_status (OK / STOP)
    end
    SM->>HW: cmd_vel (di chuyển)
    HW-->>SM: odometry feedback
    SM->>VP: re-query khi cần xác nhận
    VP-->>SM: confirmed / not_confirmed
    SM->>SM: state = COMPLETED
    SM-->>User: notification (âm thanh + log)
```

---

## 4. State Diagram – State Machine WallE3

```mermaid
stateDiagram-v2
    [*] --> IDLE

    IDLE --> PLANNING : nhận lệnh hợp lệ
    PLANNING --> SEARCHING : VLM xác định mục tiêu
    PLANNING --> IDLE : lệnh không rõ / timeout 30s

    SEARCHING --> APPROACHING : phát hiện mục tiêu trong FOV
    SEARCHING --> IDLE : thất bại 3 lần liên tiếp

    APPROACHING --> CONFIRMING : khoảng cách ≤ 0.5 m
    APPROACHING --> SEARCHING : mất track mục tiêu
    APPROACHING --> APPROACHING : safety stop → resume

    CONFIRMING --> COMPLETED : VLM xác nhận đúng đối tượng
    CONFIRMING --> SEARCHING : sai đối tượng

    COMPLETED --> IDLE : task log đã ghi
    
    note right of APPROACHING
        Safety loop 50Hz
        chạy song song
        tất cả trạng thái
    end note
```

---

## 5. Deployment Architecture Diagram

```mermaid
flowchart TB
    subgraph GPU_Node["GPU Workstation (on-premise)"]
        VLM["Qwen2.5-VL-3B\n(INT4, ~2GB VRAM)"]
        ROS2["ROS 2 Jazzy\nMaster Node"]
    end

    subgraph Robot["WallE3 Robot"]
        CAM["RGB Camera\n(1080p)"]
        LIDAR["2D LiDAR\n(360°)"]
        IMU["IMU"]
        MOTORS["Drive Motors"]
        MCU["On-board MCU"]
    end

    subgraph Interface["Operator Interface"]
        CLI["CLI Terminal\n(text command)"]
        RVIZ["RViz2\n(visualization)"]
    end

    CLI -->|LAN / ROS 2 topic| ROS2
    ROS2 <-->|WiFi / ROS 2| MCU
    CAM -->|/camera/image_raw| ROS2
    LIDAR -->|/scan| ROS2
    IMU -->|/imu| ROS2
    ROS2 -->|/cmd_vel| MOTORS
    VLM <--> ROS2
    ROS2 --> RVIZ
```

---

## 6. Swimlane – Vai trò và trách nhiệm trong vận hành

```mermaid
flowchart LR
    subgraph Operator["Vận hành viên"]
        O1[Ra lệnh] --> O2[Giám sát tiến độ]
        O2 --> O3[Xác nhận kết quả]
    end

    subgraph System["WallE3 System"]
        S1[Phân tích lệnh VLM] --> S2[Điều hướng & tránh vật cản]
        S2 --> S3[Xác nhận mục tiêu]
        S3 --> S4[Ghi log & thông báo]
    end

    subgraph IT["IT / Kỹ sư hệ thống"]
        I1[Khởi động hệ thống] --> I2[Monitor GPU/ROS node]
        I2 --> I3[Xử lý sự cố nghiêm trọng]
    end

    O1 --> S1
    S4 --> O3
    I1 -.->|Hỗ trợ khi cần| S2
```
