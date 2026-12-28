# useful-shells
# 1 install kavita
```
curl -fsSL https://raw.githubusercontent.com/murong2026/useful-shells/main/install-kavita.sh | sudo bash
```
--------------------------------

## 1. 下载脚本
```
curl -fsSL -o install-kavita.sh https://raw.githubusercontent.com/murong2026/useful-shells/main/install-kavita.sh
```

## 2. 查看脚本内容确认无误
```
cat install-kavita.sh
```

## 3. 赋予执行权限并运行
```
chmod +x install-kavita.sh
sudo ./install-kavita.sh
```
-------------------------------

```
wget -qO- https://raw.githubusercontent.com/murong2026/useful-shells/main/install-kavita.sh | sudo bash
```
# 2. add github proxy in ipv6-vps
copy and paste

# 3. add sing-box route config
```
bash <(curl -fsSL 'https://raw.githubusercontent.com/murong2026/useful-shells/main/singbox-route.sh')
```
# 4. net speed
```
wget -qO- bench.sh | bash
```
# 5. memos
```
curl -fsSL https://raw.githubusercontent.com/usememos/memos/main/scripts/install.sh | sh -s -- --version 26.10.0
./memos --port 5230 --data /home/memos
sudo useradd --system --home-dir /home/memos --no-create-home --shell /usr/sbin/nologin memos
sudo install -d -o memos -g memos /home/memos
sudo tee /etc/systemd/system/memos.service >/dev/null <<'EOF'
[Unit]
Description=Memos
After=network.target

[Service]
Type=simple
User=memos
Group=memos
Environment=MEMOS_WEBHOOK_PRIVATE_NETWORK_ALLOWLIST=10.126.126.0/24
WorkingDirectory=/home/memos
ExecStart=/usr/local/bin/memos --port 6543 --data /home/memos
Restart=on-failure
RestartSec=5

[Install]
WantedBy=multi-user.target
EOF

sudo systemctl daemon-reload
sudo systemctl enable --now memos
sudo systemctl status memos
```
