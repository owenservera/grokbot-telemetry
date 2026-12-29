# sandbox_telemetry_parse — 2026-12-29 05:05:32 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1010869 lines=1442
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 652 |
| `process_role_sample` | 652 |
| `store_fuse_start` | 130 |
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
| `chromeBrowserPssKb` | {'int': 652} |
| `chromeGpuPssKb` | {'int': 652} |
| `chromeOtherPssKb` | {'int': 652} |
| `chromeProcesses` | {'int': 652} |
| `chromeProfiles` | {'int': 652} |
| `chromeRendererMaxPssKb` | {'int': 652} |
| `chromeRendererPssKb` | {'int': 652} |
| `chromeRenderers` | {'int': 652} |
| `chromeTabs` | {'int': 652} |
| `chromeTabsProbedProfiles` | {'int': 652} |
| `chromeUtilityPssKb` | {'int': 652} |
| `desktopPssKb` | {'int': 652} |
| `hostPssKb` | {'int': 652} |
| `initMode` | {'str': 652} |
| `kind` | {'str': 652} |
| `memAvailableKb` | {'int': 652} |
| `memTotalKb` | {'int': 652} |
| `memoryTuning` | {'bool': 652} |
| `otherPssKb` | {'int': 652} |
| `processes` | {'int': 652} |
| `pssFallbackProcesses` | {'int': 652} |
| `pssShmemKb` | {'int': 652} |
| `shmemKb` | {'int': 652} |
| `systemdProcesses` | {'int': 652} |
| `systemdPssKb` | {'int': 652} |
| `tmpfsDevShmKb` | {'int': 652} |
| `tmpfsOtherKb` | {'int': 652} |
| `tmpfsRunKb` | {'int': 652} |
| `tmpfsRunUserKb` | {'int': 652} |
| `tmpfsTailnetKb` | {'int': 652} |
| `tmpfsTotalUsedKb` | {'int': 652} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 652} |
| `boundedLogPssKb` | {'int': 652} |
| `boxNodeOtherPssKb` | {'int': 652} |
| `boxSystemPssKb` | {'int': 652} |
| `cookiePersistPssKb` | {'int': 652} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 652} |
| `desktopOtherPssKb` | {'int': 652} |
| `egressTunnelPssKb` | {'int': 652} |
| `execDaemonPrimaryPssKb` | {'int': 652} |
| `execDaemonWindowProcesses` | {'int': 652} |
| `execDaemonWindowPssKb` | {'int': 652} |
| `exitWatchPssKb` | {'int': 652} |
| `kind` | {'str': 652} |
| `memoryTuning` | {'bool': 652} |
| `memoryWatchPssKb` | {'int': 652} |
| `picomPssKb` | {'int': 652} |
| `playwrightServerPssKb` | {'int': 652} |
| `playwrightWorkerPssKb` | {'int': 652} |
| `sandHostPssKb` | {'int': 652} |
| `sessionSyncPssKb` | {'int': 652} |
| `storeFusePssKb` | {'int': 652} |
| `supervisorPssKb` | {'int': 652} |
| `systemdJournaldPssKb` | {'int': 652} |
| `systemdOtherPssKb` | {'int': 652} |
| `trustAnchorsPssKb` | {'int': 652} |
| `uaGovernorPssKb` | {'int': 652} |
| `unrecognizedNodeProcesses` | {'int': 652} |
| `unrecognizedNodePssKb` | {'int': 652} |
| `unrecognizedOtherPssKb` | {'int': 652} |
| `webBotAuthPssKb` | {'int': 652} |
| `websockifyPssKb` | {'int': 652} |
| `windowRouterPssKb` | {'int': 652} |
| `x11vncPssKb` | {'int': 652} |
| `xfcePanelPssKb` | {'int': 652} |
| `xfwm4PssKb` | {'int': 652} |
| `xvfbPssKb` | {'int': 652} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 130} |
| `kind` | {'str': 130} |
| `source` | {'str': 130} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=652 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
