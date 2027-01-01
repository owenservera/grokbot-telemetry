# sandbox_telemetry_parse — 2027-01-01 16:20:30 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6436525 lines=9193
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4152 |
| `process_role_sample` | 4152 |
| `store_fuse_start` | 877 |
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
| `chromeBrowserPssKb` | {'int': 4152} |
| `chromeGpuPssKb` | {'int': 4152} |
| `chromeOtherPssKb` | {'int': 4152} |
| `chromeProcesses` | {'int': 4152} |
| `chromeProfiles` | {'int': 4152} |
| `chromeRendererMaxPssKb` | {'int': 4152} |
| `chromeRendererPssKb` | {'int': 4152} |
| `chromeRenderers` | {'int': 4152} |
| `chromeTabs` | {'int': 4152} |
| `chromeTabsProbedProfiles` | {'int': 4152} |
| `chromeUtilityPssKb` | {'int': 4152} |
| `desktopPssKb` | {'int': 4152} |
| `hostPssKb` | {'int': 4152} |
| `initMode` | {'str': 4152} |
| `kind` | {'str': 4152} |
| `memAvailableKb` | {'int': 4152} |
| `memTotalKb` | {'int': 4152} |
| `memoryTuning` | {'bool': 4152} |
| `otherPssKb` | {'int': 4152} |
| `processes` | {'int': 4152} |
| `pssFallbackProcesses` | {'int': 4152} |
| `pssShmemKb` | {'int': 4152} |
| `shmemKb` | {'int': 4152} |
| `systemdProcesses` | {'int': 4152} |
| `systemdPssKb` | {'int': 4152} |
| `tmpfsDevShmKb` | {'int': 4152} |
| `tmpfsOtherKb` | {'int': 4152} |
| `tmpfsRunKb` | {'int': 4152} |
| `tmpfsRunUserKb` | {'int': 4152} |
| `tmpfsTailnetKb` | {'int': 4152} |
| `tmpfsTotalUsedKb` | {'int': 4152} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4152} |
| `boundedLogPssKb` | {'int': 4152} |
| `boxNodeOtherPssKb` | {'int': 4152} |
| `boxSystemPssKb` | {'int': 4152} |
| `cookiePersistPssKb` | {'int': 4152} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4152} |
| `desktopOtherPssKb` | {'int': 4152} |
| `egressTunnelPssKb` | {'int': 4152} |
| `execDaemonPrimaryPssKb` | {'int': 4152} |
| `execDaemonWindowProcesses` | {'int': 4152} |
| `execDaemonWindowPssKb` | {'int': 4152} |
| `exitWatchPssKb` | {'int': 4152} |
| `kind` | {'str': 4152} |
| `memoryTuning` | {'bool': 4152} |
| `memoryWatchPssKb` | {'int': 4152} |
| `picomPssKb` | {'int': 4152} |
| `playwrightServerPssKb` | {'int': 4152} |
| `playwrightWorkerPssKb` | {'int': 4152} |
| `sandHostPssKb` | {'int': 4152} |
| `sessionSyncPssKb` | {'int': 4152} |
| `storeFusePssKb` | {'int': 4152} |
| `supervisorPssKb` | {'int': 4152} |
| `systemdJournaldPssKb` | {'int': 4152} |
| `systemdOtherPssKb` | {'int': 4152} |
| `trustAnchorsPssKb` | {'int': 4152} |
| `uaGovernorPssKb` | {'int': 4152} |
| `unrecognizedNodeProcesses` | {'int': 4152} |
| `unrecognizedNodePssKb` | {'int': 4152} |
| `unrecognizedOtherPssKb` | {'int': 4152} |
| `webBotAuthPssKb` | {'int': 4152} |
| `websockifyPssKb` | {'int': 4152} |
| `windowRouterPssKb` | {'int': 4152} |
| `x11vncPssKb` | {'int': 4152} |
| `xfcePanelPssKb` | {'int': 4152} |
| `xfwm4PssKb` | {'int': 4152} |
| `xvfbPssKb` | {'int': 4152} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 877} |
| `kind` | {'str': 877} |
| `source` | {'str': 877} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4152 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
