# sandbox_telemetry_parse — 2026-12-29 06:58:21 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1128797 lines=1612
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 728 |
| `process_role_sample` | 728 |
| `store_fuse_start` | 148 |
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
| `chromeBrowserPssKb` | {'int': 728} |
| `chromeGpuPssKb` | {'int': 728} |
| `chromeOtherPssKb` | {'int': 728} |
| `chromeProcesses` | {'int': 728} |
| `chromeProfiles` | {'int': 728} |
| `chromeRendererMaxPssKb` | {'int': 728} |
| `chromeRendererPssKb` | {'int': 728} |
| `chromeRenderers` | {'int': 728} |
| `chromeTabs` | {'int': 728} |
| `chromeTabsProbedProfiles` | {'int': 728} |
| `chromeUtilityPssKb` | {'int': 728} |
| `desktopPssKb` | {'int': 728} |
| `hostPssKb` | {'int': 728} |
| `initMode` | {'str': 728} |
| `kind` | {'str': 728} |
| `memAvailableKb` | {'int': 728} |
| `memTotalKb` | {'int': 728} |
| `memoryTuning` | {'bool': 728} |
| `otherPssKb` | {'int': 728} |
| `processes` | {'int': 728} |
| `pssFallbackProcesses` | {'int': 728} |
| `pssShmemKb` | {'int': 728} |
| `shmemKb` | {'int': 728} |
| `systemdProcesses` | {'int': 728} |
| `systemdPssKb` | {'int': 728} |
| `tmpfsDevShmKb` | {'int': 728} |
| `tmpfsOtherKb` | {'int': 728} |
| `tmpfsRunKb` | {'int': 728} |
| `tmpfsRunUserKb` | {'int': 728} |
| `tmpfsTailnetKb` | {'int': 728} |
| `tmpfsTotalUsedKb` | {'int': 728} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 728} |
| `boundedLogPssKb` | {'int': 728} |
| `boxNodeOtherPssKb` | {'int': 728} |
| `boxSystemPssKb` | {'int': 728} |
| `cookiePersistPssKb` | {'int': 728} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 728} |
| `desktopOtherPssKb` | {'int': 728} |
| `egressTunnelPssKb` | {'int': 728} |
| `execDaemonPrimaryPssKb` | {'int': 728} |
| `execDaemonWindowProcesses` | {'int': 728} |
| `execDaemonWindowPssKb` | {'int': 728} |
| `exitWatchPssKb` | {'int': 728} |
| `kind` | {'str': 728} |
| `memoryTuning` | {'bool': 728} |
| `memoryWatchPssKb` | {'int': 728} |
| `picomPssKb` | {'int': 728} |
| `playwrightServerPssKb` | {'int': 728} |
| `playwrightWorkerPssKb` | {'int': 728} |
| `sandHostPssKb` | {'int': 728} |
| `sessionSyncPssKb` | {'int': 728} |
| `storeFusePssKb` | {'int': 728} |
| `supervisorPssKb` | {'int': 728} |
| `systemdJournaldPssKb` | {'int': 728} |
| `systemdOtherPssKb` | {'int': 728} |
| `trustAnchorsPssKb` | {'int': 728} |
| `uaGovernorPssKb` | {'int': 728} |
| `unrecognizedNodeProcesses` | {'int': 728} |
| `unrecognizedNodePssKb` | {'int': 728} |
| `unrecognizedOtherPssKb` | {'int': 728} |
| `webBotAuthPssKb` | {'int': 728} |
| `websockifyPssKb` | {'int': 728} |
| `windowRouterPssKb` | {'int': 728} |
| `x11vncPssKb` | {'int': 728} |
| `xfcePanelPssKb` | {'int': 728} |
| `xfwm4PssKb` | {'int': 728} |
| `xvfbPssKb` | {'int': 728} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 148} |
| `kind` | {'str': 148} |
| `source` | {'str': 148} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=728 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
