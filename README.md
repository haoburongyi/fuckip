# fuckip

## 订阅与拉取链接

- 原样 YAML：`http://fuckipsub.zh6.cc.cd/?token=fuckip&file=fuckip.yaml`
- v2rayNG 订阅（Base64）：`http://fuckipsub.zh6.cc.cd/?token=fuckip&file=fuckip.yaml&format=v2ray`
- 明文节点列表（排查用）：`http://fuckipsub.zh6.cc.cd/?token=fuckip&file=fuckip.yaml&format=v2ray&encoding=plain`
- serv00 原样 YAML：`https://sub.zhh.serv00.net/?token=fuckip&file=fuckip.yaml`
- serv00 v2rayNG：`https://sub.zhh.serv00.net/?token=fuckip&file=fuckip.yaml&format=v2ray`
- serv00 明文节点列表（排查用）：`https://sub.zhh.serv00.net/?token=fuckip&file=fuckip.yaml&format=v2ray&encoding=plain`

## 批量修改 GitHub YAML（`modify`）

访问后会直接通过 GitHub API 提交修改 `haoburongyi/fuckip`（`main` 分支）里的 YAML，不触发下载，返回 JSON 修改摘要。

### 调用链接

- 默认改 `fuckip.yaml`（CF 直连）：`http://fuckipsub.zh6.cc.cd/?token=fuckip&modify=justin1-repair-place-famous.trycloudflare.com`
- 默认改 `fuckip.yaml`（serv00 中转）：`https://sub.zhh.serv00.net/?token=fuckip&modify=justin1-repair-place-famous.trycloudflare.com`
- 指定其他文件名：`https://sub.zhh.serv00.net/?token=fuckip&file=other.yaml&modify=新域名.trycloudflare.com`

### 修改规则与白名单

- 白名单跳过（整块不改）：Worker 顶部 `SKIP_NAMES` / `SKIP_SERVERS` 命中的节点标记为 `skipped`，当前已配置：
  - `VLESS-TCP-REALITY-VISION-53889`（`23.95.35.74`）
  - `VLESS-TCP-REALITY-VISION-53889-v6`（`2607:9d00:2000:16::7b1a:fcf8`）
- 临时隧道节点：原 `server` 以 `.trycloudflare.com` 结尾的，同步更新 `server`、`servername`、`ws-opts.headers.Host`。
- 其余非白名单节点：保留原 `server`，仅更新 `servername`、`ws-opts.headers.Host`。

### 常见参数与注意

| 参数 | 说明 |
| --- | --- |
| `format` | `yaml`（默认）或 `v2ray` |
| `encoding` | 仅 `format=v2ray` 生效：`base64`（默认）或 `plain` |
| `modify` | 传入新域名后触发写回提交；不要放进客户端订阅地址 |
| `server` / `uuid` | 仅拉取 `format=v2ray` 时可选覆盖对应字段 |

- 写回报错 `403` / `404`：检查 `GITHUB_PAT` 是否具备仓库 `Contents: Read and write`（Fine-grained）或 `repo`（Classic）权限。
- 仍返回旧报错或下载原文件：确认域名绑定的是已部署新版本的 Worker，且 `sub.zhh.serv00.net` 的 PHP `index.php` 正常透传 `QUERY_STRING`。
