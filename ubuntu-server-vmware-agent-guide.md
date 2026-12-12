# Agent Runbook: Cài đặt `ZacharyZcR/vmware-mcp` & Máy ảo Ubuntu Server 26.04.1 LTS trên VMware Workstation Pro (Windows)

Tài liệu này là hướng dẫn thực thi chuẩn hóa dành cho **AI Agent** trên Windows để:
1. Cài đặt và kiểm chứng MCP server [`ZacharyZcR/vmware-mcp`](https://github.com/ZacharyZcR/vmware-mcp) kèm dịch vụ VMware REST API (`vmrest.exe`).
2. Tạo mới, cài đặt hoàn chỉnh và kiểm chứng máy ảo **Ubuntu Server 26.04.1 LTS** trên **VMware Workstation Pro 17+** theo đúng quy trình trong video hướng dẫn `https://youtu.be/epXKNHUWGaI` (đã kiểm chứng thực tế end-to-end).

---

## Quy tắc bắt buộc dành cho Agent (Agent Execution Rules)

1. **Khảo sát trước khi thao tác**: Luôn xác định đúng thư mục cài đặt VMware (không giả định `C:\Program Files (x86)\VMware\VMware Workstation\`), đường dẫn file ISO, dung lượng trống ổ đĩa và phiên bản Python trước khi chạy lệnh tạo VM hay cài MCP.
2. **Không nhấn phím mù (No blind keystrokes)**: Trong suốt quá trình cài đặt qua console VMware MKS, trước khi gửi phím `Enter` (`` "`n" ``), **bắt buộc** chụp ảnh màn hình bằng `vmcli.exe ... MKS captureScreenshot` và đọc ảnh để xác nhận nút đúng (ví dụ `[ Done ]`, `[ Continue ]`, `[ Reboot Now ]`) đang được tô sáng.
3. **Không cấp phát đĩa cứng cố định (`preallocated`) khi thiếu dung lượng**: Luôn dùng loại đĩa tăng trưởng động chia nhiều tệp `-t 1` (`twoGbMaxExtentSparse`), tuyệt đối không dùng `-t 2` hoặc `-t 3` nếu phân vùng đích trống ít hơn dung lượng ảo + biên an toàn.
4. **Không chờ bằng vòng lặp `sleep` dài trong shell**: Dùng cơ chế hẹn giờ/scheduler của hệ thống (`15s`–`120s`) khi đợi hệ thống boot, test mirror hoặc cài đặt gói cập nhật.
5. **Dừng và báo người dùng khi gặp blocker cứng**: Nếu `ens33` chế độ Bridged qua Wi-Fi không nhận được DHCPv4 sau 30 giây, nếu `vmrest.exe -C` không thể cấu hình tự động, hoặc trình cài đặt Subiquity lỗi nghiêm trọng, hãy dừng lại và hỏi người dùng quyết định (ví dụ chuyển sang NAT hoặc gán IP tĩnh).

---

## Biến cấu hình (Configurable Variables)

Agent tự dò các biến môi trường ở **Phase 0**, hoặc nhận từ yêu cầu người dùng. Bảng dưới đây liệt kê các biến và giá trị tham chiếu đã kiểm chứng:

| Biến | Cách tự dò / Mặc định | Giá trị tham chiếu (đã kiểm chứng) |
|---|---|---|
| `VMWARE_DIR` | Giải mã `.lnk` trong `C:\ProgramData\Microsoft\Windows\Start Menu\Programs\VMware` | `G:\VMWARE` |
| `ISO_PATH` | Đường dẫn từ người dùng cung cấp | `G:\ubuntu-26.04.1-live-server-amd64.iso` |
| `WORKSPACE_DIR` | Thư mục làm việc hiện tại của workspace | `G:\Ubuntu CLI` |
| `MCP_DIR` | `<WORKSPACE_DIR>\vmware-mcp` | `G:\Ubuntu CLI\vmware-mcp` |
| `MCP_CONFIG_PATH` | Đường dẫn cấu hình MCP toàn cục của client (Antigravity) | `C:\Users\nmthu\.gemini\config\mcp_config.json` |
| `VMREST_USER` | Tài khoản REST API `vmrest` | `admin` |
| `VMREST_PASS` | Mật khẩu 8–12 ký tự (hoa + thường + số + ký tự đặc biệt) | `Vmware@2026!` |
| `VMREST_PORT` | Cổng mặc định của `vmrest` | `8697` |
| `VM_NAME` | Tên máy ảo | `Ubuntu server 26.04` |
| `VM_DIR` | `<WORKSPACE_DIR>\<VM_NAME>` | `G:\Ubuntu CLI\Ubuntu server 26.04` |
| `VMX_PATH` | `<VM_DIR>\<VM_NAME>.vmx` | `G:\Ubuntu CLI\Ubuntu server 26.04\Ubuntu server 26.04.vmx` |
| `VMDK_PATH` | `<VM_DIR>\<VM_NAME>.vmdk` | `G:\Ubuntu CLI\Ubuntu server 26.04\Ubuntu server 26.04.vmdk` |
| `DISK_SIZE` | Dung lượng đĩa ảo (Split `-t 1`) | `20GB` |
| `RAM_MB` | RAM cấp cho VM | `4096` |
| `VCPU_COUNT` | Tổng số vCPU | `2` |
| `CORES_PER_SOCKET` | Số core trên mỗi socket (2 processors × 1 core) | `1` |
| `NETWORK_MODE` | Loại mạng (`bridged` theo video) | `bridged` |
| `UBUNTU_NAME` | Your name | `ubuntu` |
| `UBUNTU_HOSTNAME` | Your server's name | `ubuntu` |
| `UBUNTU_USER` | Pick a username | `ubuntu` |
| `UBUNTU_PASS` | Password SSH & sudo | `ubuntu` |

---

## Phase 0 — Khảo sát môi trường (Read-only Discovery)

Chạy một lệnh PowerShell để xác định vị trí cài đặt VMware, kiểm tra ISO, công cụ (`git`, `python`, `ssh`), dung lượng ổ đĩa và card mạng đang kết nối trên host:

```powershell
Write-Output "=== VMWARE START MENU SHORTCUTS ==="
$sh = New-Object -ComObject WScript.Shell
Get-ChildItem "C:\ProgramData\Microsoft\Windows\Start Menu\Programs\VMware" -Recurse -ErrorAction SilentlyContinue | ForEach-Object {
  if ($_.Extension -eq '.lnk') {
    $lnk = $sh.CreateShortcut($_.FullName)
    "$($_.Name) -> $($lnk.TargetPath)"
  }
}

Write-Output "=== VMWARE BINARIES CHECK ==="
# Thay hoặc bổ sung đường dẫn vừa tìm được từ Start Menu ở trên
$candidates = @(
  "G:\VMWARE",
  "C:\Program Files (x86)\VMware\VMware Workstation",
  "C:\Program Files\VMware\VMware Workstation"
)
foreach ($d in $candidates) {
  if (Test-Path "$d\vmrun.exe") {
    Write-Output "FOUND_VMWARE_DIR=$d"
    (Get-Item "$d\vmware.exe").VersionInfo | Select-Object ProductVersion, FileVersion
  }
}

Write-Output "=== ISO & DISK FREE SPACE ==="
Get-Item "G:\ubuntu-26.04.1-live-server-amd64.iso" -ErrorAction SilentlyContinue | Format-List FullName, Length
Get-PSDrive -PSProvider FileSystem | Select-Object Name, @{N='FreeGB';E={[math]::Round($_.Free/1GB,1)}} | Format-Table -AutoSize

Write-Output "=== TOOLS ==="
foreach ($t in @('git','python','py','ssh')) {
  $cmd = Get-Command $t -ErrorAction SilentlyContinue
  if ($cmd) { "$t : $($cmd.Source)" } else { "$t : NOT FOUND" }
}
python --version 2>&1

Write-Output "=== ACTIVE NETWORK ADAPTERS & ROUTES ==="
Get-NetAdapter | Where-Object { $_.Status -eq 'Up' } | Select-Object Name, InterfaceDescription, LinkSpeed | Format-Table -AutoSize
Get-NetIPAddress -AddressFamily IPv4 | Where-Object { $_.IPAddress -notlike '127.*' -and $_.IPAddress -notlike '169.254.*' } | Select-Object InterfaceAlias, IPAddress, PrefixLength | Format-Table -AutoSize
```

**Điều kiện chuyển tiếp**:
- Có đủ `vmrun.exe`, `vmcli.exe`, `vmrest.exe`, `vmware.exe` trong `<VMWARE_DIR>` (VMware Workstation Pro 17+).
- Có `git`, Python `>= 3.10`, OpenSSH `ssh.exe` và file ISO hợp lệ.
- Ổ đĩa chứa `<VM_DIR>` còn trống đủ để cài hệ điều hành (tối thiểu ~10–15 GB trống cho đĩa thin-provisioned 20 GB).

---

## Phase 1 — Cài đặt & Cấu hình `ZacharyZcR/vmware-mcp` + `vmrest`

### 1.1. Clone repository & tạo môi trường ảo Python

```powershell
$ErrorActionPreference = 'Stop'
git clone https://github.com/ZacharyZcR/vmware-mcp.git "G:\Ubuntu CLI\vmware-mcp"
python -m venv "G:\Ubuntu CLI\vmware-mcp\.venv"
& "G:\Ubuntu CLI\vmware-mcp\.venv\Scripts\python.exe" -m pip install --upgrade pip
& "G:\Ubuntu CLI\vmware-mcp\.venv\Scripts\pip.exe" install -e "G:\Ubuntu CLI\vmware-mcp"
```

> **CRITICAL FIX (Ghim phiên bản SDK `mcp`)**:
> `pyproject.toml` của repo ghi `"mcp>=1.0.0"`, khiến `pip` cài `mcp 2.x` (ví dụ `2.3.0`), gây lỗi runtime:
> `AttributeError: 'Server' object has no attribute 'list_tools'`
> **Bắt buộc hạ và ghim `mcp<2.0.0`** trong `.venv`:

```powershell
& "G:\Ubuntu CLI\vmware-mcp\.venv\Scripts\pip.exe" install "mcp>=1.0.0,<2.0.0"
Get-Item "G:\Ubuntu CLI\vmware-mcp\.venv\Scripts\vmware-mcp.exe" | Format-List FullName, Length
```

### 1.2. Cấu hình credential cho `vmrest.exe -C` qua Windows ConPTY

> **Lưu ý quan trọng**: Trên Windows, `vmrest.exe -C` đọc mật khẩu qua Console API (`ReadConsole` / tắt echo), không đọc từ stdin pipe thông thường (`echo ... | vmrest.exe -C` sẽ lặp vô hạn `"Password does not meet complexity requirements"`). Ngoài ra, `CreateProcessW` kèm `CreatePseudoConsole` **bắt buộc phải bật `STARTF_USESTDHANDLES`** trong `STARTUPINFOW.dwFlags` (với `hStd* = None`) để tiến trình con không kế thừa handle stdout của shell cha.
>
> Các prompt chính xác của `vmrest.exe` (1.3.1): `Username:`, `New password:`, `Retype new password:`. Mật khẩu phải dài **8–12 ký tự**, có chữ hoa, chữ thường, số và ký tự đặc biệt.

Lưu script tạm `config_vmrest.py` (ví dụ vào thư mục scratch ngoài repo) và chạy:

```python
import ctypes
from ctypes import wintypes
import re
import threading
import time

kernel32 = ctypes.WinDLL("kernel32", use_last_error=True)

class COORD(ctypes.Structure):
    _fields_ = [("X", wintypes.SHORT), ("Y", wintypes.SHORT)]

class STARTUPINFOW(ctypes.Structure):
    _fields_ = [
        ("cb", wintypes.DWORD),
        ("lpReserved", wintypes.LPWSTR),
        ("lpDesktop", wintypes.LPWSTR),
        ("lpTitle", wintypes.LPWSTR),
        ("dwX", wintypes.DWORD),
        ("dwY", wintypes.DWORD),
        ("dwXSize", wintypes.DWORD),
        ("dwYSize", wintypes.DWORD),
        ("dwXCountChars", wintypes.DWORD),
        ("dwYCountChars", wintypes.DWORD),
        ("dwFillAttribute", wintypes.DWORD),
        ("dwFlags", wintypes.DWORD),
        ("wShowWindow", wintypes.WORD),
        ("cbReserved2", wintypes.WORD),
        ("lpReserved2", ctypes.POINTER(wintypes.BYTE)),
        ("hStdInput", wintypes.HANDLE),
        ("hStdOutput", wintypes.HANDLE),
        ("hStdError", wintypes.HANDLE),
    ]

class STARTUPINFOEXW(ctypes.Structure):
    _fields_ = [
        ("StartupInfo", STARTUPINFOW),
        ("lpAttributeList", ctypes.c_void_p),
    ]

class PROCESS_INFORMATION(ctypes.Structure):
    _fields_ = [
        ("hProcess", wintypes.HANDLE),
        ("hThread", wintypes.HANDLE),
        ("dwProcessId", wintypes.DWORD),
        ("dwThreadId", wintypes.DWORD),
    ]

PROC_THREAD_ATTRIBUTE_PSEUDOCONSOLE = 0x00020016
EXTENDED_STARTUPINFO_PRESENT = 0x00080000
STARTF_USESTDHANDLES = 0x00000100

kernel32.CreatePipe.argtypes = [ctypes.POINTER(wintypes.HANDLE), ctypes.POINTER(wintypes.HANDLE), ctypes.c_void_p, wintypes.DWORD]
kernel32.CreatePipe.restype = wintypes.BOOL
kernel32.CreatePseudoConsole.argtypes = [COORD, wintypes.HANDLE, wintypes.HANDLE, wintypes.DWORD, ctypes.POINTER(ctypes.c_void_p)]
kernel32.CreatePseudoConsole.restype = ctypes.c_long
kernel32.ClosePseudoConsole.argtypes = [ctypes.c_void_p]
kernel32.InitializeProcThreadAttributeList.argtypes = [ctypes.c_void_p, wintypes.DWORD, wintypes.DWORD, ctypes.POINTER(ctypes.c_size_t)]
kernel32.InitializeProcThreadAttributeList.restype = wintypes.BOOL
kernel32.UpdateProcThreadAttribute.argtypes = [ctypes.c_void_p, wintypes.DWORD, ctypes.c_size_t, ctypes.c_void_p, ctypes.c_size_t, ctypes.c_void_p, ctypes.c_void_p]
kernel32.UpdateProcThreadAttribute.restype = wintypes.BOOL
kernel32.DeleteProcThreadAttributeList.argtypes = [ctypes.c_void_p]
kernel32.CreateProcessW.argtypes = [
    wintypes.LPCWSTR, wintypes.LPWSTR, ctypes.c_void_p, ctypes.c_void_p,
    wintypes.BOOL, wintypes.DWORD, ctypes.c_void_p, wintypes.LPCWSTR,
    ctypes.POINTER(STARTUPINFOEXW), ctypes.POINTER(PROCESS_INFORMATION)
]
kernel32.CreateProcessW.restype = wintypes.BOOL
kernel32.ReadFile.argtypes = [wintypes.HANDLE, ctypes.c_void_p, wintypes.DWORD, ctypes.POINTER(wintypes.DWORD), ctypes.c_void_p]
kernel32.ReadFile.restype = wintypes.BOOL
kernel32.WriteFile.argtypes = [wintypes.HANDLE, ctypes.c_void_p, wintypes.DWORD, ctypes.POINTER(wintypes.DWORD), ctypes.c_void_p]
kernel32.WriteFile.restype = wintypes.BOOL
kernel32.WaitForSingleObject.argtypes = [wintypes.HANDLE, wintypes.DWORD]
kernel32.WaitForSingleObject.restype = wintypes.DWORD
kernel32.GetExitCodeProcess.argtypes = [wintypes.HANDLE, ctypes.POINTER(wintypes.DWORD)]
kernel32.GetExitCodeProcess.restype = wintypes.BOOL
kernel32.CloseHandle.argtypes = [wintypes.HANDLE]

def strip_ansi(s: str) -> str:
    return re.sub(r'\x1b\[[0-9;?]*[a-zA-Z]|\x1b\][^\x07]*\x07|\x1b\][^\x1b]*\x1b\\', ' ', s)

def run_conpty(cmd: str, inputs: list[tuple[str, str]]):
    in_r, in_w = wintypes.HANDLE(), wintypes.HANDLE()
    out_r, out_w = wintypes.HANDLE(), wintypes.HANDLE()
    assert kernel32.CreatePipe(ctypes.byref(in_r), ctypes.byref(in_w), None, 0)
    assert kernel32.CreatePipe(ctypes.byref(out_r), ctypes.byref(out_w), None, 0)

    hpc = ctypes.c_void_p()
    hr = kernel32.CreatePseudoConsole(COORD(120, 30), in_r, out_w, 0, ctypes.byref(hpc))
    if hr != 0:
        raise OSError(f"CreatePseudoConsole failed: {hr:#x}")
    kernel32.CloseHandle(in_r)
    kernel32.CloseHandle(out_w)

    attr_size = ctypes.c_size_t(0)
    kernel32.InitializeProcThreadAttributeList(None, 1, 0, ctypes.byref(attr_size))
    attr_buf = ctypes.create_string_buffer(attr_size.value)
    assert kernel32.InitializeProcThreadAttributeList(attr_buf, 1, 0, ctypes.byref(attr_size))
    assert kernel32.UpdateProcThreadAttribute(
        attr_buf, 0, PROC_THREAD_ATTRIBUTE_PSEUDOCONSOLE, hpc, ctypes.sizeof(hpc), None, None
    )

    si = STARTUPINFOEXW()
    si.StartupInfo.cb = ctypes.sizeof(STARTUPINFOEXW)
    si.StartupInfo.dwFlags = STARTF_USESTDHANDLES
    si.lpAttributeList = ctypes.cast(attr_buf, ctypes.c_void_p)
    pi = PROCESS_INFORMATION()

    cmd_buf = ctypes.create_unicode_buffer(cmd)
    if not kernel32.CreateProcessW(
        None, cmd_buf, None, None, False, EXTENDED_STARTUPINFO_PRESENT,
        None, None, ctypes.byref(si), ctypes.byref(pi)
    ):
        raise ctypes.WinError(ctypes.get_last_error())

    collected = bytearray()
    lock = threading.Lock()

    def reader():
        buf = ctypes.create_string_buffer(4096)
        n = wintypes.DWORD(0)
        while kernel32.ReadFile(out_r, buf, 4096, ctypes.byref(n), None) and n.value > 0:
            with lock:
                collected.extend(buf.raw[:n.value])

    t = threading.Thread(target=reader, daemon=True)
    t.start()

    idx = 0
    seen_len = 0
    start = time.time()
    while time.time() - start < 20 and idx < len(inputs):
        with lock:
            text = strip_ansi(collected.decode("utf-8", errors="replace"))
        expect, reply = inputs[idx]
        chunk = text[seen_len:]
        if expect.lower() in chunk.lower():
            seen_len = len(text)
            data = (reply + "\r").encode("utf-8")
            written = wintypes.DWORD(0)
            kernel32.WriteFile(in_w, data, len(data), ctypes.byref(written), None)
            idx += 1
            time.sleep(0.6)
        else:
            time.sleep(0.2)

    kernel32.WaitForSingleObject(pi.hProcess, 10000)
    exit_code = wintypes.DWORD(0)
    kernel32.GetExitCodeProcess(pi.hProcess, ctypes.byref(exit_code))
    kernel32.ClosePseudoConsole(hpc)
    t.join(timeout=2)
    kernel32.DeleteProcThreadAttributeList(attr_buf)
    kernel32.CloseHandle(pi.hProcess)
    kernel32.CloseHandle(pi.hThread)
    kernel32.CloseHandle(in_w)
    kernel32.CloseHandle(out_r)

    print("EXIT_CODE:", exit_code.value)
    print(strip_ansi(collected.decode("utf-8", errors="replace")))

if __name__ == "__main__":
    run_conpty(
        r'"G:\VMWARE\vmrest.exe" -C',
        [
            ("Username", "admin"),
            ("New password", "Vmware@2026!"),
            ("Retype new password", "Vmware@2026!"),
        ],
    )
```

Kết quả kỳ vọng: `EXIT_CODE: 0` và `Credential updated successfully`.

### 1.3. Khởi chạy `vmrest.exe` bền vững qua WMI & kiểm tra REST API

> **Lưu ý Job Object**: Trong nhiều agent runner trên Windows, `Start-Process` chạy từ shell sẽ bị hủy khi lệnh shell kết thúc vì nằm chung Windows Job Object. Hãy dùng WMI `Win32_Process.Create` để `vmrest.exe` chạy tách biệt và tồn tại lâu dài:

```powershell
# Dừng bản cũ nếu có
Get-Process vmrest -ErrorAction SilentlyContinue | Stop-Process -Force -ErrorAction SilentlyContinue

# Khởi chạy tách biệt qua WMI
Invoke-CimMethod -ClassName Win32_Process -MethodName Create -Arguments @{ CommandLine = '"G:\VMWARE\vmrest.exe"' } | Format-List ReturnValue, ProcessId
Start-Sleep -Seconds 2
```

**Kiểm tra trong một lệnh gọi tách biệt** (để chắc chắn `vmrest.exe` vẫn sống và trả HTTP 200):

```powershell
Get-Process vmrest | Select-Object Id, ProcessName, StartTime
$pair = "admin:Vmware@2026!"
$b64 = [Convert]::ToBase64String([Text.Encoding]::ASCII.GetBytes($pair))
Invoke-RestMethod -Uri "http://127.0.0.1:8697/api/vms" -Headers @{
  Authorization = "Basic $b64"
  Accept        = "application/vnd.vmware.vmw.rest-v1+json"
} | ConvertTo-Json -Depth 5
```

### 1.4. Đăng ký vào `mcp_config.json` & Smoke Test stdio MCP

Chỉnh sửa `C:\Users\<USER>\.gemini\config\mcp_config.json`, **giữ nguyên toàn bộ các server đã có** (như `chrome-devtools`), thêm entry `"vmware-mcp"`.

> **Bắt buộc truyền `VMRUN_PATH` và `VMCLI_PATH`** nếu VMware không cài ở `C:\Program Files (x86)\VMware\VMware Workstation\`:

```json
{
  "mcpServers": {
    "vmware-mcp": {
      "command": "G:\\Ubuntu CLI\\vmware-mcp\\.venv\\Scripts\\vmware-mcp.exe",
      "args": [],
      "env": {
        "VMWARE_HOST": "localhost",
        "VMWARE_PORT": "8697",
        "VMWARE_USERNAME": "admin",
        "VMWARE_PASSWORD": "Vmware@2026!",
        "VMRUN_PATH": "G:\\VMWARE\\vmrun.exe",
        "VMCLI_PATH": "G:\\VMWARE\\vmcli.exe"
      }
    }
  }
}
```

Chạy `smoke_mcp.py` để xác nhận giao thức stdio JSON-RPC hoạt động trước khi tiếp tục:

```python
import json, os, subprocess

with open(r"C:\Users\nmthu\.gemini\config\mcp_config.json", "r", encoding="utf-8") as f:
    srv = json.load(f)["mcpServers"]["vmware-mcp"]

env = os.environ.copy()
env.update(srv["env"])
proc = subprocess.Popen(
    [srv["command"], *srv.get("args", [])],
    stdin=subprocess.PIPE, stdout=subprocess.PIPE, stderr=subprocess.PIPE,
    env=env, text=True, encoding="utf-8",
)

def rpc(req_id, method, params=None):
    msg = {"jsonrpc": "2.0", "method": method}
    if req_id is not None:
        msg["id"] = req_id
    if params is not None:
        msg["params"] = params
    proc.stdin.write(json.dumps(msg) + "\n")
    proc.stdin.flush()

def read_resp(expected_id):
    while True:
        line = proc.stdout.readline()
        if not line:
            raise RuntimeError(f"EOF from server; stderr={proc.stderr.read()}")
        data = json.loads(line)
        if data.get("id") == expected_id:
            return data

rpc(1, "initialize", {"protocolVersion": "2024-11-05", "capabilities": {}, "clientInfo": {"name": "smoke-test", "version": "1.0"}})
print("INIT:", read_resp(1)["result"]["serverInfo"])
rpc(None, "notifications/initialized", {})
rpc(2, "tools/list", {})
tools = read_resp(2)["result"]["tools"]
print("TOOL_COUNT:", len(tools))
rpc(3, "tools/call", {"name": "vm_list", "arguments": {}})
print("VM_LIST:", read_resp(3)["result"]["content"][0]["text"])
rpc(4, "tools/call", {"name": "vmrun_list", "arguments": {}})
print("VMRUN_LIST:", read_resp(4)["result"]["content"][0]["text"])
proc.stdin.close()
proc.wait(timeout=5)
```

Kết quả kỳ vọng: `INIT: {'name': 'vmware-mcp', 'version': '1.30.0'}`, `TOOL_COUNT: 130`, `vm_list` trả JSON danh sách VM, `vmrun_list` trả `Total running VMs: ...`.

---

## Phase 2 — Tạo máy ảo Ubuntu Server 26.04.1 LTS (VMware Workstation Pro 17.x)

Các thông số phần cứng khớp 100% với video hướng dẫn:
- **Compatibility**: Workstation 17.x (`virtualHW.version = "21"`)
- **Firmware**: Legacy BIOS (không đặt `firmware = "efi"` — video cài `/boot` ext4 + LVM `/` không dùng phân vùng EFI)
- **CPU**: 2 processors × 1 core/processor (`numvcpus = "2"`, `cpuid.coresPerSocket = "1"`)
- **RAM**: `4096 MB`
- **Hard Disk**: `20 GB`, SCSI (`lsilogic`), Split growable (`-t 1` = `twoGbMaxExtentSparse`)
- **CD/DVD (SATA)**: trỏ tới `G:\ubuntu-26.04.1-live-server-amd64.iso`
- **Network Adapter**: `Bridged (Automatic)`, Intel `e1000` (tạo giao diện `ens33` trong Ubuntu), bật `Replicate physical network connection state` (`ethernet0.linkStatePropagation.enable = "TRUE"`)

### 2.1. Tạo vỏ VM và đĩa ảo 20 GB Split SCSI

```powershell
$ErrorActionPreference = 'Stop'
$vmDir = "G:\Ubuntu CLI\Ubuntu server 26.04"
$vmdk  = "$vmDir\Ubuntu server 26.04.vmdk"

New-Item -ItemType Directory -Force $vmDir | Out-Null
& "G:\VMWARE\vmcli.exe" VM Create -n "Ubuntu server 26.04" -d $vmDir -c ubuntu-64

# Kiểm tra không bị lồng thư mục kép; nếu cần thay thế đĩa mặc định bằng đĩa 20GB Split SCSI (-t 1):
Remove-Item "$vmDir\Ubuntu server 26.04*.vmdk" -Force -ErrorAction SilentlyContinue
& "G:\VMWARE\vmcli.exe" Disk Create -f $vmdk -a lsilogic -s 20GB -t 1
# Dự phòng nếu Disk Create lỗi:
# & "G:\VMWARE\vmware-vdiskmanager.exe" -c -s 20GB -a lsilogic -t 1 $vmdk
```

### 2.2. Ghi tệp `.vmx` chuẩn hóa

> **Lưu ý**: `vmcli VM Create` mặc định ghi `memory.maxsize = "880"` và chưa gắn đĩa, mạng hay CD/DVD. Phải thay bằng cấu hình chuẩn dưới đây (loại bỏ `memory.maxsize = "880"` để không giới hạn RAM ở 880 MB):

```ini
.encoding = "windows-1252"
config.version = "8"
virtualHW.version = "21"
virtualHW.productCompatibility = "hosted"
displayName = "Ubuntu server 26.04"
guestOS = "ubuntu-64"
numvcpus = "2"
cpuid.coresPerSocket = "1"
memsize = "4096"
nvram = "Ubuntu server 26.04.nvram"
extendedConfigFile = "Ubuntu server 26.04.vmxf"
vmxstats.filename = "Ubuntu server 26.04.scoreboard"
svga.present = "TRUE"
mks.enable3d = "TRUE"
pciBridge0.present = "TRUE"
pciBridge4.present = "TRUE"
pciBridge4.virtualDev = "pcieRootPort"
pciBridge4.functions = "8"
pciBridge5.present = "TRUE"
pciBridge5.virtualDev = "pcieRootPort"
pciBridge5.functions = "8"
pciBridge6.present = "TRUE"
pciBridge6.virtualDev = "pcieRootPort"
pciBridge6.functions = "8"
pciBridge7.present = "TRUE"
pciBridge7.virtualDev = "pcieRootPort"
pciBridge7.functions = "8"
vmci0.present = "TRUE"
hpet0.present = "TRUE"
powerType.powerOff = "soft"
powerType.powerOn = "soft"
powerType.suspend = "soft"
powerType.reset = "soft"
scsi0.present = "TRUE"
scsi0.virtualDev = "lsilogic"
scsi0:0.present = "TRUE"
scsi0:0.fileName = "Ubuntu server 26.04.vmdk"
sata0.present = "TRUE"
sata0:0.present = "TRUE"
sata0:0.deviceType = "cdrom-image"
sata0:0.fileName = "G:\ubuntu-26.04.1-live-server-amd64.iso"
sata0:0.startConnected = "TRUE"
ethernet0.present = "TRUE"
ethernet0.connectionType = "bridged"
ethernet0.virtualDev = "e1000"
ethernet0.addressType = "generated"
ethernet0.startConnected = "TRUE"
ethernet0.linkStatePropagation.enable = "TRUE"
usb.present = "TRUE"
ehci.present = "TRUE"
msg.autoAnswer = "TRUE"
```

### 2.3. Kiểm tra lại cấu hình qua `vmcli`

```powershell
$vmx = "G:\Ubuntu CLI\Ubuntu server 26.04\Ubuntu server 26.04.vmx"
& "G:\VMWARE\vmcli.exe" $vmx Chipset query
& "G:\VMWARE\vmcli.exe" $vmx Disk query
& "G:\VMWARE\vmcli.exe" $vmx Ethernet query
```

Xác nhận `memorySize: 4096`, `vcpuCount: 2`, `vcpuCoresPerSocket: 1`, `cdroms` trỏ tới ISO, `disks` trỏ tới `scsi0:0`, `connectionType: bridged`, `virtualDev: e1000`, `linkStatePropagationEnable: true`.

---

## Phase 3 — Boot & Cài đặt Ubuntu Server 26.04.1 LTS qua MKS Console

### 3.1. Cơ chế điều khiển MKS Console đã kiểm chứng (Workstation 17.6.1)

- **Khởi động VM qua WMI** để không bị treo pipe PowerShell và tránh Job Object tự tắt VM:
  ```powershell
  $vmx = "G:\Ubuntu CLI\Ubuntu server 26.04\Ubuntu server 26.04.vmx"
  Invoke-CimMethod -ClassName Win32_Process -MethodName Create -Arguments @{
    CommandLine = "`"G:\VMWARE\vmrun.exe`" -T ws start `"$vmx`" gui"
  }
  ```
- **Chụp màn hình console** (tham số vị trí, **không** dùng `-o`):
  ```powershell
  & "G:\VMWARE\vmcli.exe" $vmx MKS captureScreenshot "C:\path\to\vm_screen.png"
  ```
- **Gửi phím bằng `sendKeySequence`** (tham số vị trí, **không** dùng `-s`):
  - Phím Enter: `` "`n" ``
  - Phím Tab: `` "`t" ``
  - Phím Space (tick checkbox): `" "`
  - Chuỗi văn bản + Tab gộp chung trong 1 lần gọi (giúp chạy nhanh trong ~2.5s): `` "ubuntu`tubuntu`tubuntu`tubuntu`tubuntu`t" ``
  - **Cảnh báo**: Không dùng `MKS sendKeyEvent <hidcode> 0` — kiểm chứng thực tế trên Workstation 17.6.1 cho thấy Subiquity không nhận phím từ `sendKeyEvent` với modifier `0`, trong khi `sendKeySequence` hoạt động 100%.

### 3.2. Trình tự từng màn hình Subiquity (luôn `captureScreenshot` + đọc ảnh trước mỗi bước)

1. **GRUB (`Try or Install Ubuntu Server`)**: Chờ ~10s sau khi bật VM, gửi `` "`n" `` (hoặc chờ tự boot sau 30s), sau đó đợi ~45–65s (qua giai đoạn `waiting for cloud-init...`) tới màn hình **Welcome**.
2. **Welcome (Language)**: `[ English ]` được tô xanh sẵn -> gửi `` "`n" ``.
   *(Nếu hiện prompt `Installer update available`, chọn `Continue without updating` -> `` "`n" ``).*
3. **Keyboard configuration**: Xác nhận `Layout: English (US)`, `Variant: English (US)`, `[ Done ]` tô xanh -> gửi `` "`n" ``.
4. **Choose the type of installation**: Xác nhận `(X) Ubuntu Server` (không chọn `minimized`), `[ ] Search for third-party drivers` bỏ chọn, `[ Done ]` tô xanh -> gửi `` "`n" ``.
5. **Network configuration**: Đợi ~5s, chụp ảnh xác nhận `ens33` (`82545EM Gigabit Ethernet Controller`) đã nhận được địa chỉ **IPv4 DHCP (`DHCPv4`)**, ghi lại IP này (ví dụ `10.229.146.82/16`). Khi `[ Done ]` tô xanh -> gửi `` "`n" ``.
   *(Nếu sau 30s không có IPv4 DHCPv4 -> dừng và báo người dùng).*
6. **Proxy configuration**: Để trống `Proxy address:`, xác nhận `[ Done ]` tô xanh -> gửi `` "`n" ``.
7. **Ubuntu archive mirror configuration**: Đợi ~10s tới khi hiện dòng **`This mirror location passed tests.`** (mặc định `http://vn.archive.ubuntu.com/ubuntu/`), `[ Done ]` tô xanh -> gửi `` "`n" ``.
8. **Guided storage configuration**:
   - Xác nhận `(X) Use an entire disk` (`/dev/sda local disk 20.000G`), `[X] Set up this disk as an LVM group`, `[ ] Encrypt the LVM group with LUKS` bỏ chọn.
   - Nhấn `Tab` (`` "`t`t`t`t" `` từ dropdown `/dev/sda`, hoặc đếm theo ảnh) cho tới khi `[ Done ]` tô xanh -> gửi `` "`n" ``.
9. **Storage configuration (Summary)**: Xác nhận `/` (`10.000G` `new ext4` trên `ubuntu-lv`), `/boot` (`1.771G` `new ext4`), `partition 1 BIOS grub spacer`, `[ Done ]` tô xanh -> gửi `` "`n" ``.
10. **Confirm destructive action (Popup)**: Gửi 1 `Tab` (`` "`t" ``) để chuyển từ `[ No ]` sang **`[ Continue ]` (tô đỏ)** -> chụp ảnh xác nhận -> gửi `` "`n" ``.
11. **Profile configuration**:
    - Con trỏ mặc định nằm ở `Your name:`. Gửi chuỗi:
      ```powershell
      & "G:\VMWARE\vmcli.exe" $vmx MKS sendKeySequence "ubuntu`tubuntu`tubuntu`tubuntu`tubuntu`t"
      ```
    - Chụp ảnh xác nhận cả 5 trường (`Your name`, `Your servers name`, `Pick a username` = `ubuntu`; 2 ô mật khẩu đều hiện 6 dấu `*`; không có cảnh báo lệch mật khẩu; `[ Done ]` tô xanh) -> gửi `` "`n" ``.
12. **Upgrade to Ubuntu Pro**: Xác nhận `(X) Skip for now` và `[ Continue ]` tô xanh -> gửi `` "`n" ``.
13. **SSH configuration**:
    - Con trỏ đang nằm trên `[_] Install OpenSSH server`. Gửi Space + 3 Tab (`` " `t`t`t" ``):
      - Lưu ý: Khi tích `[X] Install OpenSSH server`, ô `[X] Allow password authentication over SSH` tự động được tích sẵn và không thể focus khi chưa import key, vì vậy thứ tự Tab là: `Install OpenSSH server` -> `Import SSH key` -> `Done` -> `Back`.
      - Chụp ảnh kiểm tra: nếu focus bị lố sang `[ Back ]`, gửi thêm `` "`t`t`t`t" `` để quay vòng đúng vào `[ Done ]` (tô xanh).
    - Khi thấy cả `[X] Install OpenSSH server`, `[X] Allow password authentication over SSH` và `[ Done ]` tô xanh -> gửi `` "`n" ``.
14. **Featured server snaps**: Để trống toàn bộ danh sách (không chọn snap nào). Gửi 1 `Tab` (`` "`t" ``) để thoát khỏi listbox xuống `[ Done ]` (tô xanh) -> chụp ảnh xác nhận -> gửi `` "`n" ``.
15. **Installing system & Updating system**:
    - Dùng timer `90s`–`120s` kiểm tra ảnh định kỳ tới khi tiêu đề chuyển sang **`Installation complete!`** và phía dưới xuất hiện nút **`[ Reboot Now ]`** (đợi cập nhật bảo mật cài xong hẳn).
    - Gửi `Tab` (`` "`t" ``) tới khi `[ Reboot Now ]` tô xanh (lưu ý nút phía trên là `[ View full log ]`, nhớ xem ảnh để không nhấn nhầm) -> gửi `` "`n" ``.
16. **Nhắc tháo đĩa cài đặt**: Đợi ~15s và chụp ảnh; nếu thấy dòng `Please remove the installation medium, then press ENTER:`, gửi `` "`n" ``.

---

## Phase 4 — Tháo ISO & Khởi động sạch từ ổ đĩa ảo

Khớp với thao tác ở phút `24:35–25:28` trong video:

1. Đợi ~30s sau khi nhấn Enter tháo đĩa, chụp ảnh xác nhận máy ảo đã boot tới màn hình `Ubuntu 26.04.1 LTS ubuntu tty1` / `ubuntu login:`.
2. Tắt máy ảo an toàn (vì `open-vm-tools` đã hoạt động sẵn, `vmrun stop ... soft` chạy sạch):
   ```powershell
   $vmx = "G:\Ubuntu CLI\Ubuntu server 26.04\Ubuntu server 26.04.vmx"
   & "G:\VMWARE\vmrun.exe" -T ws stop $vmx soft
   & "G:\VMWARE\vmrun.exe" list   # Phải trả: Total running VMs: 0
   ```
   *(Nếu `stop soft` báo lỗi VMware Tools chưa sẵn sàng, đăng nhập qua `sendKeySequence` với `ubuntu`/`ubuntu` rồi chạy `echo ubuntu | sudo -S poweroff`)*.
3. Xóa hoàn toàn 4 dòng thiết bị CD/DVD `sata0:0.*` khỏi tệp `.vmx`:
   - `sata0:0.present = "TRUE"`
   - `sata0:0.deviceType = "cdrom-image"`
   - `sata0:0.fileName = "G:\ubuntu-26.04.1-live-server-amd64.iso"`
   - `sata0:0.startConnected = "TRUE"`
4. Kiểm tra lại bằng `vmcli` và bật lại máy ảo qua WMI:
   ```powershell
   & "G:\VMWARE\vmcli.exe" $vmx Disk query   # Xác nhận cdroms: []
   Invoke-CimMethod -ClassName Win32_Process -MethodName Create -Arguments @{
     CommandLine = "`"G:\VMWARE\vmrun.exe`" -T ws start `"$vmx`" gui"
   }
   ```
5. Đợi ~30s, chụp ảnh console xác nhận Ubuntu boot thẳng từ ổ đĩa ảo lên `ubuntu login:` không còn ISO.

---

## Phase 5 — Kiểm chứng End-to-End (Guest IP, SSH, `vmware-mcp`)

### 5.1. Lấy IP máy ảo

```powershell
$vmx = "G:\Ubuntu CLI\Ubuntu server 26.04\Ubuntu server 26.04.vmx"
& "G:\VMWARE\vmrun.exe" -T ws getGuestIPAddress $vmx
```

### 5.2. Kiểm chứng SSH từ Windows Host (dùng ConPTY cấp mật khẩu tự động)

Dùng hàm `run_conpty` (tương tự Phase 1.2) để chạy `C:\WINDOWS\System32\OpenSSH\ssh.exe` tới `ubuntu@<VM_IP>`, chờ prompt `password:` và gửi `ubuntu\r`:

```powershell
# Lệnh kiểm tra từ xa chạy bên trong SSH:
# cat /etc/os-release; echo ===IP===; ip -4 addr show ens33; echo ===LSBLK===; lsblk; echo ===CPU_RAM===; nproc; free -m; echo ===SSH===; systemctl is-active ssh
```

Các tiêu chí bắt buộc đạt:
- `SSH_EXIT: 0`
- `PRETTY_NAME="Ubuntu 26.04.1 LTS"`
- `ens33` có IPv4 hợp lệ cùng dải mạng Bridged của host
- `lsblk`: `sda` 20G gồm `sda1` (1M BIOS boot), `sda2` (~1.8G `/boot` ext4), `sda3` -> `ubuntu--vg-ubuntu--lv` (10G `/` ext4)
- `nproc`: `2`
- `free -m`: ~3.4–4 GB RAM (`memsize = "4096"`)
- `systemctl is-active ssh`: `active`

### 5.3. Kiểm chứng lại `vmware-mcp` thấy máy ảo đang chạy

Chạy lại `smoke_mcp.py` ở Phase 1.4 và xác nhận:
- `vm_list` chứa đường dẫn `G:\Ubuntu CLI\Ubuntu server 26.04\Ubuntu server 26.04.vmx`.
- `vmrun_list` trả về `Total running VMs: 1` với đúng đường dẫn `.vmx` của máy ảo mới.

---

## Phase 6 — Bảng tổng hợp lỗi thường gặp (Pitfalls) & Điều kiện dừng

| Vấn đề thực tế gặp phải | Nguyên nhân | Cách xử lý chuẩn |
|---|---|---|
| `vmware-mcp` crash `AttributeError: 'Server' object has no attribute 'list_tools'` | `mcp>=1.0.0` kéo `mcp 2.3.0` (SDK v2 thay đổi API) | Ghim `"mcp>=1.0.0,<2.0.0"` (`mcp-1.30.0`) trong `.venv` |
| `vmrest.exe -C` lặp vô hạn báo lỗi độ phức tạp mật khẩu khi pipe stdin | `vmrest.exe -C` dùng Console API để đọc mật khẩu | Chạy qua Windows ConPTY (`CreatePseudoConsole` + `STARTF_USESTDHANDLES`), mật khẩu 8–12 ký tự |
| `Start-Process vmrest.exe` bị tắt khi lệnh kết thúc; `vmrun start` làm treo lệnh PowerShell | Job Object của shell kết thúc tiến trình con, hoặc `2>&1` giữ stdout pipe mở | Khởi chạy `vmrest.exe` và `vmrun start ... gui` qua WMI `Win32_Process.Create` |
| Đường dẫn `vmrun.exe` / `vmcli.exe` mặc định không tồn tại | VMware cài ở thư mục tùy chỉnh (vd `G:\VMWARE`) | Truyền tường minh `VMRUN_PATH` và `VMCLI_PATH` trong `mcp_config.json` |
| Lỗi `vmcli.py` (upstream) truyền `-o` / `-s` cho `MKS captureScreenshot` / `sendKeySequence` | Workstation 17.6.1 `vmcli.exe` dùng tham số vị trí không cờ | Khi tự động hóa trực tiếp, gọi `vmcli.exe <vmx> MKS captureScreenshot <file>` và `sendKeySequence <seq>` không kèm `-o`/`-s` |
| `MKS sendKeyEvent 0x28 0` / `0x51 0` không di chuyển menu Subiquity | Subiquity bỏ qua key event đơn lẻ thiếu key-up / sai bảng mã | Dùng `vmcli.exe <vmx> MKS sendKeySequence` (`` "`n" ``, `` "`t" ``, `" "`, text) |
| RAM máy ảo bị giới hạn ở 880 MB dù đã ghi `memsize = "4096"` | `vmcli VM Create` tự thêm `memory.maxsize = "880"` | Xóa dòng `memory.maxsize` khỏi `.vmx` |
| Sai số lần nhấn `Tab` ở màn hình SSH configuration | `Allow password authentication over SSH` không focus được khi chưa import key | Luôn chụp màn hình kiểm tra nút đang sáng trước khi gửi `` "`n" `` |
| Đĩa `G:` hết dung lượng khi tạo đĩa 20 GB | Dùng `-t 2` / `-t 3` (preallocated) | Bắt buộc dùng `-t 1` (`twoGbMaxExtentSparse`) |

**Điều kiện dừng & hỏi người dùng (Escalation Criteria)**:
- Card mạng `ens33` chế độ Bridged qua Wi-Fi không nhận DHCPv4 (do AP/router chặn MAC máy ảo) hoặc mirror `apt` không truy cập được sau 30 giây.
- `vmrest.exe -C` không nhận input dù đã dùng ConPTY (nhờ người dùng nhập tay một lần).
- Lỗi đọc file ISO hoặc crash Subiquity trong lúc chia đĩa / cài kernel.
