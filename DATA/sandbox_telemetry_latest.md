# sandbox_telemetry_parse — 2027-01-01 00:24:53 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5415567 lines=7723
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3494 |
| `process_role_sample` | 3494 |
| `store_fuse_start` | 723 |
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
| `chromeBrowserPssKb` | {'int': 3494} |
| `chromeGpuPssKb` | {'int': 3494} |
| `chromeOtherPssKb` | {'int': 3494} |
| `chromeProcesses` | {'int': 3494} |
| `chromeProfiles` | {'int': 3494} |
| `chromeRendererMaxPssKb` | {'int': 3494} |
| `chromeRendererPssKb` | {'int': 3494} |
| `chromeRenderers` | {'int': 3494} |
| `chromeTabs` | {'int': 3494} |
| `chromeTabsProbedProfiles` | {'int': 3494} |
| `chromeUtilityPssKb` | {'int': 3494} |
| `desktopPssKb` | {'int': 3494} |
| `hostPssKb` | {'int': 3494} |
| `initMode` | {'str': 3494} |
| `kind` | {'str': 3494} |
| `memAvailableKb` | {'int': 3494} |
| `memTotalKb` | {'int': 3494} |
| `memoryTuning` | {'bool': 3494} |
| `otherPssKb` | {'int': 3494} |
| `processes` | {'int': 3494} |
| `pssFallbackProcesses` | {'int': 3494} |
| `pssShmemKb` | {'int': 3494} |
| `shmemKb` | {'int': 3494} |
| `systemdProcesses` | {'int': 3494} |
| `systemdPssKb` | {'int': 3494} |
| `tmpfsDevShmKb` | {'int': 3494} |
| `tmpfsOtherKb` | {'int': 3494} |
| `tmpfsRunKb` | {'int': 3494} |
| `tmpfsRunUserKb` | {'int': 3494} |
| `tmpfsTailnetKb` | {'int': 3494} |
| `tmpfsTotalUsedKb` | {'int': 3494} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3494} |
| `boundedLogPssKb` | {'int': 3494} |
| `boxNodeOtherPssKb` | {'int': 3494} |
| `boxSystemPssKb` | {'int': 3494} |
| `cookiePersistPssKb` | {'int': 3494} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3494} |
| `desktopOtherPssKb` | {'int': 3494} |
| `egressTunnelPssKb` | {'int': 3494} |
| `execDaemonPrimaryPssKb` | {'int': 3494} |
| `execDaemonWindowProcesses` | {'int': 3494} |
| `execDaemonWindowPssKb` | {'int': 3494} |
| `exitWatchPssKb` | {'int': 3494} |
| `kind` | {'str': 3494} |
| `memoryTuning` | {'bool': 3494} |
| `memoryWatchPssKb` | {'int': 3494} |
| `picomPssKb` | {'int': 3494} |
| `playwrightServerPssKb` | {'int': 3494} |
| `playwrightWorkerPssKb` | {'int': 3494} |
| `sandHostPssKb` | {'int': 3494} |
| `sessionSyncPssKb` | {'int': 3494} |
| `storeFusePssKb` | {'int': 3494} |
| `supervisorPssKb` | {'int': 3494} |
| `systemdJournaldPssKb` | {'int': 3494} |
| `systemdOtherPssKb` | {'int': 3494} |
| `trustAnchorsPssKb` | {'int': 3494} |
| `uaGovernorPssKb` | {'int': 3494} |
| `unrecognizedNodeProcesses` | {'int': 3494} |
| `unrecognizedNodePssKb` | {'int': 3494} |
| `unrecognizedOtherPssKb` | {'int': 3494} |
| `webBotAuthPssKb` | {'int': 3494} |
| `websockifyPssKb` | {'int': 3494} |
| `windowRouterPssKb` | {'int': 3494} |
| `x11vncPssKb` | {'int': 3494} |
| `xfcePanelPssKb` | {'int': 3494} |
| `xfwm4PssKb` | {'int': 3494} |
| `xvfbPssKb` | {'int': 3494} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 723} |
| `kind` | {'str': 723} |
| `source` | {'str': 723} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3494 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
