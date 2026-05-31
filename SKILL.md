---
name: aliyun-publish
description: 将本地 HTML 文件（或目录）发布到阿里云 ECS 服务器 8.138.40.155，通过 OpenResty 对外提供 HTTP 访问。凡是用户想把网页、HTML 报告、静态页面"上传到服务器"、"发布"、"部署"、"让别人能访问"时，必须使用此 skill。触发词包括：发布网页、上传 HTML、部署到服务器、publish、deploy、serve this file、put online、生成并发布。
---

# 阿里云静态页面发布

将本地 HTML 文件上传到阿里云 ECS，通过已配置的 OpenResty 对外提供 HTTP 访问。

## 服务器配置（固定，无需每次确认）

| 项目 | 值 |
|------|----|
| SSH 别名 | `aliyun-ecs`（~/.ssh/config 已配置） |
| 私钥 | `~/.ssh/garytan.pem` |
| 宿主机 Web 根目录 | `/opt/1panel/apps/openresty/openresty/root/` |
| 容器内对应路径 | `/usr/share/nginx/html/`（两者 Docker volume 映射） |
| Nginx 站点配置目录 | `/opt/1panel/www/conf.d/` |
| OpenResty 容器名 | `1Panel-openresty-wa9e` |
| 公网 IP | `8.138.40.155` |
| 域名 | `wppmd.xyz` |

## 标准发布流程

### Step 1：确认参数

从用户消息或上下文推断，不足时才询问：

- **source**：本地文件路径或目录
- **subdir**：URL 子路径（如 `fte` → `http://wppmd.xyz/fte/`）
  - 默认取源目录名的小写，空格换成 `-`

### Step 2：创建远端目录

```bash
ssh aliyun-ecs "mkdir -p /opt/1panel/apps/openresty/openresty/root/<subdir>"
```

### Step 3：上传文件

单个或多个文件：
```bash
scp -i ~/.ssh/garytan.pem <file1> <file2> \
  root@8.138.40.155:/opt/1panel/apps/openresty/openresty/root/<subdir>/
```

整个目录（不含目录本身）：
```bash
scp -r -i ~/.ssh/garytan.pem <local-dir>/. \
  root@8.138.40.155:/opt/1panel/apps/openresty/openresty/root/<subdir>/
```

> 路径含空格时，用双引号包裹。

### Step 4：检查 / 创建 Nginx 配置

先查是否已有覆盖该 subdir 的配置：

```bash
ssh aliyun-ecs "grep -rl 'location /<subdir>' /opt/1panel/www/conf.d/ 2>/dev/null"
```

**若无结果**，检查是否已有 `server_name wppmd.xyz` 的配置文件：

```bash
ssh aliyun-ecs "grep -rl 'server_name wppmd.xyz' /opt/1panel/www/conf.d/ 2>/dev/null"
```

- **有**：在该文件追加 `location` 块（避免重复 server_name）
- **无**：创建 `/opt/1panel/www/conf.d/static-reports.conf`

```nginx
server {
    listen 80;
    server_name wppmd.xyz 8.138.40.155;
    charset utf-8;

    location /<subdir>/ {
        root /usr/share/nginx/html;
        index index.html;
    }
}
```

### Step 5：校验配置并重载

```bash
ssh aliyun-ecs "docker exec 1Panel-openresty-wa9e openresty -t \
  && docker exec 1Panel-openresty-wa9e openresty -s reload"
```

### Step 6：验证并报告结果

```bash
curl -s -o /dev/null -w "%{http_code}" \
  "http://8.138.40.155/<subdir>/<main-file.html>"
```

返回 200 后，向用户报告可访问的完整 URL 列表（优先用域名 `wppmd.xyz`）。

## 常见情况处理

| 情况 | 处理方式 |
|------|----------|
| 图片为 base64 内嵌 | 只需上传 HTML，无需额外处理 |
| 有外部图片/CSS/JS | 一并上传到同一 subdir，HTML 中路径用相对路径 |
| 多个 HTML 文件 | 全部上传，逐一报告 URL |
| 文件名含中文或空格 | scp 命令中用双引号包裹路径 |
| nginx -t 报错 | 检查是否有重复 server_name，改用追加 location 块方式 |
| 文件超过 1MB | 用 IP 访问，域名 CDN 可能截断大文件 |
