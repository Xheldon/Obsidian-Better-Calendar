# Better Calendar 项目协作

## 在当前设备找到项目笔记

用 Obsidian 桌面端 CLI 查询 `Xheldon` Vault 在这台机器上的根目录。

```sh
obsidian vault=Xheldon vault info=path
```

从返回的根目录按以下相对路径读写笔记。

- 项目首页 `Developer/ObsidianBetterCalendarPlugin/Better Calendar.md`
- 决策记录 `Developer/ObsidianBetterCalendarPlugin/Better Calendar 产品与技术决策.md`

## 哪些变更要记

已确定的产品方向、范围调整和影响后续开发的技术取舍，写入决策记录。一项决定被替代时，按日期或版本追加原做法、新决定和原因，保留原记录。安装、使用和构建说明在仓库的 [README](README.md) 维护。

验收时生成的报告、截图和录屏，以及调试日志和一次性试验输出，放在本机临时目录，排除在 Vault 归档和 Git 提交之外。
