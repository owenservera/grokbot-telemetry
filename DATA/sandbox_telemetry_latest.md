# sandbox_telemetry_parse — 2026-12-29 04:09:43 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=932328 lines=1336
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 601 |
| `process_role_sample` | 601 |
| `store_fuse_start` | 126 |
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
| `chromeBrowserPssKb` | {'int': 601} |
| `chromeGpuPssKb` | {'int': 601} |
| `chromeOtherPssKb` | {'int': 601} |
| `chromeProcesses` | {'int': 601} |
| `chromeProfiles` | {'int': 601} |
| `chromeRendererMaxPssKb` | {'int': 601} |
| `chromeRendererPssKb` | {'int': 601} |
| `chromeRenderers` | {'int': 601} |
| `chromeTabs` | {'int': 601} |
| `chromeTabsProbedProfiles` | {'int': 601} |
| `chromeUtilityPssKb` | {'int': 601} |
| `desktopPssKb` | {'int': 601} |
| `hostPssKb` | {'int': 601} |
| `initMode` | {'str': 601} |
| `kind` | {'str': 601} |
| `memAvailableKb` | {'int': 601} |
| `memTotalKb` | {'int': 601} |
| `memoryTuning` | {'bool': 601} |
| `otherPssKb` | {'int': 601} |
| `processes` | {'int': 601} |
| `pssFallbackProcesses` | {'int': 601} |
| `pssShmemKb` | {'int': 601} |
| `shmemKb` | {'int': 601} |
| `systemdProcesses` | {'int': 601} |
| `systemdPssKb` | {'int': 601} |
| `tmpfsDevShmKb` | {'int': 601} |
| `tmpfsOtherKb` | {'int': 601} |
| `tmpfsRunKb` | {'int': 601} |
| `tmpfsRunUserKb` | {'int': 601} |
| `tmpfsTailnetKb` | {'int': 601} |
| `tmpfsTotalUsedKb` | {'int': 601} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 601} |
| `boundedLogPssKb` | {'int': 601} |
| `boxNodeOtherPssKb` | {'int': 601} |
| `boxSystemPssKb` | {'int': 601} |
| `cookiePersistPssKb` | {'int': 601} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 601} |
| `desktopOtherPssKb` | {'int': 601} |
| `egressTunnelPssKb` | {'int': 601} |
| `execDaemonPrimaryPssKb` | {'int': 601} |
| `execDaemonWindowProcesses` | {'int': 601} |
| `execDaemonWindowPssKb` | {'int': 601} |
| `exitWatchPssKb` | {'int': 601} |
| `kind` | {'str': 601} |
| `memoryTuning` | {'bool': 601} |
| `memoryWatchPssKb` | {'int': 601} |
| `picomPssKb` | {'int': 601} |
| `playwrightServerPssKb` | {'int': 601} |
| `playwrightWorkerPssKb` | {'int': 601} |
| `sandHostPssKb` | {'int': 601} |
| `sessionSyncPssKb` | {'int': 601} |
| `storeFusePssKb` | {'int': 601} |
| `supervisorPssKb` | {'int': 601} |
| `systemdJournaldPssKb` | {'int': 601} |
| `systemdOtherPssKb` | {'int': 601} |
| `trustAnchorsPssKb` | {'int': 601} |
| `uaGovernorPssKb` | {'int': 601} |
| `unrecognizedNodeProcesses` | {'int': 601} |
| `unrecognizedNodePssKb` | {'int': 601} |
| `unrecognizedOtherPssKb` | {'int': 601} |
| `webBotAuthPssKb` | {'int': 601} |
| `websockifyPssKb` | {'int': 601} |
| `windowRouterPssKb` | {'int': 601} |
| `x11vncPssKb` | {'int': 601} |
| `xfcePanelPssKb` | {'int': 601} |
| `xfwm4PssKb` | {'int': 601} |
| `xvfbPssKb` | {'int': 601} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 126} |
| `kind` | {'str': 126} |
| `source` | {'str': 126} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=601 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
