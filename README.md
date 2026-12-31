# Daily News Dashboard

一个完全独立的每日新闻聚合看板：Google News RSS → Python → GitHub Actions → JSON → GitHub Pages。

## 功能

- 11 个新闻主题，每个主题默认最多 6 条
- Google News RSS 多查询采集
- URL 与标题辅助去重
- 中文、英语、法语保留原语言；其他语言在 LLM 可用时翻译为法语
- LLM 不可用时保留 RSS 标题和摘要，不阻断采集
- 响应式网页、主题筛选、实时搜索、已译法语筛选
- 每日 UTC 06:00 自动运行，也可手动触发

## 部署

1. 在 GitHub 创建仓库 `daily-news-dashboard`。
2. 将本项目所有文件上传到仓库根目录，并推送到 `main` 分支。
3. 打开仓库 **Settings → Actions → General → Workflow permissions**，选择 **Read and write permissions**。
4. 打开 **Settings → Pages**，选择 **Deploy from a branch**，分支 `main`，目录 `/docs`。
5. （可选）在 **Settings → Secrets and variables → Actions** 添加：
   - `LLM_API_KEY`
   - `LLM_BASE_URL`（兼容 OpenAI 的 API 根地址，例如服务商文档给出的 `/v1` 地址）
   - `LLM_MODEL`
6. 打开 **Actions → Daily News Digest → Run workflow**，手动运行一次。
7. 等待成功后访问 GitHub Pages 页面。

不配置 LLM Secrets 时，采集仍可运行，但不会进行模型摘要或非白名单语言翻译；会展示 RSS 原始标题与摘要片段。

## 本地运行

```bash
python -m venv .venv
source .venv/bin/activate  # Windows: .venv\Scripts\activate
pip install -r requirements.txt
python scripts/fetch_and_summarize.py
```

如需本地调用模型，请设置 `LLM_API_KEY`、`LLM_BASE_URL`、`LLM_MODEL` 环境变量。

## 重要说明

- GitHub Actions cron 使用 UTC：`0 6 * * *` 对应巴黎冬令时 07:00、夏令时 08:00。
- GitHub Actions 的定时任务可能因平台负载延迟，不是精确到分钟的 SLA。
- Google News RSS 链接可能是 Google 跳转链接；前端保留 RSS 返回链接。
- `langdetect` 对极短文本可能判断不稳定；脚本对无法判断的内容标记 `unknown`，不擅自翻译。
- LLM 费用、免费额度、速率限制取决于所选服务商。
- GitHub Pages 是静态托管，不运行 Python；抓取任务由 GitHub Actions 执行。

## 调整每类新闻数量

在 GitHub Actions 环境变量 `MAX_ITEMS_PER_CATEGORY` 修改默认值 `6`，或在本地设置同名环境变量。
