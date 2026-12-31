# sandbox_telemetry_parse — 2026-12-31 09:44:54 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4464478 lines=6354
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2881 |
| `process_role_sample` | 2881 |
| `store_fuse_start` | 580 |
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
| `chromeBrowserPssKb` | {'int': 2881} |
| `chromeGpuPssKb` | {'int': 2881} |
| `chromeOtherPssKb` | {'int': 2881} |
| `chromeProcesses` | {'int': 2881} |
| `chromeProfiles` | {'int': 2881} |
| `chromeRendererMaxPssKb` | {'int': 2881} |
| `chromeRendererPssKb` | {'int': 2881} |
| `chromeRenderers` | {'int': 2881} |
| `chromeTabs` | {'int': 2881} |
| `chromeTabsProbedProfiles` | {'int': 2881} |
| `chromeUtilityPssKb` | {'int': 2881} |
| `desktopPssKb` | {'int': 2881} |
| `hostPssKb` | {'int': 2881} |
| `initMode` | {'str': 2881} |
| `kind` | {'str': 2881} |
| `memAvailableKb` | {'int': 2881} |
| `memTotalKb` | {'int': 2881} |
| `memoryTuning` | {'bool': 2881} |
| `otherPssKb` | {'int': 2881} |
| `processes` | {'int': 2881} |
| `pssFallbackProcesses` | {'int': 2881} |
| `pssShmemKb` | {'int': 2881} |
| `shmemKb` | {'int': 2881} |
| `systemdProcesses` | {'int': 2881} |
| `systemdPssKb` | {'int': 2881} |
| `tmpfsDevShmKb` | {'int': 2881} |
| `tmpfsOtherKb` | {'int': 2881} |
| `tmpfsRunKb` | {'int': 2881} |
| `tmpfsRunUserKb` | {'int': 2881} |
| `tmpfsTailnetKb` | {'int': 2881} |
| `tmpfsTotalUsedKb` | {'int': 2881} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2881} |
| `boundedLogPssKb` | {'int': 2881} |
| `boxNodeOtherPssKb` | {'int': 2881} |
| `boxSystemPssKb` | {'int': 2881} |
| `cookiePersistPssKb` | {'int': 2881} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2881} |
| `desktopOtherPssKb` | {'int': 2881} |
| `egressTunnelPssKb` | {'int': 2881} |
| `execDaemonPrimaryPssKb` | {'int': 2881} |
| `execDaemonWindowProcesses` | {'int': 2881} |
| `execDaemonWindowPssKb` | {'int': 2881} |
| `exitWatchPssKb` | {'int': 2881} |
| `kind` | {'str': 2881} |
| `memoryTuning` | {'bool': 2881} |
| `memoryWatchPssKb` | {'int': 2881} |
| `picomPssKb` | {'int': 2881} |
| `playwrightServerPssKb` | {'int': 2881} |
| `playwrightWorkerPssKb` | {'int': 2881} |
| `sandHostPssKb` | {'int': 2881} |
| `sessionSyncPssKb` | {'int': 2881} |
| `storeFusePssKb` | {'int': 2881} |
| `supervisorPssKb` | {'int': 2881} |
| `systemdJournaldPssKb` | {'int': 2881} |
| `systemdOtherPssKb` | {'int': 2881} |
| `trustAnchorsPssKb` | {'int': 2881} |
| `uaGovernorPssKb` | {'int': 2881} |
| `unrecognizedNodeProcesses` | {'int': 2881} |
| `unrecognizedNodePssKb` | {'int': 2881} |
| `unrecognizedOtherPssKb` | {'int': 2881} |
| `webBotAuthPssKb` | {'int': 2881} |
| `websockifyPssKb` | {'int': 2881} |
| `windowRouterPssKb` | {'int': 2881} |
| `x11vncPssKb` | {'int': 2881} |
| `xfcePanelPssKb` | {'int': 2881} |
| `xfwm4PssKb` | {'int': 2881} |
| `xvfbPssKb` | {'int': 2881} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 580} |
| `kind` | {'str': 580} |
| `source` | {'str': 580} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2881 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
