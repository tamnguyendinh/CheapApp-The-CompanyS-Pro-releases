# The CompanyS Pro - **Version 0.1.0**

[Tiếng Việt](README_VN.md) | [English](README_EN.md)

Nếu bạn có 1 tài khoản cá nhân, 1 tài khoản công ty, 1 tài khoản để làm dự án bên ngoài; mỗi khi chuyển tài khoản để làm việc cứ phải sign in/out mất thời gian thì công cụ này chính là dành cho bạn.

### **Khi tài khoản được chuyển tự động, tất cả công việc đang làm vẫn tiếp tục bình thường, tuyệt đối không bị gián đoạn, không cần can thiệp thủ công.**

### **An toàn vì tuân thủ theo cơ chế chuyển đổi tài khoản được các IDEs cho phép. Không can thiệp mã nguồn của IDEs (Antigravity, ChatGPT app, Claude Code, ...), không dùng cơ chế bọc API.**

Ứng dụng desktop đa nền tảng (**Windows, macOS, Linux**) viết bằng **Go**, giúp quản lý nhiều tài khoản, theo dõi quota theo thời gian thực và chuyển đổi tài khoản đang dùng trên các IDEs (**Antigravity, ChatGPT app, Claude Code, ...**) một cách linh hoạt, an toàn. Ứng dụng cung cấp giao diện desktop **Fyne** đồ họa trực quan, hiện đại, mang lại trải nghiệm Zero-Console mượt mà, cài đặt gọn sạch qua gói cài đặt chính thức cho từng hệ điều hành và tự động cập nhật nền.

Ứng dụng tích hợp toàn diện hệ thống **Chuyển Đổi Tài Khoản Tự Động (Autonomous Multi-Account Switcher & Failover Daemon)** với đường ống 3 giai đoạn nâng cao (v1.0.3.2) tích hợp bộ lọc chống nhảy tài khoản lặp (Anti-Thrashing Guard). Người dùng có thể linh hoạt chọn giữa chuyển tài khoản thủ công (bằng nút **Chuyển** trên GUI) và chuyển đổi tự động hoàn toàn (AutoSwitch). Khi bật chế độ Tự động, hệ thống tự động giám sát quota, phát hiện cạn kiệt tài nguyên, tự phục hồi thử lại trong bộ nhớ, sàng lọc ứng viên sạch và tự động chọn tài khoản dự phòng tối ưu nhất theo thuật toán **Burn-down Sorter** mà không làm gián đoạn dòng suy nghĩ công việc của lập trình viên.

## Tính năng nổi bật (Trải nghiệm người dùng)

- **Khung đa mô-đun & `Company → Software Room`:**
  - Tích hợp màn hình khởi đầu `ModuleHome` cùng cụm tab điều hướng dạng **phím nổi 3D (3D Raised Keycap)** chuyển đổi mượt mà giữa **Accounts Manager** và không gian hướng dẫn tương tác 4 tab song ngữ **Software Room**.
- **Tích hợp sẵn `ceo-kit` (CLI & MCP Server):**
  - Đóng gói sẵn CLI và máy chủ MCP `ceo-kit` tự động cấu hình quy trình điều phối đa tác nhân và ngữ cảnh cho các IDE hỗ trợ.
- **Cửa sổ không viền mượt mà & Đóng ứng dụng an toàn:**
  - Điều khiển cửa sổ desktop mượt mà (phản hồi ngay cú bấm đầu tiên, Windows Snap, kéo viền đổi kích thước, bo góc/viền tối Windows 11 và khay hệ thống động trên Windows, macOS, Linux).
  - Đảm bảo dừng gọn gàng các tác vụ theo dõi nền và lưu toàn bộ tùy chọn cá nhân trước khi thoát hoàn toàn từ cửa sổ chính.
- **Đồng bộ Quota tức thì khi khởi động (Initial Sync tại t = 0):**
  - Xóa bỏ hoàn toàn độ trễ 60 giây khi mở ứng dụng, tự động kéo dữ liệu quota mới nhất từ hệ thống của các IDEs hỗ trợ (**Antigravity, ChatGPT app, Claude Code, ...**) ngay trong giây đầu tiên.
  - Hoạt động tức thì bất kể công tắc AutoSwitch đang BẬT hay TẮT, cập nhật ngay số liệu quota lên toàn bộ thẻ tài khoản.
  - Tự động kích hoạt chuyển đổi tài khoản ngay khi mở app nếu phát hiện tài khoản đang dùng đã cạn kiệt, đảm bảo chuyển đổi dự phòng tức thì mà không cần người dùng thao tác thủ công.
- **Thuật toán AutoSwitch 3 Giai đoạn Thông minh (v1.0.3.2):**
  - **Giai đoạn 1 (Phát hiện):** Giám sát liên tục phát hiện cạn kiệt quota thời gian thực qua mã lỗi 429 và đánh giá telemetry chu kỳ nền chủ động.
  - **Giai đoạn 2 (Lọc ứng viên & Chống nhảy lặp Thrashing):** Áp dụng ngưỡng hạn mức tuần an toàn nghiêm ngặt **> 2%** (loại bỏ hoàn toàn các tài khoản <= 2%) cùng điều kiện "VÀ" bắt buộc (**5h > 2% VÀ Tuần > 2%**), triệt tiêu triệt để hiện tượng nhảy tài khoản liên tục (Thrashing / Flapping Loop).
  - **Giai đoạn 3 (Sắp xếp Burn-down & Preflight an toàn):** Luân chuyển đến tài khoản dự phòng tối ưu nhất theo nguyên tắc Burn-down (ưu tiên tuần thấp nhất trước `w1 < w2`), thực hiện kiểm tra preflight thăm dò quota thực tế trước khi chốt chuyển đổi.
- **Giao diện lưới thẻ tài khoản trực quan:** Danh sách tài khoản hiển thị dạng lưới tiện quan sát với các trạng thái rõ ràng:
  - `[Dùng]`: Tài khoản đang hoạt động trong IDE tương ứng (**Antigravity, ChatGPT app, Claude Code, ...**).
  - `[Chuyển]`: Đổi sang tài khoản này nhanh chóng chỉ với 1 thao tác bấm.
  - `[Cần OAuth]`: Nhắc nhở tài khoản cần đăng nhập trong IDE để cấp quyền truy cập.
- **Nút xóa an toàn:** Hỗ trợ dọn dẹp các tài khoản không còn dùng (Inactive). Tích hợp hộp thoại xác nhận Danger để bảo vệ tuyệt đối, tránh xóa nhầm tài khoản đang hoạt động.
- **Công tắc AutoSwitch tự động:** Gạt bật/tắt chế độ tự động chuyển đổi tài khoản ngay khi cạn kiệt quota, đảm bảo công việc code diễn ra liên tục, không bị đứt mạch suy nghĩ.
- **Thanh trạng thái thời gian thực:** Cập nhật sống động trạng thái hoạt động của hệ thống (`IDLE`, `EVALUATING`, `SWITCHING`, `SWITCHED`...).
- **Dashboard theo dõi Quota chi tiết:** Theo dõi trực quan phần trăm quota còn lại của các mô hình trên từng IDE (**Antigravity, ChatGPT app, Claude Code, ...**) theo cả chu kỳ 5h và chu kỳ Tuần; thanh tiến trình tự đổi màu theo mức độ khả dụng (xanh: dồi dào, vàng: trung bình, đỏ: sắp cạn).
- **Làm mới danh sách & quota tức thì:** Nút làm mới toàn bộ danh sách hoặc làm mới riêng biệt từng tài khoản chỉ trong tích tắc.
- **3 chủ đề giao diện hiện đại:** Tùy chọn chuyển đổi linh hoạt giữa giao diện **Dark**, **Light**, và **Warm** phù hợp với mắt nhìn.
- **Chế độ ghim Always-on-Top:** Giữ cửa sổ ứng dụng luôn nổi trên màn hình để tiện theo dõi hạn mức quota trong lúc làm việc.
- **Thu nhỏ xuống Taskbar & Khay hệ thống:** Thu gọn ứng dụng trực tiếp xuống thanh Taskbar hoặc khay hệ thống (tự tạm dừng dải quote khi thu nhỏ/ẩn) và khôi phục mượt mà không làm mất trạng thái phóng to.

## Cài đặt & Khởi chạy

### 1. Bản phát hành Windows chính thức (Bộ cài MSI)

**The CompanyS Pro** được phát hành chính thức qua trang [**Releases**](https://github.com/tamnguyendinh/CheapApp-The-CompanyS-Pro-releases/releases) dưới dạng bộ cài Windows gắn phiên bản (`The_CompanyS_Pro_<version>-windows-amd64.msi`):
- Tải `The_CompanyS_Pro_<version>-windows-amd64.msi` từ trang [**Releases**](https://github.com/tamnguyendinh/CheapApp-The-CompanyS-Pro-releases/releases) chính thức và đối chiếu mã kiểm tra SHA-256 trong `checksums.txt`.
- Chạy bộ cài để cài đặt gọn sạch (giữ nguyên dữ liệu người dùng khi nâng cấp) và khởi chạy giao diện.
- Các bản cập nhật mới tiếp theo sẽ được kiểm tra và nâng cấp tự động qua kênh GitHub Releases.

### 2. Cài đặt một dòng cho macOS & Linux (Không cần `sudo`)

Cài đặt bản phát hành mới nhất đã xác thực cho **macOS** (Apple Silicon & Intel) hoặc **Linux** (`x64` & `ARM64`) trong không gian người dùng (hoặc tải trực tiếp gói `.tar.gz` kèm `checksums.txt` từ trang [**Releases**](https://github.com/tamnguyendinh/CheapApp-The-CompanyS-Pro-releases/releases)):

```sh
curl -fsSL https://raw.githubusercontent.com/tamnguyendinh/CheapApp-The-CompanyS-Pro-releases/main/install.sh | sh
```

### 3. Hướng dẫn sử dụng nhanh

1. **Lưu tài khoản:** Đăng nhập tài khoản của bạn trong IDE tương ứng (**Antigravity**, **ChatGPT app**, **Claude Code**, ...), sau đó mở **The CompanyS Pro** và bấm **Làm mới danh sách** / **Thêm** để tự động lưu phiên. Lặp lại với các tài khoản khác khi cần lưu thêm.
2. **Chuyển đổi thủ công:** Bấm nút **Chuyển** trên thẻ tài khoản đã lưu để hoán đổi tài khoản đang làm việc.
3. **Chuyển đổi tự động:** Gạt bật công tắc **Tự động** (AutoSwitch). Ứng dụng sẽ tự động phát hiện khi tài khoản hiện tại hết hạn mức và tự động chuyển sang tài khoản kế tiếp tốt nhất mà không cần bạn can thiệp.

## An toàn, Bảo mật & Bản quyền

- **Bảo mật dữ liệu cục bộ:** Toàn bộ dữ liệu phiên và OAuth tài khoản được lưu trữ an toàn ngay trên máy tính cá nhân của bạn, không gửi lên bất kỳ máy chủ bên thứ 3 nào. Kết nối mạng chỉ phục vụ kiểm tra quota với hệ thống chính thức và tự động cập nhật phiên bản mới qua GitHub Releases.
- **Tuân thủ chuẩn mực:** Cơ chế chuyển đổi tuân thủ đúng quy chuẩn được các IDEs cho phép (**Antigravity, ChatGPT app, Claude Code, ...**), không can thiệp mã nguồn của IDEs và không dùng cơ chế bọc API.
- **Bản quyền thương mại:** Copyright (c) 2026 Tam Nguyen / CheapApp. All Rights Reserved. Đây là phần mềm thương mại độc quyền (không phải mã nguồn mở hoặc phần mềm miễn phí). Xem chi tiết tại [`LICENSE`](LICENSE).

## 📜 Lịch sử Phiên bản

## [Version 0.1.0] - 2026-12-04
- **Định danh desktop Pro độc lập & kênh phát hành riêng:** Phát hành **The CompanyS Pro** dưới dạng bản cài đặt đa nền tảng độc lập (`The_CompanyS_Pro` trên Windows, `The CompanyS Pro.app` trên macOS, `the-company-s-pro` trên Linux) phân phối qua `CheapApp-The-CompanyS-Pro-releases` kèm tự động cập nhật nền và khả năng cài đặt, vận hành song song hoàn toàn với bản tiêu chuẩn.
- **Hệ thống Chuyển Đổi Tài Khoản & Dự Phòng Tự Động:** Giám sát hạn mức 5 giờ và tuần theo thời gian thực (đồng bộ tức thì `t = 0` khi khởi động), chuyển đổi thủ công một chạm và tự động chuyển đổi dự phòng 3 giai đoạn chống nhảy lặp (**> 2%** cho cả chu kỳ 5h & tuần kết hợp thuật toán Burn-down Sorter) trên **Antigravity** và **Codex**.
- **Khung đa mô-đun, `Company → Software Room` & tích hợp `ceo-kit`:** Tích hợp màn hình `ModuleHome`, điều hướng mô-đun dạng phím nổi 3D (`Accounts Manager` & `Company — Software Room`), không gian hướng dẫn tương tác 4 tab song ngữ, bộ công cụ dòng lệnh & máy chủ MCP `ceo-kit` tự động cấu hình IDE, 3 chủ đề Dark/Light/Warm và giao diện song ngữ Anh – Việt.
- **Gói cài đặt:** Bộ cài Windows MSI (`The_CompanyS_Pro_0.1.0-windows-amd64.msi`), Linux (`x64` / `ARM64`), macOS (Apple Silicon / Intel), script cài đặt POSIX (`install.sh`) và bảng mã kiểm tra SHA-256 hợp nhất (`checksums.txt`).
