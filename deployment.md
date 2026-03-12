# Metapi Render 免费部署完整流程

本文档介绍使用 Render + TiDB Serverless + UptimeRobot 进行 24 小时免费部署的完整步骤。

## 一、准备 TiDB Serverless（免费外部数据库）

1. 打开 TiDB Cloud：https://tidbcloud.com/
2. 注册/登录后进入控制台：https://tidbcloud.com/console/
3. 创建 Serverless 集群，创建完成后进入集群列表：https://tidbcloud.com/console/clusters
4. 打开 Connect 页面并设置：
   - Connection Type：Public
   - Database：必须改为 test（不要用默认 sys）
   - 点击 Generate Password 生成并保存密码
5. 获取 Host 与 Username，并拼接 DB_URL：
   mysql://<USERNAME>:<PASSWORD>@<HOST>:4000/test?ssl={"rejectUnauthorized":true}

## 二、部署到 Render（免费 24 小时）

1. 打开 Render：https://render.com/
2. 进入控制台：https://dashboard.render.com/
3. 新建 Web Service：https://dashboard.render.com/new/web
4. 选择仓库：
   - 公共仓库：https://github.com/cita-777/metapi
5. 配置构建参数：
   - Environment：Docker
   - Dockerfile Path：./docker/Dockerfile
   - Docker Build Context：.
6. 配置环境变量：
   - AUTH_TOKEN：后台管理员登录令牌（强密码）
   - PROXY_TOKEN：/v1/* 调用 Bearer Token（强密码）
   - DB_TYPE：mysql
   - DB_URL：TiDB 连接串
   - DB_SSL：true
   - TZ：Asia/Shanghai
   - PORT：4000
7. 点击 Deploy，等待生成 .onrender.com 访问域名

## 三、UptimeRobot 防休眠（保持 24 小时在线）

1. 打开 UptimeRobot：https://uptimerobot.com/
2. 进入控制台：https://uptimerobot.com/dashboard
3. 点击 Add New Monitor
4. 设置：
   - Monitor Type：HTTP(s)
   - URL：你的 Render 域名（如 https://xxx.onrender.com）
   - Monitoring Interval：5 minutes
5. 保存即可

## 四、访问后台

1. 打开 Render 分配的域名（如 https://xxx.onrender.com）
2. 输入 AUTH_TOKEN 登录后台

## 常见问题

- Render 免费版不提供持久化磁盘，必须使用外部数据库（推荐 TiDB Serverless）。
- 如果实例 15 分钟无流量会休眠，需要 UptimeRobot 保持活跃。
- DB_URL 中的数据库名必须是 test。