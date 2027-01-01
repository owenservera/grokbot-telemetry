# sandbox_telemetry_parse — 2027-01-01 08:09:47 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5909371 lines=8438
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3812 |
| `process_role_sample` | 3812 |
| `store_fuse_start` | 802 |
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
| `chromeBrowserPssKb` | {'int': 3812} |
| `chromeGpuPssKb` | {'int': 3812} |
| `chromeOtherPssKb` | {'int': 3812} |
| `chromeProcesses` | {'int': 3812} |
| `chromeProfiles` | {'int': 3812} |
| `chromeRendererMaxPssKb` | {'int': 3812} |
| `chromeRendererPssKb` | {'int': 3812} |
| `chromeRenderers` | {'int': 3812} |
| `chromeTabs` | {'int': 3812} |
| `chromeTabsProbedProfiles` | {'int': 3812} |
| `chromeUtilityPssKb` | {'int': 3812} |
| `desktopPssKb` | {'int': 3812} |
| `hostPssKb` | {'int': 3812} |
| `initMode` | {'str': 3812} |
| `kind` | {'str': 3812} |
| `memAvailableKb` | {'int': 3812} |
| `memTotalKb` | {'int': 3812} |
| `memoryTuning` | {'bool': 3812} |
| `otherPssKb` | {'int': 3812} |
| `processes` | {'int': 3812} |
| `pssFallbackProcesses` | {'int': 3812} |
| `pssShmemKb` | {'int': 3812} |
| `shmemKb` | {'int': 3812} |
| `systemdProcesses` | {'int': 3812} |
| `systemdPssKb` | {'int': 3812} |
| `tmpfsDevShmKb` | {'int': 3812} |
| `tmpfsOtherKb` | {'int': 3812} |
| `tmpfsRunKb` | {'int': 3812} |
| `tmpfsRunUserKb` | {'int': 3812} |
| `tmpfsTailnetKb` | {'int': 3812} |
| `tmpfsTotalUsedKb` | {'int': 3812} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3812} |
| `boundedLogPssKb` | {'int': 3812} |
| `boxNodeOtherPssKb` | {'int': 3812} |
| `boxSystemPssKb` | {'int': 3812} |
| `cookiePersistPssKb` | {'int': 3812} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3812} |
| `desktopOtherPssKb` | {'int': 3812} |
| `egressTunnelPssKb` | {'int': 3812} |
| `execDaemonPrimaryPssKb` | {'int': 3812} |
| `execDaemonWindowProcesses` | {'int': 3812} |
| `execDaemonWindowPssKb` | {'int': 3812} |
| `exitWatchPssKb` | {'int': 3812} |
| `kind` | {'str': 3812} |
| `memoryTuning` | {'bool': 3812} |
| `memoryWatchPssKb` | {'int': 3812} |
| `picomPssKb` | {'int': 3812} |
| `playwrightServerPssKb` | {'int': 3812} |
| `playwrightWorkerPssKb` | {'int': 3812} |
| `sandHostPssKb` | {'int': 3812} |
| `sessionSyncPssKb` | {'int': 3812} |
| `storeFusePssKb` | {'int': 3812} |
| `supervisorPssKb` | {'int': 3812} |
| `systemdJournaldPssKb` | {'int': 3812} |
| `systemdOtherPssKb` | {'int': 3812} |
| `trustAnchorsPssKb` | {'int': 3812} |
| `uaGovernorPssKb` | {'int': 3812} |
| `unrecognizedNodeProcesses` | {'int': 3812} |
| `unrecognizedNodePssKb` | {'int': 3812} |
| `unrecognizedOtherPssKb` | {'int': 3812} |
| `webBotAuthPssKb` | {'int': 3812} |
| `websockifyPssKb` | {'int': 3812} |
| `windowRouterPssKb` | {'int': 3812} |
| `x11vncPssKb` | {'int': 3812} |
| `xfcePanelPssKb` | {'int': 3812} |
| `xfwm4PssKb` | {'int': 3812} |
| `xvfbPssKb` | {'int': 3812} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 802} |
| `kind` | {'str': 802} |
| `source` | {'str': 802} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3812 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
