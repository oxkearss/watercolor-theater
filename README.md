# Watercolor Theater · 水彩小剧场

用一张自己的照片、一幅原创角色图，或一句人物设定，画出能在不同故事里反复登场的水彩主角。

![铜红短发的邮差把红伞让给小鸭子，自己的鼻尖却挂着雨滴](examples/postcard.png)

> **谁在淋雨？** 邮差出门送信，特地带了一把伞。一路上，只有小鸭子没淋湿。

这张 AI 生成的虚构示例展示了动作、视线和反差。[查看完整提示词](skills/watercolor-theater/references/scenes.md)。安装的技能里没有预设演员，主角由你来定。

## 安装

把下面这句话发给 Codex。

```text
请用 $skill-installer 安装 https://github.com/oxkearss/watercolor-theater/tree/main/skills/watercolor-theater
```

安装后在新对话中输入 `$watercolor-theater`。如果还找不到，重启客户端。其他支持 `SKILL.md` 的助手可下载 [ZIP](https://github.com/oxkearss/watercolor-theater/archive/refs/heads/main.zip)，将解压后的整个 [skills/watercolor-theater](skills/watercolor-theater) 文件夹放进该助手的技能目录。

技能本身是文字说明和模板，无需运行脚本。**要直接出图，助手需要有绘图工具。要沿用照片或定稿，还需能把参考图传给绘图工具。** 工具不可用时可以先拿到完整提示词和分镜。

## 第一次怎么说

**有照片，想做一个长期角色**　附上一张清晰的单人照片，再发这段话。

```text
用 $watercolor-theater 把我画成水彩主角。保留我的脸型和发型，
先画一张白底单人全身候选图，给我一张角色卡。等我确认再画故事。
```

**不想传照片**　直接描述一个虚构人物。

```text
用 $watercolor-theater 画一张生活喜剧。一个蓝色短发的修车师傅
拿着打气筒，瞪着刚补好的游泳圈，漏气的小孔却吹翘了他的刘海。
只画一张，不用先做设定板。
```

**想给文章配图**　附上角色定稿和文章，让助手选择画面。

```text
用 $watercolor-theater 读完这篇教程，找出最容易理解错的一步。
用我的角色演一张白底插图，告诉我放在哪两段之间。需要看清按钮的地方保留截图。
```

## 下一集怎么保持像同一个人

1. 选定一张最像的单人图，和[角色卡](skills/watercolor-theater/references/character-card.md)一起保存到自己的作品目录。
2. 下次附上这两样，说清这次换哪套衣服、做什么动作、哪些细节不变。
3. 缩到手机宽度，检查脸、手里拿的东西、视线和结果。哪里不对就只改哪里。不同模型的还原程度会变化。

[白底教程、单幅喜剧和动画首帧的完整示例](skills/watercolor-theater/references/scenes.md) · [技能指令](skills/watercolor-theater/SKILL.md)

## 隐私与使用

只使用自己有权使用的素材。技能没有上传或存档脚本，不需要把照片提交到 GitHub。在线绘图服务可能接收你附上的图片，使用前请核对所选工具的数据设置。想完全不传照片，可以用文字创建角色。

本仓库采用 [MIT License](LICENSE)。请保留许可声明。你使用时另行提供的照片和角色资料不随仓库分发。
