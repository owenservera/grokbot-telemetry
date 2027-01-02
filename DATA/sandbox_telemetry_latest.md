# sandbox_telemetry_parse — 2027-01-02 16:25:46 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7997793 lines=11422
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5159 |
| `process_role_sample` | 5159 |
| `store_fuse_start` | 1092 |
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
| `chromeBrowserPssKb` | {'int': 5159} |
| `chromeGpuPssKb` | {'int': 5159} |
| `chromeOtherPssKb` | {'int': 5159} |
| `chromeProcesses` | {'int': 5159} |
| `chromeProfiles` | {'int': 5159} |
| `chromeRendererMaxPssKb` | {'int': 5159} |
| `chromeRendererPssKb` | {'int': 5159} |
| `chromeRenderers` | {'int': 5159} |
| `chromeTabs` | {'int': 5159} |
| `chromeTabsProbedProfiles` | {'int': 5159} |
| `chromeUtilityPssKb` | {'int': 5159} |
| `desktopPssKb` | {'int': 5159} |
| `hostPssKb` | {'int': 5159} |
| `initMode` | {'str': 5159} |
| `kind` | {'str': 5159} |
| `memAvailableKb` | {'int': 5159} |
| `memTotalKb` | {'int': 5159} |
| `memoryTuning` | {'bool': 5159} |
| `otherPssKb` | {'int': 5159} |
| `processes` | {'int': 5159} |
| `pssFallbackProcesses` | {'int': 5159} |
| `pssShmemKb` | {'int': 5159} |
| `shmemKb` | {'int': 5159} |
| `systemdProcesses` | {'int': 5159} |
| `systemdPssKb` | {'int': 5159} |
| `tmpfsDevShmKb` | {'int': 5159} |
| `tmpfsOtherKb` | {'int': 5159} |
| `tmpfsRunKb` | {'int': 5159} |
| `tmpfsRunUserKb` | {'int': 5159} |
| `tmpfsTailnetKb` | {'int': 5159} |
| `tmpfsTotalUsedKb` | {'int': 5159} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5159} |
| `boundedLogPssKb` | {'int': 5159} |
| `boxNodeOtherPssKb` | {'int': 5159} |
| `boxSystemPssKb` | {'int': 5159} |
| `cookiePersistPssKb` | {'int': 5159} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 5159} |
| `desktopOtherPssKb` | {'int': 5159} |
| `egressTunnelPssKb` | {'int': 5159} |
| `execDaemonPrimaryPssKb` | {'int': 5159} |
| `execDaemonWindowProcesses` | {'int': 5159} |
| `execDaemonWindowPssKb` | {'int': 5159} |
| `exitWatchPssKb` | {'int': 5159} |
| `kind` | {'str': 5159} |
| `memoryTuning` | {'bool': 5159} |
| `memoryWatchPssKb` | {'int': 5159} |
| `picomPssKb` | {'int': 5159} |
| `playwrightServerPssKb` | {'int': 5159} |
| `playwrightWorkerPssKb` | {'int': 5159} |
| `sandHostPssKb` | {'int': 5159} |
| `sessionSyncPssKb` | {'int': 5159} |
| `storeFusePssKb` | {'int': 5159} |
| `supervisorPssKb` | {'int': 5159} |
| `systemdJournaldPssKb` | {'int': 5159} |
| `systemdOtherPssKb` | {'int': 5159} |
| `trustAnchorsPssKb` | {'int': 5159} |
| `uaGovernorPssKb` | {'int': 5159} |
| `unrecognizedNodeProcesses` | {'int': 5159} |
| `unrecognizedNodePssKb` | {'int': 5159} |
| `unrecognizedOtherPssKb` | {'int': 5159} |
| `webBotAuthPssKb` | {'int': 5159} |
| `websockifyPssKb` | {'int': 5159} |
| `windowRouterPssKb` | {'int': 5159} |
| `x11vncPssKb` | {'int': 5159} |
| `xfcePanelPssKb` | {'int': 5159} |
| `xfwm4PssKb` | {'int': 5159} |
| `xvfbPssKb` | {'int': 5159} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1092} |
| `kind` | {'str': 1092} |
| `source` | {'str': 1092} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5159 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
