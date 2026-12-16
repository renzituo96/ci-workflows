# 全栈项目 GitHub Actions + Docker + GHCR 全自动 CI/CD 复用指南

> 本手册基于 `Spring Boot + Vue + MySQL + Docker Compose + GHCR` 实战沉淀，配合中心可复用工作流仓库 `renzituo96/ci-workflows`（`@v1`），用于今后新建同类全栈项目时 **5 分钟快速接入全自动 CI/CD**。

---

## 目录

- [一、架构全景与核心设计原则](#一架构全景与核心设计原则)
- [二、全新云服务器一次性接入清单（1 分钟）](#二全新云服务器一次性接入清单1-分钟)
- [三、新项目 5 步快速接入指南](#三新项目-5-步快速接入指南)
  - [3.1 准备项目容器化与数据库初始化文件](#31-准备项目容器化与数据库初始化文件)
  - [3.2 接入中心工作流（35 行调用模板）](#32-接入中心工作流35-行调用模板)
  - [3.3 在 GitHub 仓库配置 6 个 Secrets](#33-在-github-仓库配置-6-个-secrets)
  - [3.4 推送触发首次全自动部署](#34-推送触发首次全自动部署)
  - [3.5 收尾：GHCR 包可见性与 main 分支保护](#35-收尾ghcr-包可见性与-main-分支保护)
- [四、日常运维、Navicat 管库与安全操作](#四日常运维navicat-管库与安全操作)
  - [4.1 Navicat 通过 SSH 隧道安全连接线上 MySQL](#41-navicat-通过-ssh-隧道安全连接线上-mysql)
  - [4.2 安全修改线上管理员密码（BCrypt + 强制旧 Token 失效）](#42-安全修改线上管理员密码bcrypt--强制旧-token-失效)
  - [4.3 更新 Secrets 后如何生效](#43-更新-secrets-后如何生效)
  - [4.4 镜像版本管理与秒级回滚](#44-镜像版本管理与秒级回滚)
- [五、中心工作流维护与一机多项目扩展](#五中心工作流维护与一机多项目扩展)
  - [5.1 升级中心工作流（`v1` 滚动更新 vs `v2`）](#51-升级中心工作流v1-滚动更新-vs-v2)
  - [5.2 一台云服务器部署多个项目的端口规划](#52-一台云服务器部署多个项目的端口规划)
- [六、实战 8 大高频踩坑与排错速查表](#六实战-8-大高频踩坑与排错速查表)

---

## 一、架构全景与核心设计原则

### 1.1 双仓解耦架构

```text
中心工作流仓库（Public，不含任何业务代码与密钥）：renzituo96/ci-workflows
└── .github/workflows/spring-vue-docker-deploy.yml   # 通用 4 阶段流水线（打 @v1 标签）
└── docs/CICD全自动部署复用指南.md                   # 本复用手册

任意业务项目仓库：renzituo96/<your-app>
├── Dockerfile.backend                               # 多阶段 Maven + JRE 构建
├── Dockerfile.web                                   # 多阶段 Node + pnpm + Nginx 构建
├── .dockerignore                                    # 忽略 node_modules / target / .env
├── docker-compose.yml                               # 标准 3 容器（mysql / backend / web）
├── nginx.conf                                       # 前端 SPA 路由与 /api 反代
└── .github/workflows/ci-cd.yml                      # 仅 ~35 行，传参调用 ci-workflows@v1
```

### 1.2 全自动流水线执行流程

```text
提 PR 到 main                       合并 PR / Push 到 main / 手动 Run workflow
     │                                               │
     ▼                                               ▼
┌─────────────────┐ ┌─────────────────┐       (CI 全部变绿后)
│  frontend-ci    │ │   backend-ci    │              │
│ pnpm install    │ │ 临时 MySQL 8    │              ▼
│ vue-tsc + build │ │ 导入 SQL + test │   ┌───────────────────────────┐
└─────────────────┘ └─────────────────┘   │      build-and-push       │
   (PR 到此结束，                         │ 可选转存 mysql:8.0 到 GHCR│
    作为合并门禁)                         │ 多阶段构建前后端镜像      │
                                          │ 打 sha-<commit> & latest  │
                                          └───────────────────────────┘
                                                        │
                                                        ▼
                                          ┌───────────────────────────┐
                                          │          deploy           │
                                          │ 同步 docker-compose & SQL │
                                          │ 下发 .env (Base64 安全传) │
                                          │ 拉 GHCR 镜像并重启应用    │
                                          │ 全链路健康检查 + 镜像清理 │
                                          └───────────────────────────┘
```

### 1.3 核心职责边界

| 维度 | 负责方 | 行为说明 |
| :--- | :--- | :--- |
| **前后端代码迭代** | GitHub Actions 全自动 | 推送即测、即构建、即上线；CI 不通过自动拦截，绝不把坏代码发上线 |
| **全新机器首次建库** | MySQL 容器自动初始化一次 | 空卷启动时自动执行 `/docker-entrypoint-initdb.d/` 下的 `01-schema.sql` 与 `02-data.sql` |
| **日常数据库维护** | 开发者通过 Navicat（SSH 隧道） | 后续发版走 `--no-deps backend web`，绝不触碰数据库与数据卷，增删改查/改表/改密码全归你掌控 |
| **线上运行容器** | 标准 3 容器 | 始终只运行 `mysql`、`backend`、`web`，精简无冗余 |

---

## 二、全新云服务器一次性接入清单（1 分钟）

每新买一台 Ubuntu / Debian 云服务器（已装好 Docker & Docker Compose），只需做以下 **3 件一次性准备工作**，其余目录创建、`.env` 写入、SQL 同步、镜像拉取全部由 CI/CD 自动完成：

### 2.1 确认部署用户具备 Docker 执行权限

```bash
whoami                   # 记下登录用户名（如 root 或 ubuntu），填进 SERVER_USER
docker compose version
docker ps
```

如果非 `root` 用户执行 `docker ps` 报 `permission denied`：

```bash
sudo usermod -aG docker $USER
# 退出 SSH 重新登录一次，再执行 docker ps 验证无报错
```

### 2.2 生成 GitHub Actions 专用 SSH 密钥

> 安全规范：不要使用个人日常主私钥或登录密码，为 CI/CD 单独生成无密码短语（`-N ""`）的 `ed25519` 密钥。

```bash
ssh-keygen -t ed25519 -C "github-actions-deploy" -f ~/.ssh/ci_deploy -N ""

# 确保上一行有换行后再追加公钥，避免粘行失效
printf '\n' >> ~/.ssh/authorized_keys
cat ~/.ssh/ci_deploy.pub >> ~/.ssh/authorized_keys
chmod 700 ~/.ssh
chmod 600 ~/.ssh/authorized_keys

# 自检私钥合法性（能正常输出一行 ssh-ed25519 公钥即正常）
ssh-keygen -y -f ~/.ssh/ci_deploy

# 打印完整私钥（包含首尾 -----BEGIN/END OPENSSH PRIVATE KEY----- 两行）并复制
cat ~/.ssh/ci_deploy
```

> 将私钥填入 GitHub Secret `SERVER_SSH_KEY` 后，删掉服务器上的私钥文件：`rm ~/.ssh/ci_deploy`。

### 2.3 配置云厂商安全组 / 防火墙

在云控制台入站规则放行：
- **TCP 22**：GitHub Actions SSH 部署与 Navicat SSH 隧道使用
- **TCP 80**（及配置域名后的 **TCP 443**）：对外 HTTP/HTTPS 访问
- **不要放行 TCP 3306**：MySQL 仅绑定在 `127.0.0.1:3306`，公网不可扫描，极安全

---

## 三、新项目 5 步快速接入指南

下面以新项目英文名 `<app>`（例如 `myblog`）为例，按顺序准备文件即可接入。

### 3.1 准备项目容器化与数据库初始化文件

> 关键要求：如果新项目包含初始 SQL（`schema.sql` / `data.sql`），务必在两个 SQL 文件**第 1 行**都加上：
> ```sql
> SET NAMES utf8mb4;
> ```
> 否则 MySQL 8 容器首次自动导入时可能按 `latin1` 读取导致中文乱码。

#### 1) `.dockerignore`

```gitignore
.git
.github
.env
.env.*
backend/target
frontend/node_modules
frontend/dist
uploads
docs
*.log
.idea
.vscode
```

#### 2) `Dockerfile.backend`（多阶段构建 + Google Maven 源防 429）

```dockerfile
# syntax=docker/dockerfile:1

# ===== 阶段 1：Maven 构建可执行 Fat JAR =====
FROM maven:3.9-eclipse-temurin-21 AS builder

WORKDIR /build

COPY backend/pom.xml ./
COPY backend/src ./src

# 使用 Google 官方 Maven Central 镜像源，避免 GitHub Actions 共享 IP 触发 repo.maven.apache.org 429 限流
RUN printf '%s\n' \
  '<settings><mirrors><mirror>' \
  '<id>google-maven-central</id>' \
  '<url>https://maven-central.storage-download.googleapis.com/maven2</url>' \
  '<mirrorOf>central</mirrorOf>' \
  '</mirror></mirrors></settings>' > /tmp/settings.xml

# 测试已在前置 backend-ci 阶段连 MySQL 8 跑完，此处跳过重复测试加快出包
RUN --mount=type=cache,target=/root/.m2 \
    mvn -B -s /tmp/settings.xml clean package -DskipTests

# ===== 阶段 2：精简 JRE 运行镜像 =====
FROM eclipse-temurin:21-jre

WORKDIR /app

ENV TZ=Asia/Shanghai \
    JAVA_OPTS="-Xms128m -Xmx384m -XX:+UseSerialGC"

# 注意把下面 JAR 前缀改成你新项目 pom.xml 里的 artifactId
COPY --from=builder /build/target/<your-artifact-id>-*.jar /app/app.jar

EXPOSE 8080

ENTRYPOINT ["sh", "-c", "exec java $JAVA_OPTS -jar /app/app.jar --spring.profiles.active=prod"]
```

#### 3) `Dockerfile.web`（多阶段构建 + Node 22 / pnpm 11）

```dockerfile
# ===== 阶段 1：Node + pnpm 构建前端静态产物 =====
FROM node:22-alpine AS builder

WORKDIR /app

# 注意与本地 pnpm -v 大版本以及 ci-cd.yml 中的 pnpm_version 保持一致
# pnpm 11 要求 Node >= 22.13
RUN npm install -g pnpm@11

COPY frontend/package.json frontend/pnpm-lock.yaml frontend/pnpm-workspace.yaml ./
RUN pnpm install --frozen-lockfile

COPY frontend/ ./
RUN pnpm run build

# ===== 阶段 2：Nginx 静态托管与反向代理 =====
FROM nginx:1.27-alpine

COPY nginx.conf /etc/nginx/conf.d/default.conf
COPY --from=builder /app/dist/ /usr/share/nginx/html/

EXPOSE 80
```

#### 4) `nginx.conf`

```nginx
server {
    listen 80;
    server_name _;
    root /usr/share/nginx/html;
    index index.html;
    client_max_body_size 20m;

    gzip on;
    gzip_min_length 1024;
    gzip_types text/plain text/css application/javascript application/json image/svg+xml;

    add_header X-Content-Type-Options "nosniff" always;
    add_header X-Frame-Options "SAMEORIGIN" always;
    add_header Referrer-Policy "strict-origin-when-cross-origin" always;

    location /api/ {
        proxy_pass http://backend:8080;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_connect_timeout 10s;
        proxy_read_timeout 90s;
        proxy_send_timeout 90s;
    }

    location /uploads/ {
        proxy_pass http://backend:8080;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        expires 7d;
    }

    location /assets/ {
        expires 30d;
        add_header Cache-Control "public, immutable";
        try_files $uri =404;
    }

    location = /index.html {
        add_header Cache-Control "no-cache";
        try_files $uri =404;
    }

    location / {
        try_files $uri $uri/ /index.html;
    }
}
```

#### 5) `docker-compose.yml`（标准 3 容器 + GHCR 镜像 + Navicat 本地端口）

将模板中的 `<app>` 替换为你的全小写项目名（如 `myblog`），`<db_name>` 替换为你的数据库名：

```yaml
name: <app>

services:
  mysql:
    image: ghcr.io/renzituo96/<app>-mysql:8.0
    container_name: <app>-mysql
    restart: unless-stopped
    environment:
      MYSQL_ROOT_PASSWORD: ${MYSQL_ROOT_PASSWORD:?MYSQL_ROOT_PASSWORD is required}
      TZ: Asia/Shanghai
    command:
      - --character-set-server=utf8mb4
      - --collation-server=utf8mb4_unicode_ci
      - --skip-character-set-client-handshake
      - --default-time-zone=+08:00
      - --innodb-buffer-pool-size=128M
      - --performance-schema=OFF
      - --max-connections=100
    ports:
      - "127.0.0.1:${MYSQL_PORT:-3306}:3306"
    volumes:
      - mysql-data:/var/lib/mysql
      - ./sql:/docker-entrypoint-initdb.d:ro
    healthcheck:
      test: ["CMD-SHELL", "mysqladmin ping -h 127.0.0.1 -uroot -p$$MYSQL_ROOT_PASSWORD --silent"]
      interval: 10s
      timeout: 5s
      retries: 18
      start_period: 40s
    networks:
      - app-net

  backend:
    image: ghcr.io/renzituo96/<app>-backend:${IMAGE_TAG:-latest}
    container_name: <app>-backend
    restart: unless-stopped
    depends_on:
      mysql:
        condition: service_healthy
    environment:
      TZ: Asia/Shanghai
      SPRING_DATASOURCE_URL: "jdbc:mysql://mysql:3306/<db_name>?useUnicode=true&characterEncoding=UTF-8&serverTimezone=Asia/Shanghai&allowPublicKeyRetrieval=true&useSSL=false"
      SPRING_DATASOURCE_USERNAME: root
      SPRING_DATASOURCE_PASSWORD: ${MYSQL_ROOT_PASSWORD:?MYSQL_ROOT_PASSWORD is required}
      JAVA_OPTS: "${JAVA_OPTS:--Xms128m -Xmx384m -XX:+UseSerialGC}"
      # 按新项目实际需求追加业务环境变量（如 JWT_SECRET、CORS_ORIGINS 等）
    expose:
      - "8080"
    volumes:
      - uploads:/app/uploads
    networks:
      - app-net

  web:
    image: ghcr.io/renzituo96/<app>-web:${IMAGE_TAG:-latest}
    container_name: <app>-web
    restart: unless-stopped
    depends_on:
      - backend
    ports:
      - "${WEB_PORT:-80}:80"
    networks:
      - app-net

volumes:
  mysql-data:
  uploads:

networks:
  app-net:
    driver: bridge
```

---

### 3.2 接入中心工作流（35 行调用模板）

在新项目根目录新建 `.github/workflows/ci-cd.yml`：

```yaml
name: App CI/CD

on:
  pull_request:
    branches: [main]
  push:
    branches: [main]
  workflow_dispatch:

permissions:
  contents: read
  packages: write

jobs:
  cicd:
    uses: renzituo96/ci-workflows/.github/workflows/spring-vue-docker-deploy.yml@v1
    with:
      app_name: <app> # 必填：全小写英文名，与 docker-compose.yml 中镜像名保持一致
      deploy_branch: main
      frontend_dir: frontend
      backend_dir: backend
      node_version: "22"
      pnpm_version: "11"
      java_version: "21"
      schema_sql: backend/src/main/resources/sql/schema.sql
      data_sql: backend/src/main/resources/sql/data.sql
      health_check_path: /api/health # 改成新项目任意免登录 GET 接口路径（留空则只测首页 /）
      health_check_keyword: '"code":200' # 改成该接口响应必含的关键字（留空则只校验 HTTP 200）
      mirror_mysql_to_ghcr: true
      enable_deploy: true # 新项目还没买服务器时可先设 false，仅跑 CI + 推镜像
    secrets:
      SERVER_HOST: ${{ secrets.SERVER_HOST }}
      SERVER_PORT: ${{ secrets.SERVER_PORT }}
      SERVER_USER: ${{ secrets.SERVER_USER }}
      SERVER_SSH_KEY: ${{ secrets.SERVER_SSH_KEY }}
      SERVER_DEPLOY_DIR: ${{ secrets.SERVER_DEPLOY_DIR }}
      PROD_ENV_FILE: ${{ secrets.PROD_ENV_FILE }}
```

#### `spring-vue-docker-deploy.yml@v1` 全量 `inputs` 参数表

| 参数 | 类型 | 必填 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- | :--- |
| `app_name` | `string` | 是 | — | 项目英文名，用于生成 GHCR 镜像名（`-backend` / `-web` / `-mysql:8.0`）与部署并发锁 |
| `deploy_branch` | `string` | 否 | `main` | 触发打镜像与生产部署的分支名 |
| `frontend_dir` | `string` | 否 | `frontend` | 前端项目目录 |
| `backend_dir` | `string` | 否 | `backend` | 后端项目目录 |
| `node_version` | `string` | 否 | `"22"` | 前端 CI 的 Node.js 版本 |
| `pnpm_version` | `string` | 否 | `"11"` | 前端 CI 的 pnpm 版本 |
| `java_version` | `string` | 否 | `"21"` | 后端 CI 的 Temurin JDK 版本 |
| `schema_sql` | `string` | 否 | `backend/src/main/resources/sql/schema.sql` | 建表 SQL 路径；填 `""` 跳过 |
| `data_sql` | `string` | 否 | `backend/src/main/resources/sql/data.sql` | 初始数据 SQL 路径；填 `""` 跳过 |
| `health_check_path` | `string` | 否 | `/api/categories/tree` | 部署后验证的后端接口路径；填 `""` 则仅验首页 `/` |
| `health_check_keyword` | `string` | 否 | `'"code":200'` | 接口返回需包含的固定字符串；填 `""` 仅验 HTTP 200 |
| `mirror_mysql_to_ghcr` | `boolean` | 否 | `true` | 是否自动将 `mysql:8.0` 转存到 GHCR（国内机房强烈建议 `true`） |
| `enable_deploy` | `boolean` | 否 | `true` | 是否执行 SSH 部署阶段 |

---

### 3.3 在 GitHub 仓库配置 6 个 Secrets

进入新项目 GitHub 仓库 → **Settings** → **Secrets and variables** → **Actions** → 依次点击 **New repository secret**：

| Secret 名称 | 填写示例 | 说明 |
| :--- | :--- | :--- |
| `SERVER_HOST` | `1.2.3.4` | 云服务器真实公网 IP（若套 Cloudflare 代理，务必填源站 IP） |
| `SERVER_PORT` | `22` | SSH 端口，留空默认 `22` |
| `SERVER_USER` | `root` 或 `ubuntu` | 第 2.1 步确认的服务器登录用户 |
| `SERVER_SSH_KEY` | `-----BEGIN OPENSSH PRIVATE KEY-----...` | 第 2.2 步生成的完整私钥（含首尾行，不要粘贴成 `.pub` 公钥） |
| `SERVER_DEPLOY_DIR` | `/root/<app>` 或 `/home/ubuntu/<app>` | 建议放当前用户家目录下，CI 自动 `mkdir -p`，无权限报错 |
| `PROD_ENV_FILE` | 见下方模板（多行粘贴） | 每次部署通过 Base64 自动写入服务器 `.env`（权限 `600`） |

**`PROD_ENV_FILE` 标准模板**：

```dotenv
MYSQL_ROOT_PASSWORD=16位以上纯字母数字强密码
MINISHOP_JWT_SECRET=32位以上纯字母数字强密钥
MINISHOP_CORS_ORIGINS=http://你的服务器公网IP
WEB_PORT=80
MYSQL_PORT=3306
JAVA_OPTS=-Xms128m -Xmx384m -XX:+UseSerialGC
```

> **防踩坑规范**：
> 1. 密码与密钥请使用**纯字母 + 数字**（可用 `openssl rand -hex 24` 生成），**不要含 `$` 符号**，避免 Docker Compose 读取 `.env` 时误触发变量插值。
> 2. **切勿将本地 `.env` 提交到公开 Git 仓库**（一旦提交，即便后续删除也会留在 Git 历史中，必须立即轮换泄露密钥）。

---

### 3.4 推送触发首次全自动部署

```powershell
git add .dockerignore Dockerfile.backend Dockerfile.web docker-compose.yml nginx.conf .github/workflows/ci-cd.yml
git commit -m "ci: setup reusable full-auto Docker + GHCR CI/CD"
git push origin main
```

进入仓库 **Actions** 页面，确认 4 个阶段依次变绿：
1. `cicd / Frontend CI (TypeCheck & Build)`
2. `cicd / Backend CI (MySQL 8 Integration Tests)`
3. `cicd / Build & Push Docker Images`
4. `cicd / Deploy Images to Production`（日志出现 `Health check passed on attempt X!`）

浏览器打开 `http://你的服务器公网IP` 验证页面与接口正常。

---

### 3.5 收尾：GHCR 包可见性与 `main` 分支保护

1. **设置 GHCR 镜像可见性（可选，方便手动回滚）**：
   - 公开项目且镜像不含 `.env` 密钥时，可在仓库主页右侧 **Packages** 分别点进 `<app>-backend`、`<app>-web` → **Package settings** → **Change visibility** → 设为 **Public**。
2. **开启 `main` 分支保护（团队规范推荐）**：
   - 进入仓库 **Settings** → **Branches** → **Add branch protection rule**，Branch name pattern 填 `main`。
   - 勾选 **Require a pull request before merging** 和 **Require status checks to pass before merging**，选中 `Frontend CI (TypeCheck & Build)` 与 `Backend CI (MySQL 8 Integration Tests)` 并保存。

---

## 四、日常运维、Navicat 管库与安全操作

### 4.1 Navicat 通过 SSH 隧道安全连接线上 MySQL

1. 打开 Navicat → **新建连接 → MySQL**。
2. 切到 **SSH** 标签页，勾选 **使用 SSH 通道**：
   - 主机：云服务器公网 IP
   - 端口：`22`
   - 用户名：服务器登录用户（如 `root` / `ubuntu`）
   - 验证方法：服务器登录密码或 SSH 私钥
3. 切回 **常规** 标签页：
   - 主机：`127.0.0.1`（必须填本机回环地址，不要填公网 IP）
   - 端口：`3306`（如一机多项目改了 `MYSQL_PORT`，填对应端口）
   - 用户名：`root`
   - 密码：`PROD_ENV_FILE` 里的 `MYSQL_ROOT_PASSWORD`
4. 点击 **测试连接**，通过后即可直接维护线上库表与数据。

### 4.2 安全修改线上管理员密码（BCrypt + 强制旧 Token 失效）

公开仓库里的演示数据 `data.sql` 包含默认弱密码（如 `123456`），首次上线后务必立即修改：

- **方式 A（推荐，应用自带改密功能）**：直接登录管理后台用户管理页面修改 `admin` 密码，后端自动加密并递增 `token_version`。
- **方式 B（通过 Navicat 离线改库）**：
  1. 在服务器上离线生成 BCrypt（强度 10）密文（使用系统 `apt` 走国内内网源，不依赖 Docker Hub）：
     ```bash
     apt-get update && apt-get install -y apache2-utils
     htpasswd -nbBC 10 "" '你的新强密码' | cut -d: -f2 | sed 's/2y/2a/'
     ```
  2. 复制输出的 60 位 `$2a$10$...` 密文，在 Navicat 执行（同时递增 `token_version` 使已签发的旧管理员 JWT 立即作废）：
     ```sql
     UPDATE shop.sys_user
     SET password = '粘贴60位$2a$10$密文',
         token_version = COALESCE(token_version, 0) + 1,
         update_time = NOW()
     WHERE username = 'admin';
     ```

### 4.3 更新 Secrets 后如何生效

- **修改或新增 GitHub Secrets 不会自动触发流水线。**
- 修改 `PROD_ENV_FILE` 等已有 Secret 后，进入仓库 **Actions** → 选择对应工作流 → 点击右侧 **Run workflow** 手动触发一次，流水线会自动下发新 `.env` 并重建应用容器。
- **注意**：如需修改已有数据库的 `MYSQL_ROOT_PASSWORD`，必须先在 Navicat 中执行 `ALTER USER 'root'@'%' IDENTIFIED BY '新密码'; FLUSH PRIVILEGES;`，再同步更新 `PROD_ENV_FILE` 并重跑部署。

### 4.4 镜像版本管理与秒级回滚

每次发版都会在 GHCR 保留不可变版本标签 `sha-<7位commit哈希>`（可在仓库右侧 **Packages** 查看历史版本）。若线上新版出现异常，登录服务器 1 行命令秒级回退到旧版本：

```bash
cd ~/你的部署目录
IMAGE_TAG=sha-旧版本哈希 docker compose up -d --no-deps backend web
```

---

## 五、中心工作流维护与一机多项目扩展

### 5.1 升级中心工作流（`v1` 滚动更新 vs `v2`）

当你优化了 `renzituo96/ci-workflows` 里的通用流水线（例如新增钉钉/飞书通知或升级 Action 版本）：

- **向后兼容的小升级**（让所有引用 `@v1` 的项目立刻同步受益）：
  ```powershell
  cd F:\ci&cd\ci-workflows
  git add .
  git commit -m "feat: add deployment notification"
  git push origin main
  git tag -f v1
  git push -f origin v1
  ```
- **破坏性大改**（改了参数名或结构，避免影响老项目）：
  ```powershell
  git tag v2
  git push origin v2
  ```
  老项目继续稳定运行在 `@v1`，新项目引用 `@v2`。

### 5.2 一台云服务器部署多个项目的端口规划

如果多个项目共用同一台云服务器，注意避免端口和目录冲突：

| 项目 | `SERVER_DEPLOY_DIR` | `WEB_PORT` | `MYSQL_PORT`（仅绑 `127.0.0.1`） |
| :--- | :--- | :--- | :--- |
| 项目 1（`minishop`） | `/root/minishop` | `8081`（或独享时 `80`） | `3306` |
| 项目 2（`myblog`） | `/root/myblog` | `8082` | `3307` |
| 统一入口（进阶） | 宿主机装 **Caddy** 或 **Nginx** 占住 `80/443` | 按域名分别反代到 `127.0.0.1:8081`、`127.0.0.1:8082` 并自动签发 HTTPS 证书 | — |

---

## 六、实战 8 大高频踩坑与排错速查表

以下问题均在本次真实部署中踩过并已验证根治方案：

| # | 报错现象 | 根本原因 | 标准解法 |
| :--- | :--- | :--- | :--- |
| 1 | `Error [ERR_UNKNOWN_BUILTIN_MODULE]: No such built-in module: node:sqlite` | pnpm 11 最低要求 Node.js v22.13+，但 CI 或 `Dockerfile.web` 使用了 Node 20 | 统一升级 `node_version: "22"` 与 `FROM node:22-alpine` |
| 2 | Maven 构建报 `status code: 429, reason phrase: Too Many Requests` | GitHub Actions 共享出口 IP 访问 `repo.maven.apache.org` 被限流 | 在 `Dockerfile.backend` 中写入 `/tmp/settings.xml` 指向 `https://maven-central.storage-download.googleapis.com/maven2`，并用 `mvn -B -s /tmp/settings.xml` 执行 |
| 3 | `Load key ".../id_deploy": error in libcrypto` | `SERVER_SSH_KEY` 粘贴不完整、误填公钥、或带入 Windows `\r` 回车符 | 用 `ssh-keygen -y -f` 自检私钥；完整复制首尾 `BEGIN/END` 行；写入私钥时加 `tr -d '\r'` |
| 4 | `Permission denied (publickey)`（无 `libcrypto` 报错） | `SERVER_USER` 与写入 `authorized_keys` 的用户不一致、`authorized_keys` 粘行、或 `.ssh` 权限不满足 `StrictModes` | 在服务器执行 `sudo journalctl -u ssh -n 25 --no-pager` 直看 `sshd` 拒因；核对 `whoami` 与权限 `700`/`600` |
| 5 | `registry-1.docker.io:443: i/o timeout` | 国内云服务器直连 Docker Hub 超时 | 开启 `mirror_mysql_to_ghcr: true` 将 `mysql:8.0` 转存到 GHCR，服务器统一从 `ghcr.io` 拉取；服务器工具改用 `apt` 安装 |
| 6 | 网页前端静态字正常，数据库数据变成 `å¼ å°å‡¡` 乱码 | MySQL 8 Docker 初始化执行 `/docker-entrypoint-initdb.d/*.sql` 时默认按 `latin1` 客户端导入 | `schema.sql` / `data.sql` 第 1 行加 `SET NAMES utf8mb4;`，`docker-compose.yml` 加 `--skip-character-set-client-handshake`，清卷 `docker compose down -v` 重导 |
| 7 | 全新机器首次部署健康检查报 `Unknown database 'shop'`（500） | `docker-compose.yml` 缺少 `./sql:/docker-entrypoint-initdb.d:ro` 或先生成了空卷 | 保留 `./sql` 挂载与 `schema_sql`/`data_sql` 参数；若已建出空卷，**先**在服务器 `docker compose down -v` 清空卷，再推送重跑 |
| 8 | Actions 失败但已修好 Secret，不想重跑编译 | 仅部署阶段失败且前 3 个 Job 均已绿灯 | 直接在失败运行页右上角点击 **Re-run jobs → Re-run failed jobs**，20 秒内复用镜像直跑 Deploy |
