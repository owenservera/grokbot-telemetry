# sandbox_telemetry_parse — 2026-12-31 19:18:28 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5076115 lines=7238
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3275 |
| `process_role_sample` | 3275 |
| `store_fuse_start` | 676 |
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
| `chromeBrowserPssKb` | {'int': 3275} |
| `chromeGpuPssKb` | {'int': 3275} |
| `chromeOtherPssKb` | {'int': 3275} |
| `chromeProcesses` | {'int': 3275} |
| `chromeProfiles` | {'int': 3275} |
| `chromeRendererMaxPssKb` | {'int': 3275} |
| `chromeRendererPssKb` | {'int': 3275} |
| `chromeRenderers` | {'int': 3275} |
| `chromeTabs` | {'int': 3275} |
| `chromeTabsProbedProfiles` | {'int': 3275} |
| `chromeUtilityPssKb` | {'int': 3275} |
| `desktopPssKb` | {'int': 3275} |
| `hostPssKb` | {'int': 3275} |
| `initMode` | {'str': 3275} |
| `kind` | {'str': 3275} |
| `memAvailableKb` | {'int': 3275} |
| `memTotalKb` | {'int': 3275} |
| `memoryTuning` | {'bool': 3275} |
| `otherPssKb` | {'int': 3275} |
| `processes` | {'int': 3275} |
| `pssFallbackProcesses` | {'int': 3275} |
| `pssShmemKb` | {'int': 3275} |
| `shmemKb` | {'int': 3275} |
| `systemdProcesses` | {'int': 3275} |
| `systemdPssKb` | {'int': 3275} |
| `tmpfsDevShmKb` | {'int': 3275} |
| `tmpfsOtherKb` | {'int': 3275} |
| `tmpfsRunKb` | {'int': 3275} |
| `tmpfsRunUserKb` | {'int': 3275} |
| `tmpfsTailnetKb` | {'int': 3275} |
| `tmpfsTotalUsedKb` | {'int': 3275} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3275} |
| `boundedLogPssKb` | {'int': 3275} |
| `boxNodeOtherPssKb` | {'int': 3275} |
| `boxSystemPssKb` | {'int': 3275} |
| `cookiePersistPssKb` | {'int': 3275} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3275} |
| `desktopOtherPssKb` | {'int': 3275} |
| `egressTunnelPssKb` | {'int': 3275} |
| `execDaemonPrimaryPssKb` | {'int': 3275} |
| `execDaemonWindowProcesses` | {'int': 3275} |
| `execDaemonWindowPssKb` | {'int': 3275} |
| `exitWatchPssKb` | {'int': 3275} |
| `kind` | {'str': 3275} |
| `memoryTuning` | {'bool': 3275} |
| `memoryWatchPssKb` | {'int': 3275} |
| `picomPssKb` | {'int': 3275} |
| `playwrightServerPssKb` | {'int': 3275} |
| `playwrightWorkerPssKb` | {'int': 3275} |
| `sandHostPssKb` | {'int': 3275} |
| `sessionSyncPssKb` | {'int': 3275} |
| `storeFusePssKb` | {'int': 3275} |
| `supervisorPssKb` | {'int': 3275} |
| `systemdJournaldPssKb` | {'int': 3275} |
| `systemdOtherPssKb` | {'int': 3275} |
| `trustAnchorsPssKb` | {'int': 3275} |
| `uaGovernorPssKb` | {'int': 3275} |
| `unrecognizedNodeProcesses` | {'int': 3275} |
| `unrecognizedNodePssKb` | {'int': 3275} |
| `unrecognizedOtherPssKb` | {'int': 3275} |
| `webBotAuthPssKb` | {'int': 3275} |
| `websockifyPssKb` | {'int': 3275} |
| `windowRouterPssKb` | {'int': 3275} |
| `x11vncPssKb` | {'int': 3275} |
| `xfcePanelPssKb` | {'int': 3275} |
| `xfwm4PssKb` | {'int': 3275} |
| `xvfbPssKb` | {'int': 3275} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 676} |
| `kind` | {'str': 676} |
| `source` | {'str': 676} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3275 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
