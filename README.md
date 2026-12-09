# MHGU MHR Longsword style 崛起太刀 mod

## English

**Author** EROSBRAGI  
**Original mod** World Long Sword by Dongfang Su (东方溯)  
[Follow EROSBRAGI on Bilibili](https://space.bilibili.com/209633248)

A **Long Sword mod for MHGU Android Recomp**, adapted from Dongfang Su (东方溯)’s World Long Sword mod. It adds Rise-inspired draw double slashes, Special Sheathe, Iai follow-ups, Foresight Slash, and a Spirit Thrust into Spirit Helm Breaker route. The package includes hunter voice cues, move sound effects, and controller rumble support.

### Combo routes

| Starting move | Input and follow-up |
| --- | --- |
| Thrust, Rising Slash | Chain with `A`. `R+A` takes priority during the follow-up window. |
| Spirit Slash I → II → III → Roundslash | Chain with `R`. Foresight Slash takes priority and can cancel the remainder of Spirit Slash III after a hit. |
| Draw Double Slash | Follow with Foresight Slash, Special Sheathe, a roll, or Spirit Slash II. Foresight opens on the first hit or after the second hitbox closes if both swings miss. |
| Special Sheathe | `Y` for Small Iai, `R` for Big Iai. Press `B` after sheathing to roll out. |
| Small Iai | `R` leads to Spirit Slash II, with `R+A` Foresight Slash taking priority. |
| Successful Big Iai | Gain 15 Spirit Gauge, capped at full. After the slide, follow with Ichimonji, Special Sheathe, quick sheathe, or Spirit Thrust. |
| Failed Big Iai | `Y` for quick sheathe. |
| Ichimonji | After the horizontal cut, `R` leads to Spirit Reckoning, while `R+X` prioritizes Spirit Thrust. |
| Spirit Reckoning | A second-hit connection raises Spirit level. After that swing resolves, `Y` leads to quick sheathe (action 330). |
| Spirit Thrust | Requires a drawn sword. A hit with sufficient Spirit level leads to Spirit Helm Breaker. |

Foresight Slash requires an attack follow-up and cannot chain into itself. It normally opens on hit, or after the hitbox closes on a whiff. Successful Big Iai, successful Foresight Slash, and a landed Helm Breaker have controller rumble. Valor GP voice cues are reused for these moves and for Draw Double Slash, including on a whiff.

![Combo flowchart](combo-flowchart.png)

### Download and installation

Download the [v1.0.3 Android Recomp ZIP](https://github.com/EROSBRAGI/MHGU-MHR-Longsword-Style/releases/download/MHGU/MHGU-MHR-Longsword-Style-Android-Recomp-v1.0.3.zip).

`MHGU-MHR-Longsword-Style-Android-Recomp-v1.0.3.zip`  
SHA-256 `18c960ef08e7d45e78ebd4e12a1fd8d9d26f617a6afaf8b2b39a64d1790f0d39`

Extract the Android Recomp package. Place the mod folder that contains `romfs` in the game's `mods` directory and enable it in the mod list. Move any previous copy out of `mods` first. After updating, select **New World Style** below **Alchemy** in the Long Sword style menu. Enable this mod separately from Wilds Long Sword or other mods that replace the same Long Sword resources and plugin entry points.

## 中文

**作者** EROSBRAGI  
**原作** 东方溯的「世界太刀」模组  
[B 站关注 EROSBRAGI](https://space.bilibili.com/209633248)

这是面向 **MHGU Android Recomp** 的太刀模组。在东方溯的「世界太刀」基础上改进，加入崛起风格的拔刀二连斩、特殊纳刀、居合、见切，以及气刃突刺接气刃兜割。安装包包含人物语音、招式音效和手柄震动适配。

### 派生逻辑

| 起点 | 输入与派生 |
| --- | --- |
| 突刺、上挑 | `A` 循环互接。攻击后的派生窗口内，`R+A` 见切优先。 |
| 气刃 1 → 2 → 3 → 大回旋 | `R` 续段，`R+A` 见切优先。气刃 3 命中后可取消剩余动作。 |
| 拔刀二连斩 | 可接见切、特殊纳刀、翻滚或气刃斩 2。见切在首次命中后开放，双空挥则等第二刀判定结束。 |
| 特殊纳刀 | `Y` 小居合，`R` 大居合。纳刀完成后新按 `B` 可翻滚退出。 |
| 小居合 | `R` 接气刃斩 2，`R+A` 见切优先。 |
| 大居合成功 | 增加 15 点气刃槽，满槽封顶。位移结束后，`R` 一文字、`R+B` 特殊纳刀、`Y` 快速收刀、`R+X` 气刃突刺。 |
| 大居合失败 | `Y` 快速收刀。 |
| 一文字斩 | 横斩挥出后，`R` 接气刃无双斩，`R+X` 气刃突刺优先。 |
| 气刃无双斩 | 第二刀命中升刃。第二刀判定结束后，`Y` 接 330 号快速收刀。 |
| 气刃突刺 | 拔刀才能使用。命中且刃色满足条件后接气刃兜割。 |

见切只能从攻击派生，无法接自身。通常命中后即开放，空挥则等攻击判定结束。大居合反击成功、见切成功及兜割命中有手柄震动。勇气太刀 GP 成功语音也用于这些反馈及拔刀二连斩，拔刀二连斩空挥也会播放。

[查看派生逻辑图](combo-flowchart.png)

### 下载与安装

下载 [v1.0.3 Android Recomp 安装包](https://github.com/EROSBRAGI/MHGU-MHR-Longsword-Style/releases/download/MHGU/MHGU-MHR-Longsword-Style-Android-Recomp-v1.0.3.zip)。

`MHGU-MHR-Longsword-Style-Android-Recomp-v1.0.3.zip`  
SHA-256 `18c960ef08e7d45e78ebd4e12a1fd8d9d26f617a6afaf8b2b39a64d1790f0d39`

解压 Android Recomp 安装包，把含 `romfs` 的模组文件夹放入游戏的 `mods` 目录，并在模组列表中启用。若已安装旧版，请先把旧版移出 `mods`。更新后，在太刀风格选单里选择「炼金」下方的「新大陆风格」。荒野太刀等替换同一太刀资源和插件入口的模组须分开启用。
