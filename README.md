# Electron Hello World CI/CD Demo

这是一个最小可运行的 Electron 示例仓库，用来演示 Electron 在 Linux、Windows、macOS 上的 CI/CD 打包、构建产物上传，以及基于 Git tag 的 GitHub Release 自动发布。

## 功能范围

- Electron `Hello World` 最小应用
- 本地开发启动
- 本地快速打包和正式打包
- GitHub Actions 跨平台构建
- 构建产物上传为 Actions artifacts
- 默认使用国内镜像源安装 npm / Electron 相关依赖

首版刻意保持简单：

- 不做代码签名
- 不做自动更新
- 不做 GitHub Release 自动发布以外的发布能力
- 不接入 React / Vite 等额外前端框架

## 项目结构

```text
.
├─ .github/
│  └─ workflows/
│     └─ build.yml
├─ .npmrc
├─ index.html
├─ main.js
├─ package-lock.json
├─ package.json
├─ preload.js
└─ README.md
```

## 国内镜像配置

项目根目录提供了 `.npmrc`，默认使用 `npmmirror`：

- npm registry: `https://registry.npmmirror.com/`
- Electron mirror: `https://npmmirror.com/mirrors/electron/`
- electron-builder binaries mirror: `https://npmmirror.com/mirrors/electron-builder-binaries/`

这意味着无论你本地执行 `npm install` / `npm run dist`，还是 GitHub Actions 执行 `npm ci`，都会优先走国内镜像。

说明：`npm install` 时如果出现 `Unknown project config` 警告，这是 npm 对自定义配置键的提示，不影响 Electron 和 electron-builder 实际读取镜像地址。

## 本地运行

建议使用 Node.js `20.x`。

```bash
npm install
npm run dev
```

运行后会打开一个本地窗口，页面显示 `Hello World`。

## 本地打包

快速打包目录产物：

```bash
npm run pack
```

生成正式分发产物：

```bash
npm run dist
```

默认输出目录为 `dist/`。

对应平台默认目标：

- Windows: `nsis`
- macOS: `dmg`
- Linux: `AppImage`

说明：macOS 产物默认是未签名的，只用于验证跨平台打包链路。

## GitHub Actions

工作流文件位于：

`.github/workflows/build.yml`

默认触发方式：

- 推送到 `main`
- 推送版本 tag，例如 `v1.0.0`
- 手动触发 `workflow_dispatch`

流水线会在以下 runner 上执行：

- `ubuntu-latest`
- `windows-latest`
- `macos-latest`

每个平台都会执行：

```bash
npm ci
npm run dist
```

工作流里也显式设置了 Electron 和 electron-builder 的镜像环境变量，避免 CI 环境忽略本地 npm 配置。

### 当前 CI 和 Release 的分工

- `push main`：执行三平台构建，并上传 Actions artifacts
- `push v* tag`：先校验 tag 和 `package.json` 版本一致，再执行三平台构建，最后自动创建 GitHub Release 并上传安装包
- `workflow_dispatch`：手动执行构建，不自动创建 Release

### 自动发版规则

当前仓库已经支持“推 tag 自动发 GitHub Release”。

版本规则固定为：

- git tag 使用 `vX.Y.Z` 格式，例如 `v1.0.0`
- `package.json` 中的 `version` 必须是对应的 `X.Y.Z`

如果 tag 和 `package.json` 版本不一致，工作流会直接失败，不会创建 Release。

最小发版流程：

```bash
npm version 1.0.1 --no-git-tag-version
git add package.json package-lock.json
git commit -m "release: v1.0.1"
git tag v1.0.1
git push origin main
git push origin v1.0.1
```

当 `v1.0.1` 被 push 到 GitHub 后，Actions 会：

- 在 Windows / macOS / Linux 上并行打包
- 自动创建名为 `v1.0.1` 的 GitHub Release
- 自动生成 release notes
- 上传 `.exe`、`.dmg`、`.AppImage` 到 Release assets

## 当前验证结果

当前仓库已经在本机 Windows 环境完成过一次：

- `npm install`
- `npm run dist`

并成功生成了 Windows 的 NSIS 安装包。

## 后续扩展方向

如果后面要升级成可正式发布的 Electron CI/CD，可以继续加入：

- Windows 代码签名
- macOS 签名和 notarization
- 自动更新
- 多环境构建参数
- prerelease / 正式版分流