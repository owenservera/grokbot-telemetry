# sandbox_telemetry_parse — 2026-12-30 08:17:36 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2823721 lines=4005
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1823 |
| `process_role_sample` | 1823 |
| `store_fuse_start` | 351 |
| `boot_stage` | 4 |
| `egress_tunnel` | 3 |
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
| `attempt` | {'int': 3} |
| `exitStatus` | {'int': 1} |
| `kind` | {'str': 3} |
| `outcome` | {'str': 3} |
| `runtimeS` | {'int': 1} |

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
| `chromeBrowserPssKb` | {'int': 1823} |
| `chromeGpuPssKb` | {'int': 1823} |
| `chromeOtherPssKb` | {'int': 1823} |
| `chromeProcesses` | {'int': 1823} |
| `chromeProfiles` | {'int': 1823} |
| `chromeRendererMaxPssKb` | {'int': 1823} |
| `chromeRendererPssKb` | {'int': 1823} |
| `chromeRenderers` | {'int': 1823} |
| `chromeTabs` | {'int': 1823} |
| `chromeTabsProbedProfiles` | {'int': 1823} |
| `chromeUtilityPssKb` | {'int': 1823} |
| `desktopPssKb` | {'int': 1823} |
| `hostPssKb` | {'int': 1823} |
| `initMode` | {'str': 1823} |
| `kind` | {'str': 1823} |
| `memAvailableKb` | {'int': 1823} |
| `memTotalKb` | {'int': 1823} |
| `memoryTuning` | {'bool': 1823} |
| `otherPssKb` | {'int': 1823} |
| `processes` | {'int': 1823} |
| `pssFallbackProcesses` | {'int': 1823} |
| `pssShmemKb` | {'int': 1823} |
| `shmemKb` | {'int': 1823} |
| `systemdProcesses` | {'int': 1823} |
| `systemdPssKb` | {'int': 1823} |
| `tmpfsDevShmKb` | {'int': 1823} |
| `tmpfsOtherKb` | {'int': 1823} |
| `tmpfsRunKb` | {'int': 1823} |
| `tmpfsRunUserKb` | {'int': 1823} |
| `tmpfsTailnetKb` | {'int': 1823} |
| `tmpfsTotalUsedKb` | {'int': 1823} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1823} |
| `boundedLogPssKb` | {'int': 1823} |
| `boxNodeOtherPssKb` | {'int': 1823} |
| `boxSystemPssKb` | {'int': 1823} |
| `cookiePersistPssKb` | {'int': 1823} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1823} |
| `desktopOtherPssKb` | {'int': 1823} |
| `egressTunnelPssKb` | {'int': 1823} |
| `execDaemonPrimaryPssKb` | {'int': 1823} |
| `execDaemonWindowProcesses` | {'int': 1823} |
| `execDaemonWindowPssKb` | {'int': 1823} |
| `exitWatchPssKb` | {'int': 1823} |
| `kind` | {'str': 1823} |
| `memoryTuning` | {'bool': 1823} |
| `memoryWatchPssKb` | {'int': 1823} |
| `picomPssKb` | {'int': 1823} |
| `playwrightServerPssKb` | {'int': 1823} |
| `playwrightWorkerPssKb` | {'int': 1823} |
| `sandHostPssKb` | {'int': 1823} |
| `sessionSyncPssKb` | {'int': 1823} |
| `storeFusePssKb` | {'int': 1823} |
| `supervisorPssKb` | {'int': 1823} |
| `systemdJournaldPssKb` | {'int': 1823} |
| `systemdOtherPssKb` | {'int': 1823} |
| `trustAnchorsPssKb` | {'int': 1823} |
| `uaGovernorPssKb` | {'int': 1823} |
| `unrecognizedNodeProcesses` | {'int': 1823} |
| `unrecognizedNodePssKb` | {'int': 1823} |
| `unrecognizedOtherPssKb` | {'int': 1823} |
| `webBotAuthPssKb` | {'int': 1823} |
| `websockifyPssKb` | {'int': 1823} |
| `windowRouterPssKb` | {'int': 1823} |
| `x11vncPssKb` | {'int': 1823} |
| `xfcePanelPssKb` | {'int': 1823} |
| `xfwm4PssKb` | {'int': 1823} |
| `xvfbPssKb` | {'int': 1823} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 351} |
| `kind` | {'str': 351} |
| `source` | {'str': 351} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1823 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
