# Code2Video Template（Antigravity 云端 / 本机通用模板仓库）

本模板仓库已预置：
- `AGENTS.md`：Code-to-Video、Blender 5.x / RTX 5090 渲染避坑与 3D 动态场景物理方法论（本机与云端 Remote Agent 打开即自动生效）。
- `.agents/skills/nano-code2video/`：NVIDIA 开源的 `nano-code2video` 技能包（含 `SKILL.md`、`references/` 与 `assets/`，独立维护，与本机 Codex 零冲突）。
- `.gitignore`：自动忽略 `.blend`、`.mp4`、`.zip`、`.cache/`、`build/`、`out/` 等大体积与临时产物（大文件走 Google Drive 摆渡）。

## 如何在下一个新对话中使用
1. **在 GitHub 上点 `Use this template` → `Create a new repository`**，按新项目命名（例如 `my-new-c2v-scene`）。
2. **云端远程新任务（Remote Agent）**：在 Antigravity 新建远程对话时直接挂载这个新仓库，系统会自动发现 `AGENTS.md` 与 `.agents/skills/nano-code2video/`。
3. **本机新任务（Windows + RTX 5090）**：克隆到 `E:\AntigravityWorkspace\<新项目名>` 并在 Antigravity 中打开该目录即可直接开工。
