# sandbox_telemetry_parse — 2026-12-31 16:15:35 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4900192 lines=6978
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3162 |
| `process_role_sample` | 3162 |
| `store_fuse_start` | 642 |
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
| `chromeBrowserPssKb` | {'int': 3162} |
| `chromeGpuPssKb` | {'int': 3162} |
| `chromeOtherPssKb` | {'int': 3162} |
| `chromeProcesses` | {'int': 3162} |
| `chromeProfiles` | {'int': 3162} |
| `chromeRendererMaxPssKb` | {'int': 3162} |
| `chromeRendererPssKb` | {'int': 3162} |
| `chromeRenderers` | {'int': 3162} |
| `chromeTabs` | {'int': 3162} |
| `chromeTabsProbedProfiles` | {'int': 3162} |
| `chromeUtilityPssKb` | {'int': 3162} |
| `desktopPssKb` | {'int': 3162} |
| `hostPssKb` | {'int': 3162} |
| `initMode` | {'str': 3162} |
| `kind` | {'str': 3162} |
| `memAvailableKb` | {'int': 3162} |
| `memTotalKb` | {'int': 3162} |
| `memoryTuning` | {'bool': 3162} |
| `otherPssKb` | {'int': 3162} |
| `processes` | {'int': 3162} |
| `pssFallbackProcesses` | {'int': 3162} |
| `pssShmemKb` | {'int': 3162} |
| `shmemKb` | {'int': 3162} |
| `systemdProcesses` | {'int': 3162} |
| `systemdPssKb` | {'int': 3162} |
| `tmpfsDevShmKb` | {'int': 3162} |
| `tmpfsOtherKb` | {'int': 3162} |
| `tmpfsRunKb` | {'int': 3162} |
| `tmpfsRunUserKb` | {'int': 3162} |
| `tmpfsTailnetKb` | {'int': 3162} |
| `tmpfsTotalUsedKb` | {'int': 3162} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3162} |
| `boundedLogPssKb` | {'int': 3162} |
| `boxNodeOtherPssKb` | {'int': 3162} |
| `boxSystemPssKb` | {'int': 3162} |
| `cookiePersistPssKb` | {'int': 3162} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3162} |
| `desktopOtherPssKb` | {'int': 3162} |
| `egressTunnelPssKb` | {'int': 3162} |
| `execDaemonPrimaryPssKb` | {'int': 3162} |
| `execDaemonWindowProcesses` | {'int': 3162} |
| `execDaemonWindowPssKb` | {'int': 3162} |
| `exitWatchPssKb` | {'int': 3162} |
| `kind` | {'str': 3162} |
| `memoryTuning` | {'bool': 3162} |
| `memoryWatchPssKb` | {'int': 3162} |
| `picomPssKb` | {'int': 3162} |
| `playwrightServerPssKb` | {'int': 3162} |
| `playwrightWorkerPssKb` | {'int': 3162} |
| `sandHostPssKb` | {'int': 3162} |
| `sessionSyncPssKb` | {'int': 3162} |
| `storeFusePssKb` | {'int': 3162} |
| `supervisorPssKb` | {'int': 3162} |
| `systemdJournaldPssKb` | {'int': 3162} |
| `systemdOtherPssKb` | {'int': 3162} |
| `trustAnchorsPssKb` | {'int': 3162} |
| `uaGovernorPssKb` | {'int': 3162} |
| `unrecognizedNodeProcesses` | {'int': 3162} |
| `unrecognizedNodePssKb` | {'int': 3162} |
| `unrecognizedOtherPssKb` | {'int': 3162} |
| `webBotAuthPssKb` | {'int': 3162} |
| `websockifyPssKb` | {'int': 3162} |
| `windowRouterPssKb` | {'int': 3162} |
| `x11vncPssKb` | {'int': 3162} |
| `xfcePanelPssKb` | {'int': 3162} |
| `xfwm4PssKb` | {'int': 3162} |
| `xvfbPssKb` | {'int': 3162} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 642} |
| `kind` | {'str': 642} |
| `source` | {'str': 642} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3162 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
