# 重新打包说明（MoreFreeX 私有仓库版）

## 来源

- 原项目：YuJunZhiXue/dsh-purge（Apache-2.0，署名见 `NOTICE`）。原 GitHub 仓库当前返回 404，已不可见。
- 本仓库内容来自本机 DSH 已安装的 `dsh-purge@1.1.84`（原 lockfile 记录：`github:YuJunZhiXue/dsh-purge` → commit `af473428ed599d398f7ec87d7188139b2dccfd7d` 的 codeload tarball）。包内已是完整可运行的 ESM JS 源码，打包时排除了 `node_modules/`，未改动任何功能逻辑。
- 仓库权限：private。仅仓库所有者与被邀请的 collaborator 可访问。

## 相对原包的改动

仅改动仓库地址与元数据，未改功能：

| 位置 | 原值 | 新值 |
| --- | --- | --- |
| `package.json` `repository` / `homepage` / `bugs` | `YuJunZhiXue/dsh-purge` | `MoreFreeX/dsh-purge` |
| `package.json` `dsh.install.tarball` / `zip` / `git` | `codeload.github.com/YuJunZhiXue/dsh-purge/...` | `codeload.github.com/MoreFreeX/dsh-purge/...` |
| `lib/update.js` `REPO` 常量 | `YuJunZhiXue/dsh-purge` | `MoreFreeX/dsh-purge` |
| `lib/redteam/ui.js` 回退仓库名 | `YuJunZhiXue/dsh-purge` | `MoreFreeX/dsh-purge` |
| 三份 README 的安装/下载地址 | 指向原仓库 | 指向本仓库 |
| 三份 README 中作者署名、原仓库出处链接 | 不动 | 不动 |

> 注意：私有仓库的匿名 `api.github.com` / `codeload.github.com` 请求会返回 404。插件内的“一键检查更新”在私有仓库下没有凭据时会失败，这是预期行为；需要更新时用下面的安装命令显式重装即可。

## 其他设备安装

前提：该设备能访问这个 private 仓库（仓库所有者，或已被加为 collaborator 并用自己的 GitHub 账号授权）。

### 方式 A：GitHub 直装（git 凭据已配置）

```powershell
# 首次配置（任选其一）：
# 1) 用 gh 登录：gh auth login（选 github.com + HTTPS + 浏览器/令牌）
# 2) 或把 PAT 存进 git 凭据管理器：
#    git credential-manager store（按提示输入 Host=github.com、Username=MoreFreeX、Password=<PAT>）
# 3) 或只对当前进程用环境变量（见 REPACK.md 末尾）

# 在 DSH profile 里安装（桌面端用 --profile desktop，Web 用 --profile web）
dsh plugin --profile desktop add github:MoreFreeX/dsh-purge
# 等价于在 profile 目录下执行：
pnpm add github:MoreFreeX/dsh-purge
```

### 方式 B：本仓库 Release 的离线 tarball

```powershell
# 在有权限的设备上下载 release asset（GitHub Release 附 dsh-purge-1.1.84.tgz）
curl.exe -L -H "Authorization: Bearer <PAT>" -o dsh-purge-1.1.84.tgz `
  https://api.github.com/repos/MoreFreeX/dsh-purge/releases/assets/<ASSET_ID>

# 然后本地安装
dsh plugin --profile desktop add .\dsh-purge-1.1.84.tgz
```

### 方式 C：带 token 的 git URL（token 不落盘到仓库）

```powershell
pnpm add "git+https://x-access-token:<PAT>@github.com/MoreFreeX/dsh-purge.git"
```

> 该写法会把 token 写进 profile 的 package.json / lockfile，只建议临时使用，用完改回 `github:MoreFreeX/dsh-purge`。

## 重新打包（本机）

```powershell
cd C:\Users\Administrator\Documents\deepseek-harness\default-workspace\dsh-purge
npm pack
# 产物：dsh-purge-1.1.84.tgz
```

## 构建 / 校验

```powershell
node scripts/embed-default-prompt.mjs   # 重新生成嵌入的默认提示词
node scripts/build-client.mjs           # 把 lib/redteam/client.js 嵌入 client.js
node --test                             # 运行包内测试
```
