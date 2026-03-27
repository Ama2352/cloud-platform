# Tài Liệu Triển Khai Cloud Management Platform (Master Architecture Document)

Đây là tài liệu kiến trúc tổng thể của hệ thống Cloud Management Platform, được xây dựng trên nền tảng Proxmox VE.

---

## 1. Tổng Quan Hệ Thống

Hệ thống cung cấp một Self-Service Portal dùng để phân bổ và quản lý hạ tầng ảo hóa. Khác với giao diện quản trị PVE gốc, nền tảng này được thiết kế như một **VMware vCloud Director phiên bản mã nguồn mở** dành riêng cho Proxmox, tập trung mạnh vào kiến trúc **Multi-Tenant**.

**Quy mô thiết kế mục tiêu:**

- Hỗ trợ **500+ End-users** đa phân quyền.
- Quản lý đồng thời **1000+ Virtual Machines**.
- Phân luồng hệ thống trên **Multi-Clusters** và phân bổ qua nhiều Datacenters.
- Đảm bảo **SLA Uptime 99.9%** với thiết kế High Availability toàn phần.

**Nguyên lý kiến trúc:**

- **Microservices**: Các dịch vụ Backend được thiết kế loosely coupled.
- **Multi-tenancy**: Cô lập dữ liệu và tài nguyên hoàn toàn giữa các Organizations.
- **API-First**: 100% tính năng Frontend đều tương tác qua RESTful API.
- **Event-Driven**: Xử lý các khối lượng công việc ảo hóa hạng nặng thông qua cơ chế Queue & Background Workers.

---

## 2. Lộ Trình Triển Khai

Toàn bộ dự án được chia thành các mục tiêu cụ thể. **Các tính năng dưới đây đang trong giai đoạn lập kế hoạch triển khai**. Mỗi phase sẽ có tài liệu kỹ thuật chi tiết đi sâu vào mã nguồn, ERD, schema và cấu trúc hệ thống tương ứng.

### 🟢 Giai đoạn 1: Multi-Tenancy & Quota Management

> 📎 **[Xem Tài liệu Kỹ thuật Chi tiết Phase 1](./phase_1_tenant_quota.md)**

**Cho người dùng cuối:**

- [ ] Tự phục vụ VM provisioning với tính năng kiểm tra real-time quota.
- [ ] Quản lý vòng đời VM: khởi động, dừng, khởi động lại, xóa.
- [ ] Quản lý Organization membership kết hợp với role-based permissions.
- [ ] Theo dõi hạn mức tài nguyên gồm CPU, memory, storage và số lượng VM.
- [ ] Đồng bộ real-time status trực tiếp từ Proxmox.
- [ ] Chuyển đổi tổ chức qua Organization Switcher cho thành viên tham gia nhiều nhóm.
- [ ] Cung cấp Quota usage dashboard với progress bars trực quan.

**Cho quản trị viên tổ chức:**

- [ ] Quản lý Member (mời, cập nhật roles, xóa thành viên).
- [ ] Tùy chỉnh Organization settings và hiển thị danh sách thành viên.
- [ ] Rút gọn Resource quota enforcement cho toàn bộ members thuộc tổ chức.
- [ ] Quản trị VM management cho tất cả tài nguyên nội bộ tổ chức.
- [ ] Giám sát Usage monitoring và quota tracking.

**Cho quản trị hệ thống:**

- [ ] Thiết lập Proxmox cluster management (thêm cụm, kiểm tra kết nối, đồng bộ).
- [ ] Điều chỉnh Global resource quota trên toàn nền tảng.
- [ ] Khai thác Cross-organization access cho mục đích hỗ trợ kỹ thuật.
- [ ] Nâng cấp User promotion lên vị trí superadmin.
- [ ] Quản lý tính năng Cluster sharing giữa các nhóm.

### 🟢 Giai đoạn 2: Hiện đại hóa Tạo VM, Quản lý ISO & Multi-Disk

> 📎 **[Xem Tài liệu Kỹ thuật Chi tiết Phase 2](./phase_2_vm_iso_multidisk.md)**

**Quản lý thư viện ISO:**

- [ ] Tải lên ISO files dung lượng tới 10GB qua web interface.
- [ ] Tự động hóa ISO deduplication bằng thuật toán SHA256 checksum nhằm tránh lưu trùng.
- [ ] Xử lý Background ISO transfer tải xuống Proxmox bằng Celery.
- [ ] Cấu hình ISO theo phạm vi organization cho mục đích riêng tư và ISO công khai dùng chung.
- [ ] Xây dựng quy trình nhập liệu metadata ISO: loại hệ điều hành, phiên bản, kiến trúc.
- [ ] Theo dõi upload progress tracking theo thời gian thực.

**Hỗ trợ máy ảo đa ổ cứng:**

- [ ] Cho phép đính kèm multiple disks trên 1 VM độc lập.
- [ ] Lựa chọn storage pool linh hoạt cho từng ổ đĩa, ví dụ local-lvm, ceph, NFS.
- [ ] Cung cấp tùy chọn loại giao tiếp ổ đĩa: SCSI, VirtIO, SATA, IDE.
- [ ] Chỉ định đích xác Boot disk.
- [ ] Tính toán Real-time quota validation dựa trên tổng dung lượng toàn bộ đĩa được gom.
- [ ] Bổ sung hoặc gỡ bỏ Dynamic disk ngay trong quá trình tạo VM.

**Giao diện tạo VM hiện đại:**

- [ ] Lựa chọn hệ điều hành theo biểu tượng trực quan như Linux, Ubuntu, Windows.
- [ ] Cấu hình phương thức boot từ disk gốc hoặc cài mới từ ISO.
- [ ] Trình tạo máy Wizard-style interface chia làm nhiều bước rành mạch.
- [ ] Chọn nhanh cấu hình bằng các preset như Nhỏ, Vừa, Lớn.
- [ ] Trực quan hóa Real-time resource display & validation.

**Quản trị lưu trữ:**

- [ ] Kích hoạt Storage pool discovery để tự nhận diện kho lưu trữ từ Proxmox.
- [ ] Lập lịch automatic storage sync để quét làm mới dữ liệu định kỳ mỗi 5 phút.
- [ ] Ghi log Capacity & usage tracking đối với mọi vùng nhớ.
- [ ] Phân loại bằng bộ lọc content type để hiển thị vùng lưu disk, ISO hoặc snapshots.

### 🟢 Giai đoạn 2.1: Advanced VM Operations

- [ ] **Các nghiệp vụ vòng đời nâng cao**: Force Stop, VM Reset dạng hard reboot, truy cập VNC Console.
- [ ] **Quản lý đĩa nâng cao**: Dynamic disk resize, gắn hoặc tháo disk nóng, gắn ISO vào cổng CD-ROM.
- [ ] **Quản lý snapshot**: Chụp snapshot kèm trạng thái RAM, rollback theo điểm khôi phục, cập nhật metadata snapshot.

### ⚪ Giai đoạn 3 & 4: Hạ tầng VPC Networking & Cơ chế Thanh Toán

- [ ] **Mạng rời VPC**: Cung cấp VLAN-based network isolation chuyên biệt cho từng tenant và hệ thống SDN tích hợp IPAM.
- [ ] **Tính năng nâng cao**: Triển khai audit logging, tích hợp billing, tối ưu multi-cluster load balancing.

---

## 3. Lớp Kiến Trúc Cấu Thành Hệ Thống

Từ rìa mạng xuống thiết bị, nền tảng Cloud được thiết kế qua các Layer độc lập:

### Layer 1: Frontend Layer

- **User Portal / Admin Dashboard**: Single Page Application phát triển bằng ReactJS và TypeScript, sử dụng Tailwind CSS cho giao diện, TanStack Query cho quản lý luồng fetch dữ liệu.

### Layer 2: API Gateway Layer

- **Gateway Kong hoặc NGINX**: Tiếp nhận lưu lượng HTTPS, thực hiện SSL termination, load balancing, rate limiting và request routing.

### Layer 3: Backend Microservices

Lớp xử lý lõi được phát triển bằng Python 3.12 trên nền FastAPI, tận dụng năng lực xử lý bất đồng bộ.

- **Core API Service**: Duyệt thao tác Authentication & Authorization, quản lý không gian Organization/Tenant, và tính toán Resource Quota theo thời gian thực.
- **VM Orchestration Service**: Xử lý VM lifecycle gồm create, start, stop, delete; quản lý template và snapshot hoặc backup operations; điều phối yêu cầu đến đúng node trong Proxmox cluster.
- **Network & Storage Service**: Phân bổ cấu hình VLAN/IPAM và cấp phát Disk Allocation trên Storage Pool.
- **Metering & Monitoring Service**: Theo dõi Tracking Resource Usage metrics và tiến hành System health checks.

### Layer 4: Message Queue Layer & Task Workers

- **Message Broker (RabbitMQ hoặc Redis Streams)**: Quản lý hàng đợi cho tác vụ bất đồng bộ thời gian dài và phân phối event theo mô hình phân tán.
- **Task Workers (Celery)**: Thực thi các tác vụ như VM provisioning, tải ISO, backup operations và resource cleanup.

### Layer 5: Data Layer

- **PostgreSQL 16 (Primary DB)**: Lưu trữ dữ liệu user hoặc organization, VM metadata, resource allocations và audit logs.
- **Redis (Cache & Sessions)**: Cung cấp in-memory cache, API response caching, lưu trạng thái rate limiting và hỗ trợ distributed lock.
- **TimescaleDB / InfluxDB (Time-Series)**: Lưu trữ dài hạn hiệu năng VM, mức sử dụng tài nguyên và dữ liệu xu hướng lịch sử.

### Layer 6: Hypervisor Layer

- Hệ sinh thái **Proxmox VE Clusters** trải rộng trên toàn cụm. Mọi lệnh điện toán ảo hóa sẽ được kích hoạt bởi API thông qua thư viện Python `proxmoxer` kết hợp kỹ năng Connection pooling chịu độ trễ cao.

---

### Sơ Đồ Kiến Trúc Hệ Thống Tổng Thể

```mermaid
%%{init: { 'flowchart': { 'nodeSpacing': 30, 'rankSpacing': 60 }, 'themeVariables': { 'fontSize': '12px' }}}%%
flowchart TD
    %% === Định nghĩa Style ===
    classDef edge fill:#ffcc80,stroke:#ef6c00,stroke-width:1px,color:black,rx:5,ry:5;
    classDef micro fill:#bbdefb,stroke:#1e88e5,stroke-width:1px,color:black,rx:5,ry:5;
    classDef queue fill:#ffe0b2,stroke:#fb8c00,stroke-width:1px,color:black,rx:5,ry:5;
    classDef worker fill:#c8e6c9,stroke:#43a047,stroke-width:1px,color:black,rx:5,ry:5;
    classDef db fill:#f48fb1,stroke:#ad1457,stroke-width:1px,color:black,rx:5,ry:5;
    classDef infra fill:#cfd8dc,stroke:#455a64,stroke-width:1px,color:black,rx:5,ry:5;

    %% === Tầng Entry ===
    Client(["🌐 Client Web Portal (React)"]) -->|"HTTPS TLS"| LB["🛡️ Load Balancer (HAProxy)"]:::edge
    LB --> GW["🚀 API Gateway (Kong/NGINX)"]:::edge

    %% === Tầng Microservices ===
    subgraph Microservices ["Cụm FastAPI Microservices"]
        direction LR
        Auth["Core API<br/>(Auth & Quota)"]:::micro
        Orch["VM Orchestrator<br/>(Lifecycle)"]:::micro
        Net["Network & Storage<br/>(IPAM/Files)"]:::micro
        Mon["Monitoring<br/>(Metrics)"]:::micro
    end

    GW --> Auth & Orch & Net & Mon

    %% === Tầng Trung Gian (Queue & DB) ===
    %% Đặt cạnh nhau để chia luồng
    MQ{"⚙️ Message Queue<br/>(RabbitMQ)"}:::queue

    subgraph DataLayer ["Hệ Sinh Thái Dữ Liệu"]
        direction LR
        PG[("PostgreSQL<br/>(Core)")]:::db
        TS[("TimescaleDB<br/>(Metrics)")]:::db
        RD[("Redis<br/>(Cache)")]:::db
        S3[("S3 Storage<br/>(ISOs)")]:::db
    end

    %% Routing Data & Events
    Orch & Net -.->|"Publish Task"| MQ

    Auth --> PG & RD
    Orch --> PG
    Net --> PG & S3
    Mon --> TS & RD

    %% === Tầng Celery Workers ===
    subgraph Workers ["Celery Worker Nodes"]
        direction LR
        W1["Worker 1<br/>(Create VM)"]:::worker
        W2["Worker 2<br/>(Snapshots)"]:::worker
        W3["Worker N<br/>(Sync State)"]:::worker
    end

    MQ ==>|"Consume Event"| W1 & W2 & W3
    W1 & W2 & W3 -.->|"Update State"| PG

    %% === Tầng Hạ Tầng (Proxmox) ===
    subgraph Proxmox ["Hạ Tầng Vật Lý (Data Plane)"]
        direction LR
        PVE1["DC 1: PVE Cluster A"]:::infra
        PVE2["DC 2: PVE Cluster B"]:::infra
    end

    W1 & W2 & W3 =="REST API (proxmoxer)"==> PVE1 & PVE2
    Mon =="Poll Metrics"==> PVE1 & PVE2

    %% === Style an toàn cho Dark Mode ===
    style Microservices fill:none,stroke:#888,stroke-width:1px,stroke-dasharray:5
    style DataLayer fill:none,stroke:#888,stroke-width:1px,stroke-dasharray:5
    style Workers fill:none,stroke:#888,stroke-width:1px,stroke-dasharray:5
    style Proxmox fill:none,stroke:#888,stroke-width:1px
```

---

## 4. Kiến Trúc Sẵn Sàng Vận Hành (High Availability & Scalability)

Nhằm đáp ứng mục tiêu SLA cao, hệ thống áp dụng cơ chế loại bỏ điểm lỗi đơn lẻ như sau:

**1. Khả năng mở rộng hệ thống**

- Các application services FastAPI được thiết kế stateless, cho phép mở rộng linh hoạt phía sau load balancer.
- Khối lượng tác vụ tạo server lớn được chuyển vào worker nodes để mở rộng worker pool theo độ sâu hàng đợi.

**2. Giải pháp high availability toàn diện**

- **Database**: PostgreSQL cluster chạy streaming replication và tự động failover thông qua Patroni.
- **Message Queue & Cache**: Quản lý sự cố ngắt mạng cục bộ bằng RabbitMQ Mirrored Queues và cấu hình Redis Sentinel / Redis Cluster.

**3. Kiến trúc mạng tương lai đa datacenter**

- Hệ thống hỗ trợ Regional Deployment Model để phân bổ tải qua GeoDNS Load Balancer, đặt API service và DB cục bộ tại các khu vực US East, EU West, APAC nhằm giảm độ trễ điều phối tới Proxmox.

---

## 5. VM Provisioning Flow

Với mô hình event-driven, quy trình tạo máy ảo có khả năng chịu lỗi tốt trước tình huống nghẽn mạng và timeout khi kết nối xuống hạ tầng nhờ RabbitMQ.

```mermaid
%%{init: { 'sequence': { 'showSequenceNumbers': true }, 'themeVariables': { 'fontSize': '13px' }}}%%
sequenceDiagram
    participant UI as Web Portal
    participant API as Core API / Orchestration
    participant MQ as RabbitMQ
    participant Worker as Celery Task Worker
    participant DB as PostgreSQL
    participant PVE as Proxmox API

    UI->>API: Gọi POST /api/v1/vms (Start Provisioning)
    API->>API: Xác minh Token & Điều phối tới Node Orchestrator

    API->>DB: Truy xuất RBAC & Kiểm tra Quotas hệ thống
    DB-->>API: Phê duyệt Request (Tài nguyên đáp ứng đủ)

    API->>DB: Cập nhật Metadata VM thành "provisioning" (Bản nháp)
    API->>MQ: Gói thông điệp "vm.create" và đẩy vào Job Queue

    API-->>UI: Ngay lập tức gửi Response HTTP 202 Accepted & số Tracking ID
    Note left of API: Đóng kết nối HTTP Server ngay tại bước này.<br/>Bảo lưu toàn vẹn Request của trình duyệt <br/>Giúp Frontend không rơi vào tình trạng Timeout.

    rect rgb(30, 41, 59)
        note right of MQ: Hệ Ngầm Định Task Execution (Celery)
        Worker-->>MQ: Tiếp nhận task "vm.create" từ hàng chờ
        Worker->>Worker: Truy vấn DB để lựa chọn Proxmox Cluster có khối lượng tải thấp nhất
        Worker->>PVE: Điều hướng HTTP Request tới Proxmox API để tạo VM
        PVE-->>Worker: Trả về một Proxmox Task ID (UPID String)

        loop Polling Status Background (Vòng lặp Celery)
            Worker->>PVE: Kiểm tra tiến trình GET /nodes/{node}/tasks/{upid}/status
            PVE-->>Worker: Phản hồi: "running", Progress: XX%
        end
        PVE-->>Worker: Trạng thái: "stopped" (Sao chép ổ cứng Disk hoàn thiện)
    end

    Worker->>PVE: Yêu cầu kích hoạt lệnh Bật Nguồn (Start VM)
    Worker->>DB: Lưu trữ dữ liệu Metadata VM cập nhật thành "running"
```

**Mô tả kỹ thuật của quy trình khởi tạo máy ảo:**

1. HTTP request được xử lý nhanh và đóng kết nối ngay sau bước **(6)**. Việc đẩy task vào RabbitMQ giúp API service giải phóng thread ngay, không cần chờ Proxmox hoàn tất.
2. Web Portal phía client nhận response `202 Accepted`, sau đó dùng API tracking để truy vấn PostgreSQL theo chu kỳ và cập nhật progress bar.
3. Từ mốc **8** trở đi, Celery tương tác trực tiếp với Proxmox qua API LAN. Khi Proxmox quá tải và thời gian xử lý kéo dài, RabbitMQ vẫn bảo toàn message thay vì để request HTTP đồng bộ bị timeout.

---

## 6. Tiêu Chuẩn Bảo Mật Công Nghệ

1. **Network Security**: Mạng nội bộ Private VPC cô lập toàn bộ microservices. Chỉ API Gateway và Load Balancer công bố public IP ra Internet. Mọi kết nối bên ngoài sử dụng TLS 1.3.
2. **Access Security**:
    - Sử dụng JWT token với vòng đời ngắn: access token 15 phút, refresh token 7 ngày.
    - Áp dụng Role-Based Access Control chi tiết cho 4 nhóm quyền người dùng. API key dành riêng cho các tác vụ automation.
3. **Data Security**: Mật khẩu được mã hóa bằng Argon2. Database volume áp dụng encryption-at-rest. Credentials của hệ thống Proxmox được mã hóa và quản lý qua HashiCorp Vault.
4. **Disaster Recovery**: Triển khai daily full backup cho SQL database kết hợp continuous WAL archiving. Mục tiêu RPO dưới 1 giờ và thời gian khôi phục dưới 4 giờ.

---

> 🟢 **Bước tiếp theo: Đọc [TÀI LIỆU KỸ THUẬT PHASE 1: MULTI-TENANCY & QUOTA GATEKEEPER](./phase_1_tenant_quota.md)**
