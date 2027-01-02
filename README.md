<img src="dm_chunqiu_v3_fix/thumbnail.png" align="right" width="170" alt="大梦春秋 V3 修正补丁 1.1.0.1">

# 大梦春秋 V3 Fix 1.1.0.1

[Steam 创意工坊](https://steamcommunity.com/sharedfiles/filedetails/?id=3865148308) · [完整更新说明](CHANGELOG.md)

适用于 **CK3 1.21.2** 和工坊版[《大梦春秋III》](https://steamcommunity.com/sharedfiles/filedetails/?id=3828404105) **1.21.2.1** 的前 770 年剧本。测试所用的母模清单为 `3569402814326791325`。

1.1.0.1 修复了部分电脑在加载牛牧等资源建筑时、进入主菜单前发生的闪退。该版本包含 1.1.0 的称王、治水、朝觐、王庭和文化修复。部分商品改由建筑自产抵扣，缺货时的税收和市场供需可能与旧版不同。

## 从旧版升级

手动安装请先将旧的 `dm_chunqiu_v3_fix` 文件夹和同名 `.mod` 文件移出 `mod` 目录，再放入新版。直接覆盖会留下旧脚本，影响母模。请保留《大梦春秋III》的文件。

## 安装

在启动器中把 **《大梦春秋III》放在上方，修正补丁放在下方**。工坊订阅和手动安装任选一种，避免同时启用两份补丁。

### Steam 订阅

1. 订阅[《大梦春秋III》](https://steamcommunity.com/sharedfiles/filedetails/?id=3828404105)和[修正补丁](https://steamcommunity.com/sharedfiles/filedetails/?id=3865148308)。
2. 在同一个播放集中启用两者，按上述顺序排列后启动游戏。

### 手动安装

1. 安装原模组，关闭游戏和启动器。
2. 下载并解压[本仓库主分支](https://github.com/youyi-x/Chunqiu-fix/archive/refs/heads/main.zip)。
3. 只将下列目录和同名 `.mod` 文件一同复制到 Windows 的 `文档/Paradox Interactive/Crusader Kings III/mod/` 下。
4. 重新打开启动器，启用本地补丁。

```text
mod/
├── dm_chunqiu_v3_fix.mod
└── dm_chunqiu_v3_fix/
    ├── descriptor.mod
    ├── common/
    ├── events/
    ├── localization/
    └── thumbnail.png
```

## 兼容性

本版面向单独使用工坊母模的玩家，请勿叠加前 636 年子模组或其他版本的 Fix。建议新开档。旧存档请先备份，已结算的事件和已经损失的给养不会追溯恢复。其他覆盖相同脚本的模组可能产生冲突。

本仓库采用手动安装版。与 Steam 版相比，目录内的 `descriptor.mod` 省去工坊编号，另附指向本地安装目录的外置描述符。两版的游戏脚本和资源相同。

感谢《大梦春秋III》制作组和所有共建者。
