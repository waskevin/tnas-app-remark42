# remark42 for TerraMaster TOS

用于 TerraMaster TOS 的容器应用说明与发布准备材料。

## 应用信息

- 上游项目：https://remark42.com/
- Docker 镜像：`umputun/remark42:v1.11.3`
- 架构：linux/amd64、linux/arm64（已通过 Docker Hub 多架构标签核验）

## 运行示例

```bash
docker compose up -d
```

The compose file follows the [official Remark42 parameters](https://remark42.com/docs/configuration/parameters/): host port 10045 maps to the web server's 8080 port, `REMARK_URL` and `SECRET` are configurable environment variables, anonymous login is enabled for the precheck, and `./var` persists the Bolt database and avatars under `/srv/var`. Set a unique `REMARK_SECRET` before production use.

请按上游文档配置持久化目录和端口；仓库不包含密码、令牌或私钥。

## 状态

- 本地说明材料已准备。
- TerraMaster 审核：未提交。
- 本仓库仅用于应用说明与打包准备。
