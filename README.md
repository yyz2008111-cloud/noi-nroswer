# 诺伊浏览器

Windows 桌面版源码快照，版本 **1.5.0-rc.2**（翻译升级候选）。

## 下载源码

下载 [诺伊浏览器-1.5.0-rc.2-GitHub公开源码.zip](./诺伊浏览器-1.5.0-rc.2-GitHub公开源码.zip) 并解压。

SHA-256：

`C581AAC2FEC4C813DF5E09B147039AE7E623BB7B8C32FBFA7CBE3960902B7182`

## 本地构建

需要 Windows 与 Node.js 22.12 或更高版本。

```powershell
npm ci
npm run typecheck
npm run build
```

这是源码快照。发布到 GitHub 不代表当前版本已通过全部发布门禁。已知限制和构建细节见源码中的 `RELEASE_GATES.md`、`UPGRADE_KNOWN_ISSUES.md` 与 `BUILD.md`。
