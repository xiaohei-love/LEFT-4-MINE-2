# LEFT4 MINE 2 1.21.1-3.0.0 — NeoForge Gradle 项目（反编译重建）

本工程由 `[求生之路] left2mine-1.21.1-2.0.8.jar` 反编译出的源码整理而来，目标是可直接用 Gradle 编译、打包 NeoForge 1.21.1 模组。

> 品牌说明：本工程的对外显示名称、界面文本、元数据与文档统一使用 **LEFT4 MINE 2**；工程目录、源码包、构建 JAR、徽标文件、mixin 配置文件名和预览图文件名也已使用该品牌。内部 mod id（`left2mine`）、Java 包名（`net.thecallunxz.left2mine`）、资源/数据命名空间、配置文件名、命令名（`/left2mine`）以及外部地图目录 URL 仍保留 `left2mine`，用于兼容已有存档、地图、脚本和接口。此前尝试的内部命名空间迁移已按要求回退；如需再次完整迁移，需要单独处理旧存档/目录兼容。原始 JAR、反编译源包和工程基线备份工作区 `_original-baseline/`。

## 环境要求

- **JDK 21**（NeoForge 1.21.1 要求 Java 21；Gradle 自身可用 JDK 21 运行）
- 项目自带 **Gradle Wrapper 9.5.1**（`gradlew` / `gradlew.bat`）
- 首次构建需要联网下载依赖、Minecraft/NeoForge 工件
- 建议至少预留 1~2 GB 磁盘空间；`disableRecompilation=true` 时占用明显更小

JDK 示例（PowerShell）：

```powershell
$env:JAVA_HOME = 'C:\Program Files\Java\jdk-21.0.10'
.\gradlew.bat build
```

CMD：

```bat
set JAVA_HOME=C:\Program Files\Java\jdk-21.0.10
gradlew.bat build
```

Linux/macOS：

```bash
JAVA_HOME=/path/to/jdk-21 ./gradlew build
```

构建产物：

```
build/libs/LEFT4 MINE 2-1.21.1-3.0.0.jar
```

已验证环境：Gradle 9.5.1 + JDK 21.0.10 + NeoForge 21.1.268，`build` 成功；当前产物 jar 共 3292 个条目、817 个 class（重构基线为 3276 个条目、817 个 class）。

## 运行

```powershell
.\gradlew.bat runClient
.\gradlew.bat runServer
```

首次运行会自动生成 `run/` 目录、下载/准备运行所需文件。这是反编译重建代码，游戏内行为未与原版逐一对照，正式使用前请备份存档并自行测试。

## 地图目录与“浏览地图”

- 默认地图目录地址：`https://thecallunxz.github.io/Left2Mine/catalogue.json`。它是 **GitHub Pages** 地址（仓库 `TheCallunxz/Left2Mine`），地图下载链接指向 GitHub Releases。
- 该地址已确认可访问（HTTP 200，10 张地图）。此前“无法加载地图目录”的原因不是网址失效，而是内部命名空间迁移时把目录解析字段一并改名，导致与线上目录不一致；回退后 `MapCatalogue` 恢复读取 `left2mine_min_version`，实测可解析全部 10 张地图。
- 如果本机网络无法访问 GitHub Pages，仍可能出现网络错误；可检查代理/网络，或修改 `left2mine-maps-client.toml` 中的 `mapCatalogueUrl`。

## 本次 L4D2 风格扩展（新增/变更）

- **新增枪械**：`MP5` 冲锋枪（物品 id `mp5`，50/650 弹药、伤害 26、换弹 2.85 秒、较低射速）和 `SG552` 突击步枪（物品 id `sg552`，50/360 弹药、全自动、伤害 33、换弹 3.00 秒、射速略快于 M16）。两者都直接复用原有 `GunItem` / `WeaponSpec` 枪械机制，**开火仍使用原攻击键（默认鼠标左键），换弹仍使用 R 键，没有新增或修改键位**。
  - 客户端表现：MP5 复用 `submachinegun` 的模型、动作和动画 Profile；SG552 复用 `m16rifle` 的模型、动作和动画 Profile。两者生成了独立的新贴图（对现有贴色调色）和独立音效事件（事件指向现有 SMG/M16 音频文件），因此属于**机制与数值参考 L4D2 的近似实现**，不是独立的新美术/新录音。
  - 获取：已自动进入创造模式物品栏；MP5 已加入地图补给的一级武器池，SG552 已加入二级武器池。
  - 已知差异：SG552 在 L4D2 中有瞄准镜；本次未实现开镜功能，以免改动原枪械的开火/瞄准/键位逻辑。
- **胆汁瓶/呕吐物瓶**：初始重建工程已内置 `bilejar`（Bile Bomb / 胆汁瓶），包含 BileCloud、Coated in Bile 效果、吸引感染者等 L4D2 风格逻辑，因此本次**没有重复新增同功能物品**，也未修改其行为；原有燃烧瓶（`molotov`）和土制炸弹（`pipebomb`）未做任何改动。
- **Bot**：本次没有新增任何 Bot、Bot 角色或 Bot 行为逻辑；初始工程已有的 Bot 系统保持不变。
- **主界面**：重写 `Left4Mine2TitleScreen` 为 L4D2 风格布局：全屏场景背景、左上方大型 `LEFT4 MINE 2` 徽标、左侧纵向文字菜单、红色高亮块和红色装饰线；保留单人世界、多人游戏、Mods、地图浏览、选项、退出、语言、无障碍和制作人员等原有入口。徽标保留原白字、黑边、红血迹与红 4/2 风格，并将文字改绘为 `LEFT4 MINE 2`（`textures/gui/left4mine2.png`，仍为 2000×1000）；背景沿用工程已有素材，未使用 Left 4 Dead 2 的受版权保护素材。
- **主界面音乐**：已用指定的 `far.ogg` 替换主界面音乐；游戏内资源文件名保持 `menu_music.ogg`（`assets/left2mine/sounds/music/menu_music.ogg`），`sounds.json` 的 `menu_music` 事件仍指向 `left2mine:music/menu_music`，`GameMusic` 代码未改动。
- **游戏开始音乐**：已用指定的 `5.ogg` 替换游戏开始音乐；游戏内资源文件名保持 `game_start.ogg`（`assets/left2mine/sounds/music/game_start.ogg`），`sounds.json` 的 `game_start` 事件仍指向 `left2mine:music/game_start`，`GameMusic` 代码未改动。
- **安全屋音乐**：已用指定的 `themonsterswithout_s.wav` 转为 Ogg Vorbis 后替换安全屋音乐；游戏内资源文件名保持 `saferoom.ogg`（`assets/left2mine/sounds/music/saferoom.ogg`），`sounds.json` 的 `saferoom` 事件仍指向 `left2mine:music/saferoom`，`GameMusic` 代码未改动。
- **死亡音乐**：将 `未命名混音项目 51_缩混.wav` 转为 Ogg Vorbis，替换现有 `death_music.ogg`（`assets/left2mine/sounds/music/death_music.ogg`）；`sounds.json` 的 `death_music` 事件与既有 `PLAYER_DEATH` 音效 ID 保持不变。触发规则：任意生还者角色最终死亡时，若同一维度仍有其他存活的人类玩家，则向死亡角色（若为真人）及当前存活玩家广播 `survivor_cue=DEATH`，客户端播放死亡音乐；若没有其他存活人类玩家（例如最后一名玩家死亡），则不播放，交由团灭/失败音乐接管。Bot 最终死亡且仍有存活人类玩家时也会触发。
- **团灭/WIPE 音乐（game_lose1）**：将 `未命名混音项目 5_缩混.wav` 转为 Ogg Vorbis，替换 `assets/left2mine/sounds/music/game_lose1.ogg`；资源文件名、`sounds.json` 的 `game_lose1` 事件（`WIPE`）及触发逻辑保持不变。
- **最终失败音乐（game_lose2）**：将 L4D2 的 `death.wav` 转为 Ogg Vorbis，替换 `assets/left2mine/sounds/music/game_lose2.ogg`；资源文件名、`sounds.json` 的 `game_lose2` 事件（`GAME_OVER`）及触发逻辑保持不变。
- **点击反馈音效**：将 L4D2 的 `menu_accept.wav` 转换为 Ogg Vorbis，并以 `assets/minecraft/sounds/random/click_stereo.ogg` 覆盖原版 `ui.button.click` 使用的音频文件；未修改 `sounds.json` 或 Java 代码。原版与模组按钮的点击反馈均使用该音效（如加载了覆盖同一音频的第三方资源包，则以资源包为优先）。
- **范围说明**：本次只在现有 NeoForge 1.21.1 工程上增加枪械/资源/主界面，不涉及新的方块、特殊感染者动画，也不涉及新的 Bot 内容。
- **本地化修复**：进入安全屋并关门后的提示已从硬编码英文改为翻译键 `message.left2mine.checkpoint_reached`，中文显示“暂时安全了。已到达安全屋检查点。”。
- **结算演员表本地化**：任务完成后的演员表标题原为图片 `creditstitle.png`（英文 “The survivors have escaped!”），现改为按当前语言渲染的文本，中文显示“生还者已生还！”；模板中的 “Survivors” 和 “Gameplay Stats” 标题也已改为翻译键，中文分别为“生还者”和“游戏统计”。
- **版本更新**：Mod 版本由 `1.21.1-2.0.8` 更新为 `1.21.1-3.0.0`（保留 Minecraft 1.21.1 前缀），构建产物更名为 `LEFT4 MINE 2-1.21.1-3.0.0.jar`。
- **本次验证**：`gradlew build` 成功（0 个编译错误；仅有原有的弃用/未检查警告）。产物 `build/libs/LEFT4 MINE 2-1.21.1-3.0.0.jar` 为 61,197,213 字节、3292 个条目、817 个 class，已确认包含 MP5/SG552 的模型与贴图以及新的 `LEFT4 MINE 2` 徽标，`sounds.json` 共 771 个事件。当前环境下未启动带图形界面的 Minecraft 客户端，因此主界面观感、新枪模型与音效的实机表现仍需要在本机 `runClient` 中复核。详细检查记录见 [VALIDATION.md](VALIDATION.md)。
- **数值参考**：[Left 4 Dead Wiki — H&K MP5](https://left4deadwiki.com/wiki/H%26K_MP5)、[Left 4 Dead Wiki — SG 552](https://left4deadwiki.com/wiki/SG_552)（仅参考武器定位、弹药与射速/换弹取向，未复制游戏素材）。

## 工程结构与关键配置

```
build.gradle                 ModDevGradle 构建脚本
settings.gradle              插件仓库配置
gradle.properties            neo_version、disableRecompilation 等
gradlew / gradlew.bat        Gradle Wrapper 9.5.1
gradle/wrapper/              Wrapper 配置（使用腾讯镜像 + 官方 SHA-256）
src/main/java/               反编译并修正后的 Java 源码（515 个 .java）
src/main/resources/          mods.toml、mixins 配置、assets、data 等
libs/                        可选依赖的编译期/运行期 jar
```

### NeoForge 版本

`gradle.properties`：

```properties
neo_version=21.1.268
```

原模组元数据 `src/main/resources/META-INF/neoforge.mods.toml` 中的依赖范围保持原样：

- `neoforge`：`[21.1.249,21.2)`
- `minecraft`：`[1.21.1]`
- `sodium`：可选，`[0.8.13+mc1.21.1,)`
- `iris`：可选，`[1.8.14-beta.1,)`

### 跳过 Minecraft 反编译/重编译

`gradle.properties` 默认：

```properties
disableRecompilation=true
```

- `true`：使用 NeoForge 的二进制补丁流水线，不反编译/重编译 Minecraft，构建更快、磁盘占用更小；IDE 中不会有 Minecraft 源码。
- `false`：反编译并重编译 Minecraft，IDE 可查看 Minecraft 源码，但首次构建更慢、占用大量磁盘。可在命令行覆盖：

```powershell
.\gradlew.bat build -PdisableRecompilation=false
```

### 仓库镜像

当前网络环境下 `maven.neoforged.net` 无法访问，因此工程做了镜像适配：

- 项目仓库（`build.gradle`）：BMCLAPI、ForgeCDN、Mojang Libraries、Aliyun Maven Central 镜像
- Gradle Wrapper（`gradle/wrapper/gradle-wrapper.properties`）：腾讯云 Gradle 镜像，并通过 `distributionSha256Sum` 校验官方包
- NeoForge 二进制补丁流水线需要的 `net.neoforged.installertools:binarypatcher:2.1.2:fatjar` 不在 ModDevGradle 自动生成的 NFRT 工件清单中，因此 `build.gradle` 用 `nfrtExtras` 配置预先解析并加入清单，避免 NFRT 直接连接 `maven.neoforged.net`

如果你的网络可以直连 NeoForged 官方 Maven，可以：

1. 删除 `build.gradle` 中的整个 `repositories { clear() ... }` 覆盖块，让 ModDevGradle 使用默认的官方仓库（或手动加入 `https://maven.neoforged.net/releases`、`https://maven.neoforged.net/mojang-meta` 和 `https://libraries.minecraft.net/`）。
2. 视需要清理 `settings.gradle` 中插件解析用的镜像仓库。
3. 将 Wrapper 的 `distributionUrl` 改回 `https://services.gradle.org/distributions/gradle-9.5.1-bin.zip`。

### 可选依赖 Sodium / Iris

`libs/` 中放的是原模组声明的可选依赖版本：

- `sodium-neoforge-0.8.15+mc1.21.1.jar`（外层 jar-in-jar）
- `sodium-jij/`（从 Sodium 外层 jar 中取出的内部 jar，供编译期使用；`compileOnly fileTree('libs/sodium-jij')`）
- `iris-neoforge-1.8.14-beta.1+mc1.21.1.jar`

`build.gradle` 把 Sodium/Iris 作为 `compileOnly` + `localRuntime`，产物 jar **不会**打包它们。若要升级 Sodium，需要更新外层 jar 并重新提取其 `META-INF/jarjar/*.jar` 到 `libs/sodium-jij/`。

## 反编译与修正说明

- 源码由 **Vineflower 1.10.1** 带完整依赖 classpath（Minecraft/NeoForge 合 jar、可选 mod 等）重新反编译得到，比最初不带依赖的反编译结果类型推断更准确。
- 为使反编译源码可编译，做了少量纯编译期修正，例如：
  - 为 NeoForge 事件监听 lambda 补回显式参数类型
  - 为 Mixin 类中 `(TargetType)this` 形式补 `(Object)` 中间转换
  - 修复局部变量作用域、lambda 捕获变量必须是 effectively-final、`HashMap` 泛型丢失等问题
  - 移除 `BotMoveControl` 中不可访问的 `MoveControl.Operation` import
- 原始注释、代码排版、部分局部变量名在反编译中已丢失；反编译源码不等同于作者原工程。
- 原模组元数据标注 `license="All Rights Reserved"`。本工程适合本地学习、调试和排错；再分发或公开发布需取得原作者授权。`libs/` 中的 Sodium/Iris 遵循各自许可证。
