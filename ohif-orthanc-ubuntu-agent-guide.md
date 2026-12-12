# Agent Runbook: Cài đặt & Demo OHIF Viewer + Orthanc PACS + Nginx trên Ubuntu Server 26.04.1 LTS qua `vmware-mcp`

Tài liệu này là hướng dẫn thực thi chuẩn hóa dành cho **AI Agent** trên Windows để:
1. Tự động cài đặt hoàn chỉnh **Orthanc PACS (`orthancteam/orthanc:latest` / `1.13.1`)**, **OHIF Viewer (`ohif/app:v3.9.2`)** qua Docker Compose và **Nginx Reverse Proxy** lên máy ảo **Ubuntu Server 26.04.1 LTS** hiện có thông qua MCP server **`vmware-mcp`** (đã cài đặt theo [ubuntu-server-vmware-agent-guide.md](file:///g:/Ubuntu%20CLI/ubuntu-server-vmware-agent-guide.md)).
2. Đối chiếu và khắc phục toàn bộ sai khác thực tế giữa tài liệu gốc (*HƯỚNG DẪN TRIỂN KHAI OHIF + ORTHANC*, v1.0 30/11/2026) và video hướng dẫn thực hành (`https://www.youtube.com/watch?v=eYTRtemPKW0`), đồng thời xử lý các bẫy mạng/OS thực tế trên VMware NAT + Ubuntu `26.04` (`resolute`).
3. Nạp sẵn dữ liệu DICOM đa lát cắt công khai (**`Juno` CT/SEG 180 ảnh** & **`MISTER, MR` MRI não 61 ảnh**), kiểm chứng hiển thị trực quan qua **`chrome-devtools` MCP**, đổi mật khẩu quản trị đồng bộ, chụp snapshot sạch (`ohif-orthanc-installed`, `ohif-orthanc-demo-ready`), và cung cấp kịch bản demo đầy đủ cho giảng viên.

### Kiến trúc triển khai thực tế

```text
               Client / Chrome Browser (Windows Host)
                     |                    |
               HTTP (:80)           HTTP (:8042)
                     v                    |
           Nginx Reverse Proxy            |
            (Ubuntu Host :80)             |
            /               \             |
           v                 v            v
     OHIF Viewer       Orthanc HTTP & DICOMweb
  Docker (:3000->80)       Docker (:8042)
  ohif/app:v3.9.2      orthancteam/orthanc:latest
                                 |
                       Volume: orthanc-data
                       (/var/lib/orthanc/db)
                                 |
                       DICOM SCP (:4242)
                   (AET: ORTHANC · C-STORE/C-ECHO)
```

---

## Quy tắc bắt buộc dành cho Agent (Agent Execution Rules)

1. **Đọc schema MCP trước khi gọi**: Trước khi gọi bất kỳ lazy MCP tool nào của `vmware-mcp` (`C:\Users\nmthu\.gemini\antigravity\mcp\vmware-mcp\`) hoặc `chrome-devtools` (`C:\Users\nmthu\.gemini\antigravity\mcp\chrome-devtools\`), luôn đọc file `.json` tương ứng để truyền đúng tham số.
2. **Chụp snapshot khi VM đã tắt nguồn (Powered-off Snapshot)**: Luôn tắt VM sạch bằng `vmrun_stop(hard=false)`, xác nhận `vmrun_list` trả `Total running VMs: 0`, kiểm tra dung lượng trống ổ `G:` (`> 2 GB`) rồi mới gọi `vmrun_snapshot_take`, sau đó bật lại bằng `vmrun_start(gui=false)`. Tránh chụp snapshot khi VM 4 GB RAM đang chạy để không tạo file `.vmem` ~4.29 GB làm cạn ổ đĩa.
3. **Revert về `pre-freepbx` giữ nguyên nhánh `freepbx-17-installed`**: Khi triển khai mới trên VM có sẵn snapshot `freepbx-17-installed` (đang chạy Apache2 trên cổng `80`), phải revert về snapshot gốc sạch `pre-freepbx` để tạo nhánh song song không xung đột cổng `80` với Nginx.
4. **Dùng `vmrun_start(gui=false)` thay cho `vm_power_set` và xử lý lỗi `ethernet_set_type`**:
   - Dùng `vmrun_start(gui=false)` và `vmrun_stop(hard=false)` thay cho `vm_power_set` (tránh lỗi `406 Not Acceptable` với `vmrest`).
   - Tool `vmware-mcp` `ethernet_set_type` hiện truyền `0` thay vì `ethernet0` gây lỗi `vmcli.exe: Invalid argument: '0'`. Khi cần chuyển loại mạng (`bridged` ↔ `nat`), gọi trực tiếp `G:\VMWARE\vmcli.exe "<VMX_PATH>" Ethernet SetConnectionType ethernet0 <type>` khi VM đang tắt và kiểm chứng lại bằng `ethernet_query`.
5. **Khắc phục mạng Bridged qua Wi-Fi & UDP 53 timeout trên NAT**:
   - Nếu chế độ `bridged` qua Wi-Fi bị AP/router chặn ra gateway/Internet (ping gateway/8.8.8.8 mất gói 100%), chuyển `ethernet0` sang `nat` (`VMnet8` `192.168.113.0/24`).
   - Nếu trong chế độ NAT mà truy vấn DNS UDP cổng `53` bị timeout (`dig @8.8.8.8` timeout trong khi `dig +tcp` và `1.1.1.1:853` hoạt động), bật **DNS-over-TLS** trong `/etc/systemd/resolved.conf.d/dot.conf` ngay ở Phase 0.
6. **Mở rộng LVM `/` trước khi cài Docker & kéo image**: Máy ảo mặc định chỉ cấp `10 GB` cho `ubuntu-lv` (`~6.0 GB` trống) trong khi `ubuntu-vg` còn `~8.2 GB` trống. Bắt buộc chạy `lvextend -l +100%FREE -r /dev/ubuntu-vg/ubuntu-lv` lên `18 GB` (`~14 GB` trống) trước khi cài đặt.
7. **Chạy `apt-get` không tương tác & chờ khóa `unattended-upgrades`**: Ngay sau khi VM boot, `unattended-upgrades` thường giữ `/var/lib/dpkg/lock-frontend`. Luôn truyền `DEBIAN_FRONTEND=noninteractive NEEDRESTART_MODE=a` cùng `-o DPkg::Lock::Timeout=120 -o Acquire::ForceIPv4=true -o Acquire::http::Timeout=15` và `--force-confdef`/`--force-confold`.
8. **Loại bỏ `\r` khi pipe script PowerShell qua `ssh ... bash -s`**: PowerShell trên Windows có thể đính kèm `\r\n` vào cuối chuỗi gây lỗi tên unit systemd (ví dụ `nginx\r`). Luôn pipe qua `tr -d '\r' | bash -s` hoặc dùng `vmrun_script`.
9. **Đổi mật khẩu Orthanc phải đồng bộ 2 nơi**: Vì Nginx chèn sẵn header `Authorization "Basic <BASE64>"` cho `/dicom-web/` và `/wado`, mọi thay đổi mật khẩu user `orthanc` trong `/opt/ohif-orthanc/orthanc/orthanc.json` **bắt buộc** đi kèm tạo lại Base64 bằng `printf '%s'` (không có ký tự xuống dòng) và cập nhật `/etc/nginx/sites-available/ohif-orthanc` + `nginx -t && systemctl reload nginx`.
10. **Kiểm chứng trực quan qua `chrome-devtools` MCP & dọn khóa SSH tạm**: Xác nhận OHIF Study List và Viewer canvas render ảnh thật (WADO-RS `/frames/1` mã `200`, không có `401`/`404`/`502`/CORS), đồng thời dọn sạch khóa SSH tạm và file `/tmp/*.dcm` trước khi chụp snapshot hoàn thiện.

---

## Biến cấu hình (Configurable Variables)

| Biến | Cách lấy / Mặc định | Giá trị kiểm chứng thực tế |
|---|---|---|
| `VMWARE_DIR` | Thư mục cài VMware Workstation | `G:\VMWARE` |
| `VMX_PATH` | Đường dẫn file `.vmx` của máy ảo | `G:\Ubuntu CLI\Ubuntu server 26.04\Ubuntu server 26.04.vmx` |
| `UBUNTU_USER` / `UBUNTU_PASS` | Tài khoản Ubuntu Server | `ubuntu` / `ubuntu` |
| `TARGET_OS` | Hệ điều hành thực tế của VM | `Ubuntu 26.04.1 LTS` (`resolute`) |
| `VM_IP` | Dò động bằng `vmrun_guest_ip` | `192.168.113.131` (NAT `VMnet8`) |
| `SCRATCH_DIR` | Thư mục tạm chứa SSH key | `<Artifact Directory Path>\scratch` |
| `ORTHANC_IMAGE` | Image Orthanc có sẵn plugin DICOMweb | `orthancteam/orthanc:latest` (Orthanc `1.13.1`) |
| `OHIF_IMAGE` | Image OHIF Viewer | `ohif/app:v3.9.2` |
| `ORTHANC_USER` | Tài khoản đăng nhập Orthanc | `orthanc` |
| `ORTHANC_PASS_INIT` | Mật khẩu khởi tạo theo tài liệu/video | `CHANGE_THIS_STRONG_PASSWORD` |
| `ORTHANC_PASS_DEMO` | Mật khẩu rút gọn khi bàn giao demo | `admin` |
| `DICOM_AET` / `DICOM_PORT` | AE Title và cổng DICOM SCP | `ORTHANC` / `4242` |

---

## Phase 0 — Khởi động `vmrest`, Revert `pre-freepbx`, Chuyển NAT (nếu cần), SSH & Mở rộng `/`

### 0.1. Khởi chạy `vmrest.exe` bền vững qua WMI & kiểm tra VM

```powershell
if (-not (Get-Process vmrest -ErrorAction SilentlyContinue)) {
  Invoke-CimMethod -ClassName Win32_Process -MethodName Create -Arguments @{ CommandLine = '"G:\VMWARE\vmrest.exe"' } | Format-List ReturnValue, ProcessId
  Start-Sleep -Seconds 2
}
Get-Process vmrest | Select-Object Id, ProcessName, StartTime
```

Gọi `vmware-mcp`:
1. `vm_list`: xác nhận có `G:\Ubuntu CLI\Ubuntu server 26.04\Ubuntu server 26.04.vmx`.
2. `vmrun_list`: đảm bảo `Total running VMs: 0`.
3. `vmrun_snapshot_revert` (`vm_id="<VMX_PATH>"`, `name="pre-freepbx"`): đưa VM về nền sạch `Ubuntu 26.04.1 LTS` (giữ nguyên nhánh `freepbx-17-installed`).
4. Kiểm tra dung lượng trống ổ `G:` (`Get-PSDrive G`), xác nhận còn `~13–14 GB` trống.

### 0.2. Chuyển sang `nat` (nếu `bridged` qua Wi-Fi không ra được Internet) & khởi động VM

Kiểm tra nhanh trong guest hoặc chuyển trước sang `nat` nếu host đang dùng Wi-Fi campus/doanh nghiệp chặn MAC máy ảo:

```powershell
# Khi VM đang tắt (Total running VMs: 0):
& "G:\VMWARE\vmcli.exe" "G:\Ubuntu CLI\Ubuntu server 26.04\Ubuntu server 26.04.vmx" Ethernet SetConnectionType ethernet0 nat
```

- Gọi `vmware-mcp` `ethernet_query` (`vm_id="<VMX_PATH>"`) → xác nhận `connectionType: nat`.
- Gọi `vmware-mcp` `vmrun_start` (`vm_id="<VMX_PATH>"`, `gui=false`).
- Gọi `vmware-mcp` `vmrun_guest_ip` (`vm_id="<VMX_PATH>"`, `wait=true`) → ghi nhận `<VM_IP>` (ví dụ `192.168.113.131`).

### 0.3. Tạo khóa SSH tạm, nạp qua `vmrun_script` & mở rộng LVM `/`

```powershell
New-Item -ItemType Directory -Force "<SCRATCH_DIR>" | Out-Null
$keyPath = "<SCRATCH_DIR>\vm_key"
if (Test-Path $keyPath) { Remove-Item $keyPath, "$keyPath.pub" -Force }
ssh-keygen -t ed25519 -N '""' -f $keyPath
Get-Content "$keyPath.pub"
```

Gọi `vmware-mcp` `vmrun_script` (`vm_id="<VMX_PATH>"`, `user="ubuntu"`, `password="ubuntu"`, `interpreter="/bin/bash"`):

```bash
PUB="<NỘI DUNG vm_key.pub>"
mkdir -p /home/ubuntu/.ssh && chmod 700 /home/ubuntu/.ssh
grep -qxF "$PUB" /home/ubuntu/.ssh/authorized_keys 2>/dev/null || echo "$PUB" >> /home/ubuntu/.ssh/authorized_keys
chmod 600 /home/ubuntu/.ssh/authorized_keys
echo ubuntu | sudo -S bash -c "mkdir -p /root/.ssh && chmod 700 /root/.ssh && (grep -qxF '$PUB' /root/.ssh/authorized_keys 2>/dev/null || echo '$PUB' >> /root/.ssh/authorized_keys) && chmod 600 /root/.ssh/authorized_keys"
```

Kiểm tra SSH, mở rộng `/` và bật DNS-over-TLS nếu UDP 53 bị timeout:

```powershell
$keyPath = "<SCRATCH_DIR>\vm_key"
$script = @'
set -e
cat /etc/os-release | grep PRETTY_NAME
df -h /
lvextend -l +100%FREE -r /dev/ubuntu-vg/ubuntu-lv || true
df -h /
free -m && nproc

# Kiểm tra DNS UDP; nếu timeout nhưng TCP/853 thông, cấu hình DNS-over-TLS
if ! dig +time=2 +tries=1 +short google.com @192.168.113.2 >/dev/null 2>&1; then
  mkdir -p /etc/systemd/resolved.conf.d
  printf '[Resolve]\nDNS=1.1.1.1#cloudflare-dns.com 8.8.8.8#dns.google\nDNSOverTLS=yes\nDomains=~.\n' > /etc/systemd/resolved.conf.d/dot.conf
  systemctl restart systemd-resolved
  sleep 1
fi
resolvectl query download.docker.com | head -n 5
'@
($script -replace "`r", "") | ssh -i $keyPath -o StrictHostKeyChecking=no -o UserKnownHostsFile=NUL -o BatchMode=yes root@<VM_IP> "tr -d '\r' | bash -s"
```

Kết quả kỳ vọng: `PRETTY_NAME="Ubuntu 26.04.1 LTS"`, `/` tăng từ `9.8G` lên `18G` (`14G` trống), `resolvectl query` phân giải thành công trong `< 300ms`.

---

## Phase 1 — Cập nhật hệ thống, Cài Docker Engine + Compose & Cấu hình UFW

Chạy qua SSH với `NotificationTimeoutSeconds: 300`:

```powershell
$keyPath = "<SCRATCH_DIR>\vm_key"
$script = @'
set -e
export DEBIAN_FRONTEND=noninteractive NEEDRESTART_MODE=a

apt-get -o DPkg::Lock::Timeout=120 -o Acquire::ForceIPv4=true -o Acquire::http::Timeout=15 update
apt-get -o DPkg::Lock::Timeout=120 -o Acquire::ForceIPv4=true upgrade -y -o Dpkg::Options::='--force-confdef' -o Dpkg::Options::='--force-confold'
apt-get -o DPkg::Lock::Timeout=120 -o Acquire::ForceIPv4=true install -y \
  curl wget git vim nano unzip ca-certificates gnupg lsb-release jq dcmtk

install -m 0755 -d /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
chmod a+r /etc/apt/keyrings/docker.asc

echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] \
  https://download.docker.com/linux/ubuntu \
  $(. /etc/os-release && echo "${UBUNTU_CODENAME:-$VERSION_CODENAME}") stable" \
  > /etc/apt/sources.list.d/docker.list

apt-get -o DPkg::Lock::Timeout=120 -o Acquire::ForceIPv4=true -o Acquire::http::Timeout=15 update
apt-get -o DPkg::Lock::Timeout=120 -o Acquire::ForceIPv4=true install -y \
  docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin

systemctl enable --now docker
usermod -aG docker ubuntu

docker --version
docker compose version
docker run --rm hello-world

ufw allow OpenSSH
ufw allow 80/tcp
ufw allow 443/tcp
ufw allow 4242/tcp
ufw allow 8042/tcp
ufw --force enable
ufw status
'@
($script -replace "`r", "") | ssh -i $keyPath -o StrictHostKeyChecking=no -o UserKnownHostsFile=NUL -o BatchMode=yes root@<VM_IP> "tr -d '\r' | bash -s"
```

> **Lưu ý từ kiểm chứng thực tế trên Ubuntu 26.04**:
> - Docker hỗ trợ trực tiếp codename `resolute` (cài `Docker version 29.10.1`, `Docker Compose version v5.8.1`).
> - Gói `dcmtk` cung cấp sẵn `echoscu` và `storescu` để kiểm thử DICOM C-ECHO / C-STORE trên cổng `4242`.
> - Dùng `ufw status` (trên bản UFW `0.36.2` của `resolute`, gộp sai tham số ở một số subcommand có thể trả `ERROR: Invalid syntax`).

---

## Phase 2 — Tạo cấu trúc `/opt/ohif-orthanc` và tệp cấu hình

> **Đối chiếu giữa Tài liệu và Video (`20:15`–`26:23`)**:
> Tài liệu ví dụ bind Orthanc ở `127.0.0.1:8042:8042` rồi dùng SSH tunnel, nhưng trong video giảng viên gặp sự cố gõ `ssh -L` nhầm bên trong server nên đã sửa `docker-compose.yml` thành `"8042:8042"` để truy cập trực tiếp **Orthanc Explorer 2** (`http://<VM_IP>:8042/ui/app/index.html`) từ trình duyệt Windows cho mục đích học tập/demo. *(Khi đưa ra production Internet, đổi lại thành `"127.0.0.1:8042:8042"` và đóng cổng `8042` trên UFW.)*

Chạy qua SSH:

```powershell
$keyPath = "<SCRATCH_DIR>\vm_key"
$script = @'
set -e
mkdir -p /opt/ohif-orthanc/{orthanc,ohif,backup}

cat << 'EOF' > /opt/ohif-orthanc/orthanc/orthanc.json
{
  "Name": "ORTHANC-PACS",
  "StorageDirectory": "/var/lib/orthanc/db",
  "IndexDirectory": "/var/lib/orthanc/db",

  "HttpServerEnabled": true,
  "HttpPort": 8042,
  "RemoteAccessAllowed": true,
  "AuthenticationEnabled": true,
  "RegisteredUsers": {
    "orthanc": "CHANGE_THIS_STRONG_PASSWORD"
  },

  "DicomServerEnabled": true,
  "DicomAet": "ORTHANC",
  "DicomPort": 4242,

  "Plugins": [
    "/usr/share/orthanc/plugins"
  ],

  "DicomWeb": {
    "Enable": true,
    "Root": "/dicom-web/",
    "EnableWado": true,
    "WadoRoot": "/wado"
  }
}
EOF
jq . /opt/ohif-orthanc/orthanc/orthanc.json > /dev/null

cat << 'EOF' > /opt/ohif-orthanc/ohif/app-config.js
window.config = {
  routerBasename: '/',
  showStudyList: true,

  extensions: [],
  modes: [],

  dataSources: [
    {
      namespace:
        '@ohif/extension-default.dataSourcesModule.dicomweb',
      sourceName: 'orthanc',
      configuration: {
        friendlyName: 'Orthanc PACS',
        name: 'ORTHANC',

        qidoRoot: '/dicom-web',
        wadoRoot: '/dicom-web',
        wadoUriRoot: '/wado',

        qidoSupportsIncludeField: false,
        supportsWildcard: true,
        supportsFuzzyMatching: true,

        imageRendering: 'wadors',
        thumbnailRendering: 'wadors',
        enableStudyLazyLoad: true,
        dicomUploadEnabled: false
      }
    }
  ],

  defaultDataSourceName: 'orthanc'
};
EOF

cat << 'EOF' > /opt/ohif-orthanc/docker-compose.yml
services:
  orthanc:
    image: orthancteam/orthanc:latest
    container_name: orthanc
    restart: unless-stopped
    ports:
      - "8042:8042"
      - "4242:4242"
    volumes:
      - ./orthanc/orthanc.json:/etc/orthanc/orthanc.json:ro
      - orthanc-data:/var/lib/orthanc/db
    networks:
      - pacs-network

  ohif:
    image: ohif/app:v3.9.2
    container_name: ohif
    restart: unless-stopped
    ports:
      - "0.0.0.0:3000:80"
    volumes:
      - ./ohif/app-config.js:/usr/share/nginx/html/app-config.js:ro
    networks:
      - pacs-network

volumes:
  orthanc-data:
    name: orthanc-data

networks:
  pacs-network:
    driver: bridge
EOF

chown -R ubuntu:ubuntu /opt/ohif-orthanc
docker compose -f /opt/ohif-orthanc/docker-compose.yml config --quiet && echo "COMPOSE_VALID"
'@
($script -replace "`r", "") | ssh -i $keyPath -o StrictHostKeyChecking=no -o UserKnownHostsFile=NUL -o BatchMode=yes root@<VM_IP> "tr -d '\r' | bash -s"
```

---

## Phase 3 — Kéo Image, Khởi chạy Container & Kiểm chứng Nội bộ

Chạy qua SSH với `NotificationTimeoutSeconds: 300`:

```powershell
$keyPath = "<SCRATCH_DIR>\vm_key"
$script = @'
set -e
cd /opt/ohif-orthanc
docker compose pull
docker compose up -d
sleep 8
docker compose ps
docker logs --tail 60 orthanc | grep -E "DICOMweb|WADO|listening|Orthanc has started"
curl -fsS -u orthanc:CHANGE_THIS_STRONG_PASSWORD http://127.0.0.1:8042/system | jq '{Name, Version, DicomAet, DicomPort, HttpPort}'
curl -fsS -u orthanc:CHANGE_THIS_STRONG_PASSWORD -H "Accept: application/dicom+json" http://127.0.0.1:8042/dicom-web/studies
echo ""
curl -fsSI http://127.0.0.1:3000 | head -n 5
curl -fsS http://127.0.0.1:3000/app-config.js | grep -E "friendlyName|qidoRoot|wadoRoot"
'@
($script -replace "`r", "") | ssh -i $keyPath -o StrictHostKeyChecking=no -o UserKnownHostsFile=NUL -o BatchMode=yes root@<VM_IP> "tr -d '\r' | bash -s"
```

Tiêu chí đạt:
- Cả `orthanc` và `ohif` ở trạng thái `Up`.
- Log `orthanc` có `DICOMweb public root: /dicom-web/`, `URI to the WADO-URI API: /wado`, `DICOM server listening with AET ORTHANC on port: 4242`, `HTTP server listening on port: 8042`, `Orthanc has started`.
- `/system` trả về JSON (`Name: "ORTHANC-PACS"`, `Version: "1.13.1"`, `DicomAet: "ORTHANC"`).
- `http://127.0.0.1:3000` trả `HTTP/1.1 200 OK` và `app-config.js` đúng `Orthanc PACS` / `/dicom-web`.

---

## Phase 4 — Cài đặt & Cấu hình Nginx Reverse Proxy (HTTP Cổng 80)

> **Khắc phục 2 lỗi thường gặp trực tiếp trong video (`25:15`–`27:10`)**:
> 1. Phải xóa `/etc/nginx/sites-enabled/default` và đặt `listen 80 default_server; server_name _;`, nếu không Nginx sẽ hiện trang *"Welcome to nginx!"* khi truy cập bằng IP hoặc khi DHCP đổi IP.
> 2. Dùng `printf '%s'` (tuyệt đối không dùng `echo`, vì `echo` thêm `\n` làm sai chuỗi Base64 và gây lỗi `HTTP 401` popup trên Chrome). Với `orthanc:CHANGE_THIS_STRONG_PASSWORD`, Base64 chuẩn là `b3J0aGFuYzpDSEFOR0VfVEhJU19TVFJPTkdfUEFTU1dPUkQ=`.
> 3. Trên môi trường IP nội bộ VMware LAN không có tên miền công cộng nên giữ HTTP cổng `80` (bỏ qua Certbot/Let's Encrypt của mục 6.4 tài liệu).

Chạy qua SSH:

```powershell
$keyPath = "<SCRATCH_DIR>\vm_key"
$script = @'
set -e
export DEBIAN_FRONTEND=noninteractive NEEDRESTART_MODE=a
apt-get -o DPkg::Lock::Timeout=120 -o Acquire::ForceIPv4=true install -y nginx
systemctl enable --now nginx

B64=$(printf '%s' 'orthanc:CHANGE_THIS_STRONG_PASSWORD' | base64 -w 0)
[ "$B64" = "b3J0aGFuYzpDSEFOR0VfVEhJU19TVFJPTkdfUEFTU1dPUkQ=" ]

cat << 'EOF' > /etc/nginx/sites-available/ohif-orthanc
server {
    listen 80 default_server;
    listen [::]:80 default_server;
    server_name _;

    client_max_body_size 2G;

    # OHIF Viewer
    location / {
        proxy_pass http://127.0.0.1:3000;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }

    # Orthanc DICOMweb (QIDO-RS / WADO-RS / STOW-RS)
    location /dicom-web/ {
        proxy_pass http://127.0.0.1:8042/dicom-web/;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_set_header Authorization "Basic b3J0aGFuYzpDSEFOR0VfVEhJU19TVFJPTkdfUEFTU1dPUkQ=";
        proxy_read_timeout 300s;
    }

    # WADO-URI
    location /wado {
        proxy_pass http://127.0.0.1:8042/wado;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_set_header Authorization "Basic b3J0aGFuYzpDSEFOR0VfVEhJU19TVFJPTkdfUEFTU1dPUkQ=";
    }
}
EOF

chown root:www-data /etc/nginx/sites-available/ohif-orthanc
chmod 640 /etc/nginx/sites-available/ohif-orthanc
rm -f /etc/nginx/sites-enabled/default
ln -sf /etc/nginx/sites-available/ohif-orthanc /etc/nginx/sites-enabled/ohif-orthanc

nginx -t
systemctl reload nginx
systemctl is-active nginx
'@
($script -replace "`r", "") | ssh -i $keyPath -o StrictHostKeyChecking=no -o UserKnownHostsFile=NUL -o BatchMode=yes root@<VM_IP> "tr -d '\r' | bash -s"
```

---

## Phase 5 — Nạp Dữ liệu DICOM Mẫu (Đơn lát + Đa lát cắt) & Kiểm chứng End-to-End

### 5.1. Kiểm thử nhanh DICOM đơn lát, C-ECHO và Volume bền vững

```powershell
$keyPath = "<SCRATCH_DIR>\vm_key"
$script = @'
set -e
curl -fsSL https://raw.githubusercontent.com/pydicom/pydicom/main/src/pydicom/data/test_files/CT_small.dcm -o /tmp/CT_small.dcm
curl -fsSL https://raw.githubusercontent.com/pydicom/pydicom/main/src/pydicom/data/test_files/MR_small.dcm -o /tmp/MR_small.dcm

curl -fsS -u orthanc:CHANGE_THIS_STRONG_PASSWORD -X POST http://127.0.0.1:8042/instances -H "Content-Type: application/dicom" --data-binary @/tmp/CT_small.dcm | jq .
curl -fsS -u orthanc:CHANGE_THIS_STRONG_PASSWORD -X POST http://127.0.0.1:8042/instances -H "Content-Type: application/dicom" --data-binary @/tmp/MR_small.dcm | jq .

# Kiểm tra QIDO-RS qua Nginx (KHÔNG truyền -u)
curl -fsS -H "Accept: application/dicom+json" http://127.0.0.1/dicom-web/studies | jq 'length'

# Kiểm tra cổng & DICOM C-ECHO
ss -lntup | grep -E ':(80|3000|4242|8042)\b'
echoscu -v -aet TEST -aec ORTHANC 127.0.0.1 4242
docker volume inspect orthanc-data | jq '.[0].Mountpoint'
rm -f /tmp/CT_small.dcm /tmp/MR_small.dcm
'@
($script -replace "`r", "") | ssh -i $keyPath -o StrictHostKeyChecking=no -o UserKnownHostsFile=NUL -o BatchMode=yes root@<VM_IP> "tr -d '\r' | bash -s"
```

### 5.2. Nạp bộ hồ sơ bệnh nhân đa lát cắt công khai để phục vụ demo (Stack Scroll / MPR / 3D)

2 file `CT_small.dcm` và `MR_small.dcm` chỉ có 1 lát cắt mỗi ca. Để demo mượt tính năng cuộn lát cắt và MPR/3D, stream trực tiếp 2 bộ hồ sơ chuẩn công khai từ **`OHIF/viewer-testdata`** (không tạo file rác trên host) vào Orthanc qua REST API (`NotificationTimeoutSeconds: 180`):

- **`Juno`** (`OHIF/viewer-testdata/dcm/Juno`): **180 files** (`~29.53 MB`, Study `PETCT` gồm 174 lát CT toàn thân + 2 Topogram + 4 SEG).
- **`MisterMr`** (`OHIF/viewer-testdata/dcm/MisterMr`): **61 files** (`~20.30 MB`, Study `BRAIN SELLA` gồm MRI não 3-Plane/Coronal/Sagittal + 2 SR).

```powershell
@'
import urllib.request, json, time
from concurrent.futures import ThreadPoolExecutor, as_completed

VM_IP = "<VM_IP>"
AUTH = "Basic b3J0aGFuYzpDSEFOR0VfVEhJU19TVFJPTkdfUEFTU1dPUkQ="  # Đổi nếu đã đổi mật khẩu
ORTHANC_URL = f"http://{VM_IP}:8042/instances"

def fetch_json(url):
    req = urllib.request.Request(url, headers={"User-Agent": "Mozilla/5.0"})
    with urllib.request.urlopen(req, timeout=20) as r:
        return json.loads(r.read().decode())

def upload_one(item):
    for attempt in range(3):
        try:
            with urllib.request.urlopen(urllib.request.Request(item["download_url"], headers={"User-Agent": "Mozilla/5.0"}), timeout=30) as r:
                dcm = r.read()
            up_req = urllib.request.Request(
                ORTHANC_URL, data=dcm, method="POST",
                headers={"Authorization": AUTH, "Content-Type": "application/dicom"},
            )
            with urllib.request.urlopen(up_req, timeout=30) as r2:
                res = json.loads(r2.read().decode())
                return (True, item["name"], res.get("ParentStudy"))
        except Exception as e:
            err = str(e)
            time.sleep(1)
    return (False, item["name"], err)

for ds in ["Juno", "MisterMr"]:
    items = [i for i in fetch_json(f"https://api.github.com/repos/OHIF/viewer-testdata/contents/dcm/{ds}") if i["type"] == "file"]
    ok = fail = 0
    studies = set()
    with ThreadPoolExecutor(max_workers=8) as ex:
        for success, name, info in ex.map(upload_one, items):
            if success:
                ok += 1
                studies.add(info)
            else:
                fail += 1
    print(f"DATASET {ds}: total={len(items)} ok={ok} fail={fail} orthanc_studies={sorted(studies)}")
'@ | python -
```

Sau khi chạy xong, kiểm tra lại qua `http://<VM_IP>:8042/statistics`: kỳ vọng **`CountPatients: 4`**, **`CountStudies: 4`**, **`CountSeries: 14`**, **`CountInstances: 243`** (`~49 MB`):

| Bệnh nhân | MRN | Modality | Mô tả | Số ảnh | StudyInstanceUID |
|---|---|---|---|---|---|
| `Juno` | `0000003` | `CT\SEG` | `PETCT` | `180` | `1.3.6.1.4.1.25403.345050719074.3824.20170125113417.1` |
| `MISTER, MR` | `832040` | `MR\SR` | `BRAIN SELLA` | `61` | `1.2.840.113619.2.5.1762583153.215519.978957063.78` |
| `CompressedSamples, CT1` | `1CT1` | `CT` | `e+1` | `1` | `1.3.6.1.4.1.5962.1.2.1.20040119072730.12322` |
| `CompressedSamples, MR1` | `4MR1` | `MR` | — | `1` | `1.3.6.1.4.1.5962.1.2.4.20040826185059.5457` |

### 5.3. Kiểm chứng trên trình duyệt (`chrome-devtools` MCP) & Orthanc UI từ Windows Host

1. Kiểm tra Orthanc Explorer 2 bằng `GET` *(lưu ý: `curl -I` / `HEAD` trên `/ui/app/index.html` trả `404` vì Orthanc Explorer 2 chỉ phục vụ `GET`)*:
   ```powershell
   curl.exe -fsS -u "orthanc:CHANGE_THIS_STRONG_PASSWORD" "http://<VM_IP>:8042/system"
   curl.exe -s -o NUL -w "GET_UI=%{http_code}\n" -u "orthanc:CHANGE_THIS_STRONG_PASSWORD" "http://<VM_IP>:8042/ui/app/index.html"
   ```
2. Dùng `chrome-devtools` MCP (`new_page` / `navigate_page` + `resize_page(1440, 900)` + `list_network_requests` + `take_screenshot` + `read_file`):
   - Mở **`http://<VM_IP>/`**: xác nhận `/dicom-web/studies` trả HTTP `200`, Study List hiển thị đủ `4 Studies` (`Juno`, `MISTER, MR`, `CompressedSamples, CT1`, `CompressedSamples, MR1`), không bị lỗi `401`/`404`/CORS.
     *(Ghi chú: lỗi console `Cannot read properties of undefined (reading 'getRegistrations')` là bình thường khi chạy OHIF qua HTTP thường không phải HTTPS/localhost vì `navigator.serviceWorker` chưa khả dụng.)*
   - Mở **`http://<VM_IP>/viewer?StudyInstanceUIDs=1.3.6.1.4.1.25403.345050719074.3824.20170125113417.1`** (`Juno`): xác nhận `/series`, `/metadata`, `/frames/1` đều trả `200` và ảnh CT hiển thị sắc nét trên canvas.
   - Mở **`http://<VM_IP>/viewer?StudyInstanceUIDs=1.2.840.113619.2.5.1762583153.215519.978957063.78`** (`MISTER, MR`): xác nhận chuỗi `3-PLANE LOC`, `COR T-1`, `SAG T-1` và ảnh MRI não hiển thị rõ nét.

---

## Phase 6 — Dọn khóa SSH tạm, Chụp Snapshot Sạch & Kiểm chứng Reboot

1. **Xóa khóa SSH tạm trên VM & máy host**:

```powershell
$keyPath = "<SCRATCH_DIR>\vm_key"
$pubKey = (Get-Content "$keyPath.pub" -Raw).Trim()
$script = @"
set -e
for f in /root/.ssh/authorized_keys /home/ubuntu/.ssh/authorized_keys; do
  if [ -f "`$f" ]; then
    grep -vxF '$pubKey' "`$f" > "`$f.tmp" || true
    mv "`$f.tmp" "`$f"
    chmod 600 "`$f"
  fi
done
echo "SSH_KEY_CLEANED"
"@
($script -replace "`r", "") | ssh -i $keyPath -o StrictHostKeyChecking=no -o UserKnownHostsFile=NUL -o BatchMode=yes root@<VM_IP> "tr -d '\r' | bash -s"
Remove-Item $keyPath, "$keyPath.pub" -Force
```

2. **Tắt VM sạch → Chụp snapshot → Bật lại & kiểm chứng tồn tại sau reboot**:
   - `vmrun_stop` (`vm_id="<VMX_PATH>"`, `hard=false`) → kiểm tra `vmrun_list` trả `Total running VMs: 0`.
   - Kiểm tra `Get-PSDrive G` còn `> 2 GB` trống.
   - `vmrun_snapshot_take` (`vm_id="<VMX_PATH>"`, `name="ohif-orthanc-installed"` — hoặc `ohif-orthanc-demo-ready` sau khi nạp bộ 4 Studies).
   - `vmrun_snapshot_list(show_tree=true)` xác nhận cây snapshot sạch:
     ```text
     pre-freepbx
     ├── freepbx-17-installed
     └── ohif-orthanc-installed
         └── ohif-orthanc-demo-ready
     ```
   - Bật lại VM (`vmrun_start(gui=false)`), lấy IP (`vmrun_guest_ip(wait=true)`), chờ `~10s` rồi kiểm chứng lại `http://<FINAL_VM_IP>/`, `http://<FINAL_VM_IP>/dicom-web/studies` (4 Studies) và `http://<FINAL_VM_IP>:8042/system`.

---

## Phase 7 — Tự động hóa đổi mật khẩu Admin Orthanc (Đồng bộ Orthanc + Nginx)

Khi người dùng yêu cầu đổi mật khẩu (ví dụ đổi mật khẩu user `orthanc` sang `admin` để tiện demo), thực hiện qua `vmware-mcp` `vmrun_script` (`user="ubuntu"`, `password="ubuntu"`, `interpreter="/bin/bash"`) mà không cần mở khóa SSH mới:

```bash
set -e
NEW_PASS="admin"
B64=$(printf '%s' "orthanc:${NEW_PASS}" | base64 -w 0)

echo ubuntu | sudo -S bash -c "
set -e
jq --arg p '${NEW_PASS}' '.RegisteredUsers.orthanc = \$p' /opt/ohif-orthanc/orthanc/orthanc.json > /opt/ohif-orthanc/orthanc/orthanc.json.tmp
mv /opt/ohif-orthanc/orthanc/orthanc.json.tmp /opt/ohif-orthanc/orthanc/orthanc.json
chown ubuntu:ubuntu /opt/ohif-orthanc/orthanc/orthanc.json
chmod 644 /opt/ohif-orthanc/orthanc/orthanc.json
jq . /opt/ohif-orthanc/orthanc/orthanc.json > /dev/null

cd /opt/ohif-orthanc && docker compose restart orthanc

sed -i -E 's|Authorization \"Basic [^\"]+\"|Authorization \"Basic ${B64}\"|g' /etc/nginx/sites-available/ohif-orthanc
nginx -t
systemctl reload nginx
"
```

**Kiểm chứng bắt buộc sau khi đổi mật khẩu** (từ Windows host):
1. Mật khẩu cũ phải bị từ chối (`401`):
   `curl.exe -s -o NUL -w "%{http_code}" -u "orthanc:CHANGE_THIS_STRONG_PASSWORD" "http://<VM_IP>:8042/system"` → `401`
2. Mật khẩu mới phải hợp lệ (`200`):
   `curl.exe -fsS -u "orthanc:admin" "http://<VM_IP>:8042/system"` → JSON `ORTHANC-PACS`
   `curl.exe -s -o NUL -w "%{http_code}" -u "orthanc:admin" "http://<VM_IP>:8042/ui/app/index.html"` → `200`
3. OHIF qua Nginx vẫn truy cập được không lỗi `401`:
   `curl.exe -fsS -H "Accept: application/dicom+json" "http://<VM_IP>/dicom-web/studies"` → danh sách Studies (`200`), hard-reload `http://<VM_IP>/` trong `chrome-devtools` không hiện hộp thoại đăng nhập.

---

## Phase 8 — Sổ tay Vận hành, Thêm Hồ sơ Bệnh nhân & Kịch bản Demo cho Giảng viên

### 8.1. 3 cách thêm hồ sơ bệnh nhân khi demo

1. **Cách 1 — Upload trực tiếp trên Orthanc Explorer 2 (trực quan nhất)**:
   - Mở `http://<VM_IP>:8042/ui/app/index.html` → đăng nhập (`orthanc` / mật khẩu hiện tại, ví dụ `admin`).
   - Có thể chuyển ngôn ngữ sang **Tiếng Việt** ở góc dưới bên trái.
   - Chọn **Upload (Tải lên)** → kéo thả file `.dcm`, thư mục nhiều lát cắt, hoặc file `.zip` chứa bộ ảnh DICOM.
   - Chuyển sang tab OHIF (`http://<VM_IP>/`) và nhấn **F5** để thấy hồ sơ mới ngay lập tức.
2. **Cách 2 — Tạo nhanh hồ sơ bệnh nhân mới với Tên / Mã BN tùy ý ngay trên Web UI (không cần tải ảnh mới)**:
   - Vào Orthanc Explorer 2 → mở rộng 1 Study có sẵn → bấm biểu tượng **Modify (Chỉnh sửa — hình cây bút)**.
   - Sửa `PatientName` (ví dụ `NGUYEN^VAN^A`, viết hoa không dấu chuẩn DICOM), `PatientID` (`BN2026001`), `StudyDescription` (`CT Demo Bao Ve`).
   - **Bỏ tick** *Keep original UIDs* (để Orthanc cấp UID mới, không ghi đè ca gốc) → bấm **Modify** → qua OHIF bấm **F5**.
3. **Cách 3 — Gửi bằng dòng lệnh (giả lập tích hợp máy chụp Modality)**:
   - Qua HTTP REST API:
     `curl -u orthanc:admin -X POST http://127.0.0.1:8042/instances -H "Content-Type: application/dicom" --data-binary @sample.dcm`
   - Qua giao thức DICOM C-STORE (`dcmtk`):
     `echoscu -v -aet CT_MAY_1 -aec ORTHANC 127.0.0.1 4242`
     `storescu -v -aet CT_MAY_1 -aec ORTHANC 127.0.0.1 4242 sample.dcm`

### 8.2. Thao tác trình diễn trên OHIF Viewer (`http://<VM_IP>/`)

- **Lọc / tìm kiếm hồ sơ**: Lọc theo *Patient Name*, *MRN*, *Modality* (`CT`, `MR`), hoặc *Study Date*.
- **Công cụ chẩn đoán trong Viewer**:
  - **Window / Level**: Điều chỉnh độ sáng/tương phản (cửa sổ phổi, mô mềm, xương) trên ca `Juno`.
  - **Stack Scroll**: Lăn chuột duyệt qua 174 lát CT trong series `CT WB 5.0 B35f` của `Juno` hoặc 26 lát `3-PLANE LOC` của `MISTER, MR`.
  - **Zoom / Pan / Reset** và **Measurements** (*Length*, *Angle*, *Elliptical ROI* đo HU, *Arrow Annotate*).
  - **Layout → MPR / 3D**: Chia khung Axial/Coronal/Sagittal hoặc dựng 3D trên series nhiều lát cắt liên tiếp.
  - **Capture**: Xuất ảnh màn hình lát cắt kèm chú thích đo đạc.

### 8.3. Kịch bản demo 5 phút đề xuất

1. **Kiểm tra hạ tầng (1 phút)**: Trên VM chạy `cd /opt/ohif-orthanc && docker compose ps`, `sudo systemctl is-active nginx`, `sudo ufw status`, `echoscu -v -aet TEST -aec ORTHANC 127.0.0.1 4242`.
2. **Quản trị PACS trên Orthanc (1 phút)**: Đăng nhập `http://<VM_IP>:8042/ui/app/index.html`, xem 4 hồ sơ (243 ảnh), dùng **Modify** (bỏ tick *Keep original UIDs*) hoặc **Upload** tạo thêm 1 bệnh nhân mới theo yêu cầu của thầy.
3. **Xem ảnh trên OHIF (2 phút)**: Mở `http://<VM_IP>/`, F5 hiển thị ca mới; mở `Juno` (`CT WB 5.0 B35f`) hoặc `MISTER, MR` để demo Stack Scroll, Window/Level, đo kích thước và MPR/3D.
4. **Backup & Khôi phục dữ liệu (1 phút)** (theo mục 9 tài liệu gốc):
   ```bash
   cd /opt/ohif-orthanc
   BACKUP_FILE="orthanc-$(date +%Y%m%d-%H%M%S).tar.gz"
   docker compose stop orthanc
   docker run --rm -v orthanc-data:/data:ro -v "$(pwd)/backup:/backup" alpine \
     tar czf "/backup/$BACKUP_FILE" -C /data .
   docker compose start orthanc
   ls -lh /opt/ohif-orthanc/backup/
   ```

---

## Phase 9 — Bảng tổng hợp lỗi thường gặp (Pitfalls) & Điều kiện dừng

| Vấn đề thực tế gặp phải | Nguyên nhân | Cách xử lý chuẩn |
|---|---|---|
| `vmware-mcp` `ethernet_set_type` báo `vmcli.exe: Invalid argument: '0'` | Wrapper `vmware-mcp` truyền index `0` thay vì device label `ethernet0` | Chạy `G:\VMWARE\vmcli.exe "<VMX_PATH>" Ethernet SetConnectionType ethernet0 nat` khi VM đang tắt và kiểm tra lại bằng `ethernet_query` |
| VM ở chế độ `bridged` nhận IP Wi-Fi nhưng ping `8.8.8.8` / gateway mất gói 100% | Wi-Fi campus/doanh nghiệp chặn MAC lạ của VM bridged | Chuyển `ethernet0` sang `nat` (`VMnet8`), giữ dịch vụ `VMware NAT Service` & `VMnetDHCP` chạy |
| Trong NAT, `ping 8.8.8.8` thông nhưng `apt-get` báo `Temporary failure resolving` | Mạng NAT / host chặn hoặc làm rớt gói DNS UDP cổng `53` trong khi TCP/TLS thông | Tạo `/etc/systemd/resolved.conf.d/dot.conf` bật `DNSOverTLS=yes` (`1.1.1.1#cloudflare-dns.com`, `8.8.8.8#dns.google`, `Domains=~.`) và `systemctl restart systemd-resolved` |
| `apt-get` ngay sau khi boot báo `Could not get lock /var/lib/dpkg/lock-frontend` | `unattended-upgrades` đang chạy ngầm sau khi khởi động VM | Thêm `-o DPkg::Lock::Timeout=120 -o Acquire::ForceIPv4=true` vào mọi lệnh `apt-get` |
| `systemctl is-active nginx` báo `Invalid unit name "nginx\r"` | Pipe script PowerShell qua SSH mang ký tự `\r` ở cuối dòng | Luôn lọc bằng `tr -d '\r' \| bash -s` hoặc dùng `vmrun_script` |
| Truy cập IP thấy trang *Welcome to nginx!* thay vì OHIF | Chưa xóa `/etc/nginx/sites-enabled/default` hoặc `server_name` ghi domain/IP cũ | Xóa `sites-enabled/default`, dùng `listen 80 default_server;` và `server_name _;` |
| OHIF bật popup hỏi đăng nhập hoặc lỗi `HTTP 401` khi gọi `/dicom-web/studies` | Quên đồng bộ header `Authorization "Basic ..."` trong Nginx khi đổi mật khẩu Orthanc, hoặc dùng `echo` tạo Base64 dính `\n` | Tạo Base64 bằng `printf '%s' 'orthanc:<PASS>' \| base64 -w 0`, cập nhật cả `/dicom-web/` và `/wado` trong Nginx rồi `nginx -t && systemctl reload nginx` |
| `curl -I http://<VM_IP>:8042/ui/app/index.html` trả về `404` | Orthanc Explorer 2 chỉ hỗ trợ `GET`, không hỗ trợ `HEAD` | Kiểm tra bằng `GET` (`curl -s -o NUL -w "%{http_code}"`) thay cho `-I` |
| Mở OHIF trên HTTP hiện lỗi console `Cannot read properties of undefined (reading 'getRegistrations')` | Chrome tắt `navigator.serviceWorker` trên HTTP không phải localhost | Không ảnh hưởng hiển thị Study List hay Viewer; chỉ biến mất khi bật HTTPS (Certbot) với tên miền thật |
| Không demo được cuộn lát cắt / MPR / 3D với `CT_small.dcm` | `CT_small.dcm` và `MR_small.dcm` chỉ có 1 lát cắt | Nạp thêm bộ đa lát cắt `Juno` (180 ảnh) và `MisterMr` (61 ảnh) từ `OHIF/viewer-testdata` |

**Điều kiện dừng & hỏi người dùng (Escalation Criteria)**:
- `vmrun_snapshot_revert` tới `pre-freepbx` lỗi hoặc `vmrun_guest_ip` không lấy được IP dù đã chuyển sang `nat`.
- Ổ đĩa host `G:` còn trống dưới `2 GB` trước khi kéo Docker image hoặc chụp snapshot.
- Trong chế độ `nat` kể cả sau khi bật `DNSOverTLS=yes` mà vẫn không phân giải được tên miền / không tải được gói từ `download.docker.com` hoặc `archive.ubuntu.com`.
- Container `orthanc` không nạp được plugin DICOMweb hoặc `ohif/app:v3.9.2` không hiển thị ảnh dù `/dicom-web/studies` trả HTTP `200`.

---

## Phụ lục: Checklist bảo mật trước khi đưa ra môi trường Production

- Đổi mật khẩu yếu `admin` / `CHANGE_THIS_STRONG_PASSWORD` trong `/opt/ohif-orthanc/orthanc/orthanc.json` thành mật khẩu mạnh và đồng bộ lại Base64 trong `/etc/nginx/sites-available/ohif-orthanc`.
- Đổi port Orthanc trong `docker-compose.yml` từ `"8042:8042"` thành `"127.0.0.1:8042:8042"`, đóng cổng `8042/tcp` trên UFW và giới hạn cổng `4242/tcp` theo dải IP máy chụp (Modality).
- Trỏ tên miền thật và chạy `sudo apt install -y certbot python3-certbot-nginx && sudo certbot --nginx -d <domain>` để bật HTTPS.
- Nếu cần kết nối máy chụp DICOM vật lý ngoài mạng LAN, cắm Ethernet hoặc dùng Wi-Fi không chặn MAC rồi chuyển lại `ethernet0` từ `nat` sang `bridged`.
