# doom.consumable · 自定义物品的使用次数与返还规则

一枚苹果可以吃五次，最后一次吃完变成金苹果。地图作者把这些规则写进物品的 `minecraft:custom_data.dc`，数据包在玩家使用物品后更新剩余次数，并按配置返还物品。

[English](README.en.md) · [许可条款](LICENSE)


## 安装与试用

[下载 v0.1.0-beta.3](dist/doom.consumable-v0.1.0-beta.3.zip) 和依赖库 [doom.library](https://github.com/Doom-Flare/doom.library)。将两个包分别解压到同一世界的 `datapacks/`，执行 `/reload` 和 `/datapack list enabled`。两个目录下都应直接包含 `pack.mcmeta` 和 `data/`。

本分支的压缩包包含修订文档。校验时使用同一分支的清单。当前版本处于 Beta 阶段，包内声明的数据包格式范围为 48–82。建议在测试存档中验证物品行为，升级前备份现有物品和玩家数据。

用下面的命令取得[限次苹果](data/doom.consumable/loot_table/items/limited_apple.json)。让玩家在可以进食的状态下完成一次食用，再检查剩余次数。

```mcfunction
/loot give @s loot doom.consumable:items/limited_apple
```

示例中的 `detect: "consume"` 表示食用完成时触发。`max_uses` 和 `current_uses` 初始值都是 5。最后一次使用后，`remainder` 决定返还哪种物品。普通苹果没有这组字段，测试时请使用命令给出的样品。

## 选择接入方式

| 需求 | 参考实现 | 需要验证的行为 |
|---|---|---|
| 限次放置方块 | [萤石](data/doom.consumable/loot_table/items/limited_glowstone.json) | 放置失败时是否扣次，切换快捷栏后返还到哪一格 |
| 物品随时间恢复 | [恢复道具](data/doom.consumable/loot_table/items/recover_heart.json) | 达到上限后是否停止恢复 |
| 投掷物 | [雪球](data/doom.consumable/loot_table/items/limited_snowball.json) | 连续投掷时每次只结算一次 |
| 抛竿、收竿 | [测试鱼竿](data/doom.consumable/loot_table/items/test_rod.json) | 鱼漂离开已加载区块后能否正确结束 |
| 方块交互冷却 | [设备说明](docs/技术档案-方块冷却闸门-20261001.md) | 相邻设备和多人同时操作时的计时范围 |

## 调试

出现重复返还或次数异常时，请记录使用前后的物品数据、主副手、选中槽位和操作顺序。满背包会影响补箭结果。装有 `doom.log` 时可查看 `E201`，它提示处理过程中检测到残留的共享上下文。

回归测试需要另装 `doom.test`。在测试世界执行 `/function doom.test:consumable`，读取 `dt.test` 中的 `#pass`、`#fail` 和 `#calls`。只查看服务端日志可能漏掉聊天栏结果。

[字段与接口](docs/技术手册-物品契约与实现.md) · [后续设计](docs/开发规划.md) · [更新记录](CHANGELOG.md) · [下载校验值](dist/SHA256SUMS.txt)
