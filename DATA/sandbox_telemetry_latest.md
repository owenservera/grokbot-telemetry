# sandbox_telemetry_parse — 2026-12-29 04:53:03 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=995385 lines=1420
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 642 |
| `process_role_sample` | 642 |
| `store_fuse_start` | 128 |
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
| `chromeBrowserPssKb` | {'int': 642} |
| `chromeGpuPssKb` | {'int': 642} |
| `chromeOtherPssKb` | {'int': 642} |
| `chromeProcesses` | {'int': 642} |
| `chromeProfiles` | {'int': 642} |
| `chromeRendererMaxPssKb` | {'int': 642} |
| `chromeRendererPssKb` | {'int': 642} |
| `chromeRenderers` | {'int': 642} |
| `chromeTabs` | {'int': 642} |
| `chromeTabsProbedProfiles` | {'int': 642} |
| `chromeUtilityPssKb` | {'int': 642} |
| `desktopPssKb` | {'int': 642} |
| `hostPssKb` | {'int': 642} |
| `initMode` | {'str': 642} |
| `kind` | {'str': 642} |
| `memAvailableKb` | {'int': 642} |
| `memTotalKb` | {'int': 642} |
| `memoryTuning` | {'bool': 642} |
| `otherPssKb` | {'int': 642} |
| `processes` | {'int': 642} |
| `pssFallbackProcesses` | {'int': 642} |
| `pssShmemKb` | {'int': 642} |
| `shmemKb` | {'int': 642} |
| `systemdProcesses` | {'int': 642} |
| `systemdPssKb` | {'int': 642} |
| `tmpfsDevShmKb` | {'int': 642} |
| `tmpfsOtherKb` | {'int': 642} |
| `tmpfsRunKb` | {'int': 642} |
| `tmpfsRunUserKb` | {'int': 642} |
| `tmpfsTailnetKb` | {'int': 642} |
| `tmpfsTotalUsedKb` | {'int': 642} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 642} |
| `boundedLogPssKb` | {'int': 642} |
| `boxNodeOtherPssKb` | {'int': 642} |
| `boxSystemPssKb` | {'int': 642} |
| `cookiePersistPssKb` | {'int': 642} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 642} |
| `desktopOtherPssKb` | {'int': 642} |
| `egressTunnelPssKb` | {'int': 642} |
| `execDaemonPrimaryPssKb` | {'int': 642} |
| `execDaemonWindowProcesses` | {'int': 642} |
| `execDaemonWindowPssKb` | {'int': 642} |
| `exitWatchPssKb` | {'int': 642} |
| `kind` | {'str': 642} |
| `memoryTuning` | {'bool': 642} |
| `memoryWatchPssKb` | {'int': 642} |
| `picomPssKb` | {'int': 642} |
| `playwrightServerPssKb` | {'int': 642} |
| `playwrightWorkerPssKb` | {'int': 642} |
| `sandHostPssKb` | {'int': 642} |
| `sessionSyncPssKb` | {'int': 642} |
| `storeFusePssKb` | {'int': 642} |
| `supervisorPssKb` | {'int': 642} |
| `systemdJournaldPssKb` | {'int': 642} |
| `systemdOtherPssKb` | {'int': 642} |
| `trustAnchorsPssKb` | {'int': 642} |
| `uaGovernorPssKb` | {'int': 642} |
| `unrecognizedNodeProcesses` | {'int': 642} |
| `unrecognizedNodePssKb` | {'int': 642} |
| `unrecognizedOtherPssKb` | {'int': 642} |
| `webBotAuthPssKb` | {'int': 642} |
| `websockifyPssKb` | {'int': 642} |
| `windowRouterPssKb` | {'int': 642} |
| `x11vncPssKb` | {'int': 642} |
| `xfcePanelPssKb` | {'int': 642} |
| `xfwm4PssKb` | {'int': 642} |
| `xvfbPssKb` | {'int': 642} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 128} |
| `kind` | {'str': 128} |
| `source` | {'str': 128} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=642 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
