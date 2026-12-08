# 小问号拆拆 · 网站保活（GitHub Actions）

用 GitHub 定时访问科普站页面，满足 InfinityFree「定期有访问」的保活要求，同时兼作健康检查：
任何一轮里有 URL 访问失败（重试一次后仍非 200），本次 run 变红，GitHub 会邮件通知仓库所有者。

- 站点：https://xiaoge-blog.wuaze.com/
- 频率：每 30 分钟一轮（GitHub Actions schedule，可能有几分钟抖动，远小于 InfinityFree 的 24h 阈值）
- 清单维护：新文章发布后，往 `urls.txt` 加一行即可（`#` 开头是注释）

来源：本机原方案是 `C:\Users\gaoge\Documents\Loomy Workspace\网站保活.py` 长驻进程，
2026-12-08 起迁移到本仓库，本机脚本保留作应急。
