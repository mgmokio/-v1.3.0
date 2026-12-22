小团子群发 v1.3.0 —— 部署到 Linux 服务器
这套部署包已经把程序文件、前端构建产物和生产依赖（node_modules，纯 JS 无需编译）全部打好了。
服务器上不需要装 pnpm、不需要联网拉 npm 包、也不需要 GCC 编译器，只要执行一个脚本即可跑起来。
YouTuaner-Server/
├─ deploy.sh                  # 一键部署 / 升级脚本（Ubuntu、Debian、CentOS、Rocky、Alma、Fedora）
├─ templates/
│   ├─ youtuaner.service      # systemd 系统服务模板（开机自启 + 崩溃自动拉起）
│   ├─ nginx-youtuaner.conf   # Nginx 反向代理模板
│   └─ youtuaner-cli          # 服务器管理命令模板（youtuaner start/stop/logs/cards）
├─ app/                       # 程序本体
│   ├─ server/  dist/  scripts/  public/  node_modules/
│   └─ package.json  pnpm-lock.yaml  README.md  .env.example
└─ 部署说明.md


部署包不含 Windows 本机的 data/ 目录（里面有卡密库和 SMTP 密码密文），服务器首次启动会自动生成全新的空数据目录。需要把本机数据搬过去见第 6 节。

1. 服务器要求
Linux 服务器（x86_64 或 arm64），root 权限，建议 Ubuntu 20.04+ / Debian 11+ / CentOS 7+ / Rocky 8+；
内存 ≥ 512 MB、磁盘 ≥ 500 MB（程序约 15 MB，其余是数据库）；
云厂商控制台的安全组 / 防火墙要放行对应端口（阿里云、腾讯云、华为云等默认不放行，这步最容易漏）：
直接 IP + 端口方式：放行 TCP 8787（或你 --port 指定的端口）；
域名方式：放行 TCP 80（配 HTTPS 还要 443）；
服务器需要能访问外网：一是发信时要连你的 SMTP（465 / 587 端口），二是脚本在服务器没有 Node.js 时会自动下载 Node.js 24（国内走 npmmirror 镜像，失败自动切 nodejs.org）。
2. 上传部署包
把 YouTuaner-Server.tar.gz 上传到服务器的 /root 或 /tmp。任选一种方式：
Windows 命令行（PowerShell / CMD 自带 scp）：
scp "YouTuaner-Server.tar.gz" root@你的服务器IP:/root/

或用 FinalShell / WinSCP / 宝塔面板「文件」 拖上去即可。
然后 SSH 登录服务器（ssh root@你的服务器IP）解压：
cd /root
tar -xzf YouTuaner-Server.tar.gz
cd YouTuaner-Server

3. 一键部署（三选一）
方式 A：直接用 IP + 端口访问（最快）
sudo bash deploy.sh

等价于 --port 8787：服务监听 0.0.0.0:8787，浏览器打开 http://服务器IP:8787 即可。
想换端口：sudo bash deploy.sh --port 9000，记得安全组同步放行 9000。
方式 B：域名 + Nginx 反向代理（HTTP）
先把域名的 A 记录解析到服务器公网 IP（例如 mail.example.com → 1.2.3.4），然后：
sudo bash deploy.sh --domain mail.example.com

脚本会自动安装并配置 Nginx，把 http://mail.example.com 反代到本机 127.0.0.1:8787，应用只监听本机回环地址。
方式 C：域名 + 自动申请 HTTPS 证书（推荐正式使用）
sudo bash deploy.sh --domain mail.example.com --https you@example.com

在方式 B 基础上用 Let's Encrypt（certbot）自动签发证书并开启 HTTP→HTTPS 跳转，同时把会话 Cookie 设为仅 HTTPS 传输（COOKIE_SECURE=1）。
证书申请要求：域名已解析到本机、80 端口可从公网访问。如果申请失败，脚本不会中断，应用会继续以 http:// 方式正常工作，并提示你排查后手动执行 certbot --nginx -d 域名。
部署脚本做了什么
检查 Node.js ≥ 22.5，没有就自动下载安装 Node.js 24 到 /usr/local/lib/nodejs；
创建系统用户 youtuaner（非 root 运行服务）；
把 app/ 复制到 /opt/youtuaner（可用 --dir 改），数据目录 /opt/youtuaner/data 权限 700；
生成 /opt/youtuaner/.env（端口、监听地址、APP_URL、COOKIE_SECURE）；
注册 systemd 服务 youtuaner.service 并设为开机自启；
安装管理命令 /usr/local/bin/youtuaner；
启动服务并做健康检查（/api/health）；
按需配置 Nginx / HTTPS、在本机 ufw 或 firewalld 中放行端口。
部署成功会输出访问地址和下一步提示。查看状态：youtuaner status。
4. 生成卡密并登录
本版本不提供试用卡，首次登录前需要生成一张卡密（Windows 上的 tools\解密.EXE 在 Linux 用不了，用命令行替代）：
youtuaner cards create --count 5 --days 0 --label 正式卡

--count 生成数量，--days 0 表示永久有效（首次激活后开始计时，例如 --days 30）；
终端会输出 YT-XXXX-XXXX-XXXX-XXXX 格式的卡密；
打开页面输入卡密即可激活，首次激活会绑定当前浏览器设备（一卡一机）。
其他卡密操作：
youtuaner cards list --show-codes        # 查看全部卡密（含明文）
youtuaner cards show <卡密编号>           # 查看单张
youtuaner cards unbind <卡密编号>         # 解绑设备（换浏览器/换电脑登录时用）
youtuaner cards revoke <卡密编号>         # 停用
youtuaner cards restore <卡密编号>        # 恢复

登录后进入「系统设置 → 公开访问地址」确认一下 APP_URL（退订链接用它拼出来）：首次启动时会把 .env 里的 APP_URL 写进数据库，之后修改 .env 不会覆盖它，请在网页里改。
5. 填写 SMTP 并开始使用
在网页「发信邮箱」里添加你的自建邮局账号（主机如 mail.你的域名，SSL 465 / STARTTLS 587），先点「测试连接」再保存。
服务器上发信走的是出站 465/587，云厂商通常只封 25 端口，不影响使用。
6. 把 Windows 本机已有数据迁移到服务器（可选）
迁移后，本机的发信账号、联系人、模板、历史任务以及已生成的卡密都原样保留。
先在本机停止小团子群发（双击 停止小团子群发.cmd），确保数据库写完；
打包本机 YouTuaner-App\data 整个目录（必须包含全部文件）：
Compress-Archive -Path "C:\Users\Administrator\Documents\deepseek-harness\default-workspace\YouTuaner-App\data\*" -DestinationPath "$env:USERPROFILE\Desktop\youtuaner-data.zip"
scp "$env:USERPROFILE\Desktop\youtuaner-data.zip" root@你的服务器IP:/root/

在服务器上停服务、覆盖数据、修权限、重启：
youtuaner stop
mkdir -p /opt/youtuaner/data && rm -rf /opt/youtuaner/data/*
unzip -o /root/youtuaner-data.zip -d /opt/youtuaner/data
chown -R youtuaner:youtuaner /opt/youtuaner/data && chmod 700 /opt/youtuaner/data
youtuaner start

用本机原来的卡密和同一个浏览器登录即可（设备标识存在浏览器里，仍然匹配）。
关键文件：youtuaner.db（业务数据）、secret.key（SMTP 密码解密密钥）、card.key + licenses.dat（卡密库）。这四样缺一不可：丢了 secret.key 已保存的 SMTP 密码解不开；丢了 card.key 现有卡密全部失效。不要单独拷 youtuaner.db 而不带 secret.key。
如果不需要旧数据，跳过本节即可（服务器会使用全新的空库）。
7. 日常管理
youtuaner status           # 运行状态
youtuaner restart          # 重启（改了 .env 或升级后）
youtuaner stop             # 停止
youtuaner logs             # 实时日志，Ctrl+C 退出
youtuaner run              # 前台运行，排错用

不使用管理命令时的等价操作：systemctl status|restart|stop youtuaner、journalctl -u youtuaner -f。
8. 升级
把新版本的 YouTuaner-Server.tar.gz 传上去解压，重新执行一次部署命令即可：
cd /root && tar -xzf YouTuaner-Server.tar.gz && cd YouTuaner-Server
sudo bash deploy.sh            # 参数与首次部署保持一致（如 --domain mail.example.com --https you@example.com）

脚本会先停服务 → 替换程序文件 → 保留 data/ 和 .env → 重启并做健康检查。
9. 备份与恢复
# 备份（建议加进 crontab 每天执行）
tar -czf /root/youtuaner-backup-$(date +%F).tar.gz -C /opt youtuaner

# 恢复
youtuaner stop
rm -rf /opt/youtuaner
tar -xzf /root/youtuaner-backup-2026-12-22.tar.gz -C /opt
chown -R youtuaner:youtuaner /opt/youtuaner
youtuaner start

备份包里包含 secret.key、card.key、licenses.dat 和发信账号密码密文，请妥善保管，不要放到公开网盘。
10. 常见问题
现象
原因与处理
浏览器打不开页面，youtuaner status 显示正常
云厂商安全组没放行端口（8787 或 80/443）；本机防火墙用 ufw status / firewall-cmd --list-all 确认
登录页提示卡密无效
还没生成卡密：youtuaner cards create --count 5 --days 0 --label 正式卡
提示卡密已被其他设备绑定
换浏览器 / 设备登录前先 youtuaner cards unbind <卡密编号>
页面提示「接口不存在」或样式错乱
升级时 dist/ 没复制完整，重新执行一次 deploy.sh 即可
定时任务里时间是 UTC、不是北京时间
服务器时区问题：timedatectl set-timezone Asia/Shanghai && youtuaner restart
退订链接打不开
「系统设置 → 公开访问地址」要填收件人能访问到的 https://你的域名
HTTPS 证书申请失败
确认域名已解析到本机、80 端口公网可达，然后手动执行 certbot --nginx -d 你的域名
启动失败
youtuaner logs 或 journalctl -u youtuaner -n 50 --no-pager 看具体报错
没有 systemd 的容器里
脚本会自动跳过系统服务注册，用 youtuaner start 后台启动即可

11. 注意事项
单机单实例：不要对同一个数据目录启动多个进程；
服务以系统用户 youtuaner 运行，数据目录 /opt/youtuaner/data 为 700 权限，其他用户不可读；
.env 中 HOST=127.0.0.1 只在配了 Nginx 时生效；直连 IP 方式为 0.0.0.0，建议正式使用走「域名 + HTTPS」；
发信相关的 SPF / DKIM / DMARC 是按发信域名配置的 DNS 记录，跟应用部署在哪台服务器无关，不会因为搬家而失效。
