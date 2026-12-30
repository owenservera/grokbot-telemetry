# sandbox_telemetry_parse — 2026-12-30 07:06:09 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2740127 lines=3887
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1769 |
| `process_role_sample` | 1769 |
| `store_fuse_start` | 341 |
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
| `chromeBrowserPssKb` | {'int': 1769} |
| `chromeGpuPssKb` | {'int': 1769} |
| `chromeOtherPssKb` | {'int': 1769} |
| `chromeProcesses` | {'int': 1769} |
| `chromeProfiles` | {'int': 1769} |
| `chromeRendererMaxPssKb` | {'int': 1769} |
| `chromeRendererPssKb` | {'int': 1769} |
| `chromeRenderers` | {'int': 1769} |
| `chromeTabs` | {'int': 1769} |
| `chromeTabsProbedProfiles` | {'int': 1769} |
| `chromeUtilityPssKb` | {'int': 1769} |
| `desktopPssKb` | {'int': 1769} |
| `hostPssKb` | {'int': 1769} |
| `initMode` | {'str': 1769} |
| `kind` | {'str': 1769} |
| `memAvailableKb` | {'int': 1769} |
| `memTotalKb` | {'int': 1769} |
| `memoryTuning` | {'bool': 1769} |
| `otherPssKb` | {'int': 1769} |
| `processes` | {'int': 1769} |
| `pssFallbackProcesses` | {'int': 1769} |
| `pssShmemKb` | {'int': 1769} |
| `shmemKb` | {'int': 1769} |
| `systemdProcesses` | {'int': 1769} |
| `systemdPssKb` | {'int': 1769} |
| `tmpfsDevShmKb` | {'int': 1769} |
| `tmpfsOtherKb` | {'int': 1769} |
| `tmpfsRunKb` | {'int': 1769} |
| `tmpfsRunUserKb` | {'int': 1769} |
| `tmpfsTailnetKb` | {'int': 1769} |
| `tmpfsTotalUsedKb` | {'int': 1769} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1769} |
| `boundedLogPssKb` | {'int': 1769} |
| `boxNodeOtherPssKb` | {'int': 1769} |
| `boxSystemPssKb` | {'int': 1769} |
| `cookiePersistPssKb` | {'int': 1769} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1769} |
| `desktopOtherPssKb` | {'int': 1769} |
| `egressTunnelPssKb` | {'int': 1769} |
| `execDaemonPrimaryPssKb` | {'int': 1769} |
| `execDaemonWindowProcesses` | {'int': 1769} |
| `execDaemonWindowPssKb` | {'int': 1769} |
| `exitWatchPssKb` | {'int': 1769} |
| `kind` | {'str': 1769} |
| `memoryTuning` | {'bool': 1769} |
| `memoryWatchPssKb` | {'int': 1769} |
| `picomPssKb` | {'int': 1769} |
| `playwrightServerPssKb` | {'int': 1769} |
| `playwrightWorkerPssKb` | {'int': 1769} |
| `sandHostPssKb` | {'int': 1769} |
| `sessionSyncPssKb` | {'int': 1769} |
| `storeFusePssKb` | {'int': 1769} |
| `supervisorPssKb` | {'int': 1769} |
| `systemdJournaldPssKb` | {'int': 1769} |
| `systemdOtherPssKb` | {'int': 1769} |
| `trustAnchorsPssKb` | {'int': 1769} |
| `uaGovernorPssKb` | {'int': 1769} |
| `unrecognizedNodeProcesses` | {'int': 1769} |
| `unrecognizedNodePssKb` | {'int': 1769} |
| `unrecognizedOtherPssKb` | {'int': 1769} |
| `webBotAuthPssKb` | {'int': 1769} |
| `websockifyPssKb` | {'int': 1769} |
| `windowRouterPssKb` | {'int': 1769} |
| `x11vncPssKb` | {'int': 1769} |
| `xfcePanelPssKb` | {'int': 1769} |
| `xfwm4PssKb` | {'int': 1769} |
| `xvfbPssKb` | {'int': 1769} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 341} |
| `kind` | {'str': 341} |
| `source` | {'str': 341} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1769 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
