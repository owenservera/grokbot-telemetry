# sandbox_telemetry_parse — 2026-12-31 15:13:56 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4830516 lines=6877
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3116 |
| `process_role_sample` | 3116 |
| `store_fuse_start` | 633 |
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
| `chromeBrowserPssKb` | {'int': 3116} |
| `chromeGpuPssKb` | {'int': 3116} |
| `chromeOtherPssKb` | {'int': 3116} |
| `chromeProcesses` | {'int': 3116} |
| `chromeProfiles` | {'int': 3116} |
| `chromeRendererMaxPssKb` | {'int': 3116} |
| `chromeRendererPssKb` | {'int': 3116} |
| `chromeRenderers` | {'int': 3116} |
| `chromeTabs` | {'int': 3116} |
| `chromeTabsProbedProfiles` | {'int': 3116} |
| `chromeUtilityPssKb` | {'int': 3116} |
| `desktopPssKb` | {'int': 3116} |
| `hostPssKb` | {'int': 3116} |
| `initMode` | {'str': 3116} |
| `kind` | {'str': 3116} |
| `memAvailableKb` | {'int': 3116} |
| `memTotalKb` | {'int': 3116} |
| `memoryTuning` | {'bool': 3116} |
| `otherPssKb` | {'int': 3116} |
| `processes` | {'int': 3116} |
| `pssFallbackProcesses` | {'int': 3116} |
| `pssShmemKb` | {'int': 3116} |
| `shmemKb` | {'int': 3116} |
| `systemdProcesses` | {'int': 3116} |
| `systemdPssKb` | {'int': 3116} |
| `tmpfsDevShmKb` | {'int': 3116} |
| `tmpfsOtherKb` | {'int': 3116} |
| `tmpfsRunKb` | {'int': 3116} |
| `tmpfsRunUserKb` | {'int': 3116} |
| `tmpfsTailnetKb` | {'int': 3116} |
| `tmpfsTotalUsedKb` | {'int': 3116} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3116} |
| `boundedLogPssKb` | {'int': 3116} |
| `boxNodeOtherPssKb` | {'int': 3116} |
| `boxSystemPssKb` | {'int': 3116} |
| `cookiePersistPssKb` | {'int': 3116} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3116} |
| `desktopOtherPssKb` | {'int': 3116} |
| `egressTunnelPssKb` | {'int': 3116} |
| `execDaemonPrimaryPssKb` | {'int': 3116} |
| `execDaemonWindowProcesses` | {'int': 3116} |
| `execDaemonWindowPssKb` | {'int': 3116} |
| `exitWatchPssKb` | {'int': 3116} |
| `kind` | {'str': 3116} |
| `memoryTuning` | {'bool': 3116} |
| `memoryWatchPssKb` | {'int': 3116} |
| `picomPssKb` | {'int': 3116} |
| `playwrightServerPssKb` | {'int': 3116} |
| `playwrightWorkerPssKb` | {'int': 3116} |
| `sandHostPssKb` | {'int': 3116} |
| `sessionSyncPssKb` | {'int': 3116} |
| `storeFusePssKb` | {'int': 3116} |
| `supervisorPssKb` | {'int': 3116} |
| `systemdJournaldPssKb` | {'int': 3116} |
| `systemdOtherPssKb` | {'int': 3116} |
| `trustAnchorsPssKb` | {'int': 3116} |
| `uaGovernorPssKb` | {'int': 3116} |
| `unrecognizedNodeProcesses` | {'int': 3116} |
| `unrecognizedNodePssKb` | {'int': 3116} |
| `unrecognizedOtherPssKb` | {'int': 3116} |
| `webBotAuthPssKb` | {'int': 3116} |
| `websockifyPssKb` | {'int': 3116} |
| `windowRouterPssKb` | {'int': 3116} |
| `x11vncPssKb` | {'int': 3116} |
| `xfcePanelPssKb` | {'int': 3116} |
| `xfwm4PssKb` | {'int': 3116} |
| `xvfbPssKb` | {'int': 3116} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 633} |
| `kind` | {'str': 633} |
| `source` | {'str': 633} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3116 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
