# sandbox_telemetry_parse — 2027-01-01 20:51:20 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6711683 lines=9595
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4329 |
| `process_role_sample` | 4329 |
| `store_fuse_start` | 925 |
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
| `chromeBrowserPssKb` | {'int': 4329} |
| `chromeGpuPssKb` | {'int': 4329} |
| `chromeOtherPssKb` | {'int': 4329} |
| `chromeProcesses` | {'int': 4329} |
| `chromeProfiles` | {'int': 4329} |
| `chromeRendererMaxPssKb` | {'int': 4329} |
| `chromeRendererPssKb` | {'int': 4329} |
| `chromeRenderers` | {'int': 4329} |
| `chromeTabs` | {'int': 4329} |
| `chromeTabsProbedProfiles` | {'int': 4329} |
| `chromeUtilityPssKb` | {'int': 4329} |
| `desktopPssKb` | {'int': 4329} |
| `hostPssKb` | {'int': 4329} |
| `initMode` | {'str': 4329} |
| `kind` | {'str': 4329} |
| `memAvailableKb` | {'int': 4329} |
| `memTotalKb` | {'int': 4329} |
| `memoryTuning` | {'bool': 4329} |
| `otherPssKb` | {'int': 4329} |
| `processes` | {'int': 4329} |
| `pssFallbackProcesses` | {'int': 4329} |
| `pssShmemKb` | {'int': 4329} |
| `shmemKb` | {'int': 4329} |
| `systemdProcesses` | {'int': 4329} |
| `systemdPssKb` | {'int': 4329} |
| `tmpfsDevShmKb` | {'int': 4329} |
| `tmpfsOtherKb` | {'int': 4329} |
| `tmpfsRunKb` | {'int': 4329} |
| `tmpfsRunUserKb` | {'int': 4329} |
| `tmpfsTailnetKb` | {'int': 4329} |
| `tmpfsTotalUsedKb` | {'int': 4329} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4329} |
| `boundedLogPssKb` | {'int': 4329} |
| `boxNodeOtherPssKb` | {'int': 4329} |
| `boxSystemPssKb` | {'int': 4329} |
| `cookiePersistPssKb` | {'int': 4329} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4329} |
| `desktopOtherPssKb` | {'int': 4329} |
| `egressTunnelPssKb` | {'int': 4329} |
| `execDaemonPrimaryPssKb` | {'int': 4329} |
| `execDaemonWindowProcesses` | {'int': 4329} |
| `execDaemonWindowPssKb` | {'int': 4329} |
| `exitWatchPssKb` | {'int': 4329} |
| `kind` | {'str': 4329} |
| `memoryTuning` | {'bool': 4329} |
| `memoryWatchPssKb` | {'int': 4329} |
| `picomPssKb` | {'int': 4329} |
| `playwrightServerPssKb` | {'int': 4329} |
| `playwrightWorkerPssKb` | {'int': 4329} |
| `sandHostPssKb` | {'int': 4329} |
| `sessionSyncPssKb` | {'int': 4329} |
| `storeFusePssKb` | {'int': 4329} |
| `supervisorPssKb` | {'int': 4329} |
| `systemdJournaldPssKb` | {'int': 4329} |
| `systemdOtherPssKb` | {'int': 4329} |
| `trustAnchorsPssKb` | {'int': 4329} |
| `uaGovernorPssKb` | {'int': 4329} |
| `unrecognizedNodeProcesses` | {'int': 4329} |
| `unrecognizedNodePssKb` | {'int': 4329} |
| `unrecognizedOtherPssKb` | {'int': 4329} |
| `webBotAuthPssKb` | {'int': 4329} |
| `websockifyPssKb` | {'int': 4329} |
| `windowRouterPssKb` | {'int': 4329} |
| `x11vncPssKb` | {'int': 4329} |
| `xfcePanelPssKb` | {'int': 4329} |
| `xfwm4PssKb` | {'int': 4329} |
| `xvfbPssKb` | {'int': 4329} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 925} |
| `kind` | {'str': 925} |
| `source` | {'str': 925} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4329 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
