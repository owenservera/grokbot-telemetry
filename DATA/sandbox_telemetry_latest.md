# sandbox_telemetry_parse — 2027-01-01 22:49:34 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6841768 lines=9779
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4413 |
| `process_role_sample` | 4413 |
| `store_fuse_start` | 941 |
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
| `chromeBrowserPssKb` | {'int': 4413} |
| `chromeGpuPssKb` | {'int': 4413} |
| `chromeOtherPssKb` | {'int': 4413} |
| `chromeProcesses` | {'int': 4413} |
| `chromeProfiles` | {'int': 4413} |
| `chromeRendererMaxPssKb` | {'int': 4413} |
| `chromeRendererPssKb` | {'int': 4413} |
| `chromeRenderers` | {'int': 4413} |
| `chromeTabs` | {'int': 4413} |
| `chromeTabsProbedProfiles` | {'int': 4413} |
| `chromeUtilityPssKb` | {'int': 4413} |
| `desktopPssKb` | {'int': 4413} |
| `hostPssKb` | {'int': 4413} |
| `initMode` | {'str': 4413} |
| `kind` | {'str': 4413} |
| `memAvailableKb` | {'int': 4413} |
| `memTotalKb` | {'int': 4413} |
| `memoryTuning` | {'bool': 4413} |
| `otherPssKb` | {'int': 4413} |
| `processes` | {'int': 4413} |
| `pssFallbackProcesses` | {'int': 4413} |
| `pssShmemKb` | {'int': 4413} |
| `shmemKb` | {'int': 4413} |
| `systemdProcesses` | {'int': 4413} |
| `systemdPssKb` | {'int': 4413} |
| `tmpfsDevShmKb` | {'int': 4413} |
| `tmpfsOtherKb` | {'int': 4413} |
| `tmpfsRunKb` | {'int': 4413} |
| `tmpfsRunUserKb` | {'int': 4413} |
| `tmpfsTailnetKb` | {'int': 4413} |
| `tmpfsTotalUsedKb` | {'int': 4413} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4413} |
| `boundedLogPssKb` | {'int': 4413} |
| `boxNodeOtherPssKb` | {'int': 4413} |
| `boxSystemPssKb` | {'int': 4413} |
| `cookiePersistPssKb` | {'int': 4413} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4413} |
| `desktopOtherPssKb` | {'int': 4413} |
| `egressTunnelPssKb` | {'int': 4413} |
| `execDaemonPrimaryPssKb` | {'int': 4413} |
| `execDaemonWindowProcesses` | {'int': 4413} |
| `execDaemonWindowPssKb` | {'int': 4413} |
| `exitWatchPssKb` | {'int': 4413} |
| `kind` | {'str': 4413} |
| `memoryTuning` | {'bool': 4413} |
| `memoryWatchPssKb` | {'int': 4413} |
| `picomPssKb` | {'int': 4413} |
| `playwrightServerPssKb` | {'int': 4413} |
| `playwrightWorkerPssKb` | {'int': 4413} |
| `sandHostPssKb` | {'int': 4413} |
| `sessionSyncPssKb` | {'int': 4413} |
| `storeFusePssKb` | {'int': 4413} |
| `supervisorPssKb` | {'int': 4413} |
| `systemdJournaldPssKb` | {'int': 4413} |
| `systemdOtherPssKb` | {'int': 4413} |
| `trustAnchorsPssKb` | {'int': 4413} |
| `uaGovernorPssKb` | {'int': 4413} |
| `unrecognizedNodeProcesses` | {'int': 4413} |
| `unrecognizedNodePssKb` | {'int': 4413} |
| `unrecognizedOtherPssKb` | {'int': 4413} |
| `webBotAuthPssKb` | {'int': 4413} |
| `websockifyPssKb` | {'int': 4413} |
| `windowRouterPssKb` | {'int': 4413} |
| `x11vncPssKb` | {'int': 4413} |
| `xfcePanelPssKb` | {'int': 4413} |
| `xfwm4PssKb` | {'int': 4413} |
| `xvfbPssKb` | {'int': 4413} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 941} |
| `kind` | {'str': 941} |
| `source` | {'str': 941} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4413 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
