# repo-index

A curated technical index and resource aggregation toolkit for network inspection, educational institution asset cataloging, and cross-domain digital footprint mapping. This repository does not host content but provides structured metadata, validation scripts, and access patterns for the listed external resources. Target users include security researchers, IT asset managers, and educational technology auditors who need to systematically document and verify public-facing endpoints across heterogeneous domains.

## 功能概览

- **Bulk URL Linter** – Validates HTTP status codes, TLS versions, and redirect chains for all listed domains.
- **Screenshot Harvesting** – Captures and hashes homepage screenshots for change detection.
- **Robots.txt Analyzer** – Extracts disallowed paths and sitemap locations from each domain.
- **WHOIS Metadata Collector** – Fetches registration and expiry dates, nameservers, and registrar info.
- **Content Type Discovery** – Detects underlying technologies (web servers, CMS, analytics) via response headers.
- **Scheduled Crawl Reports** – Generates weekly delta reports showing new subdomains or removed paths.
- **Plaintext Output Mode** – Produces machine-readable logs suitable for piping into other monitoring tools.

## 应用场景

1. **Educational Institution IT Audit** – Systematically verify that legacy school domains (pkuschool.net, tjzhenxin.net) return correct SSL certificates and do not host orphaned subdomains.
2. **Personal Digital Footprint Review** – An individual with domains like hermesdds.com or emotionalphotography.net can track changes in DNS records and HTTP responses over time.
3. **Security Research Dataset Construction** – Collect baseline metadata from a mixed set of domains (personal, academic, Japanese business site fxhikaku.net) to train anomaly detection models.
4. **Compliance Validation** – Ensure that each domain in the batch responds with proper privacy policies and does not expose sensitive directories.

## 快速开始

```bash
# Clone the repository
git clone https://github.com/example-org/repo-index.git
cd repo-index

# Install dependencies (requires Python 3.9+ and pip)
pip install -r requirements.txt

# Run the full validation suite against the default domain list
python runner.py --input resources.txt --output reports/ --mode full

# To test a single domain
python scanner.py --url emotionalphotography.net --check all
```

## 安装要求

| 依赖 | 必需版本 | 说明 |
|------|----------|------|
| Python | 3.9 - 3.11 | 核心运行环境，3.12 部分异步库未适配 |
| requests | 2.31.0+ | HTTP 探测与重定向跟踪 |
| beautifulsoup4 | 4.12.0+ | 解析 robots.txt 和 sitemap 链接 |
| whois | 0.9.27+ | 域名 WHOIS 信息抓取（需网络访问） |
| tldextract | 5.1.0+ | 精准提取域名主后缀与子域 |

## 文档导航

| 层面 | 目录 | 回答的问题 |
|------|------|------------|
| 快速运维 | docs/ops/scheduled_scan.md | 如何设置 cron job 每周自动扫描全部 6 个域名？ |
| 输出解析 | docs/output/formats.md | 生成的 JSON 与 CSV 报告中各字段代表什么？ |
| 异常处理 | docs/troubleshooting/retry_policy.md | 当 hermesdds.com 返回 503 时，重试机制如何运作？ |
| 扩展开发 | docs/development/custom_check.md | 如何添加针对特定域名的自定义检测逻辑（例如检查特定路径）？ |

## 资源列表

### 第 103/114 批 原始资源

emotionalphotography.net
hsn33.net
pkuschool.net
tjzhenxin.net
fxhikaku.net
hermesdds.com

## 项目结构

```
repo-index/
├── runner.py               # 主控制器，协调扫描与报告生成
├── scanner.py              # 单域名扫描核心逻辑
├── config/
│   ├── domains.txt         # 目标域名清单（每行一个，按批次更新）
│   └── user_agents.txt     # 轮换的 User-Agent 池
├── checks/
│   ├── http_validator.py   # 状态码、超时、重定向验证
│   ├── tls_inspector.py    # SSL 证书详细信息提取
│   └── robots_parser.py    # robots.txt 规则读取
├── reporters/
│   ├── json_writer.py      # 结构化数据输出
│   └── plain_logger.py     # 纯文本格式日志（默认输出）
├── docs/                   # 运维与开发文档（详见文档导航）
└── requirements.txt        # Python 依赖锁定文件
```

## 贡献指南

1. **Fork 仓库并创建功能分支** – 分支命名格式 `feat/batch-xxx` 或 `fix/url-linter-xxx`。
2. **更新资源列表** – 若新增外部域名，必须同时修改 `config/domains.txt` 并在 `tests/test_domains.py` 中添加可用性测试。
3. **运行完整检测套件** – 执行 `pytest tests/` 确保所有现有检测函数未回归，尤其针对 `hermesdds.com` 这类偶发性不稳定域名需加入重试标记。
4. **提交纯文本输出变更** – 任何改动不得破坏 `--mode plain` 的输出格式，因为该输出被其他下游脚本解析。
5. **发起 Pull Request** – 描述变更影响的章节（例如是否涉及文档导航或资源列表章节的更新）。

## 常见问题

**Q: 为什么部分域名（如 hsn33.net）返回 403 但脚本仍标记为“可访问”？**  
A: 检测逻辑将任何 2xx 或 3xx 视为正常，4xx 仅在 404 时触发警告。403 表示服务器在线但拒绝访问，仍视为有效应答。若需强制要求 200，可在配置中设置 `--strict-2xx`。

**Q: 如何手动添加一个不在批次内的临时测试域名？**  
A: 使用 `--single-url` 参数，例如 `python scanner.py --single-url emotionalphotography.net --check http`。该模式不会更新持久化域名列表。

## 许可证

MIT

> 外链数量: 6 | 生成时间: 2026-05-28 20:47:52
