# NaiYuanBoss

![NaiYuanBoss 资源包图标](pack.png)

NaiYuanBoss 是为《我的世界》Java 版制作的资源包。它把监守者、末影龙和凋灵重绘成粉色美西螈奶龙，并把部分咆哮、受伤和攻击音效换成不同长短、不同音高的笑声。三个造型都用了弧形眯眼、张嘴笑和头侧外鳃纹样，游戏中的模型、动画和战斗机制沿用原版。

## 资源包内容

| 生物 | 外观与特效 | 音效 |
| --- | --- | --- |
| **监守者（Warden）** | 三叉外鳃、奶白腹部、发光斑点与心跳叠层，声波攻击使用 16 帧粉色粒子。 | 咆哮播放完整大笑。钻出地面、受伤、脚步和心跳使用不同片段，声波蓄力和发射各有独立音效。 |
| **末影龙（Ender Dragon）** | 粉色翼膜、头侧鳃纹、尾鳍纹、发光眼睛和死亡消散贴图。龙火球换成粉色，龙息使用 3 帧玫红粒子。 | 笑声较高，覆盖低吼、拍翅、受伤、发射龙火球、龙火球命中及死亡。 |
| **凋灵（Wither）** | 三个粉色笑脸、蓄力阶段贴图、半血护甲叠层和粉色头颅投射物。 | 召唤蓄力使用三层叠加的低音笑声，射击和受伤使用短片段，死亡使用独立的收尾音效。 |

## 版本与兼容性

- 目标版本为 **Minecraft Java 版 26.2–26.3**。`pack.mcmeta` 声明的资源包格式范围为 **88.0–97.1**，与两版正式版公布的格式相符。[Java 版 26.2 更新公告](https://www.minecraft.net/en-us/article/minecraft-java-edition-26-2) · [Java 版 26.3 更新公告](https://www.minecraft.net/en-us/article/minecraft-java-edition-26-3)
- 资源包在客户端启用，无需安装模组。多人游戏中，每位想看到贴图和听到音效的玩家都可以在自己的客户端启用。
- 已检查压缩包结构、元数据、贴图尺寸和音频格式，并对照两个正式版核对了原版贴图路径、声音事件和采样引用。两个目标版本的游戏内显示和声音表现仍待实测。

## 下载与安装

1. 在游戏里打开 **选项 → 资源包 → 打开资源包文件夹**，进入当前游戏实例的 `resourcepacks` 目录。
2. 根据下载方式放入资源包。
   - 如果已有 `NaiYuanBoss.zip`，将它原样放入 `resourcepacks`。
   - 从 GitHub 下载时，在仓库首页选择 **Code → Download ZIP**。解压下载的源码包，将解压后直接包含 `pack.mcmeta` 和 `assets/` 的那一层文件夹放入 `resourcepacks`。
3. 回到游戏的资源包界面，将 **NaiYuanBoss** 从「可用」移到「已选」，然后点击「完成」。名称通常随放入的 ZIP 或文件夹名称显示。
4. 如果同时使用修改相同生物、粒子或声音的资源包，把 NaiYuanBoss 移到「已选」列表的上方，再确认游戏中的效果。

游戏会从资源包根目录读取 `pack.mcmeta`。以下是文件夹安装后的目录结构。

```text
resourcepacks/
└── NaiYuanBoss/
    ├── pack.mcmeta
    ├── pack.png
    └── assets/
```

## 目录与维护

| 路径 | 内容 |
| --- | --- |
| `pack.mcmeta`、`pack.png` | 资源包描述、格式范围和图标。 |
| `assets/minecraft/textures/entity/` | 监守者、末影龙和凋灵的主体及各状态贴图。三个主体贴图均为 1024 × 1024 PNG。 |
| `assets/minecraft/textures/particle/sonic_boom_*.png` | 监守者的 16 帧声波贴图。 |
| `assets/minecraft/particles/dragon_breath.json` | 龙息粒子的定义，引用 `assets/naiyuanboss/textures/particle/` 中的 3 张贴图。 |
| `assets/minecraft/sounds.json` | 36 条声音事件定义，包含监守者 20 条、末影龙和龙火球 7 条、凋灵 6 条、鹦鹉模仿 3 条。鹦鹉条目引用原版采样，保留原版模仿音色。 |
| `assets/naiyuanboss/sounds/` | 23 个单声道 Ogg Vorbis 文件，按 `warden/`、`dragon/` 和 `wither/` 存放。 |
| [HANDOFF.md](HANDOFF.md) | 交付记录、素材说明和游戏内验证清单。 |

原版资源的覆盖入口放在 `assets/minecraft/`，自定义的音频和龙息帧放在 `assets/naiyuanboss/`。例如，`sounds.json` 里的 `naiyuanboss:warden/full` 指向 `assets/naiyuanboss/sounds/warden/full.ogg`。替换音频时可在同一声音条目里调整音量、音高和字幕键。重绘实体时应沿用原版 UV 排布和透明通道，并同时检查发光、护甲和死亡等关联贴图。

### 打包

选中仓库根目录下的 `pack.mcmeta`、`pack.png` 和 `assets/`，将它们压缩为 `NaiYuanBoss.zip`。打开 ZIP 后应能在第一层看到这三项。资源包本身无需编译。

## 常见问题

- **游戏里找不到资源包。** 检查是否放进当前游戏实例的 `resourcepacks`，以及 `pack.mcmeta` 是否在文件夹或 ZIP 的第一层。直接从 GitHub 下载的源码 ZIP 有一层外目录，需要先解压。
- **有一部分贴图仍是原版。** 把 NaiYuanBoss 移到其他资源包上方。仍有问题时，可以暂时只启用 NaiYuanBoss，并检查客户端 `logs/latest.log` 中的资源加载信息。
- **有贴图但没听到笑声。** 检查主音量和敌对生物音量，再测试监守者咆哮、末影龙发射龙火球或凋灵召唤。若只在个别场景听不到，记录游戏版本、生物和触发动作，便于定位对应的声音事件。

## 作者与素材来源

项目作者为 **JohnWong**，笑声素材按不同事件做了分段、变调、音量调整和叠音。[B 站《大笑奶龙》参考视频](https://www.bilibili.com/video/BV1xJAkznEt4/)
