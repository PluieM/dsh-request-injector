# Gitea Actions 配置说明

本目录包含 dsh-request-injector 的 Gitea Actions 工作流。当前只有 `publish.yml`：标签驱动发布到 npm registry，并在 Gitea 创建同名 Release、附带 `npm pack` 产出的 tarball。

## 工作流：`publish.yml`

- **触发**:
  - `push` 标签 `v*`（推荐）：校验、测试、打包、发布 npm、创建 Gitea Release 并上传 tarball。
  - `workflow_dispatch` 手动触发：在分支上只做校验、测试与打包，不发布 npm、不创建 Release；在标签上触发则走完整发布。
- **执行环境**：`runs-on: ubuntu-latest`，Node 24（`actions/setup-node@v4`，`registry-url: https://registry.npmjs.org`），依赖为公开的 npm 包（仅 peer `@deepseek-ai/schemastery` 及其传递依赖）。
- **步骤**：检出代码 → 安装 Node → `npm install` → `npm run lint` → `npm test` → 标签版本与 `package.json` 版本一致性校验（仅标签）→ `npm pack --pack-destination dist` → `npm publish`（仅标签，预发布版本用 `--tag next`）→ 创建 Gitea Release 并上传 tarball（仅标签）。
- **幂等重跑**：npm 上已存在同版本跳过 `npm publish`；同名 Release 已存在则复用；附件同名已存在则跳过上传。
- **权限**：job 需要 `contents: write` 以创建 Release；检出时不保留令牌（`persist-credentials: false`）。

## 启用前提

1. 在 Gitea 仓库 **设置 → 仓库 → 启用 Actions**。
2. runner 的标签需包含 `ubuntu-latest`（如默认的 `ubuntu-latest:docker://docker.gitea.com/runner-images:ubuntu-latest`）。若使用自定义标签，请把 `publish.yml` 里的 `runs-on` 改成对应标签。
3. **网络**：Gitea runner 默认从 GitHub 下载 `actions/checkout@v4` 与 `actions/setup-node@v4`；本仓库当前托管在 GitHub，若改由 Gitea 托管而 runner 处于纯内网，需要自行镜像这两个 action、提供 npm registry 访问或把 `ubuntu-latest` 指向预装 Node 24 与 npm 的镜像。
4. 仓库需在 npm 上是公开包 `dsh-request-injector`（`--access public`）。

## Secrets（Gitea 仓库 **设置 → Actions → 密钥**）

| 名称 | 是否必需 | 说明 |
| --- | --- | --- |
| `NPM_TOKEN` | 标签发布必需 | npm 访问令牌（Automation 类型），需对 `dsh-request-injector` 有发布权限。未配置时标签触发会在「发布到 npm」步骤以明确报错失败，不静默跳过 |
| `GITEA_TOKEN` | 标签发布必需（或使用 job 的 `gitea.token` 兜底） | Gitea 个人访问令牌或机器人令牌，需要 `write:repository`（创建 Release、上传附件）。工作流优先使用 `GITEA_TOKEN`，为空时回退到 `gitea.token` |

手动触发（workflow_dispatch）不会读取这些 Secrets，也未配置也能跑校验与打包。

## 发布 SOP

1. 修改 `package.json` 的 `version`（例如 `0.1.5`）并更新 `CHANGELOG.md` 的对应小节（`## 0.1.5`，Release 正文从该小节提取）。
2. `npm test` 与 `npm run lint` 本地通过。
3. 提交并推送代码到 Gitea 的 `main`。
4. 在 Gitea 页面 **标签 → 新建标签**（或命令行 `git tag v0.1.5 && git push origin v0.1.5`）。
5. 观察 Actions 中「发布」工作流：测试与打包通过后，`npm publish` 发布到 registry，并创建 Release `v0.1.5`、附件 `dsh-request-injector-0.1.5.tgz`。
6. 验证：`npm view dsh-request-injector version` 应为新版本；Gitea Release 页能看到正文与 tarball。

## 注意事项

- 标签名必须是 `v` + `package.json` 版本号（例如 `v0.1.5`）；不一致时工作流在「校验标签与 package.json 版本一致」步骤失败，不会发布。
- 预发布版本（版本号含 `-`，如 `0.2.0-rc.1`）发布时使用 npm `next` 标签，不占用 `latest`。
- 首次使用前，建议先在分支上 `workflow_dispatch` 跑一次完整校验与打包，确认 runner 网络与依赖安装正常，再打标签。
- 本仓库现有 `origin` 指向 GitHub（`https://github.com/[REDACTED:ACCOUNT]/dsh-request-injector.git`）；要让 Gitea Actions 生效，仓库需托管在 Gitea（或配置指向 Gitea 的远端并推送 `.gitea/` 目录与标签）。
- 已知未实测项：本工作流尚未在真实 Gitea runner 上执行过；YAML 解析、各 `run` 块的 `bash -n`、内嵌 Node 脚本的语法与 Release 正文提取逻辑已在本地验证，但 `npm publish`、`gitea.server_url`/`gitea.repository`/`gitea.token` 变量与 Release API 调用需在首次真实发布时观察日志确认。
- Gitea Actions 表达式上下文为 `gitea.*`（不是 `github.*`）；本工作流已全部使用 `gitea.` 前缀。
