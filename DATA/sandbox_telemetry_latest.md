# sandbox_telemetry_parse — 2027-01-01 01:38:32 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5485421 lines=7824
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3539 |
| `process_role_sample` | 3539 |
| `store_fuse_start` | 734 |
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
| `chromeBrowserPssKb` | {'int': 3539} |
| `chromeGpuPssKb` | {'int': 3539} |
| `chromeOtherPssKb` | {'int': 3539} |
| `chromeProcesses` | {'int': 3539} |
| `chromeProfiles` | {'int': 3539} |
| `chromeRendererMaxPssKb` | {'int': 3539} |
| `chromeRendererPssKb` | {'int': 3539} |
| `chromeRenderers` | {'int': 3539} |
| `chromeTabs` | {'int': 3539} |
| `chromeTabsProbedProfiles` | {'int': 3539} |
| `chromeUtilityPssKb` | {'int': 3539} |
| `desktopPssKb` | {'int': 3539} |
| `hostPssKb` | {'int': 3539} |
| `initMode` | {'str': 3539} |
| `kind` | {'str': 3539} |
| `memAvailableKb` | {'int': 3539} |
| `memTotalKb` | {'int': 3539} |
| `memoryTuning` | {'bool': 3539} |
| `otherPssKb` | {'int': 3539} |
| `processes` | {'int': 3539} |
| `pssFallbackProcesses` | {'int': 3539} |
| `pssShmemKb` | {'int': 3539} |
| `shmemKb` | {'int': 3539} |
| `systemdProcesses` | {'int': 3539} |
| `systemdPssKb` | {'int': 3539} |
| `tmpfsDevShmKb` | {'int': 3539} |
| `tmpfsOtherKb` | {'int': 3539} |
| `tmpfsRunKb` | {'int': 3539} |
| `tmpfsRunUserKb` | {'int': 3539} |
| `tmpfsTailnetKb` | {'int': 3539} |
| `tmpfsTotalUsedKb` | {'int': 3539} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3539} |
| `boundedLogPssKb` | {'int': 3539} |
| `boxNodeOtherPssKb` | {'int': 3539} |
| `boxSystemPssKb` | {'int': 3539} |
| `cookiePersistPssKb` | {'int': 3539} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3539} |
| `desktopOtherPssKb` | {'int': 3539} |
| `egressTunnelPssKb` | {'int': 3539} |
| `execDaemonPrimaryPssKb` | {'int': 3539} |
| `execDaemonWindowProcesses` | {'int': 3539} |
| `execDaemonWindowPssKb` | {'int': 3539} |
| `exitWatchPssKb` | {'int': 3539} |
| `kind` | {'str': 3539} |
| `memoryTuning` | {'bool': 3539} |
| `memoryWatchPssKb` | {'int': 3539} |
| `picomPssKb` | {'int': 3539} |
| `playwrightServerPssKb` | {'int': 3539} |
| `playwrightWorkerPssKb` | {'int': 3539} |
| `sandHostPssKb` | {'int': 3539} |
| `sessionSyncPssKb` | {'int': 3539} |
| `storeFusePssKb` | {'int': 3539} |
| `supervisorPssKb` | {'int': 3539} |
| `systemdJournaldPssKb` | {'int': 3539} |
| `systemdOtherPssKb` | {'int': 3539} |
| `trustAnchorsPssKb` | {'int': 3539} |
| `uaGovernorPssKb` | {'int': 3539} |
| `unrecognizedNodeProcesses` | {'int': 3539} |
| `unrecognizedNodePssKb` | {'int': 3539} |
| `unrecognizedOtherPssKb` | {'int': 3539} |
| `webBotAuthPssKb` | {'int': 3539} |
| `websockifyPssKb` | {'int': 3539} |
| `windowRouterPssKb` | {'int': 3539} |
| `x11vncPssKb` | {'int': 3539} |
| `xfcePanelPssKb` | {'int': 3539} |
| `xfwm4PssKb` | {'int': 3539} |
| `xvfbPssKb` | {'int': 3539} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 734} |
| `kind` | {'str': 734} |
| `source` | {'str': 734} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3539 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
