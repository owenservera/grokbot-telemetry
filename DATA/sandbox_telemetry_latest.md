# sandbox_telemetry_parse — 2026-12-29 07:18:27 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1155025 lines=1648
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 745 |
| `process_role_sample` | 745 |
| `store_fuse_start` | 150 |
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
| `chromeBrowserPssKb` | {'int': 745} |
| `chromeGpuPssKb` | {'int': 745} |
| `chromeOtherPssKb` | {'int': 745} |
| `chromeProcesses` | {'int': 745} |
| `chromeProfiles` | {'int': 745} |
| `chromeRendererMaxPssKb` | {'int': 745} |
| `chromeRendererPssKb` | {'int': 745} |
| `chromeRenderers` | {'int': 745} |
| `chromeTabs` | {'int': 745} |
| `chromeTabsProbedProfiles` | {'int': 745} |
| `chromeUtilityPssKb` | {'int': 745} |
| `desktopPssKb` | {'int': 745} |
| `hostPssKb` | {'int': 745} |
| `initMode` | {'str': 745} |
| `kind` | {'str': 745} |
| `memAvailableKb` | {'int': 745} |
| `memTotalKb` | {'int': 745} |
| `memoryTuning` | {'bool': 745} |
| `otherPssKb` | {'int': 745} |
| `processes` | {'int': 745} |
| `pssFallbackProcesses` | {'int': 745} |
| `pssShmemKb` | {'int': 745} |
| `shmemKb` | {'int': 745} |
| `systemdProcesses` | {'int': 745} |
| `systemdPssKb` | {'int': 745} |
| `tmpfsDevShmKb` | {'int': 745} |
| `tmpfsOtherKb` | {'int': 745} |
| `tmpfsRunKb` | {'int': 745} |
| `tmpfsRunUserKb` | {'int': 745} |
| `tmpfsTailnetKb` | {'int': 745} |
| `tmpfsTotalUsedKb` | {'int': 745} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 745} |
| `boundedLogPssKb` | {'int': 745} |
| `boxNodeOtherPssKb` | {'int': 745} |
| `boxSystemPssKb` | {'int': 745} |
| `cookiePersistPssKb` | {'int': 745} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 745} |
| `desktopOtherPssKb` | {'int': 745} |
| `egressTunnelPssKb` | {'int': 745} |
| `execDaemonPrimaryPssKb` | {'int': 745} |
| `execDaemonWindowProcesses` | {'int': 745} |
| `execDaemonWindowPssKb` | {'int': 745} |
| `exitWatchPssKb` | {'int': 745} |
| `kind` | {'str': 745} |
| `memoryTuning` | {'bool': 745} |
| `memoryWatchPssKb` | {'int': 745} |
| `picomPssKb` | {'int': 745} |
| `playwrightServerPssKb` | {'int': 745} |
| `playwrightWorkerPssKb` | {'int': 745} |
| `sandHostPssKb` | {'int': 745} |
| `sessionSyncPssKb` | {'int': 745} |
| `storeFusePssKb` | {'int': 745} |
| `supervisorPssKb` | {'int': 745} |
| `systemdJournaldPssKb` | {'int': 745} |
| `systemdOtherPssKb` | {'int': 745} |
| `trustAnchorsPssKb` | {'int': 745} |
| `uaGovernorPssKb` | {'int': 745} |
| `unrecognizedNodeProcesses` | {'int': 745} |
| `unrecognizedNodePssKb` | {'int': 745} |
| `unrecognizedOtherPssKb` | {'int': 745} |
| `webBotAuthPssKb` | {'int': 745} |
| `websockifyPssKb` | {'int': 745} |
| `windowRouterPssKb` | {'int': 745} |
| `x11vncPssKb` | {'int': 745} |
| `xfcePanelPssKb` | {'int': 745} |
| `xfwm4PssKb` | {'int': 745} |
| `xvfbPssKb` | {'int': 745} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 150} |
| `kind` | {'str': 150} |
| `source` | {'str': 150} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=745 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
