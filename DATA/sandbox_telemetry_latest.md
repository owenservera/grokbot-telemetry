# sandbox_telemetry_parse — 2026-12-29 09:57:35 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1322051 lines=1882
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 853 |
| `process_role_sample` | 853 |
| `store_fuse_start` | 168 |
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
| `chromeBrowserPssKb` | {'int': 853} |
| `chromeGpuPssKb` | {'int': 853} |
| `chromeOtherPssKb` | {'int': 853} |
| `chromeProcesses` | {'int': 853} |
| `chromeProfiles` | {'int': 853} |
| `chromeRendererMaxPssKb` | {'int': 853} |
| `chromeRendererPssKb` | {'int': 853} |
| `chromeRenderers` | {'int': 853} |
| `chromeTabs` | {'int': 853} |
| `chromeTabsProbedProfiles` | {'int': 853} |
| `chromeUtilityPssKb` | {'int': 853} |
| `desktopPssKb` | {'int': 853} |
| `hostPssKb` | {'int': 853} |
| `initMode` | {'str': 853} |
| `kind` | {'str': 853} |
| `memAvailableKb` | {'int': 853} |
| `memTotalKb` | {'int': 853} |
| `memoryTuning` | {'bool': 853} |
| `otherPssKb` | {'int': 853} |
| `processes` | {'int': 853} |
| `pssFallbackProcesses` | {'int': 853} |
| `pssShmemKb` | {'int': 853} |
| `shmemKb` | {'int': 853} |
| `systemdProcesses` | {'int': 853} |
| `systemdPssKb` | {'int': 853} |
| `tmpfsDevShmKb` | {'int': 853} |
| `tmpfsOtherKb` | {'int': 853} |
| `tmpfsRunKb` | {'int': 853} |
| `tmpfsRunUserKb` | {'int': 853} |
| `tmpfsTailnetKb` | {'int': 853} |
| `tmpfsTotalUsedKb` | {'int': 853} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 853} |
| `boundedLogPssKb` | {'int': 853} |
| `boxNodeOtherPssKb` | {'int': 853} |
| `boxSystemPssKb` | {'int': 853} |
| `cookiePersistPssKb` | {'int': 853} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 853} |
| `desktopOtherPssKb` | {'int': 853} |
| `egressTunnelPssKb` | {'int': 853} |
| `execDaemonPrimaryPssKb` | {'int': 853} |
| `execDaemonWindowProcesses` | {'int': 853} |
| `execDaemonWindowPssKb` | {'int': 853} |
| `exitWatchPssKb` | {'int': 853} |
| `kind` | {'str': 853} |
| `memoryTuning` | {'bool': 853} |
| `memoryWatchPssKb` | {'int': 853} |
| `picomPssKb` | {'int': 853} |
| `playwrightServerPssKb` | {'int': 853} |
| `playwrightWorkerPssKb` | {'int': 853} |
| `sandHostPssKb` | {'int': 853} |
| `sessionSyncPssKb` | {'int': 853} |
| `storeFusePssKb` | {'int': 853} |
| `supervisorPssKb` | {'int': 853} |
| `systemdJournaldPssKb` | {'int': 853} |
| `systemdOtherPssKb` | {'int': 853} |
| `trustAnchorsPssKb` | {'int': 853} |
| `uaGovernorPssKb` | {'int': 853} |
| `unrecognizedNodeProcesses` | {'int': 853} |
| `unrecognizedNodePssKb` | {'int': 853} |
| `unrecognizedOtherPssKb` | {'int': 853} |
| `webBotAuthPssKb` | {'int': 853} |
| `websockifyPssKb` | {'int': 853} |
| `windowRouterPssKb` | {'int': 853} |
| `x11vncPssKb` | {'int': 853} |
| `xfcePanelPssKb` | {'int': 853} |
| `xfwm4PssKb` | {'int': 853} |
| `xvfbPssKb` | {'int': 853} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 168} |
| `kind` | {'str': 168} |
| `source` | {'str': 168} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=853 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
