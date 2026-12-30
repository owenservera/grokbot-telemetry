# sandbox_telemetry_parse — 2026-12-30 12:14:17 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3071875 lines=4360
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1983 |
| `process_role_sample` | 1983 |
| `store_fuse_start` | 386 |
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
| `chromeBrowserPssKb` | {'int': 1983} |
| `chromeGpuPssKb` | {'int': 1983} |
| `chromeOtherPssKb` | {'int': 1983} |
| `chromeProcesses` | {'int': 1983} |
| `chromeProfiles` | {'int': 1983} |
| `chromeRendererMaxPssKb` | {'int': 1983} |
| `chromeRendererPssKb` | {'int': 1983} |
| `chromeRenderers` | {'int': 1983} |
| `chromeTabs` | {'int': 1983} |
| `chromeTabsProbedProfiles` | {'int': 1983} |
| `chromeUtilityPssKb` | {'int': 1983} |
| `desktopPssKb` | {'int': 1983} |
| `hostPssKb` | {'int': 1983} |
| `initMode` | {'str': 1983} |
| `kind` | {'str': 1983} |
| `memAvailableKb` | {'int': 1983} |
| `memTotalKb` | {'int': 1983} |
| `memoryTuning` | {'bool': 1983} |
| `otherPssKb` | {'int': 1983} |
| `processes` | {'int': 1983} |
| `pssFallbackProcesses` | {'int': 1983} |
| `pssShmemKb` | {'int': 1983} |
| `shmemKb` | {'int': 1983} |
| `systemdProcesses` | {'int': 1983} |
| `systemdPssKb` | {'int': 1983} |
| `tmpfsDevShmKb` | {'int': 1983} |
| `tmpfsOtherKb` | {'int': 1983} |
| `tmpfsRunKb` | {'int': 1983} |
| `tmpfsRunUserKb` | {'int': 1983} |
| `tmpfsTailnetKb` | {'int': 1983} |
| `tmpfsTotalUsedKb` | {'int': 1983} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1983} |
| `boundedLogPssKb` | {'int': 1983} |
| `boxNodeOtherPssKb` | {'int': 1983} |
| `boxSystemPssKb` | {'int': 1983} |
| `cookiePersistPssKb` | {'int': 1983} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1983} |
| `desktopOtherPssKb` | {'int': 1983} |
| `egressTunnelPssKb` | {'int': 1983} |
| `execDaemonPrimaryPssKb` | {'int': 1983} |
| `execDaemonWindowProcesses` | {'int': 1983} |
| `execDaemonWindowPssKb` | {'int': 1983} |
| `exitWatchPssKb` | {'int': 1983} |
| `kind` | {'str': 1983} |
| `memoryTuning` | {'bool': 1983} |
| `memoryWatchPssKb` | {'int': 1983} |
| `picomPssKb` | {'int': 1983} |
| `playwrightServerPssKb` | {'int': 1983} |
| `playwrightWorkerPssKb` | {'int': 1983} |
| `sandHostPssKb` | {'int': 1983} |
| `sessionSyncPssKb` | {'int': 1983} |
| `storeFusePssKb` | {'int': 1983} |
| `supervisorPssKb` | {'int': 1983} |
| `systemdJournaldPssKb` | {'int': 1983} |
| `systemdOtherPssKb` | {'int': 1983} |
| `trustAnchorsPssKb` | {'int': 1983} |
| `uaGovernorPssKb` | {'int': 1983} |
| `unrecognizedNodeProcesses` | {'int': 1983} |
| `unrecognizedNodePssKb` | {'int': 1983} |
| `unrecognizedOtherPssKb` | {'int': 1983} |
| `webBotAuthPssKb` | {'int': 1983} |
| `websockifyPssKb` | {'int': 1983} |
| `windowRouterPssKb` | {'int': 1983} |
| `x11vncPssKb` | {'int': 1983} |
| `xfcePanelPssKb` | {'int': 1983} |
| `xfwm4PssKb` | {'int': 1983} |
| `xvfbPssKb` | {'int': 1983} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 386} |
| `kind` | {'str': 386} |
| `source` | {'str': 386} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1983 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
