# CỔNG THEO DÕI TIÊM CHỦNG CỘNG ĐỒNG

## 1. GIỚI THIỆU DỰ ÁN

Cổng theo dõi tiêm chủng cộng đồng là hệ thống website hỗ trợ quản lý hoạt động tiêm chủng, giúp người dân đăng ký lịch tiêm, theo dõi lịch sử tiêm chủng và nhận thông tin liên quan đến sức khỏe sau tiêm.

Hệ thống được xây dựng với ba nhóm người dùng chính:
- Người dân.
- Nhân viên y tế.
- Quản trị viên.

Dự án sử dụng React, Node.js, Express và Microsoft SQL Server.

## 2. CÔNG NGHỆ SỬ DỤNG

| Thành phần | Công nghệ |
|---|---|
| Frontend | React 19, Vite, Bootstrap |
| Backend | Node.js, Express |
| Database | Microsoft SQL Server |
| Kết nối database | mssql |
| Xác thực | JWT, bcrypt |
| Kiểm thử | Node.js Test Runner, Playwright |

## 3. CHỨC NĂNG CHÍNH

### 3.1. Người dân
- Đăng ký, đăng nhập và cập nhật thông tin cá nhân.
- Xem danh sách cơ sở tiêm chủng.
- Đăng ký và hủy lịch tiêm.
- Theo dõi lịch sử tiêm chủng.
- Xem thông tin chống chỉ định.
- Nhận thông báo.
- Gửi thông tin theo dõi sức khỏe sau tiêm.

### 3.2. Nhân viên y tế
- Quản lý thông tin tại cơ sở được phân công.
- Quản lý vaccine và lô vaccine.
- Quản lý lịch hẹn tiêm chủng.
- Ghi nhận thông tin mũi tiêm.
- Tra cứu hồ sơ người dân.
- Quản lý thông tin chống chỉ định.
- Theo dõi tình trạng sức khỏe sau tiêm.

### 3.3. Quản trị viên
- Quản lý tài khoản người dùng.
- Phân quyền người dùng.
- Quản lý khu vực và cơ sở tiêm chủng.
- Phân công nhân viên y tế.
- Quản lý danh mục vaccine.
- Theo dõi và quản lý hoạt động toàn hệ thống.

## 4. YÊU CẦU MÔI TRƯỜNG

- Hệ điều hành: Windows 10/11.
- Node.js: 22.12 trở lên.
- npm đi kèm Node.js.
- Microsoft SQL Server 2017 trở lên.
- SQL Server Management Studio (SSMS).
- Trình duyệt Google Chrome hoặc Microsoft Edge.

## 5. HƯỚNG DẪN CÀI ĐẶT

### Bước 1: Mở dự án

Mở thư mục VaccinationCommunity bằng Visual Studio Code.

### Bước 2: Cài đặt thư viện

Mở Terminal tại thư mục gốc dự án và chạy:

```bash
npm ci --include=optional
```

### Bước 3: Cấu hình môi trường

Chạy lệnh:

```bash
npm run env:init
```

Mở file `server/.env` và cấu hình thông tin SQL Server:

```env
DB_SERVER=localhost
DB_PORT=1433
DB_DATABASE=VaccinationCommunity_Demo
DB_USER=sa
DB_PASSWORD=mat_khau_SQL_Server_cua_ban
```

Thay đổi thông tin tài khoản và mật khẩu theo SQL Server trên máy tính.

### Bước 4: Khởi tạo cơ sở dữ liệu

Chạy lần lượt các lệnh:

```bash
npm run db:install
npm run db:seed
npm run db:check
```

Hoặc sử dụng SQL Server Management Studio để thực thi các file SQL trong thư mục database.

Thứ tự thực thi:

1. 01-schema.sql
2. 02-routines.sql
3. 03-views-triggers.sql
4. 04-seed-demo.sql
5. 05-verify.sql

### Bước 5: Chạy chương trình

Tại thư mục gốc dự án, chạy:

```bash
npm run dev
```

Địa chỉ truy cập:

- Frontend: http://127.0.0.1:5173
- Backend API: Cổng 5000.

## 6. TÀI KHOẢN DEMO

Các tài khoản minh họa được tạo từ dữ liệu seed:

| Vai trò | Tên đăng nhập | Mật khẩu |
|---|---|---|
| Quản trị viên | admin.demo | Demo@123456 |
| Nhân viên y tế | nv01 đến nv12 | Demo@123456 |
| Người dân | nd001 đến nd200 | Demo@123456 |

Lưu ý: Đây là tài khoản phục vụ học tập và kiểm thử, không sử dụng cho môi trường thực tế.

## 7. KIỂM THỬ VÀ BUILD

Kiểm thử backend:

```bash
npm test
```

Build frontend:

```bash
npm run build
```

Chạy ứng dụng:

```bash
npm start
```

Cài đặt trình duyệt Chromium cho Playwright:

```bash
npx playwright install chromium
```

Chạy kiểm thử giao diện:

```bash
npm run test:e2e
```

Kiểm thử tích hợp SQL Server:

```bash
npm run test:sql
```

## 8. CẤU TRÚC THƯ MỤC DỰ ÁN

```text
VaccinationCommunity/
│
├── client/
│   ├── public/
│   ├── src/
│   ├── package.json
│   └── index.html
│
├── server/
│   ├── config/
│   ├── controllers/
│   ├── middlewares/
│   ├── repositories/
│   ├── routes/
│   ├── scripts/
│   ├── services/
│   ├── tests/
│   ├── utils/
│   ├── package.json
│   └── server.js
│
├── database/
│   ├── 01-schema.sql
│   ├── 02-routines.sql
│   ├── 03-views-triggers.sql
│   ├── 04-seed-demo.sql
│   └── 05-verify.sql
│
├── docs/
├── scripts/
├── tests/
├── package.json
├── package-lock.json
├── .gitignore
└── README.md
```

## 9. LƯU Ý BẢO MẬT

- Không đưa file `.env` chứa mật khẩu thật lên GitHub.
- Không chia sẻ thông tin tài khoản SQL Server.
- Không upload thư mục node_modules.
- Không upload các file tạm và cache không cần thiết.
- Sử dụng `.env.example` để hướng dẫn cấu hình môi trường.
- Tài khoản demo chỉ sử dụng cho mục đích học tập và kiểm thử.

## 10. KHẮC PHỤC LỖI THƯỜNG GẶP

**Lỗi không kết nối được SQL Server:**
- Kiểm tra SQL Server đã khởi động.
- Kiểm tra tên máy chủ và cổng kết nối.
- Kiểm tra tài khoản và mật khẩu trong file `.env`.

**Lỗi thiếu thư viện:**
- Mở Terminal tại thư mục gốc.
- Chạy lại `npm ci --include=optional`.

**Lỗi cổng đang được sử dụng:**
- Kiểm tra tiến trình đang sử dụng cổng 5173 hoặc 5000.
- Dừng tiến trình hoặc thay đổi cổng phù hợp.

---

**Tên dự án:** Cổng theo dõi tiêm chủng cộng đồng.

**Mục đích:** Phục vụ học tập, thực hành và trình diễn đồ án.
