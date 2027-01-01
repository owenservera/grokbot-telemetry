# sandbox_telemetry_parse — 2027-01-01 08:25:25 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5930921 lines=8467
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3826 |
| `process_role_sample` | 3826 |
| `store_fuse_start` | 803 |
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
| `chromeBrowserPssKb` | {'int': 3826} |
| `chromeGpuPssKb` | {'int': 3826} |
| `chromeOtherPssKb` | {'int': 3826} |
| `chromeProcesses` | {'int': 3826} |
| `chromeProfiles` | {'int': 3826} |
| `chromeRendererMaxPssKb` | {'int': 3826} |
| `chromeRendererPssKb` | {'int': 3826} |
| `chromeRenderers` | {'int': 3826} |
| `chromeTabs` | {'int': 3826} |
| `chromeTabsProbedProfiles` | {'int': 3826} |
| `chromeUtilityPssKb` | {'int': 3826} |
| `desktopPssKb` | {'int': 3826} |
| `hostPssKb` | {'int': 3826} |
| `initMode` | {'str': 3826} |
| `kind` | {'str': 3826} |
| `memAvailableKb` | {'int': 3826} |
| `memTotalKb` | {'int': 3826} |
| `memoryTuning` | {'bool': 3826} |
| `otherPssKb` | {'int': 3826} |
| `processes` | {'int': 3826} |
| `pssFallbackProcesses` | {'int': 3826} |
| `pssShmemKb` | {'int': 3826} |
| `shmemKb` | {'int': 3826} |
| `systemdProcesses` | {'int': 3826} |
| `systemdPssKb` | {'int': 3826} |
| `tmpfsDevShmKb` | {'int': 3826} |
| `tmpfsOtherKb` | {'int': 3826} |
| `tmpfsRunKb` | {'int': 3826} |
| `tmpfsRunUserKb` | {'int': 3826} |
| `tmpfsTailnetKb` | {'int': 3826} |
| `tmpfsTotalUsedKb` | {'int': 3826} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3826} |
| `boundedLogPssKb` | {'int': 3826} |
| `boxNodeOtherPssKb` | {'int': 3826} |
| `boxSystemPssKb` | {'int': 3826} |
| `cookiePersistPssKb` | {'int': 3826} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3826} |
| `desktopOtherPssKb` | {'int': 3826} |
| `egressTunnelPssKb` | {'int': 3826} |
| `execDaemonPrimaryPssKb` | {'int': 3826} |
| `execDaemonWindowProcesses` | {'int': 3826} |
| `execDaemonWindowPssKb` | {'int': 3826} |
| `exitWatchPssKb` | {'int': 3826} |
| `kind` | {'str': 3826} |
| `memoryTuning` | {'bool': 3826} |
| `memoryWatchPssKb` | {'int': 3826} |
| `picomPssKb` | {'int': 3826} |
| `playwrightServerPssKb` | {'int': 3826} |
| `playwrightWorkerPssKb` | {'int': 3826} |
| `sandHostPssKb` | {'int': 3826} |
| `sessionSyncPssKb` | {'int': 3826} |
| `storeFusePssKb` | {'int': 3826} |
| `supervisorPssKb` | {'int': 3826} |
| `systemdJournaldPssKb` | {'int': 3826} |
| `systemdOtherPssKb` | {'int': 3826} |
| `trustAnchorsPssKb` | {'int': 3826} |
| `uaGovernorPssKb` | {'int': 3826} |
| `unrecognizedNodeProcesses` | {'int': 3826} |
| `unrecognizedNodePssKb` | {'int': 3826} |
| `unrecognizedOtherPssKb` | {'int': 3826} |
| `webBotAuthPssKb` | {'int': 3826} |
| `websockifyPssKb` | {'int': 3826} |
| `windowRouterPssKb` | {'int': 3826} |
| `x11vncPssKb` | {'int': 3826} |
| `xfcePanelPssKb` | {'int': 3826} |
| `xfwm4PssKb` | {'int': 3826} |
| `xvfbPssKb` | {'int': 3826} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 803} |
| `kind` | {'str': 803} |
| `source` | {'str': 803} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3826 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
