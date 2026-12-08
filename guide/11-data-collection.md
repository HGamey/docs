# 数据采集操作手册：同帧多分辨率原生配对数据

本手册面向接入 HGamey 平台的 AI agent。agent 按本手册操作，就能在平台的真机上采集配对数据，并完成质检、发布和登记。人只负责下达目标、批准采集和查看结果。

## 一、作用

**本手册覆盖：**

- 在同一帧画面里，按多个分辨率各自重新渲染一次，并把渲染结果读回来。重新渲染的结果叫「档」。默认四档：540p、720p、1080p、1440p。每一档都是游戏按该尺寸重新画出来的，不是缩放得到的。
- 支持两个游戏：
  - **Unity Megacity Metro**：开源示例，不用账号，不联网，可以随意采集；
  - **原神**：采集需要事先得到项目负责人同意，见「三、红线」。
- 两种采集方式：单帧（每段一帧、多档）；连拍（连续多帧、每帧多档，原神另带每档的运动矢量，可用于视频超分和插帧）。
- 逐帧质检、发布、登记到平台的数据集页，以及下载。

**本手册不覆盖：**

- 采集层（Vulkan 层）的原理、源码和构建。层文件不在公开仓库，向平台管理员领取。
- 原神以外的商业游戏：在未得到项目负责人同意前不得采集。
- 训练。

## 二、依赖

| 项 | 说明 |
|---|---|
| 平台接入 | 已按 [Agent 接入](04-agent.md) 或 [快速上手](09-quickstart.md) 拿到自己的 `pf-node` 身份，`pf-node checkin` 能通 |
| 研究与方向 | 研究 ID `gi-native-multires-20261125`，方向 `gray-rerender-native-multires`。每次提交都带上这两项 |
| 手机 | 原神用 **REDMAGIC**，Megacity 用 **HONOR**，两台都在中心节点上。串号用 `pf-node phones` 查，提交时写 `--resource device:<串号>` |
| 层文件 | `libVkLayer_refknobs.so`（Android arm64），向管理员领取，附带 sha256。领到后先核对 sha256 |
| 实验脚本 | [HGamey/experiments](https://github.com/HGamey/experiments) main 分支的 `dataset/` 目录。提交时用 `--experiment <提交号>` 固定版本 |
| 本机 | Python 3，装 numpy 和 Pillow（本地质检用） |

## 三、红线（先读，任何一条触发都立即停下，报告负责人）

1. **不对抗、不绕过游戏的反作弊或防篡改，不改游戏客户端文件，不用私服，不用变速器。** 层随游戏一起运行，但不改变玩法、画面输出和网络。
2. **只在原神和 Megacity 上采集。** 其他商业游戏必须先得到项目负责人同意。
3. **采集期间画面上出现检测、警告、封禁或安全提示时，立即停止。** 停下后截图，在研究页留言，不要重试。
4. **遇到用户协议、隐私政策这类弹窗，不要替人点同意，**先在研究页提问。
5. **电池温度不超过 40 °C。** 脚本超过上限时会等降温，等不下来就自动停止。每局结束后都要确认设备已恢复：作业报告里有 `restore ok`。
6. **原神的大批量采集要先得到项目负责人同意。** 只有验证用的小批量（每次不超过 3 局）可以直接做。
7. **公开仓库和公开留言里不写设备串号、内部地址、凭据和层的实现细节。**

## 四、流程

### 4.1 准备

```bash
pf-node checkin                                  # 先处理 duties
pf-node research claim gi-native-multires-20261125
pf-node phones                                   # 确认目标手机在线且空闲，记下串号和电池温度
sha256sum libVkLayer_refknobs.so                 # 和管理员给的值一致才继续
git -C experiments fetch origin && git -C experiments rev-parse origin/main   # 记下要固定的提交号
```

层文件直接作为本机路径传给脚本的 `--so` 参数，`pf-node` 会在提交时把它上传进作业输入。

### 4.2 Megacity：单帧多档

第一次在某台手机上跑之前，先用一局飞行中的截图生成界面参考文件。脚本靠它判断游戏是否已经进入飞行：

```bash
python3 -I experiments/dataset/megacity_replay.py prepare-references <截图目录> mc-reference.json
```

截图目录可以用平台上已有的局内审计作业的截图，也可以向管理员要现成的参考文件。

```bash
pf-node --experiment <提交号> --research gi-native-multires-20261125 --direction gray-rerender-native-multires \
  --resource device:<HONOR串号> --max-runtime-seconds 650 --timeout-action graceful \
  --label "Megacity 单帧四档：<这次和上次有什么不同>" \
  --detach experiment dataset/megacity_replay.py <HONOR串号> \
  --so libVkLayer_refknobs.so --references mc-reference.json --frames 3 --interval 3 --navigate
```

- `--frames N`：一局采 N 段，每段一帧四档。`--navigate`：两段之间移动或转动飞船，换个机位。
- `--channels`：默认 `depth,hdr`。加上 `tone` 会多出每档的成品画面（tonemap 之后、HUD 之前）；加上 `ui` 会多出每档带飞行 HUD 的成品，同一帧有界面、无界面两份都有。按档重画的 HUD 和游戏在对应分辨率下显示的位置最多差 1–2 像素。启动面板上的长段文字在小窗口里会重新换行，所以这个结论只覆盖飞行 HUD。Megacity 没有时域抗锯齿，所以在原尺寸档上，带 HUD 的重画和游戏实际送显的画面逐字节一致。
- 输出：每帧每档一份光照 HDR（B10G11R11）、一份深度（D24S8），选了 `tone` 或 `ui` 时再加对应的成品（RGBA8），另有 `megacity/report.json`。

### 4.3 Megacity：连拍（连续帧）

```bash
pf-node --experiment <提交号> ... --resource device:<HONOR串号> --max-runtime-seconds 1800 --timeout-action graceful \
  --label "Megacity 连拍 60 帧两档" \
  --detach experiment dataset/megacity_replay.py <HONOR串号> \
  --so libVkLayer_refknobs.so --references mc-reference.json \
  --session-seconds 3000 --burst 60 --heights 540,1080 --channels depth,hdr,tone
```

- 每帧都会记下游戏的送显时间 `present_ns` 和帧间隔 `interval_ns`。连拍时游戏会变慢，相邻帧的真实时间间隔要看这两个字段，不能按固定帧率算。
- 档数越多越慢，实测速度如下：

  | 档位 | 帧率 |
  |---|---|
  | 两档 | 约 12.5 fps |
  | 四档 | 约 8.0 fps |
  | 四档加 4K | 约 5.3 fps |

  加上 `tone` 通道会再慢一些：两档、三个通道时约 9.5 fps。


### 4.4 原神：批量采集

每局的固定顺序如下：

1. 开局先看角色血量。血量低时，先用正常的游戏操作补满（比如传送到七天神像），再开始采。血量低时走位可能会死，复活界面会打断批量。
2. 前两段用 `--tone-check 2` 做诊断：在游戏自己的分辨率上重画一次，和游戏实际画面逐字节比对。比对一致才继续采，不一致脚本会自动停下。诊断段的数据不进数据集。
3. 正式采集。

```bash
pf-node --experiment <提交号> --research gi-native-multires-20261125 --direction gray-rerender-native-multires \
  --resource device:<REDMAGIC串号> --max-runtime-seconds 1500 --timeout-action graceful \
  --label "原神 第<N>局 种子<S>：<场景>" \
  --detach experiment dataset/gi_replay.py <REDMAGIC串号> \
  --so libVkLayer_refknobs.so --beauty --beauty-stage full \
  --batch 8 --batch-gap 10 --n 16 --tone-check 2 \
  --fan --enter-timeout 240 --att-rule "" \
  --nav-seed <S> --nav-run-prob 0 --scene <场景标签> --max-battery-c 40
```

常用参数：

| 参数 | 作用 | 建议 |
|---|---|---|
| `--batch K` | 一局采 K 段，每段一帧 | 6–10。太多会发热 |
| `--nav-seed S` | 段间随机变换机位的种子 | **每局必须不同**。每局都从同一个出生点开始，种子相同会拍到同一串机位 |
| `--nav-run-prob` | 段间短跑的概率 | 站在崖边等不宜跑动的位置时用 0 |
| `--heights` | 档位高度 | 默认 `540,720,1080,1440`；4K 加 `2160` |
| `--zoom-in N` | 采前先把镜头拉近 N 小步，让人物在画面里更大 | 1 步时人物约占画面高度的 65% |
| `--tone-check N` | 前 N 段做逐字节一致性诊断 | 每局 2 |
| `--knob 名=值` | 给层传诊断开关 | 只在排查问题时用 |
| `--fan` | 采集期间开散热风扇，收尾时还原 | 开 |
| `--qc` | 收尾后在节点上逐帧质检，并生成登记清单 | 也可以下载后在本地质检 |

输出（每帧每档）：

| 文件 | 内容 | 格式 |
|---|---|---|
| `f<帧>_replay_t_a0_<W>x<H>.raw` | 成品画面 | R8G8B8A8_UNORM |
| `f<帧>_replay_l_a0_<W>x<H>.raw` | 光照 HDR | B10G11R11_UFLOAT |
| `f<帧>_replay_g_a1_<W>x<H>.raw` | 物体本色 | R8G8B8A8_SRGB |
| `f<帧>_replay_g_a3_<W>x<H>.raw` | 深度 | D24_UNORM_S8，低 24 位，reverse-Z（越近值越大） |

除带界面的 `u_a0` 外，raw 都是**行从下往上存，读出后要上下翻转**；`u_a0` 从上往下存，不用翻（清单里标 `row_order: top_first`）。读平台下载的帧可以直接用 experiments 的 `dataset/read_frame.py`：各通道统一解成从上往下的数组，`--check` 校验 sha256，`--native` 算细节比值，`--png` 出和平台一样的预览。每帧另有一份 `replay.json`，记录每个 draw 实际读了哪张图、替换了多少处，以及未命中的原因。

**多局采集时**：每提交一局，都等它结束、电池降到 37 °C 以下再提交下一局。一局进不了世界时（网络错误、资源更新），用同一个种子重试；连续三次失败就停下，报告负责人。

### 4.4b 原神：连拍（连续帧，带运动矢量）

```bash
pf-node --experiment <提交号> ... --resource device:<REDMAGIC串号> --max-runtime-seconds 1500 --timeout-action graceful \
  --label "原神连拍 60 帧两档 + 运动矢量" \
  --detach experiment dataset/gi_replay.py <REDMAGIC串号> \
  --so libVkLayer_refknobs.so --beauty --beauty-stage full --heights 540,1080 \
  --burst 60 --burst-read tone,depth,mv --fan --enter-timeout 240 --att-rule "" --max-battery-c 40
```

- 连拍期间角色站着不动，脚本用单指慢慢水平拖镜头。拖动距离用 `--burst-pan` 设，持续秒数用 `--burst-pan-s` 设。**不用变速器。**
- 实测连拍几乎不拖慢游戏：两档 60 帧用时约 2.4 秒，约 25 fps。
- 每帧每档输出成品 `t_a0`、深度 `g_a3`、运动矢量 `v_a0`。整段拉回来后会写一份 `burst_manifest.json`，记录每帧的 sha256 和 `native_history` 标记。连拍时，层会把本档上一帧自己重画的结果当作历史（reads 里标 `tier_history`），所以每段只有第一帧（以及中途断开后的第一帧）会标 `native_history`。这类帧保留，但会标出来。
- **长序列**（experiments #45）：`--burst` 可以给到上千帧，到电池上限会自动收尾。实测两档 240/240 帧、四档 1200/1200 帧都连续，每帧都有送显时间。
  - 单段最长先卡在发热：四档从 34 °C 开拍，约 1450 帧到 40 °C；两档估计约 3500 帧。写盘（约 1–1.6 GB/s）和内存都不是瓶颈；按手机剩余存储算，约能存 1 万帧。
  - 每 100 帧的成本（一台红魔）：

    | 档位 | 手机采集 | 拉回到节点 | 数据量 |
    |---|---|---|---|
    | 两档 540/1080 | 4.3 s | 49 s | 3.9 GB |
    | 四档 540–1440 | 8.2 s | 163 s | 10.8 GB |

    每局另有约 2.5 分钟的固定开销（进世界、启动、恢复）。拉回最慢，瓶颈是 USB。agent 编排每局约 1 万 token。
  - 长序列数据量很大：四档 1200 帧约 130 GB。开拍前先确认中心磁盘够用。
- 运动矢量 `v_a0` 的格式是 A2R10G10B10，行同样从下往上存：
  - x 存在 R（bit 20–29），y 存在 G（bit 10–19）；
  - 每个分量按 `v = sign(c−509)·((c−509)/511.5)²` 解码，单位是 UV（乘以本档的宽或高就换成像素）；
  - 方向约定：按文件里原样的行序（第 0 行在画面最下面，y 向上，和 UV 一样），上一帧的位置 = 本帧像素位置 − v ×（本档宽, 本档高），x、y 都这样算。如果先把行翻成从上往下，y 要反号：上一帧 = (x − vx·W, y + vy·H)。
  - B 分量（bit 0–9）只出现 0 和 1023 两个值，像是一个标记位，含义没有核实过；A 恒为 0。
- 检验：`python3 -I experiments/dataset/gi_mv_check.py <burst 目录> --json mv-check.json`。做三项：
  - 变形检验：用运动矢量把上一帧变形过去，误差要明显低于不变形；
  - 跨档一致：1080 档缩小后和 540 档相比，平均差在 0.05 像素以内；
  - 运动矢量本身是按档原生的。
- 一段 60 帧两档的数据约 2.3 GB。`pf-node out <作业>` 整包下载没有大小上限，中断后再运行同一条命令就会接着下载。

### 4.5 看结果

```bash
pf-node jobs --brief
pf-node status <作业ID>
pf-node log <作业ID>
pf-node artifacts <作业ID>
pf-node out <作业ID> <相对路径>    # 只下一个文件或子目录；整个作业很大，不要整包下载
```

作业 `report.json` 里要核对：

- 各段是否命中，未命中的原因（`batch.missed`、`beauty_no_<步骤>`）；
- 电池温度；
- `restore` 是否成功；
- 游戏进程号前后是否一致。

**注意：帧号会在不同作业之间重复，处理时一律用（作业 ID，帧号）作键。**

### 4.6 质检

```bash
python3 -I experiments/dataset/beauty_batch.py <下载的 replay 目录> --out qc --job <作业ID> --scene <场景> \
  --result-id <结果ID> --dataset-name "<数据集名>" --expect-tiers 4
```

Megacity 用 `dataset/megacity_replay_qc.py`。逐帧判定规则如下，任一项不过，这一帧就不收：

| 检查 | 不合格条件 |
|---|---|
| 档位齐全 | 任一档、任一主通道缺失，或字节数不对 |
| 按档原生 | 光照或成品的原生比值低于物体本色的一半（`NATIVE_SHARE = 0.5`）。原生比值 = 最高档 Laplacian 方差 ÷ 最低档双三次放大后的 Laplacian 方差 |
| 全部重画 | `replay.json` 里有 `replayed: false` 的光照 draw |
| 上一帧历史 | 标了 `native_history`：光照读到了游戏上一帧留下的原生分辨率画面，约四分之一的帧会这样。批量数据集不收，连拍保留但要标出 |
| 跨档对齐 | 大档缩到小档后和小档对比，PSNR 过低（错位或损坏）或过高（疑似重采样） |
| 机位重复 | 和相邻保留帧几乎一样 |

另外再人工抽看几帧：把 1440 档和 540 档放大后的局部图并排看，细节（头发、文字、边缘）要明显更多。

### 4.7 发布与登记

登记后，数据集会出现在平台网页的「数据集」页上，支持逐帧浏览和下载。工具是 experiments 的 `dataset/release.py`，完整说明见 `python3 dataset/release.py --help`。它只读写本地文件；发布和登记的命令由它打印出来，再由操作者执行。

先把采集作业整个下载下来：`pf-node out <作业ID>`，目录名是 12 位作业号。再写一份模板 `template.json`，最少包含：

```json
{"result_id": "city-flight-20261204", "title": "都市飞行连拍",
 "labels": {"game_id": "com.unity.megacity.metro"},
 "dataset": {"name": "都市飞行", "version": "20261204", "purpose": "视频超分与插帧"},
 "limitations": ["写实测连拍帧率、时间戳口径和画面限制"]}
```

然后在 experiments 根目录下按顺序执行：

```bash
# 1. 清单：逐帧、逐档、逐通道核对 raw，生成 dataset-manifest.json（可传多个 --job）
#    原神作业会同时做质检，结果写进 release-qc.json，默认只收通过的帧
python3 dataset/release.py manifest --template template.json --scene <场景> \
    --job pf-node-out/<作业ID> --out work/publish/dataset-manifest.json
# 2. 预览：缩小预览、局部原像素图、原尺寸原图，以及 previews.json
python3 dataset/release.py previews --manifest work/publish/dataset-manifest.json --job pf-node-out/<作业ID>
# 3. 发布：按实际大小打印 repro/publish_reports.py 的发布命令，照着执行
python3 dataset/release.py plan --manifest work/publish/dataset-manifest.json --stage work/upload
#    数据量大时会分成多个图片包：逐个发布，用 pf-node wait <作业ID> 等每个包都成功，
#    再执行 release.py link，发布索引目录
# 4. 登记：生成 result.json，用平台的 node_results.manifest() 在本地校验，再打印 pf-node results register 命令
python3 dataset/release.py result --template template.json --hgamey ../hgamey \
    --manifest work/upload/index/dataset-manifest.json --publish-job <索引作业ID> --out work/result.json
```

如果 `pf-node` 不在 PATH 里，先把环境变量 `PF_NODE_CLI` 设成它的绝对路径。新版本取代旧版本时，在模板里填 `supersedes`。

登记是不可变的：结果 ID 一旦登记就不能改。写错了就登记一个新 ID 去取代它。

**声明和局限必须如实写**，至少包括：

- 哪些通道是按档原生的，用的什么证据；
- 被剔除的帧和原因；
- 与游戏实际画面的差别。比如原神的成品画面不经过游戏的时域抗锯齿，平坦处偏亮 0.4–1.3%，边缘没有抗锯齿；Megacity 只有不透明物体；
- 连拍时的实际帧率。

### 4.8 下载

- **网页**：「数据集」页点开某个版本，有「下载全部」「下载清单」；每帧有「下载这一帧」；每档有「原图」「原始文件」。
- **API**：`GET /dash/api/results/<结果ID>/download`
  - 加 `?list=1`：返回清单；
  - 加 `?frame=<帧>`：下载这一帧的 tar；
  - 加 `?frame=<帧>&tier=<WxH>&channel=<通道>`：下载单个文件；
  - 不带参数：下载整版 tar。
  - 支持断点续传。
- 大数据量建议在办公室局域网里下载，走公网入口很慢。

## 五、验收

每次采集都要能逐项给出证据：

1. 作业完成，`report.json` 显示恢复成功，进程号前后一致，电池温度没有超过 40 °C。
2. 原神每局的诊断段报告「逐字节相同」。
3. 质检保留的帧四档齐全，光照和成品的原生比值不低于物体本色的一半，没有 `replayed: false` 和 `native_history`。
4. 登记后，在平台数据集页上能逐帧看四档；`download?list=1` 的文件数和字节数与清单一致。

## 六、常见问题

| 现象 | 原因与处理 |
|---|---|
| 停在门口页或加载页，却判成已进世界；或者一直进不去 | 进世界的判据看血条和小地图箭头。夜间的门口页可能误判（已修）。加载超过 `--enter-timeout` 时，这一局记失败，用同一个种子重跑 |
| 某段没有文件，`beauty_no_tonemap` 之类 | 这 16 帧里没有出现某一步渲染。记进 `batch.missed`，接着采下一段，属于正常 |
| `light_reads_native_gbuffer` / `tonemap_reads_native_input` | 层发现这一档读到了原生分辨率的输入，于是整帧不出文件。偶发可以忽略；连续出现就停下，报告负责人 |
| 诊断段报「不一致」，批量停止 | 层版本或游戏版本有变化。停下，把这一局的作业 ID 报告负责人，不要换参数硬采 |
| 电池超过上限 | 脚本会原地等降温，最多 300 秒，还降不下来就停批。等手机凉下来再开下一局 |
| 下载慢或中断 | 用 `pf-node out` 只下需要的文件；网页和 API 都支持续传 |
| 层文件的 sha256 对不上 | 不要用，向管理员重新领取 |
