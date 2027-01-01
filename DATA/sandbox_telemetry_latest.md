# sandbox_telemetry_parse — 2027-01-01 09:42:04 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6002679 lines=8575
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3872 |
| `process_role_sample` | 3872 |
| `store_fuse_start` | 819 |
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
| `chromeBrowserPssKb` | {'int': 3872} |
| `chromeGpuPssKb` | {'int': 3872} |
| `chromeOtherPssKb` | {'int': 3872} |
| `chromeProcesses` | {'int': 3872} |
| `chromeProfiles` | {'int': 3872} |
| `chromeRendererMaxPssKb` | {'int': 3872} |
| `chromeRendererPssKb` | {'int': 3872} |
| `chromeRenderers` | {'int': 3872} |
| `chromeTabs` | {'int': 3872} |
| `chromeTabsProbedProfiles` | {'int': 3872} |
| `chromeUtilityPssKb` | {'int': 3872} |
| `desktopPssKb` | {'int': 3872} |
| `hostPssKb` | {'int': 3872} |
| `initMode` | {'str': 3872} |
| `kind` | {'str': 3872} |
| `memAvailableKb` | {'int': 3872} |
| `memTotalKb` | {'int': 3872} |
| `memoryTuning` | {'bool': 3872} |
| `otherPssKb` | {'int': 3872} |
| `processes` | {'int': 3872} |
| `pssFallbackProcesses` | {'int': 3872} |
| `pssShmemKb` | {'int': 3872} |
| `shmemKb` | {'int': 3872} |
| `systemdProcesses` | {'int': 3872} |
| `systemdPssKb` | {'int': 3872} |
| `tmpfsDevShmKb` | {'int': 3872} |
| `tmpfsOtherKb` | {'int': 3872} |
| `tmpfsRunKb` | {'int': 3872} |
| `tmpfsRunUserKb` | {'int': 3872} |
| `tmpfsTailnetKb` | {'int': 3872} |
| `tmpfsTotalUsedKb` | {'int': 3872} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3872} |
| `boundedLogPssKb` | {'int': 3872} |
| `boxNodeOtherPssKb` | {'int': 3872} |
| `boxSystemPssKb` | {'int': 3872} |
| `cookiePersistPssKb` | {'int': 3872} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3872} |
| `desktopOtherPssKb` | {'int': 3872} |
| `egressTunnelPssKb` | {'int': 3872} |
| `execDaemonPrimaryPssKb` | {'int': 3872} |
| `execDaemonWindowProcesses` | {'int': 3872} |
| `execDaemonWindowPssKb` | {'int': 3872} |
| `exitWatchPssKb` | {'int': 3872} |
| `kind` | {'str': 3872} |
| `memoryTuning` | {'bool': 3872} |
| `memoryWatchPssKb` | {'int': 3872} |
| `picomPssKb` | {'int': 3872} |
| `playwrightServerPssKb` | {'int': 3872} |
| `playwrightWorkerPssKb` | {'int': 3872} |
| `sandHostPssKb` | {'int': 3872} |
| `sessionSyncPssKb` | {'int': 3872} |
| `storeFusePssKb` | {'int': 3872} |
| `supervisorPssKb` | {'int': 3872} |
| `systemdJournaldPssKb` | {'int': 3872} |
| `systemdOtherPssKb` | {'int': 3872} |
| `trustAnchorsPssKb` | {'int': 3872} |
| `uaGovernorPssKb` | {'int': 3872} |
| `unrecognizedNodeProcesses` | {'int': 3872} |
| `unrecognizedNodePssKb` | {'int': 3872} |
| `unrecognizedOtherPssKb` | {'int': 3872} |
| `webBotAuthPssKb` | {'int': 3872} |
| `websockifyPssKb` | {'int': 3872} |
| `windowRouterPssKb` | {'int': 3872} |
| `x11vncPssKb` | {'int': 3872} |
| `xfcePanelPssKb` | {'int': 3872} |
| `xfwm4PssKb` | {'int': 3872} |
| `xvfbPssKb` | {'int': 3872} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 819} |
| `kind` | {'str': 819} |
| `source` | {'str': 819} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3872 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
