# sandbox_telemetry_parse — 2027-01-01 00:12:39 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5397089 lines=7698
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3482 |
| `process_role_sample` | 3482 |
| `store_fuse_start` | 722 |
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
| `chromeBrowserPssKb` | {'int': 3482} |
| `chromeGpuPssKb` | {'int': 3482} |
| `chromeOtherPssKb` | {'int': 3482} |
| `chromeProcesses` | {'int': 3482} |
| `chromeProfiles` | {'int': 3482} |
| `chromeRendererMaxPssKb` | {'int': 3482} |
| `chromeRendererPssKb` | {'int': 3482} |
| `chromeRenderers` | {'int': 3482} |
| `chromeTabs` | {'int': 3482} |
| `chromeTabsProbedProfiles` | {'int': 3482} |
| `chromeUtilityPssKb` | {'int': 3482} |
| `desktopPssKb` | {'int': 3482} |
| `hostPssKb` | {'int': 3482} |
| `initMode` | {'str': 3482} |
| `kind` | {'str': 3482} |
| `memAvailableKb` | {'int': 3482} |
| `memTotalKb` | {'int': 3482} |
| `memoryTuning` | {'bool': 3482} |
| `otherPssKb` | {'int': 3482} |
| `processes` | {'int': 3482} |
| `pssFallbackProcesses` | {'int': 3482} |
| `pssShmemKb` | {'int': 3482} |
| `shmemKb` | {'int': 3482} |
| `systemdProcesses` | {'int': 3482} |
| `systemdPssKb` | {'int': 3482} |
| `tmpfsDevShmKb` | {'int': 3482} |
| `tmpfsOtherKb` | {'int': 3482} |
| `tmpfsRunKb` | {'int': 3482} |
| `tmpfsRunUserKb` | {'int': 3482} |
| `tmpfsTailnetKb` | {'int': 3482} |
| `tmpfsTotalUsedKb` | {'int': 3482} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3482} |
| `boundedLogPssKb` | {'int': 3482} |
| `boxNodeOtherPssKb` | {'int': 3482} |
| `boxSystemPssKb` | {'int': 3482} |
| `cookiePersistPssKb` | {'int': 3482} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3482} |
| `desktopOtherPssKb` | {'int': 3482} |
| `egressTunnelPssKb` | {'int': 3482} |
| `execDaemonPrimaryPssKb` | {'int': 3482} |
| `execDaemonWindowProcesses` | {'int': 3482} |
| `execDaemonWindowPssKb` | {'int': 3482} |
| `exitWatchPssKb` | {'int': 3482} |
| `kind` | {'str': 3482} |
| `memoryTuning` | {'bool': 3482} |
| `memoryWatchPssKb` | {'int': 3482} |
| `picomPssKb` | {'int': 3482} |
| `playwrightServerPssKb` | {'int': 3482} |
| `playwrightWorkerPssKb` | {'int': 3482} |
| `sandHostPssKb` | {'int': 3482} |
| `sessionSyncPssKb` | {'int': 3482} |
| `storeFusePssKb` | {'int': 3482} |
| `supervisorPssKb` | {'int': 3482} |
| `systemdJournaldPssKb` | {'int': 3482} |
| `systemdOtherPssKb` | {'int': 3482} |
| `trustAnchorsPssKb` | {'int': 3482} |
| `uaGovernorPssKb` | {'int': 3482} |
| `unrecognizedNodeProcesses` | {'int': 3482} |
| `unrecognizedNodePssKb` | {'int': 3482} |
| `unrecognizedOtherPssKb` | {'int': 3482} |
| `webBotAuthPssKb` | {'int': 3482} |
| `websockifyPssKb` | {'int': 3482} |
| `windowRouterPssKb` | {'int': 3482} |
| `x11vncPssKb` | {'int': 3482} |
| `xfcePanelPssKb` | {'int': 3482} |
| `xfwm4PssKb` | {'int': 3482} |
| `xvfbPssKb` | {'int': 3482} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 722} |
| `kind` | {'str': 722} |
| `source` | {'str': 722} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3482 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
