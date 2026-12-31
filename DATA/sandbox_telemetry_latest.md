# sandbox_telemetry_parse — 2026-12-31 04:35:44 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4138953 lines=5890
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2671 |
| `process_role_sample` | 2671 |
| `store_fuse_start` | 536 |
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
| `chromeBrowserPssKb` | {'int': 2671} |
| `chromeGpuPssKb` | {'int': 2671} |
| `chromeOtherPssKb` | {'int': 2671} |
| `chromeProcesses` | {'int': 2671} |
| `chromeProfiles` | {'int': 2671} |
| `chromeRendererMaxPssKb` | {'int': 2671} |
| `chromeRendererPssKb` | {'int': 2671} |
| `chromeRenderers` | {'int': 2671} |
| `chromeTabs` | {'int': 2671} |
| `chromeTabsProbedProfiles` | {'int': 2671} |
| `chromeUtilityPssKb` | {'int': 2671} |
| `desktopPssKb` | {'int': 2671} |
| `hostPssKb` | {'int': 2671} |
| `initMode` | {'str': 2671} |
| `kind` | {'str': 2671} |
| `memAvailableKb` | {'int': 2671} |
| `memTotalKb` | {'int': 2671} |
| `memoryTuning` | {'bool': 2671} |
| `otherPssKb` | {'int': 2671} |
| `processes` | {'int': 2671} |
| `pssFallbackProcesses` | {'int': 2671} |
| `pssShmemKb` | {'int': 2671} |
| `shmemKb` | {'int': 2671} |
| `systemdProcesses` | {'int': 2671} |
| `systemdPssKb` | {'int': 2671} |
| `tmpfsDevShmKb` | {'int': 2671} |
| `tmpfsOtherKb` | {'int': 2671} |
| `tmpfsRunKb` | {'int': 2671} |
| `tmpfsRunUserKb` | {'int': 2671} |
| `tmpfsTailnetKb` | {'int': 2671} |
| `tmpfsTotalUsedKb` | {'int': 2671} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2671} |
| `boundedLogPssKb` | {'int': 2671} |
| `boxNodeOtherPssKb` | {'int': 2671} |
| `boxSystemPssKb` | {'int': 2671} |
| `cookiePersistPssKb` | {'int': 2671} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2671} |
| `desktopOtherPssKb` | {'int': 2671} |
| `egressTunnelPssKb` | {'int': 2671} |
| `execDaemonPrimaryPssKb` | {'int': 2671} |
| `execDaemonWindowProcesses` | {'int': 2671} |
| `execDaemonWindowPssKb` | {'int': 2671} |
| `exitWatchPssKb` | {'int': 2671} |
| `kind` | {'str': 2671} |
| `memoryTuning` | {'bool': 2671} |
| `memoryWatchPssKb` | {'int': 2671} |
| `picomPssKb` | {'int': 2671} |
| `playwrightServerPssKb` | {'int': 2671} |
| `playwrightWorkerPssKb` | {'int': 2671} |
| `sandHostPssKb` | {'int': 2671} |
| `sessionSyncPssKb` | {'int': 2671} |
| `storeFusePssKb` | {'int': 2671} |
| `supervisorPssKb` | {'int': 2671} |
| `systemdJournaldPssKb` | {'int': 2671} |
| `systemdOtherPssKb` | {'int': 2671} |
| `trustAnchorsPssKb` | {'int': 2671} |
| `uaGovernorPssKb` | {'int': 2671} |
| `unrecognizedNodeProcesses` | {'int': 2671} |
| `unrecognizedNodePssKb` | {'int': 2671} |
| `unrecognizedOtherPssKb` | {'int': 2671} |
| `webBotAuthPssKb` | {'int': 2671} |
| `websockifyPssKb` | {'int': 2671} |
| `windowRouterPssKb` | {'int': 2671} |
| `x11vncPssKb` | {'int': 2671} |
| `xfcePanelPssKb` | {'int': 2671} |
| `xfwm4PssKb` | {'int': 2671} |
| `xvfbPssKb` | {'int': 2671} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 536} |
| `kind` | {'str': 536} |
| `source` | {'str': 536} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2671 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
