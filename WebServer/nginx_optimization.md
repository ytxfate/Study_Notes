
# 前置
1. 网络优化
`/etc/sysctl.conf` 文件 (sysctl -p 生效)
```
net.core.somaxconn = 65535
net.core.netdev_max_backlog = 65535
net.ipv4.tcp_max_syn_backlog = 65535
net.ipv4.tcp_tw_reuse = 1
net.ipv4.tcp_fin_timeout = 30
```
2. 系统优化
`/etc/security/limits.conf` 文件 (注销登录生效) (<font style="color:red">CentOS7.4测试通过</font>)
```
* soft nofile 655350
* hard nofile 655350
* soft stack unlimited
* hard stack unlimited
* soft nproc 655360
* hard nproc 655360
* soft core unlimited
* hard core unlimited
```
# 安装
0. [官网下载nginx](https://nginx.org/en/download.html) (本次测试使用 `1.30.9` 版本)
1. configure
```bash
./configure \
    --prefix=/usr/local/nginx \
    --with-http_ssl_module \
    --with-http_v2_module \
    --with-http_realip_module \
    --with-http_stub_status_module \
    --with-http_gzip_static_module \
    --with-stream \
    --with-stream_ssl_module \
    --with-threads \
    --with-file-aio \
    --with-pcre


--prefix=<PATH>：指定安装目录（默认 /usr/local/nginx）。
--with-http_ssl_module：启用 HTTPS 支持。
--with-http_v2_module：启用 HTTP/2 协议支持。
--with-http_realip_module：从指定请求头获取客户端真实 IP，反向代理场景常用
--with-http_stub_status_module：启用状态统计页面，用于监控 。
--with-http_gzip_static_module：支持发送预压缩的 .gz 静态文件，减少 CPU 开销 。
--with-stream：启用 TCP/UDP 代理功能。若想编译为动态模块，可用 --with-stream=dynamic 。
--with-stream_ssl_module：为 stream 代理提供 SSL/TLS 支持 。
--with-threads：启用线程池，提升高并发下的性能 。
--with-file-aio：在 Linux/FreeBSD 上启用异步文件 I/O 。
--with-pcre : PCRE（正则）
```
2. make 
3. make install
# 启停测试及重载
在 `nginx` 安装目录
1. 启动: `./sbin/nginx` (默认使用 `conf/nginx.conf` 配置文件, 若不是则 `-c` 指定)
2. 测试配置(建议每次修改后都测试一下): `./sbin/nginx -t`
3. 重载: `./sbin/nginx -s reload`
4. 停止: `./sbin/nginx -s stop`
# 配置优化
```
worker_processes auto; 	      # 可设置 cpu核数 * 2
worker_cpu_affinity auto;
worker_rlimit_nofile 655350;  # ulimit -n 结果值
events {
    use epoll;
    multi_accept on;
    worker_connections 65535;
}
```
## 常用配置
1. `/web/api/` 代理到 `http://192.168.1.22:5000/api/` 下
```
location /web/api/ {
	set $backend_host "192.168.1.22";
	rewrite ^/web/(.*)$ /$1 break;
	proxy_pass http://$backend_host:5000;
	proxy_set_header Host $host;
	proxy_set_header X-Real-IP $remote_addr;
	proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
}
```
2. `/api/` 代理到 `http://192.168.1.22:5000/api/` 下
```
location /api/ {
    proxy_pass http://192.168.1.22:5000/api/;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header Host $http_host;
    proxy_set_header X-NginX-Proxy true;
    # proxy_redirect   http:// https://;  # 按需
}
```
3. proxy_pass (假设请求为 `GET /api/users/1`)
```
# 1. 不带 URI —— 原样转发完整路径
location /api/ {
    proxy_pass http://backend;
}
# 后端收到: /api/users/1

# 2. 带 URI 且以 / 结尾 —— 替换 location 前缀
location /api/ {
    proxy_pass http://backend/;
}
# 后端收到: /users/1   （/api/ 被替换为 /）

# 3. 带 URI 但不以 / 结尾 —— 替换为指定路径
location /api/ {
    proxy_pass http://backend/v1;
}
# 后端收到: /v1users/1   （注意：/api/ 被替换为 /v1，结果容易出错）

# 4. 正则 location 中带 URI —— 必须用变量，否则报错
location ~ ^/api/(.*)$ {
    proxy_pass http://backend/$1;
}
```
4. socket.io
```
upstream socket_nodes {
    ip_hash;              # 使用前三个八位组
    # hash $remote_addr;  # 使用完整 IP 地址
    server 192.168.1.22:5000;
}

server {
    location /socket.io/ {
        proxy_pass http://socket_nodes;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
        proxy_set_header Host $host;
    }
}
```
5. alias
```
# /static/a.png -> /data/assets/a.png
location /static/ {
    alias /data/assets/;
}
```
6. gzip (可以放在 `http`、`server` 或 `location` 下，`就近原则` 生效)
```
gzip on;
gzip_min_length 1k;
gzip_comp_level 3;
gzip_vary on;
gzip_types text/plain text/css application/javascript
		   application/x-javascript text/xml application/xml
		   text/javascript image/bmp
		   application/vnd.ms-fontobject font/ttf font/otf font/woff;
```
7. 上传大文件 (可以放在 `http`、`server` 或 `location` 下，`就近原则` 生效)
```
# 放开请求体大小限制
client_max_body_size 1000m;
# 客户端发送请求体的超时
client_body_timeout 600s;
client_header_timeout 600s;
# 上游相关超时
proxy_connect_timeout 600s;
proxy_send_timeout 600s;
proxy_read_timeout 600s;
```
8. 下载大文件 (可以放在 `http`、`server` 或 `location` 下，`就近原则` 生效)
```
proxy_buffering on;
proxy_buffer_size 8k;
proxy_buffers 16 64k;
proxy_busy_buffers_size 128k;
# 允许较大的临时文件承接缓冲
proxy_max_temp_file_size 1024m;
# 客户端接收响应的超时
send_timeout 300s;
```
# 日志管理
## 1 日志分割
> 建议使用 `logrotate` 自动管理
```
修改文件名称
mv logs/access.log logs/access.log.1
mv logs/error.log logs/error.log.1

./sbin/nginx -s reopen
```
## 2 logrotate
将以下案例放到 `/etc/logrotate.d/` 目录下, 自定义文件名称, 例如: `/etc/logrotate.d/nginx` , 案例中的所有 `/usr/local/nginx` 替换为实际安装目录
```
/usr/local/nginx/logs/*.log {     # 需要进行日志切割的日志文件的位置
    # 条件：大于这个条件时会进行切割
    size 200M
    daily                    # 执行周期：daily，weekly，monthly，yearly
    # 保留多少个，超过这个数时，最久的日志文件将会被删除
    rotate 5
    dateext                  # 轮询的日志以日期结尾
    dateformat -%Y%m%d%H%M%S
    # notifempty               # 忽略空文件
    missingok                # 如果文件不存在则忽略
    postrotate               # 脚本开始标志
        [ -f /usr/local/nginx/logs/nginx.pid ] && kill -USR1 `cat /usr/local/nginx/logs/nginx.pid`
    endscript                # 脚本结束标志
    compress                 # 切割后压缩，也可以为nocompress
    delaycompress            # 切割时对上次的日志文件进行压缩
    # 使用指定模式创建日志文件
    create 640 nginx nginx
}
```
配置完成使用以下命令进行测试验证:
```bash
logrotate -f /etc/logrotate.d/nginx
```
