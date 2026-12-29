# sandbox_telemetry_parse — 2026-12-29 02:50:51 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=848443 lines=1214
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 547 |
| `process_role_sample` | 547 |
| `store_fuse_start` | 112 |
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
| `chromeBrowserPssKb` | {'int': 547} |
| `chromeGpuPssKb` | {'int': 547} |
| `chromeOtherPssKb` | {'int': 547} |
| `chromeProcesses` | {'int': 547} |
| `chromeProfiles` | {'int': 547} |
| `chromeRendererMaxPssKb` | {'int': 547} |
| `chromeRendererPssKb` | {'int': 547} |
| `chromeRenderers` | {'int': 547} |
| `chromeTabs` | {'int': 547} |
| `chromeTabsProbedProfiles` | {'int': 547} |
| `chromeUtilityPssKb` | {'int': 547} |
| `desktopPssKb` | {'int': 547} |
| `hostPssKb` | {'int': 547} |
| `initMode` | {'str': 547} |
| `kind` | {'str': 547} |
| `memAvailableKb` | {'int': 547} |
| `memTotalKb` | {'int': 547} |
| `memoryTuning` | {'bool': 547} |
| `otherPssKb` | {'int': 547} |
| `processes` | {'int': 547} |
| `pssFallbackProcesses` | {'int': 547} |
| `pssShmemKb` | {'int': 547} |
| `shmemKb` | {'int': 547} |
| `systemdProcesses` | {'int': 547} |
| `systemdPssKb` | {'int': 547} |
| `tmpfsDevShmKb` | {'int': 547} |
| `tmpfsOtherKb` | {'int': 547} |
| `tmpfsRunKb` | {'int': 547} |
| `tmpfsRunUserKb` | {'int': 547} |
| `tmpfsTailnetKb` | {'int': 547} |
| `tmpfsTotalUsedKb` | {'int': 547} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 547} |
| `boundedLogPssKb` | {'int': 547} |
| `boxNodeOtherPssKb` | {'int': 547} |
| `boxSystemPssKb` | {'int': 547} |
| `cookiePersistPssKb` | {'int': 547} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 547} |
| `desktopOtherPssKb` | {'int': 547} |
| `egressTunnelPssKb` | {'int': 547} |
| `execDaemonPrimaryPssKb` | {'int': 547} |
| `execDaemonWindowProcesses` | {'int': 547} |
| `execDaemonWindowPssKb` | {'int': 547} |
| `exitWatchPssKb` | {'int': 547} |
| `kind` | {'str': 547} |
| `memoryTuning` | {'bool': 547} |
| `memoryWatchPssKb` | {'int': 547} |
| `picomPssKb` | {'int': 547} |
| `playwrightServerPssKb` | {'int': 547} |
| `playwrightWorkerPssKb` | {'int': 547} |
| `sandHostPssKb` | {'int': 547} |
| `sessionSyncPssKb` | {'int': 547} |
| `storeFusePssKb` | {'int': 547} |
| `supervisorPssKb` | {'int': 547} |
| `systemdJournaldPssKb` | {'int': 547} |
| `systemdOtherPssKb` | {'int': 547} |
| `trustAnchorsPssKb` | {'int': 547} |
| `uaGovernorPssKb` | {'int': 547} |
| `unrecognizedNodeProcesses` | {'int': 547} |
| `unrecognizedNodePssKb` | {'int': 547} |
| `unrecognizedOtherPssKb` | {'int': 547} |
| `webBotAuthPssKb` | {'int': 547} |
| `websockifyPssKb` | {'int': 547} |
| `windowRouterPssKb` | {'int': 547} |
| `x11vncPssKb` | {'int': 547} |
| `xfcePanelPssKb` | {'int': 547} |
| `xfwm4PssKb` | {'int': 547} |
| `xvfbPssKb` | {'int': 547} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 112} |
| `kind` | {'str': 112} |
| `source` | {'str': 112} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=547 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
