# sandbox_telemetry_parse — 2026-12-30 15:53:27 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3313645 lines=4704
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2139 |
| `process_role_sample` | 2139 |
| `store_fuse_start` | 418 |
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
| `chromeBrowserPssKb` | {'int': 2139} |
| `chromeGpuPssKb` | {'int': 2139} |
| `chromeOtherPssKb` | {'int': 2139} |
| `chromeProcesses` | {'int': 2139} |
| `chromeProfiles` | {'int': 2139} |
| `chromeRendererMaxPssKb` | {'int': 2139} |
| `chromeRendererPssKb` | {'int': 2139} |
| `chromeRenderers` | {'int': 2139} |
| `chromeTabs` | {'int': 2139} |
| `chromeTabsProbedProfiles` | {'int': 2139} |
| `chromeUtilityPssKb` | {'int': 2139} |
| `desktopPssKb` | {'int': 2139} |
| `hostPssKb` | {'int': 2139} |
| `initMode` | {'str': 2139} |
| `kind` | {'str': 2139} |
| `memAvailableKb` | {'int': 2139} |
| `memTotalKb` | {'int': 2139} |
| `memoryTuning` | {'bool': 2139} |
| `otherPssKb` | {'int': 2139} |
| `processes` | {'int': 2139} |
| `pssFallbackProcesses` | {'int': 2139} |
| `pssShmemKb` | {'int': 2139} |
| `shmemKb` | {'int': 2139} |
| `systemdProcesses` | {'int': 2139} |
| `systemdPssKb` | {'int': 2139} |
| `tmpfsDevShmKb` | {'int': 2139} |
| `tmpfsOtherKb` | {'int': 2139} |
| `tmpfsRunKb` | {'int': 2139} |
| `tmpfsRunUserKb` | {'int': 2139} |
| `tmpfsTailnetKb` | {'int': 2139} |
| `tmpfsTotalUsedKb` | {'int': 2139} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2139} |
| `boundedLogPssKb` | {'int': 2139} |
| `boxNodeOtherPssKb` | {'int': 2139} |
| `boxSystemPssKb` | {'int': 2139} |
| `cookiePersistPssKb` | {'int': 2139} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2139} |
| `desktopOtherPssKb` | {'int': 2139} |
| `egressTunnelPssKb` | {'int': 2139} |
| `execDaemonPrimaryPssKb` | {'int': 2139} |
| `execDaemonWindowProcesses` | {'int': 2139} |
| `execDaemonWindowPssKb` | {'int': 2139} |
| `exitWatchPssKb` | {'int': 2139} |
| `kind` | {'str': 2139} |
| `memoryTuning` | {'bool': 2139} |
| `memoryWatchPssKb` | {'int': 2139} |
| `picomPssKb` | {'int': 2139} |
| `playwrightServerPssKb` | {'int': 2139} |
| `playwrightWorkerPssKb` | {'int': 2139} |
| `sandHostPssKb` | {'int': 2139} |
| `sessionSyncPssKb` | {'int': 2139} |
| `storeFusePssKb` | {'int': 2139} |
| `supervisorPssKb` | {'int': 2139} |
| `systemdJournaldPssKb` | {'int': 2139} |
| `systemdOtherPssKb` | {'int': 2139} |
| `trustAnchorsPssKb` | {'int': 2139} |
| `uaGovernorPssKb` | {'int': 2139} |
| `unrecognizedNodeProcesses` | {'int': 2139} |
| `unrecognizedNodePssKb` | {'int': 2139} |
| `unrecognizedOtherPssKb` | {'int': 2139} |
| `webBotAuthPssKb` | {'int': 2139} |
| `websockifyPssKb` | {'int': 2139} |
| `windowRouterPssKb` | {'int': 2139} |
| `x11vncPssKb` | {'int': 2139} |
| `xfcePanelPssKb` | {'int': 2139} |
| `xfwm4PssKb` | {'int': 2139} |
| `xvfbPssKb` | {'int': 2139} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 418} |
| `kind` | {'str': 418} |
| `source` | {'str': 418} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2139 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
