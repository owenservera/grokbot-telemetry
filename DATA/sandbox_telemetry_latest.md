# sandbox_telemetry_parse — 2026-12-30 00:17:54 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2271459 lines=3230
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1466 |
| `process_role_sample` | 1466 |
| `store_fuse_start` | 290 |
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
| `chromeBrowserPssKb` | {'int': 1466} |
| `chromeGpuPssKb` | {'int': 1466} |
| `chromeOtherPssKb` | {'int': 1466} |
| `chromeProcesses` | {'int': 1466} |
| `chromeProfiles` | {'int': 1466} |
| `chromeRendererMaxPssKb` | {'int': 1466} |
| `chromeRendererPssKb` | {'int': 1466} |
| `chromeRenderers` | {'int': 1466} |
| `chromeTabs` | {'int': 1466} |
| `chromeTabsProbedProfiles` | {'int': 1466} |
| `chromeUtilityPssKb` | {'int': 1466} |
| `desktopPssKb` | {'int': 1466} |
| `hostPssKb` | {'int': 1466} |
| `initMode` | {'str': 1466} |
| `kind` | {'str': 1466} |
| `memAvailableKb` | {'int': 1466} |
| `memTotalKb` | {'int': 1466} |
| `memoryTuning` | {'bool': 1466} |
| `otherPssKb` | {'int': 1466} |
| `processes` | {'int': 1466} |
| `pssFallbackProcesses` | {'int': 1466} |
| `pssShmemKb` | {'int': 1466} |
| `shmemKb` | {'int': 1466} |
| `systemdProcesses` | {'int': 1466} |
| `systemdPssKb` | {'int': 1466} |
| `tmpfsDevShmKb` | {'int': 1466} |
| `tmpfsOtherKb` | {'int': 1466} |
| `tmpfsRunKb` | {'int': 1466} |
| `tmpfsRunUserKb` | {'int': 1466} |
| `tmpfsTailnetKb` | {'int': 1466} |
| `tmpfsTotalUsedKb` | {'int': 1466} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1466} |
| `boundedLogPssKb` | {'int': 1466} |
| `boxNodeOtherPssKb` | {'int': 1466} |
| `boxSystemPssKb` | {'int': 1466} |
| `cookiePersistPssKb` | {'int': 1466} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1466} |
| `desktopOtherPssKb` | {'int': 1466} |
| `egressTunnelPssKb` | {'int': 1466} |
| `execDaemonPrimaryPssKb` | {'int': 1466} |
| `execDaemonWindowProcesses` | {'int': 1466} |
| `execDaemonWindowPssKb` | {'int': 1466} |
| `exitWatchPssKb` | {'int': 1466} |
| `kind` | {'str': 1466} |
| `memoryTuning` | {'bool': 1466} |
| `memoryWatchPssKb` | {'int': 1466} |
| `picomPssKb` | {'int': 1466} |
| `playwrightServerPssKb` | {'int': 1466} |
| `playwrightWorkerPssKb` | {'int': 1466} |
| `sandHostPssKb` | {'int': 1466} |
| `sessionSyncPssKb` | {'int': 1466} |
| `storeFusePssKb` | {'int': 1466} |
| `supervisorPssKb` | {'int': 1466} |
| `systemdJournaldPssKb` | {'int': 1466} |
| `systemdOtherPssKb` | {'int': 1466} |
| `trustAnchorsPssKb` | {'int': 1466} |
| `uaGovernorPssKb` | {'int': 1466} |
| `unrecognizedNodeProcesses` | {'int': 1466} |
| `unrecognizedNodePssKb` | {'int': 1466} |
| `unrecognizedOtherPssKb` | {'int': 1466} |
| `webBotAuthPssKb` | {'int': 1466} |
| `websockifyPssKb` | {'int': 1466} |
| `windowRouterPssKb` | {'int': 1466} |
| `x11vncPssKb` | {'int': 1466} |
| `xfcePanelPssKb` | {'int': 1466} |
| `xfwm4PssKb` | {'int': 1466} |
| `xvfbPssKb` | {'int': 1466} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 290} |
| `kind` | {'str': 290} |
| `source` | {'str': 290} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1466 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
