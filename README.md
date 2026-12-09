# Hệ thống quản lý bán hàng cho cửa hàng nhỏ (Small Shop POS & Inventory System)

![Architecture](https://img.shields.io/badge/Architecture-Modular%20Monolith%20%2B%203--Layer-1565C0?style=flat-square)
![Database](https://img.shields.io/badge/Database-PostgreSQL%2016%20(ACID)-336791?style=flat-square)
![Backend](https://img.shields.io/badge/Backend-Java%2021%20%2B%20Spring%20Boot%203-6DB33F?style=flat-square)
![Frontend](https://img.shields.io/badge/Frontend-React%20%2B%20TypeScript-61DAFB?style=flat-square)
![Deployment](https://img.shields.io/badge/Deploy-Docker%20Compose-2496ED?style=flat-square)

- **Học phần:** Kiến trúc và Thiết kế phần mềm – Trường Đại học Công nghệ Thông tin và Truyền thông (ICTU)
- **Giảng viên hướng dẫn:** Nguyễn Thanh Hải
- **Tên đề tài:** Hệ thống quản lý bán hàng cho cửa hàng nhỏ
- **Định hướng kiến trúc:** Tách biệt 3 tầng **Giao diện (Presentation) – Nghiệp vụ (Business Logic) – Dữ liệu (Data Access/Database)**; giải quyết bài toán trọng tâm **đồng bộ tồn kho khi nhiều nhân viên tạo đơn đồng thời**.

---

## Mục lục
1. [Tổng quan đề tài & Phạm vi hệ thống](#1-tổng-quan-đề-tài--phạm-vi-hệ-thống)
2. [Yêu cầu phi chức năng (NFRs), Kịch bản chất lượng (QAS) & Ràng buộc](#2-yêu-cầu-phi-chức-năng-nfrs-kịch-bản-chất-lượng-qas--ràng-buộc)
3. [Lựa chọn kiến trúc & Phân tích đánh đổi](#3-lựa-chọn-kiến-trúc--phân-tích-đánh-đổi)
4. [Thiết kế kiến trúc theo mô hình 4+1 Views](#4-thiết-kế-kiến-trúc-theo-mô-hình-41-views)
5. [Thiết kế xử lý tranh chấp đồng thời tồn kho](#5-thiết-kế-xử-lý-tranh-chấp-đồng-thời-tồn-kho)
6. [Giải pháp công nghệ dự kiến](#6-giải-pháp-công-nghệ-dự-kiến)
7. [Cấu trúc thư mục & Tài liệu giao nộp](#7-cấu-trúc-thư-mục--tài-liệu-giao-nộp)
8. [Quy trình làm việc với Git](#8-quy-trình-làm-việc-với-git)

---

## 1. Tổng quan đề tài & Phạm vi hệ thống

### 1.1. Bối cảnh và Mục tiêu
Cửa hàng bán lẻ quy mô nhỏ không có đội ngũ IT vận hành chuyên trách cần một hệ thống quản lý nội bộ **gọn nhẹ, chi phí thấp, dễ cài đặt, dễ sao lưu** và đảm bảo tính nhất quán dữ liệu trong giờ cao điểm. Hệ thống phục vụ 3 nhóm người dùng trực tiếp chính:
- **Nhân viên bán hàng (Thu ngân):** Quét mã vạch, lập hóa đơn tại quầy, tính tiền, in hóa đơn nhiệt, tra cứu khách hàng.
- **Nhân viên kho:** Nhập hàng từ nhà cung cấp, kiểm kê và điều chỉnh tồn kho.
- **Chủ cửa hàng / Quản lý:** Quản lý danh mục sản phẩm, theo dõi báo cáo doanh thu, cảnh báo tồn kho thấp, kiểm soát quyền hạn (hủy đơn/chỉnh kho) và sao lưu dữ liệu.

### 1.2. Bài toán trọng tâm
> **Đồng bộ tồn kho khi nhân viên tạo đơn:** Vào giờ đông khách, nhiều nhân viên bán hàng có thể tạo đơn cùng lúc cho cùng một mặt hàng, song song với thao tác nhập hàng hoặc điều chỉnh số lượng của nhân viên kho. Hệ thống phải cập nhật tồn kho nhất quán, phản hồi `< 2 giây` và **tuyệt đối không để tồn kho âm**.

### 1.3. Yêu cầu chức năng cốt lõi (FRs)
| Mã FR | Chức năng cốt lõi | Tác nhân chính |
| :---: | :--- | :--- |
| **FR-01** | Bán hàng tại quầy (POS), tạo/hủy hóa đơn, in bill (đồng bộ tồn kho theo transaction) | Nhân viên bán hàng, Chủ cửa hàng |
| **FR-02** | Quản lý danh mục & sản phẩm (SKU, mã vạch, giá vốn/bán, ngưỡng tồn tối thiểu) | Chủ cửa hàng, Nhân viên kho |
| **FR-03** | Quản lý & đồng bộ tồn kho (nhập hàng, kiểm kê điều chỉnh, trừ/hoàn kho, chống âm kho) | Nhân viên kho, Chủ cửa hàng, Hệ thống |
| **FR-04** | Quản lý thông tin khách hàng & lịch sử mua hàng theo số điện thoại | Nhân viên bán hàng, Chủ cửa hàng |
| **FR-05** | Báo cáo doanh thu ngày/tháng, top sản phẩm bán chạy, biến động nhập–xuất–tồn | Chủ cửa hàng |
| **FR-06** | Quản lý tài khoản, phân quyền RBAC (3 vai trò), Audit Log & Sao lưu/Phục hồi dữ liệu | Chủ cửa hàng, Người hỗ trợ kỹ thuật |

---

## 2. Yêu cầu phi chức năng (NFRs), Kịch bản chất lượng (QAS) & Ràng buộc

### 2.1. Các chỉ tiêu định lượng cốt lõi (NFRs)
| Mã NFR | Thuộc tính | Tiêu chí định lượng & Kiểm chứng | Mức ưu tiên (MoSCoW) |
| :---: | :--- | :--- | :---: |
| **NFR-01** | Hiệu năng tại quầy | Tạo hóa đơn + trừ tồn kho **< 2 giây** (p95); tra cứu mã vạch **< 0,5 giây**; 5–10 nhân viên đồng thời | **Must-have** |
| **NFR-02** | Nhất quán dữ liệu | Tỷ lệ tồn kho âm **= 0%**; 100% tạo đơn/hủy đơn/nhập/điều chỉnh thực thi theo chuẩn **ACID** | **Must-have** |
| **NFR-03** | Sao lưu & Phục hồi | Sao lưu tự động **>= 1 lần/ngày** (`RPO <= 24h`); phục hồi hoàn toàn dữ liệu trong **<= 4 giờ** (`RTO`) | **Must-have** |
| **NFR-05** | Dễ triển khai & Nâng cấp | Cài trên **01 máy chủ/VPS** phổ thông; dừng bán hàng nâng cấp **<= 30 phút** | **Must-have** |
| **NFR-04** | Tính sẵn sàng | Uptime giờ mở cửa **>= 99,0%**; tự khởi động lại dịch vụ trong **<= 60 giây** khi gặp lỗi | **Should-have** |
| **NFR-07** | Khả năng bảo trì | Tách biệt hoàn toàn Giao diện – Nghiệp vụ – Dữ liệu; không gọi SQL trực tiếp từ UI | **Should-have** |
| **NFR-08** | Bảo mật & Phân quyền | Băm mật khẩu (`bcrypt`), phân quyền 3 vai trò, ghi Audit Log 100% thao tác hủy/chỉnh kho | **Should-have** |
| **NFR-09** | Sử dụng & Tương thích | Nhân viên mới thao tác trong **<= 30 phút**; tương thích máy quét USB/HID & máy in nhiệt 58/80mm | **Should-have** |
| **NFR-06** | Khả năng mở rộng | Cơ sở: `5.000` SP, `20.000` KH, `100.000` hóa đơn/năm; mở rộng gấp **2–3x** vẫn giữ phản hồi `< 2s` | **Could-have** |

### 2.2. Kịch bản chất lượng (QAS – Chuẩn 6 thành phần SEI)
Đã đặc tả chi tiết **6 kịch bản QAS** trong [Bai_Kiem_Tra_So_1.md](./Bai_Kiem_Tra_So_1.md):
- **QAS-01 (Hiệu năng):** 10 nhân viên bán hàng + 1 kho thao tác giờ cao điểm trên CSDL 100.000 hóa đơn vẫn đạt p95 `< 2 giây`.
- **QAS-02 (Nhất quán & Đồng thời):** Quầy A (đặt 3) và Quầy B (đặt 2) thanh toán đồng thời khi tồn kho còn 4 → 1 đơn thành công (`tồn = 1`), 1 đơn từ chối an toàn (`0%` âm kho).
- **QAS-03 (Sẵn sàng & Phục hồi):** Hỏng ổ cứng/máy chủ → cài lại và khôi phục từ bản sao lưu hằng ngày trong `<= 4 giờ`.
- **QAS-04 (Mở rộng):** Quy mô tăng gấp 3 (`20` nhân viên, `15.000` SP, `300.000` hóa đơn/năm) vẫn duy trì phản hồi `< 2 giây`.
- **QAS-05 (Triển khai & Bảo trì):** Nâng cấp phiên bản kèm migration DB chỉ gián đoạn bán hàng `<= 30 phút`.
- **QAS-06 (Bảo mật & Thiết bị):** Chặn 100% thao tác hủy hóa đơn/điều chỉnh kho trái thẩm quyền và ghi Audit Log đầy đủ.

---

## 3. Lựa chọn kiến trúc & Phân tích đánh đổi

Hệ thống đã đối chiếu **03 phương án kiến trúc** (*Layered Architecture truyền thống*, *Modular Monolith + 3-Layer*, và *Microservices Architecture*):

| Phương án | Điểm đánh giá | Nhận xét chính |
| :--- | :---: | :--- |
| **Layered Architecture truyền thống** | `7.8 / 10` | Đơn giản, dễ triển khai nhưng dễ phát sinh phụ thuộc chéo giữa các nghiệp vụ khi mở rộng. |
| **Modular Monolith + 3-Layer *(Được chọn)*** | **`9.3 / 10`** | Đáp ứng trọn vẹn nguyên tắc **Tách Giao diện – Nghiệp vụ – Dữ liệu**, chia mô-đun nghiệp vụ độc lập, chạy giao dịch **ACID cục bộ** giải quyết đồng bộ tồn kho `< 2s`, chi phí 1 máy chủ/VPS và dễ bảo trì. |
| **Microservices Architecture** | `4.9 / 10` | Chi phí hạ tầng cao, phức tạp hóa đồng bộ tồn kho phân tán (Saga/2PC), không phù hợp cửa hàng nhỏ không có đội IT chuyên trách. |

---

## 4. Thiết kế kiến trúc theo mô hình 4+1 Views

Chi tiết đầy đủ được trình bày trong [Bai_Kiem_Tra_So_2.md](./Bai_Kiem_Tra_So_2.md) và [Bai_Kiem_Tra_So_2.docx](./Bai_Kiem_Tra_So_2.docx).

### 4.1. Logical View (Khung nhìn Logic)
Phân tách 4 lớp chức năng rõ ràng: *Presentation (POS & Back-office)* → *API & Security (`@RestController`, Spring Security JWT/RBAC, Bean Validation, Audit Log)* → *Business Modules (`Orders`, `Inventory`, `Products`, `Customers`, `Reports`, `Auth/Backup`)* → *Spring Data JPA & PostgreSQL*.
![Logical View](./diagrams/01_logical_view.png)

### 4.2. Development View (Khung nhìn Phát triển)
Tổ chức mã nguồn theo Monorepo tách `frontend/` (React + TypeScript) và `backend/src/main/java/com/shoppos/modules/*` (Spring Boot 3 + Maven), tuân thủ quy tắc phụ thuộc một chiều và cấm các module truy cập chéo bảng CSDL của nhau.
![Development View](./diagrams/02_development_view.png)

### 4.3. Process View (Khung nhìn Tiến trình)
Luồng Request–Response đồng bộ qua Nginx, HikariCP Connection Pool và PostgreSQL Row-Level Lock Manager, kết hợp 3 tiến trình nền: Auto-Backup Cron hằng ngày (`23:30`), Audit/Error Logging (Logback) và Health Check (`/actuator/health`) tự phục hồi `<= 60s`.
![Process View](./diagrams/03_process_view.png)

### 4.4. Physical / Deployment View (Khung nhìn Triển khai)
Triển khai gọn nhẹ bằng Docker Compose trên **01 máy chủ cửa hàng hoặc 01 VPS phổ thông (2 vCPU, 4 GB RAM)**, kết nối các máy quầy tích hợp máy quét mã vạch USB/HID và máy in nhiệt 58/80mm, đồng bộ sao lưu ra thiết bị lưu trữ ngoài/Cloud.
![Deployment View](./diagrams/04_deployment_view.png)

### 4.5. Scenario View (Khung nhìn Kịch bản)
Ánh xạ 4 kịch bản nghiệp vụ trọng tâm gắn với 3 nhóm người dùng cốt lõi (*Bán hàng trừ kho*, *Hủy đơn hoàn kho*, *Nhập/điều chỉnh kho*, *Khách hàng, báo cáo & sao lưu*).
![Scenario View](./diagrams/05_scenario_view.png)

---

## 5. Thiết kế xử lý tranh chấp đồng thời tồn kho

Hệ thống áp dụng **Chiến lược Phòng thủ 3 lớp (Defense in Depth)**:
1. **Lớp 1 – ACID Transaction + Pessimistic Row-Level Lock:** Mọi thao tác làm biến động kho đều khóa bản ghi sản phẩm bằng `SELECT ... FOR UPDATE` với danh sách `product_id` được sắp xếp tăng dần (`ORDER BY id ASC`) nhằm triệt tiêu hoàn toàn nguy cơ **Deadlock chéo**, kèm `lock_timeout = 3000ms`.
2. **Lớp 2 – Chốt chặn vật lý tại CSDL:** Ràng buộc `CHECK (stock_qty >= 0)` trên bảng `products` ngăn mọi trường hợp âm kho.
3. **Lớp 3 – Sổ cái biến động kho (`inventory_transactions`):** Ghi nhận bất biến mọi giao dịch (`SALE_OUT`, `CANCEL_IN`, `IMPORT_IN`, `ADJUST`) trong cùng Transaction để đối soát 100%.

### Sơ đồ tuần tự kịch bản QAS-02 (Quầy A mua 3, Quầy B mua 2 khi tồn kho = 4)
![Concurrency Sequence Diagram](./diagrams/06_concurrency_sequence.png)

---

## 6. Giải pháp công nghệ dự kiến

| Tầng / Thành phần | Công nghệ lựa chọn | Vai trò chính |
| :--- | :--- | :--- |
| **Giao diện (Frontend)** | React 18 + TypeScript + Vite + TailwindCSS | SPA tốc độ cao tại quầy, hỗ trợ phím tắt POS & mẫu in hóa đơn `@media print` |
| **Backend & API** | Java 21 LTS + Spring Boot 3.x (Spring Web, Actuator) | Kiến trúc Modular + 3-Layer chuẩn mực (`@RestController – @Service – @Repository`) |
| **Truy cập dữ liệu & Migration** | Spring Data JPA + HikariCP + Flyway | Giao dịch `@Transactional` + `@Lock(PESSIMISTIC_WRITE)`, nâng cấp schema `<= 30 phút` |
| **Cơ sở dữ liệu** | PostgreSQL 16 | Mã nguồn mở, chuẩn ACID, Row-level Locking & `CHECK (stock_qty >= 0)` |
| **Bảo mật & Giám sát** | Spring Security 6 + JWT + BCrypt + Logback + `audit_logs` | Phân quyền 3 vai trò (`@PreAuthorize`), lưu vết thao tác nhạy cảm |
| **Triển khai & Sao lưu** | Docker + Docker Compose + Nginx + Cron `pg_dump` | Cài đặt 1 lệnh, auto-backup hằng ngày, phục hồi `RTO <= 4 giờ` |

---

## 7. Cấu trúc thư mục & Tài liệu giao nộp

```text
small-shop-pos/
├── diagrams/                     # 6 sơ đồ kiến trúc 4+1 Views & Sequence Diagram (PNG)
├── Bai_Kiem_Tra_So_1.md / .docx  # Báo cáo Bài kiểm tra số 1 (NFRs, QAS, Ràng buộc)
├── Bai_Kiem_Tra_So_2.md / .docx  # Báo cáo Bài kiểm tra số 2 (4+1 Views, Đánh đổi, Công nghệ, Concurrency)
├── ktra1.docx                    # Bản nộp kiểm tra 1 theo mẫu báo cáo ICTU
├── ktra và thi.docx              # Đề bài & tiêu chí đánh giá học phần
├── .gitignore
└── README.md
```

### Tiến độ học phần
- [x] **Bài kiểm tra số 1:** Đặc tả NFRs, kịch bản chất lượng QAS và ràng buộc hệ thống ([Báo cáo Word](./Bai_Kiem_Tra_So_1.docx) | [Markdown](./Bai_Kiem_Tra_So_1.md))
- [x] **Bài kiểm tra số 2:** Phân tích đánh đổi, Mô hình 4+1 Views, Công nghệ & Sơ đồ tuần tự xử lý tranh chấp đồng thời ([Báo cáo Word](./Bai_Kiem_Tra_So_2.docx) | [Markdown](./Bai_Kiem_Tra_So_2.md))
- [ ] **Bài kiểm tra số 3:** Tài liệu kiến trúc phần mềm hoàn chỉnh + Mã nguồn & Demo chương trình chạy thực tế
- [ ] **Thi kết thúc học phần:** Hoàn thiện báo cáo tổng hợp, kiểm thử và hướng dẫn triển khai vận hành

---

## 8. Quy trình làm việc với Git

Dự án sử dụng mô hình phân nhánh đơn giản gồm `main` (bản ổn định/nộp bài) và `dev` (nhánh phát triển tính năng & tài liệu):

```bash
# Đồng bộ thay đổi mới nhất từ GitHub
git pull origin main

# Tạo nhánh làm việc cho từng phần (ví dụ bài kiểm tra / module demo)
git checkout -b dev

# Kiểm tra, thêm tệp và commit theo chuẩn thông điệp rõ ràng
git status
git add .
git commit -m "docs: update architecture 4+1 views and concurrency sequence diagram"

# Đẩy nhánh lên GitHub và tạo Pull Request vào main
git push -u origin dev
```
