# sandbox_telemetry_parse — 2026-12-29 06:59:42 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1130331 lines=1614
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 729 |
| `process_role_sample` | 729 |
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
| `chromeBrowserPssKb` | {'int': 729} |
| `chromeGpuPssKb` | {'int': 729} |
| `chromeOtherPssKb` | {'int': 729} |
| `chromeProcesses` | {'int': 729} |
| `chromeProfiles` | {'int': 729} |
| `chromeRendererMaxPssKb` | {'int': 729} |
| `chromeRendererPssKb` | {'int': 729} |
| `chromeRenderers` | {'int': 729} |
| `chromeTabs` | {'int': 729} |
| `chromeTabsProbedProfiles` | {'int': 729} |
| `chromeUtilityPssKb` | {'int': 729} |
| `desktopPssKb` | {'int': 729} |
| `hostPssKb` | {'int': 729} |
| `initMode` | {'str': 729} |
| `kind` | {'str': 729} |
| `memAvailableKb` | {'int': 729} |
| `memTotalKb` | {'int': 729} |
| `memoryTuning` | {'bool': 729} |
| `otherPssKb` | {'int': 729} |
| `processes` | {'int': 729} |
| `pssFallbackProcesses` | {'int': 729} |
| `pssShmemKb` | {'int': 729} |
| `shmemKb` | {'int': 729} |
| `systemdProcesses` | {'int': 729} |
| `systemdPssKb` | {'int': 729} |
| `tmpfsDevShmKb` | {'int': 729} |
| `tmpfsOtherKb` | {'int': 729} |
| `tmpfsRunKb` | {'int': 729} |
| `tmpfsRunUserKb` | {'int': 729} |
| `tmpfsTailnetKb` | {'int': 729} |
| `tmpfsTotalUsedKb` | {'int': 729} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 729} |
| `boundedLogPssKb` | {'int': 729} |
| `boxNodeOtherPssKb` | {'int': 729} |
| `boxSystemPssKb` | {'int': 729} |
| `cookiePersistPssKb` | {'int': 729} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 729} |
| `desktopOtherPssKb` | {'int': 729} |
| `egressTunnelPssKb` | {'int': 729} |
| `execDaemonPrimaryPssKb` | {'int': 729} |
| `execDaemonWindowProcesses` | {'int': 729} |
| `execDaemonWindowPssKb` | {'int': 729} |
| `exitWatchPssKb` | {'int': 729} |
| `kind` | {'str': 729} |
| `memoryTuning` | {'bool': 729} |
| `memoryWatchPssKb` | {'int': 729} |
| `picomPssKb` | {'int': 729} |
| `playwrightServerPssKb` | {'int': 729} |
| `playwrightWorkerPssKb` | {'int': 729} |
| `sandHostPssKb` | {'int': 729} |
| `sessionSyncPssKb` | {'int': 729} |
| `storeFusePssKb` | {'int': 729} |
| `supervisorPssKb` | {'int': 729} |
| `systemdJournaldPssKb` | {'int': 729} |
| `systemdOtherPssKb` | {'int': 729} |
| `trustAnchorsPssKb` | {'int': 729} |
| `uaGovernorPssKb` | {'int': 729} |
| `unrecognizedNodeProcesses` | {'int': 729} |
| `unrecognizedNodePssKb` | {'int': 729} |
| `unrecognizedOtherPssKb` | {'int': 729} |
| `webBotAuthPssKb` | {'int': 729} |
| `websockifyPssKb` | {'int': 729} |
| `windowRouterPssKb` | {'int': 729} |
| `x11vncPssKb` | {'int': 729} |
| `xfcePanelPssKb` | {'int': 729} |
| `xfwm4PssKb` | {'int': 729} |
| `xvfbPssKb` | {'int': 729} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 148} |
| `kind` | {'str': 148} |
| `source` | {'str': 148} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=729 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
