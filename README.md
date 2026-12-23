# 小芽药伴 · PICO XR

**家属分装一周的药，长者只看今天。** 在 PICO 的空间窗口里，家属可以把计划和分装草稿摆到一起，逐格核对。长者在自己的窗口打卡、查看余量，或请小芽读出下次复诊时间。

[**▶ 观看 84 秒模拟器实录**](https://babaybawangwei.github.io/Xiaoya-PICO-Showcase/)　·　[直接看双盘纠错](https://babaybawangwei.github.io/Xiaoya-PICO-Showcase/#trays)　·　[查看打卡与余量](https://babaybawangwei.github.io/Xiaoya-PICO-Showcase/#stock)

[![PICO OS 6 在同一空间展示小芽陪伴窗、家属分装台和长者今日清单](images/overview.svg)](https://babaybawangwei.github.io/Xiaoya-PICO-Showcase/)

[PICO Space Program 2026 中国区开发者大赛](https://spaceprogram-cn.picoxr.com/)参赛作品，已在 PICO Vibe Lab 中国区上架，可搜索「小芽药伴」。演示版本为 `1.0.0-rc8.0`，画面录自 PICO OS 6 模拟器。部分界面沿用开发期名称「药伴空间」。

## 左右各一颗，为什么还要核对？

下图中，周六傍晚的计划是橙色胶囊，草稿里却是绿色片剂。两边数量相同，只比总数就会漏掉这处差异。小芽药伴在每个时段按品种和数量逐项核对，左盘保留计划，右盘显示可以修改的草稿。

| 一周 28 格，每天 4 个时段 | 周六傍晚，数量相同、种类不同 |
| --- | --- |
| ![三维药盒中高亮待检查的格子](images/pillbox.svg) | ![计划中的橙色胶囊和草稿中的绿色片剂](images/trays.svg) |

视频里是另一种情况。**周四中午计划 1 片，草稿放了 2 片**。选中药格、移出多放的 1 片，两盘就对齐了。用户确认后再保存。

## 84 秒里可以看到什么

| 片段 | 可观察的操作和结果 |
| --- | --- |
| [00:00　三窗分工](https://babaybawangwei.github.io/Xiaoya-PICO-Showcase/#overview) | 家属查看整周计划，长者使用今日清单，陪伴窗切换到立体药盒。 |
| [00:18　双盘核对](https://babaybawangwei.github.io/Xiaoya-PICO-Showcase/#trays) | 选择周四中午，比较左右托盘，移出多放的一片。 |
| [00:31　复诊提醒](https://babaybawangwei.github.io/Xiaoya-PICO-Showcase/#family) | 从家庭联机入口切换到复诊记录。片中没有演示两台设备完成配对。 |
| [00:43　打卡与库存](https://babaybawangwei.github.io/Xiaoya-PICO-Showcase/#stock) | 手动记录后，今日进度从 1/4 变为 2/4，紫星片余量从 7 片变为 6 片。 |
| [00:52　问问小芽](https://babaybawangwei.github.io/Xiaoya-PICO-Showcase/#query) | 点选「下次复诊」，听小芽播报日期和时间，再与立体角色互动。 |

| 长者今日清单 | 快捷查询与播报 |
| --- | --- |
| ![今日记录为四次中的一次，展示各时段与余量](images/check-in.svg) | ![点选下次复诊后小芽播报记录中的时间](images/query.svg) |

## 三个窗口怎样共享状态

**Kotlin · Jetpack Compose · PICO Spatial SDK · Vosk**

```mermaid
flowchart TD
    A["家属分装台"] <-->|选择药格与修改草稿| S["本机共享状态"]
    B["立体陪伴窗"] <-->|左右托盘与当前药格| S
    C["长者今日"] <-->|打卡与撤销| S
    S -->|计划、余量与复诊记录| Q["只读查询"]
    V["Vosk 离线识别或点选问题"] --> Q
    Q --> R["文字回答与语音播报"]
```

- **一份草稿，两个视角。** 整周表格和立体托盘读取同一份分装草稿。切换窗口后仍能核对同一格，修改草稿时保留原计划，方便回看差异。
- **打卡可撤销。** 手动打卡同时更新今日记录和对应余量，误触后可以撤销。界面显示的是用户的记录。
- **语音只用于查询。** 应用按需加载并复用本地 Vosk 模型。新会话开始后，旧会话的回调会被丢弃。没有麦克风权限时可以点选同样的问题。录屏演示点选和播报，无法据此判断麦克风识别效果。

![小芽的立体陪伴窗口与表情互动控件](images/companion.svg)

## 演示范围

画面中的药品、用量、人物与复诊安排均为虚构示例。应用核对的是用户录入的计划和草稿，不识别实物药片，也不提供处方或诊疗建议。演示中的复诊日期来自本机记录，并未接入医院挂号系统。

本仓库仅展示交互设计、系统结构与脱敏实录。完整应用工程、签名文件和测试服务配置未公开。
