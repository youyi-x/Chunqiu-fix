<img src="dm_chunqiu_v3_fix/thumbnail.png" align="right" width="170" alt="大梦春秋 V3 修正补丁 1.0">

# 大梦春秋 V3 Fix 1.0

[Steam 创意工坊](https://steamcommunity.com/sharedfiles/filedetails/?id=3865148308) · [下载 1.0 安装包](https://github.com/youyi-x/Chunqiu-fix/releases/download/v1.0/Chunqiu-fix-1.0.zip) · [完整更新说明](CHANGELOG.md)

适用于 **CK3 1.21.2** 和[《大梦春秋III》](https://steamcommunity.com/sharedfiles/filedetails/?id=3828404105)的前 770 年剧本。本补丁由玩家制作，需要同时启用原模组。

首版包含 11 个板块、54 条修复。主要处理冒险者补兵消耗给养却未补员、商会解散后任务仍选中空头衔、军书失效后误扣好感、首府民意未计入任官评分等问题。部分文化加成、建筑收益与疫病恢复生效后，实际游戏体验可能变化。

## 安装

在启动器中把 **《大梦春秋III》放在上方，修正补丁放在下方**。工坊订阅和手动安装任选一种，避免同时启用两份补丁。

### Steam 订阅

1. 订阅[《大梦春秋III》](https://steamcommunity.com/sharedfiles/filedetails/?id=3828404105)和[修正补丁](https://steamcommunity.com/sharedfiles/filedetails/?id=3865148308)。
2. 在同一个播放集中启用两者，按上述顺序排列后启动游戏。

### 手动安装

1. 安装原模组，关闭游戏和启动器。
2. 从 [Releases](https://github.com/youyi-x/Chunqiu-fix/releases/tag/v1.0) 下载 `Chunqiu-fix-1.0.zip`。
3. 将下列目录和同名 `.mod` 文件一同解压到 Windows 的 `文档/Paradox Interactive/Crusader Kings III/mod/` 下。直接使用仓库文件时也只需复制这两项。
4. 重新打开启动器，启用本地补丁。

```text
mod/
├── dm_chunqiu_v3_fix.mod
└── dm_chunqiu_v3_fix/
    ├── descriptor.mod
    ├── common/
    ├── events/
    └── …
```

## 兼容性

建议新开档。旧存档请先备份，已结算的事件和已经损失的给养不会追溯恢复。其他覆盖相同脚本的模组可能产生冲突。

本仓库采用手动安装版。与 Steam 版相比，目录内的 `descriptor.mod` 省去工坊编号，另附指向本地安装目录的外置描述符。两版的游戏脚本和资源相同。

感谢《大梦春秋III》制作组和所有共建者。
