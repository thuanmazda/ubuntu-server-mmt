# Ubuntu Server MMT

Tài liệu hướng dẫn (agent guides) triển khai các dịch vụ mạng/y tế trên Ubuntu Server 26.04 chạy trong VMware Workstation.

## Nội dung

| File | Mô tả |
|------|-------|
| [ubuntu-server-vmware-agent-guide.md](ubuntu-server-vmware-agent-guide.md) | Cài đặt & quản lý Ubuntu Server trên VMware |
| [freepbx-17-asterisk-22-ubuntu-agent-guide.md](freepbx-17-asterisk-22-ubuntu-agent-guide.md) | Triển khai FreePBX 17 + Asterisk 22 (VoIP) |
| [ohif-orthanc-ubuntu-agent-guide.md](ohif-orthanc-ubuntu-agent-guide.md) | Triển khai OHIF Viewer + Orthanc (PACS/DICOM) |
| `Ubuntu server 26.04/*.vmx, *.vmxf, *.vmsd` | File cấu hình máy ảo VMware |

## Ghi chú

- Thư mục `vm-backup/` chứa ổ đĩa ảo (`.vmdk`), snapshot (`.vmsn`) và `.nvram` đã nén gzip và chia nhỏ ≤90 MB/phần (`<tên>.gz.partNNN`) để vượt giới hạn 100 MB/file của GitHub.
- RAM snapshot (`.vmem`, 8 GB) và log **không** được upload.
- Công cụ điều khiển VMware qua MCP: https://github.com/ZacharyZcR/vmware-mcp (không bao gồm trong repo này).

## Khôi phục máy ảo

Trên Linux/Git Bash (nối các phần rồi giải nén):


```bash
cat "vm-backup/Ubuntu server 26.04-s001.vmdk.gz.part"* | gunzip > "Ubuntu server 26.04/Ubuntu server 26.04-s001.vmdk"
```

Lặp lại cho từng tên file trong `vm-backup/`, đặt kết quả cùng thư mục với file `.vmx`.

