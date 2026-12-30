# sandbox_telemetry_parse — 2026-12-30 10:27:32 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2966359 lines=4209
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1915 |
| `process_role_sample` | 1915 |
| `store_fuse_start` | 371 |
| `boot_stage` | 4 |
| `egress_tunnel` | 3 |
| `host_boot_fetch` | 1 |

## schema (key → value types) by kind

### `boot_stage`

| key | types |
|-----|-------|
| `durationMs` | {'int': 4} |
| `kind` | {'str': 4} |
| `stage` | {'str': 4} |

### `egress_tunnel`

| key | types |
|-----|-------|
| `attempt` | {'int': 3} |
| `exitStatus` | {'int': 1} |
| `kind` | {'str': 3} |
| `outcome` | {'str': 3} |
| `runtimeS` | {'int': 1} |

### `host_boot_fetch`

| key | types |
|-----|-------|
| `durationMs` | {'int': 1} |
| `fromVersion` | {'str': 1} |
| `kind` | {'str': 1} |
| `outcome` | {'str': 1} |
| `reason` | {'str': 1} |
| `swapMs` | {'int': 1} |
| `toVersion` | {'str': 1} |

### `memory_sample`

| key | types |
|-----|-------|
| `chromeBrowserPssKb` | {'int': 1915} |
| `chromeGpuPssKb` | {'int': 1915} |
| `chromeOtherPssKb` | {'int': 1915} |
| `chromeProcesses` | {'int': 1915} |
| `chromeProfiles` | {'int': 1915} |
| `chromeRendererMaxPssKb` | {'int': 1915} |
| `chromeRendererPssKb` | {'int': 1915} |
| `chromeRenderers` | {'int': 1915} |
| `chromeTabs` | {'int': 1915} |
| `chromeTabsProbedProfiles` | {'int': 1915} |
| `chromeUtilityPssKb` | {'int': 1915} |
| `desktopPssKb` | {'int': 1915} |
| `hostPssKb` | {'int': 1915} |
| `initMode` | {'str': 1915} |
| `kind` | {'str': 1915} |
| `memAvailableKb` | {'int': 1915} |
| `memTotalKb` | {'int': 1915} |
| `memoryTuning` | {'bool': 1915} |
| `otherPssKb` | {'int': 1915} |
| `processes` | {'int': 1915} |
| `pssFallbackProcesses` | {'int': 1915} |
| `pssShmemKb` | {'int': 1915} |
| `shmemKb` | {'int': 1915} |
| `systemdProcesses` | {'int': 1915} |
| `systemdPssKb` | {'int': 1915} |
| `tmpfsDevShmKb` | {'int': 1915} |
| `tmpfsOtherKb` | {'int': 1915} |
| `tmpfsRunKb` | {'int': 1915} |
| `tmpfsRunUserKb` | {'int': 1915} |
| `tmpfsTailnetKb` | {'int': 1915} |
| `tmpfsTotalUsedKb` | {'int': 1915} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1915} |
| `boundedLogPssKb` | {'int': 1915} |
| `boxNodeOtherPssKb` | {'int': 1915} |
| `boxSystemPssKb` | {'int': 1915} |
| `cookiePersistPssKb` | {'int': 1915} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1915} |
| `desktopOtherPssKb` | {'int': 1915} |
| `egressTunnelPssKb` | {'int': 1915} |
| `execDaemonPrimaryPssKb` | {'int': 1915} |
| `execDaemonWindowProcesses` | {'int': 1915} |
| `execDaemonWindowPssKb` | {'int': 1915} |
| `exitWatchPssKb` | {'int': 1915} |
| `kind` | {'str': 1915} |
| `memoryTuning` | {'bool': 1915} |
| `memoryWatchPssKb` | {'int': 1915} |
| `picomPssKb` | {'int': 1915} |
| `playwrightServerPssKb` | {'int': 1915} |
| `playwrightWorkerPssKb` | {'int': 1915} |
| `sandHostPssKb` | {'int': 1915} |
| `sessionSyncPssKb` | {'int': 1915} |
| `storeFusePssKb` | {'int': 1915} |
| `supervisorPssKb` | {'int': 1915} |
| `systemdJournaldPssKb` | {'int': 1915} |
| `systemdOtherPssKb` | {'int': 1915} |
| `trustAnchorsPssKb` | {'int': 1915} |
| `uaGovernorPssKb` | {'int': 1915} |
| `unrecognizedNodeProcesses` | {'int': 1915} |
| `unrecognizedNodePssKb` | {'int': 1915} |
| `unrecognizedOtherPssKb` | {'int': 1915} |
| `webBotAuthPssKb` | {'int': 1915} |
| `websockifyPssKb` | {'int': 1915} |
| `windowRouterPssKb` | {'int': 1915} |
| `x11vncPssKb` | {'int': 1915} |
| `xfcePanelPssKb` | {'int': 1915} |
| `xfwm4PssKb` | {'int': 1915} |
| `xvfbPssKb` | {'int': 1915} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 371} |
| `kind` | {'str': 371} |
| `source` | {'str': 371} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1915 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
