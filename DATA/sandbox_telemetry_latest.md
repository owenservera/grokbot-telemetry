# sandbox_telemetry_parse — 2027-01-01 16:14:40 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6427315 lines=9181
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4146 |
| `process_role_sample` | 4146 |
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
| `chromeBrowserPssKb` | {'int': 4146} |
| `chromeGpuPssKb` | {'int': 4146} |
| `chromeOtherPssKb` | {'int': 4146} |
| `chromeProcesses` | {'int': 4146} |
| `chromeProfiles` | {'int': 4146} |
| `chromeRendererMaxPssKb` | {'int': 4146} |
| `chromeRendererPssKb` | {'int': 4146} |
| `chromeRenderers` | {'int': 4146} |
| `chromeTabs` | {'int': 4146} |
| `chromeTabsProbedProfiles` | {'int': 4146} |
| `chromeUtilityPssKb` | {'int': 4146} |
| `desktopPssKb` | {'int': 4146} |
| `hostPssKb` | {'int': 4146} |
| `initMode` | {'str': 4146} |
| `kind` | {'str': 4146} |
| `memAvailableKb` | {'int': 4146} |
| `memTotalKb` | {'int': 4146} |
| `memoryTuning` | {'bool': 4146} |
| `otherPssKb` | {'int': 4146} |
| `processes` | {'int': 4146} |
| `pssFallbackProcesses` | {'int': 4146} |
| `pssShmemKb` | {'int': 4146} |
| `shmemKb` | {'int': 4146} |
| `systemdProcesses` | {'int': 4146} |
| `systemdPssKb` | {'int': 4146} |
| `tmpfsDevShmKb` | {'int': 4146} |
| `tmpfsOtherKb` | {'int': 4146} |
| `tmpfsRunKb` | {'int': 4146} |
| `tmpfsRunUserKb` | {'int': 4146} |
| `tmpfsTailnetKb` | {'int': 4146} |
| `tmpfsTotalUsedKb` | {'int': 4146} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4146} |
| `boundedLogPssKb` | {'int': 4146} |
| `boxNodeOtherPssKb` | {'int': 4146} |
| `boxSystemPssKb` | {'int': 4146} |
| `cookiePersistPssKb` | {'int': 4146} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4146} |
| `desktopOtherPssKb` | {'int': 4146} |
| `egressTunnelPssKb` | {'int': 4146} |
| `execDaemonPrimaryPssKb` | {'int': 4146} |
| `execDaemonWindowProcesses` | {'int': 4146} |
| `execDaemonWindowPssKb` | {'int': 4146} |
| `exitWatchPssKb` | {'int': 4146} |
| `kind` | {'str': 4146} |
| `memoryTuning` | {'bool': 4146} |
| `memoryWatchPssKb` | {'int': 4146} |
| `picomPssKb` | {'int': 4146} |
| `playwrightServerPssKb` | {'int': 4146} |
| `playwrightWorkerPssKb` | {'int': 4146} |
| `sandHostPssKb` | {'int': 4146} |
| `sessionSyncPssKb` | {'int': 4146} |
| `storeFusePssKb` | {'int': 4146} |
| `supervisorPssKb` | {'int': 4146} |
| `systemdJournaldPssKb` | {'int': 4146} |
| `systemdOtherPssKb` | {'int': 4146} |
| `trustAnchorsPssKb` | {'int': 4146} |
| `uaGovernorPssKb` | {'int': 4146} |
| `unrecognizedNodeProcesses` | {'int': 4146} |
| `unrecognizedNodePssKb` | {'int': 4146} |
| `unrecognizedOtherPssKb` | {'int': 4146} |
| `webBotAuthPssKb` | {'int': 4146} |
| `websockifyPssKb` | {'int': 4146} |
| `windowRouterPssKb` | {'int': 4146} |
| `x11vncPssKb` | {'int': 4146} |
| `xfcePanelPssKb` | {'int': 4146} |
| `xfwm4PssKb` | {'int': 4146} |
| `xvfbPssKb` | {'int': 4146} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 877} |
| `kind` | {'str': 877} |
| `source` | {'str': 877} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4146 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
