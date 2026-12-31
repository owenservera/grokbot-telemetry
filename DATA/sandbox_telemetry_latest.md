# sandbox_telemetry_parse — 2026-12-31 05:27:47 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4194720 lines=5969
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2707 |
| `process_role_sample` | 2707 |
| `store_fuse_start` | 543 |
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
| `chromeBrowserPssKb` | {'int': 2707} |
| `chromeGpuPssKb` | {'int': 2707} |
| `chromeOtherPssKb` | {'int': 2707} |
| `chromeProcesses` | {'int': 2707} |
| `chromeProfiles` | {'int': 2707} |
| `chromeRendererMaxPssKb` | {'int': 2707} |
| `chromeRendererPssKb` | {'int': 2707} |
| `chromeRenderers` | {'int': 2707} |
| `chromeTabs` | {'int': 2707} |
| `chromeTabsProbedProfiles` | {'int': 2707} |
| `chromeUtilityPssKb` | {'int': 2707} |
| `desktopPssKb` | {'int': 2707} |
| `hostPssKb` | {'int': 2707} |
| `initMode` | {'str': 2707} |
| `kind` | {'str': 2707} |
| `memAvailableKb` | {'int': 2707} |
| `memTotalKb` | {'int': 2707} |
| `memoryTuning` | {'bool': 2707} |
| `otherPssKb` | {'int': 2707} |
| `processes` | {'int': 2707} |
| `pssFallbackProcesses` | {'int': 2707} |
| `pssShmemKb` | {'int': 2707} |
| `shmemKb` | {'int': 2707} |
| `systemdProcesses` | {'int': 2707} |
| `systemdPssKb` | {'int': 2707} |
| `tmpfsDevShmKb` | {'int': 2707} |
| `tmpfsOtherKb` | {'int': 2707} |
| `tmpfsRunKb` | {'int': 2707} |
| `tmpfsRunUserKb` | {'int': 2707} |
| `tmpfsTailnetKb` | {'int': 2707} |
| `tmpfsTotalUsedKb` | {'int': 2707} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2707} |
| `boundedLogPssKb` | {'int': 2707} |
| `boxNodeOtherPssKb` | {'int': 2707} |
| `boxSystemPssKb` | {'int': 2707} |
| `cookiePersistPssKb` | {'int': 2707} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2707} |
| `desktopOtherPssKb` | {'int': 2707} |
| `egressTunnelPssKb` | {'int': 2707} |
| `execDaemonPrimaryPssKb` | {'int': 2707} |
| `execDaemonWindowProcesses` | {'int': 2707} |
| `execDaemonWindowPssKb` | {'int': 2707} |
| `exitWatchPssKb` | {'int': 2707} |
| `kind` | {'str': 2707} |
| `memoryTuning` | {'bool': 2707} |
| `memoryWatchPssKb` | {'int': 2707} |
| `picomPssKb` | {'int': 2707} |
| `playwrightServerPssKb` | {'int': 2707} |
| `playwrightWorkerPssKb` | {'int': 2707} |
| `sandHostPssKb` | {'int': 2707} |
| `sessionSyncPssKb` | {'int': 2707} |
| `storeFusePssKb` | {'int': 2707} |
| `supervisorPssKb` | {'int': 2707} |
| `systemdJournaldPssKb` | {'int': 2707} |
| `systemdOtherPssKb` | {'int': 2707} |
| `trustAnchorsPssKb` | {'int': 2707} |
| `uaGovernorPssKb` | {'int': 2707} |
| `unrecognizedNodeProcesses` | {'int': 2707} |
| `unrecognizedNodePssKb` | {'int': 2707} |
| `unrecognizedOtherPssKb` | {'int': 2707} |
| `webBotAuthPssKb` | {'int': 2707} |
| `websockifyPssKb` | {'int': 2707} |
| `windowRouterPssKb` | {'int': 2707} |
| `x11vncPssKb` | {'int': 2707} |
| `xfcePanelPssKb` | {'int': 2707} |
| `xfwm4PssKb` | {'int': 2707} |
| `xvfbPssKb` | {'int': 2707} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 543} |
| `kind` | {'str': 543} |
| `source` | {'str': 543} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2707 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
