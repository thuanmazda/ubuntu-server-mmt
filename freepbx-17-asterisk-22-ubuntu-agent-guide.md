# Agent Runbook: Cài đặt & Cấu hình FreePBX 17 + Asterisk 22 trên Ubuntu Server 26.04.1 LTS qua `vmware-mcp`

Tài liệu này là hướng dẫn thực thi chuẩn hóa dành cho **AI Agent** trên Windows để:
1. Tự động cài đặt **Asterisk 22** (biên dịch từ mã nguồn) và **FreePBX 17** lên máy ảo **Ubuntu Server 26.04.1 LTS** hiện có thông qua MCP server **`vmware-mcp`** (đã cài đặt theo [ubuntu-server-vmware-agent-guide.md](file:///g:/Ubuntu%20CLI/ubuntu-server-vmware-agent-guide.md)).
2. Khắc phục toàn bộ lỗi thực tế khi đối chiếu giữa tài liệu `Huong_dan_cai_dat_FreePBX_17_Ubuntu_24.04.docx` và video hướng dẫn thực tế (`https://www.youtube.com/watch?v=LU1vhmD_oL4`).
3. Hoàn tất **Initial Setup (`admin` / `admin`)**, tạo sẵn 2 extension **`SIP [chan_pjsip]`** (`123` và `125`), chạy `fwconsole reload`, kiểm chứng end-to-end (kể cả sau khi reboot & snapshot sạch) và trích xuất chính xác **PJSIP Secret** cho MicroSIP.

---

## Quy tắc bắt buộc dành cho Agent (Agent Execution Rules)

1. **Chụp snapshot khi VM đã tắt nguồn (Powered-off Snapshot)**: Luôn tắt máy ảo sạch bằng `vmrun_stop(hard=false)` (chờ `vmrun_list` trả `Total running VMs: 0`) trước khi gọi `vmrun_snapshot_take`, sau đó bật lại bằng `vmrun_start(gui=false)`. Không chụp snapshot khi VM 4 GB RAM đang chạy vì VMware sẽ tạo file `.vmem` ~4.29 GB dễ làm tràn ổ `G:`, vượt ngưỡng timeout 3 phút của `vmware-mcp`, và có nguy cơ hỏng `.vmsn` (`0` byte) nếu máy chủ sleep.
2. **Bật/tắt VM đúng tool `vmware-mcp`**: Dùng `vmrun_start(gui=false)` thay cho `vm_power_set` (vì `client.py` của `vmware-mcp` gửi query param gây lỗi `406 Not Acceptable` với `vmrest`) và không dùng `vmrun_start(gui=true)` (dễ treo pipe stdout trên Windows). Trước khi gọi bất kỳ lazy MCP tool nào của `vmware-mcp`, bắt buộc đọc file schema JSON tương ứng trong `C:\Users\nmthu\.gemini\antigravity\mcp\vmware-mcp\`.
3. **Luôn dò lại IP máy ảo động trước khi thao tác**: Card mạng `Bridged (Automatic)` có thể đổi dải IP sau khi reboot, sleep hoặc chuyển giữa Ethernet và Wi-Fi (ví dụ từ `192.168.1.18` sang `192.168.116.109`). Luôn gọi `vmrun_guest_ip` trước khi SSH hoặc gọi HTTP tới FreePBX.
4. **Mở rộng LVM `/` trước khi biên dịch**: Máy ảo mặc định chỉ cấp `10 GB` cho logical volume `ubuntu-lv` trong khi `ubuntu-vg` còn ~`8.2 GB` trống. Bắt buộc chạy `lvextend -l +100%FREE -r /dev/ubuntu-vg/ubuntu-lv` lên ~`18 GB` trước khi biên dịch Asterisk 22.
5. **Chạy `apt` và `install_prereq` không tương tác**: Luôn truyền `DEBIAN_FRONTEND=noninteractive NEEDRESTART_MODE=a`, thêm `-o Acquire::http::Timeout=15` khi `apt-get update`, và `-o Dpkg::Options::='--force-confdef' -o Dpkg::Options::='--force-confold'` khi `apt-get upgrade` để không bị treo bởi hộp thoại `debconf` / `needrestart`.
6. **Không mở TUI `make menuselect` tương tác**: Dùng `make menuselect.makeopts` kết hợp `menuselect/menuselect --enable ...` để chọn đúng module/codec/âm thanh tiếng Anh một cách xác định.
7. **Không dùng vòng lặp `sleep` trong shell khi chờ build**: Với các tác vụ dài (`apt-get upgrade`, `install_prereq`, `make -j2`, `./install -n`), dùng `NotificationTimeoutSeconds` (`300`–`600`) và chờ phản hồi bất đồng bộ.
8. **Tự động hóa Web UI FreePBX qua HTTP endpoint chính thức thay vì sandboxed webview**: Trình duyệt webview sandbox có thể chặn/rơi điều hướng `POST` form submit và redirect `301`/`302`. Dùng `curl.exe` với cookie jar gọi trực tiếp `action=setup_admin`, đăng nhập `username=admin&password=admin`, và `ajax.php?module=core&command=quickcreate` rồi chạy `fwconsole reload`.
9. **Dọn sạch khóa SSH tạm sau khi cài đặt**: Nếu nạp khóa SSH ed25519 tạm để thao tác, bắt buộc xóa dòng khóa khỏi `/root/.ssh/authorized_keys` và `/home/ubuntu/.ssh/authorized_keys` trước khi chụp snapshot hoàn thiện.

---

## Biến cấu hình (Configurable Variables)

| Biến | Cách lấy / Mặc định | Giá trị kiểm chứng thực tế |
|---|---|---|
| `VMWARE_DIR` | Thư mục cài VMware Workstation | `G:\VMWARE` |
| `VMX_PATH` | Đường dẫn file `.vmx` của máy ảo | `G:\Ubuntu CLI\Ubuntu server 26.04\Ubuntu server 26.04.vmx` |
| `UBUNTU_USER` / `UBUNTU_PASS` | Tài khoản Ubuntu Server | `ubuntu` / `ubuntu` |
| `TARGET_OS` | Hệ điều hành thực tế của VM | `Ubuntu 26.04.1 LTS` (`resolute`) |
| `VM_IP` | Dò động bằng `vmrun_guest_ip` | `192.168.1.18` (Ethernet) -> `192.168.116.109` (Wi-Fi) |
| `SCRATCH_DIR` | Thư mục tạm chứa SSH key & cookie | `<Artifact Directory Path>\scratch` |
| `PHP_VERSION` | Phiên bản PHP từ repo Sury | `8.2` (`8.2.36`) |
| `FREEPBX_ADMIN_USER` | Tài khoản admin Web UI FreePBX | `admin` |
| `FREEPBX_ADMIN_PASS` | Mật khẩu admin Web UI FreePBX | `admin` |
| `FREEPBX_ADMIN_EMAIL` | Email thông báo Initial Setup | `admin@example.com` |
| `FREEPBX_SYS_IDENT` | System Identifier | `VoIP Server` |
| `EXTENSIONS` | Các số máy nhánh PJSIP cần tạo | `123`, `125` |

---

## Phase 0 — Khởi động `vmrest`, Snapshot `pre-freepbx`, Bật VM, SSH Tạm & Mở rộng LVM `/`

### 0.1. Khởi chạy `vmrest.exe` bền vững qua WMI & kiểm tra VM

```powershell
if (-not (Get-Process vmrest -ErrorAction SilentlyContinue)) {
  Invoke-CimMethod -ClassName Win32_Process -MethodName Create -Arguments @{ CommandLine = '"G:\VMWARE\vmrest.exe"' } | Format-List ReturnValue, ProcessId
  Start-Sleep -Seconds 2
}
Get-Process vmrest | Select-Object Id, ProcessName, StartTime
```

Gọi `vmware-mcp` (đọc schema trước khi gọi lần đầu):
- `vm_list`: xác nhận có `G:\Ubuntu CLI\Ubuntu server 26.04\Ubuntu server 26.04.vmx`.
- `vmrun_snapshot_list` (`vm_id="<VMX_PATH>"`, `show_tree=true`): kiểm tra danh sách snapshot hiện có.
- `vmrun_list`: đảm bảo VM đang tắt trước khi chụp snapshot gốc; nếu chưa có snapshot gốc, gọi:
  - `vmrun_snapshot_take` (`vm_id="<VMX_PATH>"`, `name="pre-freepbx"`).

### 0.2. Bật VM, lấy IP & tạo khóa SSH tạm

1. Bật VM qua `vmware-mcp`:
   - `vmrun_start` (`vm_id="<VMX_PATH>"`, `gui=false`).
   - `vmrun_guest_ip` (`vm_id="<VMX_PATH>"`, `wait=true`) -> ghi nhận `<VM_IP>`.
2. Tạo cặp khóa ed25519 tạm trong `<SCRATCH_DIR>` và nạp public key vào VM qua `vmware-mcp` `vmrun_script` (`user="ubuntu"`, `password="ubuntu"`, `interpreter="/bin/bash"`):

```powershell
$keyPath = "<SCRATCH_DIR>\vm_key"
if (Test-Path $keyPath) { Remove-Item $keyPath, "$keyPath.pub" -Force }
ssh-keygen -t ed25519 -N '""' -f $keyPath
Get-Content "$keyPath.pub"
```

Nội dung `script` truyền vào `vmrun_script`:

```bash
PUB="<NỘI DUNG vm_key.pub>"
mkdir -p /home/ubuntu/.ssh && chmod 700 /home/ubuntu/.ssh
grep -qxF "$PUB" /home/ubuntu/.ssh/authorized_keys 2>/dev/null || echo "$PUB" >> /home/ubuntu/.ssh/authorized_keys
chmod 600 /home/ubuntu/.ssh/authorized_keys
echo ubuntu | sudo -S bash -c "mkdir -p /root/.ssh && chmod 700 /root/.ssh && (grep -qxF '$PUB' /root/.ssh/authorized_keys 2>/dev/null || echo '$PUB' >> /root/.ssh/authorized_keys) && chmod 600 /root/.ssh/authorized_keys"
```

### 0.3. Kiểm tra cấu hình VM & Mở rộng phân vùng `/` lên 100% dung lượng trống

```powershell
$key = "<SCRATCH_DIR>\vm_key"
ssh -i $key -o StrictHostKeyChecking=no -o UserKnownHostsFile=NUL -o BatchMode=yes root@<VM_IP> "cat /etc/os-release; echo '---DF---'; df -h /; echo '---VGS---'; vgs; echo '---CPU_RAM---'; nproc; free -m; echo '---UFW---'; ufw status"
```

Nếu `ubuntu-vg` có `VFree > 1g` (mặc định `8.22g`), mở rộng online ngay:

```powershell
ssh -i $key -o StrictHostKeyChecking=no -o UserKnownHostsFile=NUL -o BatchMode=yes root@<VM_IP> "lvextend -l +100%FREE -r /dev/ubuntu-vg/ubuntu-lv && df -h /"
```

Kết quả kỳ vọng: `/` tăng từ `9.8G` (`6.0G` trống) lên `18G` (`14G` trống), `nproc` = `2`, `ufw` = `inactive`.

---

## Phase 1 — Cập nhật hệ thống & Cài thư viện phụ thuộc (Doc §2)

Chạy qua SSH với `NotificationTimeoutSeconds: 300`:

> **Lưu ý Ubuntu 26.04**: Tài liệu gốc ghi `libncurses5-dev`; trên Ubuntu 26.04 (`resolute`) dùng `libncurses-dev` và bổ sung `wget sox mpg123 cron` để phục vụ bước tải mã nguồn và xử lý âm thanh của Asterisk/FreePBX.

```powershell
$key = "<SCRATCH_DIR>\vm_key"
ssh -i $key -o StrictHostKeyChecking=no -o UserKnownHostsFile=NUL -o BatchMode=yes root@<VM_IP> "export DEBIAN_FRONTEND=noninteractive NEEDRESTART_MODE=a; apt-get -o Acquire::http::Timeout=15 update && apt-get upgrade -y -o Dpkg::Options::='--force-confdef' -o Dpkg::Options::='--force-confold' && apt-get install -y unzip git gnupg2 curl wget sox mpg123 cron libnewt-dev libssl-dev libncurses-dev subversion libsqlite3-dev build-essential libjansson-dev libxml2-dev uuid-dev"
```

---

## Phase 2 — Tải, Cấu hình `menuselect`, Biên dịch & Cài đặt Asterisk 22 (Doc §3)

### 2.1. Tải mã nguồn Asterisk 22, nguồn MP3 & `install_prereq`

Chạy qua SSH với `NotificationTimeoutSeconds: 300`:

```bash
cd /usr/src
wget -q https://downloads.asterisk.org/pub/telephony/asterisk/asterisk-22-current.tar.gz
tar zxf asterisk-22-current.tar.gz
cd /usr/src/asterisk-22.*
contrib/scripts/get_mp3_source.sh
ls -la addons/mp3/mpglib.h
DEBIAN_FRONTEND=noninteractive NEEDRESTART_MODE=a contrib/scripts/install_prereq install
```

Kết quả kỳ vọng: tồn tại `addons/mp3/mpglib.h` và cuối output hiện `install completed successfully`.

### 2.2. Cấu hình `./configure` & `menuselect` tự động (khớp Doc `image1.png`–`image4.png` & Video `08:03–08:40`)

> **Đối chiếu video vs thực tế**: Video tick thủ công cả các gói âm thanh ngôn ngữ khác (`AU`, `GB`, `NZ`, `ES`, `FR`) làm tốn ~1.5 GB và tăng mạnh thời gian tải. Agent chỉ bật `format_mp3`, `chan_ooh323` và toàn bộ 9 định dạng tiếng Anh (`EN`) của Core Sounds, Music On Hold và Extra Sounds.

Chạy qua SSH với `NotificationTimeoutSeconds: 300`:

```bash
cd /usr/src/asterisk-22.*
./configure
make menuselect.makeopts
menuselect/menuselect \
  --enable format_mp3 \
  --enable chan_ooh323 \
  --enable CORE-SOUNDS-EN-WAV --enable CORE-SOUNDS-EN-ULAW --enable CORE-SOUNDS-EN-ALAW \
  --enable CORE-SOUNDS-EN-GSM --enable CORE-SOUNDS-EN-G729 --enable CORE-SOUNDS-EN-G722 \
  --enable CORE-SOUNDS-EN-SLN16 --enable CORE-SOUNDS-EN-SIREN7 --enable CORE-SOUNDS-EN-SIREN14 \
  --enable MOH-OPSOUND-WAV --enable MOH-OPSOUND-ULAW --enable MOH-OPSOUND-ALAW \
  --enable MOH-OPSOUND-GSM --enable MOH-OPSOUND-G729 --enable MOH-OPSOUND-G722 \
  --enable MOH-OPSOUND-SLN16 --enable MOH-OPSOUND-SIREN7 --enable MOH-OPSOUND-SIREN14 \
  --enable EXTRA-SOUNDS-EN-WAV --enable EXTRA-SOUNDS-EN-ULAW --enable EXTRA-SOUNDS-EN-ALAW \
  --enable EXTRA-SOUNDS-EN-GSM --enable EXTRA-SOUNDS-EN-G729 --enable EXTRA-SOUNDS-EN-G722 \
  --enable EXTRA-SOUNDS-EN-SLN16 --enable EXTRA-SOUNDS-EN-SIREN7 --enable EXTRA-SOUNDS-EN-SIREN14 \
  menuselect.makeopts
grep -E 'MENUSELECT_ADDONS|MENUSELECT_CORE_SOUNDS|MENUSELECT_MOH|MENUSELECT_EXTRA_SOUNDS' menuselect.makeopts
```

Kiểm tra output `menuselect.makeopts`:
- `MENUSELECT_ADDONS=chan_mobile res_config_mysql` (tức `format_mp3` và `chan_ooh323` đã được **bật**).
- `MENUSELECT_CORE_SOUNDS`, `MENUSELECT_MOH`, `MENUSELECT_EXTRA_SOUNDS` chứa đủ 9 định dạng `WAV ULAW ALAW GSM G729 G722 SLN16 SIREN7 SIREN14`.

### 2.3. Biên dịch & cài đặt Asterisk 22

Chạy qua SSH với `NotificationTimeoutSeconds: 600` (mất ~8–15 phút trên 2 vCPU):

```bash
bash -o pipefail -c 'cd /usr/src/asterisk-22.* && (make -j2 && make install && make samples && make config && ldconfig) 2>&1 | tee /tmp/asterisk_build.log'
```

---

## Phase 3 — Cấu hình User `asterisk`, Sửa lỗi Radius & Khởi động Asterisk (Doc §4)

> **2 Lỗi cần tránh từ tài liệu & video**:
> 1. **Lỗi thiếu uncomment `[radius]` trong `/etc/asterisk/cdr.conf`**: File `/etc/radcli/radiusclient.conf` có tồn tại, nhưng trong `cdr.conf` dòng `;[radius]` đang bị comment sẵn. Nếu chỉ sửa `radiuscfg = /etc/radcli/radiusclient.conf` mà quên bỏ dấu `;` ở `[radius]`, `radiuscfg` sẽ rơi nhầm vào section phía trên và `journalctl` vẫn báo lỗi `can't open /etc/radiusclient-ng/radiusclient.conf`.
> 2. **Không chạy `fwconsole` ở bước này**: Tài liệu §4.7 và video (`20:04`) chạy nhầm `fwconsole` trước khi cài FreePBX nên báo `Command 'fwconsole' not found`. Phải dời các lệnh `fwconsole` sang **Phase 5**.

Chạy script sau qua SSH:

```bash
set -e
groupadd -f asterisk
id -u asterisk >/dev/null 2>&1 || useradd -r -d /var/lib/asterisk -g asterisk asterisk
usermod -aG audio,dialout asterisk
chown -R asterisk:asterisk /etc/asterisk /var/{lib,log,spool}/asterisk /usr/lib/asterisk
[ -d /var/run/asterisk ] && chown -R asterisk:asterisk /var/run/asterisk || true

if [ -f /etc/default/asterisk ]; then
  sed -i 's/^#\?AST_USER=.*/AST_USER="asterisk"/' /etc/default/asterisk
  sed -i 's/^#\?AST_GROUP=.*/AST_GROUP="asterisk"/' /etc/default/asterisk
fi

sed -i 's/^;\s*runuser\s*=.*/runuser = asterisk/' /etc/asterisk/asterisk.conf
sed -i 's/^;\s*rungroup\s*=.*/rungroup = asterisk/' /etc/asterisk/asterisk.conf
sed -i 's/^\[directories\](!)/[directories]/' /etc/asterisk/asterisk.conf

if [ -f /etc/radcli/radiusclient.conf ]; then
  sed -i 's/^;\[radius\]/[radius]/' /etc/asterisk/cdr.conf /etc/asterisk/cel.conf
  sed -i 's|^;\?\s*radiuscfg\s*=.*|radiuscfg = /etc/radcli/radiusclient.conf|' /etc/asterisk/cdr.conf /etc/asterisk/cel.conf
fi

systemctl daemon-reload
systemctl enable asterisk || true
systemctl restart asterisk
sleep 3
systemctl status asterisk --no-pager
asterisk -V
asterisk -rx "core show version"
ls -la /var/run/asterisk/asterisk.ctl
journalctl -u asterisk --since "15 seconds ago" --no-pager
```

Tiêu chí đạt: `asterisk` ở trạng thái `active (running)` chạy dưới `-U asterisk -G asterisk`, socket `/var/run/asterisk/asterisk.ctl` thuộc `asterisk:asterisk`, `Asterisk 22.12.0` (hoặc tương đương 22.x), và `journalctl` **không** có lỗi `radcli`.

*(Dự phòng nếu `systemctl restart asterisk` báo lỗi không hỗ trợ init script SysV trên bản hệ điều hành mới: tạo unit thuần `/etc/systemd/system/asterisk.service` chạy `ExecStart=/usr/sbin/asterisk -g -f -p -U asterisk -G asterisk` dưới `User=asterisk` / `Group=asterisk`, `RuntimeDirectory=asterisk`, rồi `systemctl daemon-reload && systemctl enable --now asterisk`.)*

---

## Phase 4 — Cài đặt Sury PHP 8.2 (`resolute`), MariaDB, Apache2, Node.js, npm & FreePBX 17 (Doc §5)

### 4.1. Thêm repo Sury PHP & cài MariaDB, Apache2, Node.js, npm, PHP 8.2

> **3 Lỗi đã sửa từ khối lệnh `Ubuntu26.04` trong tài liệu `.docx`**:
> 1. Tài liệu bỏ sót `mariadb-server` và `apache2` trong câu lệnh `apt install` (nên bổ sung thêm `mariadb-server mariadb-client apache2 unixodbc odbc-mariadb`).
> 2. Tài liệu thiếu dấu nối dòng `\` ngay sau `nodejs` khiến các gói `php8.2*` phía dưới bị tách khỏi lệnh `apt install`.
> 3. Tài liệu lặp 2 lần cặp lệnh `a2dismod php8.5; a2enmod php8.2` và chưa chuyển Apache MPM sang `mpm_prefork` (bắt buộc cho `mod_php`).

*(Ghi chú: Nếu triển khai trên **Ubuntu 24.04 LTS (`noble`)** như trong video, không cần thêm repo Sury mà cài trực tiếp `apt install -y nodejs npm mariadb-server apache2 unixodbc odbc-mariadb php libapache2-mod-php php-intl php-mysql php-curl php-cli php-zip php-xml php-gd php-common php-mbstring php-xmlrpc php-bcmath php-json php-sqlite3 php-soap php-ldap php-imap php-cas` — bỏ bản `php-zip` bị lặp trong tài liệu.)*

Trên **Ubuntu 26.04 (`resolute`)**, chạy qua SSH với `NotificationTimeoutSeconds: 420`:

```bash
set -e
export DEBIAN_FRONTEND=noninteractive NEEDRESTART_MODE=a
apt-get install -y ca-certificates curl lsb-release apt-transport-https
curl -fsSL https://packages.sury.org/debsuryorg-archive-keyring.deb -o /tmp/debsuryorg-archive-keyring.deb
dpkg -i /tmp/debsuryorg-archive-keyring.deb
echo "deb [signed-by=/usr/share/keyrings/debsuryorg-archive-keyring.gpg] https://packages.sury.org/php/ resolute main" > /etc/apt/sources.list.d/php.list
apt-get -o Acquire::http::Timeout=15 update
apt-cache policy php8.2-cli

apt-get install -y \
  mariadb-server mariadb-client apache2 nodejs npm \
  unixodbc odbc-mariadb \
  php8.2 php8.2-cli php8.2-common php8.2-dev php8.2-mysql \
  php8.2-curl php8.2-gd php8.2-intl php8.2-mbstring php8.2-xml \
  php8.2-zip php8.2-bcmath php8.2-soap php8.2-ldap php8.2-sqlite3 \
  php8.2-imap php8.2-xmlrpc libapache2-mod-php8.2

update-alternatives --set php /usr/bin/php8.2
a2dismod php8.5 2>/dev/null || true
a2dismod mpm_event mpm_worker 2>/dev/null || true
a2enmod mpm_prefork
a2enmod php8.2
echo 'pcre.jit=0' > /etc/php/8.2/mods-available/pcre.ini
phpenmod -v 8.2 pcre

systemctl enable --now mariadb apache2
systemctl restart apache2

php -v
php -i | grep -i pcre.jit
node -v && npm -v
systemctl is-active mariadb apache2
```

Tiêu chí đạt: `PHP 8.2.x`, `pcre.jit => Off => Off`, `node` (`v22.x`), `npm` (`9.x`), `mariadb` và `apache2` đều `active`.

### 4.2. Tải & cài đặt FreePBX 17

Chạy qua SSH với `NotificationTimeoutSeconds: 420`:

```bash
bash -o pipefail -c 'cd /usr/src && wget -q http://mirror.freepbx.org/modules/packages/freepbx/freepbx-17.0-latest.tgz && tar -xzf freepbx-17.0-latest.tgz && cd /usr/src/freepbx && ./install -n 2>&1 | tee /tmp/freepbx_install.log'
```

> **Lưu ý exit code của `./install -n`**: Trình cài đặt `freepbx-17.0-latest.tgz` (`17.0.33`) có thể hoàn tất toàn bộ module (kèm `pm2`, `ucp`, `userman`) và in rõ `You have successfully installed FreePBX` ở cuối log nhưng vẫn trả mã thoát `1` do cảnh báo không nghiêm trọng (ví dụ `Unable to add index to linkedid field in the cdr table`). Luôn kiểm tra log `/tmp/freepbx_install.log` xem có dòng `You have successfully installed FreePBX` rồi xác nhận dứt điểm ở Phase 5 bằng `fwconsole ma list` và `fwconsole reload`.

---

## Phase 5 — Cấu hình Apache2, PHP Upload, `fwconsole` & Dọn dẹp (Doc §6 + §4.7)

Chạy qua SSH (`NotificationTimeoutSeconds: 180`):

```bash
set -e
# Apache2 chạy dưới user/group asterisk & bật AllowOverride All
sed -i 's/^\(User\|Group\).*/\1 asterisk/' /etc/apache2/apache2.conf
sed -i 's/^export APACHE_RUN_USER=.*/export APACHE_RUN_USER=asterisk/' /etc/apache2/envvars
sed -i 's/^export APACHE_RUN_GROUP=.*/export APACHE_RUN_GROUP=asterisk/' /etc/apache2/envvars
sed -i 's/AllowOverride None/AllowOverride All/g' /etc/apache2/apache2.conf

# Giới hạn upload PHP >= 20M
sed -i 's/^\s*upload_max_filesize\s*=.*/upload_max_filesize = 20M/' /etc/php/*/apache2/php.ini /etc/php/*/cli/php.ini
sed -i 's/^\s*post_max_size\s*=.*/post_max_size = 24M/' /etc/php/*/apache2/php.ini /etc/php/*/cli/php.ini

# Xóa trang mặc định của Apache, bật mod_rewrite và khởi động lại
rm -f /var/www/html/index.html
a2enmod rewrite
systemctl restart apache2

# Chạy các lệnh fwconsole (dời từ §4.7 sang sau khi cài FreePBX)
fwconsole ma list
fwconsole ma enable pm2 || true
fwconsole chown
fwconsole reload

# Dọn file cài đặt nén và apt cache; kiểm tra firewall
rm -f /usr/src/asterisk-22-current.tar.gz /usr/src/freepbx-17.0-latest.tgz /tmp/debsuryorg-archive-keyring.deb
apt-get clean
ufw status
```

*(Nếu `ufw` đang `active`, mở thêm các cổng `22/tcp`, `80/tcp`, `443/tcp`, `5060/udp`, `5060/tcp`, `5061/tcp`, `10000:20000/udp`; nếu `Status: inactive` thì giữ nguyên như tài liệu và video.)*

---

## Phase 6 — Kiểm chứng Hệ thống, Dọn Khóa SSH, Snapshot Sạch & Kiểm chứng Reboot (Doc §8)

### 6.1. Kiểm chứng dịch vụ, cổng & HTTP trên VM đang chạy

```bash
systemctl is-active asterisk mariadb apache2
systemctl is-enabled asterisk mariadb apache2 || true
asterisk -V
fwconsole --version
php -v | head -n 1
node -v && npm -v
asterisk -rx "pjsip show transports"
ss -tulpn | grep -E ':80 |:443 |:5060 |:5061 |:3306 '
apache2ctl -M | grep -E 'php|rewrite|mpm'
ps -eo user,comm | grep -E 'asterisk|apache2' | head -n 12
df -h /
```

Kiểm tra từ Windows host:

```powershell
curl.exe -sI -L "http://<VM_IP>/admin" | Select-String -Pattern "HTTP/|Location:"
curl.exe -s "http://<VM_IP>/admin/config.php" | Select-String -Pattern "Initial Setup|FreePBX 17|Setup System" | Select-Object -First 5
```

Tiêu chí đạt:
- `asterisk`, `mariadb`, `apache2` đều `active` & `enabled`.
- `pjsip show transports` có `0.0.0.0-udp` trên `0.0.0.0:5060`; `ss -tulpn` thấy UDP `:5060`, TCP `127.0.0.1:3306`, TCP `*:80`.
- `apache2ctl -M` có `mpm_prefork_module`, `php_module`, `rewrite_module`; các worker `apache2` chạy dưới user `asterisk`.
- `http://<VM_IP>/admin` chuyển hướng `301` -> `/admin/` -> `302` -> `config.php` (`HTTP/1.1 200 OK`) hiện trang `Initial Setup`.

### 6.2. Xóa khóa SSH tạm trước khi chụp snapshot sạch

```bash
PUB_FRAG="<PHẦN KHÓA CÔNG KHAI CẦN XÓA>"
for f in /root/.ssh/authorized_keys /home/ubuntu/.ssh/authorized_keys; do
  if [ -f "$f" ]; then
    grep -v "$PUB_FRAG" "$f" > "$f.tmp" || true
    mv "$f.tmp" "$f"
    chmod 600 "$f"
  fi
done
```

### 6.3. Tắt VM -> Chụp snapshot `freepbx-17-installed` -> Bật lại & Kiểm chứng sau reboot

1. Tắt VM qua `vmware-mcp`: `vmrun_stop` (`vm_id="<VMX_PATH>"`, `hard=false`), kiểm tra `vmrun_list` trả `Total running VMs: 0`.
2. Chụp snapshot sạch: `vmrun_snapshot_take` (`vm_id="<VMX_PATH>"`, `name="freepbx-17-installed"`). Kiểm tra `vmrun_snapshot_list(show_tree=true)` thấy `pre-freepbx` -> `freepbx-17-installed` và file `.vmsn` mới lớn hơn `0` byte (không có file `.vmem` snapshot).
3. Bật lại VM: `vmrun_start` (`vm_id="<VMX_PATH>"`, `gui=false`), rồi gọi `vmrun_guest_ip` (`vm_id="<VMX_PATH>"`, `wait=true`) để lấy `<VM_IP>` hiện tại.
4. **Chờ thêm ~15–20 giây** sau khi VM vừa lấy được IP để `asterisk` nạp xong toàn bộ module (đặc biệt là `res_pjsip.so` -> `Asterisk Ready.`), sau đó kiểm chứng bằng `vmrun_script` + `vmrun_copy_from` và `curl.exe`:
   - `systemctl is-active asterisk mariadb apache2` -> cả 3 `active`.
   - `asterisk -rx "pjsip show transports"` -> `0.0.0.0-udp` (`0.0.0.0:5060`).
   - `curl.exe -sI -L "http://<VM_IP>/admin"` -> `HTTP/1.1 200 OK`.

---

## Phase 7 — Tự động hóa Initial Setup (`admin`/`admin`), Tạo Extension PJSIP (`123`, `125`) & Lấy Secret

> **Lưu ý kỹ thuật**: `OOBE.class.php` cho phép mật khẩu tối thiểu 4 ký tự (`strlen($password1) < 4`), nên `admin` (5 ký tự) hợp lệ hoàn toàn. Thực hiện qua `curl.exe` + cookie jar thay vì webview sandbox để đảm bảo HTTP `POST` được gửi thẳng tới Apache.

### 7.1. Dò lại IP hiện tại & gửi `POST` Initial Setup (`admin` / `admin`)

Gọi `vmrun_guest_ip` (`wait=false`) để xác nhận `<VM_IP>` mới nhất, rồi chạy trên Windows host:

```powershell
$vmIp = "<VM_IP>"
$cookies = "<SCRATCH_DIR>\fpbx_cookies.txt"
Remove-Item $cookies -Force -ErrorAction SilentlyContinue

curl.exe -sS -c $cookies -b $cookies `
  -d "action=setup_admin" `
  -d "username=admin" `
  -d "password1=admin" `
  -d "password2=admin" `
  -d "email=admin@example.com" `
  -d "system_ident=VoIP Server" `
  -d "auto_module_updates=enabled" `
  -d "auto_module_security_updates=enabled" `
  -d "unsigned_module_emails=enabled" `
  -d "update_every=saturday" `
  -d "update_period=8to12" `
  "http://$vmIp/admin/config.php" | Select-String -Pattern "login_admin|FreePBX Administration|Initial Setup" | Select-Object -First 8
```

Xác nhận qua `vmrun_script`: `echo ubuntu | sudo -S mysql -e "SELECT username, sections FROM asterisk.ampusers;"` phải trả về `admin | *`.

### 7.2. Đăng nhập & tạo 2 extension `SIP [chan_pjsip]` (`123` và `125`) theo video

```powershell
$vmIp = "<VM_IP>"
$cookies = "<SCRATCH_DIR>\fpbx_cookies.txt"
$ref = "Referer: http://$vmIp/admin/config.php?display=extensions"

# Đăng nhập session admin/admin
curl.exe -sS -L -c $cookies -b $cookies `
  -d "username=admin" `
  -d "password=admin" `
  "http://$vmIp/admin/config.php" | Select-String -Pattern "Logout|Invalid Username|Extensions" | Select-Object -First 5

# Quick Create Extension 123 và 125 (Find Me/Follow Me = No, User Manager = Yes, Voicemail = No)
foreach ($ext in @("123", "125")) {
  Write-Host "=== CREATE $ext ==="
  curl.exe -sS -b $cookies -H $ref -H "X-Requested-With: XMLHttpRequest" `
    -d "tech=pjsip&extension=$ext&name=$ext&outboundcid=$ext&email=&fmfm=no&um=yes&vm=no" `
    "http://$vmIp/admin/ajax.php?module=core&command=quickcreate"
  Write-Host ""
}
```

Kết quả kỳ vọng: cả 2 lần gọi đều trả JSON `{"status":true,"ext":"123","name":"123","isCommercialDep":false}` và `{"status":true,"ext":"125","name":"125","isCommercialDep":false}`.

### 7.3. Áp dụng cấu hình (`fwconsole reload`) & trích xuất Secret cho MicroSIP

Chạy qua `vmrun_script` + `vmrun_copy_from` (lưu ra `/tmp/ext_verify.txt` rồi đọc kết quả):

```bash
{
  echo "=== RELOAD ==="
  echo ubuntu | sudo -S fwconsole reload 2>&1
  echo "=== DB CHECK ==="
  echo ubuntu | sudo -S mysql -e "SELECT username, sections FROM asterisk.ampusers; SELECT extension, name, outboundcid FROM asterisk.users; SELECT username, default_extension FROM asterisk.userman_users;" 2>/dev/null
  echo "=== ENDPOINTS ==="
  echo ubuntu | sudo -S asterisk -rx "pjsip show endpoints" 2>/dev/null
  echo "=== AUTHS ==="
  echo ubuntu | sudo -S asterisk -rx "pjsip show auths" 2>/dev/null
  echo "=== SECRETS ==="
  echo ubuntu | sudo -S grep -E '^\[12[35]-auth\]|^password=' /etc/asterisk/pjsip.auth.conf 2>/dev/null
} > /tmp/ext_verify.txt 2>&1
```

Kiểm tra thêm lưới Extensions trên Web API từ Windows host:

```powershell
curl.exe -sS -b $cookies -H "Referer: http://$vmIp/admin/config.php?display=extensions" -H "X-Requested-With: XMLHttpRequest" "http://$vmIp/admin/ajax.php?module=core&command=getExtensionGrid&type=pjsip"
```

> **Cảnh báo cấu hình MicroSIP (lỗi hay gặp ở phút `32:25` trong video)**: Trong MicroSIP, trường **Password** bắt buộc phải nhập giá trị **`Secret`** của extension (tức dòng `password=...` trong `/etc/asterisk/pjsip.auth.conf` dưới section `[123-auth]` / `[125-auth]`), **tuyệt đối không** dùng `Password For New User` của User Manager. Các trường còn lại: `SIP Server` = `<VM_IP>`, `Domain` = `<VM_IP>`, `Username` = `<EXT>`, `Login` = `<EXT>`, `Transport` = `UDP`.

---

## Phase 8 — Bảng tổng hợp lỗi thường gặp (Pitfalls) & Điều kiện dừng

| Vấn đề thực tế gặp phải | Nguyên nhân | Cách xử lý chuẩn |
|---|---|---|
| `vm_power_set` báo `HTTP 406 Not Acceptable` | `vmware-mcp` `client.py` truyền `?state=on` qua query param thay vì header/body `vmrest` | Dùng `vmrun_start(gui=false)` và `vmrun_stop(hard=false)` của `vmware-mcp` |
| `vmrun_snapshot_take` timeout 3m, file `.vmsn` `0` byte, tốn 4.29 GB `.vmem` | Chụp snapshot khi VM 4 GB RAM đang chạy khiến `.vmem` ghi lâu & hỏng khi máy chủ sleep | Luôn tắt VM sạch (`vmrun_stop`), xác nhận `vmrun_list` = `0`, chụp snapshot, rồi bật lại |
| `http://<VM_IP>/admin` bị timeout sau khi đổi mạng / ngủ dậy | `Bridged (Automatic)` chuyển từ Ethernet sang Wi-Fi làm đổi IP guest | Luôn gọi `vmrun_guest_ip` trước mỗi pha kiểm tra/cấu hình |
| Biên dịch Asterisk có nguy cơ đầy đĩa | Phân vùng LVM `/` mặc định chỉ có `10 GB` (`6.0 GB` trống) | Chạy `lvextend -l +100%FREE -r /dev/ubuntu-vg/ubuntu-lv` lên `18 GB` ở Phase 0 |
| `apt` hoặc `install_prereq` treo chờ nhập | `debconf` (`libvpb1`) hoặc `needrestart` chờ input TTY | Truyền `DEBIAN_FRONTEND=noninteractive NEEDRESTART_MODE=a` và tùy chọn `--force-confdef`/`--force-confold` |
| Lỗi `radcli: can't open /etc/radiusclient-ng/radiusclient.conf` dù file `/etc/radcli/radiusclient.conf` có tồn tại | Dòng `;[radius]` trong `/etc/asterisk/cdr.conf` vẫn đang bị comment | Bỏ dấu `;` ở cả `[radius]` trong `cdr.conf`/`cel.conf` lẫn dòng `radiuscfg = /etc/radcli/radiusclient.conf` |
| `Command 'fwconsole' not found` hoặc `No such command` trong `asterisk -vvvr` | Tài liệu §4.7 và video (`20:04`) chạy `fwconsole` trước khi cài FreePBX | Chỉ chạy `fwconsole` sau khi FreePBX `./install -n` hoàn tất (Phase 5) |
| Lỗi cú pháp & thiếu gói ở nhánh `Ubuntu26.04` trong `.docx` | Thiếu `mariadb-server`, `apache2`, thiếu `\` sau `nodejs`, chưa bật `mpm_prefork` & `pcre.jit=0` | Bổ sung đủ gói, sửa `\`, bật `mpm_prefork` + `php8.2`, ghi `pcre.jit=0` và `phpenmod -v 8.2 pcre` |
| `./install -n` kết thúc mã `1` dù in `You have successfully installed FreePBX` | Lỗi/cảnh báo phụ (vd index `cdr.linkedid`) trả exit code khác `0` | Kiểm tra log có `You have successfully installed FreePBX` rồi xác minh lại bằng `fwconsole ma list` & `fwconsole reload` |
| Ngay sau khi reboot chạy `asterisk -rx "pjsip show transports"` báo chưa có lệnh | Asterisk vẫn đang nạp module (`res_pjsip.so`) trong ~10–15s đầu sau boot | Đợi ~15–20s sau khi có Guest IP hoặc kiểm tra `/var/log/asterisk/full` thấy `Asterisk Ready.` |
| Webview sandbox không gửi được `POST` khi bấm **Setup System** | Sandbox trình duyệt chặn/rơi `POST` điều hướng form dù `OOBE.class.php` chấp nhận `admin`/`admin` | Gửi `action=setup_admin`, đăng nhập và `quickcreate` bằng `curl.exe` + cookie jar rồi chạy `fwconsole reload` |
| MicroSIP báo `Incorrect Password` | Nhập nhầm `Password For New User` (User Manager) hoặc quên `Apply Config` | Lấy đúng `password=` trong `/etc/asterisk/pjsip.auth.conf` và đảm bảo đã chạy `fwconsole reload` |

**Điều kiện dừng & hỏi người dùng (Escalation Criteria)**:
- `vmrun_guest_ip` không lấy được IP sau khi bật VM (mạng Bridged bị router/AP chặn MAC máy ảo).
- `./configure` hoặc `make -j2` Asterisk 22 báo lỗi biên dịch C/thiếu thư viện không tự xử lý được trên bản Ubuntu mục tiêu.
- `./install -n` của FreePBX thất bại không có dòng `You have successfully installed FreePBX` hoặc `fwconsole reload` báo lỗi kết nối Asterisk Manager / MariaDB.
- Ổ đĩa host chứa VM còn trống dưới `3 GB` trước khi giải nén/tải mã nguồn hoặc chụp snapshot.
