# Sub-Store Workers

[Sub-Store](https://github.com/sub-store-org/Sub-Store) 后端的 Cloudflare Workers 移植版。

- **上游版本**：锁定在 [`.upstream-sha`](./.upstream-sha) 指定的提交（当前为 v2.44.37）。
- **移植方式**：上游业务逻辑不改动；`src/` 中的少量文件替换平台相关层（存储、HTTP、路由、脚本执行）。
- **存储**：Cloudflare KV（`SUB_STORE_DATA`）。
- **脚本执行**：QuickJS WASM 沙箱，不依赖 Workers 禁止的 `new Function` / `eval`。
- **定时任务**：Workers Cron Trigger（Gist 备份、artifacts 同步）。

## 目录结构

构建脚本要求上游源码位于本仓库的**同级**目录：

```
parent/
├── Sub-Store/          ← 上游源码（构建时自动获取）
└── substore-workers/   ← 本仓库
```

`npm run build` 会在 `../Sub-Store` 不存在时，按 `.upstream-sha` 自动克隆上游并检出对应提交。

## 构建

```bash
npm ci
npm run build      # 输出 dist/worker.js 与 dist/quickjs.wasm
```

## 部署

1. 创建 KV 命名空间，把返回的 id 填入 `wrangler.toml`：

   ```bash
   npx wrangler kv namespace create SUB_STORE_DATA
   cp wrangler.toml.example wrangler.toml   # 然后填入 id
   ```

2. 设置管理接口的路径前缀（**必做**：不设置则管理接口公开可访问）：

   ```bash
   npm run rotate-secret:sh -n <worker-name>
   ```

   脚本会生成随机前缀并直接写入 Worker Secret `SUB_STORE_FRONTEND_BACKEND_PATH`，密码不落盘。
   前端后端地址填 `https://<你的域名>/<前缀>`。

3. 部署：

   ```bash
   npx wrangler deploy
   ```

### 替换一个已有的 Worker

如果目标 Worker 名已存在且带有 Durable Objects，部署配置必须包含删除迁移，否则 Cloudflare 会拒绝
没有迁移标签的后续部署。`wrangler.toml.example` 中的示例会删除 `IndexDO` 与 `UserDO`：

```toml
[[migrations]]
tag = "v2"                                  # 每个 Worker 唯一，且必须高于既有 tag
deleted_classes = ["IndexDO", "UserDO"]     # 不可逆：会删除这些类的全部数据
```

全新部署（没有旧 Durable Objects）时请删除 `[[migrations]]` 段。

## 运行时说明

支持：订阅/组合/文件/Artifacts 的增删改查、格式转换与下载、分享令牌、Gist 备份（含 age 加密）、
Cron 同步、QuickJS Script Operator/Filter。

Workers 上不可用：

- 通过上游代理 / SOCKS5 拉取订阅（Workers 无法连接任意代理）
- UDP DNS（仅保留 DoH）
- `shoutrrr-ts` 格式的推送（HTTP URL 形式的 `SUB_STORE_PUSH_SERVICE` 可用）
- 本地文件系统相关能力

平台限制：免费版每个请求最多 50 个外部子请求；大量订阅的组合可能触顶。

## 脚本沙箱的限制

Script Operator 中可用的宿主工具（`lodash`、`ProxyUtils`、`$substore`、`b64d`/`b64e` 等）通过
QuickJS 桥接注入：

- 字符串/数字/纯数据参数与返回值可用；
- **函数不能作为参数传给宿主工具**（例如 `_.filter(list, fn)` 不会工作，请用 `proxies.filter(...)`）；
- 异步宿主函数（如 `produceArtifact`）在沙箱中不可用。

脚本出错时上游的行为是记录错误并继续返回未处理的节点（HTTP 200），本移植保持一致。

## 许可证

[AGPL-3.0](./LICENSE)。上游 Sub-Store 由 Peng-YM 及贡献者开发，同样以 AGPL-3.0 发布；
本移植基于 [yugecn/substore-workers](https://github.com/yugecn/substore-workers)（原
`Yu9191/sub-store-workers`）。详见 [NOTICE](./NOTICE)。
