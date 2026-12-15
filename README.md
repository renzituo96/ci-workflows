# CI Workflows

个人通用 GitHub Actions 可复用工作流仓库。

## 可用工作流

- `.github/workflows/spring-vue-docker-deploy.yml`：Spring Boot + Vue + Docker Compose + GHCR 全自动 CI/CD。

## 新项目接入示例

在业务仓库新建 `.github/workflows/ci-cd.yml`，引用 `@v1` 并填入 `app_name` 等参数，再在业务仓库 Settings → Secrets 配置 `SERVER_HOST`、`SERVER_PORT`、`SERVER_USER`、`SERVER_SSH_KEY`、`SERVER_DEPLOY_DIR`、`PROD_ENV_FILE` 即可。