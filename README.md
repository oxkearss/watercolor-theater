# 水彩小剧场 · Watercolor Theater

用一张照片画出自己的水彩头像，再让这个人走进故事。你也可以带上已有的角色图，或者直接用一句话创造主角。

<p align="center">
  <img src="docs/gallery/window.jpg" width="640" alt="窗边小剧场。主角手里攥着好几张卡，对着笔记本冒冷汗，窗边的伙伴笑着指过来，小章鱼还在递咖啡。">
</p>

<p align="center"><strong>《我就办一张卡》</strong><br>手里的卡还没理清，小海马又送来了一张。</p>

| 日常头像 | 想到个好点子 | 哇哦！ |
| :---: | :---: | :---: |
| ![浅蓝背景，主角轻扶眼镜微笑](docs/gallery/portrait.jpg) | ![主角歪头，眉毛一挑，手指扶着镜框](docs/gallery/grin.jpg) | ![主角鼓起脸颊，惊讶地嘟起嘴](docs/gallery/wow.jpg) |

上面是 KEARS 的创作样例。换成你的照片，发型、五官、衣着和小习惯就跟着你走。技能里没有预设人物，也不会给你加上示例里的眼镜和衣服标志。

[安装](#安装) · [做头像](#做头像) · [演一场](#演一场) · [建一套角色库](#建一套角色库) · [给文章配图](#给文章配图)

## 安装

把这句话发给 Codex。

```text
请用 $skill-installer 安装 https://github.com/oxkearss/watercolor-theater/tree/main/skills/watercolor-theater
```

安装后在新对话里输入 `$watercolor-theater`。找不到时重启客户端。其他支持 `SKILL.md` 的助手可以[下载仓库](https://github.com/oxkearss/watercolor-theater/archive/refs/heads/main.zip)，只把解压后的 [skills/watercolor-theater](skills/watercolor-theater) 文件夹放进技能目录。

助手需要有绘图工具才能直接出图。想保留你的长相，还要支持把参考图传给绘图工具。工具不可用时，技能可以先写分镜、提示词和附件清单。

## 做头像

附一张清晰的单人照片，或者一张已经画好的角色图。

```text
用 $watercolor-theater 给我画三张独立的方形头像。
第一张自然微笑，第二张像突然想到个鬼点子，第三张鼓腮惊讶。
保留我的脸型和发型，换表情不换人。裁成圆形后也要看得清。
```

只要一张就说「画一张适合做社交头像的水彩半身像」。不想传照片，可以描述一个虚构主角。[头像的取景和表演](skills/watercolor-theater/references/portrait.md)

## 演一场

选一张你最喜欢的头像，接着发下面这句。也可以直接附照片，从剧场开始。

```text
用 $watercolor-theater 让这张头像里的我演一场《今天一定早睡》。
我正准备合上电脑，猫爪却按住了回车键，打印机又吐出一长串纸。
我一手还捏着屏幕边缘，困得睁不开的眼睛突然瞪圆了。
画一张 16:9 的完整水彩剧照，不加台词，让人一眼看懂发生了什么。
```

头像里的眉毛只要挑一下，故事里的手、视线和道具也要跟着动。可以让搭档接戏，扩成三幅连续分镜，或把动作停在发生前一秒，做成动画首帧。[导演手册](skills/watercolor-theater/references/director.md)

## 建一套角色库

```text
用 $watercolor-theater 给我建一套可以长期连载的水彩角色库。
先画一张有童趣的全身候选，等我确认脸和比例，再做整套。
```

| 四季穿搭与多发型母版 | 六种喜剧表情母版 |
| :---: | :---: |
| ![KEARS 四季穿搭与多发型设定](docs/gallery/outfits.jpg) | ![KEARS 六种喜剧表情设定](docs/gallery/expressions.jpg) |

<p align="center">
  <img src="docs/gallery/animals.jpg" width="820" alt="12 萌物水彩动物搭档家族">
  <br><sub>水彩动物搭档家族示例：按剧情动作选角配合，给小剧场加戏</sub>
</p>

| 你会拿到什么 | 下一次怎么用 |
| --- | --- |
| 单人全身图和角色卡 | 固定脸型、发型和体态，换衣服也认得出 |
| 正面、四分之三、侧面、背面 | 换机位时对照发型和配饰方向 |
| 四季穿搭与多种发型 | 同一个人换季、出门、上班或休假 |
| 六种喜剧表情 | 从冒汗慌张到听歌偷乐，给场景挑反应 |
| 主角团、搭档比例图和动物伙伴 | 选谁登场、谁递东西、谁在旁边看热闹 |
| 三张独立头像和一张完整剧照 | 直接用作头像或第一集的画面 |

也可以只做其中一项。下次带上自己确认过的单人图和[角色卡](skills/watercolor-theater/references/character-card.md)，再说这次的故事。不同工具的角色还原程度会变化。[完整建库流程](skills/watercolor-theater/references/studio.md)

## 给文章配图

```text
用 $watercolor-theater 读完这篇教程，找一个最容易弄错的地方，
让我的角色在白底上用一个动作演清楚。告诉我插入位置。
读者需要照着点的按钮保留原截图。
```

| 白底教程拆解插图示例 | 白底多角色喜剧小剧场示例 |
| :---: | :---: |
| ![白底教程插图：聚焦关键细节与防错提醒](docs/gallery/article-demo-1.jpg) | ![白底喜剧小剧场：多角色动作演活一个故事](docs/gallery/article-demo-2.jpg) |

[看三个完整示例和常见修正方法](skills/watercolor-theater/references/scenes.md)

## 作品与许可

- 技能指令、模板和说明文字采用 [MIT 许可](LICENSE)。欢迎修改和分享，请保留许可声明。
- 本页展示的 KEARS 作品仅作效果示例，单独存放于 [docs/gallery](docs/gallery/README.md)，不属于 MIT 授权的技能素材。这些作品不会进入安装后的技能目录。
- 请使用自己有权使用的图片。不要把私人照片提交到仓库。技能不包含上传或存档脚本，在线绘图工具仍可能接收你附上的图片。
