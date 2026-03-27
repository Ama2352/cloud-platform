# Tài Liệu Kỹ Thuật Phase 1: Multi-Tenancy và Quản Lý Hạn Mức

Tài liệu này mô tả thiết kế kiến trúc kỹ thuật cho ba trụ cột của dự án Cloud Management Platform: cơ chế đa khách hàng, kiểm soát truy cập theo vai trò RBAC và quản lý hạn mức tài nguyên. Toàn bộ thiết kế đóng vai trò nền tảng bảo mật, bảo đảm tài nguyên được phân tách chặt chẽ giữa các tenant.

---

## 1. Tóm Tắt Dự Án

### 1.1 Tính Năng Trọng Tâm
Giai đoạn 1 tập trung triển khai các tính năng nền tảng vững chắc nhất nhằm đảm bảo hệ thống có khả năng phân luồng khách hàng:
- **Multi-Tenancy**: Thực thể Organization là ranh giới quản trị chính, đi kèm chức năng quản lý thành viên.
- **Kiểm Soát Truy Cập RBAC**: Triển khai 4 vai trò hạt nhân gồm Superadmin, Org Admin, Org Member và Org Viewer; đồng thời hỗ trợ 20 hành động phân quyền chi tiết.
- **Quota Management**: Thiết lập giới hạn tài nguyên theo từng Organization và áp dụng cơ chế kiểm tra hạn mức theo thời gian thực khi tạo máy ảo.
- **Tính Tương Thích Ngược**: Bảo đảm khả năng di dời và nâng cấp liền mạch các tài nguyên hiện hữu sang Default Organization.

### 1.2 Nền Tảng Công Nghệ
- **Backend**: Python 3.11+, FastAPI, SQLAlchemy 2.0 bất đồng bộ, quản lý migration bằng Alembic.
- **Frontend**: React 18, TypeScript, Zustand cho quản lý trạng thái, TailwindCSS cho giao diện.
- **Database**: MySQL 8.0+ với mô hình lưu trữ tuân thủ ACID.
- **Authentication**: JWT kết hợp cơ chế refresh token theo vòng đời phiên.

---

## 2. Kiến Trúc Hệ Thống

Lược đồ luồng điều hướng của hệ thống từ lúc đón nhận Request đến lúc trích xuất Logic.

### 2.1 Kiến trúc Tương Tác Thành Phần

Mọi HTTP request từ Web Portal đều được phân giải theo Organization Context ngay tại Gateway.

```mermaid
%%{init: { 'sequence': { 'showSequenceNumbers': true }, 'themeVariables': { 'fontSize': '12px' }}}%%
sequenceDiagram
    participant UI as Giao diện Frontend
    participant Route as Endpoint Backend
    participant Mid as Middleware Phân giải Context
    participant RBAC as Tầng Kiểm tra RBAC
    participant BLL as Business Logic Layer

    UI->>Route: Gửi HTTP Request kèm Header [X-Organization-ID]
    Route->>Mid: Dependency Injection (Chuyển tiếp qua Dependency)
    
    Mid->>Mid: Xác thực X-Organization-ID Header
    Mid->>Mid: Kiểm tra xác thực User membership (Thuộc Organization)
    Mid->>Mid: Truy xuất vai trò hiện tại (Role ID)
    Mid-->>RBAC: Khởi tạo biến Đối tượng OrgContext
    
    RBAC->>RBAC: Chạy xác thực RequirePermission(Permission.XXX)
    
    alt Thuộc quyền Trọng tài (Superadmin)
        RBAC-->>BLL: Mặc định Phê duyệt tất cả hành động
    else Thuộc quyền Nội bộ (Org Members)
        RBAC->>RBAC: Rà quét cấu trúc ROLE_PERMISSIONS matrix
    end
    
    alt Truy vấn Hợp Lệ
        RBAC->>BLL: Truyền lệnh tới Quota/VM Services
        BLL-->>UI: Luân chuyển Model và trả về kết quả
    else Truy vấn Sai Quyền
        RBAC-->>UI: Trả Lỗi HTTP 403 Forbidden
    end
```

---

## 3. Lược Đồ Cơ Sở Dữ Liệu Thực Thể

Để đảm bảo hiệu suất tính toán tối ưu, cơ sở dữ liệu Phase 1 được phân hóa chặt chẽ trên cấu trúc 5 bảng thiết yếu.

### 3.1 Entity Relationship Diagram

```mermaid
erDiagram
    %% Định nghĩa cấu trúc Bảng
    USERS {
        uuid id PK "Khóa chính (Primary Key)"
        string email UK "Định dạng duy nhất (Unique)"
        string password_hash "Mã băm lưu lượng cao"
        boolean is_superadmin "Trạng thái Cao nhất"
        timestamp deleted_at "Phục vụ Soft Delete"
    }

    ORGANIZATIONS {
        uuid id PK
        string name "Tên công ty/Tổ chức"
        string slug UK "Mã nhận diện"
    }

    ORGANIZATION_MEMBERS {
        uuid id PK
        uuid organization_id FK "Truy xuất Tên Tổ chức"
        uuid user_id FK "Truy xuất ID định danh user"
        string role "Admin, Member, Viewer"
    }

    RESOURCE_QUOTAS {
        uuid id PK
        uuid organization_id FK
        string resource_type "Loại (VD: cpu, mem, disk_gb)"
        int limit_value "Hạn mức Max"
        int used_value "Tiến độ hiện tại"
    }

    VIRTUAL_MACHINES {
        uuid id PK
        uuid organization_id FK "Ràng buộc dữ liệu tuyệt đối"
        uuid owner_id FK
        string name "Tên Instance"
        int cpu_cores "Phân bổ Core"
        int memory_mb "Phân bổ RAM"
        int proxmox_vmid "Ánh xạ sang ID Proxmox PVE"
    }

    PROXMOX_CLUSTERS {
        uuid id PK
        uuid organization_id FK "Nút tham chiếu (Có thể Null)"
        boolean is_shared "Chia sẻ cho đa Tenant?"
        string api_url "Đầu nguồn kết nối"
    }

    %% Định nghĩa các ràng buộc quan hệ
    USERS ||--o{ ORGANIZATION_MEMBERS : "Ghi danh qua"
    ORGANIZATIONS ||--|{ ORGANIZATION_MEMBERS : "Sở hữu danh sách"
    ORGANIZATIONS ||--|| RESOURCE_QUOTAS : "Thuộc diện quản lý của"
    ORGANIZATIONS ||--o{ VIRTUAL_MACHINES : "Sở hữu máy nguồn"
    USERS ||--o{ VIRTUAL_MACHINES : "Được cấp quyền theo dõi"
    ORGANIZATIONS ||--o{ PROXMOX_CLUSTERS : "Theo kết cấu Cluster"
```

### 3.2 Các Quy Định Ràng Buộc Kỹ Thuật

**1. Bảng `organization_members`:**
- `UNIQUE(user_id, organization_id)`: Không cho phép thành viên trùng lặp trong cùng một tổ chức, bảo đảm tính nhất quán dữ liệu.
- `INDEX(organization_id, role)`: Thiết lập Chỉ mục phục vụ khả năng truy vấn khối lượng lớn thành viên thông qua Role rất nhanh.

**2. Bảng `resource_quotas`:**
- `UNIQUE(organization_id, resource_type)`: Bảo đảm mỗi tổ chức chỉ có một cấu hình cho từng loại hạn mức tài nguyên.
- `CHECK(limit_value >= 0)` và `CHECK(used_value >= 0)`: Đảm bảo không tồn tại giá trị âm phi logic.

**3. Bảng `virtual_machines`:**
- Ràng buộc `NOT NULL` được áp dụng bắt buộc cho trường `organization_id` nhằm loại bỏ nguy cơ hiển thị chéo dữ liệu giữa các tổ chức.

---

## 4. Kiến Trúc Backend

Ứng dụng FastAPI tuân thủ mô hình Dependency Injection theo kiến trúc phân lớp, giúp tách biệt trách nhiệm rõ ràng.

### 4.1 Quy Hoạch Các Lớp Nhị Phân
- **Tầng Giao Tiếp API**: Đặt tại `/api/v1/endpoints/`, gồm các module như `vms.py`, `organizations.py`, `quotas.py`, `auth.py`.
- **Tầng Dependency**: Đặt tại `/core/deps.py`, chịu trách nhiệm triển khai `get_organization_context()` và kiểm tra header `X-Organization-ID`, sau đó trả về đối tượng `OrgContext` phù hợp.
- **Tầng RBAC**: Đặt tại `/core/rbac.py`, duy trì các enum `Role`, `Permission` và ma trận `ROLE_PERMISSIONS`.
- **Tầng Service**: Đặt tại `/services/`, xử lý nghiệp vụ chuyên sâu như `check_quota_availability()` và `increment_usage()`, tách biệt với API endpoint để thuận lợi cho unit test.
- **Tầng ORM Model**: Quản lý mô hình SQLAlchemy và hỗ trợ cơ chế soft delete qua trường `deleted_at`.

### 4.2 Triển Khai Design Patterns Điển Hình

**1. Factory Pattern cho phụ thuộc phân quyền:**
```python
def RequirePermission(permission: Permission):
    async def _require_permission(
        org_context: OrgContext = Depends(get_organization_context)
    ) -> OrgContext:
        if not org_context.has_permission(permission):
            raise HTTPException(403, f"Quyền truy cập bị từ chối: {permission.value}")
        return org_context
    return _require_permission
```

**2. Service Pattern cho nghiệp vụ lõi:**
Tránh viết truy vấn SQL trực tiếp trong controller. Quy chuẩn là sử dụng `QuotaService` để nhận ORM session và thực thi kiểm tra logic trước khi điều chỉnh CPU hoặc RAM.

---

## 5. Kiến Trúc Frontend

Frontend được phát triển bằng ReactJS theo mô hình Single Page Application, tổ chức theo hướng module hóa.

### 5.1 Cấu Trúc Khối Ứng Dụng
Xây dựng bố cục theo các khối chính:
- **Organization Switcher**: Thành phần dropdown trên header, kết nối với context dùng chung để người dùng chuyển đổi nhanh giữa các tổ chức.
- **Quota Dashboards**: Hệ thống Widget phân tích và làm nổi bật trực quan chỉ số đo lường `% CPU Usage` và tiến độ Storage cạn kiệt.

### 5.2 Quản Lý Trạng Thái
- Tệp `authStore.ts` duy trì interface `AuthState`, lưu trữ dữ liệu xác thực gồm `accessToken`, `user` và dữ liệu đa tenant gồm `currentOrganization`, `organizations`.

### 5.3 API Request Interceptor
```typescript
api.interceptors.request.use((config) => {
  // Bơm JWT Access Token định kỳ
  config.headers.Authorization = `Bearer ${token}`

  // Trích xuất Trạng thái Đơn vị Tổ chức đang hướng tới
  const current_org = JSON.parse(localStorage.getItem('current_organization'))
  if(current_org) config.headers['X-Organization-ID'] = current_org.id

  return config
})
```

---

## 6. Mô Hình Bảo Mật Hệ Thống

### 6.1 Ma Trận Phân Việc Đa Cấp

Hệ thống được thiết kế chặt chẽ thông qua bảng theo dõi Hành vi Người dùng.

| Tài Nguyên Tác Động (Resource Action) | Tầng Dịch Vụ Root (Superadmin) | Tầng Quản trị (Org Admin) | Thành viên Cơ sở (Org Member) | Thành viên Đọc (Org Viewer) |
|---------------------------------------|--------------------------------|---------------------------|-------------------------------|-----------------------------|
| **Vòng đời Máy Ảo (VM)**              |
| Xem danh sách toàn thể VM             | Cho Phép (✓)                   | Cho Phép (✓)              | **Chỉ xem VM Cá nhân (Own)**  | Cho Phép (✓)                |
| Khởi tạo cấu hình (Create VM)         | Cho Phép (✓)                   | Cho Phép (✓)              | Cho Phép (✓)                  | Không (✗)                   |
| Điều chỉnh Thông số (Update VM)       | Cho Phép (✓)                   | Cho Phép (✓)              | **Chỉ sửa VM Cá nhân (Own)**  | Không (✗)                   |
| Truyền tín hiệu Bật/Tắt PVE           | Cho Phép (✓)                   | Cho Phép (✓)              | **Chỉ tương tác VM Cá nhân**  | Không (✗)                   |
| **Cấu trúc Tổ chức (Org)**            |
| Xem hồ sơ Thành viên                  | Cho Phép (✓)                   | Cho Phép (✓)              | Cho Phép (✓)                  | Cho Phép (✓)                |
| Gửi thiệp mời hội viên (Invite)       | Cho Phép (✓)                   | Cho Phép (✓)              | Không (✗)                     | Không (✗)                   |
| Xóa tài khoản cấp bậc thuộc nhóm      | Cho Phép (✓)                   | Cho Phép (✓)              | Không (✗)                     | Không (✗)                   |
| **Theo Dõi Định Mức (Quotas)**        |
| Thẩm tra Quotas                       | Cho Phép (✓)                   | Cho Phép (✓)              | Cho Phép (✓)                  | Cho Phép (✓)                |
| Nâng cấp Trần Giới hạn Hạn mức        | Cho Phép (✓)                   | Không (✗)                 | Không (✗)                     | Không (✗)                   |

### 6.2 Chuẩn Mực Thực Thi
1. Mật khẩu người dùng được băm bằng thuật toán `bcrypt` với cấu hình cost 12.
2. Cơ chế soft delete được áp dụng cho thao tác xóa bằng trường `deleted_at`; tác vụ dọn dẹp nền bảo đảm khả năng audit trail luôn được duy trì.
3. Kiểm tra phân quyền và ràng buộc phải được thực thi tại lõi ứng dụng, không phụ thuộc vào lớp giao diện.

---

## 7. Thiết Kế API

Phase 1 cung cấp hệ RESTful endpoint với cấu trúc payload nhất quán:

### 7.1 Luồng Authentication & Users
* **`POST /api/v1/auth/login`**: Thực hiện thẩm định Credentials, cung cấp `access_token` có hiệu lực vòng 15 phút.
* **`POST /api/v1/auth/refresh`**: Gia hạn Refresh Token có hiệu lực 7 ngày nhằm đảm bảo User duy trì trạng thái phiên tĩnh thông suốt.
* **`GET /api/v1/users/me`**: Yêu cầu trả Model hồ sơ profile và thiết lập liệt kê tất thảy Organizations đối số.

### 7.2 Luồng Organizations
* **`GET /api/v1/organizations`**: Endpoint nhận được khi User thay đổi không gian tổ chức nhằm đồng bộ mảng dữ liệu Tổ hợp.
* **`GET /api/v1/organizations/{org_id}/members`**: Yêu cầu header `[X-Org-ID]`, hỗ trợ truy xuất danh sách thành viên theo phân trang `per_page=20`.
* **`PATCH /api/v1/organizations/{org_id}/members/{user_id}`**: Dành cho nhóm quản trị viên để cập nhật vai trò hoặc thu hồi quyền thành viên.

### 7.3 Luồng Điều Hành Quotas
* **`GET /api/v1/quotas`**: Yêu cầu quyền `QUOTA_VIEW`, trả về cấu hình giới hạn tài nguyên như cores và storage.
* **`GET /api/v1/quotas/usage`**: Yêu cầu quyền `QUOTA_VIEW`, trả về tỷ lệ sử dụng tài nguyên.
* **`POST /api/v1/quotas/recalculate`**: Chỉ dành cho Superadmin, dùng để đồng bộ lại dữ liệu quota trong trường hợp phát sinh sai lệch.

### 7.4 Luồng Chỉ Huy Virtual Machines
* **`GET /api/v1/vms`**: Áp dụng bộ lọc dữ liệu theo phân quyền. Superadmin xem toàn bộ dữ liệu, Org Admin xem toàn bộ VM trong tổ chức, Org Member chỉ xem VM do chính mình sở hữu với điều kiện `WHERE owner_id = ME`.
* **`POST /api/v1/vms`**: Nhận payload `{name, cpu_cores, memory_mb, disk_gb}` để kích hoạt pipeline phân bổ quota tới database và trả về `HTTP 202 Accepted` khi yêu cầu đã vào hàng chờ.
* **`DELETE /api/v1/vms/{vm_id}`**: Thu hồi quota ngay khi xóa VM, ghi nhận soft delete trong SQL, sau đó giao tác vụ xóa tài nguyên vật lý trên PVE cho worker nền qua Message Queue.

---

## 8. Kế Hoạch Triển Khai Theo Tuần Cho Phase 1 (Rút Gọn 4 Tuần)

Kế hoạch tập trung vào việc xử lý song song và ưu tiên các tính năng cốt lõi (MVP) để đảm bảo hệ thống có thể vận hành đa khách hàng trong thời gian ngắn nhất.

### Tuần 1: Nền Tảng Dữ Liệu và Migration
Trọng tâm là chuẩn hóa cấu trúc Database để sẵn sàng cho Multi-tenancy.
* **Database & Migration:** Thực hiện Alembic migration cho các bảng `organizations`, `organization_members`, `resource_quotas` và cập nhật `virtual_machines.organization_id`.
* **Data Migration Script:** Viết và chạy script chuyển đổi toàn bộ tài nguyên hiện hữu sang `Default Organization`.
* **Backend Core:** Định nghĩa các Model SQLAlchemy 2.0 (Async) và thiết lập bộ dữ liệu Seed (vai trò, quyền hạn, hạn mức mặc định).
* **Frontend Setup:** Cấu trúc lại Zustand store để quản lý `current_organization` và trạng thái User.

### Tuần 2: RBAC Lõi và Xác Thực Đa Tổ Chức
Trọng tâm là kiểm soát quyền truy cập và phân tách không gian làm việc.
* **Organization Context:** Triển khai dependency `get_organization_context()` tại Backend để phân giải `X-Organization-ID` từ header.
* **RBAC Logic:** Hoàn thiện enum `Role`/`Permission`, ma trận quyền và tích hợp cơ chế `RequirePermission()` vào các API trọng yếu.
* **API Auth:** Hoàn thiện nhóm API authentication (Login, Refresh, Profile) có đính kèm danh sách tổ chức của User.
* **Frontend Context:** Tích hợp **Organization Switcher** trên Header và Axios Interceptor để tự động đính kèm ID tổ chức vào mọi request.

### Tuần 3: Quota Service và Nghiệp Vụ VM Lifecycle
Trọng tâm là kiểm soát tài nguyên thời gian thực khi thao tác với máy ảo.
* **Quota Service:** Xây dựng logic kiểm tra khả dụng (CPU/RAM/Disk), tăng và giảm mức sử dụng khi tạo/xóa VM.
* **VM API Integration:** Cập nhật luồng tạo/xóa VM để tích hợp chặt chẽ với Quota Service và bộ lọc dữ liệu theo `organization_id`.
* **Frontend VM:** Hoàn thiện trang danh sách VM (lọc theo quyền) và Form khởi tạo VM có tích hợp cảnh báo hạn mức.
* **Admin Tool:** Thêm cơ chế đối soát và endpoint `POST /api/v1/quotas/recalculate` cho Superadmin.

### Tuần 4: Quản Trị Thành Viên, Kiểm Thử và Đóng Gói
Trọng tâm là hoàn thiện trải nghiệm người dùng và bảo mật hệ thống.
* **Org Management:** Hoàn thiện API và giao diện quản trị thành viên, mời hội viên và phân cấp vai trò nội bộ.
* **Dashboard Quota:** Phát triển các Widget/ProgressBar hiển thị trực quan tỷ lệ sử dụng tài nguyên của tổ chức.
* **Hardening & Testing:** Thực hiện Unit Test/Integration Test cho RBAC và Quota; kiểm thử các kịch bản xâm nhập chéo (Cross-tenant access).
* **Bàn giao:** Rà soát tài liệu kỹ thuật, chốt checklist triển khai và chuẩn bị cho Phase 2.

---
> 🟢 **Tài liệu tiếp theo: Đọc [TÀI LIỆU KỸ THUẬT PHASE 2: MODERN VM CREATION & MULTI-DISK](./VN_PHASE2_DEPLOYMENT.md)**
