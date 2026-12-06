# 本文档为4象限的任务清单，全文书写大白话

## 问题1及解决模板：YouTube Music 音频下载失败且日志看不到具体原因

- [1796565061] 遇到的问题：同步任务里 yt-dlp 锁定的版本太旧（2026.10.26 / ejs 0.8.0），YouTube 改了播放器 JS 和默认客户端策略后容易下载失败，而且 `AudioResolver.resolve` 把异常全吞了，日志里只剩一句“Audio unavailable”，不知道是哪首歌、报了啥错；通用解决步骤：1. 到 GitHub 和 PyPI 查最新稳定版 `yt-dlp` 和 `yt-dlp-ejs` 的纯 Python wheel 并同步升级；2. 在 `AudioResolver` 日志里输出 `video_id`、异常类型和脱敏后的单行报错（去掉 URL 防止泄露签名参数）；3. 用工作流的 `check-audio` 模式在远端真实环境跑一遍失败的 `video_id` 验证下载和转码是否恢复。

## 问题2及解决模板：关闭浏览器后立刻备份档案偶发 FileNotFoundError

- [1796565061] 遇到的问题：历史失败记录（run 46329272199）里所有歌都同步完了，但在关闭浏览器后立刻做档案摘要/打包时偶发 `FileNotFoundError`，原因是 Chromium 子进程还没完全退出，临时文件或锁文件在遍历过程中消失；通用解决步骤：1. `BrowserSession.close()` 退出浏览器后短暂等待运行锁文件消失（最多 5 秒）；2. 在 `profile_digest` 和 `archive_profile` 遍历文件时跳过中途消失的瞬态文件（捕获 `FileNotFoundError`），同时保留 Cookies 存在性检查。

## 想做：

- [1796565261] 创建 PR，等 PR 上的远端 CI 全绿后合并到 `main` 并关闭 Issue #17

## 做完：

- [1796565061] 克隆 `C0verSnow/TGMusic` 仓库并切出 `feature/issue-17-fix-sync-failure` 分支
- [1796565061] 拉取并排查了 run 47649608704 以及近期所有失败 run（46329272199、44524465972、44031674794）的完整日志和源码
- [1796565061] 在 GitHub 和 PyPI 核对了 `yt-dlp` 2026.12.6 和 `yt-dlp-ejs` 0.9.0 的发布记录、YouTube 播放器修复内容和纯 Python wheel
- [1796565261] 升级 `requirements.txt` 中的 `yt-dlp==2026.12.6` 和 `yt-dlp-ejs==0.9.0`，给 `AudioResolver` 补齐失败脱敏日志、空结果保护和超限提示
- [1796565261] 修复 `BrowserSession` 关闭后备份档案的瞬态 `FileNotFoundError` 竞态，并给 `sync.yml` / `ci.yml` 的 `apt-get` 加上重试参数
- [1796565261] 补充 `test_audio_download.py` 和 `test_profile.py` 单测，更新 `README.md` 与 `docs/design.md`
- [1796565261] 远端 CI（run 47657521171）全部通过，`tests` 与 `docker_browser` 全绿
- [1796565261] 远端 `check-audio` 探针（run 47657538740）实测原失败歌曲 `fgOzN8pFnek` 成功下载并转码为 `.mp3`（5,008,365 字节）

## 没做：

- [1796565261] 未执行本地编译或本地测试运行（遵循仓库约定，全部验证走远端 CI 与远端探针）

## 在做：

- [1796565261] 整理四象限任务清单，补充远端验证结果记录后提交 PR
