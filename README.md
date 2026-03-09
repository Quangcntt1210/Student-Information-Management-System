# SIS - Student Information System

## Mô tả Dự án

SIS (Student Information System) là một hệ thống quản lý thông tin sinh viên được xây dựng bằng PHP và MySQL. Hệ thống cung cấp giao diện quản trị để quản lý sinh viên, khóa học, khoa, người dùng và các thông tin liên quan. Dự án sử dụng AdminLTE làm template giao diện, với các tính năng như quản lý hồ sơ sinh viên, lịch sử học tập, và báo cáo.

## Công nghệ Sử dụng

### Backend
- **PHP**: Ngôn ngữ lập trình chính (phiên bản 7.4+ khuyến nghị)
- **MySQLi**: Thư viện kết nối và tương tác với cơ sở dữ liệu MySQL/MariaDB
- **OOP (Object-Oriented Programming)**: Các class như DBConnection, Master, Login, Users, SystemSettings

### Frontend
- **Bootstrap 4**: Framework CSS responsive
- **AdminLTE**: Template dashboard/admin dựa trên Bootstrap
- **jQuery**: Thư viện JavaScript cho DOM manipulation và AJAX
- **DataTables**: Bảng dữ liệu nâng cao với sắp xếp, lọc, phân trang
- **SweetAlert2, Toastr, Chart.js**: Các plugin cho modal, thông báo, và biểu đồ
- **Và hơn 40 thư viện/plugin khác** (xem thư mục `plugins/`)

### Build Tools
- **Rollup.js**: Bundler JavaScript với Babel để transpile ES6+
- **PostCSS**: Xử lý CSS với Autoprefixer
- **ESLint**: Linting cho JavaScript

### Database
- **MariaDB/MySQL**: Cơ sở dữ liệu với 6 bảng chính (users, student_list, department_list, course_list, academic_history, system_info)

## Yêu cầu Hệ thống

- **Web Server**: Apache hoặc Nginx
- **PHP**: Phiên bản 7.4 trở lên (với các extension: mysqli, gd, session)
- **Database**: MySQL 5.7+ hoặc MariaDB 10.4+
- **Browser**: Chrome, Firefox, Safari (hỗ trợ ES6+)
- **Node.js & npm**: Để build assets (tùy chọn, nếu cần chỉnh sửa frontend)

## Cài đặt và Thiết lập

### Bước 1: Tải và Cài đặt
1. Clone repository này về máy local:
   ```
   git clone <repository-url>
   cd sis
   ```

2. Đảm bảo bạn có web server (Apache/Nginx) và PHP đã cài đặt.

### Bước 2: Thiết lập Cơ sở dữ liệu
1. Tạo database mới trong MySQL/MariaDB (ví dụ: `sis_db`).
2. Import schema từ file `database/sis_db.sql`:
   ```
   mysql -u username -p sis_db < database/sis_db.sql
   ```
   (Thay `username` bằng tên người dùng MySQL của bạn)

### Bước 3: Cấu hình Hệ thống
1. Mở file `config.php` và cập nhật thông tin kết nối database:
   ```php
   $host = 'localhost';  // Hoặc IP của DB server
   $user = 'your_db_user';
   $pass = 'your_db_password';
   $db = 'sis_db';
   ```

2. Đảm bảo thư mục `uploads/` có quyền ghi (chmod 755 hoặc 777 nếu cần).

### Bước 4: Chạy Dự án
1. Sao chép toàn bộ thư mục vào thư mục root của web server (ví dụ: `htdocs/` cho XAMPP, hoặc `/var/www/html/` cho Apache).
2. Truy cập trình duyệt tại `http://localhost/sis/` (hoặc URL tương ứng).
3. Đăng nhập vào panel admin tại `http://localhost/sis/admin/` với tài khoản mặc định (nếu có, hoặc tạo tài khoản admin qua database).

### Bước 5: Build Assets (Tùy chọn)
Nếu bạn chỉnh sửa file trong `build/js/` hoặc `build/scss/`:
1. Cài đặt dependencies:
   ```
   npm install
   ```
2. Chạy build:
   ```
   npm run build
   ```
   (Điều này sẽ tạo file trong `dist/`)

## Cách Sử dụng

### Đăng nhập và Quản lý
- **Admin Panel**: Truy cập `/admin` để đăng nhập với tài khoản admin/staff.
  - Quản lý sinh viên: Thêm, sửa, xóa hồ sơ sinh viên và lịch sử học tập.
  - Quản lý khóa học: Tạo và liên kết khóa học với khoa.
  - Quản lý khoa: Thêm/sửa/xóa các khoa học thuật.
  - Quản lý người dùng: Tài khoản admin và staff.
  - Cấu hình hệ thống: Logo, tên hệ thống, v.v.

- **User Portal**: Truy cập `/user` cho sinh viên/nhân viên (chỉ đọc, xem thông tin cá nhân).

### Tính năng Chính
- **CRUD Operations**: Tạo, đọc, cập nhật, xóa dữ liệu qua giao diện web.
- **AJAX Updates**: Cập nhật dữ liệu mà không reload trang.
- **Responsive Design**: Tương thích với mobile và desktop.
- **Data Export**: Sử dụng DataTables để xuất dữ liệu.
- **Charts & Reports**: Hiển thị biểu đồ thống kê (qua Chart.js).

## Cấu trúc Thư mục

```
sis/
├── admin/                 # Panel quản trị
│   ├── courses/           # Quản lý khóa học
│   ├── departments/       # Quản lý khoa
│   ├── students/          # Quản lý sinh viên
│   ├── user/              # Quản lý người dùng
│   ├── system_info/       # Cấu hình hệ thống
│   ├── inc/               # File include (header, nav, auth)
│   └── *.php              # Các trang admin
├── classes/               # Classes PHP (DBConnection, Master, etc.)
├── database/              # Schema database (sis_db.sql)
├── inc/                   # File include chung
├── plugins/               # Thư viện frontend (Bootstrap, jQuery, etc.)
├── build/                 # Source code build
│   ├── config/            # Config Rollup, PostCSS
│   ├── js/                # JavaScript modules
│   └── scss/              # SCSS sources
├── dist/                  # Assets đã build (CSS, JS)
├── uploads/               # File upload (ảnh, tài liệu)
├── user/                  # Portal người dùng
├── libs/                  # Thư viện tùy chỉnh
├── config.php             # Cấu hình database
├── initialize.php         # Khởi tạo hệ thống
├── index.php              # Trang chủ
└── README.md              # File này
```

## Đóng góp

Nếu bạn muốn đóng góp:
1. Fork repository.
2. Tạo branch mới cho tính năng của bạn.
3. Commit và push changes.
4. Tạo Pull Request.

Vui lòng tuân thủ coding standards và test kỹ trước khi submit.

## Giấy phép

Dự án này được phân phối dưới giấy phép MIT. Xem file `LICENSE` để biết thêm chi tiết (nếu có).

## Liên hệ

Nếu có câu hỏi hoặc vấn đề, vui lòng tạo issue trên repository hoặc liên hệ qua email.

---

**Lưu ý**: Đây là phiên bản demo/development. Đảm bảo bảo mật khi triển khai production (sử dụng HTTPS, cập nhật mật khẩu, v.v.).