# 用手机里的数据，做一份自己的年终报告

这一年，哪个 App 占走了你最多的时间？你下单最多的是哪杯奶茶？过去几年，你的静息心率有什么变化？

我把这三个问题做成了三个 Skill。挑一个感兴趣的，准备好数据，把下面对应的提示词发给 Agent，就能生成一份用浏览器打开的互动网页。

## 使用与分享

个人非商业使用免费，可以学习、修改和分享。转发 Skill 时请保留包内的 `LICENSE.md`，修改版请注明改动。公开晒报告时，可以直接复制下面这行署名。

> 使用陈困困（I-am-yoyo-chen）的年终报告 Skills 制作 · https://github.com/I-am-yoyo-chen/year-in-review-skills

售卖、付费分发、收费代做或商业推广前，请通过[作者主页](https://github.com/I-am-yoyo-chen)联系并取得书面授权。详见[非商业使用许可](./LICENSE.md)。

## 开始前

我用的是 **ZCode + GLM 5.4**。你也可以用其他能读写本地文件、运行 Python 的 Agent。

1. 下载想用的 Skill 压缩包，解压到一个新文件夹，保留里面的 `SKILL.md`、脚本和素材。
2. 用 Agent 打开这个文件夹。按下面的步骤准备数据，转换 CSV 的工作也可以交给 Agent。
3. 复制对应的提示词，告诉 Agent 数据文件放在哪儿。完成后，双击生成的 `.html` 文件就能看。

> **先保护好隐私。** 订单截图先遮住姓名、电话、地址和订单号。屏幕记录和健康数据尽量用本地脚本处理，使用云端模型前确认会发送哪些内容。给朋友做同款，只分享原版 Skill 压缩包和这份教程。生成的网页也可能包含个人明细。

## 01 · Time Inside｜我的时间都去哪儿了？

**下载 [time-inside.zip](./time-inside.zip)**

滚动页面，跟着一台立体手机看 App 时长排行。选中某一天，还能回看哪个时段在用哪个 App。

### 准备屏幕使用记录

1. 在 iPhone 的「设置 → 屏幕使用时间」和 Mac 的「系统设置 → 屏幕时间」里，开启「App 与网站活动」和「在设备之间共享」。两台设备登录同一个 Apple 账户，等数据同步。[Apple 设置说明](https://support.apple.com/zh-cn/guide/mac-help/mchle4e2edfe/mac)
2. 在 Mac 上按 [aw-import-screentime 项目说明](https://github.com/ActivityWatch/aw-import-screentime) 安装工具。安装后在终端运行下面两行命令，第一行列出设备，第二行里的 `YOUR_DEVICE_ID` 换成你的 iPhone 对应的 ID。

   ```bash
   aw-import-screentime devices
   aw-import-screentime events preview --device YOUR_DEVICE_ID --since 30d --limit 0 > screen.json
   ```

   这会把最近 30 天内能读到的记录存到终端当前目录。实际覆盖天数取决于同步情况。如果结果为空，先检查同步和项目说明中的读取权限。
3. 让 Agent 把 `screen.json` 转成 `events.csv`，每行保留一次使用记录，三列分别是 `app`（应用）、`start_time`（本地开始时间）、`duration_sec`（使用秒数）。只有每日总时长的截图，无法还原具体时段。

### 复制给 Agent

```text
使用 time-inside-skill，读取我提供的屏幕使用时间 CSV 文件，分析我的使用习惯，自动获取应用图标，根据真实数据生成个性化文案和图表。

严格沿用 Skill 内置的视觉模板、手机样机及滚动动画，完成开发与测试，最终交付一个可以直接打开的 HTML 网页。
```

## 02 · Tea Walk｜今年点了多少杯奶茶？

**下载 [tea-walk.zip](./tea-walk.zip)**

跟着小女孩走过一年的日历，看看哪几个月点得最多、哪些口味反复回购。走到最后，收下一张年度奶茶小票。

### 准备饮品订单

1. 在外卖平台或点单小程序里找到这一年的饮品订单，截图时保留日期、品牌、品名、杯数和实付金额。
2. 让 Agent 把截图整理成 `clean.csv`，每款饮品一行。表头用 `date,name,qty,amount,brand,category,label`，依次是日期、品名、杯数、该款实付合计、品牌、类别和显示短名。
3. 核对重复截图、取消和退款订单。一单买了两款饮品，别把整单金额算两遍。看不清的金额留空，仍然可以统计杯数。

### 复制给 Agent

```text
请使用我提供的 tea-walk Skill 和饮品订单数据，
为我生成一份个人年度奶茶互动报告。

请严格遵循 SKILL.md 的执行流程，
保留内置网页模板、角色视频、配色、装饰和交互效果。

根据我的真实订单数据分析消费习惯，
为每个月设计有趣且个性化的文案，
生成年度消费洞察和专属奶茶人格。

直接运行 Skill 内置的生成程序，
完成网页开发和测试。

最终交付一个可以直接打开的独立 HTML 文件，
无需联网，无需额外安装网页依赖。
```

## 03 · Body Archive｜这几年，我的身体变了吗？

**下载 [body-archive-skill.zip](./body-archive-skill.zip)**

如果你平时戴 Apple Watch，可以把积累的记录做成一篇《经济学人》风格的图文报道，回看心率、血氧和步行表现的长期变化。

### 准备 Apple 健康数据

1. 在 iPhone 上打开「健康」，点右上角头像，滑到最下方，选择「导出所有健康数据」。[Apple 导出说明](https://support.apple.com/zh-cn/guide/iphone/iph5ede58c3d/ios)
2. 把压缩包保存到电脑并解压，找到体积较大的 `export.xml`。如果文件名不同，找包含健康记录的主 XML 文件。
3. 让 Agent 写一个本地 Python 脚本，分批读取 XML，按 Skill 的要求把所需指标整理成 `records.csv`。每行保留一条测量记录，至少包含 `type`（指标）、`unit`（单位）、`value`（数值）和 `startDate`（测量时间）。不用把整个 XML 粘贴到聊天框。

### 复制给 Agent

```text
使用 body-archive-skill，读取我的 Apple 健康数据，检查数据质量和覆盖情况，分析我的身体指标变化，寻找值得关注的趋势及关联。

根据真实数据设计报道结构，结合可靠医学研究进行通俗易懂的解释，并提供有依据的行动建议。

严格沿用 Skill 内置的视觉模板、配色、字体、图表及滚动动画，完成网页开发和测试，最终交付可以直接打开的 HTML 文件。
```

健康报告仅供个人回顾，不能替代医学诊断。看趋势时，记得留意换设备和中断佩戴的时间。
