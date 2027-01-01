# sandbox_telemetry_parse — 2027-01-01 17:39:45 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6520547 lines=9316
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4206 |
| `process_role_sample` | 4206 |
| `store_fuse_start` | 892 |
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
| `chromeBrowserPssKb` | {'int': 4206} |
| `chromeGpuPssKb` | {'int': 4206} |
| `chromeOtherPssKb` | {'int': 4206} |
| `chromeProcesses` | {'int': 4206} |
| `chromeProfiles` | {'int': 4206} |
| `chromeRendererMaxPssKb` | {'int': 4206} |
| `chromeRendererPssKb` | {'int': 4206} |
| `chromeRenderers` | {'int': 4206} |
| `chromeTabs` | {'int': 4206} |
| `chromeTabsProbedProfiles` | {'int': 4206} |
| `chromeUtilityPssKb` | {'int': 4206} |
| `desktopPssKb` | {'int': 4206} |
| `hostPssKb` | {'int': 4206} |
| `initMode` | {'str': 4206} |
| `kind` | {'str': 4206} |
| `memAvailableKb` | {'int': 4206} |
| `memTotalKb` | {'int': 4206} |
| `memoryTuning` | {'bool': 4206} |
| `otherPssKb` | {'int': 4206} |
| `processes` | {'int': 4206} |
| `pssFallbackProcesses` | {'int': 4206} |
| `pssShmemKb` | {'int': 4206} |
| `shmemKb` | {'int': 4206} |
| `systemdProcesses` | {'int': 4206} |
| `systemdPssKb` | {'int': 4206} |
| `tmpfsDevShmKb` | {'int': 4206} |
| `tmpfsOtherKb` | {'int': 4206} |
| `tmpfsRunKb` | {'int': 4206} |
| `tmpfsRunUserKb` | {'int': 4206} |
| `tmpfsTailnetKb` | {'int': 4206} |
| `tmpfsTotalUsedKb` | {'int': 4206} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4206} |
| `boundedLogPssKb` | {'int': 4206} |
| `boxNodeOtherPssKb` | {'int': 4206} |
| `boxSystemPssKb` | {'int': 4206} |
| `cookiePersistPssKb` | {'int': 4206} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4206} |
| `desktopOtherPssKb` | {'int': 4206} |
| `egressTunnelPssKb` | {'int': 4206} |
| `execDaemonPrimaryPssKb` | {'int': 4206} |
| `execDaemonWindowProcesses` | {'int': 4206} |
| `execDaemonWindowPssKb` | {'int': 4206} |
| `exitWatchPssKb` | {'int': 4206} |
| `kind` | {'str': 4206} |
| `memoryTuning` | {'bool': 4206} |
| `memoryWatchPssKb` | {'int': 4206} |
| `picomPssKb` | {'int': 4206} |
| `playwrightServerPssKb` | {'int': 4206} |
| `playwrightWorkerPssKb` | {'int': 4206} |
| `sandHostPssKb` | {'int': 4206} |
| `sessionSyncPssKb` | {'int': 4206} |
| `storeFusePssKb` | {'int': 4206} |
| `supervisorPssKb` | {'int': 4206} |
| `systemdJournaldPssKb` | {'int': 4206} |
| `systemdOtherPssKb` | {'int': 4206} |
| `trustAnchorsPssKb` | {'int': 4206} |
| `uaGovernorPssKb` | {'int': 4206} |
| `unrecognizedNodeProcesses` | {'int': 4206} |
| `unrecognizedNodePssKb` | {'int': 4206} |
| `unrecognizedOtherPssKb` | {'int': 4206} |
| `webBotAuthPssKb` | {'int': 4206} |
| `websockifyPssKb` | {'int': 4206} |
| `windowRouterPssKb` | {'int': 4206} |
| `x11vncPssKb` | {'int': 4206} |
| `xfcePanelPssKb` | {'int': 4206} |
| `xfwm4PssKb` | {'int': 4206} |
| `xvfbPssKb` | {'int': 4206} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 892} |
| `kind` | {'str': 892} |
| `source` | {'str': 892} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4206 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
