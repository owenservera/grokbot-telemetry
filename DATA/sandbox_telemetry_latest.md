# sandbox_telemetry_parse — 2027-01-01 14:43:33 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6316060 lines=9026
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4074 |
| `process_role_sample` | 4074 |
| `store_fuse_start` | 866 |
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
| `chromeBrowserPssKb` | {'int': 4074} |
| `chromeGpuPssKb` | {'int': 4074} |
| `chromeOtherPssKb` | {'int': 4074} |
| `chromeProcesses` | {'int': 4074} |
| `chromeProfiles` | {'int': 4074} |
| `chromeRendererMaxPssKb` | {'int': 4074} |
| `chromeRendererPssKb` | {'int': 4074} |
| `chromeRenderers` | {'int': 4074} |
| `chromeTabs` | {'int': 4074} |
| `chromeTabsProbedProfiles` | {'int': 4074} |
| `chromeUtilityPssKb` | {'int': 4074} |
| `desktopPssKb` | {'int': 4074} |
| `hostPssKb` | {'int': 4074} |
| `initMode` | {'str': 4074} |
| `kind` | {'str': 4074} |
| `memAvailableKb` | {'int': 4074} |
| `memTotalKb` | {'int': 4074} |
| `memoryTuning` | {'bool': 4074} |
| `otherPssKb` | {'int': 4074} |
| `processes` | {'int': 4074} |
| `pssFallbackProcesses` | {'int': 4074} |
| `pssShmemKb` | {'int': 4074} |
| `shmemKb` | {'int': 4074} |
| `systemdProcesses` | {'int': 4074} |
| `systemdPssKb` | {'int': 4074} |
| `tmpfsDevShmKb` | {'int': 4074} |
| `tmpfsOtherKb` | {'int': 4074} |
| `tmpfsRunKb` | {'int': 4074} |
| `tmpfsRunUserKb` | {'int': 4074} |
| `tmpfsTailnetKb` | {'int': 4074} |
| `tmpfsTotalUsedKb` | {'int': 4074} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4074} |
| `boundedLogPssKb` | {'int': 4074} |
| `boxNodeOtherPssKb` | {'int': 4074} |
| `boxSystemPssKb` | {'int': 4074} |
| `cookiePersistPssKb` | {'int': 4074} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4074} |
| `desktopOtherPssKb` | {'int': 4074} |
| `egressTunnelPssKb` | {'int': 4074} |
| `execDaemonPrimaryPssKb` | {'int': 4074} |
| `execDaemonWindowProcesses` | {'int': 4074} |
| `execDaemonWindowPssKb` | {'int': 4074} |
| `exitWatchPssKb` | {'int': 4074} |
| `kind` | {'str': 4074} |
| `memoryTuning` | {'bool': 4074} |
| `memoryWatchPssKb` | {'int': 4074} |
| `picomPssKb` | {'int': 4074} |
| `playwrightServerPssKb` | {'int': 4074} |
| `playwrightWorkerPssKb` | {'int': 4074} |
| `sandHostPssKb` | {'int': 4074} |
| `sessionSyncPssKb` | {'int': 4074} |
| `storeFusePssKb` | {'int': 4074} |
| `supervisorPssKb` | {'int': 4074} |
| `systemdJournaldPssKb` | {'int': 4074} |
| `systemdOtherPssKb` | {'int': 4074} |
| `trustAnchorsPssKb` | {'int': 4074} |
| `uaGovernorPssKb` | {'int': 4074} |
| `unrecognizedNodeProcesses` | {'int': 4074} |
| `unrecognizedNodePssKb` | {'int': 4074} |
| `unrecognizedOtherPssKb` | {'int': 4074} |
| `webBotAuthPssKb` | {'int': 4074} |
| `websockifyPssKb` | {'int': 4074} |
| `windowRouterPssKb` | {'int': 4074} |
| `x11vncPssKb` | {'int': 4074} |
| `xfcePanelPssKb` | {'int': 4074} |
| `xfwm4PssKb` | {'int': 4074} |
| `xvfbPssKb` | {'int': 4074} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 866} |
| `kind` | {'str': 866} |
| `source` | {'str': 866} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4074 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
