# AI-QUANT-X Android 7.2.1 — Runtime Recovery Record

**Date:** 2026-12-19  
**Project:** Standalone Android app, repository `faditlili/AI-QUANT-X-Android`  
**Target version:** `versionName=7.2.1`, `versionCode=6`  
**Working clone:** `~/AIQX-ANDROID-PUBLISH`  
**Device:** Infinix X6870, Android 16, ARM64  
**Environment:** Termux + Ubuntu 24.04.5 LTS aarch64 (proot-distro)

> This is a factual recovery record, not a claim that the app is fixed. Distinguish code edits, compilation, device tests, and unverified behavior.

## 1. User-visible failure

- The previously installed/older app still opens and displays its interface.
- The updated 7.2.1 app displays the interface, but its connections and engine do not operate.
- User confirmed the issue affects all reported connections, not only Telegram.
- Screenshots/status observations: Qwen appeared green/connected; platform/market connection red; Spot and Futures unavailable; Paper engine stopped.
- The UI retry control in `pro_core.js` calls `Q.refresh()`, which refreshes displayed data; it does not restart the engine.
- The UI can render independently of successful Python engine/service startup. Therefore, a visible dashboard is not proof that the runtime is healthy.

## 2. Repository and version boundaries

- Android application repository: `https://github.com/faditlili/AI-QUANT-X-Android`.
- Separate Python trading-bot repository: `https://github.com/faditlili/AI-QUANT-X`. Do not mix them.
- Current Android publishing clone: `/data/data/com.termux/files/home/AIQX-ANDROID-PUBLISH`.
- Branch: `main`, tracking `origin/main`.
- Last known remote commit before this recovery work: `c4c20276be81a038cb4cbe804242e4adb0f15836` — “Fix Android startup config validation and version”.
- Target remains 7.2.1 / versionCode 6. Do not silently change the target version.
- Do not use GitHub Actions; user requested direct workflows and Actions were not working in prior work.

## 3. Implemented diagnostics changes (19 Dec 2026)

The following edits were made in the current Android working tree to expose runtime failures without logging secrets:

1. Added `diagnostics/src/main/kotlin/com/aiquantx/diagnostics/RuntimeDiagnostics.kt`.
   - Singleton bridge callable from Python through Chaquopy/JVM.
   - `initialize(context)` creates `LocalDiagnosticsLog`.
   - Static `record(level, component, event)` writes diagnostic events.
2. Updated `diagnostics/src/main/kotlin/com/aiquantx/diagnostics/LocalDiagnosticsLog.kt`.
   - Uses a shared static process lock across logger instances.
3. Updated `app/src/main/java/com/aiquantx/android/AIQuantXApplication.kt`.
   - Initializes RuntimeDiagnostics after `AppLockSession.restore(this)`.
4. Updated `model-manager/build.gradle.kts`.
   - Adds `implementation(project(":diagnostics"))`.
5. Updated `model-manager/src/main/kotlin/com/aiquantx/modelmanager/ModelSessionController.kt`.
   - Logs generation started/cancelled/exception/finished.
   - Does not log prompts or generated output.
6. Updated `ui/src/main/kotlin/com/aiquantx/ui/AppRoot.kt`.
   - Existing local UI/progress and `AQX-Qwen-UI` Android logging changes are present.
   - Preserve these changes; do not overwrite or attribute pre-existing edits without reviewing the diff.
7. Updated `app/src/main/python/telegram_notifier.py`.
   - Adds diagnostic events for Telegram API status/error code, polling lifecycle, update counts, and exceptions.
   - Uses bounded exponential backoff (8, 16, 32, 60 seconds).
   - Does not log bot tokens, chat IDs, or message contents.
8. Updated `app/src/main/python/android_bridge.py`.
   - Adds bridge/event-loop/engine start-stop diagnostics and timeout events.
9. Updated `app/src/main/java/com/aiquantx/android/EngineForegroundService.kt`.
   - Logs service creation, start command, engine start begin/success/failure, wake-lock acquisition, and destruction.
   - **Latest patch:** Telegram credential loading/configuration is isolated in its own try/catch. A Telegram credential/Keystore setup failure records `credential_setup_failed type=...` and no longer prevents the engine start attempt.
   - Engine startup failure records the exception class name (`type=...`), not secrets or exception payloads.

## 4. Build evidence

Command executed inside Ubuntu:

```bash
./gradlew --offline --no-daemon :app:compileDebugKotlin :model-manager:test
```

Observed result:
- `BUILD SUCCESSFUL in 1m 56s`
- `89 actionable tasks: 2 executed, 87 up-to-date`
- `:app:compileDebugKotlin` completed successfully.
- `:model-manager:test` was `UP-TO-DATE` in this invocation; do not claim the tests were freshly executed by this command.
- Exit code: 0.

**What this proves:** Kotlin compilation for the requested task succeeded.

**What it does not prove:** APK assembly, installation, service startup, Python/Chaquopy startup, engine operation, network connectivity, Telegram polling, Qwen inference, or background survival.

No APK was built or installed as part of this recovery checkpoint. No commit, push, merge, reset, clean, or destructive replacement was performed.

## 5. Current known source-level lifecycle

- `MainActivity` requests `EngineForegroundService` startup when the app opens.
- The service uses `START_STICKY` and a `PARTIAL_WAKE_LOCK`.
- Python startup is delegated through `PythonEngineController.start(db.absolutePath)`.
- The UI can still appear even if service/Python/engine startup fails.
- Before the latest patch, Telegram secret loading happened immediately before Python engine startup; a Keystore/credential exception could therefore block the engine. The patch separates these operations, but its runtime effect has not yet been verified on-device.

## 6. Not yet established — do not guess

The root cause of the all-connections failure is still unknown. Candidate layers to inspect using evidence include:
- foreground service start/permission/type/notification behavior;
- PythonEngineController and Chaquopy initialization;
- Python event-loop creation and lifecycle;
- database path/open/migration/config validation;
- engine initialization exceptions;
- network/client initialization and API errors;
- Android manifest permissions and network security configuration;
- credential/Keystore handling.

Do not assume Doze, Infinix battery policy, Telegram alone, or a Binance/API outage is the root cause without logs.

## 7. Access and tool constraint

- Remote Desktop Commander (RDC) usage had reached approximately 99% of the monthly quota at the last reported attempt.
- A prior RDC process had PID `13949`; the final Gradle output was successfully read and showed the compile result above.
- Do not assume RDC remains available. Do not spend remaining quota on scattered exploratory calls; use one focused collection operation if access works.
- Do not pressure the user to buy a paid plan. Termux/Ubuntu remains the alternative route when RDC quota is unavailable.

## 8. Exact next diagnostic action

After the user opens the 7.2.1 app and reproduces the failure, collect one focused set of logs:

```bash
logcat -d -t 2500 | grep -E 'AIQX|EngineService|AndroidRuntime|Chaquopy|Python|engine_start|FATAL'
```

Also attempt to read the app-private diagnostics log if package/debug permissions allow:

```bash
run-as com.aiquantx.android sh -c 'tail -150 files/diagnostics/application.log'
```

Do not assume `run-as` will work. Preserve the exact error output if it fails. Inspect the first causal exception and its preceding startup events before changing code.

Then:
1. Inspect the actual `EngineForegroundService.kt`, `PythonEngineController.kt`, `android_bridge.py`, `engine.py`, `config.py`, manifest, and network config in the current working tree.
2. Correlate logs with `service_created`, `engine_start_begin`, `credential_setup_failed`, `engine_start_failed type=...`, `event_loop_started`, and `engine_started`.
3. Fix only the demonstrated root cause.
4. Run targeted tests and relevant full tests where feasible.
5. Build one final APK only after the fix is evidence-backed; then install and verify actual device runtime, engine, market connectivity, Telegram, and background behavior.
6. Do not declare stable until those on-device checks pass.

## 9. Hard constraints

- Do not create another project clone, backup copy, or duplicate archive. User explicitly rejected repeated copies.
- Preserve all current working-tree changes, including the existing `AppRoot.kt` changes.
- No `git reset`, `git clean`, broad overwrite, or deletion of user files.
- No commit/push/merge until the complete diff is reviewed and the user-authorized release checkpoint is reached.
- Do not merge unrelated repositories or branches.
- Do not build/install a succession of speculative APKs. Aim for one evidence-based final APK.
- Never store credentials, API keys, bot tokens, chat IDs, or other secrets in this memory repository.
- Be concise with the user, do not repeat failed steps, and do not claim an unverified fix.

## 10. Last known working-tree change set

Expected changed/untracked files at this checkpoint (verify live before relying on this list):
- Modified: `app/src/main/java/com/aiquantx/android/AIQuantXApplication.kt`
- Modified: `diagnostics/src/main/kotlin/com/aiquantx/diagnostics/LocalDiagnosticsLog.kt`
- Modified: `model-manager/build.gradle.kts`
- Modified: `model-manager/src/main/kotlin/com/aiquantx/modelmanager/ModelSessionController.kt`
- Modified: `ui/src/main/kotlin/com/aiquantx/ui/AppRoot.kt` (preserve existing local edits)
- Untracked: `diagnostics/src/main/kotlin/com/aiquantx/diagnostics/RuntimeDiagnostics.kt`
- Modified: `app/src/main/python/telegram_notifier.py`
- Modified: `app/src/main/python/android_bridge.py`
- Modified: `app/src/main/java/com/aiquantx/android/EngineForegroundService.kt`

**Next session must begin by reading this document, then checking the live Git status/diff and collecting runtime logs.**
