## 安装 ##
```
curl -sSfL https://github.com/Privoce/vocechat-doc/raw/refs/heads/main/static/install.sh | sh

curl -sSf https://s.voce.chat/install.sh | sh
```
## 启动
```
/etc/init.d/vocechat-server.sh start
```
## 停止
```
/etc/init.d/vocechat-server.sh stop
```
## 更新服务版本
```
curl -sSf https://s.voce.chat/update.sh | sh
```
## 查看日志
```
/etc/init.d/vocechat-server.sh log
```

### 解释： admin@email.com 为需要修改的 Email
### a02cc9a3fc5def5275b5ca22f0d8f414privoce 对应的密码为 123456
```
cd vocechat-server/data/db
sqlite3 db.sqlite
update user set password='14e1b600b1fd579f47433b88e8d85291' where email='admin@email.com';
.exit
```
### 备份
```
cp -rf ~/.vocechat-server/data /backup/
```
