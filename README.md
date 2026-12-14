# MC 模组崩溃档案（26.1.2 / NeoForge）

收录可复现的 Minecraft 模组崩溃案例：日志原件、最小复现步骤、根因定位与临时办法。
每个案例一条 issue，便于引用与搜索。

**关键词**：`0xC0000005` `nvoglv64+0x15B8C5D` `glTexSubImage2D` `blocks.png-atlas`
`InvalidMixinException` `@Shadow` `NeoForge 26.1.2` `ExtendedAE` `ExtendedAE_Plus` `Modern Mekanism`

## 案例索引

| # | 模组 | 症状 | 状态 |
|---|---|---|---|
| 1 | ExtendedAE + Modern Mekanism | 启动约 20 秒后 `0xC0000005`（`nvoglv64+0x15B8C5D`） | 上游已修，等发版 |
| 2 | ExtendedAE_Plus 1.6.3.1 | 装配矩阵成型即 `InvalidMixinException` | 本地两行可修，等上游 |
| 3 | AppliedGenerators 0.3.2 | 输出方向面板贴图缺失 | 0.3.3 已修 |

## 上报模板

```text
现象：一行写清在什么版本、做什么操作、崩在哪。
最小复现：mods 列表 + 去掉哪个变量就正常。
日志：latest.log / crash-report / hs_err 原件（附 sha256）。
归属：崩溃栈里出现的包名 → 判定是哪个模组。
临时办法：能绕开的做法。
```

## 说明

- 所有日志为原件，不做截断；哈希值可用于核对。
- 涉及上游的修复会附提交号与 PR 链接，便于追溯。
