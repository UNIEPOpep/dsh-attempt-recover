# 发布清单

这份文档是给维护者的。**发布是不可逆的**：npm 上的版本一旦发布，即使 72 小时内可以 `npm unpublish`，也已经有人可能装过了。所以每一步都按顺序来。

## 0. 一次性准备

### 仓库与包名

已确定，不需要再改：

| 项 | 值 |
| --- | --- |
| 仓库 | `https://github.com/UNIEPOpep/dsh-attempt-recover` |
| npm 包名 | `@uniepopep/dsh-attempt-recover` |
| 许可证 | AGPL-3.0-only |
| 署名 | `Copyright (C) 2026 UNIEPOpep` |

`package.json` 里已经写好 `repository` / `homepage` / `bugs` / `author` / `publishConfig.access: "public"`。三处名字必须**完全一致**：

| 位置 | 值 |
| --- | --- |
| `package.json` 的 `name` | `@uniepopep/dsh-attempt-recover` |
| `cordis.patch.yml` 的 `name` | `@uniepopep/dsh-attempt-recover` |
| `client.js` 里 `__ModuleLoader__.load({ id })` | `@uniepopep/dsh-attempt-recover` |

第三条最容易漏，而且漏了**不会报错**，只会静默失效：宿主把客户端 bundle 的清单行 id 设成包名（`reconcilePackage(packageName)` → `graphRow(packageName, …)`），浏览器加载时 `arrive(row)` 用 `factories.has(row.id)` 判断"这个 bundle 注册成功了吗"；如果 bundle 注册的是短名，两边的 key 对不上，`arrive` 会一路重试到 `client-modules: could not load "…"` 然后整块前端模块不挂载。改包名时务必三处一起改，`selfcheck.mjs` 的第 71 条断言钉住了第三处。

例外：`client.js` 里的 CSS 命名空间（`style[data-plugin-css="dsh-attempt-recover"]`）与 `NS` 常量可以继续用短名，它们只是选择器字符串，不参与模块解析。

改包名或仓库地址时，这些地方要一起改（漏一处就会有死链）：

```bash
grep -rn "uniepopep\|UNIEPOpep" --include="*.md" --include="*.json" --include="*.yml" . | grep -v node_modules
```

### npm 账号与 scope

```bash
npm login
npm whoami                              # 确认身份
npm view @uniepopep/dsh-attempt-recover version   # 应返回 404，说明版本还没发过
```

scoped 包第一次发布前，scope 要么归你（`@uniepopep` 这个名字在 npm 上已注册给你），要么以公开 scope 发布。`publishConfig.access: "public"` 已经写了，scoped 包不会默认设成私有的。

## 1. 发布前检查

```bash
npm test          # 47 + 20 条断言必须全绿
npm run pack:dry  # 确认打包内容与预期一致
```

`pack:dry` 应该列出 17 个文件、约 170 KB 打包 / 248 KB 解包。当前 `files` 覆盖：两个 JS 半、`cordis.patch.yml`、两个 README、CHANGELOG、CONTRIBUTING、SECURITY、LICENSE、三张 `assets/*.png` 截图、三份 `docs/*.md`、`docs/assets/icon.png`。测试文件、`scripts/`、`.github/` 不进包 —— 它们没有运行时用途。

留意 `assets/` 里那三张截图：它们是 README 的配图，删了会造成 npm 页面上图片裂开。

### 版本号

按语义化版本改：

| 改动 | 版本 |
| --- | --- |
| 修 bug、改文案 | patch（1.0.1） |
| 加功能、加配置项 | minor（1.1.0） |
| 改加回机制、改事件语义、改最低 DSH 版本 | major（2.0.0） |

`CHANGELOG.md` 里把 `[Unreleased]` 的内容挪到新版本标题下，补上日期和对比链接。

### 文档

- `README.md` 与 `README.en.md` 同步更新（两份内容要一致，不能只更一份）
- 新增的错误码要进 `docs/troubleshooting.md` 的表格
- 改了扩展点用法要更新 `docs/architecture.md`
- 许可证相关表述改动时，`README.md`、`README.en.md`、`package.json` 的 `license` 字段、`LICENSE` 头部的署名块四处要一起看

## 2. 打 tag 与建仓库

仓库还没建的话先建，然后：

```bash
git init
git add -A
git commit -m "chore(release): dsh-attempt-recover v1.0.0"
git branch -M main
git remote add origin git@github.com:UNIEPOpep/dsh-attempt-recover.git
git push -u origin main
git tag -a v1.0.0 -m "dsh-attempt-recover v1.0.0"
git push origin v1.0.0
```

push 之后 CI 会自动跑（`.github/workflows/ci.yml`，三平台 × 两个 Node 版本）。**等 CI 绿了再建 Release** —— 发布一个 CI 红着的版本，等于让用户替你测。下一步的发布工作流自己也会再跑一遍这两套断言，但它验证的是 tag 指向的提交，不能代替 `main` 上的多平台 CI。

## 3. 发布 npm

**发布由 GitHub Release 触发，不需要在本机执行 `npm publish`。**

`.github/workflows/publish.yml` 监听 `release: published`：你在 GitHub 上把一个 Release 从草稿改成正式发布的那一刻，CI 会 checkout 该 tag、校验版本号、跑两套断言、打包，然后发布到 npm 并签名 provenance。

### 一次性配置：npm Trusted Publishing（OIDC）

**不需要也不使用 `NPM_TOKEN` secret**：工作流用 GitHub Actions 的 OIDC 身份向 npm 换取短期发布令牌，npm 侧只接受来自本仓库 `publish.yml` 的发布。

在 npmjs.com → 包 `@uniepopep/dsh-attempt-recover` → Settings → Trusted publishing 添加一条 GitHub Actions 配置，字段必须精确匹配：

| 字段 | 值 |
| --- | --- |
| Organization or user | `UNIEPOpep` |
| Repository | `dsh-attempt-recover` |
| Workflow filename | `publish.yml`（只写文件名，含扩展名） |
| Environment name | **留空** |

工作流因此在 `publish` job 上**不能写 `environment:`** —— npm 会精确比较 OIDC 的 `environment` claim，两边必须同时为空。

新建的 Trusted Publisher 配置是 **Pending validation**，必须在 2 天内完成第一次成功发布才会绑定并永久生效，超时作废（见 npm 文档 Trusted publisher configuration expiry）。首次验证可用手动触发：`dry_run=false`、`tag=v1.0.1`。

其他要点：

- 工作流已声明 `permissions: id-token: write`，这是 OIDC 的硬性前提。
- 使用 GitHub 托管 runner（`ubuntu-latest`），不自托管。
- `package.json` 的 `repository.url` 必须与 GitHub 仓库一致（当前 `git+https://github.com/UNIEPOpep/dsh-attempt-recover.git`）。
- `node-version: '24'` 与 runner 自带 npm（≥ 11.5.1）满足 Trusted Publishing 的最低版本要求；CI 进程里的 npm 会自动检测 OIDC 环境，无需再跑 `npm install -g npm`。
- 发布时 npm 会自动生成 provenance（公开仓库 + 公开包 + OIDC），显式的 `--provenance` 保留也无妨。
- dry run（手动触发时的默认值）只跑 `verify`，publish job 被整体跳过，不触达 npm 账号。

参考：[npm Trusted publishing 文档](https://docs.npmjs.com/trusted-publishers/)。

### 版本号必须与 tag 一致（硬性前置）

工作流会比对 tag 与 `package.json` 的 `version`，**不一致直接失败**：

```
::error::Tag 'v1.0.1' says 1.0.1 but package.json says 1.0.0.
```

npm 发布的是 `package.json` 里写的版本，不是 tag。两者不一致会造成「GitHub 上是 1.0.1、npm 上是 1.0.0」的漂移，而且漂移之后没有任何报错会提醒你 —— 本仓库真实发生过一次（`v1.0.1` 的 release 指向的提交里 `package.json` 仍是 `1.0.0`），所以这里做成硬失败而不是警告。

正确的发布顺序：

1. 改 `package.json` 的 `version`
2. 把 `CHANGELOG.md` 的 `[Unreleased]` 挪到 `## [新版本] - 日期` 下
3. 提交、推送、合并到 `main`
4. 打 tag：`git tag -a v1.0.1 -m "..."` → `git push origin v1.0.1`
5. 在 GitHub 上建 Release（**草稿状态可反复编辑，不触发任何发布**）
6. 点 Publish release → 工作流开始跑

`CHANGELOG.md` 里没有对应版本的小节同样会失败 —— 那个章节是 npm 页面上用户唯一能读到的变更说明。

### 预发布版本

tag 带连字符（`v1.1.0-rc.1`）或在 GitHub 上勾了 *Set as a pre-release* 时，会以 `--tag next` 发布：

```bash
npm i @uniepopep/dsh-attempt-recover@next     # 预发布
npm i @uniepopep/dsh-attempt-recover          # latest 不受影响
```

这样预发布不会顶掉 `latest`，普通用户装不到未完成的版本。

### 重跑与幂等

工作流在发布前会查这个版本是否已在 npm 上：

- **已在** → 跳过发布并输出 notice，算成功，不算失败
- **不在** → 发布，然后轮询 registry 确认版本与 `dist-tags.latest` 都已生效

所以重跑一次失败的工作流是安全的。同一个版本也永远只会有一个 tarball —— npm 不接受同版本二次发布。

### 手动验证（发布后）

工作流自己会验证，这里是你想看时的手动副本：

```bash
npm view @uniepopep/dsh-attempt-recover version
npm view @uniepopep/dsh-attempt-recover dist.tarball
npm view @uniepopep/dsh-attempt-recover dist.integrity
```

再从一个干净目录装一次，确认装出来的东西能用：

```bash
mkdir -p /tmp/verify && cd /tmp/verify
npm init -y >/dev/null
npm i @uniepopep/dsh-attempt-recover
ls node_modules/@uniepopep/dsh-attempt-recover
```

应该看到 `index.js`、`client.js`、`cordis.patch.yml`、两个 README、LICENSE、`assets/`、`docs/`。

### 手动重跑（不新建 Release）

Actions 页面选 Publish → Run workflow，填 tag，**默认 dry run**（只校验和打包，不发布）。取消勾选 `dry-run` 才会真正发布。

## 4. pnpm

不需要单独发布。pnpm 装的是同一个 npm registry，包发布后 pnpm 立刻可见：

```bash
pnpm add @uniepopep/dsh-attempt-recover --dir ~/.dsh/profiles/desktop
```

如果维护自己的 registry 镜像，记得同步 —— 那是镜像方的事，不是这里的事。

## 5. Release 正文

Release 的正文就是 npm 页面和 GitHub Releases 页上读者唯一会看的东西。草稿阶段可以随便改，**Publish 之后才会触发发布**，所以正文要在点发布之前写好。

正文取 `CHANGELOG.md` 对应段落，附上：

- 一句话说明这个版本解决什么
- 安装命令
- 破坏性改动（如果有，放最前面）

## 6. 发布后

- 在本机装一次真实版本，走一遍「失败 → 看到块 → 加回」的完整链路。测试通过不等于真机可用 —— 这个插件已经吃过一次亏（`e2e.mjs` 里临时 symlink 掩盖了模块解析失败）。
- 观察几天 issue。新用户的环境组合比你想象的多。

## 如果发错了

72 小时内可以撤：

```bash
npm unpublish @uniepopep/dsh-attempt-recover@1.0.0
```

超过 72 小时只能发一个 patch 修正。**不要**为了掩盖问题而撤一个已经有人装过的版本 —— 那会让装了的人处于更糟的状态（他们的 lockfile 指向一个不存在的包）。

## 权限与安全

- 发布走 npm Trusted Publishing（OIDC），仓库里不存任何 npm 发布 token；OIDC 的 `id-token: write` 只写在 `publish.yml` 顶层
- npm 侧 Trusted Publisher 只认 `UNIEPOpep/dsh-attempt-recover` 的 `publish.yml`，其他仓库/工作流无法冒用
- 除这条受信工作流外，在 npm 包设置里限制传统 token 的发布权限（要求 2FA 并禁止绕过 2FA 的发布）
- npm 账号开 2FA required
- 别把带 token 的 `.npmrc` 提交进仓库
- Trusted Publisher 配置与仓库 OIDC 的 `environment` 两边都为空；若以后加 GitHub Environment 保护，两处要同时改
- 首次发布必须在 Trusted Publisher 配置后 2 天内完成，否则配置过期需重建

## 许可证提醒

AGPL-3.0 对网络服务有额外要求：如果有人拿这个插件改一版并作为在线服务提供给别人用，他必须公开自己的修改。发布时不需要额外做什么，但 issue 里被问到时要能答上来 —— 直接指向 [LICENSE](../LICENSE) 第 13 节。
