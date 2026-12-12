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

- Ổ đĩa ảo (`.vmdk`), RAM snapshot (`.vmem`), log... (~24 GB) **không** đưa lên repo vì vượt giới hạn GitHub.
- Công cụ điều khiển VMware qua MCP: https://github.com/ZacharyZcR/vmware-mcp (không bao gồm trong repo này).
