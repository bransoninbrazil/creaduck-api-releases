# CREADUCK-API 常见问题

适用版本：1.0.11。一步一步的用法见[使用教程](TUTORIAL.md)。

## CREADUCK-API 是什么？

CREADUCK-API 是一款免费的 Mac 软件，是 CreaDuck 系列软件的启动台和账户中心。登录一次，就能查看积分余额，打开和切换已安装的 CreaDuck 软件，进入 gitmefive 商城。它需要 macOS 26 或更新版本和 Apple 芯片。

## CREADUCK-API 是 API 接口吗？

不是。CREADUCK-API 是 Mac 软件，AI 接口服务的网址是 https://api.creaduck.com 。在软件的“API 与文档”页可以看到接口地址和密钥末四位，接口兼容 OpenAI 格式。

## CREADUCK-API 收费吗？

软件免费。AI 用量从 CreaDuck 账户的积分里扣，1 元 = 10 积分。商城里的收费软件需要另外购买或订阅。

## CREADUCK-API 开源吗？

不开源。GitHub 仓库里只有安装包和说明，没有源代码。

## 打开时说“无法验证开发者”，是不是有问题？

安装包目前没有 Apple 开发者签名和公证，所以 macOS 会拦一次。请只从本仓库、api.creaduck.com 或 store.creaduck.com 下载。想确认文件没被改过，在“终端”里运行 `shasum -a 256`，空一格后把 dmg 拖进去再按回车，结果应该和 [README](../README.md) 里的 SHA-256 一样。

## 商城显示“连不上商城”怎么办？

CREADUCK-API 1.0.8 的商城连的是 gitmefive.com，这个网址正在暂停使用。请换成 1.0.11，它连的是 store.creaduck.com。已经换了还连不上，请检查网络后点“重试”。

## 更新后为什么要输入电脑密码？

CREADUCK-API 把日记登录用的凭据存在 macOS 的钥匙串里。安装包还没有 Apple 开发者签名，所以换新版后第一次读取时，macOS 会问一次电脑密码。这是系统的窗口，CREADUCK-API 看不到你输入的密码。

## 怎么更新 CREADUCK-API？

1.0.11 的“检查更新”按钮还不能用。请到本仓库下载新版，退出旧版后拖进“应用程序”并选择替换。登录和设置会保留。

## Intel 芯片的 Mac 或 Windows 能用吗？

不能。只支持 Apple 芯片和 macOS 26 或更新版本。

## 不登录能用吗？

可以打开已安装的软件。查看余额和从商城下载需要登录。

## 它会在我电脑上存什么、发什么出去？

电脑上保存登录密钥、设置、余额缓存、软件登记和打开次数，都在“资源库 > Application Support > CreaDuck”。发出去的是登录、余额、商城和下载请求。完整说明在软件的“设置 > 软件权限与数据说明”。

## 怎么卸载？

1. 先在“设置”里关掉“开机自动启动”和“在桌面显示余额组件”，并在“账户”页退出登录。
2. 按 ⌘Q 退出，把 CREADUCK-API 从“应用程序”拖进废纸篓。
3. “资源库 > Application Support > CreaDuck”里的文件由几款 CreaDuck 软件共用，全部卸载后再删。

---

还有问题，请写信到 business@creaduck.com。
