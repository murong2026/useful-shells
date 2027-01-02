### 建目录 ###
```
sudo apt update
sudo apt install -y curl ca-certificates

sudo useradd --system --shell /usr/sbin/nologin filebrowser
sudo mkdir -p /opt/filebrowser /srv/files
sudo chown -R filebrowser:filebrowser /opt/filebrowser /srv/files
```
### 下载 ###
```
cd /tmp
curl -fL --retry 3 -o filebrowser \
  https://github.com/gtsteffaniak/filebrowser/releases/latest/download/linux-amd64-filebrowser
```
### 安装 ###
```
chmod +x /tmp/filebrowser
sudo install -m 0755 /tmp/filebrowser /usr/local/bin/filebrowser
/usr/local/bin/filebrowser version
```
### 配置 ###
```
sudo tee /opt/filebrowser/config.yaml >/dev/null <<'EOF'
http:
  address: 127.0.0.1
  port: 8080
server:
  sources:
    - path: /srv/files
      config:
        defaultEnabled: true
auth:
  adminUsername: admin
EOF

sudo chown filebrowser:filebrowser /opt/filebrowser/config.yaml
sudo chmod 640 /opt/filebrowser/config.yaml
```
### 开机启动 ###
```
sudo tee /etc/systemd/system/filebrowser.service >/dev/null <<'EOF'
[Unit]
Description=FileBrowser Quantum
After=network.target

[Service]
Type=simple
User=filebrowser
WorkingDirectory=/opt/filebrowser
ExecStart=/usr/local/bin/filebrowser -c /opt/filebrowser/config.yaml
Restart=on-failure

[Install]
WantedBy=multi-user.target
EOF

sudo systemctl daemon-reload
sudo systemctl enable --now filebrowser
sudo systemctl status filebrowser --no-pager
```
### 初始密 ###
```
sudo journalctl -u filebrowser --no-pager | grep -i "initial admin password"
```
### 反代 ###
```
sudo tee -a /etc/caddy/Caddyfile >/dev/null <<'EOF'

file.a.b.com {
    reverse_proxy 127.0.0.1:8181
}
EOF

sudo caddy validate --config /etc/caddy/Caddyfile
sudo systemctl restart caddy
sudo systemctl status caddy --no-pager
```
