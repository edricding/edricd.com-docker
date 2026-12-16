# edricd.com 部署与恢复

2026-12-16 在 Google Compute Engine 的 us-west1-a 恢复上线。Debian 12、e2-micro、30 GB 磁盘、2 GB swap。前端和后台由 Nginx 提供，FastAPI 用一个 Gunicorn worker。MySQL 8.4 仅在 Docker 网络内访问。原服务器的历史数据未找回，首次恢复只导入了表结构。此后已验证五张表可从新备份恢复。

## 迁移前

保留原机 /opt/edricd/.env、nginx/certbot/conf 整个证书目录和最新数据库备份。单独保管密钥。不要执行 docker compose down -v。原目录名决定 Compose 卷名前缀，请保持 edricd 或明确指定原项目名。

阿里云 DNS 的根域、www、dashboard、static 四条 A 记录指向同一个预留公网 IP。换机时重新绑定 IP 或更新记录，放行 TCP 80 和 443。static.edricd.com 代理公开桶 bucket-edricd。图片、动图、简历等对象需单独保留。旧 wagaga 站点和 site2 不参与此次部署。

## 新机部署

安装 Docker Engine、Compose 插件、Python 3、gzip 和 util-linux。小内存机器先配置 swap。把仓库 repo/ 的内容复制到 /opt/edricd，以下命令在该目录以管理员身份运行。已有服务器只同步需更新的文件，保留现有数据卷和环境文件。

创建权限为 600 的 .env，填写以下变量。已有数据库必须沿用原凭据。新机可分别用 openssl rand -hex 32 生成三个独立密码或密钥。

- DB_NAME=edricd、DB_USER=edricd、DB_PASSWORD、MYSQL_ROOT_PASSWORD、SESSION_SECRET_KEY
- SMTP_HOST=smtp.gmail.com、SMTP_PORT=587、SMTP_USER、SMTP_PASS（Google 应用密码）
- RECAPTCHA_SITE_KEY、RECAPTCHA_SECRET_KEY（配对的 reCAPTCHA 密钥，域名包含 edricd.com），LOGIN_RECAPTCHA_REQUIRED 按原环境设置。

~~~sh
docker compose config -q
docker compose up -d --build mysql backend
docker compose ps
~~~

空卷首次启动会执行 admin/data/edricd.sql。恢复时先在隔离环境验证备份，在新机开放流量前导入。下列导入命令可能覆盖同名表，仅用于新卷。

~~~sh
gzip -t /root/restore.sql.gz &&
gzip -dc /root/restore.sql.gz | docker compose exec -T mysql sh -c 'MYSQL_PWD="$MYSQL_ROOT_PASSWORD" mysql -uroot "$MYSQL_DATABASE"'
~~~

有有效证书时直接启动 Nginx。否则先确认四个域名已解析到本机且 80 端口空闲。首次签发后将续期方式改为 webroot，避免与 Nginx 抢占端口。

~~~sh
docker compose run --rm --no-deps -p 80:80 certbot certonly --standalone --cert-name edricd.com -d edricd.com -d www.edricd.com -d dashboard.edricd.com -d static.edricd.com
docker compose up -d nginx
docker compose run --rm --no-deps certbot reconfigure --cert-name edricd.com --authenticator webroot --webroot-path /var/www/certbot
docker compose up -d certbot-renew
docker compose run --rm --no-deps certbot renew --dry-run
~~~

续期容器每 12 小时检查，Nginx 每 6 小时重载。主站和后台均禁止外部访问 /api/users/create 和 /data/。空库需要单独恢复管理员账户。

## 每月备份

备份脚本使用实例服务账号和元数据服务获取短期凭据。新实例需有写入所需的 API scope，专用账号只在脚本指定的私有桶授予 Storage Object Creator。桶禁止公开访问，生命周期设为 62 天删除。更换桶时同步修改 ops/edricd-backup。恢复时由有读取权限的管理员下载 .sql.gz。备份不包含 .env、证书和公开桶文件。

从仓库根目录执行以下命令。--verify 会试恢复到临时库并上传一份新备份。

~~~sh
install -m 750 ops/edricd-backup /usr/local/sbin/
install -m 644 ops/edricd-backup.{service,timer} /etc/systemd/system/
systemctl daemon-reload
systemctl enable --now edricd-backup.timer
/usr/local/sbin/edricd-backup --verify
systemctl list-timers edricd-backup.timer
journalctl -u edricd-backup.service
~~~

北京时间每月 1 日 03:00 执行。失败后间隔 30 分钟重试，8 小时内最多启动 5 次。检查日志中的文件名、大小和 SHA-256，再核对桶内对象。

## 发布检查

每次完成修改后提交并推送 GitHub main，核对远端提交。推送本身不会更新服务器。发布前保存旧文件，前端通过目录挂载直接生效。修改 Nginx 后执行 docker compose exec nginx nginx -t，成功后执行 docker compose exec nginx nginx -s reload。失败时恢复旧文件再检查。修改 .env 后用 docker compose up -d --force-recreate backend 应用。

检查首页、www、dashboard.edricd.com/login、static.edricd.com/images/logo/logo.gif 和 https://edricd.com/api/health。检查简历返回 application/pdf。留言需在浏览器完成人机验证，提交后核对收件箱。排查时查看 docker compose logs --tail 100 backend，避免把日志中的个人信息或密钥提交到仓库。部署完撤销临时 SSH 公钥并清理本机私钥。

中英文按钮目前都在新标签页预览 bucket-edricd/files/resume/Resume-DZH-EN.pdf。替换英文版时覆盖同名对象即可。新增中文版时在 site.conf 增加相应的 inline 路由，只修改首页 CN 链接和文字。加载层复用 images/logo/logo.gif，最多停留 6 秒。
