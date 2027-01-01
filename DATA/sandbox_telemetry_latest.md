# sandbox_telemetry_parse — 2027-01-01 07:51:06 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5893800 lines=8415
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3802 |
| `process_role_sample` | 3802 |
| `store_fuse_start` | 799 |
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
| `chromeBrowserPssKb` | {'int': 3802} |
| `chromeGpuPssKb` | {'int': 3802} |
| `chromeOtherPssKb` | {'int': 3802} |
| `chromeProcesses` | {'int': 3802} |
| `chromeProfiles` | {'int': 3802} |
| `chromeRendererMaxPssKb` | {'int': 3802} |
| `chromeRendererPssKb` | {'int': 3802} |
| `chromeRenderers` | {'int': 3802} |
| `chromeTabs` | {'int': 3802} |
| `chromeTabsProbedProfiles` | {'int': 3802} |
| `chromeUtilityPssKb` | {'int': 3802} |
| `desktopPssKb` | {'int': 3802} |
| `hostPssKb` | {'int': 3802} |
| `initMode` | {'str': 3802} |
| `kind` | {'str': 3802} |
| `memAvailableKb` | {'int': 3802} |
| `memTotalKb` | {'int': 3802} |
| `memoryTuning` | {'bool': 3802} |
| `otherPssKb` | {'int': 3802} |
| `processes` | {'int': 3802} |
| `pssFallbackProcesses` | {'int': 3802} |
| `pssShmemKb` | {'int': 3802} |
| `shmemKb` | {'int': 3802} |
| `systemdProcesses` | {'int': 3802} |
| `systemdPssKb` | {'int': 3802} |
| `tmpfsDevShmKb` | {'int': 3802} |
| `tmpfsOtherKb` | {'int': 3802} |
| `tmpfsRunKb` | {'int': 3802} |
| `tmpfsRunUserKb` | {'int': 3802} |
| `tmpfsTailnetKb` | {'int': 3802} |
| `tmpfsTotalUsedKb` | {'int': 3802} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3802} |
| `boundedLogPssKb` | {'int': 3802} |
| `boxNodeOtherPssKb` | {'int': 3802} |
| `boxSystemPssKb` | {'int': 3802} |
| `cookiePersistPssKb` | {'int': 3802} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3802} |
| `desktopOtherPssKb` | {'int': 3802} |
| `egressTunnelPssKb` | {'int': 3802} |
| `execDaemonPrimaryPssKb` | {'int': 3802} |
| `execDaemonWindowProcesses` | {'int': 3802} |
| `execDaemonWindowPssKb` | {'int': 3802} |
| `exitWatchPssKb` | {'int': 3802} |
| `kind` | {'str': 3802} |
| `memoryTuning` | {'bool': 3802} |
| `memoryWatchPssKb` | {'int': 3802} |
| `picomPssKb` | {'int': 3802} |
| `playwrightServerPssKb` | {'int': 3802} |
| `playwrightWorkerPssKb` | {'int': 3802} |
| `sandHostPssKb` | {'int': 3802} |
| `sessionSyncPssKb` | {'int': 3802} |
| `storeFusePssKb` | {'int': 3802} |
| `supervisorPssKb` | {'int': 3802} |
| `systemdJournaldPssKb` | {'int': 3802} |
| `systemdOtherPssKb` | {'int': 3802} |
| `trustAnchorsPssKb` | {'int': 3802} |
| `uaGovernorPssKb` | {'int': 3802} |
| `unrecognizedNodeProcesses` | {'int': 3802} |
| `unrecognizedNodePssKb` | {'int': 3802} |
| `unrecognizedOtherPssKb` | {'int': 3802} |
| `webBotAuthPssKb` | {'int': 3802} |
| `websockifyPssKb` | {'int': 3802} |
| `windowRouterPssKb` | {'int': 3802} |
| `x11vncPssKb` | {'int': 3802} |
| `xfcePanelPssKb` | {'int': 3802} |
| `xfwm4PssKb` | {'int': 3802} |
| `xvfbPssKb` | {'int': 3802} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 799} |
| `kind` | {'str': 799} |
| `source` | {'str': 799} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3802 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
