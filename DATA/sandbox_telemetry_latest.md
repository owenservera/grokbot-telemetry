# sandbox_telemetry_parse — 2026-12-31 23:54:18 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5372411 lines=7664
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3466 |
| `process_role_sample` | 3466 |
| `store_fuse_start` | 720 |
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
| `chromeBrowserPssKb` | {'int': 3466} |
| `chromeGpuPssKb` | {'int': 3466} |
| `chromeOtherPssKb` | {'int': 3466} |
| `chromeProcesses` | {'int': 3466} |
| `chromeProfiles` | {'int': 3466} |
| `chromeRendererMaxPssKb` | {'int': 3466} |
| `chromeRendererPssKb` | {'int': 3466} |
| `chromeRenderers` | {'int': 3466} |
| `chromeTabs` | {'int': 3466} |
| `chromeTabsProbedProfiles` | {'int': 3466} |
| `chromeUtilityPssKb` | {'int': 3466} |
| `desktopPssKb` | {'int': 3466} |
| `hostPssKb` | {'int': 3466} |
| `initMode` | {'str': 3466} |
| `kind` | {'str': 3466} |
| `memAvailableKb` | {'int': 3466} |
| `memTotalKb` | {'int': 3466} |
| `memoryTuning` | {'bool': 3466} |
| `otherPssKb` | {'int': 3466} |
| `processes` | {'int': 3466} |
| `pssFallbackProcesses` | {'int': 3466} |
| `pssShmemKb` | {'int': 3466} |
| `shmemKb` | {'int': 3466} |
| `systemdProcesses` | {'int': 3466} |
| `systemdPssKb` | {'int': 3466} |
| `tmpfsDevShmKb` | {'int': 3466} |
| `tmpfsOtherKb` | {'int': 3466} |
| `tmpfsRunKb` | {'int': 3466} |
| `tmpfsRunUserKb` | {'int': 3466} |
| `tmpfsTailnetKb` | {'int': 3466} |
| `tmpfsTotalUsedKb` | {'int': 3466} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3466} |
| `boundedLogPssKb` | {'int': 3466} |
| `boxNodeOtherPssKb` | {'int': 3466} |
| `boxSystemPssKb` | {'int': 3466} |
| `cookiePersistPssKb` | {'int': 3466} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3466} |
| `desktopOtherPssKb` | {'int': 3466} |
| `egressTunnelPssKb` | {'int': 3466} |
| `execDaemonPrimaryPssKb` | {'int': 3466} |
| `execDaemonWindowProcesses` | {'int': 3466} |
| `execDaemonWindowPssKb` | {'int': 3466} |
| `exitWatchPssKb` | {'int': 3466} |
| `kind` | {'str': 3466} |
| `memoryTuning` | {'bool': 3466} |
| `memoryWatchPssKb` | {'int': 3466} |
| `picomPssKb` | {'int': 3466} |
| `playwrightServerPssKb` | {'int': 3466} |
| `playwrightWorkerPssKb` | {'int': 3466} |
| `sandHostPssKb` | {'int': 3466} |
| `sessionSyncPssKb` | {'int': 3466} |
| `storeFusePssKb` | {'int': 3466} |
| `supervisorPssKb` | {'int': 3466} |
| `systemdJournaldPssKb` | {'int': 3466} |
| `systemdOtherPssKb` | {'int': 3466} |
| `trustAnchorsPssKb` | {'int': 3466} |
| `uaGovernorPssKb` | {'int': 3466} |
| `unrecognizedNodeProcesses` | {'int': 3466} |
| `unrecognizedNodePssKb` | {'int': 3466} |
| `unrecognizedOtherPssKb` | {'int': 3466} |
| `webBotAuthPssKb` | {'int': 3466} |
| `websockifyPssKb` | {'int': 3466} |
| `windowRouterPssKb` | {'int': 3466} |
| `x11vncPssKb` | {'int': 3466} |
| `xfcePanelPssKb` | {'int': 3466} |
| `xfwm4PssKb` | {'int': 3466} |
| `xvfbPssKb` | {'int': 3466} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 720} |
| `kind` | {'str': 720} |
| `source` | {'str': 720} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3466 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
