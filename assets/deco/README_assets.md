# 素材说明：表情花纹 / 二维码 / 38 秒课堂片段 / 物种图

> 本文档说明 `assets/deco/`、`assets/video/`、`assets/species/hi/` 中的素材来源、许可、处理方式与用途。
> 任务边界：只写入了上述三个素材目录及本 README；未改动 `gen_orca_deck.py`、HTML、PPTX、`assets/species/` 既有文件、`_bili/` 源文件。
> 收尾状态（2026-12-19）：`assets/species/hi/` 中的 5 张案例图与 `credits_hi.json` 为 lead 定稿版本，**原样保留、未覆盖**；本任务只补写了本 README。

---

## 0. 交付清单（一页速览）

| 文件 | 尺寸 / 规格 | 大小 | 用途 |
|---|---|---|---|
| `assets/deco/meme_cat.png` | 512×512 RGB PNG | 177 KB | 猫表情方形原图（居中裁切） |
| `assets/deco/meme_bear.png` | 512×512 RGB PNG | 283 KB | 北极熊表情方形原图 |
| `assets/deco/meme_smiley.png` | 512×512 RGB PNG | 11 KB | 笑脸表情方形原图 |
| `assets/deco/meme_cat_round.png` | 256×256 RGBA PNG | 76 KB | 猫圆形贴纸（透明底，深色描边） |
| `assets/deco/meme_bear_round.png` | 256×256 RGBA PNG | 83 KB | 北极熊圆形贴纸（透明底，米白描边+墨线） |
| `assets/deco/meme_smiley_round.png` | 256×256 RGBA PNG | 24 KB | 笑脸圆形贴纸（透明底，深色描边） |
| `assets/deco/originals/meme_*_original.png` | 825×823 / 825×816 / 825×825 | 464 / 774 / 37 KB | 三张用户原图留档（未改动） |
| `assets/deco/pattern_meme.png` | 960×540 RGBA 透明底 | 136 KB | 无缝平铺花纹（页面 8%–14% 不透明度漂移） |
| `assets/deco/pattern_meme_preview.jpg` | 1920×1080 JPG | 121 KB | 预览：2×2 原生瓦片铺满、0.14 不透明度、米白底 |
| `assets/deco/pattern_meme_preview_2x.jpg` | 1920×1080 JPG | 66 KB | 预览：单瓦片 2 倍放大（看细节） |
| `assets/deco/pattern_meme_preview_3x2.jpg` | 2880×1080 JPG | 109 KB | 预览：严格 3×2 原生瓦片（看接缝） |
| `assets/deco/qr_site.png` | 512×512 PNG | 2 KB | 站点二维码 `https://greygrey6719.github.io/` |
| `assets/deco/qr_video.png` | 512×512 PNG | 2 KB | B 站视频二维码 `https://www.bilibili.com/video/BV1a84y177oE/` |
| `assets/video/absorber-basics-38s.mp4` | 1920×1080 / 30fps / H.264 High / yuv420p / CRF 20 / AAC 128k / faststart | 14,259,842 B（13.60 MiB） | 39.67 s 课堂片段（带内嵌字幕与音轨） |
| `assets/video/poster.jpg` | 1920×1080 JPG | 241 KB | 片段海报帧（“拉上窗帘 戴上眼罩”家居画面） |
| `assets/video/first.jpg` | 1920×1080 JPG | 107 KB | 片段首帧（边界核对） |
| `assets/video/last.jpg` | 1920×1080 JPG | 156 KB | 片段末帧（边界核对） |
| `assets/species/hi/case1..5_*.jpg` | 5 张（见 §5） | 132–212 KB/张 | 第 25–29 页案例整页背景（lead 定稿，原样保留） |
| `assets/species/hi/credits_hi.json` | JSON（5 条） | 1.5 KB | 案例图署名/许可清单（lead 定稿，原样保留） |

> 说明：PNG/JPG 文件大小以磁盘实际字节为准；上表为便于阅读的约数。
> 需求中另列的“5 张案例备选、四格 4 张、`CREDITS.md`、`FAILED.md`”未写入 `assets/species/hi/`，原因见 §5.3。

---

## 1. 表情图（`assets/deco/`）

### 1.1 来源与许可

- 三张表情图均由用户/本组提供（会话附件），原始文件已原样复制到 `assets/deco/originals/`：
  - 猫（白底、圣诞帽、红围巾、右上“喵~”）：原图 825×823，sha256 对象名 `b7cbcc56…fdec3d21`；
  - 北极熊（蓝底、闭眼合掌冥想）：原图 825×816，sha256 对象名 `17380f5d…f032df44`；
  - 笑脸（白底、黑点眼、弯嘴）：原图 825×825，sha256 对象名 `6352cdc1…495561cd`。
- 许可：**未附带公开许可信息，视为用户提供的课堂表情素材，仅用于本课程汇报与页面装饰**；不用于商业再分发。若公开传播，请先确认原作者或替换为自有素材（`site_README.md` 也如此说明）。

### 1.2 处理方式

- 方形 512：用 Pillow 居中裁成正方形后 LANCZOS 缩到 512×512，保持原图内容、不拉伸：
  - 猫：裁切框 `(1, 0, 824, 823)`（去掉 1 px 侧边，保留“喵~”与围巾）；
  - 北极熊：裁切框 `(4, 0, 820, 816)`（左右各让 4 px，熊居中）；
  - 笑脸：原图即正方形，整图缩放。
- 圆形 256：先做方形裁切 → 圆形蒙版 → 6 px 描边 → 透明底 RGBA；绘制在 1024×1024 后按预乘 alpha 缩小，避免透明边发黑/发白：
  - 猫：裁切 640×640（`(40, 110, 680, 750)`，圆心约 `(360, 430)`），避开右上“喵~”文字，保留脸、帽、围巾；描边为深墨 `#211C18`；
  - 北极熊：裁切 680×680（`(72, 70, 752, 750)`，圆心约 `(412, 410)`），保留打坐全身；描边为米白 `#EFE5D2` 6 px + 最外 1 px 深墨细线（防止米白边在米白页面上“消失”）；
  - 笑脸：按黑色内容自动求中心（内容 bbox `(179, 347, 606, 569)`，中心约 `(393, 458)`），裁切 560×560，使笑脸在圆内居中；描边为深墨 `#211C18`。
- 圆贴纸四角透明、中心不透明；外缘为不透明描边（`corner_alpha=0`、`center_alpha=255` 已核验）。

### 1.3 用途

- `meme_*_round.png`：页面右上/空位的小贴纸、卡片角标、问答页表情；也可直接缩放用作圆形头像。
- `meme_*.png`：方形表情卡片、图文混排、备用素材。
- `pattern_meme.png` 中的 6 个圆形贴纸即由上述圆贴纸缩放而来。

---

## 2. 花纹平铺图（`pattern_meme.png`）

### 2.1 设计

- 规格：**960×540、RGBA 透明底**，16:9。
- **6 个圆形贴纸**（猫/熊/笑脸各 2 个），直径 86–92 px，3 列 × 2 行错落排布：

  | 位置 | 内容 | 中心 (x, y) | 直径 |
  |---|---|---|---|
  | 上左 | 猫 | (168, 148) | 90 |
  | 上中 | 北极熊 | (476, 112) | 92 |
  | 上右 | 笑脸 | (786, 148) | 88 |
  | 下左 | 北极熊 | (302, 408) | 88 |
  | 下中 | 笑脸 | (610, 424) | 86 |
  | 下右 | 猫 | (858, 386) | 90 |

- **化学线稿与字符**（细线约 1.55 px、小尺寸 34–50 px）：
  - 图形 10 个：苯环六边形 ×2、锥形瓶 ×2、原子轨道 ×3、小波（带箭头）×3；
  - 字符 12 个：`C`、`CO₂`、`H₂O`、`e⁻`、`λ`、`dB` 各 2 个；
  - 点缀 10 个：小圆点、加号、空心小圆环，用于控制节奏与留白；
  - 字符用 **Palatino Linotype**（`pala.ttf` / `palai.ttf`），公式立排、`C`/`λ`/`e` 用斜体；`₂` 下沉、`⁻` 上标为手工排版（Georgia 缺 U+207B，故不用 Georgia）。
- **配色**（与页面设计 token 一致）：
  - 强调红 `#B4001E`；深墨 `#211C18`；米白 `#EFE5D2`；
  - 22 个小元素中：红 10、墨 9、米白 3；10 个点缀中：红 5、墨 3、米白 2；合计红 15（47%）、墨/米白 17（53%），即“红与深墨/米白各一半”。
  - 米白元素（右下 `dB`、`e⁻`、`C` 等）在米白页面上几乎隐形，在深色页面上显现；这是为深/浅底通用做的双色设计。
- 绘制方式：先在 1920×1080 画布上 2 倍超采样绘制（矢量图标 + 文字），再 LANCZOS 缩到 960×540，保证细线与文字边缘平滑。

### 2.2 无缝与安全边距

- 全部元素都离四边 **≥ 24 px**，没有元素跨边；实测 alpha 包围盒 `(46, 39, 925, 506)`，四边留白 **左 46 / 上 39 / 右 34 / 下 33 px**；最外一圈 `alpha=0`。
- 因此任意平铺（含 2×2、3×2）接缝处只有底纸，**可无缝 repeat**；漂移一周（960×540）后视觉上无跳变。
- 元素之间做了碰撞检查（圆贴纸间留 18 px、贴纸与小元素留 9 px、小元素间留 5 px 起），无重叠。

### 2.3 预览与“3×2”说明

需求原文“2 倍预览……铺 3×2 到 1920×1080”在几何上不能同时成立：图案是 960×540（16:9），**3×2 个 16:9 瓦片铺满的是 1920×720**；若硬铺进 1920×1080，要么把单瓦片拉成 640×540（变形），要么每行只显示 2.67 个瓦片。为便于检查，给了三张预览（均为米白 `#F2EAD8` 底、0.14 不透明度）：

| 文件 | 铺法 | 用途 |
|---|---|---|
| `pattern_meme_preview.jpg` | 2×2 原生瓦片（每片 960×540）→ 1920×1080 | **主预览**：满铺一页 PPT、看整体节奏与接缝 |
| `pattern_meme_preview_2x.jpg` | 单瓦片放大 2 倍（1920×1080） | 看贴纸与化学小元素的细节 |
| `pattern_meme_preview_3x2.jpg` | 3×2 原生瓦片 → 2880×1080 | 严格按“3×2”检查重复与接缝 |

- 实际效果：0.14 不透明度下整体非常克制，像纸面上的淡印；红字/红线和猫、熊、笑脸的轮廓最先被看到，米白元素在浅底上几乎消失（符合“低干扰”）。在深色底上，米白元素与红线会显出来（已做 100% 深底检查）。
- 若页面整体偏浅、觉得太淡，可把不透明度调到 12%–14%；若觉得贴纸略抢，可降到 8%。米白元素在纯浅底上不可见属设计预期，不是透明通道错误。

### 2.4 使用建议（CSS 参考）

```css
.pattern-layer {
  position: absolute; inset: 0;
  background-image: url("assets/deco/pattern_meme.png");
  background-repeat: repeat;
  background-size: 960px 540px;   /* 若想贴纸更大可改 1920px 1080px */
  opacity: .10;                    /* 建议 0.08–0.14 */
  pointer-events: none;
  animation: pattern-drift 48s linear infinite;
}
@keyframes pattern-drift {
  from { background-position: 0 0; }
  to   { background-position: 960px 540px; }  /* 恰好漂移一个瓦片，无缝循环 */
}
```

- 平移动画只改 `background-position`（或直接移动图层），不要缩放；一周恰好一个瓦片即可无缝。
- 若页面有整页照片，建议把花纹层放在照片之上、文字之下，或仅用于浅底页；深底页使用同一张图即可自动显出米白元素。

---

## 3. 二维码（`qr_site.png` / `qr_video.png`）

| 文件 | 内容（解码明文） | 版本 / 模块 | 生成参数 |
|---|---|---|---|
| `qr_site.png` | `https://greygrey6719.github.io/` | QR Version 3（29×29 模块） | 纠错 M、模块 13 px、静区 4 模块 + 居中补白；512×512 |
| `qr_video.png` | `https://www.bilibili.com/video/BV1a84y177oE/` | QR Version 4（33×33 模块） | 纠错 M、模块 12 px、静区 4 模块 + 居中补白；512×512 |

- 配色：深色模块 `#211C18`，米白底 `#F2EAD8`；整图 512×512 PNG，无透明、无渐变。
- 静区：按要求保留 4 模块；因模块取整数像素并居中，实际静区约 **5.15 模块**（站点码）/ **4.83 模块**（视频码），满足并略大于 4 模块。
- **解码验证**：用 `zxing-cpp 3.2.2` 对最终 PNG 解码，两条结果均为 `valid=True`，明文与上表完全一致：
  - `qr_site.png` → `https://greygrey6719.github.io/`
  - `qr_video.png` → `https://www.bilibili.com/video/BV1a84y177oE/`
- 使用注意：不要裁剪静区、不要反色（深底浅模块会降低识别率）、不要重采样到非整数模块尺寸；在页面上按原始比例显示（建议 ≥ 120 CSS px），投影时确保对比度。二维码不含任何追踪参数或在线短链，完全离线生成（`qrcode` 库）。

---

## 4. 38 秒课堂片段（`assets/video/`）

### 4.1 来源与版权

- 源文件：`_bili/source.mp4`（1920×1080、30 fps、H.264 + AAC 44.1 kHz 立体声、205.634 s、68,446,688 B）。**保留不动**；`_bili/` 下另有 `source.f30080.mp4`、`source.f30232.m4a`，同样未动。
- 视频：**《吸波材料基础知识》**，B 站 UP 主 **大诺不说话少理不少**（画面水印显示“大诺不说话 bilibili”），**BV1a84y177oE**，原片时长约 3:26。
- 版权说明：本片段**仅用于课堂教学引用**（《生活中的化学》课程汇报），非完整转载；完整版请到 B 站观看（`https://www.bilibili.com/video/BV1a84y177oE/`）。网页放映版建议继续使用 B 站官方播放器；若公开部署本片段，需自行评估合理使用范围或取得 UP 主授权。片段内保留了原片水印与内嵌字幕，未做遮挡或二次剪辑拼接。

### 4.2 剪辑边界（与原文 58.5–96.5 的差异）

- 实际剪辑：**59.500 s → 99.167 s**，时长 **39.667 s**（1190 帧 @30 fps）。
- 边界依据（逐秒抽帧核对 56–100 s，并检测场景切换）：
  - 源片在 **59.500 s** 有硬切：上一句“从而减少电磁波的干扰的一类材料”结束，画面从神经元切到闹钟，字幕变为“打个比方 晚上睡觉”。若从 58.5 s 开始，会带入上一句的残尾约 1 s；从 **59.5 s** 起正好是完整新句“打个比方，晚上睡觉，路灯太亮照进卧室如同白昼睡不着怎么办？”。
  - 源片在 **99.167 s** 有硬切：最后一句“也可以将内部产生的微波吸收掉”完整结束后切到电子元件画面；若在 96.5 s 结束，会把“也可以将内部产生的微波吸收掉”整句切掉（该字幕 96.5 s 才出现、持续到 99.1 s）。因此尾部顺延到切点 **99.167 s**，保证末句完整。
  - 起点 +1.0 s、终点 +2.67 s（超出“±1.5 s”的尾部微调范围），但时长 39.667 s 仍在要求的 **36–40 s** 内，且换来了“首尾都是完整句 + 两端都落在硬切点”的效果；这是按“优先完整句”的原则做的取舍。
- 片段字幕序列（内嵌，源片自带，无独立字幕轨）：
  1. 59.5 “打个比方 晚上睡觉”
  2. 62.0 “路灯太亮照进卧室如同白昼睡不着怎么办？”
  3. 66.0 “想办法啊 比如拉上窗帘 戴上眼罩 解决”
  4. 71.0 “还有 晚上想在小区广场跳个舞会”
  5. 74.0 “又不想打扰到休息的邻居 怎么办？想办法啊”
  6. 79.0 “可以在场地四周搭上遮光布 每个人带上无线耳机”
  7. 83.0 “照样能够嗨起来 是不是”
  8. 86.0 “这个窗帘 眼罩 还有遮光布就相当于吸波材料了”
  9. 90.0 “可以反射 吸收外面的微波”
  10. 93.0 “不让它进来干扰我们的仪器的正常工作”
  11. 96.5 “也可以将内部产生的微波吸收掉”
- 注意：根目录 `site_README.md` 目前写的是“起止：58.5s–96.5s”；实际文件是 **59.5s–99.17s**，建议将文案同步（本任务未改动 `site_README.md`）。

### 4.3 编码参数与核验

- 编码：`ffmpeg`（gyan.dev essentials build 9.0.2，系统自带录制版 ffmpeg 无 libx264，故使用带 libx264 的独立构建）：
  - `-ss 59.5 -t 39.6667`，`-vf fps=30`，`-c:v libx264 -preset medium -crf 20 -profile:v high -level 4.0 -pix_fmt yuv420p -r 30`；
  - `-c:a aac -b:a 128k -ar 44100 -ac 2`；`-movflags +faststart`；
  - 写入标题/说明元数据（含 BV 号与“仅课堂引用”说明）。
- `ffprobe` 实测：
  - 容器：MP4，时长 **39.666689 s**，大小 **14,259,842 B**，总码率约 2.88 Mbps；
  - 视频：H.264 High@L4.0，**1920×1080**，**yuv420p**，30/1 fps，**1190 帧**，视频码率 2,736,800 bps；
  - 音频：AAC-LC，44.1 kHz，立体声，约 130 kbps，音轨时长 39.666689 s，**音轨保留**；
  - faststart 核验：顶层 atom 顺序 `ftyp → moov → free → mdat`（`moov` 在偏移 32，`mdat` 在偏移 44,626），适合网页秒开；
  - 全片解码测试：`ffmpeg -v error -i … -f null -` 无报错。
- 文件名沿用 `absorber-basics-38s.mp4`（实际 39.67 s，仍在 36–40 s 区间）。

### 4.4 poster / first / last

- `poster.jpg`：取自源片 **68.0 s**（卧室实景：窗帘、床、飘窗，字幕“想办法啊 比如拉上窗帘 戴上眼罩 解决”），1920×1080 JPEG q≈2，241 KB；信息清楚、与“拉上窗帘/戴眼罩”的类比对应。
- `first.jpg`：从最终 MP4 首帧导出，画面为闹钟 + 字幕“打个比方 晚上睡觉”；
- `last.jpg`：从最终 MP4 末帧导出，画面为蓝色帘幕 + 字幕“也可以将内部产生的微波吸收掉”。
- 两张边界帧均含原片 B 站水印与内嵌字幕；用于核对“完整句”边界。若想把 poster 用在暗底标题页，可叠深色渐变/遮罩，但不要裁掉底部字幕（或由排版决定）。

---

## 5. 物种图与版权（`assets/species/hi/`）

### 5.1 现状（lead 定稿保留）

`assets/species/hi/` 当前有 5 张案例图 + `credits_hi.json`（2026-12-19 14:38–14:40 由 lead 定稿放置）。**本任务未修改、未覆盖这些文件**（也取消了后续下载）。实际尺寸与 `credits_hi.json` 记录一致：

| 文件 | 物种（拉丁名） | 中文 | 许可 | 署名（按 `credits_hi.json`） | 实测尺寸 | 大小 |
|---|---|---|---|---|---|---|
| `case1_solidago.jpg` | Solidago canadensis | 加拿大一枝黄花 | CC BY-NC | (c) jonastid, some rights reserved (CC BY-NC) | 768×1024 | 212 KB |
| `case2_typha.jpg` | Typha | 香蒲 | CC BY-NC-SA | (c) Arthur Chapman, some rights reserved (CC BY-NC-SA) | 683×1024 | 179 KB |
| `case3_eichhornia.jpg` | Eichhornia crassipes | 水葫芦（凤眼莲） | CC0 | no rights reserved, uploaded by 葉子 | 768×1024 | 159 KB |
| `case4_phragmites.jpg` | Phragmites australis | 芦苇 | CC BY-NC | (c) Luca Boscain, some rights reserved (CC BY-NC), uploaded by Luca Boscain | 1024×683 | 132 KB |
| `case5_luffa.jpg` | Luffa aegyptiaca | 丝瓜络 | CC BY | (c) Alexis López Hernández, some rights reserved (CC BY), uploaded by Alexis López Hernández | 1024×768 | 159 KB |

- 来源：iNaturalist（照片由 iNaturalist 社区用户上传，按上表 CC 许可使用）。
- `credits_hi.json` 字段为 `key/file/taxon/common/license/attribution/obs_url/width/height`；**注意：`obs_url` 目前均为空字符串**。上表署名可与 `assets/species/credits.json`、`species_credits.md` 中的既有 iNaturalist 记录互相印证（`case2_typha` 的署名与旧 `credits.json` 中“Serge M. Appolonov / CC BY-NC”不同，以 `credits_hi.json` 的 Arthur Chapman / CC BY-NC-SA 为准，建议公开前核对）。
- 许可义务：CC BY / CC BY-NC / CC BY-NC-SA 均要求**署名 + 许可标识**；CC0 不要求署名但建议保留来源。公开部署网页/发布 PPTX 时，请确保对应页脚或致谢页展示上表署名与“iNaturalist”来源；本 README 与 `credits_hi.json` 可作为署名底稿。
- 使用定位：第 25–29 页案例整页背景。现有 5 张中 case1/2/3 为竖图、case4 为 3:2 横图、case5 为 4:3 横图；整页铺底时需按 `cover` 裁切（会裁掉部分上下/左右内容），排版时请留意主体位置。

### 5.2 关于“高清图”的说明（如实记录）

- 本轮原计划重新从 iNaturalist 下载：5 个案例物种各 2 张横向 ≥1600 px（CC0/BY/BY-SA 优先，其次 BY-NC）、四格 4 张（≥1000 px），并做长边 ≤2200、JPEG q88 处理，另写 `CREDITS.md` 与 `FAILED.md`。
- 实际执行中 iNaturalist API 本次响应极慢（单次请求 16–90 s，gzip 前单响应达 9 MB），候选元数据已取回并完成初筛（见 §5.4），但原图下载尚未完成时，lead 于 14:42 左右要求**停止下载、保留 lead 已放好的 `assets/species/hi/` 定稿**，以便录制/部署。
- 因此：**未覆盖 `case1..5`、未改写 `credits_hi.json`**；未生成 `case1b..5b`、`quad1..4`、`CREDITS.md`、`FAILED.md`。`assets/species/hi/` 仍为 lead 定稿的 6 个文件。
- 若后续需要符合原规格的横图（≥1600 宽、16:9 友好），§5.4 列出了已核验元数据的候选，可直接补下并替换；替换后请同步更新 `credits_hi.json` 与页脚署名，并重新做 PIL 校验（长边 ≤2200、JPEG q88、非损坏）。

### 5.3 未交付项清单（与需求逐项对照）

| 需求项 | 状态 | 说明 |
|---|---|---|
| `case1_solidago.jpg` … `case5_luffa.jpg` | ✅ 存在（lead 定稿） | 尺寸/许可见 §5.1；非本轮重下的 ≥1600 横图 |
| `case1b..case5b` 备选 | ❌ 未交付 | 按 lead 指令停止下载；未写入 `hi/` |
| `quad1_spartina.jpg`、`quad2_eichhornia.jpg`、`quad3_solidago.jpg`、`quad4_arundo.jpg` | ❌ 未交付 | 同上；既有 `assets/species/` 中仍有旧版图可用于四格（需另核实是否为 lead 当前版式所用） |
| `credits_hi.json` | ✅ 存在（lead 定稿） | 5 条记录；`obs_url` 为空 |
| `CREDITS.md` | ❌ 未创建 | 按 lead 指令只补本 README；署名信息已在 §5.1 汇总 |
| `FAILED.md` | ❌ 未创建 | 未发生“全部下载失败”的情形，且已按 lead 指令收尾；失败原因记录于 §5.2 |
| 长边 ≤2200 / JPEG q88 / 非损坏校验 | ⚠️ 不适用于现有定稿 | 现有 hi 图直接来自 lead 定稿；本轮未再处理。既有 5 张经 PIL 打开正常、尺寸见 §5.1 |

### 5.4 备查候选（仅元数据，未落盘；如后续补换可用）

以下为 2026-12-19 通过 iNaturalist API 取回的候选（均 `quality_grade=research`、横向、宽 ≥1600、允许许可、已核对 `original_dimensions`）。**图片本身未下载进项目**，仅作后续补换线索；使用前请再次打开 obs 页面核对鉴定、许可与主体构图。

> ⚠️ 鉴定提醒：`taxon_name=Solidago canadensis` 的检索结果会混入近缘/下属类群。实测前 50 条里的 `90745904/90745905` 鉴定为 *Solidago lepida*、`182821901` 鉴定为 *Solidago bartramiana*，**均不是加拿大一枝黄花**，已从推荐中剔除。下表 Solidago 行仅保留观测鉴定确为 *S. canadensis*（或变种 *hargeri*）的记录。

| 用途 | 物种 | 候选（photo_id / obs_id / 尺寸 / 许可 / 作者） |
|---|---|---|
| 一枝黄花主图 | Solidago canadensis | photo 4590429 / obs 3905713 / 2048×1536 / CC BY-NC / cgwillis；或 photo 463511855 / obs 258356651 / 2048×1596 / CC BY-NC / davydovbotany |
| 一枝黄花 16:9 备选 | Solidago canadensis | photo 4769844 / obs 4033727 / 2048×1152 / CC BY-NC / elhaase |
| 一枝黄花（变种，CC0） | Solidago canadensis hargeri | photo 434502595 / obs 243655120 / 2048×1536 / CC0 / regnierda（同组另有数张） |
| 香蒲主图 | Typha × glauca | photo 291870434 / obs 168416470 / 2048×1536 / CC0 / gillydilly（同组 291870619） |
| 香蒲备选 | Typha latifolia | photo 728718508 / obs 397319584 / 2048×1542 / CC0 / jacmoy123 |
| 水葫芦 | Pontederia crassipes（=Eichhornia crassipes） | photo 28107997 / obs 18390548 / 2048×1536 / CC0 / leaf0605（同组 28108000、28108003） |
| 芦苇 | Phragmites australis australis | photo 93109444 / obs 58328159 / 2048×1365 / CC0 / steve_mcwilliam |
| 丝瓜络 | Luffa aegyptiaca | photo 541146387 / obs 300338795 / 2048×1385 / CC BY-NC / rvraders |
| 互花米草（四格） | Sporobolus alterniflorus（=Spartina alterniflora） | photo 91725754 / obs 57503079 / 2048×1365 / CC BY / steven-cyclist |
| 芦竹（四格） | Arundo donax | photo 758093791 / obs 412039039 / 2048×1536 / CC BY / zebedeugalinha |

> 查询方式：`https://api.inaturalist.org/v1/observations?taxon_name=<name>&photos=true&quality_grade=research&per_page=50&order_by=votes`；原图 URL 由 `photos[].url` 的 `/square.` 替换为 `/original.` 得到。注意：部分旧/新分类名不同（互花米草在 iNat 上现为 *Sporobolus alterniflorus*，水葫芦现为 *Pontederia crassipes*），检索时需用当前接受名或旧名都试。

---

## 6. 工具与复现要点

- Python：`C:\Users\grey\.dsh\dsh-runtimes\dsh-primary-runtime\dependencies\python\python.exe`（Pillow / numpy / qrcode；解码验证额外装了 `zxing-cpp` 到临时目录，未写入项目依赖）。
- ffmpeg：`imageio-ffmpeg` 自带的 gyan.dev essentials 9.0.2（含 libx264/AAC），仅为本任务临时下载到系统临时目录；系统录制版 ffmpeg 无 libx264。
- 中间文件（抽帧、候选 JSON、缩略图、ffmpeg 包等）全部放在系统临时目录，不在项目内；项目内只保留最终素材、`originals/` 留档与本 README。
- 颜色 token：红 `#B4001E`、深墨 `#211C18`、米白 `#EFE5D2`、纸底 `#F2EAD8`；图案字符字体 Palatino Linotype。
- 复现顺序（如需重做）：表情图 → 圆形贴纸 → 花纹（2× 超采样）→ 预览（0.14 α）→ 二维码 → 视频剪辑/转码 → 抽 first/last/poster → 物种图。

---

## 7. 校验记录汇总

| 项 | 结果 |
|---|---|
| 表情方形 512、圆形 256 | ✅ 6 张齐全；圆形 RGBA 四角透明、中心不透明、6 px 描边；PIL 打开正常 |
| 花纹透明底/尺寸 | ✅ 960×540 RGBA；边缘 alpha=0；四边留白 46/39/34/33 px（均 ≥24） |
| 花纹元素 | ✅ 6 圆形贴纸（猫/熊/笑脸各 2）；22 小元素 + 10 点缀；无碰撞警告 |
| 预览 | ✅ `pattern_meme_preview.jpg` 1920×1080；`_2x` 1920×1080；`_3x2` 2880×1080；均为米白底 + 0.14 α |
| 二维码 | ✅ 512×512、深色模块 + 米白底、静区 ≥4 模块；zxing-cpp 解码 `valid=True`，明文与目标 URL 一致 |
| 视频规格 | ✅ 1920×1080 / 30 fps / H.264 High@L4.0 / yuv420p / CRF 20 / AAC 128k / faststart / 音轨保留；1190 帧、39.667 s、14,259,842 B |
| 视频边界 | ✅ 首帧“打个比方 晚上睡觉”，末帧“也可以将内部产生的微波吸收掉”；两端均为源片硬切点 |
| 视频完整性 | ✅ 全片解码无错误；`ffprobe` 与 atom 顺序核验通过 |
| 物种 hi 目录 | ✅ 保持 lead 定稿 5 图 + `credits_hi.json`；PIL 打开正常；未改动 |
| 未触碰文件 | ✅ `gen_orca_deck.py`、HTML、PPTX、`assets/species/` 旧文件、`_bili/` 均未修改 |

---

## 8. 限制与待办（给集成/发布方）

1. `site_README.md` 中“起止 58.5s–96.5s”与成片（59.5s–99.17s）不一致，建议同步为“59.5s–99.2s（约 39.7 s）”；`assets/video/` 的文件名与 README 可保留，但说明文字应准确。
2. `assets/species/hi/` 目前仅 5 张案例图，无四格/备选/`CREDITS.md`；若版式还需要 `quad*`，请确认是否使用 `assets/species/` 旧图，或按 §5.4 候选补下。
3. `credits_hi.json` 的 `obs_url` 为空；公开部署前请补齐 observation 链接，并核对 `case2_typha` 的署名/许可（与旧 `credits.json` 不一致）。
4. 现有案例图中有 3 张为竖图，非“横向 ≥1600 整页背景”规格；若大屏投影发现裁切/清晰度问题，建议按 §5.4 替换为 2048×1365 左右的横图。
5. 表情图与 B 站视频片段均只适合课堂引用；公开传播前请分别确认表情原作者与视频 UP 主授权。
