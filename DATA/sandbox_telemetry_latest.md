# sandbox_telemetry_parse — 2026-12-30 18:57:17 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3504519 lines=4980
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2262 |
| `process_role_sample` | 2262 |
| `store_fuse_start` | 448 |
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
| `chromeBrowserPssKb` | {'int': 2262} |
| `chromeGpuPssKb` | {'int': 2262} |
| `chromeOtherPssKb` | {'int': 2262} |
| `chromeProcesses` | {'int': 2262} |
| `chromeProfiles` | {'int': 2262} |
| `chromeRendererMaxPssKb` | {'int': 2262} |
| `chromeRendererPssKb` | {'int': 2262} |
| `chromeRenderers` | {'int': 2262} |
| `chromeTabs` | {'int': 2262} |
| `chromeTabsProbedProfiles` | {'int': 2262} |
| `chromeUtilityPssKb` | {'int': 2262} |
| `desktopPssKb` | {'int': 2262} |
| `hostPssKb` | {'int': 2262} |
| `initMode` | {'str': 2262} |
| `kind` | {'str': 2262} |
| `memAvailableKb` | {'int': 2262} |
| `memTotalKb` | {'int': 2262} |
| `memoryTuning` | {'bool': 2262} |
| `otherPssKb` | {'int': 2262} |
| `processes` | {'int': 2262} |
| `pssFallbackProcesses` | {'int': 2262} |
| `pssShmemKb` | {'int': 2262} |
| `shmemKb` | {'int': 2262} |
| `systemdProcesses` | {'int': 2262} |
| `systemdPssKb` | {'int': 2262} |
| `tmpfsDevShmKb` | {'int': 2262} |
| `tmpfsOtherKb` | {'int': 2262} |
| `tmpfsRunKb` | {'int': 2262} |
| `tmpfsRunUserKb` | {'int': 2262} |
| `tmpfsTailnetKb` | {'int': 2262} |
| `tmpfsTotalUsedKb` | {'int': 2262} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2262} |
| `boundedLogPssKb` | {'int': 2262} |
| `boxNodeOtherPssKb` | {'int': 2262} |
| `boxSystemPssKb` | {'int': 2262} |
| `cookiePersistPssKb` | {'int': 2262} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2262} |
| `desktopOtherPssKb` | {'int': 2262} |
| `egressTunnelPssKb` | {'int': 2262} |
| `execDaemonPrimaryPssKb` | {'int': 2262} |
| `execDaemonWindowProcesses` | {'int': 2262} |
| `execDaemonWindowPssKb` | {'int': 2262} |
| `exitWatchPssKb` | {'int': 2262} |
| `kind` | {'str': 2262} |
| `memoryTuning` | {'bool': 2262} |
| `memoryWatchPssKb` | {'int': 2262} |
| `picomPssKb` | {'int': 2262} |
| `playwrightServerPssKb` | {'int': 2262} |
| `playwrightWorkerPssKb` | {'int': 2262} |
| `sandHostPssKb` | {'int': 2262} |
| `sessionSyncPssKb` | {'int': 2262} |
| `storeFusePssKb` | {'int': 2262} |
| `supervisorPssKb` | {'int': 2262} |
| `systemdJournaldPssKb` | {'int': 2262} |
| `systemdOtherPssKb` | {'int': 2262} |
| `trustAnchorsPssKb` | {'int': 2262} |
| `uaGovernorPssKb` | {'int': 2262} |
| `unrecognizedNodeProcesses` | {'int': 2262} |
| `unrecognizedNodePssKb` | {'int': 2262} |
| `unrecognizedOtherPssKb` | {'int': 2262} |
| `webBotAuthPssKb` | {'int': 2262} |
| `websockifyPssKb` | {'int': 2262} |
| `windowRouterPssKb` | {'int': 2262} |
| `x11vncPssKb` | {'int': 2262} |
| `xfcePanelPssKb` | {'int': 2262} |
| `xfwm4PssKb` | {'int': 2262} |
| `xvfbPssKb` | {'int': 2262} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 448} |
| `kind` | {'str': 448} |
| `source` | {'str': 448} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2262 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
