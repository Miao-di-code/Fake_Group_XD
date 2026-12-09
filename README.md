# Online Auction System

**Đấu giá thời gian thực trên desktop.** Người bán mở phiên, nhiều người mua đặt giá cùng lúc và mọi client đang xem nhận giá mới ngay khi server chấp nhận lượt đặt giá.

![Java 17](https://img.shields.io/badge/Java-17-263445?style=flat-square)
![JavaFX 21](https://img.shields.io/badge/JavaFX-21-263445?style=flat-square)
![SQLite](https://img.shields.io/badge/Database-SQLite-263445?style=flat-square)

[Chạy nhanh](#chạy-nhanh) · [Kết nối nhiều máy](#kết-nối-nhiều-máy) · [Kiến trúc](#kiến-trúc) · [Kiểm thử](#kiểm-thử)

## Tính năng

| Vai trò | Thao tác |
| :-- | :-- |
| **Seller** | Quản lý sản phẩm và đặt lịch mở, đóng phiên đấu giá. |
| **Bidder** | Theo dõi phiên, đặt giá, cấu hình giá tối đa và bước tăng cho auto-bid. |
| **Admin** | Xem sản phẩm và phiên đấu giá, xác nhận thanh toán hoặc hủy phiên theo trạng thái. |

Màn chi tiết hiển thị thời gian còn lại, người dẫn đầu và biểu đồ lịch sử giá. Với cấu hình mặc định, một lượt đặt giá hợp lệ trong **30 giây cuối** kéo dài phiên thêm **30 giây**. Khi phiên kết thúc, server chốt người thắng và gửi kết quả tới các client đang theo dõi.

## Chạy nhanh

Cần **JDK 17** và **Maven**. Chạy các lệnh PowerShell bên dưới tại thư mục chứa `pom.xml`. Maven tải JavaFX và các thư viện cần thiết trong lần build đầu tiên.

**1. Build dự án**

```powershell
mvn -B clean install
```

**2. Khởi động server**

```powershell
$env:AUCTION_BIND_HOST = '127.0.0.1'
mvn -pl server exec:java '-Dexec.mainClass=com.btl.auction.server.ServerMain'
```

Giữ terminal mở sau khi thấy `Auction server listening on 127.0.0.1:5555`. Server tự khởi tạo SQLite tại `data/auction.db`.

**3. Mở client** trong một PowerShell khác.

```powershell
mvn -pl client javafx:run
```

Nhập `127.0.0.1` vào ô **Địa chỉ máy chủ**, sau đó đăng ký tài khoản Seller hoặc Bidder. Chạy lại lệnh client trong một terminal khác để mở thêm cửa sổ.

<details>
<summary>Thử với dữ liệu và tài khoản có sẵn</summary>

Nếu cổng 5555 đang được sử dụng, dừng server hiện tại trước. Sau đó tạo và mở một database demo riêng.

```powershell
mvn -pl server exec:java '-Dexec.mainClass=com.btl.auction.server.service.DemoSeeder' '-Dexec.args=data/demo.db'
mvn -pl server exec:java '-Dexec.mainClass=com.btl.auction.server.ServerMain' '-Dexec.args=5555 data/demo.db'
```

| Tài khoản | Quyền |
| :-- | :-- |
| `demo_seller` | Seller |
| `demo_bidder_a`, `demo_bidder_b` | Bidder |
| `demo_admin` | Admin |

Mật khẩu mặc định của dữ liệu mẫu là `DemoPass123!`. Muốn dùng mật khẩu riêng, đặt `AUCTION_DEMO_PASSWORD` trước khi tạo **database mẫu mới**. Phiên mẫu đang chạy kết thúc sau khoảng 30 phút kể từ lúc tạo.

Để thử cập nhật trực tiếp, mở hai client, đăng nhập bằng hai tài khoản bidder và chọn cùng một phiên. Đặt giá ở cửa sổ thứ nhất rồi quan sát giá và biểu đồ ở cửa sổ thứ hai.

</details>

## Kết nối nhiều máy

**1. Kết nối Wi-Fi trên các máy khách**

```text
Tên Wi-Fi : <TEN_WIFI_HOTSPOT>
Mật khẩu  : <MAT_KHAU_HOTSPOT>
```

> Thay hai chỗ trên bằng **tên mạng** và **mật khẩu** hiển thị trong **Settings → Network & Internet → Mobile hotspot** trên laptop phát mạng.

**2. Khởi động server trên laptop phát hotspot**

```powershell
$env:AUCTION_BIND_HOST = '<IP_HOTSPOT_MAY_CHU>'
mvn -pl server exec:java '-Dexec.mainClass=com.btl.auction.server.ServerMain'
```

> Thay toàn bộ `<IP_HOTSPOT_MAY_CHU>`, gồm cả dấu `<` và `>`, bằng **IPv4 của adapter hotspot trên laptop server**. Cách nhanh là chạy `ipconfig` trên một máy khách đã vào hotspot, rồi lấy IPv4 ở dòng **Default Gateway** của kết nối Wi-Fi đó. Giữ nguyên dấu nháy đơn quanh IP trong lệnh.

**3. Mở client và nhập địa chỉ máy chủ**

Sau khi mở client bằng lệnh ở phần chạy nhanh, điền **chính IP ở bước 2** vào ô **Địa chỉ máy chủ**. Ô này nhận địa chỉ IP của server. Tên Wi-Fi và mật khẩu chỉ dùng để kết nối mạng trong Windows. Cổng mặc định của ứng dụng là `5555`.

Nếu chưa kết nối được, chạy lệnh sau **trên máy khách**:

```powershell
Test-NetConnection '<IP_HOTSPOT_MAY_CHU>' -Port 5555
```

> Thay chỗ điền bằng cùng IPv4 ở bước 2. Nếu `TcpTestSucceeded` là `False`, kiểm tra máy khách đã vào đúng Wi-Fi, terminal server đã hiện địa chỉ đó và Windows Firewall đã cho phép TCP `5555` trong mạng hotspot.

## Kiến trúc

```mermaid
flowchart LR
    A["JavaFX · Seller"] <-->|"TCP / JSON"| S["Auction Server"]
    B["JavaFX · Bidder"] <-->|"TCP / JSON"| S
    C["JavaFX · Admin"] <-->|"TCP / JSON"| S
    S --- D[("SQLite")]
```

| Module | Trách nhiệm |
| :-- | :-- |
| [common](common/) | Model, DTO và giao thức JSON dùng chung. |
| [server](server/) | Xác thực, xử lý giá, quản lý phiên, phát sự kiện và truy cập SQLite. |
| [client](client/) | Giao diện JavaFX, kết nối socket và cập nhật màn hình từ sự kiện server. |

Các giao dịch ghi giành quyền ghi SQLite trước khi đọc dữ liệu cần cập nhật. Khóa theo phiên giữ thứ tự xử lý và phát sự kiện trong từng phiên.

## Kiểm thử

```powershell
mvn -B clean verify
```

Bộ test JUnit kiểm tra phân quyền, đặt giá đồng thời trong cùng phiên và giữa hai phiên, auto-bid, gia hạn, và cập nhật qua socket. Maven chạy Checkstyle và JaCoCo. CI kiểm tra ngưỡng 60% số dòng tính chung ba module. Báo cáo được tạo trong `target/surefire-reports/` và `target/site/jacoco/` của từng module. [Workflow CI](.github/workflows/ci.yml)
