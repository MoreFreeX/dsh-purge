# 重新打包说明（MoreFreeX 仓库版）

## 来源

- 原项目：YuJunZhiXue/dsh-purge（Apache-2.0，署名见 `NOTICE`）。原 GitHub 仓库当前返回 404，已不可见。
- 本仓库内容来自本机 DSH 已安装的 `dsh-purge@1.1.84`（原 lockfile 记录：`github:YuJunZhiXue/dsh-purge` → commit `af473428ed599d398f7ec87d7188139b2dccfd7d` 的 codeload tarball）。包内已是完整可运行的 ESM JS 源码，打包时排除了 `node_modules/`，未改动任何功能逻辑。
- 项目非原创，来自于历史原作者的某次发布，自己重新打包上传，仅为以后安装使用方便，无意侵权和掠夺任何项目成果。
- 仓库权限：public，任何设备可直接安装，无需 GitHub 账号或凭据。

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

> 仓库已公开，`api.github.com` / `codeload.github.com` 可匿名访问，插件内“一键检查更新”可用。

## 其他设备安装

无需 GitHub 账号或凭据。

### 方式 A：GitHub 直装

```powershell
# 在 DSH profile 里安装（桌面端用 --profile desktop，Web 用 --profile web）
dsh plugin --profile desktop add github:MoreFreeX/dsh-purge
# 等价于在 profile 目录下执行：
pnpm add github:MoreFreeX/dsh-purge
```

### 方式 B：codeload tarball 地址

```powershell
dsh plugin --profile desktop add https://codeload.github.com/MoreFreeX/dsh-purge/tar.gz/refs/heads/master
```

### 方式 C：本仓库 Release 的离线 tarball

```powershell
curl.exe -L -o dsh-purge-1.1.84.tgz `
  https://github.com/MoreFreeX/dsh-purge/releases/download/v1.1.84/dsh-purge-1.1.84.tgz

# 然后本地安装
dsh plugin --profile desktop add .\dsh-purge-1.1.84.tgz
```

## 重新打包（本机）

```powershell
cd <本仓库目录>
npm pack
# 产物：dsh-purge-1.1.84.tgz
```

## 构建 / 校验

```powershell
node scripts/embed-default-prompt.mjs   # 重新生成嵌入的默认提示词
node scripts/build-client.mjs           # 把 lib/redteam/client.js 嵌入 client.js
node --test                             # 运行包内测试
```
