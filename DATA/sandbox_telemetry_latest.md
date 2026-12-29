# sandbox_telemetry_parse — 2026-12-29 03:32:51 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=896673 lines=1285
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 578 |
| `process_role_sample` | 578 |
| `store_fuse_start` | 121 |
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
| `chromeBrowserPssKb` | {'int': 578} |
| `chromeGpuPssKb` | {'int': 578} |
| `chromeOtherPssKb` | {'int': 578} |
| `chromeProcesses` | {'int': 578} |
| `chromeProfiles` | {'int': 578} |
| `chromeRendererMaxPssKb` | {'int': 578} |
| `chromeRendererPssKb` | {'int': 578} |
| `chromeRenderers` | {'int': 578} |
| `chromeTabs` | {'int': 578} |
| `chromeTabsProbedProfiles` | {'int': 578} |
| `chromeUtilityPssKb` | {'int': 578} |
| `desktopPssKb` | {'int': 578} |
| `hostPssKb` | {'int': 578} |
| `initMode` | {'str': 578} |
| `kind` | {'str': 578} |
| `memAvailableKb` | {'int': 578} |
| `memTotalKb` | {'int': 578} |
| `memoryTuning` | {'bool': 578} |
| `otherPssKb` | {'int': 578} |
| `processes` | {'int': 578} |
| `pssFallbackProcesses` | {'int': 578} |
| `pssShmemKb` | {'int': 578} |
| `shmemKb` | {'int': 578} |
| `systemdProcesses` | {'int': 578} |
| `systemdPssKb` | {'int': 578} |
| `tmpfsDevShmKb` | {'int': 578} |
| `tmpfsOtherKb` | {'int': 578} |
| `tmpfsRunKb` | {'int': 578} |
| `tmpfsRunUserKb` | {'int': 578} |
| `tmpfsTailnetKb` | {'int': 578} |
| `tmpfsTotalUsedKb` | {'int': 578} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 578} |
| `boundedLogPssKb` | {'int': 578} |
| `boxNodeOtherPssKb` | {'int': 578} |
| `boxSystemPssKb` | {'int': 578} |
| `cookiePersistPssKb` | {'int': 578} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 578} |
| `desktopOtherPssKb` | {'int': 578} |
| `egressTunnelPssKb` | {'int': 578} |
| `execDaemonPrimaryPssKb` | {'int': 578} |
| `execDaemonWindowProcesses` | {'int': 578} |
| `execDaemonWindowPssKb` | {'int': 578} |
| `exitWatchPssKb` | {'int': 578} |
| `kind` | {'str': 578} |
| `memoryTuning` | {'bool': 578} |
| `memoryWatchPssKb` | {'int': 578} |
| `picomPssKb` | {'int': 578} |
| `playwrightServerPssKb` | {'int': 578} |
| `playwrightWorkerPssKb` | {'int': 578} |
| `sandHostPssKb` | {'int': 578} |
| `sessionSyncPssKb` | {'int': 578} |
| `storeFusePssKb` | {'int': 578} |
| `supervisorPssKb` | {'int': 578} |
| `systemdJournaldPssKb` | {'int': 578} |
| `systemdOtherPssKb` | {'int': 578} |
| `trustAnchorsPssKb` | {'int': 578} |
| `uaGovernorPssKb` | {'int': 578} |
| `unrecognizedNodeProcesses` | {'int': 578} |
| `unrecognizedNodePssKb` | {'int': 578} |
| `unrecognizedOtherPssKb` | {'int': 578} |
| `webBotAuthPssKb` | {'int': 578} |
| `websockifyPssKb` | {'int': 578} |
| `windowRouterPssKb` | {'int': 578} |
| `x11vncPssKb` | {'int': 578} |
| `xfcePanelPssKb` | {'int': 578} |
| `xfwm4PssKb` | {'int': 578} |
| `xvfbPssKb` | {'int': 578} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 121} |
| `kind` | {'str': 121} |
| `source` | {'str': 121} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=578 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
