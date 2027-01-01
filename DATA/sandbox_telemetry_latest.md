# sandbox_telemetry_parse — 2027-01-01 18:24:34 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6564234 lines=9382
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4234 |
| `process_role_sample` | 4234 |
| `store_fuse_start` | 902 |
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
| `chromeBrowserPssKb` | {'int': 4234} |
| `chromeGpuPssKb` | {'int': 4234} |
| `chromeOtherPssKb` | {'int': 4234} |
| `chromeProcesses` | {'int': 4234} |
| `chromeProfiles` | {'int': 4234} |
| `chromeRendererMaxPssKb` | {'int': 4234} |
| `chromeRendererPssKb` | {'int': 4234} |
| `chromeRenderers` | {'int': 4234} |
| `chromeTabs` | {'int': 4234} |
| `chromeTabsProbedProfiles` | {'int': 4234} |
| `chromeUtilityPssKb` | {'int': 4234} |
| `desktopPssKb` | {'int': 4234} |
| `hostPssKb` | {'int': 4234} |
| `initMode` | {'str': 4234} |
| `kind` | {'str': 4234} |
| `memAvailableKb` | {'int': 4234} |
| `memTotalKb` | {'int': 4234} |
| `memoryTuning` | {'bool': 4234} |
| `otherPssKb` | {'int': 4234} |
| `processes` | {'int': 4234} |
| `pssFallbackProcesses` | {'int': 4234} |
| `pssShmemKb` | {'int': 4234} |
| `shmemKb` | {'int': 4234} |
| `systemdProcesses` | {'int': 4234} |
| `systemdPssKb` | {'int': 4234} |
| `tmpfsDevShmKb` | {'int': 4234} |
| `tmpfsOtherKb` | {'int': 4234} |
| `tmpfsRunKb` | {'int': 4234} |
| `tmpfsRunUserKb` | {'int': 4234} |
| `tmpfsTailnetKb` | {'int': 4234} |
| `tmpfsTotalUsedKb` | {'int': 4234} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4234} |
| `boundedLogPssKb` | {'int': 4234} |
| `boxNodeOtherPssKb` | {'int': 4234} |
| `boxSystemPssKb` | {'int': 4234} |
| `cookiePersistPssKb` | {'int': 4234} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4234} |
| `desktopOtherPssKb` | {'int': 4234} |
| `egressTunnelPssKb` | {'int': 4234} |
| `execDaemonPrimaryPssKb` | {'int': 4234} |
| `execDaemonWindowProcesses` | {'int': 4234} |
| `execDaemonWindowPssKb` | {'int': 4234} |
| `exitWatchPssKb` | {'int': 4234} |
| `kind` | {'str': 4234} |
| `memoryTuning` | {'bool': 4234} |
| `memoryWatchPssKb` | {'int': 4234} |
| `picomPssKb` | {'int': 4234} |
| `playwrightServerPssKb` | {'int': 4234} |
| `playwrightWorkerPssKb` | {'int': 4234} |
| `sandHostPssKb` | {'int': 4234} |
| `sessionSyncPssKb` | {'int': 4234} |
| `storeFusePssKb` | {'int': 4234} |
| `supervisorPssKb` | {'int': 4234} |
| `systemdJournaldPssKb` | {'int': 4234} |
| `systemdOtherPssKb` | {'int': 4234} |
| `trustAnchorsPssKb` | {'int': 4234} |
| `uaGovernorPssKb` | {'int': 4234} |
| `unrecognizedNodeProcesses` | {'int': 4234} |
| `unrecognizedNodePssKb` | {'int': 4234} |
| `unrecognizedOtherPssKb` | {'int': 4234} |
| `webBotAuthPssKb` | {'int': 4234} |
| `websockifyPssKb` | {'int': 4234} |
| `windowRouterPssKb` | {'int': 4234} |
| `x11vncPssKb` | {'int': 4234} |
| `xfcePanelPssKb` | {'int': 4234} |
| `xfwm4PssKb` | {'int': 4234} |
| `xvfbPssKb` | {'int': 4234} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 902} |
| `kind` | {'str': 902} |
| `source` | {'str': 902} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4234 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
