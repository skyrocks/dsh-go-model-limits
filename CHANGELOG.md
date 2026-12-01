# Changelog

## 0.1.6

- 输入框的模型按钮加画供应商：变成 `供应商 · 模型名`（供应商用 `--dsw-alias-label-tertiary` 淡化一档），
  与 `dsh-model-provider-label` 的样式一致，只装本插件时也不会丢供应商信息。
- 明确 priority：本插件注册 `priority: 0`，`dsh-model-provider-label` 改为 `priority: 10`。
  宿主 single 槽的规则是「最小 priority 渲染」，两个都装时由本插件接管（额度 + 供应商都显示），
  只装 provider-label 时它照旧生效；同 priority 才会抛 already has a registration。

## 0.1.5

- 换数据源：OpenCode 把每模型月度额度从文档表格挪进了模型接口
  `https://opencode.ai/inference/go/v1/models`（字段 `go.monthly_usage`）。文档解析返回
  `parse`、`plans: null`，导致额度标签和颜色全部消失。现在先读接口，接口失败才回落文档解析。
- 顺带修掉快照过期：35 个模型里曾有一半以上与线上不一致（如 GLM-5.3 记录为 $15，实际 $200），
  新增的价格档位 $10–$400 共 19 个值都补齐了配色。

## 0.1.4

- 修复 `test/manifest.mjs` 里「`files` 必须包含 test」的旧断言：测试仍留在仓库，但不再随包分发；同时补上图标与 `locale/*.json` 的 manifest 断言。

## 0.1.3

- 补上插件图标与本地化名称：新增 `icon.svg`（`exports["./icon"]`）和 `locale/{zh,en}.json`
  （`meta.title` / `meta.description`）。此前设置页的插件列表只能回退成包名、也没有图标。
- 安装包不再包含 `test/`：运行时本来就不碰文件系统，但自动化商店的源码扫描会把包内测试里的
  `node:fs` 判成「插件会读写本机文件」的权限信号。仓库内的测试与 CI 不受影响。

All notable changes to this project are documented here.
The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/).

## [0.1.2] - 2026-11-09

### Changed

- Show `$60` in blue and `$20` in orange, so the common Go prices read as red / orange / magenta /
  blue / green instead of sharing warm tones.

## [0.1.1] - 2026-11-09

### Changed

- Colour every distinct monthly-limit value separately instead of four shared ranges, so `$30`
  and `$60` no longer render in the same colour. `Unlimited` keeps a dedicated gradient.

## [0.1.0] - 2026-11-09

### Added

- First release: show the official OpenCode GO **Monthly limit** on each `opencode-go`
  model row in the DeepSeek Harness model picker.
- Hover tooltip with the Go / Go Plus / Go Teams limits and the current source/date.
- Colour-coded tags: `<$30` amber, `$30–$99` blue, `≥$100` green, unlimited violet.
- Runtime refresh: the host fetches `https://opencode.ai/docs/console/go.md`, maps names to the
  live `opencode-go` model directory and caches the result for 6 hours. A failed fetch keeps the
  last successful data.
- `scripts/sync-limits.mjs` builds the bundled fallback snapshot from the docs and
  `https://opencode.ai/inference/go/v1/models`.
- Official account and other providers keep their original name and badge; only the
  composer list rows of `opencode-go` get a tag.
- Zero npm dependencies and no API key; the only network call is the host fetching the public docs.
- Tests: docs parsing, name→id mapping, component rendering, host result codec, runtime override,
  manifest and bundle checks.
- README (zh/en) with illustrations, CI workflow and publishing checklist.
