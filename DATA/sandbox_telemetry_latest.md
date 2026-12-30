# sandbox_telemetry_parse — 2026-12-30 03:15:23 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2469556 lines=3509
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1594 |
| `process_role_sample` | 1594 |
| `store_fuse_start` | 313 |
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
| `chromeBrowserPssKb` | {'int': 1594} |
| `chromeGpuPssKb` | {'int': 1594} |
| `chromeOtherPssKb` | {'int': 1594} |
| `chromeProcesses` | {'int': 1594} |
| `chromeProfiles` | {'int': 1594} |
| `chromeRendererMaxPssKb` | {'int': 1594} |
| `chromeRendererPssKb` | {'int': 1594} |
| `chromeRenderers` | {'int': 1594} |
| `chromeTabs` | {'int': 1594} |
| `chromeTabsProbedProfiles` | {'int': 1594} |
| `chromeUtilityPssKb` | {'int': 1594} |
| `desktopPssKb` | {'int': 1594} |
| `hostPssKb` | {'int': 1594} |
| `initMode` | {'str': 1594} |
| `kind` | {'str': 1594} |
| `memAvailableKb` | {'int': 1594} |
| `memTotalKb` | {'int': 1594} |
| `memoryTuning` | {'bool': 1594} |
| `otherPssKb` | {'int': 1594} |
| `processes` | {'int': 1594} |
| `pssFallbackProcesses` | {'int': 1594} |
| `pssShmemKb` | {'int': 1594} |
| `shmemKb` | {'int': 1594} |
| `systemdProcesses` | {'int': 1594} |
| `systemdPssKb` | {'int': 1594} |
| `tmpfsDevShmKb` | {'int': 1594} |
| `tmpfsOtherKb` | {'int': 1594} |
| `tmpfsRunKb` | {'int': 1594} |
| `tmpfsRunUserKb` | {'int': 1594} |
| `tmpfsTailnetKb` | {'int': 1594} |
| `tmpfsTotalUsedKb` | {'int': 1594} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1594} |
| `boundedLogPssKb` | {'int': 1594} |
| `boxNodeOtherPssKb` | {'int': 1594} |
| `boxSystemPssKb` | {'int': 1594} |
| `cookiePersistPssKb` | {'int': 1594} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1594} |
| `desktopOtherPssKb` | {'int': 1594} |
| `egressTunnelPssKb` | {'int': 1594} |
| `execDaemonPrimaryPssKb` | {'int': 1594} |
| `execDaemonWindowProcesses` | {'int': 1594} |
| `execDaemonWindowPssKb` | {'int': 1594} |
| `exitWatchPssKb` | {'int': 1594} |
| `kind` | {'str': 1594} |
| `memoryTuning` | {'bool': 1594} |
| `memoryWatchPssKb` | {'int': 1594} |
| `picomPssKb` | {'int': 1594} |
| `playwrightServerPssKb` | {'int': 1594} |
| `playwrightWorkerPssKb` | {'int': 1594} |
| `sandHostPssKb` | {'int': 1594} |
| `sessionSyncPssKb` | {'int': 1594} |
| `storeFusePssKb` | {'int': 1594} |
| `supervisorPssKb` | {'int': 1594} |
| `systemdJournaldPssKb` | {'int': 1594} |
| `systemdOtherPssKb` | {'int': 1594} |
| `trustAnchorsPssKb` | {'int': 1594} |
| `uaGovernorPssKb` | {'int': 1594} |
| `unrecognizedNodeProcesses` | {'int': 1594} |
| `unrecognizedNodePssKb` | {'int': 1594} |
| `unrecognizedOtherPssKb` | {'int': 1594} |
| `webBotAuthPssKb` | {'int': 1594} |
| `websockifyPssKb` | {'int': 1594} |
| `windowRouterPssKb` | {'int': 1594} |
| `x11vncPssKb` | {'int': 1594} |
| `xfcePanelPssKb` | {'int': 1594} |
| `xfwm4PssKb` | {'int': 1594} |
| `xvfbPssKb` | {'int': 1594} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 313} |
| `kind` | {'str': 313} |
| `source` | {'str': 313} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1594 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
