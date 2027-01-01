# sandbox_telemetry_parse — 2027-01-01 14:48:11 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6320737 lines=9033
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4077 |
| `process_role_sample` | 4077 |
| `store_fuse_start` | 867 |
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
| `chromeBrowserPssKb` | {'int': 4077} |
| `chromeGpuPssKb` | {'int': 4077} |
| `chromeOtherPssKb` | {'int': 4077} |
| `chromeProcesses` | {'int': 4077} |
| `chromeProfiles` | {'int': 4077} |
| `chromeRendererMaxPssKb` | {'int': 4077} |
| `chromeRendererPssKb` | {'int': 4077} |
| `chromeRenderers` | {'int': 4077} |
| `chromeTabs` | {'int': 4077} |
| `chromeTabsProbedProfiles` | {'int': 4077} |
| `chromeUtilityPssKb` | {'int': 4077} |
| `desktopPssKb` | {'int': 4077} |
| `hostPssKb` | {'int': 4077} |
| `initMode` | {'str': 4077} |
| `kind` | {'str': 4077} |
| `memAvailableKb` | {'int': 4077} |
| `memTotalKb` | {'int': 4077} |
| `memoryTuning` | {'bool': 4077} |
| `otherPssKb` | {'int': 4077} |
| `processes` | {'int': 4077} |
| `pssFallbackProcesses` | {'int': 4077} |
| `pssShmemKb` | {'int': 4077} |
| `shmemKb` | {'int': 4077} |
| `systemdProcesses` | {'int': 4077} |
| `systemdPssKb` | {'int': 4077} |
| `tmpfsDevShmKb` | {'int': 4077} |
| `tmpfsOtherKb` | {'int': 4077} |
| `tmpfsRunKb` | {'int': 4077} |
| `tmpfsRunUserKb` | {'int': 4077} |
| `tmpfsTailnetKb` | {'int': 4077} |
| `tmpfsTotalUsedKb` | {'int': 4077} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4077} |
| `boundedLogPssKb` | {'int': 4077} |
| `boxNodeOtherPssKb` | {'int': 4077} |
| `boxSystemPssKb` | {'int': 4077} |
| `cookiePersistPssKb` | {'int': 4077} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4077} |
| `desktopOtherPssKb` | {'int': 4077} |
| `egressTunnelPssKb` | {'int': 4077} |
| `execDaemonPrimaryPssKb` | {'int': 4077} |
| `execDaemonWindowProcesses` | {'int': 4077} |
| `execDaemonWindowPssKb` | {'int': 4077} |
| `exitWatchPssKb` | {'int': 4077} |
| `kind` | {'str': 4077} |
| `memoryTuning` | {'bool': 4077} |
| `memoryWatchPssKb` | {'int': 4077} |
| `picomPssKb` | {'int': 4077} |
| `playwrightServerPssKb` | {'int': 4077} |
| `playwrightWorkerPssKb` | {'int': 4077} |
| `sandHostPssKb` | {'int': 4077} |
| `sessionSyncPssKb` | {'int': 4077} |
| `storeFusePssKb` | {'int': 4077} |
| `supervisorPssKb` | {'int': 4077} |
| `systemdJournaldPssKb` | {'int': 4077} |
| `systemdOtherPssKb` | {'int': 4077} |
| `trustAnchorsPssKb` | {'int': 4077} |
| `uaGovernorPssKb` | {'int': 4077} |
| `unrecognizedNodeProcesses` | {'int': 4077} |
| `unrecognizedNodePssKb` | {'int': 4077} |
| `unrecognizedOtherPssKb` | {'int': 4077} |
| `webBotAuthPssKb` | {'int': 4077} |
| `websockifyPssKb` | {'int': 4077} |
| `windowRouterPssKb` | {'int': 4077} |
| `x11vncPssKb` | {'int': 4077} |
| `xfcePanelPssKb` | {'int': 4077} |
| `xfwm4PssKb` | {'int': 4077} |
| `xvfbPssKb` | {'int': 4077} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 867} |
| `kind` | {'str': 867} |
| `source` | {'str': 867} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4077 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
