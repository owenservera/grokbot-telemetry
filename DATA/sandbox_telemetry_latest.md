# sandbox_telemetry_parse — 2027-01-01 00:55:38 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5442011 lines=7762
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3511 |
| `process_role_sample` | 3511 |
| `store_fuse_start` | 728 |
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
| `chromeBrowserPssKb` | {'int': 3511} |
| `chromeGpuPssKb` | {'int': 3511} |
| `chromeOtherPssKb` | {'int': 3511} |
| `chromeProcesses` | {'int': 3511} |
| `chromeProfiles` | {'int': 3511} |
| `chromeRendererMaxPssKb` | {'int': 3511} |
| `chromeRendererPssKb` | {'int': 3511} |
| `chromeRenderers` | {'int': 3511} |
| `chromeTabs` | {'int': 3511} |
| `chromeTabsProbedProfiles` | {'int': 3511} |
| `chromeUtilityPssKb` | {'int': 3511} |
| `desktopPssKb` | {'int': 3511} |
| `hostPssKb` | {'int': 3511} |
| `initMode` | {'str': 3511} |
| `kind` | {'str': 3511} |
| `memAvailableKb` | {'int': 3511} |
| `memTotalKb` | {'int': 3511} |
| `memoryTuning` | {'bool': 3511} |
| `otherPssKb` | {'int': 3511} |
| `processes` | {'int': 3511} |
| `pssFallbackProcesses` | {'int': 3511} |
| `pssShmemKb` | {'int': 3511} |
| `shmemKb` | {'int': 3511} |
| `systemdProcesses` | {'int': 3511} |
| `systemdPssKb` | {'int': 3511} |
| `tmpfsDevShmKb` | {'int': 3511} |
| `tmpfsOtherKb` | {'int': 3511} |
| `tmpfsRunKb` | {'int': 3511} |
| `tmpfsRunUserKb` | {'int': 3511} |
| `tmpfsTailnetKb` | {'int': 3511} |
| `tmpfsTotalUsedKb` | {'int': 3511} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3511} |
| `boundedLogPssKb` | {'int': 3511} |
| `boxNodeOtherPssKb` | {'int': 3511} |
| `boxSystemPssKb` | {'int': 3511} |
| `cookiePersistPssKb` | {'int': 3511} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3511} |
| `desktopOtherPssKb` | {'int': 3511} |
| `egressTunnelPssKb` | {'int': 3511} |
| `execDaemonPrimaryPssKb` | {'int': 3511} |
| `execDaemonWindowProcesses` | {'int': 3511} |
| `execDaemonWindowPssKb` | {'int': 3511} |
| `exitWatchPssKb` | {'int': 3511} |
| `kind` | {'str': 3511} |
| `memoryTuning` | {'bool': 3511} |
| `memoryWatchPssKb` | {'int': 3511} |
| `picomPssKb` | {'int': 3511} |
| `playwrightServerPssKb` | {'int': 3511} |
| `playwrightWorkerPssKb` | {'int': 3511} |
| `sandHostPssKb` | {'int': 3511} |
| `sessionSyncPssKb` | {'int': 3511} |
| `storeFusePssKb` | {'int': 3511} |
| `supervisorPssKb` | {'int': 3511} |
| `systemdJournaldPssKb` | {'int': 3511} |
| `systemdOtherPssKb` | {'int': 3511} |
| `trustAnchorsPssKb` | {'int': 3511} |
| `uaGovernorPssKb` | {'int': 3511} |
| `unrecognizedNodeProcesses` | {'int': 3511} |
| `unrecognizedNodePssKb` | {'int': 3511} |
| `unrecognizedOtherPssKb` | {'int': 3511} |
| `webBotAuthPssKb` | {'int': 3511} |
| `websockifyPssKb` | {'int': 3511} |
| `windowRouterPssKb` | {'int': 3511} |
| `x11vncPssKb` | {'int': 3511} |
| `xfcePanelPssKb` | {'int': 3511} |
| `xfwm4PssKb` | {'int': 3511} |
| `xvfbPssKb` | {'int': 3511} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 728} |
| `kind` | {'str': 728} |
| `source` | {'str': 728} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3511 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
