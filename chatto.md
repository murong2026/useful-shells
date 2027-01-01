### 安装chatto ###
```
sudo apt update
sudo apt install -y curl jq tar
uname -m
curl -fsSL https://api.github.com/repos/chattocorp/chatto/releases/latest |
  jq -r '.tag_name as $tag | "Latest: \($tag)",
    (.assets[] | select(.name | test("linux"; "i")) |
     [.name, .browser_download_url] | @tsv)'
URL='把上一步列出的服务端 Linux 包下载地址粘贴在这里'
curl -fL "$URL" -o /tmp/chatto.tar.gz
file /tmp/chatto.tar.gz
sudo mkdir -p /opt/chatto
sudo tar -xzf /tmp/chatto.tar.gz -C /opt/chatto
sudo find /opt/chatto -maxdepth 3 -type f
sudo useradd --system --user-group --home-dir /opt/chatto \
  --shell /usr/sbin/nologin chatto
sudo chown -R chatto:chatto /opt/chatto
cd /opt/chatto
sudo -u chatto ./chatto init --interactive
```
### 登录检测放行 chatto.toml ###
```
[webserver]
url = "https://chat.example.com"
trusted_proxies = ["127.0.0.1"]
```
### caddy 反代 ###
```
chat.example.com {
    tls {
        ca https://acme.zerossl.com/v2/DV90
        eab YOUR_KEY_ID YOUR_MAC_KEY
    }
    reverse_proxy 127.0.0.1:4000
}
```
### caddy 加载配置 ### 
```
sudo caddy validate --config /etc/caddy/Caddyfile
sudo systemctl reload caddy
```
### 设置开机自启动 ###
```
sudo tee /etc/systemd/system/chatto.service >/dev/null <<'EOF'
[Unit]
Description=Chatto
After=network-online.target
Wants=network-online.target

[Service]
Type=simple
User=chatto
Group=chatto
WorkingDirectory=/opt/chatto
ExecStart=/opt/chatto/chatto run
Restart=on-failure
RestartSec=5

[Install]
WantedBy=multi-user.target
EOF
```
```
sudo systemctl daemon-reload
sudo systemctl enable --now chatto
sudo systemctl status chatto
```
### 观查日志 ###
```
sudo journalctl -u chatto -f
```
### 重启 chatto ###
```
sudo systemctl restart chatto
```
### 备份 ###
```
cd /opt/chatto
sudo -u chatto ./chatto backup --help
```
### 后台加用户 ###
```
cd /opt/chatto
./chatto operator user create --login myusername
```
### 支持网页注册 chatto.toml ###
```
[smtp]
enabled = true
host = "mail.oqumail.com"
port = 587
tls = "mandatory"
username = "noreply@你的域名"
password = "该邮箱的密码"
from = "noreply@你的域名"
```
### 界面 ###
1. 首次登录就是管理员
2. 开启每个人可以创建room
3. 开启邀请制
