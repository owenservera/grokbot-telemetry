# sandbox_telemetry_parse — 2026-12-31 16:55:29 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4940622 lines=7037
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3188 |
| `process_role_sample` | 3188 |
| `store_fuse_start` | 649 |
| `egress_tunnel` | 7 |
| `boot_stage` | 4 |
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
| `attempt` | {'int': 7} |
| `exitStatus` | {'int': 3} |
| `kind` | {'str': 7} |
| `outcome` | {'str': 7} |
| `runtimeS` | {'int': 3} |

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
| `chromeBrowserPssKb` | {'int': 3188} |
| `chromeGpuPssKb` | {'int': 3188} |
| `chromeOtherPssKb` | {'int': 3188} |
| `chromeProcesses` | {'int': 3188} |
| `chromeProfiles` | {'int': 3188} |
| `chromeRendererMaxPssKb` | {'int': 3188} |
| `chromeRendererPssKb` | {'int': 3188} |
| `chromeRenderers` | {'int': 3188} |
| `chromeTabs` | {'int': 3188} |
| `chromeTabsProbedProfiles` | {'int': 3188} |
| `chromeUtilityPssKb` | {'int': 3188} |
| `desktopPssKb` | {'int': 3188} |
| `hostPssKb` | {'int': 3188} |
| `initMode` | {'str': 3188} |
| `kind` | {'str': 3188} |
| `memAvailableKb` | {'int': 3188} |
| `memTotalKb` | {'int': 3188} |
| `memoryTuning` | {'bool': 3188} |
| `otherPssKb` | {'int': 3188} |
| `processes` | {'int': 3188} |
| `pssFallbackProcesses` | {'int': 3188} |
| `pssShmemKb` | {'int': 3188} |
| `shmemKb` | {'int': 3188} |
| `systemdProcesses` | {'int': 3188} |
| `systemdPssKb` | {'int': 3188} |
| `tmpfsDevShmKb` | {'int': 3188} |
| `tmpfsOtherKb` | {'int': 3188} |
| `tmpfsRunKb` | {'int': 3188} |
| `tmpfsRunUserKb` | {'int': 3188} |
| `tmpfsTailnetKb` | {'int': 3188} |
| `tmpfsTotalUsedKb` | {'int': 3188} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3188} |
| `boundedLogPssKb` | {'int': 3188} |
| `boxNodeOtherPssKb` | {'int': 3188} |
| `boxSystemPssKb` | {'int': 3188} |
| `cookiePersistPssKb` | {'int': 3188} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3188} |
| `desktopOtherPssKb` | {'int': 3188} |
| `egressTunnelPssKb` | {'int': 3188} |
| `execDaemonPrimaryPssKb` | {'int': 3188} |
| `execDaemonWindowProcesses` | {'int': 3188} |
| `execDaemonWindowPssKb` | {'int': 3188} |
| `exitWatchPssKb` | {'int': 3188} |
| `kind` | {'str': 3188} |
| `memoryTuning` | {'bool': 3188} |
| `memoryWatchPssKb` | {'int': 3188} |
| `picomPssKb` | {'int': 3188} |
| `playwrightServerPssKb` | {'int': 3188} |
| `playwrightWorkerPssKb` | {'int': 3188} |
| `sandHostPssKb` | {'int': 3188} |
| `sessionSyncPssKb` | {'int': 3188} |
| `storeFusePssKb` | {'int': 3188} |
| `supervisorPssKb` | {'int': 3188} |
| `systemdJournaldPssKb` | {'int': 3188} |
| `systemdOtherPssKb` | {'int': 3188} |
| `trustAnchorsPssKb` | {'int': 3188} |
| `uaGovernorPssKb` | {'int': 3188} |
| `unrecognizedNodeProcesses` | {'int': 3188} |
| `unrecognizedNodePssKb` | {'int': 3188} |
| `unrecognizedOtherPssKb` | {'int': 3188} |
| `webBotAuthPssKb` | {'int': 3188} |
| `websockifyPssKb` | {'int': 3188} |
| `windowRouterPssKb` | {'int': 3188} |
| `x11vncPssKb` | {'int': 3188} |
| `xfcePanelPssKb` | {'int': 3188} |
| `xfwm4PssKb` | {'int': 3188} |
| `xvfbPssKb` | {'int': 3188} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 649} |
| `kind` | {'str': 649} |
| `source` | {'str': 649} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3188 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
