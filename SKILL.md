---
name: fanqie-audiobook
description: 番茄小说有声书下载。通过 fq 命令行工具（Windows 构建产物）按版本号检查更新、按书名或书籍 ID 查询书籍、下载 AI 朗读（可选音色）或真人朗读音频，并用 ffmpeg 统一转 mp3、可选倍速与拼接成一个文件。
---

# 番茄小说有声书下载

本技能用 `fq`（番茄小说下载器）下载番茄小说的有声书。`fq` 的可执行文件由 GitHub Actions 从上游 `addallno/FanqieCLI` 自动构建 Windows 版本，本技能按版本号检查并更新它。

## 环境与路径

- 技能目录（记为 `$SKILL`）：`~/.workbuddy/skills/fanqie-audiobook`（Windows：`C:\Users\<用户>\.workbuddy\skills\fanqie-audiobook`）
- `fq.exe` 固定位置：`$SKILL/bin/fq.exe`
- 依赖：`ffmpeg`（转码/拼接/倍速）、`gh` 或 `curl`（检查更新）
- 网络：`git`/`gh`/`curl` 走 `http://127.0.0.1:10809` 代理（本机约定）

## 一、检查并更新构建产物（fq.exe）

固定构建源：`https://github.com/sidazhang123/FanqieCLI`（fork，定时同步上游并自动构建 Windows exe，产物名 `fq-<版本号>-windows-x86_64.exe`）。

> **更新判断口径（重要）**：不能用 `fq.exe version` 判断是否更新——它输出的是**上游版本号**（如 `fq 0.47.0`），多次不同构建可能都是同一个上游版本号，无法区分。要以 release 的 **`tag_name`（形如 `win-<sha>`，即构建 commit 的 sha）** 为准，并把它**持久化到本地**，下次才能可靠对比 action 是否有新构建。

本地版本记录文件（记为 `$VER`）：`$SKILL/bin/fq.version`，内容为上次同步的 release `tag_name`（如 `win-5f3752615c0b254fe9d429ea33c3208c21719469`）。

1. 读本地已同步的 tag（不存在则视为「未记录」，需下载）：

```bash
cat "$SKILL/bin/fq.version" 2>/dev/null || echo "<none>"
```

2. 查最新 Release 的 tag 与资产名：

```bash
gh api repos/sidazhang123/FanqieCLI/releases/latest --jq '{tag:.tag_name, name:.name, assets:[.assets[].name]}'
# 或用 curl：
curl -s --proxy http://127.0.0.1:10809 https://api.github.com/repos/sidazhang123/FanqieCLI/releases/latest
```

3. 对比：本地 `$VER` 与最新 release 的 `tag_name` **一致 → 无需更新**；不一致（或本地无记录）→ 下载最新 exe 覆盖到 `$SKILL/bin/fq.exe`：

```bash
curl -L --proxy http://127.0.0.1:10809 -o "$SKILL/bin/fq.exe" \
  "https://github.com/sidazhang123/FanqieCLI/releases/latest/download/fq-<版本号>-windows-x86_64.exe"
```

4. 下载成功后，**把新 tag 写回本地记录文件（强制）**，否则下次仍无法判断：

```bash
echo "<最新 tag_name>" > "$SKILL/bin/fq.version"
```

辅助校验（可选）：`"$SKILL/bin/fq.exe" version` 输出 `fq <上游版本号>`，仅用于确认 exe 可正常运行，**不作为更新判断依据**。

## 二、书名查询

1. 模糊搜索书名：

```bash
"$SKILL/bin/fq.exe" search "<关键词>"     # 返回书名、作者、book_id（# 后的一串数字）
```

2. 查不到时的兜底（按顺序）：
   - 换更独特的关键词重试（如截取书名中的独特词组），或用完整书名再搜；
   - 提醒用户：打开「番茄小说」App / 网页版找到该书，复制书籍 ID（一串数字）发回来；
   - agent 自行从番茄网页版 `fanqienovel.com` 模糊搜索书名，列出候选让用户挑选，拿到 ID 后继续。

3. 拿到 `book_id` 后：

```bash
"$SKILL/bin/fq.exe" info audio <book_id>      # 查所有 AI 音色编号与名称
"$SKILL/bin/fq.exe" info chapters <book_id>   # 查目录（含 item_id，确认章节序号）
```

## 三、有声书下载

- AI 朗读（音色选择，音色编号用 `info audio` 查）：

```bash
"$SKILL/bin/fq.exe" fetch audio <book_id> -T ai --tone <音色编号> -r <范围> -o <输出目录>
```

- 真人朗读：

```bash
"$SKILL/bin/fq.exe" fetch audio <book_id> -T real -r <范围> -o <输出目录>
```

- 范围格式：单章 `N` 或 `N-N`；多章 `1-50`、`-5`、`10-`。
- 每个音色用独立输出目录，避免同名文件互相覆盖。
- 常见 AI 音色：`1`甜美少女 / `2`清亮青叔 / `4`成熟大叔 / `5`开朗青年 / `6`温柔淑女 / `74`成熟大叔升级版（以 `info audio` 实时为准）。

## 四、转换、拼接、倍速（ffmpeg）

格式统一 mp3（固定，不询问用户）；倍速与是否拼接询问用户。

1. 转 mp3（源为 Opus 的 .ogg/.m4a）：

```bash
ffmpeg -y -hide_banner -loglevel error -i <in.ogg|in.m4a> -c:a libmp3lame -b:a 128k <out.mp3>
```

2. 倍速（原始 / 1.2x / 1.4x / 1.6x，atempo 取值 0.5~2.0）：

```bash
ffmpeg -y -hide_banner -loglevel error -i <in> -filter:a "atempo=<倍速>" -c:a libmp3lame -b:a 128k <out.mp3>
```

3. 拼接成一个音频（先逐文件转成 mp3，再合并）：

```bash
# 生成 filelist.txt（每行 file '路径'），然后：
ffmpeg -y -hide_banner -loglevel error -f concat -safe 0 -i filelist.txt -c copy <merged.mp3>
# 少量文件也可直接 concat 协议：
ffmpeg -y -hide_banner -loglevel error -i "concat:a.mp3|b.mp3|c.mp3" -c copy <merged.mp3>
```

4. 组合流程：逐文件「倍速 + 转 mp3」→ 需要拼接时再 concat 合并。

## 注意事项

- **流程收尾（强制）**：完整流程（下载 → 转码/倍速/拼接）结束后，删除 fq 下载的原始中间文件目录（.ogg/.m4a），只保留最终 mp3，不残留中间文件。
- **交付前检查大小异常（强制）**：交付前对比同批音频文件大小，找出体积明显异常的（远小于/远大于相邻文件）；对异常文件用 ffprobe 验证有效性（时长/格式）。若标题属「作者闲聊」等画外音（天然很短）可忽略；否则重新下载并转码。最终仍异常的文件必须向用户报告。
- `fq` 下载的原始音频是 Opus 编码（.ogg/.m4a），必须用 ffmpeg 转 mp3 才能通用播放。
- 音色 `2/4/97` 可能返回相同内容（番茄服务端行为，非下载错误）。
- 上游大改导致 fork 的 Windows 构建失败时，到 `github.com/sidazhang123/FanqieCLI/actions` 查看 Sync upstream / Build Windows EXE 状态；补丁失效需按仓库 README 重新生成 `patches/windows-build.patch`。
