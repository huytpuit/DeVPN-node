# Hướng dẫn cài đặt VPN Node

Hướng dẫn này sẽ giúp bạn cài đặt và chạy VPN Node cho hệ thống DeVPN.

## Yêu cầu hệ thống

- Hệ điều hành: Linux (Ubuntu/Debian được khuyến nghị)
- Docker và Docker Compose đã được cài đặt
- Quyền root hoặc sudo để cấu hình firewall

## Các bước cài đặt

### 1. Tải repository về

Clone repository về máy của bạn:

```bash
git clone https://github.com/huytpuit/DeVPN-node.git
cd DeVPN-node
```

### 2. Cài đặt Docker

Nếu bạn chưa cài đặt Docker, hãy làm theo các bước sau:

#### Ubuntu/Debian:

```bash
# Cập nhật package list
sudo apt-get update

# Cài đặt các package cần thiết
sudo apt-get install -y \
    ca-certificates \
    curl \
    gnupg \
    lsb-release

# Thêm Docker's official GPG key
sudo mkdir -p /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg

# Thiết lập repository
echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/ubuntu \
  $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

# Cài đặt Docker Engine và Docker Compose
sudo apt-get update
sudo apt-get install -y docker-ce docker-ce-cli containerd.io docker-compose-plugin

# Kiểm tra cài đặt
docker --version
docker compose version
```

#### Hoặc sử dụng script tự động:

```bash
curl -fsSL https://get.docker.com -o get-docker.sh
sudo sh get-docker.sh
```

### 3. Cấu hình môi trường

Sao chép file `example.env` thành `.env`:

```bash
cp example.env .env
```

Mở file `.env` và khai báo `NODE_ADDRESS` (địa chỉ ví blockchain của node):

```bash
nano .env
```

Cập nhật các thông tin sau:

```env
# Node identity (required)
NODE_ADDRESS=0xYourNodeAddressHere

# Backend API URL
BACKEND_URL=http://34.55.69.178:3000

# Heartbeat interval (seconds)
HEARTBEAT_INTERVAL=30

# Traffic report interval (seconds)
TRAFFIC_REPORT_INTERVAL=60

# WireGuard settings
WG_INTERFACE=wg0
WG_CONFIG_PATH=/etc/wireguard/wg0.conf
```

**Lưu ý:** Bạn **bắt buộc** phải điền `NODE_ADDRESS` với địa chỉ ví blockchain của node. Đây là địa chỉ duy nhất để nhận diện node trong hệ thống.

### 4. Build Docker image

Chạy lệnh sau để build Docker image:

```bash
docker compose build
```

Quá trình build có thể mất vài phút tùy thuộc vào tốc độ mạng và hiệu năng máy của bạn.

### 5. Khởi động node

Sau khi build xong, khởi động node bằng lệnh:

```bash
docker compose up -d
```

Lệnh `-d` sẽ chạy container ở chế độ detached (chạy nền).

Sau khi khởi động container, bạn cần bật IP forwarding để VPN hoạt động đúng cách:

```bash
sudo sysctl -w net.ipv4.ip_forward=1
```

**Lưu ý:** Lệnh này sẽ bật IP forwarding tạm thời. Để bật vĩnh viễn sau khi reboot, bạn cần thêm dòng sau vào file `/etc/sysctl.conf`:

```bash
echo "net.ipv4.ip_forward=1" | sudo tee -a /etc/sysctl.conf
sudo sysctl -p
```

Kiểm tra trạng thái container:

```bash
docker compose ps
```

Xem logs để đảm bảo node đang chạy bình thường:

```bash
docker compose logs -f
```

### 6. Thiết lập Firewall Rules

Để node có thể nhận kết nối VPN từ clients, bạn cần mở các port WireGuard trong firewall.

#### Sử dụng UFW (Ubuntu Firewall):

```bash
# Cho phép TCP port 51820
sudo ufw allow 51820/tcp

# Cho phép UDP port 51820
sudo ufw allow 51820/udp

# Kiểm tra trạng thái
sudo ufw status
```

#### Sử dụng iptables:

```bash
# Cho phép TCP port 51820
sudo iptables -A INPUT -p tcp --dport 51820 -j ACCEPT

# Cho phép UDP port 51820
sudo iptables -A INPUT -p udp --dport 51820 -j ACCEPT

# Lưu cấu hình (tùy thuộc vào distribution)
sudo iptables-save | sudo tee /etc/iptables/rules.v4
```

#### Sử dụng Cloud Provider Firewall (AWS, GCP, Azure, etc.):

Nếu bạn đang chạy node trên cloud, bạn cần cấu hình firewall rules trong console của nhà cung cấp:

**Ingress Rule:**
- **IP ranges:** `0.0.0.0/0` (hoặc giới hạn theo nhu cầu bảo mật)
- **Protocols and ports:**
  - `tcp:51820`
  - `udp:51820`

**Lưu ý:** Mở port cho `0.0.0.0/0` có nghĩa là cho phép kết nối từ mọi nơi. Để bảo mật hơn, bạn có thể giới hạn IP ranges.

## Kiểm tra cài đặt

Sau khi hoàn tất các bước trên, kiểm tra node đang hoạt động:

```bash
# Kiểm tra container đang chạy
docker compose ps

# Kiểm tra logs
docker compose logs

# Kiểm tra WireGuard interface
sudo wg show

# Kiểm tra kết nối đến backend
curl http://34.55.69.178:3000/health
```

## Quản lý node

### Dừng node:

```bash
docker compose down
```

### Khởi động lại node:

```bash
docker compose restart
```

### Xem logs real-time:

```bash
docker compose logs -f
```

### Cập nhật node:

```bash
# Pull code mới nhất
git pull

# Rebuild và restart
docker compose down
docker compose build
docker compose up -d
```

## Xử lý sự cố

### Container không khởi động được:

```bash
# Kiểm tra logs chi tiết
docker compose logs

# Kiểm tra cấu hình .env
cat .env
```

### WireGuard không hoạt động:

```bash
# Kiểm tra module WireGuard đã được load chưa
lsmod | grep wireguard

# Load module nếu chưa có
sudo modprobe wireguard

# Kiểm tra interface
sudo wg show
```

### Firewall chặn kết nối:

```bash
# Kiểm tra port đã mở chưa
sudo netstat -tulpn | grep 51820

# Kiểm tra firewall rules
sudo ufw status verbose
# hoặc
sudo iptables -L -n -v
```

## Hỗ trợ

Nếu gặp vấn đề trong quá trình cài đặt, vui lòng:

1. Kiểm tra logs: `docker compose logs`
2. Kiểm tra file `.env` đã cấu hình đúng chưa
3. Đảm bảo Docker và Docker Compose đã được cài đặt đúng
4. Kiểm tra firewall rules đã được thiết lập đúng

## Tài liệu tham khảo

- [Docker Documentation](https://docs.docker.com/)
- [WireGuard Documentation](https://www.wireguard.com/)
- [DeVPN Documentation](https://github.com/huytpuit/DeVPN-node)

