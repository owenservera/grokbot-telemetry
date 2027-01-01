# sandbox_telemetry_parse — 2027-01-01 02:11:43 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5518140 lines=7873
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3560 |
| `process_role_sample` | 3560 |
| `store_fuse_start` | 741 |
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
| `chromeBrowserPssKb` | {'int': 3560} |
| `chromeGpuPssKb` | {'int': 3560} |
| `chromeOtherPssKb` | {'int': 3560} |
| `chromeProcesses` | {'int': 3560} |
| `chromeProfiles` | {'int': 3560} |
| `chromeRendererMaxPssKb` | {'int': 3560} |
| `chromeRendererPssKb` | {'int': 3560} |
| `chromeRenderers` | {'int': 3560} |
| `chromeTabs` | {'int': 3560} |
| `chromeTabsProbedProfiles` | {'int': 3560} |
| `chromeUtilityPssKb` | {'int': 3560} |
| `desktopPssKb` | {'int': 3560} |
| `hostPssKb` | {'int': 3560} |
| `initMode` | {'str': 3560} |
| `kind` | {'str': 3560} |
| `memAvailableKb` | {'int': 3560} |
| `memTotalKb` | {'int': 3560} |
| `memoryTuning` | {'bool': 3560} |
| `otherPssKb` | {'int': 3560} |
| `processes` | {'int': 3560} |
| `pssFallbackProcesses` | {'int': 3560} |
| `pssShmemKb` | {'int': 3560} |
| `shmemKb` | {'int': 3560} |
| `systemdProcesses` | {'int': 3560} |
| `systemdPssKb` | {'int': 3560} |
| `tmpfsDevShmKb` | {'int': 3560} |
| `tmpfsOtherKb` | {'int': 3560} |
| `tmpfsRunKb` | {'int': 3560} |
| `tmpfsRunUserKb` | {'int': 3560} |
| `tmpfsTailnetKb` | {'int': 3560} |
| `tmpfsTotalUsedKb` | {'int': 3560} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3560} |
| `boundedLogPssKb` | {'int': 3560} |
| `boxNodeOtherPssKb` | {'int': 3560} |
| `boxSystemPssKb` | {'int': 3560} |
| `cookiePersistPssKb` | {'int': 3560} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3560} |
| `desktopOtherPssKb` | {'int': 3560} |
| `egressTunnelPssKb` | {'int': 3560} |
| `execDaemonPrimaryPssKb` | {'int': 3560} |
| `execDaemonWindowProcesses` | {'int': 3560} |
| `execDaemonWindowPssKb` | {'int': 3560} |
| `exitWatchPssKb` | {'int': 3560} |
| `kind` | {'str': 3560} |
| `memoryTuning` | {'bool': 3560} |
| `memoryWatchPssKb` | {'int': 3560} |
| `picomPssKb` | {'int': 3560} |
| `playwrightServerPssKb` | {'int': 3560} |
| `playwrightWorkerPssKb` | {'int': 3560} |
| `sandHostPssKb` | {'int': 3560} |
| `sessionSyncPssKb` | {'int': 3560} |
| `storeFusePssKb` | {'int': 3560} |
| `supervisorPssKb` | {'int': 3560} |
| `systemdJournaldPssKb` | {'int': 3560} |
| `systemdOtherPssKb` | {'int': 3560} |
| `trustAnchorsPssKb` | {'int': 3560} |
| `uaGovernorPssKb` | {'int': 3560} |
| `unrecognizedNodeProcesses` | {'int': 3560} |
| `unrecognizedNodePssKb` | {'int': 3560} |
| `unrecognizedOtherPssKb` | {'int': 3560} |
| `webBotAuthPssKb` | {'int': 3560} |
| `websockifyPssKb` | {'int': 3560} |
| `windowRouterPssKb` | {'int': 3560} |
| `x11vncPssKb` | {'int': 3560} |
| `xfcePanelPssKb` | {'int': 3560} |
| `xfwm4PssKb` | {'int': 3560} |
| `xvfbPssKb` | {'int': 3560} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 741} |
| `kind` | {'str': 741} |
| `source` | {'str': 741} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3560 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
