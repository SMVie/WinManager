<div align="center">

# WinManager

**Bộ công cụ Tối ưu hóa, Dọn rác, Quản lý Driver, Tường lửa & Sửa lỗi Windows toàn diện**

[English](README.md) · **Tiếng Việt**

[![Latest Release](https://img.shields.io/badge/Version-v6.0.0-0D9488?style=for-the-badge)](https://github.com/SMVie/WinManager/releases/latest)
[![Platform](https://img.shields.io/badge/Platform-Windows%2010%20%2F%2011%20(x64)-1E293B?style=for-the-badge)](#tai-ve--cai-dat)
[![Portable](https://img.shields.io/badge/Portable-~7.1%20MB%20Single%20File-059669?style=for-the-badge)](#tai-ve--cai-dat)
[![Publisher](https://img.shields.io/badge/Published%20by-SMVie-334155?style=for-the-badge)](https://github.com/SMVie/WinManager)

[Tải bản Cài đặt (Setup)](https://github.com/SMVie/WinManager/releases/latest) · [Tải bản Portable](https://github.com/SMVie/WinManager/releases/latest) · [Tính năng nổi bật](#tinh-nang-noi-bat) · [Bảo mật & An toàn](#cam-ket-bao-mat--an-toan)

</div>

---

## Tại sao chọn WinManager?

Đa số các phần mềm tối ưu Windows thương mại hiện nay thường **nặng nề (300–500 MB)**, chạy ngầm nhiều dịch vụ gây tốn RAM/CPU, chèn quảng cáo nâng cấp Pro, hoặc cài driver không rõ nguồn gốc dễ gây màn hình xanh (BSOD).

**WinManager** do **SMVie** phát triển hướng tới tiêu chí **Nhanh — Gọn — Minh bạch — An toàn tuyệt đối**:

| Tiêu chí | Phần mềm tối ưu truyền thống | **WinManager (SMVie)** |
| :--- | :--- | :--- |
| **Dung lượng & Công nghệ** | 200 – 500 MB (nhiều service chạy nền) | **~7.1 MB** file đơn lẻ Native, mở tức thì |
| **Tài nguyên khi rảnh** | Tốn 150–400 MB RAM + nhiều tiến trình nền | **0% tải CPU nền**, không quảng cáo, không telemetry |
| **Tính minh bạch** | Hay báo lỗi ảo để ép mua bản quyền | **100% dữ liệu thực**, có **Dry-Run Preview** trước khi xóa |
| **An toàn & Hoàn tác** | Xóa thẳng khó khôi phục | **Recycle Bin**, **Symlink Guard**, **1-Click Rollback**, **Restore Point** |
| **Cập nhật & Toàn vẹn** | Tải thủ công hoặc kèm phần mềm phụ | **Tự cập nhật GitHub Releases** kèm **xác minh SHA-256** |

---

<a id="tai-ve--cai-dat"></a>
## Tải về & Cài đặt

### Cách 1: Bản Cài đặt Windows Setup *(Khuyên dùng)*
1. Tải file **[WinManager-Setup-v6.0.0.exe](releases/WinManager-Setup-v6.0.0.exe)** (hoặc từ trang [GitHub Releases](https://github.com/SMVie/WinManager/releases/latest)).
2. Nhấp đúp để mở trình cài đặt **Dark-Mode GUI Setup Wizard**:
   - Chọn thư mục cài đặt (mặc định `%LOCALAPPDATA%\Programs\WinManager`).
   - Tự động **xác minh mã băm SHA-256** sau khi giải nén.
   - Tự động tạo **Desktop Shortcut**, **Start Menu Shortcut** kèm icon thương hiệu và đăng ký mục gỡ cài đặt chuẩn trong **Windows Settings → Apps**.

### Cách 2: Bản Portable *(Không cần cài đặt)*
1. Tải file **[winmanager.exe](releases/winmanager.exe)** và chạy trực tiếp từ bất kỳ thư mục hoặc USB nào.
2. Nhấn **Run as Admin (UAC)** ở góc dưới thanh bên trái để mở khóa đầy đủ tính năng tinh chỉnh hệ thống, tường lửa, driver và sửa lỗi Windows.

---

<a id="tinh-nang-noi-bat"></a>
## Tính năng nổi bật

### 1. Overview — Bảng điều khiển sức khỏe & Telemetry trực tiếp
- **Vòng tròn Điểm Sức Khỏe (System Health Ring)** chấm điểm 4 trụ cột: **Performance, Security, Stability, Cleanliness** kèm danh sách **Priority Actions (`P0 / P1 / P2`)** dẫn thẳng tới nơi xử lý.
- **Biểu đồ Sparkline 60 giây** theo dõi trực tiếp **CPU**, **RAM & Swap**, và **Lưu lượng mạng (`↓ Download / ↑ Upload`)**.
- **Chế độ Eco Idle thông minh**: Không chạy tiến trình đọc cảm biến nền gây tốn CPU; chỉ đo **nhiệt độ CPU / GPU / SSD NVMe**, **tải GPU & VRAM**, **độ mòn SSD (`Wear %`)**, và **Pin Laptop** khi bạn nhấn **Refresh Sensors**.
- Hiển thị chi tiết **Ổ đĩa logic**, **S.M.A.R.T. đĩa vật lý** và **Top tiến trình tiêu thụ CPU / RAM / Disk I/O**.

### 2. Smart Cleaner & Space Radar — Dọn rác thông minh & Soi dung lượng
- **Dọn rác 2 pha siêu tốc**:
  - Tự động lọc file Temp cũ hơn **24 giờ** để không ảnh hưởng ứng dụng đang mở.
  - Dọn cache trình duyệt *(Chrome, Edge, Firefox, Brave — bảo toàn 100% mật khẩu & cookie)*, ứng dụng Chat/Electron, GPU Shader, Explorer Thumbnails, Windows Update, WinSxS DISM và bộ nhớ đệm lập trình cũ (`node_modules`, Rust `target/`, Cargo/pip/npm).
  - Tự động sắp xếp mục rác nặng nhất lên đầu, ẩn mục rỗng (`0 B`), có **Dry-Run Preview**, cảnh báo ứng dụng đang mở, **Symlink/Junction Guard** và **Exclusion Whitelist**.
- **Space Radar & Tìm File Trùng Lặp (SHA-256)**: Quét nhanh thư mục nặng, file cũ dung lượng lớn và file trùng lặp chính xác 3 tầng SHA-256 (tích hợp **File Locksmith `Locks?`** soi tiến trình khóa file), dọn an toàn vào **Windows Recycle Bin**.

### 3. System Optimizer — Tối ưu phần cứng, Driver Manager & Quản lý Ứng dụng
- **15 Tinh chỉnh thích ứng cấu hình máy** *(tự nhận diện Laptop/Desktop, SSD/HDD, dung lượng RAM)*:
  - Tối ưu NTFS, bật SSD TRIM, chống ngủ ổ HDD khi cắm sạc, loại trừ thư mục dev cho Defender, chính sách Windows Update chỉ nhận bản vá bảo mật, tắt Windows 11 Copilot/Recall qua Group Policy chính thức, và giải phóng RAM thông minh không làm giật cửa sổ đang dùng.
  - Mọi tinh chỉnh đều lưu **1-Click Rollback Snapshot** để hoàn tác chỉ bằng 1 bấm.
- **Driver Manager (Quản lý & Cập nhật Driver an toàn)**:
  - **WHQL Driver Updates**: Truy vấn trực tiếp Windows Update Agent chính chủ Microsoft (gồm cả *Optional Driver Updates*), hỗ trợ chọn nhiều driver và **tự động sao lưu driver cũ + tạo System Restore Point** trước khi cài.
  - **Installed Drivers & Backup**: Phát hiện thiết bị lỗi trong Device Manager, đánh dấu driver cũ (`> 2 năm`), hỗ trợ **Backup & Restore toàn bộ Driver 1-Click** (`pnputil`).
  - **Old Driver Store Cleanup**: Dọn các gói driver OEM cũ dư thừa, khóa cứng bảo vệ 100% driver đang hoạt động (`IN USE`).
- **App Updater (Microsoft WinGet)**: Tìm kiếm, chọn nhiều ứng dụng (**Multi-select**) và cập nhật âm thầm hàng loạt.
- **Smart App Uninstaller & Deep Leftover Cleaner**:
  - Hiển thị **Tần suất sử dụng thực** (*Frequent / Occasional / Rarely Used*) và **Dung lượng chiếm dụng**, hỗ trợ lọc & sắp xếp nhanh + gỡ hàng loạt (**Multi-select**).
  - **Chờ gỡ cài đặt xong hoàn toàn** (theo dõi cả tiến trình con tách rời và xác minh Registry) rồi mới quét sâu file/thư mục sót lại ở 6 vị trí (`Install Folder`, `AppData Roaming/Local`, `ProgramData`, `Program Files`, `Start Menu`) và đưa an toàn vào **Recycle Bin**.
- **Tối ưu trình duyệt tự động (7 trình duyệt)**: Tự động tối ưu **Chrome, Edge, Brave, Cốc Cốc, Firefox, Opera/GX & Vivaldi** qua Win32 HKCU Policy (tắt chạy ngầm, bật Memory Saver/Sleeping Tabs, giới hạn dung lượng cache, giảm telemetry — có 1-Click Rollback), giải phóng RAM trình duyệt không đóng tab và **Auto Browser Guard**.
- **Gaming & Focus Mode Booster & Autoruns-Lite**: Tăng tốc theo phiên (High Performance + Windows **EcoQoS** Efficiency Mode, 1-click khôi phục) kèm trình quản lý Dịch vụ bên thứ 3, Scheduled Tasks và chuyển Menu chuột phải Win11 Classic.
- **Disk Defrag & TRIM Analyzer**, **Startup Manager**, **DNS Benchmark song song**, **Safe Windows Debloater**, và bảng lệnh nhanh **`Ctrl+K` Command Palette**.

### 4. Security Audit & Live Network Firewall Control
- **Kiểm toán & Gia cố bảo mật 1-Click**: Kiểm tra Windows Defender, Firewall, UAC, SMBv1, RDP/NLA, BitLocker, Privacy và mục khởi động đáng ngờ.
- **Hosts Ad / Tracker / Malware Shield**: Chặn quảng cáo, tracker & malware cấp hệ thống bằng danh sách mã nguồn mở uy tín (HaGeZi Light / StevenBlack Unified) với **0% CPU nền**, tự sao lưu `hosts.winmanager.bak`, Custom Allowlist và 1-click khôi phục.
- **Giám sát mạng Native & Tường lửa chủ động**:
  - Dùng Win32 **`GetExtendedTcpTable`** + bộ đệm chữ ký số **Authenticode** (`Signed` / `UNSIGNED`) và tự động chấm điểm rủi ro (`HIGH RISK / MEDIUM / SAFE`) nhanh gấp 5x–10x.
  - Hành động tức thì qua hộp thoại xác nhận: **Reveal** (mở thư mục `.exe`), **Block IP**, **Block App** trên Windows Firewall, **Kill Process**, và danh sách **Active Firewall Blocklist (1-Click Unblock)** với khóa bảo vệ tuyệt đối các tiến trình nhân Windows.

### 5. Diagnostics & Deep Auto-Repair
- **11 Công cụ tự động sửa lỗi chuyên sâu**: SFC, DISM RestoreHealth, Reset Windows Update, Sửa Microsoft Store & WinGet, Reset Mạng/Winsock/DNS, Sửa Audio & Print Spooler, Khôi phục Explorer & Icon Cache, Sửa WMI & Đồng bộ giờ hệ thống.
- **Battery & NVMe Health Lab + BSOD Minidump Analyzer**: Đo độ chai pin, chu kỳ sạc, thông số S.M.A.R.T. NVMe và phân tích `C:\Windows\Minidump\*.dmp` chỉ ra driver gây màn hình xanh (BSOD).
- **Hardware Audit**: Kiểm tra tần số quét màn hình (Hz), cấu hình kênh RAM, HAGS, Game Mode và Pagefile.

### 6. Tự động cập nhật & Tiện ích cài đặt
- **GitHub Auto-Update**: Tự động kiểm tra bản mới 1 lần khi mở phần mềm (0% CPU nền) và hỗ trợ **tự tải & nâng cấp 1-click** (chỉ cho phép domain GitHub HTTPS, tự xác minh **SHA-256**, sao lưu `.bak` và khởi động lại).
- Hỗ trợ bật/tắt **Khởi động cùng Windows**, tạo nhanh **Desktop / Start Menu Shortcut**, và thiết lập lịch bảo trì tự động hàng tuần.

---

<a id="cam-ket-bao-mat--an-toan"></a>
## Cam kết Bảo mật & An toàn

- **Hộp thoại xác nhận minh bạch**: Mọi tác vụ dọn rác, gỡ ứng dụng, chặn tường lửa hay tinh chỉnh hệ thống đều hiển thị chi tiết trước khi thực hiện.
- **Xác minh toàn vẹn (`SHA256SUMS.txt`)**: Mỗi bản phát hành đều đính kèm mã băm SHA-256 chính thức để người dùng và bộ Auto-Update đối chiếu chống giả mạo.
- **Hoàn tác an toàn**: File dọn từ Space Radar / Uninstaller đưa vào **Recycle Bin**; Tweak hệ thống có **1-Click Rollback**; Quy tắc Firewall có **1-Click Unblock**; Cập nhật Driver tự động tạo **Backup + Restore Point**.

---

<div align="center">

Phát triển & Phát hành bởi **SMVie**  
[https://github.com/SMVie/WinManager](https://github.com/SMVie/WinManager)

</div>
