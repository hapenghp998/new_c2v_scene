# Code-to-Video & 3D 动态场景工程规范（云端 / 本机通用）

> 本仓库用于承载程序化视频与 Blender 3D 动态场景项目。无论在 **Google Antigravity 远程云端（Linux）** 还是 **本机工作站（Windows + RTX 5090 + Blender 5.3）** 打开，均须自动遵循本规范，并按需激活仓库内嵌技能 `.agents/skills/nano-code2video/SKILL.md`。

---

## 1. 通用回复与工程约定

- **回复语言**：始终使用中文回复。
- **文件分工原则**：
  - Git 仓库仅存放轻量代码（`*.py`、`*.ps1`、`*.sh`）、规则与 Skill；
  - 大体积 3D 资产包（`.blend`、高模贴图包、渲染成品 `.mp4`、压缩包 `.zip`）不入 Git，统一通过 **Google Drive** 在云端与本机之间摆渡，本机统一落盘到 E 盘工作区 `E:\AntigravityWorkspace\`。

---

## 2. `nano-code2video` 工程闭环（必遵）

新建或升级任何程序化视频 / Blender 3D 动画项目时，必须先阅读 `.agents/skills/nano-code2video/SKILL.md` 及对应技术栈参考文档（如 `references/blender.md`、`references/audio.md`），并执行以下闭环：

1. **扁平化最小文件拓扑**：每个独立项目/版本保持精简结构（场景构建脚本 `scene.py` + 独立解耦音频脚本 `audio.py` + 单路径渲染驱动 `render.ps1` / `render.sh`），避免冗余包装与临时调试开关残留。
2. **声明式数据表 + 固定随机种子**：灯光挂点、场景道具、运镜段落、移动车辆/粒子参数均用元组/列表声明并单循环构建；所有随机分布使用固定确定性种子，确保跨环境 100% 可复现。
3. **低成本 Contact Sheet 多帧 Look-Dev（严禁盲目直接跑全帧长渲染）**：
   - 正式长渲染前，必须先抽渲 `6–8` 个覆盖全片时间轴的关键帧（低分辨率/低采样），用 `ffmpeg` 拼成单张 `3×2` 或 `4×2` Contact Sheet 一次性目检；
   - 重点排查穿帮、悬空模型、曝光过爆/死黑、贴图丢失与动态幅度是否足够；
   - 经 1–2 轮目检修正并移除临时预览开关后，再跑单路径全帧终版。
4. **精确声画同步**：
   - 硬编码 `W, H, FPS, DUR` 与 `SR = 44100`，严格对齐 `N_FRAMES = int(round(DUR * FPS))` 与 `N_SAMPLES = int(round(DUR * SR))`；
   - 音频优先使用纯 `numpy` FFT 滤波 + Python 标准库 `wave` 生成（零 `scipy` 依赖，兼容 Blender 内置 Python），并带 `NaN`/`Inf`/静音/长度断言；
   - 封装时不使用 `-shortest` 掩盖音画时长漂移。
5. **成片一步验收**：渲染结束后一次性用 `ffprobe` 校验分辨率、帧率、帧数、音画时长完全一致，并抽检关键帧画面后清理临时帧目录。

---

## 3. 3D 场景“去静态化”与真实物理动态原则

避免做出“静态图动镜头”的僵硬感，构建 3D 室外/建筑/自然场景时默认纳入以下物理动态层次：

1. **全局统一风场与阵风包络（Global Wind & Gust Field）**：
   - 定义共享的连续阵风函数 `gust(t)`（含主阵风波峰与微扰），联动驱动布料/旗帜行波、植被空间相位摇曳、水面风斑、飘落粒子与同步立体声环境音。
2. **多层物理水面（绝不使用未扰动的死平清漆）**：
   - 水面材质必须关闭未接波纹的清漆层（`Coat Weight = 0.0`），使用物理 `IOR = 1.333`；
   - 结合“镜头/主体区域聚焦细分网格 + Geometry Nodes 多向涌浪与岸线干涉波 + 4D 演化细波法线 + 移动粗糙度风斑（Cat's Paws）”，让建筑与灯光倒影真实破碎摇曳。
3. **植被分级气流响应**：
   - 按空间坐标沿风向施加相位延迟，体现阵风扫过林冠的波浪感；近景主角树叠加树冠弯曲形变（如 `SIMPLE_DEFORM` Bend）与飘叶粒子。
4. **真实物理受光与光影流动**：
   - 对 AI 生成（如混元 3D）或摄影测量资产做去烘焙阴影处理，接入干净 PBR 法线/粗糙度贴图，让立体明暗由真实物理光源决定；
   - 外墙灯具采用射线检测（`ray_cast`）精准贴墙吸附，消除悬空；窗内光与壁灯通过提高 Cycles 反弹（`max_bounces >= 10`）实现真实窗洞内壁、屋檐、外墙溢色与湖面倒影，减少外部假补光灯；
   - 辅以高空不可见云层阴影遮罩（Cloud Shadow Gobo）与天光微幅演进，以及远景移动车灯、灯火大气微闪、游船/薄霭等克制克己的生态细节。

---

## 4. Blender 5.x 与本机 RTX 5090 渲染避坑指南

- **OptiX 缓存防每帧重编（提速 8× 关键）**：
  - 命令行执行 Blender 渲染前，必须将 `OPTIX_CACHE_PATH` 与 `CUDA_CACHE_PATH` 指向工作区内可写目录（例如 `<项目根目录>/.cache/optix`），防止沙盒环境下默认缓存目录不可写导致每帧重编译 OptiX 内核。
- **错误显式熔断**：调用 `blender --background` 时始终附带 `--python-exit-code 1`，避免 Python 异常时静默返回退出码 `0`。
- **Blender 5.0–5.3 API 兼容**：
  - 输出格式设置必须先设置 `scene.render.image_settings.media_type`（`"IMAGE"` 或 `"VIDEO"`），再设置 `file_format`；
  - 新版 `Action` 不再直接暴露旧版 `.fcurves`，线性运动请直接按步长插帧；
  - 避免依赖已弃用的 `Material.use_nodes`（Blender 5.x 新建材质默认已启用节点树）。
- **云地协同交接**：若在云端完成建模/布景需交回本机 RTX 5090 终渲，打包前执行 `bpy.ops.file.pack_all()` 并校验 `Unpacked external images: 0`，上传压缩包至 Google Drive 并附精确字节数供本机校验。
