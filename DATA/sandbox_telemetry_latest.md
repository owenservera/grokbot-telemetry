# sandbox_telemetry_parse — 2027-01-01 21:04:19 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6728633 lines=9618
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4340 |
| `process_role_sample` | 4340 |
| `store_fuse_start` | 926 |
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
| `chromeBrowserPssKb` | {'int': 4340} |
| `chromeGpuPssKb` | {'int': 4340} |
| `chromeOtherPssKb` | {'int': 4340} |
| `chromeProcesses` | {'int': 4340} |
| `chromeProfiles` | {'int': 4340} |
| `chromeRendererMaxPssKb` | {'int': 4340} |
| `chromeRendererPssKb` | {'int': 4340} |
| `chromeRenderers` | {'int': 4340} |
| `chromeTabs` | {'int': 4340} |
| `chromeTabsProbedProfiles` | {'int': 4340} |
| `chromeUtilityPssKb` | {'int': 4340} |
| `desktopPssKb` | {'int': 4340} |
| `hostPssKb` | {'int': 4340} |
| `initMode` | {'str': 4340} |
| `kind` | {'str': 4340} |
| `memAvailableKb` | {'int': 4340} |
| `memTotalKb` | {'int': 4340} |
| `memoryTuning` | {'bool': 4340} |
| `otherPssKb` | {'int': 4340} |
| `processes` | {'int': 4340} |
| `pssFallbackProcesses` | {'int': 4340} |
| `pssShmemKb` | {'int': 4340} |
| `shmemKb` | {'int': 4340} |
| `systemdProcesses` | {'int': 4340} |
| `systemdPssKb` | {'int': 4340} |
| `tmpfsDevShmKb` | {'int': 4340} |
| `tmpfsOtherKb` | {'int': 4340} |
| `tmpfsRunKb` | {'int': 4340} |
| `tmpfsRunUserKb` | {'int': 4340} |
| `tmpfsTailnetKb` | {'int': 4340} |
| `tmpfsTotalUsedKb` | {'int': 4340} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4340} |
| `boundedLogPssKb` | {'int': 4340} |
| `boxNodeOtherPssKb` | {'int': 4340} |
| `boxSystemPssKb` | {'int': 4340} |
| `cookiePersistPssKb` | {'int': 4340} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4340} |
| `desktopOtherPssKb` | {'int': 4340} |
| `egressTunnelPssKb` | {'int': 4340} |
| `execDaemonPrimaryPssKb` | {'int': 4340} |
| `execDaemonWindowProcesses` | {'int': 4340} |
| `execDaemonWindowPssKb` | {'int': 4340} |
| `exitWatchPssKb` | {'int': 4340} |
| `kind` | {'str': 4340} |
| `memoryTuning` | {'bool': 4340} |
| `memoryWatchPssKb` | {'int': 4340} |
| `picomPssKb` | {'int': 4340} |
| `playwrightServerPssKb` | {'int': 4340} |
| `playwrightWorkerPssKb` | {'int': 4340} |
| `sandHostPssKb` | {'int': 4340} |
| `sessionSyncPssKb` | {'int': 4340} |
| `storeFusePssKb` | {'int': 4340} |
| `supervisorPssKb` | {'int': 4340} |
| `systemdJournaldPssKb` | {'int': 4340} |
| `systemdOtherPssKb` | {'int': 4340} |
| `trustAnchorsPssKb` | {'int': 4340} |
| `uaGovernorPssKb` | {'int': 4340} |
| `unrecognizedNodeProcesses` | {'int': 4340} |
| `unrecognizedNodePssKb` | {'int': 4340} |
| `unrecognizedOtherPssKb` | {'int': 4340} |
| `webBotAuthPssKb` | {'int': 4340} |
| `websockifyPssKb` | {'int': 4340} |
| `windowRouterPssKb` | {'int': 4340} |
| `x11vncPssKb` | {'int': 4340} |
| `xfcePanelPssKb` | {'int': 4340} |
| `xfwm4PssKb` | {'int': 4340} |
| `xvfbPssKb` | {'int': 4340} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 926} |
| `kind` | {'str': 926} |
| `source` | {'str': 926} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4340 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
