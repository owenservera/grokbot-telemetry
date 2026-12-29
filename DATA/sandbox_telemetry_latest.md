# sandbox_telemetry_parse — 2026-12-29 05:27:40 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1029662 lines=1471
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 664 |
| `process_role_sample` | 664 |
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
| `chromeBrowserPssKb` | {'int': 664} |
| `chromeGpuPssKb` | {'int': 664} |
| `chromeOtherPssKb` | {'int': 664} |
| `chromeProcesses` | {'int': 664} |
| `chromeProfiles` | {'int': 664} |
| `chromeRendererMaxPssKb` | {'int': 664} |
| `chromeRendererPssKb` | {'int': 664} |
| `chromeRenderers` | {'int': 664} |
| `chromeTabs` | {'int': 664} |
| `chromeTabsProbedProfiles` | {'int': 664} |
| `chromeUtilityPssKb` | {'int': 664} |
| `desktopPssKb` | {'int': 664} |
| `hostPssKb` | {'int': 664} |
| `initMode` | {'str': 664} |
| `kind` | {'str': 664} |
| `memAvailableKb` | {'int': 664} |
| `memTotalKb` | {'int': 664} |
| `memoryTuning` | {'bool': 664} |
| `otherPssKb` | {'int': 664} |
| `processes` | {'int': 664} |
| `pssFallbackProcesses` | {'int': 664} |
| `pssShmemKb` | {'int': 664} |
| `shmemKb` | {'int': 664} |
| `systemdProcesses` | {'int': 664} |
| `systemdPssKb` | {'int': 664} |
| `tmpfsDevShmKb` | {'int': 664} |
| `tmpfsOtherKb` | {'int': 664} |
| `tmpfsRunKb` | {'int': 664} |
| `tmpfsRunUserKb` | {'int': 664} |
| `tmpfsTailnetKb` | {'int': 664} |
| `tmpfsTotalUsedKb` | {'int': 664} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 664} |
| `boundedLogPssKb` | {'int': 664} |
| `boxNodeOtherPssKb` | {'int': 664} |
| `boxSystemPssKb` | {'int': 664} |
| `cookiePersistPssKb` | {'int': 664} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 664} |
| `desktopOtherPssKb` | {'int': 664} |
| `egressTunnelPssKb` | {'int': 664} |
| `execDaemonPrimaryPssKb` | {'int': 664} |
| `execDaemonWindowProcesses` | {'int': 664} |
| `execDaemonWindowPssKb` | {'int': 664} |
| `exitWatchPssKb` | {'int': 664} |
| `kind` | {'str': 664} |
| `memoryTuning` | {'bool': 664} |
| `memoryWatchPssKb` | {'int': 664} |
| `picomPssKb` | {'int': 664} |
| `playwrightServerPssKb` | {'int': 664} |
| `playwrightWorkerPssKb` | {'int': 664} |
| `sandHostPssKb` | {'int': 664} |
| `sessionSyncPssKb` | {'int': 664} |
| `storeFusePssKb` | {'int': 664} |
| `supervisorPssKb` | {'int': 664} |
| `systemdJournaldPssKb` | {'int': 664} |
| `systemdOtherPssKb` | {'int': 664} |
| `trustAnchorsPssKb` | {'int': 664} |
| `uaGovernorPssKb` | {'int': 664} |
| `unrecognizedNodeProcesses` | {'int': 664} |
| `unrecognizedNodePssKb` | {'int': 664} |
| `unrecognizedOtherPssKb` | {'int': 664} |
| `webBotAuthPssKb` | {'int': 664} |
| `websockifyPssKb` | {'int': 664} |
| `windowRouterPssKb` | {'int': 664} |
| `x11vncPssKb` | {'int': 664} |
| `xfcePanelPssKb` | {'int': 664} |
| `xfwm4PssKb` | {'int': 664} |
| `xvfbPssKb` | {'int': 664} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 135} |
| `kind` | {'str': 135} |
| `source` | {'str': 135} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=664 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
