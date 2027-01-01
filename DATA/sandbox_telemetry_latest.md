# sandbox_telemetry_parse — 2027-01-01 02:10:10 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5516532 lines=7870
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3559 |
| `process_role_sample` | 3559 |
| `store_fuse_start` | 740 |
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
| `chromeBrowserPssKb` | {'int': 3559} |
| `chromeGpuPssKb` | {'int': 3559} |
| `chromeOtherPssKb` | {'int': 3559} |
| `chromeProcesses` | {'int': 3559} |
| `chromeProfiles` | {'int': 3559} |
| `chromeRendererMaxPssKb` | {'int': 3559} |
| `chromeRendererPssKb` | {'int': 3559} |
| `chromeRenderers` | {'int': 3559} |
| `chromeTabs` | {'int': 3559} |
| `chromeTabsProbedProfiles` | {'int': 3559} |
| `chromeUtilityPssKb` | {'int': 3559} |
| `desktopPssKb` | {'int': 3559} |
| `hostPssKb` | {'int': 3559} |
| `initMode` | {'str': 3559} |
| `kind` | {'str': 3559} |
| `memAvailableKb` | {'int': 3559} |
| `memTotalKb` | {'int': 3559} |
| `memoryTuning` | {'bool': 3559} |
| `otherPssKb` | {'int': 3559} |
| `processes` | {'int': 3559} |
| `pssFallbackProcesses` | {'int': 3559} |
| `pssShmemKb` | {'int': 3559} |
| `shmemKb` | {'int': 3559} |
| `systemdProcesses` | {'int': 3559} |
| `systemdPssKb` | {'int': 3559} |
| `tmpfsDevShmKb` | {'int': 3559} |
| `tmpfsOtherKb` | {'int': 3559} |
| `tmpfsRunKb` | {'int': 3559} |
| `tmpfsRunUserKb` | {'int': 3559} |
| `tmpfsTailnetKb` | {'int': 3559} |
| `tmpfsTotalUsedKb` | {'int': 3559} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3559} |
| `boundedLogPssKb` | {'int': 3559} |
| `boxNodeOtherPssKb` | {'int': 3559} |
| `boxSystemPssKb` | {'int': 3559} |
| `cookiePersistPssKb` | {'int': 3559} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3559} |
| `desktopOtherPssKb` | {'int': 3559} |
| `egressTunnelPssKb` | {'int': 3559} |
| `execDaemonPrimaryPssKb` | {'int': 3559} |
| `execDaemonWindowProcesses` | {'int': 3559} |
| `execDaemonWindowPssKb` | {'int': 3559} |
| `exitWatchPssKb` | {'int': 3559} |
| `kind` | {'str': 3559} |
| `memoryTuning` | {'bool': 3559} |
| `memoryWatchPssKb` | {'int': 3559} |
| `picomPssKb` | {'int': 3559} |
| `playwrightServerPssKb` | {'int': 3559} |
| `playwrightWorkerPssKb` | {'int': 3559} |
| `sandHostPssKb` | {'int': 3559} |
| `sessionSyncPssKb` | {'int': 3559} |
| `storeFusePssKb` | {'int': 3559} |
| `supervisorPssKb` | {'int': 3559} |
| `systemdJournaldPssKb` | {'int': 3559} |
| `systemdOtherPssKb` | {'int': 3559} |
| `trustAnchorsPssKb` | {'int': 3559} |
| `uaGovernorPssKb` | {'int': 3559} |
| `unrecognizedNodeProcesses` | {'int': 3559} |
| `unrecognizedNodePssKb` | {'int': 3559} |
| `unrecognizedOtherPssKb` | {'int': 3559} |
| `webBotAuthPssKb` | {'int': 3559} |
| `websockifyPssKb` | {'int': 3559} |
| `windowRouterPssKb` | {'int': 3559} |
| `x11vncPssKb` | {'int': 3559} |
| `xfcePanelPssKb` | {'int': 3559} |
| `xfwm4PssKb` | {'int': 3559} |
| `xvfbPssKb` | {'int': 3559} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 740} |
| `kind` | {'str': 740} |
| `source` | {'str': 740} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3559 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
