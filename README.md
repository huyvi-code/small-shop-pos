# Hệ thống quản lý bán hàng cho cửa hàng nhỏ (Small Shop POS & Inventory System)

- **Học phần:** Kiến trúc và Thiết kế phần mềm – Đại học Công nghệ Thông tin và Truyền thông (ICTU)
- **Giảng viên hướng dẫn:** Nguyễn Thanh Hải
- **Định hướng kiến trúc:** Tách biệt 3 tầng Giao diện (Presentation) – Nghiệp vụ (Business Logic) – Dữ liệu (Data Access/Database); xử lý đồng bộ tồn kho khi nhiều nhân viên tạo đơn đồng thời.

---

## 1. Phân công nhiệm vụ thành viên

| STT | Thành viên | Vai trò chính | Nhiệm vụ Bài kiểm tra 2 (Thiết kế 4+1 Views) | Nhiệm vụ Bài kiểm tra 3 & Thi cuối kỳ (Code & Demo) |
| :---: | :--- | :--- | :--- | :--- |
| 1 | **Vi Văn Huy** *(Trưởng nhóm)* | Kiến trúc hệ thống & Luồng nghiệp vụ lõi | - Phân tích đánh đổi kiến trúc (Layered / Modular Monolith vs Microservices) & chốt Tech Stack.<br>- Vẽ **Process View**, **Physical/Deployment View**.<br>- Vẽ **Sơ đồ tuần tự (Sequence Diagram)** luồng tạo đơn + khóa đồng bộ tồn kho (`Transaction / Locking`). | - Dựng khung project chuẩn 3 tầng (`Controller` – `Service` – `Repository`) & quản lý Git/PR.<br>- Code **Module Bán hàng (POS) & Đồng bộ tồn kho** (tạo đơn, hủy đơn hoàn kho, chống tồn kho âm).<br>- Viết kịch bản kiểm thử tranh chấp đồng thời. |
| 2 | **Nguyễn Thành Vũ** | Thiết kế Cơ sở dữ liệu & Quản lý kho | - Thiết kế **ERD & Mô hình dữ liệu quan hệ** chuẩn ACID.<br>- Vẽ **Logical View** & **Development View** (cấu trúc package/module).<br>- Chốt tên bảng, khóa chính/ngoại, index cho nhóm. | - Viết script SQL khởi tạo CSDL & dữ liệu mẫu (Data Seeding).<br>- Code **Module Sản phẩm, Danh mục, Nhập kho & Kiểm kê/Điều chỉnh tồn kho**.<br>- Cài đặt cơ chế khóa bản ghi tồn kho ở tầng Repository/DB. |
| 3 | **Tạ Khánh Toàn** | Thiết kế bản thảo Giao diện & Tích hợp thiết bị quầy | - Vẽ **Wireframe / Mockup** các màn hình (POS bán hàng, Sản phẩm/Kho, Hóa đơn, Báo cáo).<br>- Vẽ **Scenario View** (Use Case / Activity Diagram).<br>- Đề xuất giải pháp tích hợp máy quét mã vạch (USB/HID) và mẫu in hóa đơn nhiệt (58mm/80mm). | - Code toàn bộ **tầng Giao diện (Frontend / View)** kết nối API.<br>- Xử lý thao tác bán hàng nhanh (tự động focus ô quét mã vạch, phím tắt, thông báo hết hàng từ backend, xuất mẫu in hóa đơn). |
| 4 | **Dương Quang Trung** | Tài liệu kỹ thuật, Phân quyền, Báo cáo & Kiểm thử | - Tổng hợp, chuẩn hóa định dạng báo cáo Bài kiểm tra 2 theo rubric.<br>- Vẽ **Sơ đồ tuần tự** luồng đăng nhập/phân quyền (RBAC) và sao lưu/phục hồi dữ liệu.<br>- Viết mô tả tổng quan & rà soát tính thống nhất thuật ngữ. | - Code **Module Tài khoản, Phân quyền** (Chủ cửa hàng, Bán hàng, Kho), ghi **Audit Log** và **Báo cáo doanh thu/tồn kho**.<br>- Viết script sao lưu định kỳ, viết **Hướng dẫn cài đặt/vận hành** và thực hiện kiểm thử chức năng + ghi nhận lỗi. |

---

## 2. Cấu trúc thư mục Repository

```text
├── docs/
│   ├── bai-kt-1/          # Báo cáo NFRs, QAS, Ràng buộc hệ thống
│   ├── bai-kt-2/          # Tài liệu thiết kế kiến trúc 4+1 Views & file nguồn sơ đồ (.drawio/.puml)
│   └── final/             # Báo cáo tổng hợp cuối kỳ & Hướng dẫn cài đặt/vận hành
├── database/              # Script tạo bảng (schema.sql) và dữ liệu mẫu (seed.sql)
├── backend/               # Mã nguồn Java Spring Boot (controller / service / repository)
├── frontend/              # Mã nguồn giao diện POS & Quản trị
└── README.md
