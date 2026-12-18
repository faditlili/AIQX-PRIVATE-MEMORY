# AI-QUANT-X Android parity audit — 2026-12-19

## Executive result

The Android work branch is a substantial application prototype and a successful debug APK build, but it is **not yet functionally equivalent to the current AI-QUANT-X main project**. The audit found missing runtime modules, safety-validation regressions in several copied modules, an outdated/modified Dashboard Pro asset snapshot, incomplete Qwen and Telegram parity, and missing background-engine lifecycle support.

No source files in either project main branch were changed during this audit. No merge or push was performed.

## Repositories and exact revisions

| Repository | Branch / revision | Observed scope |
|---|---|---|
| faditlili/AI-QUANT-X | main, 4b438ab | Canonical Python trading project; 262 tracked files |
| faditlili/AI-QUANT-X-Android | main, f47e46f | Original Android Stage-0 spike; 10 tracked files only |
| faditlili/AI-QUANT-X-Android-work | remote android/standalone-v1, 8a7fd59 | Android work base |
| Local Android worktree | integration/qwen35-android-standalone, 8a7fd59 | Same HEAD as remote base, with extensive uncommitted changes |

The Android Stage-0 repository is not the trading engine. It contains a small extraction/inference spike. The Python AI-QUANT-X repository is the source of the actual trading, risk, data, strategy, and dashboard functionality.

The local Android worktree had 17 modified/other tracked paths, 34 deleted tracked paths, and 43 untracked paths at the time of audit. Preserve all of these. Do not run git clean/reset, rebase, merge, or push without explicit permission. The separate Python bot clone and its local changes must remain untouched.

## Complete source inventory

The canonical AI-QUANT-X main tree contains 262 tracked files:
- 215 Python files: 97 runtime/non-test/non-script modules, 108 test modules, and 10 scripts.
- 47 non-Python files, including dashboard HTML/CSS/JS, configuration, documentation, requirements, and CI workflows.

The Android app package contains 72 Python source files:
- 69 correspond to canonical runtime modules.
- 3 are Android-specific additions: android_bridge.py, android_dashboard_api.py, and telegram_notifier.py.

Comparison of the 97 canonical runtime Python modules against app/src/main/python:
- 38 byte-identical.
- 31 modified.
- 28 missing.

### 38 byte-identical runtime modules

accounting.py, backtest.py, cross_market.py, data_integrity.py, data_quality.py, database.py, htf_quality.py, market_data.py, market_filter.py, market_regime.py, ml_filter.py, news_engine.py, paper_trading.py, quant_common.py, regime.py, reversal_engine.py, risk_manager.py, rss_safe.py, shadow_intel.py, shadow_report.py, strategies.py, strategy_decay.py, timestamp_utils.py, trade_management.py, volatility_engine.py, volume_anomaly.py, websocket_streamer.py, bt2/__init__.py, bt2/margin.py, edge/__init__.py, edge/flags.py, edge/orderflow.py, intel/__init__.py, intel/book.py, intel/conditions.py, intel/evidence.py, ml2/__init__.py, ml2/drift.py.

This is a strong foundation: accounting, database, risk manager, paper trader, market data, news engine, legacy ML filter, strategies, backtest, and several integrity helpers are present unchanged. However, the engine that orchestrates these modules is modified, so identical leaf modules do not establish full runtime parity.

### 31 modified runtime modules

brain.py, config.py, correlation.py, coverage_tracker.py, decision_engine.py, engine.py, hedge_engine.py, indicators.py, optimizer.py, order_book.py, portfolio_survival.py, resource_monitor.py, security.py, sentiment_engine.py, symbol_scanner.py, bt2/engine.py, bt2/execution.py, bt2/funding.py, bt2/research.py, bt2/stats.py, edge/client.py, edge/collector.py, edge/context.py, edge/historical.py, edge/liquidations.py, edge/store.py, ml2/features.py, ml2/gate.py, ml2/labeling.py, ml2/meta.py, ml2/validation.py.

### 28 missing runtime modules

backup.py, backup_remote.py, dashboard.py, login_page.py, main.py, market_intelligence.py, preflight.py, qwen_analyst.py, qwen_client.py, telegram_bot.py, ui.py, bt2/experiment_ledger.py, bt2/experiment_runner.py, bt2/strategy_adapter.py, data_lifecycle/__init__.py, data_lifecycle/audit.py, data_lifecycle/manager.py, edge/runtime.py, ml2/edge_features.py, ml2/multisymbol.py, ml2/selection_bias.py, training_data/__init__.py, training_data/atomic_export.py, training_data/edge_export.py, training_data/export.py, training_data/github_sync.py, training_data/sqlite_snapshot.py, training_data/store.py.

Some missing modules are server-only and should be replaced by Android-native equivalents rather than copied verbatim. Others are genuine feature or safety gaps and need an Android-compatible implementation.

## Important functional replacements and gaps

### Dashboard and API

The canonical main project has 12 Dashboard Pro files:
- pro.html, pro.css, pro_boot.js
- pro_charts.js, pro_core.js, pro_i18n.js, pro_markets.js, pro_more.js, pro_overview.js, pro_signals.js, pro_tools.js, pro_trades.js

The Android asset directory has 11 files. Two (pro_charts.js and pro_tools.js) match the current main files; nine differ; pro_boot.js is not a separate packaged asset (its boot code is embedded in the Android pro.html). Therefore the bundled UI is not byte-identical to current GitHub main. Its SOURCE-SHA256SUMS file validates the local copied snapshot, not the canonical main commit. The source snapshot came from the phone's local AI-QUANT-X folder and has no recorded Git commit provenance.

The current main pro_markets.js calls /api/pro/market-intelligence. The Android asset version does not, and android_dashboard_api.py has no matching handler. market_intelligence.py is also absent. The current main ui.py uses a UI request lane and moves synchronous database work off the event loop; the Android API adapter does not consistently preserve those behaviors. Its system response is also a reduced version of the main project's operational/integrity diagnostics.

The Android dashboard bundle tests validate the assets against the local self-generated checksum file and the routes used by those assets. They do not compare the bundle against the canonical AI-QUANT-X main branch. This explains why those tests can pass while the app UI is different from the current project.

Android's replacement architecture is valid in principle:
- MainActivity loads a bundled dashboard through WebView and appassets.androidplatform.net.
- dashboard_api dispatches requests in-process, with no localhost server.
- AppLockActivity replaces the server login page with a Keystore-backed app lock.

But the current dashboard snapshot and API are only partial parity. The latest main dashboard assets and their API contract must be ported together.

### Trading engine and lifecycle

The Android engine has a reduced lifecycle implementation:
- The canonical Engine serializes start/stop with a lifecycle lock, makes repeated start idempotent, rolls back partial startup, cancels and gathers all owned tasks, closes each resource even if another close fails, and owns Qwen, diagnostics, training-data, and optional Edge tasks.
- The Android Engine removes the lifecycle lock and startup rollback. Its stop path cancels tasks and awaits them sequentially; a previously failed task can raise and prevent later snapshot/resource cleanup. The Python bridge does not provide a separate async lifecycle lock for concurrent start/stop operations.
- Android removes the cached diagnostics loop and get_operational_status/get_system_integrity contracts.
- Android removes Qwen advisory integration from the scan/decision context.
- Android removes training-data capture/sync and the managed Edge collector.
- Android removes the canonical InsufficientCandlesError handling and parts of warm-up/deferred coverage behavior.

This is a P0 parity and reliability issue. The lifecycle and cleanup behavior should be restored before enabling long-running unattended operation.

### Validation and safety regressions found in modified modules

The differences are not all harmless platform adaptations. Targeted tests against the Android-packaged modules confirm regressions:

- coverage_tracker.py: bounded retry/backoff, priority-cycle handling, persisted completed-cycle state, and warm-up deferral semantics were removed or reduced.
- indicators.py: strict checks for duplicate, out-of-order, and older-than-last-100 timestamp gaps are missing.
- correlation.py: ApiCooldown propagation is swallowed in paths where the main project propagates it.
- symbol_scanner.py: the Android version no longer consistently uses the shared MarketData client/snapshot and does not preserve the same cooldown behavior.
- order_book.py: strict book/level shape, boolean, non-finite, non-positive, and overflow validation is reduced.
- optimizer.py: complete aligned-history validation and cancellation/single-flight worker lifecycle protections are reduced.
- bt2/engine.py and related BT2 modules: strict simulation config, candle/funding alignment, finite-score and input validation are reduced.
- bt2/research.py: the main project's under-sampled candidate behavior is not preserved; Android can fall back to a broader candidate set where the original skips a fold.
- bt2/stats.py: finite/vector/accounting validation is reduced.
- edge/client.py, edge/historical.py, edge/store.py, edge/context.py and related modules: strict numeric/timestamp/CSV validation, DB separation, failed-batch rollback, and missing-component reporting are reduced.
- ml2/gate.py: the disjoint calibration/threshold-selection time split and group-aware bootstrap support were removed. This can reuse calibration observations for threshold selection and does not preserve cross-symbol timestamp grouping.
- ml2/validation.py: int64 overflow checks are weaker; targeted tests show overflow values are accepted.
- sentiment_engine.py: single-flight/cached-headline protections were reduced. The Android requirements do not include NLTK/VADER data, so sentiment availability also needs explicit verification.
- security.py: server-side lockout/CSRF/proxy behavior differs. The Android Keystore PIN gate is a valid native replacement for app entry, but it does not make the reduced Python server security module equivalent; server-only checks should not be treated as Android runtime checks.

Do not solve these by enabling more features. Restore validation and fail-closed behavior first.

### Qwen

The Android app has a native llama.cpp/JNI Qwen runtime and a visible “إضافة / إدارة نموذج Qwen المحلي” button. Model import verifies exact size, SHA-256, and GGUF structure before atomic installation. The GGUF is not embedded in the APK; the user must import the local model file.

However, the Android assistant is currently a standalone local chat using recent conversation history. The canonical project qwen_analyst.py integrates Qwen as an advisory-only market/news analyst and feeds its cached view into the engine context. That advisory path is absent from the Android Engine. Therefore native Qwen inference is implemented, but original Qwen trading-analysis parity is not.

### ML and ML2

- ml_filter.py is byte-identical but Android config and android_bridge force USE_ML_FILTER=False.
- scikit-learn and joblib are absent from Android requirements; no validated model artifact is packaged.
- ML2 is not integrated into the canonical legacy trading engine either; it is a separate research gate. The Android copy is partial and has lost important calibration/group/overflow protections.
- The canonical 30-day ML2 research report says ABSTAIN / NOT PROVEN. Do not activate ML2 or set a 54% threshold as a substitute for model evidence.

### Telegram

Android replaces python-telegram-bot with an aiohttp Bot API notifier, which is a reasonable platform adaptation. It supports outbound alerts and private-chat polling for status, balance, performance, risk, positions, history, coverage, shadow intelligence, count, pause/resume, and paper-only force exit.

Missing from the canonical bot command surface are /profit, /daily, /stats, /pairs, /tiers and inline-button callback interactions. Polling works only while the app engine is active and requires getUpdates to be available (no conflicting webhook or second poller). The current connection test proves outbound sendMessage only; it does not prove that getUpdates polling is healthy. Group chats are not supported by the current single private-chat ID authorization mode.

### Backup and data lifecycle

Android has a native Kotlin backup/archive implementation and UI. It is a meaningful replacement for the Python backup module, and it includes the engine DB, app DB, settings and local Qwen model with integrity checks. However:
- It is user-triggered rather than automatically scheduled every 24 hours.
- It does not provide the original encrypted S3-compatible off-site backup.
- It does not restore the missing training-data archive, Edge DB or data-lifecycle audit artifacts.
- Restore stops the Python engine before replacing its DB; the current UI flow should be checked to ensure the engine is restarted after restore.

The original data_lifecycle manager/audit modules and training_data archive/export pipeline are absent. Some of this can be intentionally replaced by app-private storage and SAF, but retention, recovery and audit semantics still need an explicit Android implementation.

### Background operation

There is no declared Android foreground service for the trading engine. PythonEngineController starts the engine in the app process; WorkManager schedules DeviceHealthWorker every 12 hours, but that is not a continuous trading-engine service. The engine may be suspended or the process killed while the app is backgrounded. A foreground-service lifecycle, persistent notification, reboot/recovery policy and safe shutdown need to be designed before claiming autonomous background operation.

### Historical data and research tools

The main project has scripts for Binance historical klines/funding download, ML2 dataset creation/research, BT2 experiments, Edge collection and training-data export. These are not exposed in the Android app. In particular, the Binance historical-data downloader requested previously is not available as an Android screen/workflow. Research scripts need not all be packaged into the APK, but their user-relevant workflows should be identified and either ported or explicitly excluded.

## Test evidence and correction to previous memory

- Android-specific test suite: 23 tests passed.
- Python compileall passed.
- Gradle debug build succeeded. APK metadata and signature/alignment checks passed.
- APK: 0.5.0-parity-hardening, versionCode 5, 214,397,951 bytes, SHA-256 4edef861cc376cbe4cd74e170453fe1e528a03f7cacd390fc1f4a7720bf679f2. It is a debug-signed artifact, not a release APK.
- No Android install/launch, Qwen GGUF inference, PIN lifecycle, or real Telegram command test has been completed; ADB was not connected.

Important correction: a previous memory entry described 262 original regression tests as having run against Android-packaged modules. The original tests/_env.py prepends the project root to sys.path, so a normal suite run imports the root project modules instead. Direct import-path verification confirmed this. That earlier result must not be used as proof of Android package parity.

A separate isolated test copy was configured to import app/src/main/python first. A targeted 189-test selection completed in 26.5 seconds with 109 failures, 36 errors and 1 skipped. A separate 34-test selection completed with 19 failures and 14 errors. These tests ran under Termux Python 3.14, not Chaquopy's Android CPython 3.12, so they are source-level regression evidence rather than device-runtime evidence. The failures include coverage, Engine lifecycle/diagnostics, BT2, Edge, strict indicators, order-book validation, symbol scanner, and ML2 validation. A broader isolated run was stopped during a long optimizer noise test and is incomplete.

## Priority repair order

### P0 — Restore safety and reliability before adding features
1. Restore Engine lifecycle lock, idempotent start, rollback, task ownership/gather, and guaranteed resource cleanup.
2. Restore coverage retry/backoff and warm-up deferral.
3. Restore strict timestamp/indicator, order-book, correlation cooldown and symbol-scanner shared-client validation.
4. Restore optimizer cancellation and complete-history validation.
5. Restore BT2/Edge/ML2 fail-closed input, timestamp, numeric, database and calibration protections, or remove unused incomplete research modules from the Android package until they can be validated.
6. Fix Android dashboard API blocking behavior and ensure DB work is not performed synchronously on the engine event loop.

### P1 — Restore user-visible original features
1. Port the current main Dashboard Pro assets, include pro_boot.js, update asset hashes to the exact main commit, and add /api/pro/market-intelligence plus market_intelligence.py.
2. Restore full operational/system-integrity diagnostics and a real preflight report.
3. Integrate native Qwen advisory-only analysis into the engine context without granting it trading or risk authority.
4. Complete Telegram command parity and report polling health separately from outbound message tests.
5. Complete backup automation/retention and define secure off-site backup behavior.
6. Add a foreground service and lifecycle/reboot policy for any continuous engine operation.

### P2 — Optional/research workflows
1. Decide whether to port local training-data capture/export and lifecycle audit; do not silently publish data to GitHub.
2. Decide whether to port Edge collection and its separate database/runtime.
3. Port BT2 experiment ledger/runner and ML2 multisymbol/edge/selection-bias research only with their full safety tests.
4. Expose historical Binance data download/import if it remains a required Android feature.

## Audit boundary

This was an audit, not a repair pass. No files in AI-QUANT-X main or AI-QUANT-X-Android main were modified. The local Android worktree was not reset, cleaned, merged, or pushed. The next code changes should be made only in the existing Android work branch, preserving all current user changes.
