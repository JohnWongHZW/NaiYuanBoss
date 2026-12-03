# NaiYuanBoss 交付日志

**原作者** JohnWong  
**接续开发** Gemini  
**交付日期** 2026-12-02  
**目标版本** Minecraft Java 版 26.2–26.3

## 项目简介

NaiYuanBoss 是一个三合一 Boss 资源包，将监守者、末影龙和凋灵重绘为粉色美西螈奶龙，并搭配奶龙笑声和粉色攻击特效。设计上以弧形眯眼、张嘴大笑、深玫色外鳃和奶白腹部作为辨识点。面部以柔和的明暗塑形，肩部、翼骨、肋骨、鳃和斑纹延续《我的世界》的块状质感。

当前版本沿用游戏原版的模型、UV 和动画。修改范围集中在实体贴图、可由资源包覆盖的粒子素材与声音事件。接手时可以从 ZIP 内的成品 PNG、OGG 和 JSON 入手。玩家安装说明见 [README.md](README.md)。

## 已交付内容

| 对象 | 材质与特效 | 声音设计 |
| --- | --- | --- |
| 监守者 | 三叉外鳃、奶白腹部、心跳和发光叠层、16 帧粉色声波粒子 | 完整大笑用于咆哮，受击、脚步和心跳使用较短的采样 |
| 末影龙 | 粉色翼膜、头侧鳃纹、尾鳍纹、眼睛发光层、死亡消散遮罩、粉色龙火球和玫红龙息 | 偏高音色，覆盖吼叫、拍翅、射击、受伤、死亡和龙火球命中等事件 |
| 凋灵 | 粉色三头笑脸、鳃纹、蓄力状态贴图、护甲叠层和飞行头颅 | 召唤时使用三层叠加的低音笑声，射击和受伤用短采样 |

笑声采样参考了[《大笑奶龙》演示视频](https://www.bilibili.com/video/BV1xJAkznEt4/)，不同事件使用了分段、音高调整和音量处理。凋灵召唤另加了叠音。

## 关键文件

| 路径 | 用途 |
| --- | --- |
| `pack.mcmeta`、`pack.png` | 资源包描述、作者、兼容范围和图标。格式范围为 `[88, 0]` 至 `[97, 1]` |
| `assets/minecraft/textures/entity/warden/` | 监守者主体 `warden.png` 及生物发光、心跳、两组脉动斑点叠层 |
| `assets/minecraft/textures/entity/enderdragon/` | `dragon.png`、`dragon_eyes.png`、`dragon_exploding.png`、`dragon_fireball.png` |
| `assets/minecraft/textures/entity/wither/` | `wither.png`、`wither_invulnerable.png`、`wither_armor.png` |
| `assets/minecraft/textures/particle/sonic_boom_*.png` | 监守者声波的 16 张逐帧贴图 |
| `assets/minecraft/particles/dragon_breath.json` | 龙息粒子定义，引用 `assets/naiyuanboss/textures/particle/` 下的 3 张贴图 |
| `assets/minecraft/sounds.json` | 33 个 Boss 相关事件和 3 个鹦鹉模仿事件，共 36 条声音定义 |
| `assets/naiyuanboss/sounds/` | 23 个 Ogg Vorbis 音频，按 `warden/`、`dragon/`、`wither/` 存放 |

## 修改要点

- 主贴图为 1024 × 1024 PNG，导出时保持 UV 排布、画布比例和有效 Alpha。连同关联叠层一起检查，尤其是末影龙的死亡遮罩和凋灵的蓄力、护甲状态。
- 监守者的外鳃利用原版头部触角平面。末影龙和凋灵的外鳃特征主要画在头侧，末影龙的尾鳍也是贴图效果。后续若要改变这些部位的实体轮廓，需要另行处理模型。
- 自定义贴图和音频归入 `naiyuanboss` 命名空间。原版覆盖入口位于 `assets/minecraft/`。例如 `naiyuanboss:warden/full` 对应 `assets/naiyuanboss/sounds/warden/full.ogg`。
- 新增或移动音频后，同步维护 `sounds.json` 中的资源 ID、字幕键、音量和音高。本包音频为单声道 Ogg Vorbis。三条鹦鹉条目显式引用原版声音，供鹦鹉模仿时使用。
- 调龙息颜色时要考虑游戏给粒子叠加的色调。以游戏中的龙息颜色为验收依据，并与龙火球贴图区别检查。

## 验证记录与接手顺序

交付前已检查 ZIP 完整性、JSON 解析、23 个音频文件及引用、龙息粒子路径和两版的资源包格式范围。贴图曾按原版 UV 检查，并制作过模型渲染预览。两版游戏内实测待完成。

1. 将 ZIP 放入 Java 26.2 和 26.3 的 `resourcepacks`，分别启用，确认资源可加载并检查客户端日志。
2. 在测试世界查看三只 Boss 的正脸和动画。观察监守者的声波与弱光叠层、末影龙的喷吐和死亡阶段，以及凋灵蓄力、半血护甲与头颅投射物。
3. 核对主要攻击与召唤笑声的触发时机、音量和字幕。修改后重新检查 `sounds.json` 的音频文件引用及龙息粒子路径，并将 `pack.mcmeta` 保持在 ZIP 根目录。
