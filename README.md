# 小猪修路记 · 罗马三部曲 60 关

点一点地图，派小猪清障、修路、盖房，把路修到村口。

**在线试玩：** [https://sanguo-game.github.io/xiaozhu-xiulu/](https://sanguo-game.github.io/xiaozhu-xiulu/)

## 这是什么

《小猪修路记》是一款放在单个 HTML 文件里的浏览器益智游戏。标题画面写的是「第六版 · 三部曲 60 关」。棋盘是 10×13 的格子。你不直接操纵走路，而是点击格子，把活派给小猪：铺上还没修的路、砍倒树、采浆果和木头、过河搭桥、盖建筑、升级小猪家。资源有四种：木、粮、石、金。

每一关底部都会列出目标。60 关都要**把路修到村口**。不少关还会要求升级小猪家、盖指定建筑、攒够某种资源、修好喷泉、采小花、点亮神坛，或端掉狼窝。

进度存在本机浏览器里（`localStorage`，键名 `piggy3`）。星星用来解锁衣柜里的装扮，并累计成称号：见习修路猪、田园小工匠、大河修路官、神域开拓者、罗马总督、凯旋大传奇。

## 怎么玩

用鼠标点击或手指点按。游戏没有键盘操作。

- **点地图。** 点障碍、浆果丛、木头堆、空地或已经盖好的建筑。还走不到的格子会提示先把路清出来。这一下要花的资源会标在格子上方。
- **计时。** 普通和大人模式从你**第一次点击**才开始计时，可以先看图。轻松模式不计时。
- **小猪家。** 本关允许升级时，点家就能升。每升一级多来一只小猪，全员移速 +12%。农舍也能再添小猪，场上最多 6 只。
- **建筑。** 点空地打开建造菜单。这一关能盖哪些，由关卡数据决定。伐木场、农田、采石场、渔人码头、金矿场盖好先送 4 个对应资源，之后按秒继续产。轻松模式自动入账；普通和大人模式堆在门口，要点一下派小猪去收，门口最多堆 5 个。
- **集市**可以把任意两种资源 2 换 1。**仓库**让每次采集和收货多得 1 个。**小酒馆**花 3 份粮请一名临时帮工，待 45 秒。
- **护卫。** 护卫营盖好先来 1 名护卫，再点它可以继续练，最多 4 名（每次 2 粮 1 金，练 5 秒）。拦路的大灰狼和贪睡大熊可以用粮食打发，也可以派护卫赶走。野蛮狼王要 2 名空闲护卫，或花 6 粮 3 金。狼窝要 3 名护卫一起端。
- **水与火。** 大火和熔岩地缝要先盖水井。哨塔会让空闲护卫自动去追闯进来的狼；有水井时，护卫也会提水灭火。
- **铁匠铺**让大家干活快 25%。**鞋匠铺**大约每 18 秒做出一双加速靴：普通和大人模式要点一下才全员加速，轻松模式做好就自动穿上。
- **路上的闪光道具。** 多数关卡会在已修通的格子上刷新，约 15 秒后消失：跑得快、采得多、干得快、时间停一停、神力金斧。点亮古代神坛会给 20 秒神佑（移速、采集、干活一起加快）。
- **底部按钮。** 「衣柜」给每只小猪换衣服：草帽、碎花头巾、蝴蝶结一开始就能穿，小皇冠要 6 颗星，花环要 15 颗星。「暂停 / 继续」停下或恢复这一关。「关卡」回到选关。

### 难度

在选关界面切换。每关最多 3 星，三种难度分开记录，取最高的计入总星（满分 180）。

| 难度 | 规则 |
| --- | --- |
| 轻松 | 不计时，过关即 3 星；建筑自动收货；狼来得更慢 |
| 普通 | 按用时评星，越快星越多，超时仍可拿 1 星过关；活可以排队；产出要自己去收 |
| 大人 | 只有闲着的小猪才能接活，不能排队；右上角是离天黑还剩多久，天黑前没完成就失败；狼更凶 |

关卡默认按顺序解锁。选关页可以打开「自由试玩」，之后 60 关都能直接进。

## 关卡结构

一共 **3 部、12 章、60 关**，每章 5 关。地面会换成草地、金秋、沙漠、沼泽、冰雪或火山。第八章和第十二章的路是石板。

| 部 | 关卡 | 章节 |
| --- | --- | --- |
| 第一部 · 田园征途 | 1–20 | 田园、大河、大灰狼的森林、金秋古道 |
| 第二部 · 远征神域 | 21–40 | 黄金矿谷、迷雾沼泽、冰原雪岭、神庙圣坛 |
| 第三部 · 绝地反击 | 41–60 | 边疆烽火、熔岩裂谷、狼王前哨、罗马终章 |

后面的章节会陆续出现断桥、洪水、地缝、悬索吊桥、荆棘、雪堆、冰岩、熔岩，以及拦路的狼、老山羊、大熊和狼王。第 60 关「小猪凯旋大道」要同时升满小猪家、点亮神坛、端掉狼窝，并把路修到村口。

## 本地运行

整个游戏就是仓库根目录的 `index.html`。没有构建步骤，也没有要另外下载的图片或音频。

1. 克隆这个仓库。
2. 用浏览器直接打开 `index.html`。

也可以在仓库目录起一个静态服务器：

```bash
python3 -m http.server 8080
```

然后打开 [http://localhost:8080/](http://localhost:8080/)。

## 技术栈

- 一个 HTML 文件：页面、样式和全部脚本都在 `index.html` 里
- 原生 JavaScript（`"use strict"`），没有框架、打包器或第三方依赖
- 用 Canvas 2D 画棋盘、小猪、狼、熊和建筑；贴图是内嵌的 WebP 精灵表
- 音效用 Web Audio 振荡器当场合成，仓库里没有音频文件
- 窄屏用紧凑顶栏；宽屏时目标栏移到右侧
- 存档、星星、装扮、难度和已读提示写在浏览器 `localStorage`

## 参与贡献

欢迎提 [Issue](https://github.com/sanguo-game/xiaozhu-xiulu/issues) 和 Pull Request。关卡手感、文案、显示问题，或你玩到的情况，都可以写上来。关卡数据和游戏逻辑都在 `index.html` 里。

## 许可证

本项目以 [MIT 许可证](LICENSE) 发布。Copyright (c) 2026 Shuang Li。

---

## English

**Play online:** [https://sanguo-game.github.io/xiaozhu-xiulu/](https://sanguo-game.github.io/xiaozhu-xiulu/)

*Piggy Roadworks* (小猪修路记) is a single-file browser puzzle, labeled on the title screen as the sixth edition of a 60-level trilogy. You tap tiles on a 10×13 grid and send pigs to clear obstacles, lay road, and spend wood, food, stone, and gold. Every level asks you to **reach the village gate**. Extra goals can include upgrading the pig house, constructing specific buildings, stocking a resource, repairing a fountain, picking flowers, lighting altars, or clearing a wolf den. Progress stays in the browser (`localStorage`).

**How to play.** Click or tap only; there is no keyboard control. In Normal and Adult, the timer starts on your first click. The bottom buttons open the wardrobe, pause the level, and return to level select. Easy is untimed, always awards 3 stars, collects building output for you, and sends slower raids. Normal times the clear (faster is more stars; finishing still awards 1 star), lets jobs queue, and makes you collect output. Adult accepts a job only when a pig is free, fails the level at sunset, and sends fiercer wolves. Stars are kept per difficulty, up to 180. Levels unlock in order; free play on the level screen opens all 60.

**Levels.** Three acts, twelve chapters, five levels each:

1. Pastoral Journey (1–20): meadow, river, the wolf’s forest, autumn road
2. Expedition (21–40): gold canyon, swamp, snow ridge, temple
3. Counterattack (41–60): frontier beacons, lava rift, the wolf king’s outpost, the Roman finale

**Run locally.** Open `index.html` in a browser. There is no build and nothing to install. A static server works too: `python3 -m http.server 8080`.

**Stack.** One HTML file, vanilla JavaScript, Canvas 2D, embedded WebP sprites, sound synthesized with the Web Audio API, and `localStorage` for the save. The layout adapts to phones and wide screens.

**Contributing.** Issues and pull requests are welcome. Level data and game logic both live in `index.html`.

**License.** [MIT](LICENSE). Copyright (c) 2026 Shuang Li.
