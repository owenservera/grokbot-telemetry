# sandbox_telemetry_parse — 2026-12-29 08:48:54 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1237230 lines=1766
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 798 |
| `process_role_sample` | 798 |
| `store_fuse_start` | 162 |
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
| `chromeBrowserPssKb` | {'int': 798} |
| `chromeGpuPssKb` | {'int': 798} |
| `chromeOtherPssKb` | {'int': 798} |
| `chromeProcesses` | {'int': 798} |
| `chromeProfiles` | {'int': 798} |
| `chromeRendererMaxPssKb` | {'int': 798} |
| `chromeRendererPssKb` | {'int': 798} |
| `chromeRenderers` | {'int': 798} |
| `chromeTabs` | {'int': 798} |
| `chromeTabsProbedProfiles` | {'int': 798} |
| `chromeUtilityPssKb` | {'int': 798} |
| `desktopPssKb` | {'int': 798} |
| `hostPssKb` | {'int': 798} |
| `initMode` | {'str': 798} |
| `kind` | {'str': 798} |
| `memAvailableKb` | {'int': 798} |
| `memTotalKb` | {'int': 798} |
| `memoryTuning` | {'bool': 798} |
| `otherPssKb` | {'int': 798} |
| `processes` | {'int': 798} |
| `pssFallbackProcesses` | {'int': 798} |
| `pssShmemKb` | {'int': 798} |
| `shmemKb` | {'int': 798} |
| `systemdProcesses` | {'int': 798} |
| `systemdPssKb` | {'int': 798} |
| `tmpfsDevShmKb` | {'int': 798} |
| `tmpfsOtherKb` | {'int': 798} |
| `tmpfsRunKb` | {'int': 798} |
| `tmpfsRunUserKb` | {'int': 798} |
| `tmpfsTailnetKb` | {'int': 798} |
| `tmpfsTotalUsedKb` | {'int': 798} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 798} |
| `boundedLogPssKb` | {'int': 798} |
| `boxNodeOtherPssKb` | {'int': 798} |
| `boxSystemPssKb` | {'int': 798} |
| `cookiePersistPssKb` | {'int': 798} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 798} |
| `desktopOtherPssKb` | {'int': 798} |
| `egressTunnelPssKb` | {'int': 798} |
| `execDaemonPrimaryPssKb` | {'int': 798} |
| `execDaemonWindowProcesses` | {'int': 798} |
| `execDaemonWindowPssKb` | {'int': 798} |
| `exitWatchPssKb` | {'int': 798} |
| `kind` | {'str': 798} |
| `memoryTuning` | {'bool': 798} |
| `memoryWatchPssKb` | {'int': 798} |
| `picomPssKb` | {'int': 798} |
| `playwrightServerPssKb` | {'int': 798} |
| `playwrightWorkerPssKb` | {'int': 798} |
| `sandHostPssKb` | {'int': 798} |
| `sessionSyncPssKb` | {'int': 798} |
| `storeFusePssKb` | {'int': 798} |
| `supervisorPssKb` | {'int': 798} |
| `systemdJournaldPssKb` | {'int': 798} |
| `systemdOtherPssKb` | {'int': 798} |
| `trustAnchorsPssKb` | {'int': 798} |
| `uaGovernorPssKb` | {'int': 798} |
| `unrecognizedNodeProcesses` | {'int': 798} |
| `unrecognizedNodePssKb` | {'int': 798} |
| `unrecognizedOtherPssKb` | {'int': 798} |
| `webBotAuthPssKb` | {'int': 798} |
| `websockifyPssKb` | {'int': 798} |
| `windowRouterPssKb` | {'int': 798} |
| `x11vncPssKb` | {'int': 798} |
| `xfcePanelPssKb` | {'int': 798} |
| `xfwm4PssKb` | {'int': 798} |
| `xvfbPssKb` | {'int': 798} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 162} |
| `kind` | {'str': 162} |
| `source` | {'str': 162} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=798 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
