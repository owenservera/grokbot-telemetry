# sandbox_telemetry_parse — 2027-01-01 18:10:36 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6550129 lines=9360
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4225 |
| `process_role_sample` | 4225 |
| `store_fuse_start` | 898 |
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
| `chromeBrowserPssKb` | {'int': 4225} |
| `chromeGpuPssKb` | {'int': 4225} |
| `chromeOtherPssKb` | {'int': 4225} |
| `chromeProcesses` | {'int': 4225} |
| `chromeProfiles` | {'int': 4225} |
| `chromeRendererMaxPssKb` | {'int': 4225} |
| `chromeRendererPssKb` | {'int': 4225} |
| `chromeRenderers` | {'int': 4225} |
| `chromeTabs` | {'int': 4225} |
| `chromeTabsProbedProfiles` | {'int': 4225} |
| `chromeUtilityPssKb` | {'int': 4225} |
| `desktopPssKb` | {'int': 4225} |
| `hostPssKb` | {'int': 4225} |
| `initMode` | {'str': 4225} |
| `kind` | {'str': 4225} |
| `memAvailableKb` | {'int': 4225} |
| `memTotalKb` | {'int': 4225} |
| `memoryTuning` | {'bool': 4225} |
| `otherPssKb` | {'int': 4225} |
| `processes` | {'int': 4225} |
| `pssFallbackProcesses` | {'int': 4225} |
| `pssShmemKb` | {'int': 4225} |
| `shmemKb` | {'int': 4225} |
| `systemdProcesses` | {'int': 4225} |
| `systemdPssKb` | {'int': 4225} |
| `tmpfsDevShmKb` | {'int': 4225} |
| `tmpfsOtherKb` | {'int': 4225} |
| `tmpfsRunKb` | {'int': 4225} |
| `tmpfsRunUserKb` | {'int': 4225} |
| `tmpfsTailnetKb` | {'int': 4225} |
| `tmpfsTotalUsedKb` | {'int': 4225} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4225} |
| `boundedLogPssKb` | {'int': 4225} |
| `boxNodeOtherPssKb` | {'int': 4225} |
| `boxSystemPssKb` | {'int': 4225} |
| `cookiePersistPssKb` | {'int': 4225} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4225} |
| `desktopOtherPssKb` | {'int': 4225} |
| `egressTunnelPssKb` | {'int': 4225} |
| `execDaemonPrimaryPssKb` | {'int': 4225} |
| `execDaemonWindowProcesses` | {'int': 4225} |
| `execDaemonWindowPssKb` | {'int': 4225} |
| `exitWatchPssKb` | {'int': 4225} |
| `kind` | {'str': 4225} |
| `memoryTuning` | {'bool': 4225} |
| `memoryWatchPssKb` | {'int': 4225} |
| `picomPssKb` | {'int': 4225} |
| `playwrightServerPssKb` | {'int': 4225} |
| `playwrightWorkerPssKb` | {'int': 4225} |
| `sandHostPssKb` | {'int': 4225} |
| `sessionSyncPssKb` | {'int': 4225} |
| `storeFusePssKb` | {'int': 4225} |
| `supervisorPssKb` | {'int': 4225} |
| `systemdJournaldPssKb` | {'int': 4225} |
| `systemdOtherPssKb` | {'int': 4225} |
| `trustAnchorsPssKb` | {'int': 4225} |
| `uaGovernorPssKb` | {'int': 4225} |
| `unrecognizedNodeProcesses` | {'int': 4225} |
| `unrecognizedNodePssKb` | {'int': 4225} |
| `unrecognizedOtherPssKb` | {'int': 4225} |
| `webBotAuthPssKb` | {'int': 4225} |
| `websockifyPssKb` | {'int': 4225} |
| `windowRouterPssKb` | {'int': 4225} |
| `x11vncPssKb` | {'int': 4225} |
| `xfcePanelPssKb` | {'int': 4225} |
| `xfwm4PssKb` | {'int': 4225} |
| `xvfbPssKb` | {'int': 4225} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 898} |
| `kind` | {'str': 898} |
| `source` | {'str': 898} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4225 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
