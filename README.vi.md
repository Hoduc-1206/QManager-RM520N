# QManager

<p align="center">
  <a href="README.md">English (README.md)</a> •
  <strong>🇻🇳 Tiếng Việt (README.vi.md)</strong> •
  <a href="docs/HUONG_DAN_SU_DUNG.md">📖 Hướng dẫn sử dụng chi tiết (Tiếng Việt)</a>
</p>

> [!IMPORTANT]
> **Quá trình phát triển đã được chuyển sang monorepo.** QManager cho RM520N-GL hiện được phát triển trong monorepo QManager chung cùng các phiên bản QManager khác. Kho lưu trữ gốc (`dr-dolomite/QManager-RM520N`) vẫn là nơi phát hành công khai cho RM520N: mọi bản phát hành mới đều tiếp tục được đăng tại đó để lệnh cài đặt, cập nhật OTA trong ứng dụng và tải xuống bản phát hành hoạt động như trước.
>
> Vui lòng tiếp tục báo lỗi tại repository gốc. Các Pull Request không còn được gộp trực tiếp tại repository gốc nữa; những PR đang mở vẫn được xem xét và nếu được chấp nhận sẽ được áp dụng trong monorepo kèm ghi nhận tác giả ở bản phát hành tiếp theo.
>
> **Ghi chú về bản fork này:** Đây là bản fork cá nhân của [dr-dolomite/QManager-RM520N](https://github.com/dr-dolomite/QManager-RM520N) có bổ sung **README tiếng Việt** và **[Hướng dẫn sử dụng chi tiết bằng tiếng Việt](docs/HUONG_DAN_SU_DUNG.md)** phục vụ người dùng Việt Nam. Mọi quyền tác giả và bản quyền thuộc về **DrDolomite** và các cộng tác viên gốc.

<div align="center">
  <img src="public/qmanager-mark.svg" alt="QManager" width="120" />
  <h3>Giao diện web hiện đại, tùy biến để quản lý modem Quectel</h3>
  <p>Trực quan hóa, cấu hình và tối ưu hóa hiệu năng modem di động ngay trên trình duyệt</p>

  ![Version](https://img.shields.io/badge/version-v0.1.20-blue?style=flat-square)
  ![License](https://img.shields.io/badge/license-MIT%20%2B%20Commons%20Clause-green?style=flat-square)
  ![Platform](https://img.shields.io/badge/platform-RM520N--GL-orange?style=flat-square)
  ![Next.js](https://img.shields.io/badge/Next.js-16-black?style=flat-square)
  ![React](https://img.shields.io/badge/React-19-61DAFB?style=flat-square)
</div>

---

<div align="center">
  <img src="docs/screenshots/dashboard-overview.png" alt="QManager Dashboard — Trạng thái mạng và thông tin thiết bị" width="900" />
  <br/><br/>
  <img src="docs/screenshots/dashboard-activity.png" alt="QManager Dashboard — Cộng gộp sóng mang (CA), thông số thiết bị, độ trễ thời gian thực và hoạt động gần đây" width="900" />
  <br/><br/>
  <img src="docs/screenshots/cellular-radio-info.png" alt="QManager — Trang Thông tin Di động và Sóng vô tuyến" width="900" />
  <br/><br/>
  <img src="docs/screenshots/about-device.png" alt="QManager — Trang Giới thiệu thiết bị" width="900" />
</div>

---

> **Lưu ý:** QManager là phiên bản kế nhiệm của [SimpleAdmin](https://github.com/dr-dolomite/simpleadmin-mockup), được xây dựng lại từ đầu với ngăn xếp công nghệ hiện đại và trải nghiệm người dùng tốt hơn. Nhánh này hướng tới modem **Quectel RM520N-GL** chạy hệ điều hành Linux nội bộ của chính modem (chipset SDXLEMUR, ARMv7l, kernel 5.4.210).

> **Các modem khác:** Bản dựng này chủ yếu được phát triển và kiểm thử trên RM520N-GL (chipset Qualcomm SDXLEMUR), nhưng do nhắm vào Linux gốc chạy trực tiếp trên modem thay vì phụ thuộc vào một router OpenWrt riêng, nó cũng có thể hoạt động trên các modem Quectel có kiến trúc nội bộ tương tự — đặc biệt là các dòng dùng chipset Qualcomm **SDX55 / SDXPRAIRIE**. Modem **Quectel RG501Q-EU** (SDX55) được hỗ trợ ở mức cộng đồng (chưa được nhóm phát triển chính xác nhận đầy đủ; hoan nghênh mọi báo cáo lỗi từ người dùng RG501Q-EU hoặc các modem SDX55/SDXPRAIRIE khác).

---

## 📖 Tài liệu Tiếng Việt

- **[Hướng dẫn sử dụng chi tiết (`docs/HUONG_DAN_SU_DUNG.md`)](docs/HUONG_DAN_SU_DUNG.md)** — Cẩm nang đầy đủ từ cài đặt, thiết lập lần đầu (Onboarding + mã `setup_code`), giải thích chỉ số sóng 4G/5G, khóa băng tần/trạm/tần số, xoay chỉnh ăng-ten 4x4 MIMO, cấu hình mạng (IP Passthrough, LAN, Ethernet 2.5GbE, TTL/MTU, Custom DNS, Traffic Engine), Watchdog, cảnh báo Email/SMS/Discord, Tailscale, đến sao lưu mã hóa, lệnh AT và xử lý sự cố.
- **[Tài liệu kỹ thuật gốc (`docs/README.md`)](docs/README.md)** — Mục lục tài liệu kiến trúc, API, backend, frontend và tham chiếu từng phân hệ (bằng tiếng Anh).

---

## Tính năng

### Giám sát Tín hiệu & Mạng
- **Bảng điều khiển tín hiệu thời gian thực (Live Signal Dashboard)** — Theo dõi RSRP, RSRQ, SINR theo thời gian thực cùng giá trị riêng từng ăng-ten (4x4 MIMO), cộng gộp sóng mang (Carrier Aggregation) và biểu đồ lịch sử 30 phút.
- **Thống kê ăng-ten (Antenna Statistics)** — Phân tách chi tiết chỉ số và mức chất lượng cho cả 4 cổng ăng-ten theo từng công nghệ (LTE / NR5G).
- **Căn chỉnh ăng-ten (Antenna Alignment)** — Thước điểm ngắm trực tiếp (Live Aim 0–100 tính từ 60% RSRP + 40% SINR) kết hợp công cụ ghi 3 vị trí để so sánh và đề xuất hướng lắp ăng-ten tối ưu.
- **Sự kiện mạng (Network Events)** — Tự động phát hiện thay đổi băng tần, chuyển trạm (handoff), thay đổi CA và các sự kiện mất/có kết nối.
- **Giám sát độ trễ & Trang web (Latency & Sites Monitor)** — Ping ICMP thời gian thực với lịch sử 24 giờ (8.640 mẫu), jitter, mất gói, biểu đồ tổng hợp (`1h` / `6h` / `24h`) và theo dõi thời gian kết nối TCP của tối đa 32 trang web (lưu lịch sử tới 90 ngày).
- **Kiểm tra chất lượng kết nối (Connectivity Engine)** — Dùng tiến trình ICMP `qmanager_ping` với mục tiêu chính (`cloudflare.com`) và 3 mục tiêu dự phòng (`google.com`, `1.1.1.1`, `8.8.8.8`), các mức độ nhạy (`sensitive`, `regular`, `relaxed`, `quiet`) và ngưỡng chất lượng (`standard`, `tolerant`, `very-tolerant`, `custom`). *(Lưu ý: trên nhánh hiện tại, kiểm tra HTTP/204 captive portal đã được thay bằng ICMP ping thuần — xem [docs/reference/connection-quality.md](docs/reference/connection-quality.md).)*
- **Thống kê lưu lượng & Đo tốc độ** — Tốc độ mạng trực tiếp (Mbps), bộ đếm lưu lượng RX/TX lưu bền vững qua khởi động lại (`rmnet_ipa0`), và công cụ Ookla Speedtest tích hợp.

### Cấu hình Di động
- **Khóa băng tần (Band Locking)** — Chọn và khóa các băng tần LTE / NR NSA / NR SA cụ thể để tối ưu tốc độ, kèm cơ chế tự động nhả khóa dự phòng (Band Failover).
- **Khóa trạm phát sóng (Tower Locking)** — Khóa vào trạm phát theo PCI (1–3 cell cho LTE, 1 cell cho NR SA), tùy chọn giữ sau khởi động lại (riêng từng sóng), tự động failover và lập lịch bật/tắt.
- **Khóa tần số (Frequency Locking)** — *(Thử nghiệm)* Khóa chính xác kênh EARFCN (tối đa 2) / ARFCN (tối đa 32 cặp `arfcn:scs`).
- **Quản lý APN & MBN** — Quản lý cấu hình APN (backend hỗ trợ 6 PDP context CID 1–6) kèm gợi ý nhà mạng (MNO presets) và chọn/kích hoạt tệp cấu hình băng rộng MBN của modem.
- **Hồ sơ SIM tùy chỉnh (Custom SIM Profiles)** — Lưu bộ cấu hình đầy đủ (APN + TTL/HL + Kịch bản kết nối + IMEI tùy chọn, tối đa 10 hồ sơ) gắn theo ICCID, tự động áp dụng khi khởi động hoặc đổi SIM.
- **Kịch bản kết nối (Connection Scenarios)** — Lưu, kích hoạt và lập lịch theo ngày/giờ các bộ cấu hình chế độ mạng và băng tần.
- **Độ ưu tiên mạng (Network Priority)** — Kéo thả sắp xếp thứ tự ưu tiên tìm mạng (`NR5G`, `LTE`, `WCDMA`).
- **Quét trạm (Cell Scanner)** — Quét toàn bộ (`AT+QSCAN=3,1`) và quét trạm lân cận nhanh (`neighbourcell`), so sánh tín hiệu, khóa trạm nhanh và xuất CSV.
- **Máy tính tần số (Frequency Calculator)** — Chuyển đổi hai chiều EARFCN/ARFCN ↔ tần số ngay trên trình duyệt (theo 3GPP TS 36.101 / TS 38.104).
- **Trung tâm SMS & Chuyển tiếp (SMS Center & Forwarding)** — Gửi/nhận SMS qua giao thức QMI WMS (`qsms`, không khóa cổng AT), giao diện hội thoại, tự động bắt mã OTP, cảnh báo liên kết lừa đảo và tự động chuyển tiếp SMS.
- **Cài đặt IMEI** — Đọc, sao lưu, thay đổi IMEI (có kiểm tra checksum Luhn), kèm trình tạo IMEI và tra cứu TAC / `imei.info`.
- **Mạng bị chặn (FPLMN / Blocked Networks)** — Xem và xóa danh sách mạng PLMN bị cấm trên SIM (`AT+CRSM=176,28539,0,0,12`).

### Cài đặt Mạng Cục bộ
- **IP Passthrough** — Cấp IP trực tiếp từ nhà mạng cho router/thiết bị phía sau qua Ethernet hoặc USB (hỗ trợ WithNAT / WithoutNAT, chọn MAC tự động/từ danh sách LAN/nhập tay).
- **Cấu hình LAN (Gateway IP)** — Đổi địa chỉ IP/subnet cổng LAN của modem (mặc định được chuẩn hóa từ `/22` về `/24` khi cài đặt) và tự động tính lại dải DHCP.
- **Ethernet 2.5GbE (`eth0`)** — Theo dõi trạng thái cổng LAN và cố định/giới hạn tốc độ liên kết (`auto`, `10`, `100`, `1000`, `2500` Mbps).
- **Cài đặt TTL / HL** — Chỉnh IPv4 TTL và IPv6 Hop Limit (1–255) bằng `iptables`/`ip6tables`, tự động miễn trừ 9 gói ICMPv6 ND/MLD để không hỏng SLAAC.
- **Cài đặt MTU** — Áp dụng MTU động (576–9000, mặc định 1500) cho giao diện `rmnet`.
- **Custom DNS** — Tùy chỉnh tối đa 4 máy chủ DNS (Cloudflare, Google, Quad9, AdGuard, ControlD hoặc nhập tay) và tùy chọn không fallback về DNS nhà mạng.
- **Traffic Engine (DPI Masking)** — Tích hợp zapret `tpws` v72.13 với chế độ **Video Optimizer** (theo danh sách tên miền) / **Full Bypass**, tùy chọn **Force TCP** (chặn QUIC UDP/443) và công cụ kiểm tra hiệu quả.

### VPN & Truy cập Từ xa
- **Tailscale VPN** — Cài đặt, cập nhật, kết nối và quản lý mạng mesh Tailscale ngay trong giao diện web; hỗ trợ bảng peer, cảnh báo trạng thái, tự chạy khi khởi động và công tắc Tailscale SSH.
- **Tường lửa cổng (Port Firewall)** — Tích hợp sẵn và bật mặc định; chỉ cho phép truy cập Web UI (80/443 hoặc cổng tùy chỉnh) trên các giao diện tin cậy (`lo`, `bridge0`, `eth0`, `tailscale0`), chặn truy cập từ `rmnet+`.

> **Lưu ý về công tắc Tailscale SSH:** QManager coi trạng thái công tắc SSH trong GUI (`/etc/qmanager/tailscale_ssh`) là nguồn chuẩn và sẽ áp dụng lại mỗi khi kết nối lại, nên thiết lập này không bị mất khi chạy `tailscale up --reset`. Nếu bạn mang bản cài Tailscale từ SimpleAdmin / RGMII Toolkit sang hoặc đổi trạng thái SSH qua CLI, GUI sẽ không thấy thay đổi đó — và lần kết nối lại tiếp theo từ GUI sẽ đặt lại theo giá trị công tắc đang lưu. Để đồng bộ lại, chỉ cần tắt rồi bật công tắc trong GUI một lần.

### Độ tin cậy, Cảnh báo & Giám sát
- **Connection Watchdog** — Máy trạng thái tự phục hồi 4 tầng: đăng ký lại mạng (`AT+COPS`) → khởi động lại sóng (`CFUN`) → chuyển SIM dự phòng → khởi động lại thiết bị (kèm giới hạn tần suất token bucket chống vòng lặp reboot).
- **Cảnh báo Email** — Thông báo qua Gmail SMTP (`msmtp`) khi kết nối phục hồi hoặc thiết bị khởi động lại, kèm thời lượng gián đoạn.
- **Cảnh báo SMS** — Thông báo mất kết nối, phục hồi và khởi động lại qua kênh điều khiển di động (`qsms` / QMI WMS) — gửi được ngay cả khi mạng dữ liệu đang mất!
- **Bot Discord** — Bot Go tùy chọn (`qmanager-discord`) gửi cảnh báo qua DM và hỗ trợ 10 lệnh slash (`/signal`, `/bands`, `/status`, `/events`, `/device`, `/sim`, `/watchcat`, `/reboot`, `/lock-band`, `/network-mode`).
- **Cập nhật phần mềm (Software Update)** — Kiểm tra, tải xuống, xác minh SHA-256 và cài đặt cập nhật OTA trực tiếp trong giao diện web (hỗ trợ tự động kiểm tra hằng ngày). *(Lưu ý: backend có sẵn hành động `rollback`, nhưng giao diện hiện chưa nối nút rollback.)*
- **Sao lưu & Khôi phục cấu hình (Config Backup)** — Sao lưu tới 20 phân mục cấu hình thành tệp `.qmbackup` được **mã hóa trên trình duyệt** bằng AES-256-GCM (PBKDF2-SHA256).
- **Kiểm tra sức khỏe & Báo cáo gỡ lỗi (System Health Check & Debug Report)** — Chạy 46 bài kiểm tra thuộc 8 nhóm và tạo báo cáo gỡ lỗi đã tự động ẩn thông tin nhạy cảm (IMEI, IMSI, ICCID, SĐT…).
- **Nhật ký hệ thống (System Logs)** — Trình xem log tập trung ngay trên giao diện và tiện ích CLI `qmanager_logread`.
- *(Ghi chú: tính năng **Low Power Mode** theo lịch từng được liệt kê ở README gốc hiện chưa được kích hoạt giao diện/dịch vụ trên nhánh này.)*

### Giao diện & Tiện ích Hệ thống
- **Chế độ Sáng / Tối (Dark/Light Mode)** — Hệ màu OKLCH đồng nhất, dễ nhìn cả trong nhà lẫn ngoài trời.
- **Thiết kế đáp ứng (Responsive)** — Hoạt động mượt trên máy tính, máy tính bảng và điện thoại.
- **Đa ngôn ngữ (i18n)** — Tích hợp sẵn 5 ngôn ngữ (`en`, `zh-CN`, `zh-TW`, `it`, `id`), có sẵn dữ liệu gói tiếng Nga (`ru`) trong kho mã và hệ thống cài gói ngôn ngữ cộng đồng.
- **Xác thực bằng Cookie & Chống brute-force** — Quản lý phiên an toàn kèm giới hạn thử sai theo bậc thang (30s → 120s → 300s → 900s).
- **Web Console** — Cửa sổ dòng lệnh (`ttyd`) tích hợp sẵn trong trình duyệt, bảo vệ bằng token dùng một lần 64 ký tự hex.
- **AT Terminal** — Gửi lệnh AT trực tiếp kèm 26 lệnh mẫu chia 6 nhóm, lệnh tùy chỉnh và lịch sử.
- **Trình hướng dẫn thiết lập lần đầu (Onboarding Wizard)** — Bảo vệ bằng mã `setup_code` dùng một lần, hướng dẫn cấu hình từng bước khi mới cài.
- **Adaptive Polling** — Tự động chuyển giữa 3 mức (`Active` / `Idle` / `Deep`) khi không có trình duyệt đang mở, giúp giảm tải CPU và nhiệt độ modem.

---

## Yêu cầu Tiên quyết

- Modem **Quectel RM520N-GL** có kết nối mạng RGMII Ethernet (hoặc thiết bị tương thích SDX55/SDXPRAIRIE như RG501Q-EU ở mức cộng đồng).
- **Entware** tại `/opt` (bộ cài sẽ tự động bootstrap Entware nếu chưa có, nhưng cần kết nối Internet).
- Quyền truy cập **ADB** hoặc **SSH** (quyền `root`) vào modem.

> **Lưu ý:** QManager hoạt động **hoàn toàn độc lập** — bạn **không** cần cài sẵn (hay gỡ) SimpleAdmin hoặc RGMII Toolkit. Bộ cài tự lo toàn bộ: bootstrap Entware, `lighttpd`, tạo user/group và thiết lập dịch vụ systemd.

---

## Cài đặt Nhanh

Kết nối ADB hoặc SSH vào modem (với quyền `root`) và chạy:

```sh
curl -fsSL -o /tmp/qmanager-installer.sh \
  https://github.com/dr-dolomite/QManager-RM520N/raw/refs/heads/main/qmanager-installer.sh && \
  bash /tmp/qmanager-installer.sh
```

Trình cài đặt tương tác sẽ tải bản phát hành mới nhất, xác minh mã băm SHA-256, bootstrap Entware (nếu cần), cài đặt `lighttpd`, triển khai frontend/backend QManager, cấu hình các dịch vụ systemd và tùy chọn cài đặt SSH (`dropbear`). Các gói đi kèm (`qmanager_atd`, `jq`, `dropbear`) được cài tự động. Mật khẩu SSH `root` sẽ tự động được đồng bộ theo mật khẩu Web UI trong lần thiết lập đầu tiên. Modem sẽ khởi động lại sau khi cài xong.

> **Nếu modem chưa có `curl`** (thường gặp trên firmware x5x/x6x như RM502, RM520, RM521), hãy cài qua Entware rồi gọi bằng đường dẫn tuyệt đối:
>
> ```sh
> opkg update && opkg install curl
> /opt/bin/curl -fsSL -o /tmp/qmanager-installer.sh \
>   https://github.com/dr-dolomite/QManager-RM520N/raw/refs/heads/main/qmanager-installer.sh && \
>   bash /tmp/qmanager-installer.sh
> ```
>
> **Nếu có `wget` nhưng không có `curl`**, dùng thẳng `wget` — bước kiểm tra đầu của bộ cài sẽ tự cài `curl` từ Entware (cần đã có Entware) để cập nhật OTA sau này hoạt động:
>
> ```sh
> wget -O /tmp/qmanager-installer.sh \
>   https://github.com/dr-dolomite/QManager-RM520N/raw/refs/heads/main/qmanager-installer.sh && \
>   bash /tmp/qmanager-installer.sh
> ```
>
> **Nếu cả `wget` và `curl` trên modem đều không hoạt động**, tải từ máy tính rồi đẩy qua ADB (ví dụ Windows PowerShell):
>
> ```powershell
> curl.exe -fsSL -o qmanager-installer.sh `
>   https://github.com/dr-dolomite/QManager-RM520N/raw/refs/heads/main/qmanager-installer.sh; `
>   adb push .\qmanager-installer.sh /tmp/; `
>   adb shell bash /tmp/qmanager-installer.sh
> ```
>
> Trong quá trình cài, QManager sẽ tạo symlink `/usr/bin/curl` để các lệnh sau này và cập nhật OTA tự tìm thấy `curl` trong `PATH` chuẩn.

> 💡 **Cài bằng giao diện đồ họa trên Windows:** Dự án cũng có công cụ `installer-gui/` cho phép cài đặt qua ADB hoặc SSH ngay trên Windows mà không cần modem có Internet để truy cập GitHub. Xem [installer-gui/README.md](installer-gui/README.md).

Xem chi tiết từng bước cài đặt, lấy mã `setup_code` và cấu hình sau cài tại **[Hướng dẫn sử dụng chi tiết](docs/HUONG_DAN_SU_DUNG.md)**.

### Nâng cấp

Từ **v0.1.5** trở lên, vào **System Settings → Software Update** để dùng tính năng cập nhật OTA (tải xuống, xác minh và cài đặt không cần SSH).

> **Lưu ý:** Bước nâng cấp từ `v0.1.4` → `v0.1.5` bắt buộc phải thực hiện qua ADB hoặc SSH vì CGI của `v0.1.4` thiếu quy tắc `sudo` để chạy trình cập nhật với quyền `root`. Từ `v0.1.5` trở đi, mọi bản cập nhật sau đều thực hiện được trên giao diện web.

### Gỡ cài đặt

```sh
# SSH vào modem (quyền root)
bash /tmp/qmanager_install/uninstall_rm520n.sh

# Bỏ qua lời nhắc xác nhận (dùng cho script tự động):
bash /tmp/qmanager_install/uninstall_rm520n.sh --force

# Không tự động khởi động lại sau khi gỡ:
bash /tmp/qmanager_install/uninstall_rm520n.sh --no-reboot

# Xóa luôn cấu hình, hồ sơ SIM, mật khẩu, bộ đếm dữ liệu và Tailscale:
bash /tmp/qmanager_install/uninstall_rm520n.sh --purge
```

Entware (`/opt/`) **luôn được giữ lại** kể cả khi dùng `--purge` — nếu muốn xóa, bạn cần gỡ thủ công theo hướng dẫn của script gỡ cài đặt.

### Đặt lại Mật khẩu

Nếu quên mật khẩu giao diện web QManager, hãy SSH vào modem với quyền `root` và chạy:

```sh
qmanager_reset_password
```

Lệnh này sẽ xóa mã băm mật khẩu (`/etc/qmanager/auth.json`), mã thiết lập cũ, toàn bộ phiên đăng nhập và bộ đếm thử sai, sau đó in ra **mã thiết lập dùng một lần** kèm liên kết để đặt mật khẩu mới — không cần cài lại. Chạy `qmanager_setup_code` nếu muốn xem lại mã hiện tại.

---

## Phụ thuộc Bổ sung

- **Đi kèm bộ cài (`dependencies/`):** `qmanager_atd` (broker AT/SMS/QMI viết bằng Rust của QManager, static ARMv7; `qcmd` và `qsms` là liên kết trỏ tới nó), `jq` (gói Entware), `dropbear` (máy chủ SSH).
- **Tải trong lúc cài đặt:** `speedtest` (Ookla Speedtest CLI, bản ARMv7 armhf — tải từ `install.speedtest.net`).
- **Cài từ Entware:** `lighttpd` + `lighttpd-mod-openssl`, `sudo`, và `coreutils-timeout` (chỉ trên BusyBox cũ hơn 1.30 dùng cú pháp `-t`).
- **Tùy chọn:** `msmtp` (cảnh báo Email) — có thể cài trực tiếp từ giao diện ứng dụng; `tpws` (Traffic Engine) và `tailscaled` (Tailscale VPN) được tải khi bạn kích hoạt.

---

## Ngăn xếp Công nghệ

| Tầng | Công nghệ |
|------|-----------|
| **Frontend** | Next.js 16, React 19, TypeScript 5 |
| **Giao diện (Styling)** | Tailwind CSS v4, hệ màu OKLCH, font Rethink Sans + JetBrains Mono |
| **Thành phần (Components)** | shadcn/ui (42+ component), Recharts, React Hook Form + Zod |
| **Backend** | Shell scripts (Bash / BusyBox ash), CGI endpoints qua `lighttpd` |
| **Lệnh AT & SMS** | `qcmd` → `qmanager_atd` (Rust broker) trên `/dev/smd11` (trực tiếp, không dùng `socat`); SMS qua `qsms` (QMI WMS) |
| **Quản lý dịch vụ (Init)** | `systemd` (các unit đặt tại `/lib/systemd/system/`) |
| **Quản lý gói** | Bun (môi trường phát triển), Entware `opkg` (trên thiết bị) |

---

## Kiến trúc Hệ thống

```
Browser --- authFetch() --- lighttpd --- CGI Scripts --- qcmd --- qmanager_atd --- /dev/smd11 --- Modem
                |                  |                       |
                |          Shell Libraries (51)      flock serialization
                |
        reads /tmp/qmanager_status.json
                |
         qmanager_poller
   (~3.7-4.0s cycle; idle/deep tiers)
```

Frontend là ứng dụng Next.js xuất tĩnh (static export) do `lighttpd` phục vụ từ `/usrdata/qmanager/www`. Backend là các shell script chạy trực tiếp trên Linux nội bộ của modem — gồm các CGI endpoint xử lý API và các daemon do `systemd` quản lý để thu thập dữ liệu.

**Luồng dữ liệu chính:**

- **Daemon `qmanager_poller`** truy vấn modem bằng lệnh AT mỗi chu kỳ (~3,7–4,0s; chỉ số từng ăng-ten mỗi 5 chu kỳ, thông số ấm mỗi 15 chu kỳ) khi có trình duyệt đang mở, tự động hạ xuống mức `idle` và `deep` với chu kỳ dài hơn khi không có ai xem, rồi ghi vào tệp đệm JSON ([adaptive polling](docs/reference/adaptive-polling.md)).
- **CGI endpoints** (95 tệp `.sh` + `operator-list.json`) đọc cache cho yêu cầu `GET` và chạy lệnh AT/helper cho yêu cầu `POST`.
- **React hooks** (73 custom hooks) gọi lớp CGI và quản lý trạng thái loading/lỗi/dữ liệu cũ.
- **Kênh AT** dùng `qcmd` (liên kết tới `qmanager_atd`) trực tiếp trên `/dev/smd11` (không cần cầu nối PTY `socat`).
- **Kênh QMI** (chỉ đọc qua QRTR) bổ sung thông số tín hiệu LTE ở chu kỳ `idle`/`deep` và cấu hình data-call; SMS chạy trên QMI WMS qua `qsms` mà không giữ khóa AT ([QMI lane](docs/reference/qmi-lane.md), [SMS](docs/reference/sms.md)).

**Thông tin nền tảng RM520N-GL:**

| Hạng mục | RM520N-GL |
|----------|-----------|
| Hệ điều hành | Vanilla Linux (SDXLEMUR, ARMv7l, kernel 5.4.210) |
| Init system | `systemd` |
| Root FS | Chỉ đọc (read-only) mặc định, remount RW khi cần ghi |
| Lưu trữ bền vững | Phân vùng `/usrdata/` |
| Web server | `lighttpd` (Entware) |
| Tường lửa | `iptables` / `ip6tables` |
| Cấu hình | Các tệp trong `/etc/qmanager/` (bí mật tại `/etc/qmanager-secrets/`) |

---

## Phát triển (Development)

### Yêu cầu

- [Bun](https://bun.sh/) (khuyến nghị) hoặc Node.js 18+

### Bắt đầu nhanh

```bash
# Clone repository
git clone https://github.com/Hoduc-1206/QManager-RM520N.git
cd QManager-RM520N

# Cài đặt thư viện phụ thuộc
bun install

# Chạy dev server (có thể bật lại rewrites() trong next.config.ts để proxy API tới modem 192.168.225.1)
bun run dev
```

Mở [http://localhost:3000](http://localhost:3000) trên trình duyệt.

### Đóng gói bản Production

```bash
# Xuất tĩnh vào thư mục out/
bun run build

# Đóng gói đầy đủ (kiểm tra icon + tạo tarball frontend/backend + checksum SHA-256)
bun run package
```

Lệnh `package` sẽ build frontend, đóng gói kèm backend scripts và các gói phụ thuộc thành tarball và tạo checksum SHA-256 sẵn sàng phát hành trên GitHub Releases.

---

## Cấu trúc Dự án

```
QManager/
├── app/                          # Các trang Next.js App Router (51 routes)
│   ├── dashboard/                # Trang chủ — giám sát tín hiệu thời gian thực
│   ├── cellular/                 # Thông tin di động, SMS, hồ sơ SIM, khóa band/trạm/tần số,
│   │                             #   quét trạm, APN, IMEI, FPLMN, ưu tiên mạng,
│   │                             #   thống kê và căn chỉnh ăng-ten
│   ├── local-network/            # IP Passthrough, Ethernet, DNS, TTL/MTU, Traffic Engine
│   ├── monitoring/               # Sự kiện mạng, chất lượng kết nối, độ trễ, cảnh báo,
│   │                             #   Watchdog, Tailscale
│   ├── system-settings/          # Cài đặt hệ thống, AT Terminal, Web Console, log, OTA,
│   │                             #   sao lưu cấu hình, kiểm tra sức khỏe, ngôn ngữ
│   └── (login, setup, reboot, about-device, support)
├── components/                   # Các component React (362 tệp .tsx)
│   ├── ui/                       # shadcn/ui primitives (42+ component)
│   ├── cellular/                 # Giao diện quản lý di động
│   ├── dashboard/                # Thẻ trên bảng điều khiển chính
│   ├── local-network/            # Giao diện cài đặt mạng cục bộ
│   ├── monitoring/               # Giao diện giám sát & cảnh báo
│   └── system-settings/          # Giao diện cài đặt hệ thống
├── hooks/                        # Custom React hooks (73 tệp)
├── types/                        # Định nghĩa kiểu TypeScript
├── lib/                          # Tiện ích (auth-fetch, earfcn, csv, i18n, config-backup)
├── constants/                    # Dữ liệu tĩnh (MNO presets, AT commands, IMEI presets)
├── scripts/                      # Backend shell scripts
│   ├── etc/systemd/system/       # Systemd units (27 qmanager-* + lighttpd, tailscaled)
│   ├── etc/sudoers.d/            # Quy tắc cấp quyền sudo cho CGI
│   ├── etc/qmanager/             # Tệp cấu hình mặc định
│   ├── usr/bin/                  # Daemons & tiện ích (52 tệp)
│   ├── usr/lib/qmanager/         # Thư viện shell dùng chung (51 tệp)
│   ├── www/cgi-bin/quecmanager/  # CGI endpoints (95 script .sh + operator-list.json)
│   ├── install_rm520n.sh         # Script cài đặt lên thiết bị
│   └── uninstall_rm520n.sh       # Script gỡ cài đặt sạch
├── dependencies/                 # Nhị phân ARM và gói đi kèm
│   ├── qmanager_atd              # ARM binary (AT/SMS/QMI broker; qcmd và qsms trỏ tới nó)
│   ├── jq.ipk                    # Trình xử lý JSON
│   └── dropbear_*.ipk            # Máy chủ SSH
├── installer-gui/                # Trình cài đặt GUI cho Windows (Python)
├── discord-bot/                  # Mã nguồn Bot Discord (Go)
├── native/                       # Mã nguồn qmanager_atd & qmi_probe (Rust)
├── docs/                         # Tài liệu (kèm HUONG_DAN_SU_DUNG.md tiếng Việt)
└── build.sh                      # Trình đóng gói tarball + checksum
```

---

## Các Dịch vụ Nền (Backend Services)

QManager đi kèm 27 unit systemd `qmanager-*` (**25 service** và **2 timer**: `qmanager-auto-update.timer` và `qmanager-dpi-ensure.timer`), cùng `lighttpd.service` và `tailscaled.service`:

| Dịch vụ (Service) | Mục đích |
|-------------------|----------|
| `qmanager-atd` | Broker AT/SMS/QMI (`qmanager_atd`) — quản lý trực tiếp `/dev/smd11`; `qcmd` và `qsms` liên kết tới dịch vụ này |
| `qmanager-auto-update` | Kiểm tra cập nhật tự động (được timer gọi hằng ngày) |
| `qmanager-cfun-fix` | Khắc phục trạng thái `CFUN=1` lúc khởi động — phục hồi sóng |
| `qmanager-console` | Web console — chạy `ttyd` ở `127.0.0.1:8080`, được `lighttpd` reverse proxy |
| `qmanager-discord` | Bot Discord (nhị phân tùy chọn, chỉ chạy khi đã cài đặt) |
| `qmanager-dpi` | Traffic Engine — daemon `tpws` vượt kiểm duyệt/bóp băng thông DPI |
| `qmanager-dpi-ensure` | Đảm bảo quy tắc `REDIRECT` của Traffic Engine luôn tồn tại (lúc boot và định kỳ 60s qua timer) |
| `qmanager-ethernet` | Áp dụng lại tốc độ cổng Ethernet đã lưu khi khởi động |
| `qmanager-firewall` | Tường lửa cổng — giới hạn cổng web 80/443 (và cổng tùy chỉnh) cho giao diện tin cậy trước khi `lighttpd` chạy |
| `qmanager-firewall-watch` | Duy trì các quy tắc tường lửa forward IPv6 (`QMANAGER_FWD6`) |
| `qmanager-imei-check` | Kiểm tra toàn vẹn IMEI — xác minh bản sao lưu IMEI khi khởi động |
| `qmanager-mtu` | Áp dụng cấu hình MTU cho giao diện WAN khi khởi động |
| `qmanager-ping` | Giám sát độ trễ ICMP — chu kỳ mặc định 5s, lưu lịch sử NDJSON (24h) |
| `qmanager-poller` | Daemon thu thập dữ liệu chính — polling AT theo tầng, cache JSON, phát hiện sự kiện |
| `qmanager-scenario-schedule` | Áp dụng các thay đổi kịch bản kết nối theo lịch |
| `qmanager-scheduled-reboot` | Thực hiện khởi động lại theo lịch |
| `qmanager-setup` | Thiết lập một lần lúc boot — thư mục, phân quyền, khởi tạo cấu hình |
| `qmanager-sites` | Daemon giám sát thời gian kết nối tới các trang web |
| `qmanager-sms-forward` | Daemon tự động chuyển tiếp tin nhắn SMS |
| `qmanager-sms-storage` | Tự phục hồi định tuyến bộ nhớ lưu SMS (`ME`) khi khởi động |
| `qmanager-tower-failover` | Tự động nhả khóa trạm sau khi mất tín hiệu (bật/tắt qua cấu hình) |
| `qmanager-tower-schedule-apply` | Áp dụng lịch khóa trạm phát sóng |
| `qmanager-tower-schedule-clear` | Gỡ khóa trạm phát sóng theo lịch |
| `qmanager-ttl` | Áp dụng quy tắc `iptables`/`ip6tables` TTL/HL khi khởi động |
| `qmanager-watchcat` | Connection Watchdog — máy trạng thái tự phục hồi 4 tầng |

---

## Ủng hộ Dự án

<div align="center">
  <h3>Ủng hộ quá trình phát triển QManager</h3>
  <p>Đóng góp của bạn giúp tác giả gốc duy trì dự án, kiểm thử trên nhiều nhà mạng mới và trang trải chi phí phần cứng.</p>
  <br/>
  <a href="https://wise.com/pay/business/blackcatdev?currency=USD" target="_blank">
    <img height="40" src="https://img.shields.io/badge/Donate-Wise-9FE870?style=for-the-badge&logo=wise&logoColor=white" alt="Donate via Wise" />
  </a>
  &nbsp;
  <a href="https://paypal.me/iamrusss" target="_blank">
    <img height="40" src="https://img.shields.io/badge/Donate-PayPal-003087?style=for-the-badge&logo=paypal&logoColor=white" alt="Donate via PayPal" />
  </a>
  <br/><br/>
  <p>Bạn cũng có thể <a href="https://github.com/sponsors/dr-dolomite" target="_blank">tài trợ trên GitHub Sponsors</a>.</p>
</div>

---

## Biểu tượng QManager (The Mark)

<div align="center">
  <img src="public/qmanager-mark.svg" alt="Biểu tượng QManager, chữ Q hai sắc độ" width="96" />
</div>

**Vòng tròn là mạng lưới. Tia phát là thiết bị, cất tiếng từ bên trong.**

QManager chạy ngay trên chính modem mà nó quản lý, vì thế biểu tượng bắt đầu từ vị trí của thiết bị: một tia duy nhất đi ra từ tâm trường tín hiệu và cắt một khoảng hở rõ ràng xuyên qua nó. Không có gì phải vươn vào từ bên ngoài.

- **Vòng tròn (The ring)** tượng trưng cho mạng di động — liền mạch và đều đặn, luôn hiện hữu dù bạn có nhìn vào hay không.
- **Tia phát (The ray)** là tín hiệu truyền đi từ thiết bị — neo ngay tại tâm vì đó chính là nơi QManager thực sự hoạt động.
- **Khoảng hở (The notch)** là nơi vòng tròn nhường đường. Hai hình không chồng lấn hay nhòe vào nhau; trường tín hiệu mở ra một khoảng không đo đếm chính xác cho những gì đi qua. Đó là cam kết cốt lõi của sản phẩm: giao diện không bao giờ hiển thị điều mà modem không thực sự làm.

Đó trước hết là chữ **Q**, đại diện cho QManager và Quectel. Hai hình khối, hai sắc độ, một tông màu, vẽ trên lưới hình học 48 × 48 với độ dày nét đồng nhất — không gradient, không đổ bóng, không bộ lọc.

> **Lưu ý khi vẽ lại:** Hãy giữ phần tia phát neo ngay tại tâm. Nếu tách rời, vòng tròn kèm thanh nghiêng 45° bo tròn sẽ trông giống chiếc kính lúp ở mọi kích thước dưới 48px.

Hai sắc độ này là **cặp màu gốc của toàn bộ hệ thống thiết kế**:

| Thành phần | Giá trị OKLCH | Vai trò trong hệ thống |
| --- | --- | --- |
| Vòng tròn (Ring) | `oklch(0.623 0.214 259.815)` | Tạo nên `--primary-container` ở chế độ tối và sắc độ mục điều hướng đang chọn |
| Đuôi/Tia (Tail) | `oklch(0.488 0.243 264.376)` | "Signal Blue", giá trị `--primary` ở chế độ sáng |

Mọi màu trung tính trong giao diện đều mang chút sắc độ xanh này để các bề mặt hòa hợp thành một hệ thống thống nhất.

---

## Giấy phép (License)

Dự án được cấp phép theo **[Giấy phép MIT kèm điều khoản Commons Clause](LICENSE)**.

**Bạn được phép:** sử dụng, chỉnh sửa, fork và chia sẻ QManager cho mục đích cá nhân và phi thương mại.

**Bạn không được phép:** bán QManager, đóng gói vào sản phẩm thương mại hoặc cung cấp như một dịch vụ trả phí — bao gồm cả các bản fork.

### Cấp phép Thương mại

Nếu bạn muốn sử dụng QManager trong sản phẩm thương mại, thiết bị OEM hoặc giải pháp bán lẻ, vui lòng liên hệ trực tiếp với tác giả gốc **[DrDolomite](https://github.com/dr-dolomite)** để trao đổi điều khoản.

---

<div align="center">
  <p>Được xây dựng tâm huyết bởi <a href="https://github.com/dr-dolomite">DrDolomite</a> • Bản dịch &amp; hướng dẫn tiếng Việt bổ sung tại <a href="https://github.com/Hoduc-1206/QManager-RM520N">Hoduc-1206/QManager-RM520N</a></p>
</div>
