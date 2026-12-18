# codex-cloud

用 GitHub Actions 在云端跑 OpenAI Codex CLI 的私有仓库。手机发一句话 → 云端 Codex 干活（写代码 / Blender 渲染 / ffmpeg 剪视频）→ 产出自动发成 Release，手机点链接下载。

## 手机怎么用

**方式 A（推荐，手机 GitHub App）**
1. 打开仓库里的 Issue「任务队列」（没有就新建一个）
2. 在 Issue 里评论，以 `!codex` 开头，后面写任务，例如：
   ```
   !codex 把 assets/A.mp4 和 assets/B.mp4 按 switch_plan.json 剪一版预览，输出 out/preview.mp4
   ```
3. 等 Actions 跑完（通常几分钟到几十分钟），Issue 里会自动回复总结和「下载产物」的 Release 链接
4. 点链接下载视频

**方式 B（手机浏览器）**
仓库 → Actions → codex-cloud → Run workflow，填 prompt（可选 model / effort / 素材直链），点 Run。

**可以排队**：每次评论都会触发一次运行，带同一 Issue 的会串行执行。

## 仓库 Secret

- `CODEX_AUTH_JSON`：本机 `%USERPROFILE%\.codex\auth.json` 的完整内容（ChatGPT 登录态）。
- 更新方法（本机 PowerShell）：
  ```
  gh secret set CODEX_AUTH_JSON --repo amanoshouko/codex-cloud < "$env:USERPROFILE\.codex\auth.json"
  ```
- 如果本地 Codex 某天掉登录，重新登录后把上面的命令再跑一遍即可。

## 素材怎么放进来

- 小文件（< 100MB）：从电脑直接 push 到 `assets/` 目录。
- 大文件：先在电脑上打包上传网盘拿直链，在 Run workflow 的 `assets_url` 里填直链，workflow 会下载并解压到 `assets/`。

## 目录

- `.github/workflows/codex.yml` — 云端运行流程
- `AGENTS.md` — 给云端 Codex 的项目规则（产物写 `out/` 等）
- `assets/` — 输入素材（可放）
- `out/` — 产物目录（不进 git，走 artifact + Release）

## 限制

- GitHub 托管 runner 无 GPU：Blender 只能 CPU（Cycles CPU / EEVEE 需 xvfb 且很慢），比 RTX 4060 慢很多，渲染规模要控制。
- 私有仓库每月 2000 分钟 Actions 免费额度；单次任务最长 350 分钟。
- 单文件 Release 附件 ≤ 2GB。
