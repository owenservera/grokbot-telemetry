# sandbox_telemetry_parse — 2026-12-29 13:32:01 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1557730 lines=2221
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1005 |
| `process_role_sample` | 1005 |
| `store_fuse_start` | 203 |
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
| `chromeBrowserPssKb` | {'int': 1005} |
| `chromeGpuPssKb` | {'int': 1005} |
| `chromeOtherPssKb` | {'int': 1005} |
| `chromeProcesses` | {'int': 1005} |
| `chromeProfiles` | {'int': 1005} |
| `chromeRendererMaxPssKb` | {'int': 1005} |
| `chromeRendererPssKb` | {'int': 1005} |
| `chromeRenderers` | {'int': 1005} |
| `chromeTabs` | {'int': 1005} |
| `chromeTabsProbedProfiles` | {'int': 1005} |
| `chromeUtilityPssKb` | {'int': 1005} |
| `desktopPssKb` | {'int': 1005} |
| `hostPssKb` | {'int': 1005} |
| `initMode` | {'str': 1005} |
| `kind` | {'str': 1005} |
| `memAvailableKb` | {'int': 1005} |
| `memTotalKb` | {'int': 1005} |
| `memoryTuning` | {'bool': 1005} |
| `otherPssKb` | {'int': 1005} |
| `processes` | {'int': 1005} |
| `pssFallbackProcesses` | {'int': 1005} |
| `pssShmemKb` | {'int': 1005} |
| `shmemKb` | {'int': 1005} |
| `systemdProcesses` | {'int': 1005} |
| `systemdPssKb` | {'int': 1005} |
| `tmpfsDevShmKb` | {'int': 1005} |
| `tmpfsOtherKb` | {'int': 1005} |
| `tmpfsRunKb` | {'int': 1005} |
| `tmpfsRunUserKb` | {'int': 1005} |
| `tmpfsTailnetKb` | {'int': 1005} |
| `tmpfsTotalUsedKb` | {'int': 1005} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1005} |
| `boundedLogPssKb` | {'int': 1005} |
| `boxNodeOtherPssKb` | {'int': 1005} |
| `boxSystemPssKb` | {'int': 1005} |
| `cookiePersistPssKb` | {'int': 1005} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1005} |
| `desktopOtherPssKb` | {'int': 1005} |
| `egressTunnelPssKb` | {'int': 1005} |
| `execDaemonPrimaryPssKb` | {'int': 1005} |
| `execDaemonWindowProcesses` | {'int': 1005} |
| `execDaemonWindowPssKb` | {'int': 1005} |
| `exitWatchPssKb` | {'int': 1005} |
| `kind` | {'str': 1005} |
| `memoryTuning` | {'bool': 1005} |
| `memoryWatchPssKb` | {'int': 1005} |
| `picomPssKb` | {'int': 1005} |
| `playwrightServerPssKb` | {'int': 1005} |
| `playwrightWorkerPssKb` | {'int': 1005} |
| `sandHostPssKb` | {'int': 1005} |
| `sessionSyncPssKb` | {'int': 1005} |
| `storeFusePssKb` | {'int': 1005} |
| `supervisorPssKb` | {'int': 1005} |
| `systemdJournaldPssKb` | {'int': 1005} |
| `systemdOtherPssKb` | {'int': 1005} |
| `trustAnchorsPssKb` | {'int': 1005} |
| `uaGovernorPssKb` | {'int': 1005} |
| `unrecognizedNodeProcesses` | {'int': 1005} |
| `unrecognizedNodePssKb` | {'int': 1005} |
| `unrecognizedOtherPssKb` | {'int': 1005} |
| `webBotAuthPssKb` | {'int': 1005} |
| `websockifyPssKb` | {'int': 1005} |
| `windowRouterPssKb` | {'int': 1005} |
| `x11vncPssKb` | {'int': 1005} |
| `xfcePanelPssKb` | {'int': 1005} |
| `xfwm4PssKb` | {'int': 1005} |
| `xvfbPssKb` | {'int': 1005} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 203} |
| `kind` | {'str': 203} |
| `source` | {'str': 203} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1005 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
