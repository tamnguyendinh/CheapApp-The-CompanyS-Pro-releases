# The CompanyS Pro - **Version 0.1.2**

[Tiếng Việt](README_VN.md) | [English](README_EN.md) | [Lịch sử Phiên bản](change.md)

**The CompanyS Pro** là ứng dụng desktop đa nền tảng (**Windows, macOS, Linux**) viết bằng **Go** + **Fyne**, hợp nhất **2 tính năng lớn** giúp lập trình viên và đội ngũ phát triển làm việc với AI một cách bài bản, liên tục và không gián đoạn:

1. **Company (`CEO-Kit`)** — Bộ máy điều phối đa tác nhân AI chuẩn hóa (`ceo-kit` CLI + MCP Server) tích hợp sẵn hướng dẫn vận hành tương tác ngay trong ứng dụng.
2. **Accounts Manager** — Trình quản lý đa tài khoản, giám sát quota thời gian thực và tự động chuyển đổi tài khoản không gián đoạn cho các AI IDE.

![Giao diện chính The CompanyS Pro — ModuleHome với phím nổi 3D Company và Accounts Manager](assets/readme/app_home.png)

---

## Chi tiết Tính năng

### 1. Company (`CEO-Kit` — Phòng Kỹ thuật Phần mềm AI)

Biến AI IDE của bạn thành một phòng kỹ thuật phần mềm vận hành theo kỷ luật chặt chẽ, tách biệt rạch ròi giữa chiến lược, thi công, kiểm thử và nghiệm thu độc lập:

![Đội hình Tác chiến CEO-Kit — Ma trận Điều phối 9 Lanes & Zero-Trust](assets/readme/company_ceo_workflow.png)

- **Đội hình 9 vai trò chuyên biệt (Lanes):**
  - **CEO (`ceo-kit ceo`):** Điều phối tổng thể, cấp hợp đồng nguyên văn, quản lý vòng đời subagent và bàn giao giữa các lane — không trực tiếp sửa mã nguồn hay tự kiểm toán thay chuyên gia.
  - **Nhánh Chiến lược:** **System Architect** (thảo luận kiến trúc Mode 0, viết SPEC Mode 1A, Báo cáo Đặc tả Mode 1B, lập Plan Mode 2) và **Strategic Planner** (chia nhỏ kế hoạch nguyên tử kèm 4 sổ cái trạng thái thực tế).
  - **6 tầng thực thi chuyên biệt:** **Engineer** (tiền kiểm codebase & khóa Touch-Map) → **Coder** (thi công chính xác theo đặc tả) → **QA** (kiểm thử runtime thực tế & thu thập bằng chứng) → **Supervisor** (kiểm toán độc lập theo nguyên tắc **Zero-Trust**, thẩm quyền duy nhất cấp `PASS`/`REJECT`) → **Mechanical Planner** (cập nhật tiến độ sổ cái) → **Release** (đóng gói, SHA-256 và xuất bản theo 3 nhánh `app-desktop`, `web-vps`, `web-pc-docker`).
  - Tích hợp giao thức cứu hộ khẩn cấp **FAST BLOCK / FAST REJECT** khi phát sinh lỗi tiền điều kiện ngoài phạm vi.
- **Đóng gói sẵn `ceo-kit` (CLI & MCP Server):**
  - Hoạt động đồng thời như một **CLI** (`ceo-kit init`, `ceo-kit help`, `ceo-kit <lane>`) và **MCP Server `"ceo-kit"`** với 4 công cụ chuẩn (`ceo_kit`, `get_lane_skill`, `get_lane_reference`, `ceo_command`).
  - Toàn bộ luật vai trò và biểu mẫu được nhúng trực tiếp trong binary `ceo-kit` làm một nguồn chân lý duy nhất (**SSOT**).
- **Tự động cài đặt, cấu hình & tự phục hồi (`Self-Heal`) cho 5 công cụ AI:**
  - Tự động đăng ký MCP Server `"ceo-kit"` và đồng bộ hướng dẫn cho **Antigravity, Codex, Cursor, Claude Desktop, Claude Code** ngay khi cài đặt hoặc khởi động ứng dụng.
  - Tự động khởi tạo/cập nhật ngữ cảnh dự án vào `AGENTS.md` và `CLAUDE.md` (trong khối quản lý `<!-- ceo-kit:start --> ... <!-- ceo-kit:end -->`, được tự động bảo vệ trong `.gitignore` và giữ nguyên mọi nội dung cá nhân bên ngoài).
  - **Nâng cấp an toàn phiên (Session-Safe Upgrades):** Cài đặt và tự động cập nhật bảo toàn kết nối MCP đang chạy của các IDE mà không làm gián đoạn tác vụ.
- **Không gian hướng dẫn tương tác `Company → Software Room` ngay trong app:**
  - Tích hợp sẵn 4 tab hướng dẫn song ngữ **VN / EN**: (1) Tổng quan & 2 sơ đồ kiến trúc phóng to được, (2) Khởi động nhanh & Prompt mẫu sao chép 1 chạm, (3) Quy trình 5 bước làm việc với System Architect, (4) Danh mục đầy đủ 9 Lanes, 4 MCP Tools & lệnh CLI.
  - Thiết kế mở rộng theo kiến trúc phòng ban (`DepartmentRoom`), sẵn sàng bổ sung các phòng chức năng mới trong tương lai.

![Sơ đồ Kiến trúc Điều phối Chi tiết CEO-Kit & Giao thức FAST BLOCK / FAST REJECT](assets/readme/company_ceo_architecture.png)

---

### 2. Accounts Manager (Quản lý & Chuyển đổi Đa Tài khoản)

Nếu bạn sử dụng nhiều tài khoản (cá nhân, công ty, dự án ngoài) và mất thời gian đăng nhập/đăng xuất hoặc bị gián đoạn giữa chừng khi hết hạn mức — **Accounts Manager** giải quyết trọn vẹn bài toán này.

> **Khi tài khoản được chuyển tự động, tất cả công việc đang làm vẫn tiếp tục bình thường, tuyệt đối không bị gián đoạn, không cần can thiệp thủ công.**
>
> **An toàn vì tuân thủ theo cơ chế chuyển đổi tài khoản được các IDE cho phép (Antigravity, Codex, và tiếp tục mở rộng cho các AI IDE khác). Không can thiệp mã nguồn của IDE, không dùng cơ chế bọc API.**

![Giao diện Accounts Manager — Giám sát Quota 5h/Tuần, Auto Switch và Mask Accounts](assets/readme/accounts_manager.png)

- **Đồng bộ Quota tức thì khi khởi động (Initial Sync tại `t = 0`):**
  - Xóa bỏ độ trễ 60 giây khi mở ứng dụng, tự động kéo dữ liệu quota mới nhất ngay trong giây đầu tiên bất kể công tắc AutoSwitch đang BẬT hay TẮT.
  - Tự động kích hoạt chuyển đổi dự phòng tức thì ngay khi mở app nếu phát hiện tài khoản đang dùng đã cạn kiệt.
- **Thuật toán AutoSwitch 3 Giai đoạn chống nhảy lặp (Anti-Thrashing):**
  - **Giai đoạn 1 (Phát hiện):** Giám sát liên tục phát hiện cạn kiệt quota thời gian thực qua mã lỗi 429 và đánh giá telemetry chu kỳ nền chủ động.
  - **Giai đoạn 2 (Lọc ứng viên & Chống nhảy lặp):** Áp dụng ngưỡng hạn mức an toàn nghiêm ngặt **> 2%** (loại bỏ hoàn toàn tài khoản `<= 2%`) cùng điều kiện "VÀ" bắt buộc (**5h > 2% VÀ Tuần > 2%**), triệt tiêu hiện tượng nhảy tài khoản liên tục (Thrashing / Flapping Loop).
  - **Giai đoạn 3 (Sắp xếp Burn-down & Preflight an toàn):** Luân chuyển đến tài khoản dự phòng tối ưu nhất theo nguyên tắc Burn-down (ưu tiên hạn mức tuần còn khỏe thấp nhất trước `w1 < w2`), kết hợp kiểm tra preflight trực tiếp trước khi chốt chuyển đổi.
- **Giao diện lưới thẻ tài khoản trực quan:** Hiển thị trạng thái rõ ràng cho từng tài khoản:
  - `[✔ Đang dùng]`: Tài khoản đang hoạt động trong IDE tương ứng (**Antigravity**, **Codex**).
  - `[Chuyển]`: Đổi sang tài khoản này ngay lập tức chỉ với 1 chạm.
  - `[Cần OAuth]`: Nhắc nhở tài khoản cần đăng nhập để cấp quyền xác thực.
- **Dashboard theo dõi Quota chi tiết:** Theo dõi phần trăm quota còn lại theo cả chu kỳ **5 giờ** và **Tuần**; thanh tiến trình tự đổi màu theo mức độ khả dụng (xanh: dồi dào, vàng: trung bình, đỏ: sắp cạn), hỗ trợ làm mới toàn bộ hoặc từng tài khoản tức thì.
- **Khôi phục hạn ngạch (Reset Usage):** Hỗ trợ kiểm tra và kích hoạt lượt reset hạn ngạch trực tiếp trên thẻ tài khoản **Codex** khi khả dụng.
- **Kiểm soát & Bảo vệ toàn diện:**
  - **Công tắc AutoSwitch:** Bật/tắt chế độ tự động chuyển đổi dự phòng chỉ với 1 gạt.
  - **Ẩn thông tin tài khoản (Mask Accounts):** Che email/định danh tài khoản chỉ với 1 chạm khi quay màn hình hoặc chia sẻ với đồng nghiệp.
  - **Nút xóa an toàn:** Dọn dẹp tài khoản không còn dùng kèm hộp thoại xác nhận Danger, bảo vệ tuyệt đối tránh xóa nhầm tài khoản đang hoạt động.
  - **Thanh trạng thái thời gian thực:** Cập nhật trực tiếp trạng thái hệ thống (`IDLE`, `EVALUATING`, `SWITCHING`, `SWITCHED`...).

---

### 3. Trải nghiệm Ứng dụng Chung (Desktop Shell & UX)

- **Khung đa mô-đun (`ModuleHome`) & Phím nổi 3D:** Màn hình khởi đầu gọn sạch cùng thanh điều hướng dạng **phím nổi 3D (3D Raised Keycap)** chuyển đổi tức thì giữa **Company** và **Accounts Manager**.
- **Cửa sổ không viền mượt mà & Đóng ứng dụng an toàn:** Hỗ trợ phản hồi ngay cú bấm đầu tiên, Windows Snap, kéo viền đổi kích thước, bo góc/viền tối Windows 11 và đóng ứng dụng an toàn (dừng gọn các tác vụ nền, lưu đầy đủ tùy chọn trước khi thoát).
- **3 chủ đề giao diện & Song ngữ Anh – Việt:** Chuyển đổi tức thì giữa **Dark**, **Light**, **Warm** và ngôn ngữ **VN / EN** đồng bộ trên toàn bộ ứng dụng.
- **Always-on-Top & Khay hệ thống (System Tray):** Ghim cửa sổ luôn nổi trên màn hình để theo dõi nhanh, hoặc thu nhỏ xuống Taskbar / System Tray (tự tạm dừng dải quote khi ẩn và khôi phục trọn vẹn trạng thái phóng to).
- **Cài đặt gọn sạch & Tự động cập nhật nền:** Trải nghiệm Zero-Console với bộ cài chuẩn cho từng hệ điều hành và cơ chế tự kiểm tra, nâng cấp nền qua GitHub Releases.

---

## Cài đặt & Khởi chạy

### 1. Bản phát hành Windows chính thức (Bộ cài MSI)

**The CompanyS Pro** được phát hành chính thức qua trang [**Releases**](https://github.com/tamnguyendinh/CheapApp-The-CompanyS-Pro-releases/releases) dưới dạng bộ cài Windows gắn phiên bản (`The_CompanyS_Pro_<version>-windows-amd64.msi`):
- Tải `The_CompanyS_Pro_<version>-windows-amd64.msi` từ trang [**Releases**](https://github.com/tamnguyendinh/CheapApp-The-CompanyS-Pro-releases/releases) và đối chiếu mã kiểm tra SHA-256 trong `checksums.txt`.
- Chạy bộ cài để cài đặt gọn sạch (giữ nguyên dữ liệu người dùng khi nâng cấp) và khởi chạy ứng dụng.
- Các bản cập nhật mới sẽ được kiểm tra và nâng cấp tự động qua kênh GitHub Releases.

### 2. Cài đặt một dòng cho macOS & Linux (Không cần `sudo`)

Cài đặt bản phát hành mới nhất đã xác thực cho **macOS** (Apple Silicon & Intel) hoặc **Linux** (`x64` & `ARM64`) trong không gian người dùng (hoặc tải trực tiếp gói `.tar.gz` kèm `checksums.txt` từ trang [**Releases**](https://github.com/tamnguyendinh/CheapApp-The-CompanyS-Pro-releases/releases)):

```sh
curl -fsSL https://raw.githubusercontent.com/tamnguyendinh/CheapApp-The-CompanyS-Pro-releases/main/install.sh | sh
```

### 3. Hướng dẫn sử dụng nhanh

#### A. Bắt đầu với Company (`CEO-Kit`)
1. **Nạp cấu hình MCP:** Sau lần cài đặt hoặc nâng cấp đầu tiên, hãy khởi động lại các AI IDE đang mở (**Antigravity, Codex, Cursor, Claude Desktop, Claude Code**) để nạp máy chủ MCP `"ceo-kit"` vừa được cấu hình tự động.
2. **Bổ nhiệm CEO cho dự án:** Mở repository trên AI IDE của bạn và gửi câu lệnh khởi tạo lần đầu:
   - Lần đầu setup repo: `Tôi bổ nhiệm bạn làm CEO, nạp ceo-kit MCP lên để có thông tin điều hành.` *(hoặc chạy `ceo-kit init` trong terminal tại thư mục gốc dự án)*.
   - Các phiên làm việc sau trên cùng repo: `Tôi bổ nhiệm bạn làm CEO, hãy chuẩn bị sẵn sàng.`
3. **Tra cứu hướng dẫn trực tiếp trong app:** Mở mục **Company → Software Room** trong **The CompanyS Pro** để xem sơ đồ kiến trúc, quy trình 5 bước làm việc với System Architect và sao chép nhanh các prompt chuẩn.

#### B. Bắt đầu với Accounts Manager

Mở **The CompanyS Pro** (có sẵn shortcut trên màn hình Desktop) và chọn tab **Accounts Manager**:

- **Môi trường Antigravity:**
  1. Đăng nhập các tài khoản dùng Antigravity vào **Chrome**.
  2. Bấm nút **Thêm (`Add`)**, chọn **Quét Chrome (`Scan Chrome`)**, rồi bấm **Thêm (`Add`)** các tài khoản muốn dùng.
  3. Nếu tài khoản nào chưa xác thực OAuth sẽ hiển thị trạng thái **`[Cần OAuth]` (`[Need OAuth]`)** — hãy đăng nhập tài khoản đó vào **Antigravity**; phần mềm sẽ tự động nhận diện các tài khoản đã đăng nhập.
  4. Muốn thêm tài khoản mới, **Sign out** khỏi Antigravity rồi đăng nhập tài khoản tiếp theo — lặp lại cho đến khi thêm đủ toàn bộ tài khoản muốn dùng.
  5. Gạt bật nút **Tự động (`Auto Switch`)** là xong *(hoặc bấm **Chuyển (`Switch`)** trên từng thẻ khi muốn chuyển thủ công)*.
- **Môi trường Codex:**
  - Tương tự về cách vận hành: chọn mục **Codex**, bấm **Thêm tài khoản Codex (`Add Codex account`)** để đăng nhập OAuth qua trình duyệt (hoặc mở Codex để phần mềm tự đồng bộ phiên đang dùng), lặp lại cho các tài khoản dự phòng rồi gạt bật **Tự động (`Auto Switch`)** *(hoặc bấm **Chuyển (`Switch`)** thủ công)*.

---

## An toàn, Bảo mật & Bản quyền

- **Bảo mật dữ liệu cục bộ:**
  - *Accounts Manager:* Toàn bộ dữ liệu phiên và OAuth tài khoản được lưu trữ hoàn toàn trên máy cá nhân, không gửi lên bất kỳ máy chủ bên thứ 3 nào. Kết nối mạng chỉ phục vụ kiểm tra quota với hệ thống chính thức và tự động cập nhật ứng dụng qua GitHub Releases.
  - *Company (`CEO-Kit`):* Toàn bộ kỹ năng/quy trình nằm cục bộ trong binary `ceo-kit`, chỉ cấu hình tệp MCP cục bộ trên máy và tự động thêm `AGENTS.md`/`CLAUDE.md` vào `.gitignore` — không thu thập hay gửi mã nguồn dự án ra bên ngoài.
- **Tuân thủ chuẩn mực IDE:** Cơ chế chuyển đổi tài khoản tuân thủ đúng quy chuẩn được các IDE cho phép (**Antigravity, Codex**); không can thiệp mã nguồn/binary của IDE và không dùng cơ chế bọc API.
- **Lịch sử phiên bản:** Toàn bộ ghi chú phát hành và lịch sử thay đổi các phiên bản được lưu tập trung tại [`change.md`](change.md).
- **Bản quyền thương mại:** Copyright (c) 2026 Tam Nguyen / CheapApp. All Rights Reserved. Đây là phần mềm thương mại độc quyền (không phải mã nguồn mở hoặc phần mềm miễn phí). Xem chi tiết tại [`LICENSE`](LICENSE).
