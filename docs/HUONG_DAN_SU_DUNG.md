# Hướng dẫn sử dụng QManager (Quectel RM520N-GL)

<p align="center">
  <a href="../README.vi.md">🇻🇳 README Tiếng Việt</a> •
  <a href="../README.md">English README</a> •
  <a href="README.md">Tài liệu kỹ thuật (docs/README.md)</a>
</p>

> Tài liệu này được biên soạn và đối chiếu trực tiếp với mã nguồn **QManager RM520N `v0.1.20`**. Mọi đường dẫn menu đều ghi theo **nhãn tiếng Anh gốc trên giao diện** kèm giải nghĩa tiếng Việt (ví dụ: **Cellular → Band Locking (Khóa băng tần)**) để bạn dễ dàng tìm đúng mục khi sử dụng giao diện mặc định.

---

## Mục lục

1. [Tổng quan & Chuẩn bị trước khi cài đặt](#1-tổng-quan--chuẩn-bị-trước-khi-cài-đặt)
2. [Hướng dẫn cài đặt chi tiết](#2-hướng-dẫn-cài-đặt-chi-tiết)
3. [Thiết lập lần đầu (Onboarding Wizard) & Đăng nhập](#3-thiết-lập-lần-đầu-onboarding-wizard--đăng-nhập)
4. [Bảng điều khiển (Dashboard) & Cách đọc chỉ số sóng 4G/5G](#4-bảng-điều-khiển-dashboard--cách-đọc-chỉ-số-sóng-4g5g)
5. [Quản lý Di động (Cellular)](#5-quản-lý-di-động-cellular)
6. [Cài đặt Mạng Cục bộ (Local Network)](#6-cài-đặt-mạng-cục-bộ-local-network)
7. [Giám sát & Tự động phục hồi (Monitoring)](#7-giám-sát--tự-động-phục-hồi-monitoring)
8. [Cài đặt Hệ thống (System Settings)](#8-cài-đặt-hệ-thống-system-settings)
9. [Xử lý sự cố & Cứu hộ (Troubleshooting & FAQ)](#9-xử-lý-sự-cố--cứu-hộ-troubleshooting--faq)
10. [Quy trình thực chiến tối ưu sóng & tốc độ 4G/5G từ A–Z](#10-quy-trình-thực-chiến-tối-ưu-sóng--tốc-độ-4g5g-từ-az)

---

## 1. Tổng quan & Chuẩn bị trước khi cài đặt

### 1.1. QManager là gì?
**QManager** là giao diện web quản lý modem di động **chạy trực tiếp trên hệ điều hành Linux nội bộ của chính modem** Quectel (không cần router OpenWrt riêng). Nó kế nhiệm SimpleAdmin nhưng hoạt động **hoàn toàn độc lập** — bạn không cần cài sẵn SimpleAdmin hay RGMII Toolkit.

### 1.2. Thiết bị tương thích
| Thiết bị | Chipset / OS | Mức độ hỗ trợ |
|----------|--------------|---------------|
| **Quectel RM520N-GL** | Qualcomm SDXLEMUR, ARMv7l, Linux kernel 5.4.210 (`systemd`) | Hỗ trợ chính thức & kiểm thử đầy đủ |
| **Quectel RG501Q-EU** | Qualcomm SDX55 | Hỗ trợ ở mức cộng đồng (chưa được maintainer kiểm chứng đầy đủ) |
| Các modem Qualcomm **SDX55 / SDXPRAIRIE** khác | Linux nội bộ có `/usrdata` | Có thể hoạt động, cần tự kiểm tra khi dùng |

### 1.3. Kiến thức nền tảng về hệ thống tệp trên modem
- **Phân vùng gốc (`/`)**: là UBIFS ở chế độ **chỉ đọc (read-only)** theo mặc định trên firmware gốc; trình cài đặt/helper sẽ remount RW khi cần.
- **Phân vùng dữ liệu bền vững (`/usrdata/`)**: nơi lưu giao diện web, CGI (`/usrdata/qmanager/www`), bộ đếm dữ liệu (`data_used.json`), binary `tpws`, Tailscale, lịch sử Sites Monitor và Entware (`/usrdata/opt`).
- **Thư mục cấu hình (`/etc/qmanager/`)**: chứa tệp cấu hình, hồ sơ SIM, APN, kịch bản, mã băm đăng nhập (`auth.json`). Các thông tin bí mật (token Discord, mật khẩu ứng dụng Gmail, `msmtprc`) được tách riêng ở `/etc/qmanager-secrets/` (chỉ `root` đọc được, quyền `0700`).
- **RAM disk (`/tmp/`)**: chứa cache tạm (`qmanager_status.json`, `qmanager_ping.json`, `qmanager.log`, phiên đăng nhập) — sẽ tự động xóa sạch mỗi lần khởi động lại.

### 1.4. Chuẩn bị trước khi cài
1. Modem Quectel RM520N-GL đã gắn SIM (có kết nối Internet để tải gói phát hành, Entware, `lighttpd`, `speedtest`).
2. Kết nối mạng qua cổng Ethernet RGMII (địa chỉ mặc định thường là `192.168.225.1`) hoặc cáp USB (hỗ trợ **ADB**).
3. Quyền truy cập **`root`** qua **SSH** hoặc **ADB**.
4. Nếu bạn đang dùng modem có mạng doanh nghiệp/chặn GitHub, xem cách cài ngoại tuyến qua Windows GUI Installer ở [mục 2.4](#24-cài-đặt-bằng-windows-gui-installer-không-cần-modem-truy-cập-github).

---

## 2. Hướng dẫn cài đặt chi tiết

### 2.1. Cách chuẩn (khi modem có `curl`)
SSH hoặc ADB vào modem với quyền `root` và chạy:

```sh
curl -fsSL -o /tmp/qmanager-installer.sh \
  https://github.com/dr-dolomite/QManager-RM520N/raw/refs/heads/main/qmanager-installer.sh && \
  bash /tmp/qmanager-installer.sh
```

### 2.2. Khi modem có `wget` nhưng thiếu `curl`
```sh
wget -O /tmp/qmanager-installer.sh \
  https://github.com/dr-dolomite/QManager-RM520N/raw/refs/heads/main/qmanager-installer.sh && \
  bash /tmp/qmanager-installer.sh
```
*(Nếu modem chưa có `curl` nhưng đã có Entware, bạn cũng có thể cài thủ công bằng `opkg update && opkg install curl`, sau đó gọi `/opt/bin/curl`.)*

### 2.3. Khi cả `curl` và `wget` trên modem đều không dùng được (đẩy qua ADB từ Windows)
Trên PowerShell (Windows):

```powershell
curl.exe -fsSL -o qmanager-installer.sh `
  https://github.com/dr-dolomite/QManager-RM520N/raw/refs/heads/main/qmanager-installer.sh; `
  adb push .\qmanager-installer.sh /tmp/; `
  adb shell bash /tmp/qmanager-installer.sh
```

### 2.4. Cài đặt bằng Windows GUI Installer (không cần modem truy cập GitHub)
Trong kho mã có thư mục `installer-gui/` (Python) cho phép bạn cài QManager từ máy tính Windows qua ADB hoặc SSH mà không yêu cầu modem truy cập trực tiếp GitHub. Xem hướng dẫn build/chạy tại [installer-gui/README.md](../installer-gui/README.md).

### 2.5. Trình cài đặt thực hiện những gì?
- Tải bản phát hành mới nhất từ GitHub Releases (có thể ghim phiên bản bằng biến môi trường `QMANAGER_VERSION` hoặc đổi repo nguồn bằng `QMANAGER_REPO`).
- Xác minh mã băm **SHA-256** của tệp `qmanager.tar.gz`.
- Tự động bootstrap **Entware** (`/opt`) nếu chưa có.
- Cài đặt `lighttpd`, `lighttpd-mod-openssl`, `sudo`, (và `coreutils-timeout` nếu BusyBox cũ hơn 1.30).
- Cài các gói đi kèm: `qmanager_atd` (tạo symlink `qcmd` và `qsms`), `jq`, và tùy chọn `dropbear` (SSH).
- Tạo symlink `/usr/bin/curl` để lệnh OTA sau này tìm thấy `curl`.
- Chuẩn hóa subnet LAN mặc định của RM520N từ `/22` (`255.255.252.0`) về `/24` (`255.255.255.0`) một lần duy nhất (ghi dấu tại `/usrdata/.qm_lan_subnet_set`).
- Tải `speedtest` (Ookla Speedtest CLI ARMv7) vào `/usrdata/root/bin/speedtest` (hoặc tái sử dụng nếu tệp có sẵn khớp checksum).
- Triển khai frontend/CGI vào `/usrdata/qmanager/www`, đăng ký 27 unit `qmanager-*` (`systemd`), tạo mã thiết lập lần đầu (`setup_code`) và **khởi động lại modem**.

> **Lưu ý quan trọng:** Hãy ghi lại **mã thiết lập 12 ký tự** (`XXXX-XXXX-XXXX`) và đường link có dạng `https://192.168.225.1/setup/#code=XXXXXXXXXXXX` mà trình cài đặt in ra ở cuối! (Nếu lỡ đóng cửa sổ, xem lại bằng lệnh `qmanager_setup_code` qua SSH/ADB.)

### 2.6. Kiểm tra sau khi cài đặt
Sau khi modem khởi động lại (khoảng 30–60 giây), mở trình duyệt vào `https://192.168.225.1` (cổng `80` tự chuyển hướng sang HTTPS `443`; trình duyệt có thể cảnh báo chứng chỉ tự ký — chọn tiếp tục truy cập).

---

## 3. Thiết lập lần đầu (Onboarding Wizard) & Đăng nhập

### 3.1. Màn hình công khai trước khi đăng nhập (Overview Splash `/`)
Khi truy cập `https://192.168.225.1`, trang chủ công khai hiển thị các thông số cơ bản an toàn (làm mới mỗi 5 giây qua `public/overview.sh`, **không** để lộ IMEI, ICCID, IMSI, SĐT hay địa chỉ IP):
- Trạng thái **Internet** và **Nhiệt độ** (`warn` khi ≥ 60 °C, `danger` khi ≥ 75 °C).
- Các dòng **RSRP / SINR** theo từng sóng mang.
- Thông tin tóm tắt: Nhà mạng (**Carrier**), Loại mạng (**Network**), Tổng băng thông (**Bandwidth**).

### 3.2. Lấy mã thiết lập (`setup_code`)
Từ phiên bản **v0.1.20**, lần đăng nhập thiết lập đầu tiên **bắt buộc** phải có mã thiết lập dùng một lần để tránh người khác trên mạng chiếm quyền modem trước bạn:
- Định dạng: 12 ký tự Crockford Base32 (`XXXX-XXXX-XXXX`), lưu tại `/etc/qmanager/setup_code` (tự động xóa sau khi hoàn tất).
- Nếu mất mã, SSH/ADB vào modem chạy:
  ```sh
  qmanager_setup_code        # Xem lại mã và link hiện tại
  qmanager_setup_code --new  # Tạo mã mới (hủy mã cũ)
  ```
- Phần `#code=...` trong URL chỉ xử lý ở trình duyệt, không gửi lên server trên URL log.

### 3.3. 7 bước trong Onboarding Wizard (`/setup`)
| Bước | Tệp / Thành phần | Bắt buộc? | Nội dung |
|------|------------------|-----------|----------|
| 1. **Welcome** | Chào mừng | — | Giới thiệu bắt đầu thiết lập |
| 2. **Password** | Mật khẩu & Tên thiết bị | **Có** | Nhập **Setup code**, đặt **mật khẩu quản trị** (≥ 6 ký tự, có chữ hoa + chữ thường + số), tùy chọn đặt tên thiết bị (hostname). **Mật khẩu SSH `root` sẽ tự động đồng bộ theo mật khẩu này** (nếu không đồng bộ được sẽ hiện thông báo cảnh báo). |
| 3. **Network Mode** | Chế độ mạng | Không (Bỏ qua được) | Chọn `AUTO`, `LTE`, `NR5G` hoặc `LTE:NR5G` và chế độ 5G (`Auto` / `NSA` / `SA`). |
| 4. **Connection** | APN / Hồ sơ | Không (Bỏ qua được) | Thiết lập APN cho CID 1 hoặc tạo hồ sơ SIM. *(Lưu ý: ghi APN sẽ tạm ngắt `eth0` khoảng 4 giây do modem chạy `AT+COPS=2/0`.)* |
| 5. **Band Locking** | Khóa băng tần nhanh | Không (Bỏ qua được) | Chọn nhanh `all`, `low`, `mid` hoặc `custom` cho LTE / NR NSA / NR SA. |
| 6. **Web Port** | Cổng web tùy chỉnh | Không (Bỏ qua được) | Đổi cổng HTTP/HTTPS nếu muốn (chỉ điều hướng sang cổng mới ở bước Done). |
| 7. **Done** | Hoàn tất | — | Chuyển vào **Dashboard (`/dashboard`)**. |

### 3.4. Chính sách chống dò mật khẩu (Rate Limiting)
Áp dụng **toàn cục** (không theo từng IP) và dùng chung cho đăng nhập Web, đổi mật khẩu Web và đổi mật khẩu SSH:
- Được phép sai **5 lần** đầu (`attempts_remaining`: `4 → 3 → 2 → 1 → 0`).
- Lần sai thứ **6**: khóa **30 giây**.
- Mỗi lần sai tiếp theo sau khi hết khóa: tăng cấp lên **120 giây → 300 giây → 900 giây** (15 phút, mức tối đa).
- Không sai trong **1 giờ** sẽ tự reset bậc khóa về 0.
- Đăng nhập đúng sẽ xóa bộ đếm ngay. *(Lưu ý: trạng thái khóa lưu ở `/tmp/qmanager_auth_attempts.json` nên sẽ tự xóa nếu khởi động lại modem.)*

---

## 4. Bảng điều khiển (Dashboard) & Cách đọc chỉ số sóng 4G/5G

Truy cập: **Home (`/dashboard`)**

### 4.1. Các khu vực trên Dashboard
- **Status Rail**: trạng thái sóng (Radio), Internet và cảnh báo nếu dữ liệu cũ (stale).
- **Network Status & Device Information**: thông tin nhà mạng, loại kết nối (LTE / 5G-NSA / 5G-SA), IP, uptime, nhiệt độ, bộ nhớ.
- **Carrier Aggregation (CA)**: hiển thị chuỗi các sóng mang đang cộng gộp (tỷ lệ độ rộng theo băng thông MHz thực tế từ `AT+QCAINFO`) kèm vai trò (`PCC`, `SCC`, `nr-anchor` cho 5G-NSA), băng tần, PCI, EARFCN/ARFCN và RSRP.
- **Device Metrics**: nhiệt độ, CPU/RAM và nút **Speedtest** (xem mục 4.3).
- **Connection Quality**: độ trễ ping hiện tại, jitter, mất gói, trạng thái Internet.
- **Recent Activities**: 5 sự kiện mạng gần nhất (băng tần đổi, handoff, mất/có mạng…).
- **Signal History**: biểu đồ lịch sử tín hiệu 30 phút.

### 4.2. Bảng ý nghĩa & ngưỡng đánh giá chất lượng sóng
QManager dùng thang **5 mức chất lượng** nhất quán trên toàn bộ giao diện (trừ Cell Scanner dùng thang 3 mức riêng `-85 / -100 dBm`):

| Chỉ số | Ý nghĩa | Rất tốt (`Excellent`) | Tốt (`Good`) | Trung bình (`Fair`) | Kém (`Poor`) | Rất kém (`Bad`) |
|--------|---------|------------------------|--------------|----------------------|--------------|------------------|
| **RSRP** (dBm) | Công suất tín hiệu tham chiếu thu được | ≥ -80 | -80 đến -100 | -100 đến -110 | -110 đến -120 | < -120 |
| **RSRQ** (dB) | Chất lượng tín hiệu tham chiếu (tính cả nhiễu/tải trạm) | ≥ -5 | -5 đến -10 | -10 đến -15 | -15 đến -18 | < -18 |
| **SINR** (dB) | Tỷ số tín hiệu trên nhiễu (ảnh hưởng mạnh nhất tới tốc độ!) | ≥ 20 | 13 đến 20 | 0 đến 13 | -10 đến 0 | < -10 |
| **RSSI** (dBm) | Tổng công suất thu gồm cả nhiễu *(chỉ có ở LTE)* | *Không chấm điểm chất lượng theo thiết kế — chỉ hiển thị giá trị thô trong dải -120..-25 dBm* | — | — | — | — |

> **Mẹo đọc nhanh:** Nếu **RSRP tốt** (ví dụ -85 dBm) nhưng **SINR thấp** (< 5 dB) hoặc **RSRQ xấu** (< -15 dB), nghĩa là trạm ở gần nhưng bị nhiễu đồng kênh hoặc quá tải → hãy thử xoay ăng-ten, khóa sang băng tần khác hoặc khóa trạm (PCI) khác.

### 4.3. Đo tốc độ (Speedtest) & Bộ đếm lưu lượng (Data Usage)
- **Speedtest**: chạy nhị phân Ookla Speedtest CLI (`ookla-speedtest-1.2.0-linux-armhf`). **Cảnh báo dung lượng:** mỗi lần đo tiêu tốn khoảng **300–500 MB** (thực đo ~398 MB, không có chế độ lite) — nên cân nhắc nếu dùng gói cước giới hạn data. Kết quả tạm lưu ở `/tmp/qmanager_speedtest_result.json` (mất khi reboot).
- **Data Usage Counter**: đọc trực tiếp từ kernel (`/proc/net/dev` trên `rmnet_ipa0`), lưu bền vững mỗi 30 giây tại `/usrdata/qmanager/data_used.json` nên không mất số liệu khi khởi động lại.

---

## 5. Quản lý Di động (Cellular)

### 5.1. Thông tin sóng (`Cellular → Cellular Information → Overview`)
- Đường dẫn: `/cellular`
- Đọc hoàn toàn từ cache của `qmanager_poller` (không phát thêm lệnh AT).
- Hiển thị trạng thái kết nối (`no-sim` / `no-service` / `searching` / `registered-lte` / `registered-nsa` / `registered-sa`), tổng băng thông, số sóng mang (Carriers), số lớp MIMO đang dùng, bảng **Spectrum in use** chi tiết từng sóng và nút sao chép thông tin chẩn đoán (**Copy Diagnostics**).

### 5.2. Thống kê ăng-ten (`Cellular → Cellular Information → Antenna Statistics`)
- Đường dẫn: `/cellular/antenna-statistics`
- Hiển thị song song **4 cổng ăng-ten** (`Main/PRX`, `Diversity/DRX`, `MIMO 3/RX2`, `MIMO 4/RX3`) tách riêng theo LTE và NR5G.
- Rất hữu ích để phát hiện dây cáp/đầu nối pigtail bị lỏng, đứt hoặc ăng-ten đặt lệch (nếu 1 cổng báo thấp hơn hẳn các cổng còn lại hoặc không có số liệu).

### 5.3. Căn chỉnh ăng-ten (`Cellular → Cellular Information → Antenna Alignment`)
- Đường dẫn: `/cellular/antenna-alignment`
- **Live Aim (0–100)**: điểm ngắm tổng hợp tính trực tiếp từ **60% RSRP + 40% SINR**, có hiển thị đỉnh cao nhất trong phiên (peak-hold) và độ chênh lệch (delta). *(Nếu thiếu một trong hai chỉ số, hệ thống tự quy trọng số còn lại về 100% và đánh dấu `partial`.)*
- **3-Position Recorder (Ghi 3 vị trí)**:
  1. Chọn loại ăng-ten: **Directional** (`0° / 45° / 90°`) hoặc **Omni** (`A / B / C`).
  2. Đặt ăng-ten ở vị trí 1 → bấm ghi (mỗi vị trí lấy 3 mẫu độc lập từ modem, mất ~8 giây).
  3. Lặp lại cho vị trí 2 và 3.
  4. QManager sẽ tự tô sáng vị trí có điểm tổng hợp cao nhất. Dữ liệu chỉ lưu trong trình duyệt (`localStorage`).

### 5.4. Khóa băng tần (`Cellular → Band Locking → Band Locking`)
- Đường dẫn: `/cellular/cell-locking`
- Gồm 3 nhóm: **LTE**, **NR5G NSA**, **NR5G SA**.
- Các chip băng tần hiển thị hai trục rõ ràng: **màu nền** = đang chọn nháp, **viền xanh bên trong** = đang thực sự khóa trên modem.
- **Band Failover**: khi bật, tiến trình `qmanager_band_failover` sẽ theo dõi sau mỗi lần khóa (đợi ~5s, kiểm tra 5 lần × 5s ≈ **30 giây**). Nếu modem không kết nối được, nó tự nhả về danh sách băng tần hỗ trợ đầy đủ.
- Nút **Restore all supported**: mở khóa toàn bộ băng tần mà phần cứng hỗ trợ.
- **Lưu ý xung đột:** nếu đang kích hoạt **Custom SIM Profile** hoặc **Connection Scenario** khác `balanced`, trang Band Locking có thể bị khóa tạm thời bởi hồ sơ/kịch bản đó.

> **Tham khảo băng tần 4G/5G phổ biến tại Việt Nam:**
> - **4G LTE**: B1 (2100 MHz), B3 (1800 MHz), B5/B8 (850/900 MHz — phủ xa/xuyên tường tốt), B7/B40/B41 (tốc độ cao tùy khu vực/nhà mạng).
> - **5G NR**: n77/n78 (3.5–3.7 GHz — tốc độ cao nhất nếu có sóng mạnh), n28 (700 MHz — phủ rộng), n1/n3/n41 (tùy hạ tầng nhà mạng triển khai).
> *(Hãy luôn dùng **Cell Scanner** để xem chính xác băng tần nào đang phát mạnh tại vị trí của bạn trước khi khóa.)*

### 5.5. Khóa trạm phát sóng (`Cellular → Band Locking → Tower Locking`)
- Đường dẫn: `/cellular/cell-locking/tower-locking`
- Khóa vào đúng **PCI** của trạm phát tốt nhất:
  - **LTE** (`AT+QNWLOCK="common/4g"`): khóa được **1–3 cell** (nhập `EARFCN` + `PCI`).
  - **NR SA** (`AT+QNWLOCK="common/5g"`): khóa được **1 cell** (nhập `PCI` + `ARFCN` + `SCS` + `band`).
- **Keep after reboot**: cấu hình **riêng cho từng sóng** (LTE và NR SA) ngay dưới chân thẻ tương ứng.
- **Tower Failover (`qmanager_tower_failover`)**: tự động nhả khóa **cả hai sóng** nếu mất cell kéo dài (đợi ~20s, kiểm tra mỗi 20s × 3 lần hỏng ≈ tối thiểu ~80 giây). Khi tự nhả khóa, `failover.enabled` sẽ tự tắt.
- **Lập lịch (Schedule)**: có thể hẹn giờ tự động khóa/nhả khóa trạm (chạy qua `qmanager-tower-schedule-apply` / `-clear`).

### 5.6. Khóa tần số (`Cellular → Band Locking → Frequency Locking`)
- Đường dẫn: `/cellular/cell-locking/frequency-locking`
- *(Tính năng thử nghiệm)* Chỉ định danh sách kênh tần số được phép kết nối:
  - **LTE**: tối đa **2** kênh `EARFCN`.
  - **NR5G**: tối đa **32** cặp `arfcn:scs`.
- **Cảnh báo:** Không có failover watcher và không có tùy chọn lưu bền vững sau reboot. Khóa tần số **không thể dùng chung với khóa trạm** (bật khóa trạm sẽ âm thầm xóa khóa tần số). Chỉ nhập băng tần được modem hỗ trợ để tránh nguy cơ lỗi crash-dump trên LTE.

### 5.7. Quét trạm & Máy tính tần số (`Cellular → Cell Scanner`)
1. **Full Scan** (`/cellular/cell-scanner`): chạy `AT+QSCAN=3,1`, **giữ khóa cổng AT khoảng 30–180 giây** (trong lúc quét, Poller tạm hiển thị `scan_in_progress` và Watchdog tạm dừng vào trạng thái `LOCKED` để không cắt ngang). Sau khi xong, bạn có thể lọc, so sánh, **tải xuống CSV** và bấm khóa trạm ngay từ bảng (chỉ cho phép khóa trạm cùng PLMN với SIM).
2. **Neighboring Cells** (`/cellular/cell-scanner/neighbourcell-scanner`): quét nhanh (~2 giây) các cell lân cận mà modem đang nghe thấy; chỉ hỗ trợ khóa nhanh đối với **LTE** (dữ liệu lân cận NR không có đủ band/SCS).
3. **Frequency Calculator** (`/cellular/cell-scanner/frequency-calculator`): chuyển đổi hai chiều `EARFCN/ARFCN ↔ MHz` hoàn toàn trên trình duyệt (theo 3GPP TS 36.101 / TS 38.104), không tốn lệnh AT.

> **Lưu ý:** Không thể chạy cùng lúc Full Scan và Neighboring Cells (dùng chung khóa `/tmp/qmanager_scan.lock`).

### 5.8. Hồ sơ SIM & Kịch bản kết nối (`Cellular → Custom Profiles`)
- Đường dẫn: `/cellular/custom-profiles` *(route cũ `/cellular/custom-profiles/connection-scenarios` tự chuyển hướng về đây)*.
- **Custom SIM Profiles**: tối đa **10 hồ sơ** lưu tại `/etc/qmanager/profiles/p_*.json`, gắn chặt với **ICCID của SIM** (tự áp dụng một lần mỗi khi khởi động nếu khớp SIM).
- Khi áp dụng hồ sơ, modem chạy tuần tự **4 bước**:
  1. **APN** (cấu hình + attach lại nếu APN thực tế khác)
  2. **TTL / HL**
  3. **Connection Scenario** (chế độ mạng & băng tần — phải chạy trước IMEI vì đổi IMEI sẽ reboot)
  4. **IMEI** (tùy chọn — có cơ chế chống lặp reboot)
- Khi bấm **Deactivate (Hủy kích hoạt)**: QManager sẽ trả APN CID 1 về mặc định của nhà mạng trước (mất khoảng 8–12 giây).
- **Connection Scenarios**:
  - 3 kịch bản dựng sẵn: `balanced` (AUTO, không khóa menu khác), `gaming` (NR5G), `streaming` (LTE:NR5G).
  - Kịch bản tùy chỉnh cho phép lưu kèm bộ băng tần LTE/NSA/SA và **lập lịch theo thứ + khung giờ** (chạy qua `qmanager-scenario-schedule.service`).

### 5.9. Cài đặt Di động (`Cellular → Settings`)
1. **General** (`/cellular/settings`):
   - **SIM Slot** (`1` hoặc `2` — chuyển khe SIM mất ~35 giây để đảm bảo an toàn phần cứng).
   - **Radio State (`CFUN`)**: `1` (Normal), `4` (Airplane — chế độ máy bay), `0` (Radio off — tắt sóng).
   - **Network Mode (`mode_pref`)**: `AUTO`, `LTE:NR5G`, `NR5G`, `LTE`.
   - **NR5G Mode**: `Auto (0)`, `NSA (1)`, `SA (2)`.
   - **Roaming Preference** (`1/3/255`) và **SIM Detect**.
2. **APN Management & MBN** (`/cellular/settings/apn-management`):
   - Backend quản lý 6 PDP context (CID 1–6; thường CID 2/3 dành cho IMS/SOS nên ở chế độ chỉ đọc). Giao diện cung cấp thẻ cấu hình APN kèm gợi ý nhà mạng từ cơ sở dữ liệu `apn-presets.json`.
   - Thẻ **MBN**: chọn tự động hoặc chọn tệp cấu hình băng rộng (MBN profile) phù hợp nhà mạng (cần khởi động lại sau khi đổi).
   - *(Lưu ý: lưu APN sẽ làm rớt `eth0` khoảng 4 giây.)*
3. **Network Priority** (`/cellular/settings/network-priority`): kéo thả để thay đổi thứ tự ưu tiên dò sóng (`NR5G`, `LTE`, `WCDMA`).
4. **IMEI Settings** (`/cellular/settings/imei-settings`): đọc, sao lưu, khôi phục hoặc đổi IMEI. Có trình **tạo & kiểm tra mã Luhn** cùng tra cứu TAC / `imei.info`. *(Mọi thao tác ghi IMEI đều bị chặn nếu sai checksum Luhn và cần khởi động lại để có hiệu lực.)*
   > **Lưu ý pháp lý:** Việc thay đổi IMEI có thể bị hạn chế hoặc cấm theo quy định viễn thông tại quốc gia của bạn. Chỉ sử dụng cho mục đích hợp pháp và luôn sao lưu IMEI gốc trước khi thao tác!
5. **Blocked Networks / FPLMN** (`/cellular/settings/fplmn-settings`): kiểm tra và xóa danh sách mạng bị SIM cấm kết nối (`AT+CRSM=176,28539,0,0,12`) — hữu ích khi SIM bị kẹt roaming hoặc không chịu bám trạm mới. *(Bản hiện tại đọc 24 hex thô và cho phép xóa sạch, chưa giải mã sang danh sách MCC-MNC.)*

### 5.10. Trung tâm SMS & Chuyển tiếp SMS (`Cellular → SMS Center`)
- **Inbox** (`/cellular/sms`): sử dụng `/usr/bin/qsms` qua **QMI WMS** nên **không khóa cổng AT** và đọc tin không tự đánh dấu đã đọc trên modem.
  - Bộ nhớ: **ME** (255 tin trên RM520N; 127 tin trên RG501Q) + **SM** (35 tin). Mặc định định tuyến lưu vào **ME** (`AT+CPMS="ME","ME","ME"`).
  - Giao diện dạng hội thoại: tự động đếm phân đoạn GSM-7/UCS-2 (tiếng Việt có dấu dùng UCS-2), **nút sao chép nhanh mã OTP**, cảnh báo liên kết đáng ngờ, cấu hình số SMSC.
- **SMS Forwarding** (`/cellular/sms/forwarding`): dịch vụ `qmanager-sms-forward.service` tự động chuyển tiếp tin nhắn đến tới số điện thoại đích (hỗ trợ ghép tin dài, chống lặp chuyển tiếp, thử gửi lại tối đa 3 lần khi rớt sóng; lưu tối đa 20 lỗi gần nhất).

---

## 6. Cài đặt Mạng Cục bộ (Local Network)

### 6.1. IP Passthrough (`Local Network → Settings → IP Passthrough`)
- Đường dẫn: `/local-network/ip-passthrough`
- Cho phép cấp thẳng IP từ nhà mạng cho router/PC phía sau để tránh **Double NAT**.
- **Chế độ**: `Router` (tắt passthrough), `Ethernet (1)` hoặc `USB (3)`.
- **NAT Mode**: `WithoutNAT (0)` hoặc `WithNAT (1)`.
- **Target MAC**: `Automatic (FF:FF:FF:FF:FF:FF)`, chọn từ danh sách thiết bị LAN, hoặc nhập tay MAC của router phía sau.
- Bấm áp dụng sẽ **khởi động lại modem ngay lập tức**.

> **⚠️ Quan trọng — Cách truy cập lại QManager sau khi bật IP Passthrough:**
> Khi IP Passthrough được bật, địa chỉ gateway LAN `192.168.225.1` sẽ ngừng phản hồi trực tiếp qua router bình thường. Để vào lại QManager, bạn cần truy cập qua:
> 1. **Tailscale VPN** (khuyến nghị mạnh — nên cài & đăng nhập Tailscale **trước** khi bật IP Passthrough!), hoặc
> 2. **Cổng LAN/WAN từ chính thiết bị nhận IP passthrough**, hoặc
> 3. **Cáp ADB / Serial console** (gửi lệnh `AT+QMAP="MPDN_rule",0` hoặc reset về chế độ Router).

### 6.2. Ethernet 2.5GbE & Địa chỉ LAN (`Local Network → Ethernet Status`)
- Đường dẫn: `/local-network/ethernet`
- Theo dõi trạng thái cổng Ethernet `eth0` (chip Realtek RTL8125B **2.5GbE**).
- **Link Speed Limit**: chọn cố định/giới hạn tốc độ **`auto`**, **`10`**, **`100`**, **`1000`**, hoặc **`2500` Mbps** → bấm **Apply** (cổng mạng sẽ ngắt khoảng 8 giây). Hữu ích nếu switch/router phía sau bị lỗi thương lượng tốc độ với cổng 2.5GbE.
- **LAN Address (đổi IP/Subnet Gateway)**: sửa trực tiếp `/etc/data/mobileap_cfg.xml` (chỉ chấp nhận dải RFC1918, prefix `16–30`, tự tính lại dải DHCP). Bản sao lưu cấu hình gốc trước lần sửa đầu nằm tại `/etc/data/mobileap_cfg.xml.qm-bak`. Cần khởi động lại để áp dụng.

### 6.3. TTL / HL & MTU (`Local Network → Settings → TTL & MTU Settings`)
- Đường dẫn: `/local-network/ttl-settings`
- **TTL (IPv4) & HL (IPv6)**: phạm vi `1–255` (`0` là tắt). Với mạng có router nối sau modem 1 bước nhảy (hop), giá trị phổ biến thường là **`64`** (hoặc `65` tùy mô hình). Khi bật HL > 0, QManager tự động giữ ngoại lệ cho **9 loại gói ICMPv6 ND/MLD** để không làm hỏng IPv6 SLAAC.
- **MTU**: phạm vi `576–9000`, mặc định **`1500`**. Đặt quá thấp (< `1400`) có thể làm hỏng PMTUD; nếu nghi ngờ lỗi mở một số trang web, hãy thử giảm nhẹ (ví dụ `1420`/`1400`) hoặc trả về `1500`.

### 6.4. Custom DNS (`Local Network → Settings → Custom DNS`)
- Đường dẫn: `/local-network/custom-dns`
- Cấu hình tối đa **4 máy chủ DNS** (IPv4/IPv6) qua `dnsmasq` (áp dụng ngay bằng `HUP`, **không cần khởi động lại**).
- Nhà cung cấp dựng sẵn: **Cloudflare** (`1.1.1.1` / `1.0.0.1`), **Google** (`8.8.8.8` / `8.8.4.4`), **Quad9** (`9.9.9.9` / `149.112.112.112`), **AdGuard** (`94.140.14.14` / `94.140.15.15`), **ControlD** (`76.76.2.0` / `76.76.10.0`), hoặc **Custom** nhập tay.
- Tùy chọn **Never fall back to carrier DNS** (`no-resolv`): đảm bảo không rò rỉ truy vấn về DNS nhà mạng.

### 6.5. Traffic Engine / DPI Masking (`Local Network → Traffic Engine`)
- Đường dẫn: `/local-network/traffic-engine`
- Sử dụng **`tpws` v72.13** (chỉ nghe trên `bridge0:989` cho mạng LAN để đảm bảo bảo mật, áp dụng cho TCP cổng 80/443 IPv4).
- Hai chế độ loại trừ lẫn nhau:
  - **Video Optimizer**: chỉ áp dụng cho danh sách tên miền trong `/etc/qmanager/video_domains.txt` (tải lại nóng ngay khi sửa, không cần restart dịch vụ).
  - **Full Bypass**: áp dụng kỹ thuật tách/xáo gói (`--split-pos=1,midsld,sniext+1 --disorder=tls`) cho toàn bộ lưu lượng HTTP/TLS IPv4.
- **Force TCP** (công tắc độc lập): chặn UDP cổng 443 (QUIC) để ép trình duyệt dùng TCP/TLS, giúp DPI masking hoạt động ổn định hơn.
- **Bypass Hotspot** (lối tắt): đặt nhanh TTL = 64 và HL = 64.
- **Verify ("Bypass benefit test")**: kiểm tra tốc độ tham chiếu so với `fast.com` trực tiếp và qua `tpws` cục bộ. *(Lưu ý: tính năng `nfqws` chưa khả dụng vì kernel 5.4.210 trên RM520N-GL hủy gói NFQUEUE.)*

---

## 7. Giám sát & Tự động phục hồi (Monitoring)

### 7.1. Chất lượng kết nối (`Monitoring → Connection Quality → Overview`)
- Đường dẫn: `/monitoring/connection-quality`
- Sử dụng daemon ICMP ping nhẹ **`qmanager_ping`**:
  - Mục tiêu chính (mặc định: `cloudflare.com`).
  - Khi mục tiêu chính lỗi, gọi song song 3 mục tiêu dự phòng (mặc định: `google.com`, `1.1.1.1`, `8.8.8.8`).
  - *(Ghi chú: tính năng phát hiện captive portal qua HTTP/204 đã được gỡ bỏ ở nhánh này để chuyển sang ICMP thuần — do đó cổng chào hijacking DNS vẫn có thể báo "có mạng".)*
- **Profile tần suất ping** (`ping_profile.json`):
  - `sensitive` (1s / lỗi sau 15s / hồi sau 3s)
  - `regular` (2s / lỗi sau 20s / hồi sau 6s)
  - **`relaxed` *(mặc định)*** (5s / lỗi sau 30s / hồi sau 10s)
  - `quiet` (10s / lỗi sau 60s / hồi sau 20s)
- **Ngưỡng chất lượng** (`quality_thresholds.json`):
  - `standard` (150 ms / 15% mất gói)
  - **`tolerant` *(mặc định)*** (250 ms / 30% mất gói)
  - `very-tolerant` (500 ms / 50% mất gói)
  - `custom` (độ trễ `1–10000 ms`, mất gói `1–100%`).
- Tại đây cũng cấu hình thời gian chờ cảnh báo duy nhất `alert_after_min` (1–1440 phút, mặc định **5 phút**).

### 7.2. Giám sát độ trễ & Trang web (`Monitoring → Connection Quality → Latency Monitor`)
- Đường dẫn: `/monitoring/latency`
- **Latency History**: lưu tới **8.640 mẫu (24 giờ)** trong `/tmp/qmanager_ping_history.json`, xem theo khung `1h`, `6h`, `24h`.
- **Sites Monitor** (`qmanager-sites.service`): đo thời gian bắt tay TCP (không tải nội dung trang) tới tối đa **32 website** (mặc định 13 trang, chu kỳ mặc định 300s, lịch sử tổng hợp lưu tới **90 ngày** trong `/usrdata/qmanager/sites/`). *(Lưu ý: chế độ `now` khi mở tab tiêu tốn khoảng 25 MB/giờ.)*

### 7.3. Sự kiện mạng (`Monitoring → Connection Quality → Network Events`)
- Đường dẫn: `/monitoring/events`
- Ghi nhận tối đa 300 sự kiện gần nhất trong bộ nhớ vòng (chuyển băng tần, đổi PCI/trạm, thay đổi CA, mất/khôi phục mạng, phát hiện dao động/flap).

### 7.4. Connection Watchdog (`Monitoring → Watchdog`)
- Đường dẫn: `/monitoring/watchdog`
- Đọc trực tiếp kết quả từ `qmanager_ping.json` (không tự ping trùng lặp) và xử lý rớt mạng theo **thang 4 tầng leo thang**:

| Tầng | Hành động | Mặc định | Lưu ý quan trọng |
|------|-----------|----------|------------------|
| **Tier 1** | Đăng ký lại mạng (`AT+COPS=2` → `AT+COPS=0`) | **Bật** | Nhẹ nhất, hầu như không ảnh hưởng hệ thống |
| **Tier 2** | Khởi động lại sóng (`AT+CFUN=0` → `AT+CFUN=1`) | **Bật** | Tự bỏ qua nếu đang khóa trạm hoặc đang chạy lệnh AT dài |
| **Tier 3** | Chuyển khe SIM dự phòng (Golden Rule `CFUN=0` → `QUIMSLOT` → `CFUN=1`) | **Tắt** | Đợi ổn định ≥ 90s; nếu cấu hình sai sẽ dừng thang ngay (không nhảy lên reboot) |
| **Tier 4** | Khởi động lại toàn bộ modem (`reboot`) | Bật khi cấu hình | Giới hạn chống lặp reboot (token bucket `max_reboots_per_hour`: 1–10, mặc định **3 lần/giờ**; vượt ngưỡng sẽ tự tắt Watchdog để tránh bootloop!) |

- **Tham số mặc định**: `fail_threshold = 5`, `check_interval = 10s`, `cooldown = 60s`.
- **Tùy chọn nâng cao**:
  - **SSR Grace**: chờ thêm `45s` nếu modem vừa tự reset phân hệ sóng (Subsystem Restart).
  - **Quality Trigger**: tự xử lý (tối đa Tier 2) khi độ trễ/mất gói xấu liên tục `5` chu kỳ.
  - **Primary Recheck**: định kỳ (mặc định 30 phút) thử quay lại SIM chính sau khi đã failover sang SIM phụ.

### 7.5. Cảnh báo Email, SMS & Discord (`Monitoring → Alerts`)
- Đường dẫn: `/monitoring/alerts` *(các route cũ `email-alerts`, `sms-alerts`, `discord-bot` tự chuyển hướng về đây)*.
- **Phân loại kênh gửi**:
  - **Mất kết nối (`connection_lost`)**: chỉ gửi qua **SMS** (vì lúc này mất mạng Internet).
  - **Khôi phục (`connection_restored`)** & **Khởi động lại (`reboot`)**: hỗ trợ đồng thời **SMS + Email + Discord**.
- **Email Alert**: dùng `msmtp` qua **Gmail SMTP (`smtp.gmail.com:587`, STARTTLS)**. Bạn cần tạo **Mật khẩu ứng dụng (App Password)** trong tài khoản Google (không dùng mật khẩu đăng nhập thường).
- **SMS Alert**: gửi qua `qsms` (QMI WMS) — hoạt động kể cả khi kết nối dữ liệu (IP/data) đang mất miễn là còn đăng ký sóng di động.
- **Discord Bot** (tùy chọn): chạy nhị phân Go `qmanager_discord` (nhắn tin DM qua OAuth2 `applications.commands`, chỉ chấp nhận ID chủ sở hữu `owner_discord_id`). Hỗ trợ **10 lệnh slash**: `/signal`, `/bands`, `/status`, `/events`, `/device`, `/sim`, `/watchcat`, `/reboot` (có xác nhận), `/lock-band`, `/network-mode`.

### 7.6. Tailscale VPN (`Monitoring → Tailscale VPN`)
- Đường dẫn: `/monitoring/tailscale`
- Một cú nhấp để tải và cài đặt Tailscale vào `/usrdata/tailscale/` (kiểm tra trống ≥ 55 MB, xác minh SHA-256).
- Cho phép đăng nhập, xem bảng peer, kiểm tra cảnh báo sức khỏe, bật tự chạy cùng hệ thống và bật/tắt **Tailscale SSH**.
- **Lưu ý 1 (SSH toggle)**: trạng thái bật/tắt lưu tại `/etc/qmanager/tailscale_ssh` và sẽ được GUI áp lại mỗi lần kết nối lại. Nếu bạn sửa SSH bằng CLI, hãy tắt rồi bật công tắc trong GUI một lần để đồng bộ.
- **Lưu ý 2 (an toàn)**: QManager **không bao giờ** truyền cờ `--accept-routes` vì trên nền tảng này nó có thể làm mất kết nối hoàn toàn cho đến khi rút nguồn cắm lại.

---

## 8. Cài đặt Hệ thống (System Settings)

### 8.1. General (`System Settings → General`)
- Đường dẫn: `/system-settings`
- **Device & Units**: chọn múi giờ (**Timezone**), đơn vị nhiệt độ (`°C`/`°F`), đơn vị khoảng cách (`km`/`miles`), xem số lượng & xóa danh sách **Tracked SIMs**.
- **Scheduled Reboot**: hẹn lịch khởi động lại định kỳ theo các thứ trong tuần và giờ cụ thể (tự lưu sau 800 ms).
- *(Ghi chú: Low Power Mode và Modem Subsystem card hiện chưa được bật giao diện trên nhánh v0.1.20.)*

### 8.2. Quyền truy cập thiết bị (`System Settings → Device Access`)
- Đường dẫn: `/system-settings/device-access`
- **Đổi mật khẩu Web UI**: đăng xuất phiên hiện tại ngay sau khi đổi.
- **Đổi mật khẩu SSH (`root`)**: yêu cầu nhập mật khẩu `root` hiện tại để xác minh; giữ nguyên phiên web.
- **Web Port**: đổi cổng HTTP/HTTPS của QManager (mặc định `80/443`). Các cổng hệ thống bị cấm đặt trùng gồm `22`, `53`, `989`, `5037`, `8080`. Có cơ chế tự quay về cổng cũ nếu cổng mới không lắng nghe sau 10 giây.
- **Port Firewall** (`qmanager-firewall`): bật mặc định; chỉ cho phép truy cập cổng web từ `lo`, `bridge0`, `eth0` và `tailscale0` (nếu có); chặn toàn bộ kết nối web và SSH (`22`) từ Internet di động (`rmnet+`).

### 8.3. Cập nhật phần mềm OTA (`System Settings → Software Update`)
- Đường dẫn: `/system-settings/software-update`
- Quy trình 4 bước: **Download → Verify (SHA-256) → Install → Reboot**.
- Hỗ trợ tùy chọn tự động kiểm tra cập nhật hằng ngày (`qmanager-auto-update.timer`) và tùy chọn nhận bản pre-release.
- *(Lưu ý: nếu quá trình cài bị dừng bất thường trên 120 giây sẽ hiện nút **Reboot now** thủ công. Backend có sẵn chức năng `rollback` nhưng giao diện chưa gắn nút rollback.)*

### 8.4. Sao lưu & Khôi phục cấu hình (`System Settings → Configuration Backup`)
- Đường dẫn: `/system-settings/config-backup`
- Cho phép xuất/nhập **20 phân mục** (hệ thống, cảnh báo, chất lượng, sites, polling, traffic engine, ethernet, DNS, TTL/MTU, SMS, chế độ mạng, băng tần, kịch bản, khóa trạm, APN, hồ sơ SIM, IMEI, IP Passthrough, LAN, Watchdog).
- Tệp xuất có đuôi **`.qmbackup`**, được **mã hóa ngay trên trình duyệt** (cần truy cập qua HTTPS hoặc `localhost`) bằng **AES-256-GCM** + **PBKDF2-SHA256 (200.000 vòng)**, yêu cầu cụm mật khẩu tối thiểu **10 ký tự**.
- **Không** bao gồm thông tin nhạy cảm (`auth.json`, `/etc/shadow`, mật khẩu ứng dụng email, token Discord, trạng thái Tailscale).
- Khi khôi phục, các mục rủi ro cao (`imei`, `lan`) được **bỏ chọn sẵn** để đảm bảo an toàn.

### 8.5. Adaptive Polling (`System Settings → Adaptive Polling`)
- Đường dẫn: `/system-settings/adaptive-polling`
- Giúp modem chạy mát và tiết kiệm CPU khi không có ai mở trình duyệt:
  - **Active**: đọc ~3,7–4,0s/lần khi có tab đang hiển thị.
  - **Idle**: sau `idle_grace` (mặc định **20s**) không có người xem, giãn chu kỳ lên `idle_interval` (mặc định **15s**).
  - **Deep Idle**: sau `idle_threshold` (mặc định **300s**), giãn lên `deep_idle_interval` (mặc định **60s**).

### 8.6. Ngôn ngữ (`System Settings → Languages`)
- Đường dẫn: `/system-settings/languages`
- Giao diện tích hợp sẵn **5 ngôn ngữ**: English (`en`), 简体中文 (`zh-CN`), 繁體中文 (`zh-TW`), Italiano (`it`), Bahasa Indonesia (`id`), kèm kho gói ngôn ngữ cộng đồng *(hiện chưa có gói giao diện tiếng Việt chính thức trong `public/locales/`)*.

### 8.7. AT Terminal (`System Settings → Terminals → AT Terminal`)
- Đường dẫn: `/system-settings/at-terminal`
- Gồm **26 lệnh mẫu** chia 6 nhóm, hỗ trợ lưu lệnh riêng và lịch sử 100 lệnh gần nhất.
- Bảo vệ an toàn: **chặn** các lệnh nguy hiểm `AT+QSCAN`, `AT+QSCANFREQ`, `AT+QCFG="resetfactory"` và cảnh báo với `CFUN=0`/`CFUN=4`.

#### Bảng lệnh AT thông dụng trên Quectel RM520N-GL
| Mục đích | Lệnh AT |
|----------|---------|
| Kiểm tra thông tin cell đang kết nối | `AT+QENG="servingcell"` |
| Xem cộng gộp sóng mang (CA) | `AT+QCAINFO` |
| Xem nhiệt độ modem | `AT+QTEMP` |
| Đọc IMEI hiện tại | `AT+EGMR=0,7` |
| Xem chế độ mạng (`AUTO` / `LTE` / `NR5G`) | `AT+QNWPREFCFG="mode_pref"` |
| Chuyển sang `AUTO` / chỉ `LTE` / chỉ `NR5G` | `AT+QNWPREFCFG="mode_pref",AUTO` (hoặc `LTE`, `NR5G`, `NR5G:LTE`) |
| Kiểm tra trạng thái 5G NSA/SA | `AT+QNWPREFCFG="nr5g_disable_mode"` (`0`=cả hai, `1`=tắt SA, `2`=tắt NSA) |
| Xem băng tần đang khóa (LTE / NR NSA / NR SA) | `AT+QNWPREFCFG="lte_band"` / `"nsa_nr5g_band"` / `"nr5g_band"` |
| Xem/chọn khe SIM (1 hoặc 2) | `AT+QUIMSLOT?` / `AT+QUIMSLOT=1` / `AT+QUIMSLOT=2` |
| Liệt kê danh sách APN | `AT+CGDCONT?` |
| Xem trạng thái IP Passthrough | `AT+QMAP="WWAN"` |
| Tắt IP Passthrough | `AT+QMAP="MPDN_rule",0` |
| Khởi động lại modem | `AT+CFUN=1,1` |

### 8.8. Web Console (`System Settings → Terminals → Web Console`)
- Đường dẫn: `/system-settings/web-console`
- Cửa sổ dòng lệnh `root` ngay trong trình duyệt qua `ttyd` (`127.0.0.1:8080`, được `lighttpd` proxy ở `/console`), bảo vệ bằng **token dùng một lần 64 ký tự hex** (hết hạn sau 30 giây).

### 8.9. Nhật ký, Kiểm tra sức khỏe & Báo cáo gỡ lỗi
- **System Logs** (`/system-settings/logs`): đọc `/tmp/qmanager.log` (lưu RAM, tự xoay vòng `.1`/`.2` ở 256 KB, xóa khi reboot). Qua SSH dùng CLI tiện lợi:
  ```sh
  qmanager_logread -f              # Theo dõi trực tiếp
  qmanager_logread -n 100          # Xem 100 dòng cuối
  qmanager_logread -l ERROR        # Lọc theo mức log
  qmanager_logread -c watchcat     # Lọc theo thành phần
  ```
- **System Health Check** (`/system-settings/system-health-check`): chạy **46 bài kiểm tra** thuộc **8 nhóm** (`binaries`, `permissions`, `at_transport`, `sms`, `sudoers`, `services`, `network`, `configuration`), xuất tarball kết quả.
- **Debug Report**: tạo `/tmp/qmanager_debug_<epoch>.txt` (tự ẩn IMEI, IMSI, ICCID, SĐT, chuỗi ≥ 10 chữ số, MAC passthrough) để đính kèm khi báo lỗi trên GitHub.

---

## 9. Xử lý sự cố & Cứu hộ (Troubleshooting & FAQ)

### 9.1. Quên mật khẩu Web UI
SSH hoặc ADB vào modem với quyền `root` và chạy:
```sh
qmanager_reset_password
```
Sau đó mở liên kết và nhập mã `setup_code` vừa in ra để đặt lại mật khẩu. Không cần cài lại QManager.

### 9.2. Không truy cập được Web UI
1. **Kiểm tra HTTPS và cổng**: thử `https://192.168.225.1` (hoặc cổng tùy chỉnh nếu bạn từng đổi ở **Device Access → Web Port**).
2. **Nếu vừa bật IP Passthrough**: truy cập qua Tailscale, thiết bị nhận passthrough, hoặc SSH/ADB và chạy `AT+QMAP="MPDN_rule",0` qua `qcmd 'AT+QMAP="MPDN_rule",0'` rồi khởi động lại.
3. **Kiểm tra dịch vụ web**: qua SSH/ADB chạy:
   ```sh
   systemctl status lighttpd qmanager-poller qmanager-atd qmanager-firewall
   ```
4. **Kiểm tra IP LAN**: xem `/etc/data/mobileap_cfg.xml` hoặc bản sao lưu `/etc/data/mobileap_cfg.xml.qm-bak`.

### 9.3. Mất sóng / không lên mạng sau khi khóa băng tần hoặc khóa trạm
- Đợi ~30 giây (nếu bật **Band Failover**) hoặc ~80–120 giây (nếu bật **Tower Failover**) xem modem có tự nhả khóa không.
- Nếu vẫn không lên mạng, vào **AT Terminal** hoặc SSH/ADB chạy:
  ```sh
  qcmd 'AT+QNWLOCK="common/4g",0'
  qcmd 'AT+QNWLOCK="common/5g",0'
  qcmd 'AT+QNWPREFCFG="mode_pref",AUTO'
  ```

### 9.4. Cứu hộ modem bị bootloop (tự khởi động lại liên tục)
Repo có sẵn công cụ cứu hộ chạy từ **Windows PowerShell** tại `scripts-dev/rescue/Rescue-BootloopModem.ps1`:
```powershell
Install-Module Posh-SSH -Scope CurrentUser   # Chạy 1 lần duy nhất
.\Rescue-BootloopModem.ps1                  # Bật trước rồi cấp nguồn modem
.\Rescue-BootloopModem.ps1 -Restore         # Khôi phục sau khi đã sửa lỗi
```
Công cụ sẽ tranh khoảnh khắc ngắn SSH vừa mở để tạm khóa `reboot.target` và ghi log xem tiến trình nào gọi `reboot` (sau đó bạn bình tĩnh kiểm tra và gỡ lỗi). Xem chi tiết tại [scripts-dev/rescue/README.md](../scripts-dev/rescue/README.md).

### 9.5. Gỡ cài đặt QManager
```sh
bash /tmp/qmanager_install/uninstall_rm520n.sh              # Hỏi xác nhận, giữ cấu hình
bash /tmp/qmanager_install/uninstall_rm520n.sh --force      # Không hỏi xác nhận
bash /tmp/qmanager_install/uninstall_rm520n.sh --no-reboot  # Không tự reboot
bash /tmp/qmanager_install/uninstall_rm520n.sh --purge      # Xóa luôn cấu hình, mật khẩu, Tailscale, bộ đếm data
```
*(Entware tại `/opt/` luôn được giữ nguyên ngay cả khi dùng `--purge`.)*

---

## 10. Quy trình thực chiến tối ưu sóng & tốc độ 4G/5G từ A–Z

Checklist nhanh giúp bạn đạt tốc độ tối ưu và kết nối ổn định 24/7:

1. **Thiết lập an toàn trước tiên**: hoàn tất Onboarding, đặt mật khẩu mạnh, cài **Tailscale VPN** (để luôn có đường quản lý dự phòng khi dùng IP Passthrough hoặc lắp modem trên mái/ngoài trời).
2. **Kiểm tra 4 cổng ăng-ten**: mở **Antenna Statistics**, đảm bảo cả 4 cổng (`PRX`, `DRX`, `RX2`, `RX3`) đều có tín hiệu cân bằng — siết lại dây cáp nếu có cổng bị mất tín hiệu.
3. **Xoay chỉnh vị trí ăng-ten**: dùng **Antenna Alignment** (Live Aim + ghi 3 vị trí) để chọn hướng có **SINR** và điểm tổng hợp cao nhất (ưu tiên nơi ít nhiễu, thoáng tầm nhìn).
4. **Quét trạm thực tế**: chạy **Cell Scanner → Full Scan** để biết khu vực bạn có những băng tần nào (ví dụ `B1/B3/B7/B8/B40/n78`) và trạm PCI nào khỏe nhất.
5. **Khóa băng tần hợp lý**: vào **Band Locking**, bật **Band Failover**, thử khóa kết hợp các băng tần mạnh nhất để tối ưu cộng gộp sóng mang (CA) — ưu tiên đo tốc độ thực tế và kiểm tra ping thay vì chỉ nhìn vạch sóng.
6. **Khóa trạm (chỉ khi cần)**: nếu modem hay nhảy sang trạm xa/chậm, bật **Tower Locking** kèm **Failover** và **Keep after reboot**.
7. **Chỉnh MTU & DNS**: để DNS **Cloudflare (`1.1.1.1`)** hoặc **Google (`8.8.8.8`)** cho phản hồi nhanh; giữ MTU `1500` (chỉ giảm nếu gặp lỗi tải trang/VPN).
8. **Bật Watchdog & Cảnh báo**: giữ **Tier 1 + Tier 2** bật, bật cảnh báo **SMS** (khi mất mạng vẫn nhận được tin!) và **Email / Discord** (khi mạng phục hồi hoặc thiết bị tự reboot).
9. **Sao lưu cấu hình**: vào **Configuration Backup**, xuất tệp `.qmbackup` có mã hóa và cất giữ cẩn thận trên máy tính sau khi mọi thứ đã chạy mượt!

---

*Chúc bạn sử dụng QManager hiệu quả và có kết nối 4G/5G ổn định! Nếu phát hiện lỗi phần mềm, hãy báo tại [Issues của repository gốc dr-dolomite/QManager-RM520N](https://github.com/dr-dolomite/QManager-RM520N/issues).*
