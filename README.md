# NetScope · 应用与网站分流

[YizFFeng](https://github.com/YizFFeng)　/　[实用工具](https://github.com/YizFFeng#实用工具) · [仅限非商业使用](LICENSE)

在 Windows 上为应用或网站选择直连、代理或跟随 Clash Verge 规则。此仓库仅提供成品和校验文件，未公开应用源码。

[下载 NetScope.exe](https://github.com/YizFFeng/NetScope/releases/latest) · [v1.0.0 校验值](SHA256SUMS.txt) · [恢复默认规则](#恢复默认规则)

> 切换线路会重载运行配置，可能短暂影响连接。关闭窗口不会撤销已经应用的分流。

## 开始使用

先启动 Clash Verge 并切换到规则模式。下载 `NetScope.exe` 后，可在文件所在目录打开 PowerShell，核对输出与对应版本的校验值，再运行程序。

```powershell
Get-FileHash .\NetScope.exe -Algorithm SHA256
```

## 选择线路

应用：直接在图标卡片上按「直连」或「代理」。默认跟随 Verge 规则。代理使用窗口底部选中的组。切换组后，点击想更改的卡片上的「代理」。

找应用：打开应用后点刷新，或搜索应用名、文件名、路径。搜索包含后台进程，也可勾选显示后台应用。点「添加应用」手动选择 exe 并固定。同名的不同路径分别设置。悬停卡片上方可看完整路径，右键可复制或固定。

网站：同一域名合并成一行，保留不同子域名。支持搜索或粘贴网址回车，点直连或代理。域名规则包含子域名，更具体的域名优先，网站优先于应用。默认清除该项的单独规则，仍可能继承父域名或应用的设置。

## 恢复默认规则

将单项设为「默认」可移除它的单独规则。网站仍可能继承父域名或应用规则。要一次撤销所有分流，请在「更多」菜单选择撤销全部。取消固定只影响列表显示。

首次切换要确认，之后本次窗口内点击线路即重载运行配置，可能短暂影响现有网络及重置临时设置。原拒绝条件仍交由原规则处理。请让网站或应用重新连接。关闭窗口不撤销分流；Verge 重载后用「恢复已保存」。更多菜单可撤销全部或看连接明细。

## 连接与本地数据

卡片显示的是程序路径和已加载的分流选择，不代表已验证每条流量。应用所用的子进程、代理组实际选择、内核进程识别和 UDP 支持都可能影响实际线路。程序升级更换路径后需重新选择。程序图标仅从本机读取，读取失败时显示首字母。运行中但没有主窗口的应用可在后台列表中找，列表不等于所有已安装软件。

标准安装目录下的 Verge 生成配置只读。NetScope 只通过回环控制器 GET 读取，手动切换时 PUT /configs?force=false 重载运行配置，不修改订阅文件。内核设置和规则不一致时会停止，请刷新并检查 Verge。

本地文件 %LOCALAPPDATA%\NetScope\Desktop 下的 routes.json 记录分流，cards.json 记录手工固定的程序或网站，reports 保存脱敏报告。旧的分流文件沿用。任一项设为默认即移除单独规则；取消固定不会删除规则。

## 许可与第三方组件

**© 2026 [jufeng121](https://github.com/YizFFeng) · [Personal NC-SA 1.0](LICENSE) · 未经书面许可禁止商用**

原创部分可免费用于非商业用途，允许学习、修改和免费分享。分发改版须保留署名、标明修改、公开完整对应源码并沿用相同许可。商业授权可通过本仓库联系作者。

Non-commercial use only. Credit the author, identify changes and publish corresponding source under the same terms when sharing modifications.

仓库仅提供应用成品，未提供应用源码。PyYAML 的 MIT 声明见 PyYAML-LICENSE.txt。Python、Tcl/Tk、OpenSSL 及其他组件保留各自许可。
