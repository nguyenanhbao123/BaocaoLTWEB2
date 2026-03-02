# Beverage Shop Management System
Beverage Shop là hệ thống quản lý và kinh doanh đồ uống trực tuyến hiện đại, giúp kết nối khách hàng với những sản phẩm chất lượng một cách nhanh chóng. Hệ thống cung cấp trải nghiệm mua sắm mượt mà từ việc tìm kiếm, đặt hàng đến thanh toán, đồng thời cung cấp công cụ quản trị mạnh mẽ cho doanh nghiệp.

## Tính Năng Chính
### Cho Khách Hàng (Người dùng)
*   **Tìm Kiếm Sản Phẩm**: Tìm kiếm và lọc đồ uống theo danh mục (Trà, Cà phê, Nước ép...), mức giá, và tên sản phẩm.
*   **Giỏ Hàng Thông Minh (Smart Cart)**: Thêm/sửa/xóa sản phẩm, tự động tính tổng tiền.
*   **Đặt Hàng Online (Checkout)**: Quy trình thanh toán đơn giản, hỗ trợ nhập thông tin giao hàng.
*   **Yêu Thích (Wishlist)**: Lưu lại các sản phẩm yêu thích để mua sau.
*   **Theo Dõi Đơn Hàng**: Xem lịch sử mua hàng và trạng thái đơn hàng hiện tại.
*   **Chat Trực Tuyến**: Giao tiếp trực tiếp với nhân viên hỗ trợ thông qua hệ thống Chat (Real-time).

### Cho Quản Trị Viên (Admin)
*   **Quản Lý Sản Phẩm**: Thêm, sửa, xóa sản phẩm, cập nhật giá, tồn kho và hình ảnh.
*   **Quản Lý Đơn Hàng**: Xem danh sách đơn hàng, duyệt đơn, cập nhật trạng thái (Đang xử lý, Đang giao, Đã giao).
*   **Thống Kê & Báo Cáo**: Xem tổng quan doanh thu, số lượng đơn hàng, sản phẩm bán chạy.
*   **Quản Lý Người Dùng**: Quản lý danh sách khách hàng và phân quyền truy cập.

## Công Nghệ Sử Dụng
Dự án được xây dựng theo mô hình Client-Server hiện đại, phân tách rõ ràng giữa Frontend và Backend:

### Frontend (Giao Diện)
*   **Framework**: ASP.NET Core MVC (Razor Views).
*   **UI/UX**: Bootstrap 5, Bootstrap Icons, Custom CSS.
*   **Scripting**: JavaScript (ES6+), jQuery, AJAX (cho các thao tác bất đồng bộ).
*   **Real-time Communication**: SignalR Client (cho tính năng Chat).

### Backend (Hệ Thống Xử Lý)
*   **Nền tảng**: .NET 6/7/8 (ASP.NET Core Web API & MVC).
*   **Database**: SQL Server.
*   **ORM**: Entity Framework Core (Code First Approach).
*   **Real-time**: SignalR Server.
*   **API Documentation**: Swagger/OpenAPI.
*   **Tối ưu hóa**: Response Caching, Data Compression.

## Quy Trình Xử Lý Đơn Hàng (Order Processing Logic)
Hệ thống sử dụng quy trình xử lý đơn hàng khép kín để đảm bảo tính chính xác:

1.  **Khởi tạo (New)**: Khách hàng đặt hàng, hệ thống kiểm tra tồn kho. Nếu đủ, trừ tồn kho (tạm thời) và tạo đơn hàng.
2.  **Xác nhận (Confirmed)**: Admin/Nhân viên duyệt đơn hàng.
3.  **Vận chuyển (Shipping)**: Đơn hàng được giao cho đơn vị vận chuyển.
4.  **Hoàn thành (Completed)**: Khách hàng nhận hàng và thanh toán thành công.
5.  **Hủy (Cancelled)**: Nếu đơn hàng bị hủy, hệ thống tự động hoàn lại số lượng tồn kho.

## Hướng Dẫn Cài Đặt
### Yêu Cầu Hệ Thống
*   .NET SDK: v6.0 trở lên.
*   SQL Server: 2019 trở lên.
*   Trình duyệt: Chrome, Edge, Firefox (phiên bản mới nhất).

### 1. Cài Đặt Database
*   Cấu hình chuỗi kết nối (Connection String) trong file `appsettings.json` tại thư mục `BeverageShop.API`.
*   Hệ thống sử dụng **Entity Framework Core**, nên cơ sở dữ liệu sẽ tự động được tạo khi chạy ứng dụng lần đầu (Cơ chế `EnsureCreated` hoặc `Update-Database`).

### 2. Cấu Hình Backend (API & MVC)
1.  **Mở dự án**: Mở file `BeverageShop.sln` bằng Visual Studio.
2.  **Cấu hình Startup**:
    *   Chuột phải vào Solution -> **Set Startup Projects**.
    *   Chọn **Multiple startup projects**.
    *   Đặt `BeverageShop.API` là **Start**.
    *   Đặt `BeverageShop.MVC` là **Start**.
3.  **Chạy ứng dụng**: Nhấn `F5` hoặc nút `Start`.

Hoặc chạy bằng dòng lệnh (Terminal):
```bash
# Terminal 1: Chạy API
cd BeverageShop.API
dotnet run

# Terminal 2: Chạy MVC
cd BeverageShop.MVC
dotnet run
```
*   **API** sẽ chạy tại: `https://localhost:7000` (hoặc port được cấu hình).
*   **Web MVC** sẽ chạy tại: `https://localhost:7100` (hoặc port được cấu hình).

### Script Hỗ Trợ (Seed Data)
Hệ thống tích hợp sẵn tính năng **Data Seeding**:
*   Khi chạy API lần đầu, nếu Database trống, hệ thống sẽ tự động thêm:
    *   Danh mục mẫu (Trà, Cà phê...)
    *   Sản phẩm mẫu (Beverages)
    *   Tài khoản Admin mặc định (`admin` / `admin123`)

## Tác Giả & Đóng Góp
Dự án được phát triển nhằm mục đích học tập và báo cáo môn học Lập trình Web.
Mọi đóng góp và báo lỗi xin vui lòng tạo Issue hoặc Pull Request trên GitHub: [Link Github](https://github.com/nguyenanhbao123/BaocaoLTWEB2)
