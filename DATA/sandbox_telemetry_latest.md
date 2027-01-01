# sandbox_telemetry_parse — 2027-01-01 10:02:06 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6022835 lines=8604
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3885 |
| `process_role_sample` | 3885 |
| `store_fuse_start` | 822 |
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
| `chromeBrowserPssKb` | {'int': 3885} |
| `chromeGpuPssKb` | {'int': 3885} |
| `chromeOtherPssKb` | {'int': 3885} |
| `chromeProcesses` | {'int': 3885} |
| `chromeProfiles` | {'int': 3885} |
| `chromeRendererMaxPssKb` | {'int': 3885} |
| `chromeRendererPssKb` | {'int': 3885} |
| `chromeRenderers` | {'int': 3885} |
| `chromeTabs` | {'int': 3885} |
| `chromeTabsProbedProfiles` | {'int': 3885} |
| `chromeUtilityPssKb` | {'int': 3885} |
| `desktopPssKb` | {'int': 3885} |
| `hostPssKb` | {'int': 3885} |
| `initMode` | {'str': 3885} |
| `kind` | {'str': 3885} |
| `memAvailableKb` | {'int': 3885} |
| `memTotalKb` | {'int': 3885} |
| `memoryTuning` | {'bool': 3885} |
| `otherPssKb` | {'int': 3885} |
| `processes` | {'int': 3885} |
| `pssFallbackProcesses` | {'int': 3885} |
| `pssShmemKb` | {'int': 3885} |
| `shmemKb` | {'int': 3885} |
| `systemdProcesses` | {'int': 3885} |
| `systemdPssKb` | {'int': 3885} |
| `tmpfsDevShmKb` | {'int': 3885} |
| `tmpfsOtherKb` | {'int': 3885} |
| `tmpfsRunKb` | {'int': 3885} |
| `tmpfsRunUserKb` | {'int': 3885} |
| `tmpfsTailnetKb` | {'int': 3885} |
| `tmpfsTotalUsedKb` | {'int': 3885} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3885} |
| `boundedLogPssKb` | {'int': 3885} |
| `boxNodeOtherPssKb` | {'int': 3885} |
| `boxSystemPssKb` | {'int': 3885} |
| `cookiePersistPssKb` | {'int': 3885} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3885} |
| `desktopOtherPssKb` | {'int': 3885} |
| `egressTunnelPssKb` | {'int': 3885} |
| `execDaemonPrimaryPssKb` | {'int': 3885} |
| `execDaemonWindowProcesses` | {'int': 3885} |
| `execDaemonWindowPssKb` | {'int': 3885} |
| `exitWatchPssKb` | {'int': 3885} |
| `kind` | {'str': 3885} |
| `memoryTuning` | {'bool': 3885} |
| `memoryWatchPssKb` | {'int': 3885} |
| `picomPssKb` | {'int': 3885} |
| `playwrightServerPssKb` | {'int': 3885} |
| `playwrightWorkerPssKb` | {'int': 3885} |
| `sandHostPssKb` | {'int': 3885} |
| `sessionSyncPssKb` | {'int': 3885} |
| `storeFusePssKb` | {'int': 3885} |
| `supervisorPssKb` | {'int': 3885} |
| `systemdJournaldPssKb` | {'int': 3885} |
| `systemdOtherPssKb` | {'int': 3885} |
| `trustAnchorsPssKb` | {'int': 3885} |
| `uaGovernorPssKb` | {'int': 3885} |
| `unrecognizedNodeProcesses` | {'int': 3885} |
| `unrecognizedNodePssKb` | {'int': 3885} |
| `unrecognizedOtherPssKb` | {'int': 3885} |
| `webBotAuthPssKb` | {'int': 3885} |
| `websockifyPssKb` | {'int': 3885} |
| `windowRouterPssKb` | {'int': 3885} |
| `x11vncPssKb` | {'int': 3885} |
| `xfcePanelPssKb` | {'int': 3885} |
| `xfwm4PssKb` | {'int': 3885} |
| `xvfbPssKb` | {'int': 3885} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 822} |
| `kind` | {'str': 822} |
| `source` | {'str': 822} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3885 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
