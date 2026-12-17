# MC 模组崩溃档案（26.1.2 / NeoForge）

收录可复现的 Minecraft 模组崩溃案例：日志原件、最小复现步骤、根因定位与临时办法。
每个案例一条 issue，可被搜索引擎直接命中——**先看下面的崩溃签名速查表**。

## 崩溃签名速查（按日志里那串东西找）

| 日志里出现的关键字 | 说明 | 详情 |
|---|---|---|
| `0xC0000005` / `nvoglv64.dll+0x15B8C5D` | 启动 6–21 秒退出，Render thread，日志止于 `Created: ... blocks.png-atlas`，**无 crash-report、只有 hs_err** | [#1](https://github.com/req32-11/mc-mod-crash-archive/issues/1) · 复盘 [#4](https://github.com/req32-11/mc-mod-crash-archive/issues/4) |
| `plain failed to transform tools.ping` / `EXCEPTION_ACCESS_VIOLATION read from 0x0 at nvoglv64` | 同上崩溃的 hs_err 原文写法 | [#4](https://github.com/req32-11/mc-mod-crash-archive/issues/4) |
| `A node is being used after it has been destroyed` / `GridNode#getGrid` | 服务端 tick（`ServerTickPost`）flush 时读到已销毁的 AE2 节点，崩溃后「保存并退出」卡在 `Saving worlds`，只能强杀 javaw | [#5](https://github.com/req32-11/mc-mod-crash-archive/issues/5) |
| `InvalidMixinException` + `@Shadow` + `ReferenceSet` | 装配矩阵（Super Assembler Matrix）成型瞬间崩，Mixin 字段类型不匹配 | [#2](https://github.com/req32-11/mc-mod-crash-archive/issues/2) |
| `set_output_sides.png` / 输出方向面板全黑 | Applied Generators 0.3.2 GUI 贴图未打进 jar | [#3](https://github.com/req32-11/mc-mod-crash-archive/issues/3) |

**关键词全集**：`0xC0000005` `nvoglv64+0x15B8C5D` `nvoglv64.dll` `glTexSubImage2D` `blocks.png-atlas`
`Render thread` `hs_err_pid` `IllegalStateException: A node is being used after it has been destroyed`
`InvalidMixinException` `@Shadow` `ReferenceSet` `java.util.Set` `set_output_sides.png`
`A node is being used after it has been destroyed` `GridNode#getGrid` `TrafficHooks` `ServerTickPost`
`Saving worlds 卡住` `ae2trafficmonitor` `AE2 Traffic Monitor` `FireBall1725` `FireCore` `LabeledWirelessTransceiver`
`NeoForge 26.1.2` `Minecraft 26.1.2` `AE2 26.1` `ExtendedAE` `ExtendedAE_Plus` `Applied Flux` `Modern Mekanism`
`ExtendedAE#707` `too heated` `lock_reason` `ghost` `ArrivedBog593` `AssemblerGlassBakedModel#putVertex` `bab60912`

## 案例索引

| # | 模组 | 症状 | 状态 |
|---|---|---|---|
| [1](https://github.com/req32-11/mc-mod-crash-archive/issues/1) | ExtendedAE + Modern Mekanism | 启动约 20 秒后 `0xC0000005`（`nvoglv64+0x15B8C5D`） | 上游 PR #714 已修，`26.1-1.1.3` 起恢复 |
| [2](https://github.com/req32-11/mc-mod-crash-archive/issues/2) | ExtendedAE_Plus 1.6.3.1 | 装配矩阵成型即 `InvalidMixinException` | 本地两行可修（`ReferenceSet` → `java.util.Set`），上游未动 |
| [3](https://github.com/req32-11/mc-mod-crash-archive/issues/3) | AppliedGenerators 0.3.2 | 输出方向面板贴图缺失 | **已完成**，`v0.3.3` 修复 |
| [4](https://github.com/req32-11/mc-mod-crash-archive/issues/4) | ExtendedAE（复盘） | 上面 #1 的完整技术复盘：根因、PR、为何被判「不受理」 | 参考文档 |
| [5](https://github.com/req32-11/mc-mod-crash-archive/issues/5) | AE2 Traffic Monitor 26.11.0-rc.4（+FireCore 26.12.1） | 拆 ExtendedAE_Plus 无线收发器后 `IllegalStateException: A node is being used after it has been destroyed`，存档退出卡死 | **已完成**：本机自编译 guard 补丁，实测拆收发器 + 存档退出通过 |
| [6](https://github.com/req32-11/mc-mod-crash-archive/issues/6) | ExtendedAE 26.1.2 #707（处置记录） | 关闭理由「不受理自行构建」被 1.0.3 alpha 复现反证 → 官方 `too heated` 锁定 → 次日 `#714` 第三方合入修复 | 时间线存档，`ghost` 操作、`bab60912` 已修 |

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
- 遇到**没有 Java 栈、只有 hs_err** 的原生崩溃，先做 mod 二分再上报，否则维护者也无法定位。

