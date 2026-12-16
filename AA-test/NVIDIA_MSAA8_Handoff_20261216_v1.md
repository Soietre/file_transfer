# NVIDIA GPU 原生 MSAA 8× 测试输入与单一变量控制规范

版本 NV-AA8-20261216-v1 · 适用于另一台 NVIDIA Windows / Linux 工作站 · 交付内容为冻结输入与校验工具。目标机编写并运行 Vulkan 渲染程序。

## 直接交给另一台机器的 ChatGPT

> 请在这个目录旁新建工程，按本文实现离屏 Vulkan MSAA 8× 测试。先执行 python verify.py，检查 NVIDIA 物理 GPU、驱动、8× 颜色和模板附件及标准点位。通过后用 inputs/jobs.jsonl 的原始顶点和 fills 顺序执行 smoke，再跑 pilot，确认无配置错误后跑 all。每笔重新清 Stencil，同帧保留八份采样点颜色，最后只 Resolve 一次。只用 GPU 实际回读，禁止拿软件模拟或参考图代替。按第六节回传原始 RGBA、PNG、日志、设备信息、源码及复现命令。能力不符时记录 unsupported 和证据，停止正式计分。不要修改 inputs、verify.py 或旧结果。先做 native，q4 仅作独立诊断。

## 一、比较要回答什么

1. 主测 native 比较相同输入在 NVIDIA 硬件 MSAA、CModel MSAA 和 CModel STC AA 上的结果。固定几何、填充批次、颜色、采样目标和输出格式，只更换被测实现。硬件光栅精度、模板宽度和 Resolve 舍入可能不同，结果只能归因到整个实现。Apollo510 是另一组硬件观测，其实际点位未获 SDK 确认。
2. 若要**单独**验证颜色合成，把同一套已经算好的逐笔 sample mask 分别送入逐点保色与逐笔保色两条模型路径。现有 CModel 已做这项对照。不能用跨设备图差直接证明某种混合机制有误。
3. 补充诊断 q4 使用同一台 NVIDIA、同一渲染器，唯一变化是顶点量化。独立输出目录，不替换 native。NVIDIA CSAA、自定义采样、低倍数回退及性能跑分均不加入这轮主测。

## 二、先验输入，再选规模

在解压目录用 Python 3.9+ 运行，无第三方依赖。不要经编辑器重存 JSONL。

~~~sh
python verify.py
python verify.py --set smoke
python verify.py --set pilot
~~~

|清单|帧数|用途|
|---|---:|---|
|inputs/smoke.txt|38|每组取第 001 帧，先核对坐标、通道、填充、读回|
|inputs/pilot.txt|646|A、O、M、i × 两字号 × 四场景 × 17 帧，加 6 条三角形序列 × 17 帧|
|inputs/jobs.jsonl 全部|13,498|字母 7,072 帧，三角形 6,426 帧，用于正式汇总|

两个 txt 每行是一个完整 id，均为全量子集。按原清单顺序筛选，禁止把三次结果叠加计数。每次独立运行写入新目录。完整集原始 ROI 约 6.3 GiB，建议预留至少 10 GiB。

### 输入格式

inputs/manifest.json 固定配置、来源摘要和文件 SHA-256。jobs.jsonl 每行一个完整帧，UTF-8，字段如下。

|字段|执行约定|
|---|---|
|id|唯一回传键，含目录，无扩展名。保持大小写与斜杠|
|case_id、group、frame|用例、场景、帧序号 0…16。三角形方向见 id 中间字段|
|roi|全画布 [x,y,width,height]，原点左上。用作裁剪及回读范围，几何坐标仍在整张画布内|
|fills|按数组顺序执行，一个元素代表一次逻辑填充。不得按三角形单独涂色|
|fills[i].rgba|直通 RGBA 浮点 0…1，本批全部不透明|
|fills[i].triangles|有向三角形数组，每个为 [[x0,y0],[x1,y1],[x2,y2]]。第一个顶点和绕向均保留|

例：triangle/T1_L16_A0/horizontal/frame_000 第一笔是白色，顶点 (384,256)、(400,256)、(384,268)，ROI 为 (160,32,512,512)。在整幅画布绘制，回读后首顶点对应 ROI 坐标 (224,224)。以文件为准。

- 字母用 A–Z、a–z，12/24 px。逐帧已包含 1/16 px 水平移动和偏移图层位置。单笔白字、同色同位重复、同位先红后蓝、错位先红后蓝各 1,768 帧。字形为原 CModel 细分后的有向三角扇，沿用变尺寸 ROI。禁止重载字体、hinting、重新细分或二次平移。
- 三角形保留原 float32 坐标、旋转方向和相位。T1 普通 459 帧，T2 细长 1,836 帧，T3 完整矩形 459 帧、一次填充 1,836 帧、两次填充 1,836 帧。RECT 由四边形按原首点展开成两个三角形。ONE_FILL 是同一笔内的两个三角形，TWO_FILLS 是两笔各一个。保留 AC/BD 对角线和 01/10 顺序。不得合并或拆开 fills。
- 逻辑相位序列用来评估运动稳定性，帧和帧之间不传颜色。无需依赖显示器刷新率或真实时间。

## 三、锁定绘制条件

|项目|固定值或处理|
|---|---|
|设备|Vulkan 实体 NVIDIA GPU，vendorID 0x10DE。保存设备枚举、所选设备、驱动版本、API、系统及能力查询。禁用软件 ICD|
|渲染目标|离屏 1280×720。8× VK_FORMAT_R8G8B8A8_UNORM 颜色附件、8× 含 Stencil 的附件、同格式 1× Resolve 目标。逐格式及实际 usage 查询 8× 支持|
|坐标|左上角 (0,0)，x 右 y 下，像素 [x,x+1)×[y,y+1)。正高度 viewport (0,0,1280,720)，顶点着色器输出 (2x/1280−1, 2y/720−1, 0.5, 1)。无额外翻转、半像素平移、缩放或居中|
|清屏|每帧一次不透明黑 (0,0,0,1)，每笔单独清 Stencil 为 0。两笔间严禁清颜色、丢弃附件或 Resolve|
|几何|实心 triangle list，剔除关闭，深度关闭。按三角形方向更新模板，所有轮廓同笔累计。禁止逐三角形直接混色|
|颜色|常量纯色，Source-over。RGB 用 SRC_ALPHA / ONE_MINUS_SRC_ALPHA，Alpha 用 ONE / ONE_MINUS_SRC_ALPHA。关闭 sRGB、额外 gamma、滤镜、抖动、后处理、缩放、屏幕截图路径|
|多采样|8×，所有采样位开启，关闭 Alpha-to-Coverage、Alpha-to-One、额外 sample shading、保守光栅和可变速率着色。最终对 8 个点等权 Resolve|
|唯一可变项|native 输入按原值转 float32。q4 诊断才使用 floor(float32(v) × 16 + 0.5) / 16。禁止把 Q4 结果贴上 native 标签|

**采样点确认。** 查询 standardSampleLocations 并确认实际两个多采样附件均为 8×，未覆盖标准布局。按 Vulkan 规范，像素左上角为原点，s0…s7 的坐标分子如下，每对除以 16。

~~~text
(9,5) (7,11) (13,9) (5,3) (3,13) (1,7) (11,15) (15,1)
~~~

标准点位标志为 false 或无法证明布局时，可另外做点位探测并保存原始证据。未确认同点位、缺少 8× 支持、使用 4× 替代或只有软件设备时，写 unsupported.json，记录原因与查询输出，不得当作标准 8×。禁止直接把预期能力填入设备日志。

## 四、每帧处理顺序

~~~text
clear color[8] = black opaque
for fill in fills (original order):
    clear stencil[8] = 0                 # 只清模板
    stencil pass: color writes OFF
    for every signed triangle of this fill:
        front +1, back -1 on covered samples
    barrier: stencil writes visible to cover
    cover pass: stencil != 0, stencil writes OFF
    blend fill.rgba once into each passing color sample
    ensure prior attachment accesses complete before reuse
resolve color[8] -> RGBA8 once
wait -> read exactly ROI -> save bytes and frame log
~~~

推荐同一 render pass 内保留 MSAA 颜色，最终结束时才解析。Stencil 通过操作可用 INCREMENT_AND_WRAP / DECREMENT_AND_WRAP，读写掩码 0xFF，失败 KEEP。模型使用 int32 Non-zero。冻结数据每笔至多 36 个三角形，因此绝对绕数小于 256，8 位回绕可保持非零判定。禁止无符号双端夹取，否则从 0 减 1 会丢失负贡献。Cover 用覆盖 ROI 的整屏三角形执行一次，不能把同笔每个扇三角形都着色一次。逻辑 Fill 数与底层 vkCmdDraw 次数分别记录。

## 五、部署自检与分歧定位

1. 先检查黑底、白字、红蓝顺序、方向、ROI 宽高与 Alpha。读回前等 GPU 完成，遵守缓存同步，去掉行填充。极细三角形可能全黑，照实保存并标记。
2. 用 T3_L64_A22p5 的 vertical/frame_001 对照 RECT、AC_01_ONE_FILL、AC_01_TWO_FILLS。全画布 (398,280) 即 ROI (238,248)。模型在此例两笔的掩码为 0x8D、0x72，互补。正确保留样本颜色时预期白色 255。若出现约 191，优先排查是否提前 Resolve 或把覆盖率乘到像素 Alpha。禁止按预期改图。
3. 同色同位重复应检查是否与单笔白字一致。同位红后蓝应检查是否残留红色。偏移重叠允许露出红色。保留正常和异常帧，记录首个差异坐标。有条件额外保存每点颜色，仅供诊断。
4. 先查哈希、帧号、输入和通道，再查像素中心、点位、绕向、模板清零、颜色保留和舍入。硬件精度与模型 Q4 不同可能产生边界差异。多帧差异不等于测试失败，不能调点位或挑帧来追平模型。

## 六、交付目录与校验

每个 variant 和集合单独存放，例如 results/native_smoke。运行目录下必须有以下内容。

~~~text
run.json
frames.jsonl
raw/<id>.rgba
images/<id>.png
evidence/       设备能力、日志、运行命令、异常帧说明
src/            源码、着色器、构建配置及版本
~~~

raw 每像素依次为 R、G、B、A 四个 uint8，行从上到下，左到右，紧密排列，无头、无 stride padding。宽高来自本帧 roi。PNG 由校验程序从同一份 raw 无损生成，留空 images 目录即可。不得使用模型图补硬件缺帧。

run.json 示例字段如下。尖括号必须替换为实际值。samples 等配置也必须据实填写。sample_proof 填证据路径及依据。若设备不能按主测配置运行，按第三节处理。

~~~json
{
  "set":"smoke", "variant":"native", "hardware":true,
  "gpu":"<GPU名称>", "vendor_id":"0x10DE", "device_id":"<设备ID>",
  "os":"<系统>", "driver":"<驱动版本>", "api":"Vulkan <版本>",
  "build_id":"<代码版本或哈希>", "subpixel_bits":"<subPixelPrecisionBits 实测值>",
  "framebuffer":[1280,720], "color_format":"VK_FORMAT_R8G8B8A8_UNORM",
  "stencil_format":"<实际格式>", "samples":8, "stencil_samples":8,
  "sample_proof":"<证据路径及依据>", "resolve":"final_only",
  "xy_over_16":[[9,5],[7,11],[13,9],[5,3],[3,13],[1,7],[11,15],[15,1]],
  "input_sha256":"0a9b71bd22431dfa014c096e397720f0bd11840f8c8e9ab5ecbb2c0004ffbbd3"
}
~~~

frames.jsonl 每帧一行。sha256 为该帧 .rgba 全部原始字节的小写 SHA-256。失败保留失败记录和原因，不得伪造成功。

~~~json
{"id":"font/U0041_12/single_white_001","status":"ok","fill_count":1,"resolve_count":1,"sha256":"<原始字节哈希>"}
~~~

~~~sh
python verify.py --set smoke --run results/native_smoke --png
python verify.py --set pilot --run results/native_pilot --png
python verify.py --set all --run results/native_all --png
~~~

保存校验日志。校验覆盖输入哈希、配置声明、回传 ID 完整性、重复项、长度、字节哈希、Alpha 和三角形灰度通道。它不能证明 GPU 执行真实性，也不做画质验收，仍需检查设备证据和源码。原始帧、预览、程序与报告一起打包回传。正式统计只纳入完整目标集合。

## 七、统一评价

原机按 id 匹配已冻结参考图和公共边缘区域。交接包刻意不提供候选输出与参考像素，防止将参考当输入。接收方无需重新生成 Golden。字体用原始曲线每像素 32×32 密集采样，三角形用原始浮点顶点解析面积。画布 ROI 是回读窗口，评价 ROI 是原机保存的像素掩码，不能对整幅黑底计算均值。

- 边缘 MAE 计算归一化 RGB 与参考的绝对误差，先平均通道，再合并同组边缘像素求平均。
- P95 对同组全部边缘像素误差排序，取从 1 开始第 ceil(0.95 × N) 个，不能平均各帧的 P95。
- 动态 RMS 先算每帧有符号残差，再对相邻帧残差之差在两帧边缘并集内求均方根。相同序列 17 帧产生 16 对，不首尾相连。smoke 不计动态指标。
- T3 内部共边另外统计接缝 MAE 与偏暗像素数，范围为距对角线不超过 1.5 px、投影在线段内且距所有外边大于 2 px 的像素中心。RECT、一次和两次填充分开报告。
- 逐帧匹配率、最大通道差、差异图与设备异常单列。原始输出不做 gamma 修正、平移配准或去噪。质量测试不推算带宽、功耗和实际显示闪烁。

## 规范依据

- [Vulkan 标准采样位置，表 4](https://docs.vulkan.org/spec/latest/chapters/primsrast.html#primsrast-multisampling)
- [Vulkan 设备限制与能力](https://docs.vulkan.org/spec/latest/chapters/limits.html)
- [Vulkan 渲染通道和 Resolve](https://docs.vulkan.org/spec/latest/chapters/renderpass.html)
- 本批冻结来源为 AA_4X_8X_Font_Board_Handoff_20261215_v2/8x 的逐帧几何、AA_Triangle_Input_Spec_20261216/inputs/frames.jsonl。三角形源数据已与首次对比归档逐字节核对。几何展开依据 quality-test/aa/font_vulkan8_compare.py 与 triangle_compare.py。
