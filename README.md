# Rug v1.1.0 汉化修复版（黑山老妖修改版）

> **[支持作者](https://www.workbuddy.cn/events/invite?inviteCode=49mriwm8eb)** · [WorkBuddy 邀请链接](https://www.workbuddy.cn/events/invite?inviteCode=49mriwm8eb) —— 点击登录即注册，新用户得 2000 积分，每天免费领积分，还有大模型限时免费活动。 · [AskGo AI](https://askgo.ai/) —— 国内直连 GPT / Gemini / Claude，邀请码 `Z3WD6J`，每天免费积分，填写邀请码注册额外赠送 200 积分。
> 如果这个小软件你觉得好，欢迎通过上面的链接支持汉化修复版作者（不用花钱，注册时你也会获得平台赠送的积分）。双击包内 `使用说明.html` 可打开本地网页，里面有可点击的文档目录与支持作者链接；软件内点「使用说明」会弹出入口提示。

把拟真地毯铺在桌面图标下面的 Windows 小工具。本包在原版基础上做了完整中文汉化和若干 BUG 修复，绿色免安装，解压即用。

> 修改版作者：黑山老妖  
> 抖音号：`96802655029`  
> 哔哩哔哩主页：<https://space.bilibili.com/3747568978759129/>  
> GitHub 主页：<https://github.com/SheepBMD>  
> Gitee 主页：<https://gitee.com/SheepBMD>

## 下载

两个仓库内容一致，任选其一：

- **GitHub Release 附件（推荐）**：https://github.com/SheepBMD/rug-zh-mod/releases/download/v1.1.0-zh-fix-1/Rug-v1.1.0-zh-fix-1.zip
- GitHub 仓库直链：https://github.com/SheepBMD/rug-zh-mod/raw/main/Rug-v1.1.0-%E6%B1%89%E5%8C%96%E4%BF%AE%E5%A4%8D%E7%89%88-%E9%BB%91%E5%B1%B1%E8%80%81%E5%A6%96%E4%BF%AE%E6%94%B9%E7%89%88.zip
- Gitee 仓库直链：https://gitee.com/SheepBMD/rug-zh-mod/raw/master/Rug-v1.1.0-%E6%B1%89%E5%8C%96%E4%BF%AE%E5%A4%8D%E7%89%88-%E9%BB%91%E5%B1%B1%E8%80%81%E5%A6%96%E4%BF%AE%E6%94%B9%E7%89%88.zip
- 仓库目录：https://github.com/SheepBMD/rug-zh-mod / https://gitee.com/SheepBMD/rug-zh-mod

压缩包 sha256：见仓库根目录 `SHA256SUMS.txt`  
包内 `Rug.dll` sha256：`4b5784021ed1521681b7f0f2b7b2ef561e18966ffe45ce8534539a2f70e11cd7`

## 运行要求

- Windows 10 / 11，64 位
- .NET 8 Desktop Runtime (x64)
- 支持 Direct3D 11 的显卡

## 使用方法

1. 解压到任意目录，`Rug.exe` 必须与 `rug_native.dll` 放在同一文件夹。
2. 双击 `Rug.exe`，右键托盘图标打开快捷菜单，双击托盘图标打开设置窗口。
3. 拖动地毯边缘可移动，毯面滚轮旋转，`Alt` + 滚轮调整大小。
4. 托盘菜单的「地毯」子菜单可切换 5 张内置图案和「我的地毯」。
5. 选择自己的图片会覆盖保存为同一张「我的地毯」，不会越存越多。
6. 设置窗口里的「使用说明」按钮会弹出文档入口提示；双击解压目录里的 `使用说明.html` 可打开本地网页，文档目录和支持作者链接都可以直接点击。

> 想让「扫到地毯下 / 放回图标」正常工作，需先在桌面右键 →「查看」里关闭「自动排列图标」。

## 修改内容

- 用户可见界面文本完整汉化；`Rug` / `own` 在显示层译为「地毯」/「我的地毯」，逻辑路径与注册表键值保持英文。
- 修复自选图片无限累积、选图后仍显示上一张、托盘菜单在弹出瞬间重建导致的异常。
- 修复设置窗口「使用说明」按钮的弹窗：标题栏原本显示的是长提示句、正文却只有「使用说明」四个字，现已把标题与正文归位（标题「使用说明」，正文为提示句）。
- 右键菜单「再次放下」改称「重新放下」（行为不变）；设置窗口同名按钮改称「使用说明」，点击后弹出文档入口提示，README 顶部与包内 `使用说明.html` 提供可点击的支持作者链接。
- 恢复「我的地毯」缩略图；设置窗口为 5 张内置图案 + 1 张自定义图。
- 发布包不收集任何个人信息，也不收集任何用户自定义的图片。

## 已知问题

- 托盘右键菜单可能需要多点几次；菜单贴近屏幕边缘。经核对属于原作者软件原生问题，本修改版未改触发机制和定位逻辑。
- 地毯 / 桌面偶发闪屏：疑似原版物理模拟与桌面图标扫描机制所致，本版**未作改动**，等待原作者修补。

## 许可与致谢

本软件基于 CodeBlanks 的 Rug v1.1.0（MIT License）修改而来。原作品权利归原作者所有，许可全文见压缩包内 `LICENSE-ORIGINAL-MIT.txt`；修改部分由黑山老妖制作，声明见 `LICENSE-MODIFICATION.txt`。macOS 原作与灵感来自 Artem，「把桌面扫到地毯下」创意来自 Terkel。

本修改版为个人非商业用途的本地化与缺陷修复，说明文档中包含支持作者的信息与推广链接（仅为自愿支持，软件不强制、不弹窗、不收集任何用户数据），不代表原作者立场，也不提供任何额外担保。
