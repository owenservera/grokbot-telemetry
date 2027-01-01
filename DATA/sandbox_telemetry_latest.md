# sandbox_telemetry_parse — 2027-01-01 23:47:52 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6897598 lines=9859
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4449 |
| `process_role_sample` | 4449 |
| `store_fuse_start` | 949 |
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
| `chromeBrowserPssKb` | {'int': 4449} |
| `chromeGpuPssKb` | {'int': 4449} |
| `chromeOtherPssKb` | {'int': 4449} |
| `chromeProcesses` | {'int': 4449} |
| `chromeProfiles` | {'int': 4449} |
| `chromeRendererMaxPssKb` | {'int': 4449} |
| `chromeRendererPssKb` | {'int': 4449} |
| `chromeRenderers` | {'int': 4449} |
| `chromeTabs` | {'int': 4449} |
| `chromeTabsProbedProfiles` | {'int': 4449} |
| `chromeUtilityPssKb` | {'int': 4449} |
| `desktopPssKb` | {'int': 4449} |
| `hostPssKb` | {'int': 4449} |
| `initMode` | {'str': 4449} |
| `kind` | {'str': 4449} |
| `memAvailableKb` | {'int': 4449} |
| `memTotalKb` | {'int': 4449} |
| `memoryTuning` | {'bool': 4449} |
| `otherPssKb` | {'int': 4449} |
| `processes` | {'int': 4449} |
| `pssFallbackProcesses` | {'int': 4449} |
| `pssShmemKb` | {'int': 4449} |
| `shmemKb` | {'int': 4449} |
| `systemdProcesses` | {'int': 4449} |
| `systemdPssKb` | {'int': 4449} |
| `tmpfsDevShmKb` | {'int': 4449} |
| `tmpfsOtherKb` | {'int': 4449} |
| `tmpfsRunKb` | {'int': 4449} |
| `tmpfsRunUserKb` | {'int': 4449} |
| `tmpfsTailnetKb` | {'int': 4449} |
| `tmpfsTotalUsedKb` | {'int': 4449} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4449} |
| `boundedLogPssKb` | {'int': 4449} |
| `boxNodeOtherPssKb` | {'int': 4449} |
| `boxSystemPssKb` | {'int': 4449} |
| `cookiePersistPssKb` | {'int': 4449} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4449} |
| `desktopOtherPssKb` | {'int': 4449} |
| `egressTunnelPssKb` | {'int': 4449} |
| `execDaemonPrimaryPssKb` | {'int': 4449} |
| `execDaemonWindowProcesses` | {'int': 4449} |
| `execDaemonWindowPssKb` | {'int': 4449} |
| `exitWatchPssKb` | {'int': 4449} |
| `kind` | {'str': 4449} |
| `memoryTuning` | {'bool': 4449} |
| `memoryWatchPssKb` | {'int': 4449} |
| `picomPssKb` | {'int': 4449} |
| `playwrightServerPssKb` | {'int': 4449} |
| `playwrightWorkerPssKb` | {'int': 4449} |
| `sandHostPssKb` | {'int': 4449} |
| `sessionSyncPssKb` | {'int': 4449} |
| `storeFusePssKb` | {'int': 4449} |
| `supervisorPssKb` | {'int': 4449} |
| `systemdJournaldPssKb` | {'int': 4449} |
| `systemdOtherPssKb` | {'int': 4449} |
| `trustAnchorsPssKb` | {'int': 4449} |
| `uaGovernorPssKb` | {'int': 4449} |
| `unrecognizedNodeProcesses` | {'int': 4449} |
| `unrecognizedNodePssKb` | {'int': 4449} |
| `unrecognizedOtherPssKb` | {'int': 4449} |
| `webBotAuthPssKb` | {'int': 4449} |
| `websockifyPssKb` | {'int': 4449} |
| `windowRouterPssKb` | {'int': 4449} |
| `x11vncPssKb` | {'int': 4449} |
| `xfcePanelPssKb` | {'int': 4449} |
| `xfwm4PssKb` | {'int': 4449} |
| `xvfbPssKb` | {'int': 4449} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 949} |
| `kind` | {'str': 949} |
| `source` | {'str': 949} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4449 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
