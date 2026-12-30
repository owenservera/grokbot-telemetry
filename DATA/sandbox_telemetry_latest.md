# sandbox_telemetry_parse — 2026-12-30 03:39:44 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2498884 lines=3549
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1613 |
| `process_role_sample` | 1613 |
| `store_fuse_start` | 315 |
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
| `chromeBrowserPssKb` | {'int': 1613} |
| `chromeGpuPssKb` | {'int': 1613} |
| `chromeOtherPssKb` | {'int': 1613} |
| `chromeProcesses` | {'int': 1613} |
| `chromeProfiles` | {'int': 1613} |
| `chromeRendererMaxPssKb` | {'int': 1613} |
| `chromeRendererPssKb` | {'int': 1613} |
| `chromeRenderers` | {'int': 1613} |
| `chromeTabs` | {'int': 1613} |
| `chromeTabsProbedProfiles` | {'int': 1613} |
| `chromeUtilityPssKb` | {'int': 1613} |
| `desktopPssKb` | {'int': 1613} |
| `hostPssKb` | {'int': 1613} |
| `initMode` | {'str': 1613} |
| `kind` | {'str': 1613} |
| `memAvailableKb` | {'int': 1613} |
| `memTotalKb` | {'int': 1613} |
| `memoryTuning` | {'bool': 1613} |
| `otherPssKb` | {'int': 1613} |
| `processes` | {'int': 1613} |
| `pssFallbackProcesses` | {'int': 1613} |
| `pssShmemKb` | {'int': 1613} |
| `shmemKb` | {'int': 1613} |
| `systemdProcesses` | {'int': 1613} |
| `systemdPssKb` | {'int': 1613} |
| `tmpfsDevShmKb` | {'int': 1613} |
| `tmpfsOtherKb` | {'int': 1613} |
| `tmpfsRunKb` | {'int': 1613} |
| `tmpfsRunUserKb` | {'int': 1613} |
| `tmpfsTailnetKb` | {'int': 1613} |
| `tmpfsTotalUsedKb` | {'int': 1613} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1613} |
| `boundedLogPssKb` | {'int': 1613} |
| `boxNodeOtherPssKb` | {'int': 1613} |
| `boxSystemPssKb` | {'int': 1613} |
| `cookiePersistPssKb` | {'int': 1613} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1613} |
| `desktopOtherPssKb` | {'int': 1613} |
| `egressTunnelPssKb` | {'int': 1613} |
| `execDaemonPrimaryPssKb` | {'int': 1613} |
| `execDaemonWindowProcesses` | {'int': 1613} |
| `execDaemonWindowPssKb` | {'int': 1613} |
| `exitWatchPssKb` | {'int': 1613} |
| `kind` | {'str': 1613} |
| `memoryTuning` | {'bool': 1613} |
| `memoryWatchPssKb` | {'int': 1613} |
| `picomPssKb` | {'int': 1613} |
| `playwrightServerPssKb` | {'int': 1613} |
| `playwrightWorkerPssKb` | {'int': 1613} |
| `sandHostPssKb` | {'int': 1613} |
| `sessionSyncPssKb` | {'int': 1613} |
| `storeFusePssKb` | {'int': 1613} |
| `supervisorPssKb` | {'int': 1613} |
| `systemdJournaldPssKb` | {'int': 1613} |
| `systemdOtherPssKb` | {'int': 1613} |
| `trustAnchorsPssKb` | {'int': 1613} |
| `uaGovernorPssKb` | {'int': 1613} |
| `unrecognizedNodeProcesses` | {'int': 1613} |
| `unrecognizedNodePssKb` | {'int': 1613} |
| `unrecognizedOtherPssKb` | {'int': 1613} |
| `webBotAuthPssKb` | {'int': 1613} |
| `websockifyPssKb` | {'int': 1613} |
| `windowRouterPssKb` | {'int': 1613} |
| `x11vncPssKb` | {'int': 1613} |
| `xfcePanelPssKb` | {'int': 1613} |
| `xfwm4PssKb` | {'int': 1613} |
| `xvfbPssKb` | {'int': 1613} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 315} |
| `kind` | {'str': 315} |
| `source` | {'str': 315} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1613 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
