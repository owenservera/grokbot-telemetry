# sandbox_telemetry_parse — 2027-01-02 12:25:01 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7738979 lines=11055
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4992 |
| `process_role_sample` | 4992 |
| `store_fuse_start` | 1059 |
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
| `chromeBrowserPssKb` | {'int': 4992} |
| `chromeGpuPssKb` | {'int': 4992} |
| `chromeOtherPssKb` | {'int': 4992} |
| `chromeProcesses` | {'int': 4992} |
| `chromeProfiles` | {'int': 4992} |
| `chromeRendererMaxPssKb` | {'int': 4992} |
| `chromeRendererPssKb` | {'int': 4992} |
| `chromeRenderers` | {'int': 4992} |
| `chromeTabs` | {'int': 4992} |
| `chromeTabsProbedProfiles` | {'int': 4992} |
| `chromeUtilityPssKb` | {'int': 4992} |
| `desktopPssKb` | {'int': 4992} |
| `hostPssKb` | {'int': 4992} |
| `initMode` | {'str': 4992} |
| `kind` | {'str': 4992} |
| `memAvailableKb` | {'int': 4992} |
| `memTotalKb` | {'int': 4992} |
| `memoryTuning` | {'bool': 4992} |
| `otherPssKb` | {'int': 4992} |
| `processes` | {'int': 4992} |
| `pssFallbackProcesses` | {'int': 4992} |
| `pssShmemKb` | {'int': 4992} |
| `shmemKb` | {'int': 4992} |
| `systemdProcesses` | {'int': 4992} |
| `systemdPssKb` | {'int': 4992} |
| `tmpfsDevShmKb` | {'int': 4992} |
| `tmpfsOtherKb` | {'int': 4992} |
| `tmpfsRunKb` | {'int': 4992} |
| `tmpfsRunUserKb` | {'int': 4992} |
| `tmpfsTailnetKb` | {'int': 4992} |
| `tmpfsTotalUsedKb` | {'int': 4992} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4992} |
| `boundedLogPssKb` | {'int': 4992} |
| `boxNodeOtherPssKb` | {'int': 4992} |
| `boxSystemPssKb` | {'int': 4992} |
| `cookiePersistPssKb` | {'int': 4992} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4992} |
| `desktopOtherPssKb` | {'int': 4992} |
| `egressTunnelPssKb` | {'int': 4992} |
| `execDaemonPrimaryPssKb` | {'int': 4992} |
| `execDaemonWindowProcesses` | {'int': 4992} |
| `execDaemonWindowPssKb` | {'int': 4992} |
| `exitWatchPssKb` | {'int': 4992} |
| `kind` | {'str': 4992} |
| `memoryTuning` | {'bool': 4992} |
| `memoryWatchPssKb` | {'int': 4992} |
| `picomPssKb` | {'int': 4992} |
| `playwrightServerPssKb` | {'int': 4992} |
| `playwrightWorkerPssKb` | {'int': 4992} |
| `sandHostPssKb` | {'int': 4992} |
| `sessionSyncPssKb` | {'int': 4992} |
| `storeFusePssKb` | {'int': 4992} |
| `supervisorPssKb` | {'int': 4992} |
| `systemdJournaldPssKb` | {'int': 4992} |
| `systemdOtherPssKb` | {'int': 4992} |
| `trustAnchorsPssKb` | {'int': 4992} |
| `uaGovernorPssKb` | {'int': 4992} |
| `unrecognizedNodeProcesses` | {'int': 4992} |
| `unrecognizedNodePssKb` | {'int': 4992} |
| `unrecognizedOtherPssKb` | {'int': 4992} |
| `webBotAuthPssKb` | {'int': 4992} |
| `websockifyPssKb` | {'int': 4992} |
| `windowRouterPssKb` | {'int': 4992} |
| `x11vncPssKb` | {'int': 4992} |
| `xfcePanelPssKb` | {'int': 4992} |
| `xfwm4PssKb` | {'int': 4992} |
| `xvfbPssKb` | {'int': 4992} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1059} |
| `kind` | {'str': 1059} |
| `source` | {'str': 1059} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4992 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
