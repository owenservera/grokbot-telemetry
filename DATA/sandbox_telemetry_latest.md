# sandbox_telemetry_parse — 2026-12-29 05:29:54 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1032728 lines=1475
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 666 |
| `process_role_sample` | 666 |
| `store_fuse_start` | 135 |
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
| `chromeBrowserPssKb` | {'int': 666} |
| `chromeGpuPssKb` | {'int': 666} |
| `chromeOtherPssKb` | {'int': 666} |
| `chromeProcesses` | {'int': 666} |
| `chromeProfiles` | {'int': 666} |
| `chromeRendererMaxPssKb` | {'int': 666} |
| `chromeRendererPssKb` | {'int': 666} |
| `chromeRenderers` | {'int': 666} |
| `chromeTabs` | {'int': 666} |
| `chromeTabsProbedProfiles` | {'int': 666} |
| `chromeUtilityPssKb` | {'int': 666} |
| `desktopPssKb` | {'int': 666} |
| `hostPssKb` | {'int': 666} |
| `initMode` | {'str': 666} |
| `kind` | {'str': 666} |
| `memAvailableKb` | {'int': 666} |
| `memTotalKb` | {'int': 666} |
| `memoryTuning` | {'bool': 666} |
| `otherPssKb` | {'int': 666} |
| `processes` | {'int': 666} |
| `pssFallbackProcesses` | {'int': 666} |
| `pssShmemKb` | {'int': 666} |
| `shmemKb` | {'int': 666} |
| `systemdProcesses` | {'int': 666} |
| `systemdPssKb` | {'int': 666} |
| `tmpfsDevShmKb` | {'int': 666} |
| `tmpfsOtherKb` | {'int': 666} |
| `tmpfsRunKb` | {'int': 666} |
| `tmpfsRunUserKb` | {'int': 666} |
| `tmpfsTailnetKb` | {'int': 666} |
| `tmpfsTotalUsedKb` | {'int': 666} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 666} |
| `boundedLogPssKb` | {'int': 666} |
| `boxNodeOtherPssKb` | {'int': 666} |
| `boxSystemPssKb` | {'int': 666} |
| `cookiePersistPssKb` | {'int': 666} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 666} |
| `desktopOtherPssKb` | {'int': 666} |
| `egressTunnelPssKb` | {'int': 666} |
| `execDaemonPrimaryPssKb` | {'int': 666} |
| `execDaemonWindowProcesses` | {'int': 666} |
| `execDaemonWindowPssKb` | {'int': 666} |
| `exitWatchPssKb` | {'int': 666} |
| `kind` | {'str': 666} |
| `memoryTuning` | {'bool': 666} |
| `memoryWatchPssKb` | {'int': 666} |
| `picomPssKb` | {'int': 666} |
| `playwrightServerPssKb` | {'int': 666} |
| `playwrightWorkerPssKb` | {'int': 666} |
| `sandHostPssKb` | {'int': 666} |
| `sessionSyncPssKb` | {'int': 666} |
| `storeFusePssKb` | {'int': 666} |
| `supervisorPssKb` | {'int': 666} |
| `systemdJournaldPssKb` | {'int': 666} |
| `systemdOtherPssKb` | {'int': 666} |
| `trustAnchorsPssKb` | {'int': 666} |
| `uaGovernorPssKb` | {'int': 666} |
| `unrecognizedNodeProcesses` | {'int': 666} |
| `unrecognizedNodePssKb` | {'int': 666} |
| `unrecognizedOtherPssKb` | {'int': 666} |
| `webBotAuthPssKb` | {'int': 666} |
| `websockifyPssKb` | {'int': 666} |
| `windowRouterPssKb` | {'int': 666} |
| `x11vncPssKb` | {'int': 666} |
| `xfcePanelPssKb` | {'int': 666} |
| `xfwm4PssKb` | {'int': 666} |
| `xvfbPssKb` | {'int': 666} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 135} |
| `kind` | {'str': 135} |
| `source` | {'str': 135} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=666 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
