# CNB 发行附件示例

诚纬报销助手在 Windows x64 自包含单文件 EXE 上跑通过此方案。以下记录该项目的做法，标签、协议和上传参数仅适用于这一示例。其他渠道按[通用流程](online-update.md)适配。

## 仓库和客户端

1. 经授权创建公开发行仓库，用 README 初始化 `main`。建立两个固定 Release 标签，`update-test` 标为预发布，`stable` 标为最新正式版。固定标签供客户端发现更新，源码版本标签仍可按版本管理。
2. 将下列清单入口和验签公钥嵌入客户端。正式版固定使用 `stable`，低版本测试客户端单独构建并指向 `update-test`。原始地址限定为本仓库、相应标签及匹配版本的文件名。该项目允许从 `cnb.cool` 经 HTTPS 跳转到 `asset.cnb.cool`。

```text
https://cnb.cool/<组织>/<仓库>/-/releases/download/<标签>/update-manifest.json
https://cnb.cool/<组织>/<仓库>/-/releases/download/<标签>/<应用名>-<版本号>-win-x64.exe
```

## 清单与产物

本地生成版本化 EXE、`SHA256SUMS.txt` 和 `update-manifest.json`。示例协议包含以下六个签名字段，按顺序取值，以 LF 连接后用 UTF-8 编码，沿用项目的 RSA/SHA-256 实现生成 `Signature`。另有 `Notes` 用于显示说明，未纳入该签名。

| 顺序 | 字段 | 取值 |
|---|---|---|
| 1 | Version | 三段式版本号 |
| 2 | Url | 对应标签下的 EXE 完整直链 |
| 3 | Sha256 | 大写十六进制摘要 |
| 4 | Architecture | `x64` |
| 5 | Channel | `stable` |
| 6 | SchemaVersion | `2` |

该项目为兼容旧客户端，两份清单的 `Channel` 都是 `stable`，靠固定路径和预发布设置隔离。保留正式清单，复制一份改为测试 URL 后用匹配已分发公钥的私钥重新签名。两处上传同一份 EXE。新项目可独立定义测试通道，确保客户端校验规则一致。

## 上传与核验

该项目曾遇到网页限制 64 MB，约 81 MB 的 EXE 改走 OpenAPI。部署时核对当前[接口说明](https://docs.cnb.build/zh/develops/openapi.html)或[流水线附件插件](https://cnb.cool/cnb/plugins/cnbcool/attachments)的限制。

1. 发布端从环境变量 `CNB_REPO_TOKEN` 读取仅限目标仓库、具备 `repo-release` 读写权限的短期令牌。API 请求带 Bearer 认证和 `Accept: application/vnd.cnb.api+json`，JSON 请求指定 `Content-Type: application/json`。
2. GET `https://api.cnb.cool/<组织>/<仓库>/-/releases`，按 `tag_name` 找到 `id`。向该地址追加 `/<id>/asset-upload-url` 发 POST，传 `asset_name`、字节数 `size`、`overwrite` 和 `ttl`。示例正式附件用 `ttl = 0`，固定清单和校验文件可覆盖。
3. 向返回的 HTTPS `upload_url` PUT 文件，使用 `application/octet-stream`，不带 API 令牌。以 API 根地址解析 `verify_url`，确认与 API 同源后带认证 POST 确认。日志隐藏令牌和临时地址。
4. 先在测试标签上传包和重签的测试清单，匿名完成[试升与回退验收](online-update.md)。正式标签依次上传同一 EXE、匿名下载核对摘要、上传校验文件、最后覆盖正式清单。更新正式发布说明并匿名回读验签。

遇到 406 先查请求头，权限不足查仓库范围和发行版读写权限，PUT 成功却看不到附件时查确认请求。新版闪现后恢复旧版时，对照助手结果和就绪标记，尤其检查是否误在 `ShowDialog()` 返回后才写标记。
