# PentestAgent - Client/Server Architecture

Hệ thống PentestAgent được chia thành 2 phần:
- **pentest_agent_client.py**: MCP client chạy trên Windows
- **pentest_agent_server.py**: Flask API server chạy trên Kali VM

## 🛠️ Tools hỗ trợ

### PentestAgent Server Tools (Kali VM)
- **nmap**: Network scanning
- **sqlmap**: SQL injection testing
- **nuclei**: Vulnerability scanner
- **nikto**: Web server scanner
- **metasploit**: Exploitation framework
- **gobuster**: Directory brute forcing
- **dirsearch**: Web path scanner

### Docker Services (Direct API)
- **nessus**: Vulnerability scanning (Docker)
- **acunetix**: Web application scanning (Docker)

## 📦 Cài đặt

### Trên Kali VM (Server)

```bash
# Cài đặt dependencies
pip3 install -r requirements.txt

# Chạy server
python3 pentest_agent_server.py
```

Server sẽ chạy trên `0.0.0.0:8888` (mặc định)

### Trên Windows (Client)

```bash
# Cài đặt dependencies
pip install -r requirements.txt

# Chạy MCP client
python pentest_agent_client.py
```

## ⚙️ Cấu hình

### Environment Variables

**Server (Kali VM):**
- `PENTEST_AGENT_PORT`: Port cho server (mặc định: 8888)
- `PENTEST_AGENT_HOST`: Host để bind (mặc định: 0.0.0.0)

**Client (Windows):**
- `PENTEST_AGENT_SERVER`: URL của server (mặc định: http://192.168.33.129:8888)
- `PENTEST_AGENT_TIMEOUT`: Timeout cho requests (mặc định: 600 giây)
- `NESSUS_URL`: Nessus server URL (mặc định: https://localhost:8834)
- `NESSUS_ACCESS_KEY`: Nessus API access key
- `NESSUS_SECRET_KEY`: Nessus API secret key
- `ACUNETIX_BASE_URL`: Acunetix API base URL (mặc định: https://localhost:13443/api/v1)
- `ACUNETIX_API_KEY`: Acunetix API key

### Ví dụ cấu hình

```bash
# Trên Windows, set environment variable
set PENTEST_AGENT_SERVER=http://192.168.1.100:8888
```

## 🚀 Sử dụng

### 1. Khởi động Server trên Kali VM

```bash
cd ANOTHER
python3 pentest_agent_server.py
```

Server sẽ hiển thị:
```
╔══════════════════════════════════════════════════════════════╗
║         🔥 PentestAgent Server - Kali VM Edition 🔥        ║
╠══════════════════════════════════════════════════════════════╣
║  Tools: nmap, sqlmap, nuclei, nikto, metasploit, gobuster, ║
║          dirsearch                                           ║
║  Server: 0.0.0.0:8888                                       ║
╚══════════════════════════════════════════════════════════════╝
```

### 2. Khởi động Client trên Windows

Thêm vào file `mcp.json`:

```json
{
  "mcpServers": {
    "pentest-agent": {
      "command": "python",
      "args": [
        "C:\\path\\to\\ANOTHER\\pentest_agent_client.py"
      ],
      "description": "PentestAgent Client - Security Tools",
      "timeout": 600,
      "disabled": false,
      "env": {
        "PENTEST_AGENT_SERVER": "http://192.168.33.129:8888",
        "NESSUS_URL": "https://localhost:8834",
        "NESSUS_ACCESS_KEY": "your-nessus-access-key",
        "NESSUS_SECRET_KEY": "your-nessus-secret-key",
        "ACUNETIX_BASE_URL": "https://localhost:13443/api/v1",
        "ACUNETIX_API_KEY": "your-acunetix-api-key"
      }
    }
  }
}
```

### 3. Sử dụng các tools qua MCP

#### Nmap Scan
```
nmap_scan(target="192.168.22.0/24", scan_type="default", ports="")
```

#### SQLMap Scan
```
sqlmap_scan(url="http://target.com/login.php", data="user=admin&pass=test", method="POST")
```

#### Nuclei Scan
```
nuclei_scan(target="http://target.com", severity="critical,high")
```

#### Nikto Scan
```
nikto_scan(target="http://target.com")
```

#### Metasploit
```
metasploit_execute(module="exploit/windows/smb/ms17_010_eternalblue", options='{"RHOSTS":"192.168.1.100"}')
```

#### Gobuster
```
gobuster_scan(url="http://target.com", mode="dir", wordlist="/usr/share/wordlists/dirb/common.txt")
```

#### Dirsearch
```
dirsearch_scan(url="http://target.com", extensions="php,html,js")
```

#### Nessus
```
# List scans
list_nessus_scans()

# Create scan
create_nessus_scan(name="Network Scan", targets="192.168.1.0/24")

# Launch scan
launch_nessus_scan(scan_id="123")

# Get scan status
get_nessus_scan_status(scan_id="123")

# Get scan details
get_nessus_scan_details(scan_id="123")

# Stop scan
stop_nessus_scan(scan_id="123")

# Health check
nessus_health_check()
```

#### Acunetix
```
# List targets
acunetix_list_targets(limit=100)

# Add target
acunetix_add_target(address="https://example.com", description="Test target")

# List scan profiles
acunetix_list_scan_profiles()

# Create scan
acunetix_create_scan(target_id="target-id-here", profile_id="profile-id-here")

# List scans
acunetix_list_scans(limit=100, status_filter="completed")

# Get scan status
acunetix_get_scan_status(scan_id="scan-id-here")

# Get vulnerabilities
acunetix_get_vulnerabilities(scan_id="scan-id-here", severity_filter="high")
```

## 📡 API Endpoints

Server cung cấp các API endpoints:

- `GET /health` - Health check
- `POST /api/tools/nmap` - Nmap scan
- `POST /api/tools/sqlmap` - SQLMap scan
- `POST /api/tools/nuclei` - Nuclei scan
- `POST /api/tools/nikto` - Nikto scan
- `POST /api/tools/metasploit` - Metasploit execute
- `POST /api/tools/gobuster` - Gobuster scan
- `POST /api/tools/dirsearch` - Dirsearch scan

## 🔒 Security Notes

- Server nên chạy trên mạng nội bộ hoặc VPN
- Có thể thêm authentication nếu cần
- Firewall nên được cấu hình để chỉ cho phép kết nối từ client

## 🐛 Troubleshooting

### Client không kết nối được server

1. Kiểm tra server đã chạy chưa:
   ```bash
   curl http://192.168.33.129:8888/health
   ```

2. Kiểm tra firewall trên Kali VM:
   ```bash
   sudo ufw allow 8888
   ```

3. Kiểm tra IP address của server:
   ```bash
   ip addr show
   ```

### Timeout errors

- Tăng `PENTEST_AGENT_TIMEOUT` trên client
- Kiểm tra network latency giữa Windows và Kali VM

### Tool không tìm thấy

- Đảm bảo các tools đã được cài đặt trên Kali VM
- Kiểm tra PATH environment variable

## 📝 License

MIT License

