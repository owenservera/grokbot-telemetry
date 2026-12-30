# sandbox_telemetry_parse — 2026-12-30 06:43:10 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2719889 lines=3857
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1756 |
| `process_role_sample` | 1756 |
| `store_fuse_start` | 337 |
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
| `chromeBrowserPssKb` | {'int': 1756} |
| `chromeGpuPssKb` | {'int': 1756} |
| `chromeOtherPssKb` | {'int': 1756} |
| `chromeProcesses` | {'int': 1756} |
| `chromeProfiles` | {'int': 1756} |
| `chromeRendererMaxPssKb` | {'int': 1756} |
| `chromeRendererPssKb` | {'int': 1756} |
| `chromeRenderers` | {'int': 1756} |
| `chromeTabs` | {'int': 1756} |
| `chromeTabsProbedProfiles` | {'int': 1756} |
| `chromeUtilityPssKb` | {'int': 1756} |
| `desktopPssKb` | {'int': 1756} |
| `hostPssKb` | {'int': 1756} |
| `initMode` | {'str': 1756} |
| `kind` | {'str': 1756} |
| `memAvailableKb` | {'int': 1756} |
| `memTotalKb` | {'int': 1756} |
| `memoryTuning` | {'bool': 1756} |
| `otherPssKb` | {'int': 1756} |
| `processes` | {'int': 1756} |
| `pssFallbackProcesses` | {'int': 1756} |
| `pssShmemKb` | {'int': 1756} |
| `shmemKb` | {'int': 1756} |
| `systemdProcesses` | {'int': 1756} |
| `systemdPssKb` | {'int': 1756} |
| `tmpfsDevShmKb` | {'int': 1756} |
| `tmpfsOtherKb` | {'int': 1756} |
| `tmpfsRunKb` | {'int': 1756} |
| `tmpfsRunUserKb` | {'int': 1756} |
| `tmpfsTailnetKb` | {'int': 1756} |
| `tmpfsTotalUsedKb` | {'int': 1756} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1756} |
| `boundedLogPssKb` | {'int': 1756} |
| `boxNodeOtherPssKb` | {'int': 1756} |
| `boxSystemPssKb` | {'int': 1756} |
| `cookiePersistPssKb` | {'int': 1756} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1756} |
| `desktopOtherPssKb` | {'int': 1756} |
| `egressTunnelPssKb` | {'int': 1756} |
| `execDaemonPrimaryPssKb` | {'int': 1756} |
| `execDaemonWindowProcesses` | {'int': 1756} |
| `execDaemonWindowPssKb` | {'int': 1756} |
| `exitWatchPssKb` | {'int': 1756} |
| `kind` | {'str': 1756} |
| `memoryTuning` | {'bool': 1756} |
| `memoryWatchPssKb` | {'int': 1756} |
| `picomPssKb` | {'int': 1756} |
| `playwrightServerPssKb` | {'int': 1756} |
| `playwrightWorkerPssKb` | {'int': 1756} |
| `sandHostPssKb` | {'int': 1756} |
| `sessionSyncPssKb` | {'int': 1756} |
| `storeFusePssKb` | {'int': 1756} |
| `supervisorPssKb` | {'int': 1756} |
| `systemdJournaldPssKb` | {'int': 1756} |
| `systemdOtherPssKb` | {'int': 1756} |
| `trustAnchorsPssKb` | {'int': 1756} |
| `uaGovernorPssKb` | {'int': 1756} |
| `unrecognizedNodeProcesses` | {'int': 1756} |
| `unrecognizedNodePssKb` | {'int': 1756} |
| `unrecognizedOtherPssKb` | {'int': 1756} |
| `webBotAuthPssKb` | {'int': 1756} |
| `websockifyPssKb` | {'int': 1756} |
| `windowRouterPssKb` | {'int': 1756} |
| `x11vncPssKb` | {'int': 1756} |
| `xfcePanelPssKb` | {'int': 1756} |
| `xfwm4PssKb` | {'int': 1756} |
| `xvfbPssKb` | {'int': 1756} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 337} |
| `kind` | {'str': 337} |
| `source` | {'str': 337} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1756 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
