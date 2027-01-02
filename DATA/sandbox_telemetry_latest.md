# sandbox_telemetry_parse — 2027-01-02 05:31:31 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7281712 lines=10403
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4697 |
| `process_role_sample` | 4697 |
| `store_fuse_start` | 997 |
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
| `chromeBrowserPssKb` | {'int': 4697} |
| `chromeGpuPssKb` | {'int': 4697} |
| `chromeOtherPssKb` | {'int': 4697} |
| `chromeProcesses` | {'int': 4697} |
| `chromeProfiles` | {'int': 4697} |
| `chromeRendererMaxPssKb` | {'int': 4697} |
| `chromeRendererPssKb` | {'int': 4697} |
| `chromeRenderers` | {'int': 4697} |
| `chromeTabs` | {'int': 4697} |
| `chromeTabsProbedProfiles` | {'int': 4697} |
| `chromeUtilityPssKb` | {'int': 4697} |
| `desktopPssKb` | {'int': 4697} |
| `hostPssKb` | {'int': 4697} |
| `initMode` | {'str': 4697} |
| `kind` | {'str': 4697} |
| `memAvailableKb` | {'int': 4697} |
| `memTotalKb` | {'int': 4697} |
| `memoryTuning` | {'bool': 4697} |
| `otherPssKb` | {'int': 4697} |
| `processes` | {'int': 4697} |
| `pssFallbackProcesses` | {'int': 4697} |
| `pssShmemKb` | {'int': 4697} |
| `shmemKb` | {'int': 4697} |
| `systemdProcesses` | {'int': 4697} |
| `systemdPssKb` | {'int': 4697} |
| `tmpfsDevShmKb` | {'int': 4697} |
| `tmpfsOtherKb` | {'int': 4697} |
| `tmpfsRunKb` | {'int': 4697} |
| `tmpfsRunUserKb` | {'int': 4697} |
| `tmpfsTailnetKb` | {'int': 4697} |
| `tmpfsTotalUsedKb` | {'int': 4697} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4697} |
| `boundedLogPssKb` | {'int': 4697} |
| `boxNodeOtherPssKb` | {'int': 4697} |
| `boxSystemPssKb` | {'int': 4697} |
| `cookiePersistPssKb` | {'int': 4697} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4697} |
| `desktopOtherPssKb` | {'int': 4697} |
| `egressTunnelPssKb` | {'int': 4697} |
| `execDaemonPrimaryPssKb` | {'int': 4697} |
| `execDaemonWindowProcesses` | {'int': 4697} |
| `execDaemonWindowPssKb` | {'int': 4697} |
| `exitWatchPssKb` | {'int': 4697} |
| `kind` | {'str': 4697} |
| `memoryTuning` | {'bool': 4697} |
| `memoryWatchPssKb` | {'int': 4697} |
| `picomPssKb` | {'int': 4697} |
| `playwrightServerPssKb` | {'int': 4697} |
| `playwrightWorkerPssKb` | {'int': 4697} |
| `sandHostPssKb` | {'int': 4697} |
| `sessionSyncPssKb` | {'int': 4697} |
| `storeFusePssKb` | {'int': 4697} |
| `supervisorPssKb` | {'int': 4697} |
| `systemdJournaldPssKb` | {'int': 4697} |
| `systemdOtherPssKb` | {'int': 4697} |
| `trustAnchorsPssKb` | {'int': 4697} |
| `uaGovernorPssKb` | {'int': 4697} |
| `unrecognizedNodeProcesses` | {'int': 4697} |
| `unrecognizedNodePssKb` | {'int': 4697} |
| `unrecognizedOtherPssKb` | {'int': 4697} |
| `webBotAuthPssKb` | {'int': 4697} |
| `websockifyPssKb` | {'int': 4697} |
| `windowRouterPssKb` | {'int': 4697} |
| `x11vncPssKb` | {'int': 4697} |
| `xfcePanelPssKb` | {'int': 4697} |
| `xfwm4PssKb` | {'int': 4697} |
| `xvfbPssKb` | {'int': 4697} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 997} |
| `kind` | {'str': 997} |
| `source` | {'str': 997} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4697 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
