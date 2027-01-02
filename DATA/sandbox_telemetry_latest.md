# sandbox_telemetry_parse — 2027-01-02 15:37:51 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7930044 lines=11331
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5115 |
| `process_role_sample` | 5115 |
| `store_fuse_start` | 1089 |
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
| `chromeBrowserPssKb` | {'int': 5115} |
| `chromeGpuPssKb` | {'int': 5115} |
| `chromeOtherPssKb` | {'int': 5115} |
| `chromeProcesses` | {'int': 5115} |
| `chromeProfiles` | {'int': 5115} |
| `chromeRendererMaxPssKb` | {'int': 5115} |
| `chromeRendererPssKb` | {'int': 5115} |
| `chromeRenderers` | {'int': 5115} |
| `chromeTabs` | {'int': 5115} |
| `chromeTabsProbedProfiles` | {'int': 5115} |
| `chromeUtilityPssKb` | {'int': 5115} |
| `desktopPssKb` | {'int': 5115} |
| `hostPssKb` | {'int': 5115} |
| `initMode` | {'str': 5115} |
| `kind` | {'str': 5115} |
| `memAvailableKb` | {'int': 5115} |
| `memTotalKb` | {'int': 5115} |
| `memoryTuning` | {'bool': 5115} |
| `otherPssKb` | {'int': 5115} |
| `processes` | {'int': 5115} |
| `pssFallbackProcesses` | {'int': 5115} |
| `pssShmemKb` | {'int': 5115} |
| `shmemKb` | {'int': 5115} |
| `systemdProcesses` | {'int': 5115} |
| `systemdPssKb` | {'int': 5115} |
| `tmpfsDevShmKb` | {'int': 5115} |
| `tmpfsOtherKb` | {'int': 5115} |
| `tmpfsRunKb` | {'int': 5115} |
| `tmpfsRunUserKb` | {'int': 5115} |
| `tmpfsTailnetKb` | {'int': 5115} |
| `tmpfsTotalUsedKb` | {'int': 5115} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5115} |
| `boundedLogPssKb` | {'int': 5115} |
| `boxNodeOtherPssKb` | {'int': 5115} |
| `boxSystemPssKb` | {'int': 5115} |
| `cookiePersistPssKb` | {'int': 5115} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 5115} |
| `desktopOtherPssKb` | {'int': 5115} |
| `egressTunnelPssKb` | {'int': 5115} |
| `execDaemonPrimaryPssKb` | {'int': 5115} |
| `execDaemonWindowProcesses` | {'int': 5115} |
| `execDaemonWindowPssKb` | {'int': 5115} |
| `exitWatchPssKb` | {'int': 5115} |
| `kind` | {'str': 5115} |
| `memoryTuning` | {'bool': 5115} |
| `memoryWatchPssKb` | {'int': 5115} |
| `picomPssKb` | {'int': 5115} |
| `playwrightServerPssKb` | {'int': 5115} |
| `playwrightWorkerPssKb` | {'int': 5115} |
| `sandHostPssKb` | {'int': 5115} |
| `sessionSyncPssKb` | {'int': 5115} |
| `storeFusePssKb` | {'int': 5115} |
| `supervisorPssKb` | {'int': 5115} |
| `systemdJournaldPssKb` | {'int': 5115} |
| `systemdOtherPssKb` | {'int': 5115} |
| `trustAnchorsPssKb` | {'int': 5115} |
| `uaGovernorPssKb` | {'int': 5115} |
| `unrecognizedNodeProcesses` | {'int': 5115} |
| `unrecognizedNodePssKb` | {'int': 5115} |
| `unrecognizedOtherPssKb` | {'int': 5115} |
| `webBotAuthPssKb` | {'int': 5115} |
| `websockifyPssKb` | {'int': 5115} |
| `windowRouterPssKb` | {'int': 5115} |
| `x11vncPssKb` | {'int': 5115} |
| `xfcePanelPssKb` | {'int': 5115} |
| `xfwm4PssKb` | {'int': 5115} |
| `xvfbPssKb` | {'int': 5115} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1089} |
| `kind` | {'str': 1089} |
| `source` | {'str': 1089} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5115 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
