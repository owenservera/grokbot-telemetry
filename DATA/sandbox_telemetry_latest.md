# sandbox_telemetry_parse — 2026-12-29 10:23:56 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1354697 lines=1930
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 874 |
| `process_role_sample` | 874 |
| `store_fuse_start` | 174 |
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
| `chromeBrowserPssKb` | {'int': 874} |
| `chromeGpuPssKb` | {'int': 874} |
| `chromeOtherPssKb` | {'int': 874} |
| `chromeProcesses` | {'int': 874} |
| `chromeProfiles` | {'int': 874} |
| `chromeRendererMaxPssKb` | {'int': 874} |
| `chromeRendererPssKb` | {'int': 874} |
| `chromeRenderers` | {'int': 874} |
| `chromeTabs` | {'int': 874} |
| `chromeTabsProbedProfiles` | {'int': 874} |
| `chromeUtilityPssKb` | {'int': 874} |
| `desktopPssKb` | {'int': 874} |
| `hostPssKb` | {'int': 874} |
| `initMode` | {'str': 874} |
| `kind` | {'str': 874} |
| `memAvailableKb` | {'int': 874} |
| `memTotalKb` | {'int': 874} |
| `memoryTuning` | {'bool': 874} |
| `otherPssKb` | {'int': 874} |
| `processes` | {'int': 874} |
| `pssFallbackProcesses` | {'int': 874} |
| `pssShmemKb` | {'int': 874} |
| `shmemKb` | {'int': 874} |
| `systemdProcesses` | {'int': 874} |
| `systemdPssKb` | {'int': 874} |
| `tmpfsDevShmKb` | {'int': 874} |
| `tmpfsOtherKb` | {'int': 874} |
| `tmpfsRunKb` | {'int': 874} |
| `tmpfsRunUserKb` | {'int': 874} |
| `tmpfsTailnetKb` | {'int': 874} |
| `tmpfsTotalUsedKb` | {'int': 874} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 874} |
| `boundedLogPssKb` | {'int': 874} |
| `boxNodeOtherPssKb` | {'int': 874} |
| `boxSystemPssKb` | {'int': 874} |
| `cookiePersistPssKb` | {'int': 874} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 874} |
| `desktopOtherPssKb` | {'int': 874} |
| `egressTunnelPssKb` | {'int': 874} |
| `execDaemonPrimaryPssKb` | {'int': 874} |
| `execDaemonWindowProcesses` | {'int': 874} |
| `execDaemonWindowPssKb` | {'int': 874} |
| `exitWatchPssKb` | {'int': 874} |
| `kind` | {'str': 874} |
| `memoryTuning` | {'bool': 874} |
| `memoryWatchPssKb` | {'int': 874} |
| `picomPssKb` | {'int': 874} |
| `playwrightServerPssKb` | {'int': 874} |
| `playwrightWorkerPssKb` | {'int': 874} |
| `sandHostPssKb` | {'int': 874} |
| `sessionSyncPssKb` | {'int': 874} |
| `storeFusePssKb` | {'int': 874} |
| `supervisorPssKb` | {'int': 874} |
| `systemdJournaldPssKb` | {'int': 874} |
| `systemdOtherPssKb` | {'int': 874} |
| `trustAnchorsPssKb` | {'int': 874} |
| `uaGovernorPssKb` | {'int': 874} |
| `unrecognizedNodeProcesses` | {'int': 874} |
| `unrecognizedNodePssKb` | {'int': 874} |
| `unrecognizedOtherPssKb` | {'int': 874} |
| `webBotAuthPssKb` | {'int': 874} |
| `websockifyPssKb` | {'int': 874} |
| `windowRouterPssKb` | {'int': 874} |
| `x11vncPssKb` | {'int': 874} |
| `xfcePanelPssKb` | {'int': 874} |
| `xfwm4PssKb` | {'int': 874} |
| `xvfbPssKb` | {'int': 874} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 174} |
| `kind` | {'str': 174} |
| `source` | {'str': 174} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=874 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
