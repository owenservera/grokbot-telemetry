# sandbox_telemetry_parse — 2027-01-01 14:31:10 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6306701 lines=9012
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4068 |
| `process_role_sample` | 4068 |
| `store_fuse_start` | 864 |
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
| `chromeBrowserPssKb` | {'int': 4068} |
| `chromeGpuPssKb` | {'int': 4068} |
| `chromeOtherPssKb` | {'int': 4068} |
| `chromeProcesses` | {'int': 4068} |
| `chromeProfiles` | {'int': 4068} |
| `chromeRendererMaxPssKb` | {'int': 4068} |
| `chromeRendererPssKb` | {'int': 4068} |
| `chromeRenderers` | {'int': 4068} |
| `chromeTabs` | {'int': 4068} |
| `chromeTabsProbedProfiles` | {'int': 4068} |
| `chromeUtilityPssKb` | {'int': 4068} |
| `desktopPssKb` | {'int': 4068} |
| `hostPssKb` | {'int': 4068} |
| `initMode` | {'str': 4068} |
| `kind` | {'str': 4068} |
| `memAvailableKb` | {'int': 4068} |
| `memTotalKb` | {'int': 4068} |
| `memoryTuning` | {'bool': 4068} |
| `otherPssKb` | {'int': 4068} |
| `processes` | {'int': 4068} |
| `pssFallbackProcesses` | {'int': 4068} |
| `pssShmemKb` | {'int': 4068} |
| `shmemKb` | {'int': 4068} |
| `systemdProcesses` | {'int': 4068} |
| `systemdPssKb` | {'int': 4068} |
| `tmpfsDevShmKb` | {'int': 4068} |
| `tmpfsOtherKb` | {'int': 4068} |
| `tmpfsRunKb` | {'int': 4068} |
| `tmpfsRunUserKb` | {'int': 4068} |
| `tmpfsTailnetKb` | {'int': 4068} |
| `tmpfsTotalUsedKb` | {'int': 4068} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4068} |
| `boundedLogPssKb` | {'int': 4068} |
| `boxNodeOtherPssKb` | {'int': 4068} |
| `boxSystemPssKb` | {'int': 4068} |
| `cookiePersistPssKb` | {'int': 4068} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4068} |
| `desktopOtherPssKb` | {'int': 4068} |
| `egressTunnelPssKb` | {'int': 4068} |
| `execDaemonPrimaryPssKb` | {'int': 4068} |
| `execDaemonWindowProcesses` | {'int': 4068} |
| `execDaemonWindowPssKb` | {'int': 4068} |
| `exitWatchPssKb` | {'int': 4068} |
| `kind` | {'str': 4068} |
| `memoryTuning` | {'bool': 4068} |
| `memoryWatchPssKb` | {'int': 4068} |
| `picomPssKb` | {'int': 4068} |
| `playwrightServerPssKb` | {'int': 4068} |
| `playwrightWorkerPssKb` | {'int': 4068} |
| `sandHostPssKb` | {'int': 4068} |
| `sessionSyncPssKb` | {'int': 4068} |
| `storeFusePssKb` | {'int': 4068} |
| `supervisorPssKb` | {'int': 4068} |
| `systemdJournaldPssKb` | {'int': 4068} |
| `systemdOtherPssKb` | {'int': 4068} |
| `trustAnchorsPssKb` | {'int': 4068} |
| `uaGovernorPssKb` | {'int': 4068} |
| `unrecognizedNodeProcesses` | {'int': 4068} |
| `unrecognizedNodePssKb` | {'int': 4068} |
| `unrecognizedOtherPssKb` | {'int': 4068} |
| `webBotAuthPssKb` | {'int': 4068} |
| `websockifyPssKb` | {'int': 4068} |
| `windowRouterPssKb` | {'int': 4068} |
| `x11vncPssKb` | {'int': 4068} |
| `xfcePanelPssKb` | {'int': 4068} |
| `xfwm4PssKb` | {'int': 4068} |
| `xvfbPssKb` | {'int': 4068} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 864} |
| `kind` | {'str': 864} |
| `source` | {'str': 864} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4068 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
