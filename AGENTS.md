# Better Calendar 项目协作

## 哪些变更要记

已确定的产品方向、范围调整和影响后续开发的技术取舍，写入 Obsidian 的 `Developer/ObsidianBetterCalendarPlugin/Better Calendar 产品与技术决策.md`。一项决定被替代时，按日期或版本追加原做法、新决定和原因，保留原记录。安装、使用和构建说明在仓库的 [README](README.md) 维护。

验收时生成的报告、截图和录屏，以及调试日志和一次性试验输出，放在本机临时目录，排除在 Vault 归档和 Git 提交之外。

## 在当前设备找到项目笔记

Vault 名为 `Xheldon`，项目首页位于库内的 `Developer/ObsidianBetterCalendarPlugin/Better Calendar.md`。[在 Obsidian 中打开首页](obsidian://open?vault=Xheldon&file=Developer%2FObsidianBetterCalendarPlugin%2FBetter%20Calendar.md)

1. 如果本机已设置 `OBSIDIAN_VAULT_PATH`，将它作为 Vault 根目录，与上述库内路径拼接。
2. 桌面端可以直接运行 `obsidian vault=Xheldon read "path=Developer/ObsidianBetterCalendarPlugin/Better Calendar.md"`。需要文件系统路径时，运行 `obsidian vault=Xheldon vault info=path`。本机的库名有变化时，用 `obsidian vaults verbose` 列出已登记的库。
3. 仅使用 Headless 的设备可用 `ob sync-list-local` 找到已同步的本地库。桌面 CLI 不可用时，也可从 Obsidian 全局配置文件 `obsidian.json` 的 `vaults` 各项读取 `path`。

在候选库中按相对路径打开首页，并用首页的 `URL` 属性核对是否指向本仓库。若本机还没有可访问的项目笔记，需要接入已同步的库，或向用户确认它在当前工作区的位置。
