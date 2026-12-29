# sandbox_telemetry_parse — 2026-12-29 06:19:48 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1080927 lines=1546
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 697 |
| `process_role_sample` | 697 |
| `store_fuse_start` | 144 |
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
| `chromeBrowserPssKb` | {'int': 697} |
| `chromeGpuPssKb` | {'int': 697} |
| `chromeOtherPssKb` | {'int': 697} |
| `chromeProcesses` | {'int': 697} |
| `chromeProfiles` | {'int': 697} |
| `chromeRendererMaxPssKb` | {'int': 697} |
| `chromeRendererPssKb` | {'int': 697} |
| `chromeRenderers` | {'int': 697} |
| `chromeTabs` | {'int': 697} |
| `chromeTabsProbedProfiles` | {'int': 697} |
| `chromeUtilityPssKb` | {'int': 697} |
| `desktopPssKb` | {'int': 697} |
| `hostPssKb` | {'int': 697} |
| `initMode` | {'str': 697} |
| `kind` | {'str': 697} |
| `memAvailableKb` | {'int': 697} |
| `memTotalKb` | {'int': 697} |
| `memoryTuning` | {'bool': 697} |
| `otherPssKb` | {'int': 697} |
| `processes` | {'int': 697} |
| `pssFallbackProcesses` | {'int': 697} |
| `pssShmemKb` | {'int': 697} |
| `shmemKb` | {'int': 697} |
| `systemdProcesses` | {'int': 697} |
| `systemdPssKb` | {'int': 697} |
| `tmpfsDevShmKb` | {'int': 697} |
| `tmpfsOtherKb` | {'int': 697} |
| `tmpfsRunKb` | {'int': 697} |
| `tmpfsRunUserKb` | {'int': 697} |
| `tmpfsTailnetKb` | {'int': 697} |
| `tmpfsTotalUsedKb` | {'int': 697} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 697} |
| `boundedLogPssKb` | {'int': 697} |
| `boxNodeOtherPssKb` | {'int': 697} |
| `boxSystemPssKb` | {'int': 697} |
| `cookiePersistPssKb` | {'int': 697} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 697} |
| `desktopOtherPssKb` | {'int': 697} |
| `egressTunnelPssKb` | {'int': 697} |
| `execDaemonPrimaryPssKb` | {'int': 697} |
| `execDaemonWindowProcesses` | {'int': 697} |
| `execDaemonWindowPssKb` | {'int': 697} |
| `exitWatchPssKb` | {'int': 697} |
| `kind` | {'str': 697} |
| `memoryTuning` | {'bool': 697} |
| `memoryWatchPssKb` | {'int': 697} |
| `picomPssKb` | {'int': 697} |
| `playwrightServerPssKb` | {'int': 697} |
| `playwrightWorkerPssKb` | {'int': 697} |
| `sandHostPssKb` | {'int': 697} |
| `sessionSyncPssKb` | {'int': 697} |
| `storeFusePssKb` | {'int': 697} |
| `supervisorPssKb` | {'int': 697} |
| `systemdJournaldPssKb` | {'int': 697} |
| `systemdOtherPssKb` | {'int': 697} |
| `trustAnchorsPssKb` | {'int': 697} |
| `uaGovernorPssKb` | {'int': 697} |
| `unrecognizedNodeProcesses` | {'int': 697} |
| `unrecognizedNodePssKb` | {'int': 697} |
| `unrecognizedOtherPssKb` | {'int': 697} |
| `webBotAuthPssKb` | {'int': 697} |
| `websockifyPssKb` | {'int': 697} |
| `windowRouterPssKb` | {'int': 697} |
| `x11vncPssKb` | {'int': 697} |
| `xfcePanelPssKb` | {'int': 697} |
| `xfwm4PssKb` | {'int': 697} |
| `xvfbPssKb` | {'int': 697} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 144} |
| `kind` | {'str': 144} |
| `source` | {'str': 144} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=697 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
