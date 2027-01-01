# sandbox_telemetry_parse — 2027-01-01 01:27:05 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5474602 lines=7809
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3532 |
| `process_role_sample` | 3532 |
| `store_fuse_start` | 733 |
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
| `chromeBrowserPssKb` | {'int': 3532} |
| `chromeGpuPssKb` | {'int': 3532} |
| `chromeOtherPssKb` | {'int': 3532} |
| `chromeProcesses` | {'int': 3532} |
| `chromeProfiles` | {'int': 3532} |
| `chromeRendererMaxPssKb` | {'int': 3532} |
| `chromeRendererPssKb` | {'int': 3532} |
| `chromeRenderers` | {'int': 3532} |
| `chromeTabs` | {'int': 3532} |
| `chromeTabsProbedProfiles` | {'int': 3532} |
| `chromeUtilityPssKb` | {'int': 3532} |
| `desktopPssKb` | {'int': 3532} |
| `hostPssKb` | {'int': 3532} |
| `initMode` | {'str': 3532} |
| `kind` | {'str': 3532} |
| `memAvailableKb` | {'int': 3532} |
| `memTotalKb` | {'int': 3532} |
| `memoryTuning` | {'bool': 3532} |
| `otherPssKb` | {'int': 3532} |
| `processes` | {'int': 3532} |
| `pssFallbackProcesses` | {'int': 3532} |
| `pssShmemKb` | {'int': 3532} |
| `shmemKb` | {'int': 3532} |
| `systemdProcesses` | {'int': 3532} |
| `systemdPssKb` | {'int': 3532} |
| `tmpfsDevShmKb` | {'int': 3532} |
| `tmpfsOtherKb` | {'int': 3532} |
| `tmpfsRunKb` | {'int': 3532} |
| `tmpfsRunUserKb` | {'int': 3532} |
| `tmpfsTailnetKb` | {'int': 3532} |
| `tmpfsTotalUsedKb` | {'int': 3532} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3532} |
| `boundedLogPssKb` | {'int': 3532} |
| `boxNodeOtherPssKb` | {'int': 3532} |
| `boxSystemPssKb` | {'int': 3532} |
| `cookiePersistPssKb` | {'int': 3532} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3532} |
| `desktopOtherPssKb` | {'int': 3532} |
| `egressTunnelPssKb` | {'int': 3532} |
| `execDaemonPrimaryPssKb` | {'int': 3532} |
| `execDaemonWindowProcesses` | {'int': 3532} |
| `execDaemonWindowPssKb` | {'int': 3532} |
| `exitWatchPssKb` | {'int': 3532} |
| `kind` | {'str': 3532} |
| `memoryTuning` | {'bool': 3532} |
| `memoryWatchPssKb` | {'int': 3532} |
| `picomPssKb` | {'int': 3532} |
| `playwrightServerPssKb` | {'int': 3532} |
| `playwrightWorkerPssKb` | {'int': 3532} |
| `sandHostPssKb` | {'int': 3532} |
| `sessionSyncPssKb` | {'int': 3532} |
| `storeFusePssKb` | {'int': 3532} |
| `supervisorPssKb` | {'int': 3532} |
| `systemdJournaldPssKb` | {'int': 3532} |
| `systemdOtherPssKb` | {'int': 3532} |
| `trustAnchorsPssKb` | {'int': 3532} |
| `uaGovernorPssKb` | {'int': 3532} |
| `unrecognizedNodeProcesses` | {'int': 3532} |
| `unrecognizedNodePssKb` | {'int': 3532} |
| `unrecognizedOtherPssKb` | {'int': 3532} |
| `webBotAuthPssKb` | {'int': 3532} |
| `websockifyPssKb` | {'int': 3532} |
| `windowRouterPssKb` | {'int': 3532} |
| `x11vncPssKb` | {'int': 3532} |
| `xfcePanelPssKb` | {'int': 3532} |
| `xfwm4PssKb` | {'int': 3532} |
| `xvfbPssKb` | {'int': 3532} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 733} |
| `kind` | {'str': 733} |
| `source` | {'str': 733} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3532 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
