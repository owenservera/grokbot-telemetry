# sandbox_telemetry_parse — 2027-01-01 04:45:28 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5688891 lines=8119
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3670 |
| `process_role_sample` | 3670 |
| `store_fuse_start` | 767 |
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
| `chromeBrowserPssKb` | {'int': 3670} |
| `chromeGpuPssKb` | {'int': 3670} |
| `chromeOtherPssKb` | {'int': 3670} |
| `chromeProcesses` | {'int': 3670} |
| `chromeProfiles` | {'int': 3670} |
| `chromeRendererMaxPssKb` | {'int': 3670} |
| `chromeRendererPssKb` | {'int': 3670} |
| `chromeRenderers` | {'int': 3670} |
| `chromeTabs` | {'int': 3670} |
| `chromeTabsProbedProfiles` | {'int': 3670} |
| `chromeUtilityPssKb` | {'int': 3670} |
| `desktopPssKb` | {'int': 3670} |
| `hostPssKb` | {'int': 3670} |
| `initMode` | {'str': 3670} |
| `kind` | {'str': 3670} |
| `memAvailableKb` | {'int': 3670} |
| `memTotalKb` | {'int': 3670} |
| `memoryTuning` | {'bool': 3670} |
| `otherPssKb` | {'int': 3670} |
| `processes` | {'int': 3670} |
| `pssFallbackProcesses` | {'int': 3670} |
| `pssShmemKb` | {'int': 3670} |
| `shmemKb` | {'int': 3670} |
| `systemdProcesses` | {'int': 3670} |
| `systemdPssKb` | {'int': 3670} |
| `tmpfsDevShmKb` | {'int': 3670} |
| `tmpfsOtherKb` | {'int': 3670} |
| `tmpfsRunKb` | {'int': 3670} |
| `tmpfsRunUserKb` | {'int': 3670} |
| `tmpfsTailnetKb` | {'int': 3670} |
| `tmpfsTotalUsedKb` | {'int': 3670} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3670} |
| `boundedLogPssKb` | {'int': 3670} |
| `boxNodeOtherPssKb` | {'int': 3670} |
| `boxSystemPssKb` | {'int': 3670} |
| `cookiePersistPssKb` | {'int': 3670} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3670} |
| `desktopOtherPssKb` | {'int': 3670} |
| `egressTunnelPssKb` | {'int': 3670} |
| `execDaemonPrimaryPssKb` | {'int': 3670} |
| `execDaemonWindowProcesses` | {'int': 3670} |
| `execDaemonWindowPssKb` | {'int': 3670} |
| `exitWatchPssKb` | {'int': 3670} |
| `kind` | {'str': 3670} |
| `memoryTuning` | {'bool': 3670} |
| `memoryWatchPssKb` | {'int': 3670} |
| `picomPssKb` | {'int': 3670} |
| `playwrightServerPssKb` | {'int': 3670} |
| `playwrightWorkerPssKb` | {'int': 3670} |
| `sandHostPssKb` | {'int': 3670} |
| `sessionSyncPssKb` | {'int': 3670} |
| `storeFusePssKb` | {'int': 3670} |
| `supervisorPssKb` | {'int': 3670} |
| `systemdJournaldPssKb` | {'int': 3670} |
| `systemdOtherPssKb` | {'int': 3670} |
| `trustAnchorsPssKb` | {'int': 3670} |
| `uaGovernorPssKb` | {'int': 3670} |
| `unrecognizedNodeProcesses` | {'int': 3670} |
| `unrecognizedNodePssKb` | {'int': 3670} |
| `unrecognizedOtherPssKb` | {'int': 3670} |
| `webBotAuthPssKb` | {'int': 3670} |
| `websockifyPssKb` | {'int': 3670} |
| `windowRouterPssKb` | {'int': 3670} |
| `x11vncPssKb` | {'int': 3670} |
| `xfcePanelPssKb` | {'int': 3670} |
| `xfwm4PssKb` | {'int': 3670} |
| `xvfbPssKb` | {'int': 3670} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 767} |
| `kind` | {'str': 767} |
| `source` | {'str': 767} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3670 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
