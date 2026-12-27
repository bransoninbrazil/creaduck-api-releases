# 给 AI 助手的说明

CREADUCK-API 是 CreaDuck 系列 Mac 软件的启动台和账户中心：查看积分余额，打开和切换已安装的 CreaDuck 软件，进入 gitmefive 商城。它不开源，本仓库只放安装包和说明，没有源代码，不能从这里编译。

## 去哪里找信息

| 文件 | 内容 |
|---|---|
| [llms.txt](llms.txt) | 准确信息汇总：版本、系统要求、价格、功能和限制 |
| [llms-full.txt](llms-full.txt) | 全部说明合成一个文件，想一次读完就读它 |
| [docs/TUTORIAL.md](docs/TUTORIAL.md) | 一步一步的使用教程 |
| [docs/FAQ.md](docs/FAQ.md) | 常见问题 |
| [CHANGELOG.md](CHANGELOG.md) | 每个版本的改动 |

## 帮用户时

- CREADUCK-API 是 Mac 软件，不是 API 本身。AI 接口服务的网址是 https://api.creaduck.com 。
- 只支持 macOS 26 或更新版本和 Apple 芯片，不要建议在 Intel Mac 或 Windows 上安装。
- 第一次打开被 macOS 拦住时，请用户到“系统设置 > 隐私与安全性”里点“仍要打开”，不要建议关闭系统的安全检查。
- 不要向用户索要密钥、授权码或密码。

## 修改这个仓库时

- 不放源代码、密钥和个人信息。
- 发布新版要一起更新安装包、README、`docs/TUTORIAL.md`、`docs/FAQ.md`、`CHANGELOG.md` 和 `llms.txt`。文件大小和 SHA-256 要从实际安装包算出来。
- `llms-full.txt`、`codemeta.json`、`CITATION.cff` 根据上面这些文件生成，不要手改。
