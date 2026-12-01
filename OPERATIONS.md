# 运维手册

项目目录：`/mnt/ssd01/stocks`  
主要依据：`CODEX_LOCAL_KNOWLEDGE.md`  
当前日期：2026-06-10

## 基本原则

- 手动执行项目脚本时优先使用 `scripts/*.sh` 包装入口；它们会激活 `.venv`。
- 不要打印 `.env`、雪球 cookie、Tushare token。
- `morning-close` 和 `afternoon-close` 的 H30269 任务会真实发雪球，调试前先确认是否需要发帖。
- 当前目录已经初始化为 git 仓库，默认分支为 `main`。生产数据和凭据由 `.gitignore` 保护。

## 查询服务

检查服务：

```bash
cd /mnt/ssd01/stocks
pgrep -af query_server.py
ss -ltnp | grep 8088
curl -s http://127.0.0.1:8088/health
```

启动服务：

```bash
cd /mnt/ssd01/stocks
scripts/start_query_server.sh
```

停止服务：

```bash
cd /mnt/ssd01/stocks
scripts/stop_query_server.sh
```

常用页面：

- A 股：`http://127.0.0.1:8088/`
- 港股：`http://127.0.0.1:8088/hk`
- H30269：`http://127.0.0.1:8088/h30269`
- 科创50：`http://127.0.0.1:8088/kcb50`
- 健康检查：`http://127.0.0.1:8088/health`

## 数据抓取

A 股：

```bash
cd /mnt/ssd01/stocks
scripts/run_fetch.sh
scripts/run_fetch.sh --trade-date YYYYMMDD
```

港股：

```bash
cd /mnt/ssd01/stocks
scripts/run_fetch_hk.sh
scripts/run_fetch_hk.sh --trade-date YYYYMMDD
scripts/run_fetch_hk.sh --limit 20
```

抓取后检查 DuckDB 最新日期：

```bash
cd /mnt/ssd01/stocks
.venv/bin/python - <<'PY'
import duckdb
con = duckdb.connect('db/a_share_factors.duckdb', read_only=True)
for table in ['factor_daily', 'hk_factor_daily']:
    print(table, con.execute(
        f"select max(snapshot_trade_date), count(*) from {table}"
    ).fetchone())
PY
```

## H30269

盘中报告：

```bash
cd /mnt/ssd01/stocks
scripts/run_h30269_action_report.sh 10:00
```

中午收盘报告，会发雪球：

```bash
cd /mnt/ssd01/stocks
scripts/run_h30269_action_report.sh morning-close
```

下午收盘报告，会等待官方日线并发雪球：

```bash
cd /mnt/ssd01/stocks
scripts/run_h30269_action_report.sh afternoon-close
```

调试收盘等待逻辑时可限制重试次数：

```bash
cd /mnt/ssd01/stocks
H30269_OFFICIAL_DAILY_MAX_ATTEMPTS=1 scripts/run_h30269_action_report.sh afternoon-close
```

策略口径：

- 点位、评分和 MA 信号使用价格指数 `H30269.CSI`。
- 策略收益和持有不动收益使用全收益指数 `h20269.CSI`（含股息再投资）；盘中估算或全收益未发布日用价格收益顺延。
- 2026-06 防过拟合复检见 `analysis/h30269/h30269_strategy_review_20260610.md` 和 `analysis/h30269/robust_research/`。当前结论是策略家族有效，但 2019 年以来更偏回撤控制，不应把近期收益增强说得过满。

## 科创50

网页：

```text
http://127.0.0.1:8088/kcb50
```

手动刷新：

```bash
cd /mnt/ssd01/stocks
scripts/run_kcb50_action_report.sh morning-close
scripts/run_kcb50_action_report.sh afternoon-close
```

安装中午/下午收盘定时任务：

```bash
cd /mnt/ssd01/stocks
scripts/install_kcb50_cron.sh
```

默认 cron：

- 11:35 使用 Tushare 实时指数行情生成当天中午报告并归档；生产策略仍固定，不用盘中数据重新海选。
- 18:30 等待 Tushare 当天 `000688.SH` 官方日线，生成 `/kcb50` 并归档收盘报告。
- 科创50任务不发雪球。

生产策略固定：

- 驱动仓位的生产策略固定在 `config/kcb50_production_strategy.json`，每日海选只作研究参考。
- 若生产策略不满足筛选目标，报告会输出 ⚠️ 告警但不会自动切换。
- 换策略：人工评估后修改该文件的 `strategy_name`，并更新 `pinned_date` 和 `reason`。
- 该文件缺失时退回每日自动海选（会重新出现选中策略漂移），不要随意删除。
- 防过拟合复检见 `analysis/kcb50/robust_research/kcb50_robust_strategy_research.md`；当前结论是持续重选策略不创造价值，固定生产策略可维持，但 2022-2023 分段为负需持续关注。

## 雪球

2026-12-01 起，雪球文案只包含标的、收盘时间、评分与评分区间，不再发布“当前提示”及其仓位动作。文案由 `scripts/build_h30269_xueqiu_post.py` 生成。

只验证发送令牌和文本，不发帖（即使该时段已发布，仍会真实校验）：

```bash
cd /mnt/ssd01/stocks
source .venv/bin/activate
scripts/post_xueqiu_status.py \
  --text-file analysis/h30269/xueqiu_posts/<file>.txt \
  --session-label debug \
  --trade-date YYYYMMDD \
  --validate-only
```

发送仍走 HTTP 接口。完整 Cookie 会话保存在 `run/xueqiu_http_session.json`（权限 `600`，已被 git 忽略），包含 Cookie 的域、路径、有效期及浏览器 User-Agent。正式请求通过 Playwright 的独立 HTTP 会话加载它，跨 `xueqiu.com` / `www.xueqiu.com` 跳转时由 Cookie jar 为目标站点重新选择 Cookie，不手工覆盖 `Cookie` 请求头。正常发送不启动浏览器；`.env` 中的字符串 Cookie 保留用于兼容和账号核对。成功响应会保存更新后的完整会话，失败或验证码页面不会覆盖有效会话；没有完整会话的旧配置仍走原 HTTP 路径，刷新成功后会迁移。

取令牌时登录失效、访问保护或明确的 `400019` 拒绝会尝试刷新一次，再重试一次；发布结果不明确或网络超时不自动重发，避免重复帖子。

浏览器刷新依赖 `requirements.txt` 中的 Playwright 和本机 Google Chrome，无需另行下载 Chromium。手动刷新（不发帖）：

```bash
cd /mnt/ssd01/stocks
source .venv/bin/activate
.venv/bin/python scripts/xueqiu_waf_refresh.py --write-env
```

刷新会连接本机 `127.0.0.1:9223` 上已打开的专用 Chrome，或在无浏览器时使用 `run/xueqiu_chrome_profile/` 持久资料启动无界面 Chrome。复用已有登录和站点存储，必须同时验证浏览器上下文与正式发送所用的独立 HTTP 链路，才写入完整 Cookie 会话和浏览器 User-Agent；账号与 `.env` 不一致时停止，不会自动切换账号。`run/` 中的资料和会话文件含凭据，不打印或提交；若丢失，重新登录并运行刷新即可重建。

`logs/xueqiu_cookie_alert.json` 区分 `cookie_invalid`（登录态失效）、`verification_required`（需要人工人机验证）和其他发送错误。人机验证必须由用户完成，不能保证免除雪球侧登录或验证要求。请使用同一专用资料目录打开可见 Chrome 完成操作，再运行上述刷新和 `--validate-only`；仅凭 HTTP 200 不判定发布成功，必须收到帖子 ID。

刷新摘要在 `logs/xueqiu_waf_refresh.json`，含检查时间和 `production_transport_checked`，不记录 Cookie 值或页面正文。回归检查：`.venv/bin/python -m unittest discover -s tests -v`，包含本地跨主机重定向的真实 HTTP 测试。

## 定时任务

查看：

```bash
crontab -l
```

当前任务包含：

- 20:00 A 股因子抓取
- 20:45 港股因子抓取
- reboot 启动查询服务
- 10:00 H30269 盘中报告
- 11:35 H30269 中午报告并发雪球
- 18:30 H30269 收盘报告并发雪球
- 11:35 科创50中午报告
- 18:30 科创50收盘报告
- 09:15 和 19:50 只读巡检
- 22:30 关键数据备份

## 日志

```bash
cd /mnt/ssd01/stocks
tail -n 200 logs/query_server.log
tail -n 200 logs/cron.log
tail -n 200 logs/fetch_roe_pe.log
tail -n 200 logs/fetch_hk_roe_pe.log
tail -n 200 logs/h30269_action_report.log
tail -n 30 logs/xueqiu_post_history.jsonl
cat logs/xueqiu_cookie_alert.json 2>/dev/null || echo "no alert"
```

## 只读巡检

```bash
cd /mnt/ssd01/stocks
scripts/smoke_check.sh
```

这个脚本只读取本机状态，不抓取数据，不发雪球。

## 备份

手动备份：

```bash
cd /mnt/ssd01/stocks
scripts/run_backup.sh
```

默认备份目录：

```text
/mnt/ssd01/stocks/backups
```

备份内容：

- `.env`
- `db/a_share_factors.duckdb`
- `analysis/h30269/daily_close_reports/`
- `logs/xueqiu_post_history.jsonl`
- `logs/xueqiu_cookie_alert.json`，如果存在
- `CODEX_LOCAL_KNOWLEDGE.md`
- `OPERATIONS.md`
- `README.md`
- 当前 crontab 快照

备份文件形如：

```text
backups/stocks_backup_YYYYMMDD_HHMMSS.tar.gz
backups/stocks_backup_YYYYMMDD_HHMMSS.tar.gz.sha256
```

默认保留 30 天。可通过环境变量调整：

```bash
STOCKS_BACKUP_RETENTION_DAYS=60 scripts/run_backup.sh
STOCKS_BACKUP_DIR=/path/to/secure/backup scripts/run_backup.sh
```

注意：备份包包含 `.env`，不要提交、公开上传或发给不可信对象。

## 维护 cron

安装巡检和备份 cron：

```bash
cd /mnt/ssd01/stocks
scripts/install_maintenance_cron.sh
```

安装后任务：

- 交易日 09:15：运行 `scripts/smoke_check.sh`，写入 `logs/smoke_check.log`
- 交易日 19:50：运行 `scripts/smoke_check.sh`，写入 `logs/smoke_check.log`
- 交易日 22:30：运行 `scripts/run_backup.sh`，写入 `logs/backup.log`

脚本使用 marker 替换旧行：

- `# stocks-smoke-check`
- `# stocks-backup`
