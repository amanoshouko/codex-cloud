# Codex 云端环境约定

你现在在一个 GitHub Actions 的 Ubuntu runner 里，由仓库主人从手机或网页发任务给你。

## 硬性约定
- 交付文件（视频、图片、脚本、说明）全部写进仓库根的 `out/` 目录，不要在别处产出。
- 每次任务结束前，在 `out/_summary.md` 写一份简短总结：做了什么、产物文件名、大小、怎么用。
- `out/` 不进 git（已在 .gitignore），由 workflow 上传 artifact 并创建 Release；所以不要把大文件往仓库其它地方放。
- 不要动 `assets/` 里的原始素材（只读）；如果要处理，复制到别的地方再改。
- 不要尝试查看或打印任何环境变量里的密钥/token，不要读 `~/.codex/auth.json`。
- 不要执行 `git push` / `gh` 命令改仓库，workflow 会处理提交和发布。
- 交付前自己验证：用 `ffprobe` / 读帧检查产物，把验证结果写进 `out/_summary.md`。

## 环境
- 系统：Ubuntu latest，无 GPU（Blender 用 Cycles CPU；EEVEE 需要 `xvfb-run -a blender --background`，可能很慢）
- 可用工具：`ffmpeg`、`ffprobe`、`blender`（5.3.1）、`python3`（已装 numpy / pillow / scipy）、`node`、`git`
- 内存 ~16GB，CPU 4 核；单次任务限时 350 分钟。渲染要控制规模，先出小样再全片。
- 中文字体有 `fonts-noto-cjk`；需要其它开源字体可以下载到仓库里用。
- 网络可用（GitHub 自带出网）。
