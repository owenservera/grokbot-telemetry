# sandbox_telemetry_parse — 2026-12-29 13:45:00 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1568617 lines=2237
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1012 |
| `process_role_sample` | 1012 |
| `store_fuse_start` | 205 |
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
| `chromeBrowserPssKb` | {'int': 1012} |
| `chromeGpuPssKb` | {'int': 1012} |
| `chromeOtherPssKb` | {'int': 1012} |
| `chromeProcesses` | {'int': 1012} |
| `chromeProfiles` | {'int': 1012} |
| `chromeRendererMaxPssKb` | {'int': 1012} |
| `chromeRendererPssKb` | {'int': 1012} |
| `chromeRenderers` | {'int': 1012} |
| `chromeTabs` | {'int': 1012} |
| `chromeTabsProbedProfiles` | {'int': 1012} |
| `chromeUtilityPssKb` | {'int': 1012} |
| `desktopPssKb` | {'int': 1012} |
| `hostPssKb` | {'int': 1012} |
| `initMode` | {'str': 1012} |
| `kind` | {'str': 1012} |
| `memAvailableKb` | {'int': 1012} |
| `memTotalKb` | {'int': 1012} |
| `memoryTuning` | {'bool': 1012} |
| `otherPssKb` | {'int': 1012} |
| `processes` | {'int': 1012} |
| `pssFallbackProcesses` | {'int': 1012} |
| `pssShmemKb` | {'int': 1012} |
| `shmemKb` | {'int': 1012} |
| `systemdProcesses` | {'int': 1012} |
| `systemdPssKb` | {'int': 1012} |
| `tmpfsDevShmKb` | {'int': 1012} |
| `tmpfsOtherKb` | {'int': 1012} |
| `tmpfsRunKb` | {'int': 1012} |
| `tmpfsRunUserKb` | {'int': 1012} |
| `tmpfsTailnetKb` | {'int': 1012} |
| `tmpfsTotalUsedKb` | {'int': 1012} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1012} |
| `boundedLogPssKb` | {'int': 1012} |
| `boxNodeOtherPssKb` | {'int': 1012} |
| `boxSystemPssKb` | {'int': 1012} |
| `cookiePersistPssKb` | {'int': 1012} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1012} |
| `desktopOtherPssKb` | {'int': 1012} |
| `egressTunnelPssKb` | {'int': 1012} |
| `execDaemonPrimaryPssKb` | {'int': 1012} |
| `execDaemonWindowProcesses` | {'int': 1012} |
| `execDaemonWindowPssKb` | {'int': 1012} |
| `exitWatchPssKb` | {'int': 1012} |
| `kind` | {'str': 1012} |
| `memoryTuning` | {'bool': 1012} |
| `memoryWatchPssKb` | {'int': 1012} |
| `picomPssKb` | {'int': 1012} |
| `playwrightServerPssKb` | {'int': 1012} |
| `playwrightWorkerPssKb` | {'int': 1012} |
| `sandHostPssKb` | {'int': 1012} |
| `sessionSyncPssKb` | {'int': 1012} |
| `storeFusePssKb` | {'int': 1012} |
| `supervisorPssKb` | {'int': 1012} |
| `systemdJournaldPssKb` | {'int': 1012} |
| `systemdOtherPssKb` | {'int': 1012} |
| `trustAnchorsPssKb` | {'int': 1012} |
| `uaGovernorPssKb` | {'int': 1012} |
| `unrecognizedNodeProcesses` | {'int': 1012} |
| `unrecognizedNodePssKb` | {'int': 1012} |
| `unrecognizedOtherPssKb` | {'int': 1012} |
| `webBotAuthPssKb` | {'int': 1012} |
| `websockifyPssKb` | {'int': 1012} |
| `windowRouterPssKb` | {'int': 1012} |
| `x11vncPssKb` | {'int': 1012} |
| `xfcePanelPssKb` | {'int': 1012} |
| `xfwm4PssKb` | {'int': 1012} |
| `xvfbPssKb` | {'int': 1012} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 205} |
| `kind` | {'str': 205} |
| `source` | {'str': 205} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1012 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
