# sandbox_telemetry_parse — 2027-01-01 03:27:07 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5603503 lines=7996
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3615 |
| `process_role_sample` | 3615 |
| `store_fuse_start` | 754 |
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
| `chromeBrowserPssKb` | {'int': 3615} |
| `chromeGpuPssKb` | {'int': 3615} |
| `chromeOtherPssKb` | {'int': 3615} |
| `chromeProcesses` | {'int': 3615} |
| `chromeProfiles` | {'int': 3615} |
| `chromeRendererMaxPssKb` | {'int': 3615} |
| `chromeRendererPssKb` | {'int': 3615} |
| `chromeRenderers` | {'int': 3615} |
| `chromeTabs` | {'int': 3615} |
| `chromeTabsProbedProfiles` | {'int': 3615} |
| `chromeUtilityPssKb` | {'int': 3615} |
| `desktopPssKb` | {'int': 3615} |
| `hostPssKb` | {'int': 3615} |
| `initMode` | {'str': 3615} |
| `kind` | {'str': 3615} |
| `memAvailableKb` | {'int': 3615} |
| `memTotalKb` | {'int': 3615} |
| `memoryTuning` | {'bool': 3615} |
| `otherPssKb` | {'int': 3615} |
| `processes` | {'int': 3615} |
| `pssFallbackProcesses` | {'int': 3615} |
| `pssShmemKb` | {'int': 3615} |
| `shmemKb` | {'int': 3615} |
| `systemdProcesses` | {'int': 3615} |
| `systemdPssKb` | {'int': 3615} |
| `tmpfsDevShmKb` | {'int': 3615} |
| `tmpfsOtherKb` | {'int': 3615} |
| `tmpfsRunKb` | {'int': 3615} |
| `tmpfsRunUserKb` | {'int': 3615} |
| `tmpfsTailnetKb` | {'int': 3615} |
| `tmpfsTotalUsedKb` | {'int': 3615} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3615} |
| `boundedLogPssKb` | {'int': 3615} |
| `boxNodeOtherPssKb` | {'int': 3615} |
| `boxSystemPssKb` | {'int': 3615} |
| `cookiePersistPssKb` | {'int': 3615} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3615} |
| `desktopOtherPssKb` | {'int': 3615} |
| `egressTunnelPssKb` | {'int': 3615} |
| `execDaemonPrimaryPssKb` | {'int': 3615} |
| `execDaemonWindowProcesses` | {'int': 3615} |
| `execDaemonWindowPssKb` | {'int': 3615} |
| `exitWatchPssKb` | {'int': 3615} |
| `kind` | {'str': 3615} |
| `memoryTuning` | {'bool': 3615} |
| `memoryWatchPssKb` | {'int': 3615} |
| `picomPssKb` | {'int': 3615} |
| `playwrightServerPssKb` | {'int': 3615} |
| `playwrightWorkerPssKb` | {'int': 3615} |
| `sandHostPssKb` | {'int': 3615} |
| `sessionSyncPssKb` | {'int': 3615} |
| `storeFusePssKb` | {'int': 3615} |
| `supervisorPssKb` | {'int': 3615} |
| `systemdJournaldPssKb` | {'int': 3615} |
| `systemdOtherPssKb` | {'int': 3615} |
| `trustAnchorsPssKb` | {'int': 3615} |
| `uaGovernorPssKb` | {'int': 3615} |
| `unrecognizedNodeProcesses` | {'int': 3615} |
| `unrecognizedNodePssKb` | {'int': 3615} |
| `unrecognizedOtherPssKb` | {'int': 3615} |
| `webBotAuthPssKb` | {'int': 3615} |
| `websockifyPssKb` | {'int': 3615} |
| `windowRouterPssKb` | {'int': 3615} |
| `x11vncPssKb` | {'int': 3615} |
| `xfcePanelPssKb` | {'int': 3615} |
| `xfwm4PssKb` | {'int': 3615} |
| `xvfbPssKb` | {'int': 3615} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 754} |
| `kind` | {'str': 754} |
| `source` | {'str': 754} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3615 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
