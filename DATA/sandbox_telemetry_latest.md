# sandbox_telemetry_parse — 2026-12-31 02:46:24 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4018181 lines=5719
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2593 |
| `process_role_sample` | 2593 |
| `store_fuse_start` | 521 |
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
| `chromeBrowserPssKb` | {'int': 2593} |
| `chromeGpuPssKb` | {'int': 2593} |
| `chromeOtherPssKb` | {'int': 2593} |
| `chromeProcesses` | {'int': 2593} |
| `chromeProfiles` | {'int': 2593} |
| `chromeRendererMaxPssKb` | {'int': 2593} |
| `chromeRendererPssKb` | {'int': 2593} |
| `chromeRenderers` | {'int': 2593} |
| `chromeTabs` | {'int': 2593} |
| `chromeTabsProbedProfiles` | {'int': 2593} |
| `chromeUtilityPssKb` | {'int': 2593} |
| `desktopPssKb` | {'int': 2593} |
| `hostPssKb` | {'int': 2593} |
| `initMode` | {'str': 2593} |
| `kind` | {'str': 2593} |
| `memAvailableKb` | {'int': 2593} |
| `memTotalKb` | {'int': 2593} |
| `memoryTuning` | {'bool': 2593} |
| `otherPssKb` | {'int': 2593} |
| `processes` | {'int': 2593} |
| `pssFallbackProcesses` | {'int': 2593} |
| `pssShmemKb` | {'int': 2593} |
| `shmemKb` | {'int': 2593} |
| `systemdProcesses` | {'int': 2593} |
| `systemdPssKb` | {'int': 2593} |
| `tmpfsDevShmKb` | {'int': 2593} |
| `tmpfsOtherKb` | {'int': 2593} |
| `tmpfsRunKb` | {'int': 2593} |
| `tmpfsRunUserKb` | {'int': 2593} |
| `tmpfsTailnetKb` | {'int': 2593} |
| `tmpfsTotalUsedKb` | {'int': 2593} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2593} |
| `boundedLogPssKb` | {'int': 2593} |
| `boxNodeOtherPssKb` | {'int': 2593} |
| `boxSystemPssKb` | {'int': 2593} |
| `cookiePersistPssKb` | {'int': 2593} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2593} |
| `desktopOtherPssKb` | {'int': 2593} |
| `egressTunnelPssKb` | {'int': 2593} |
| `execDaemonPrimaryPssKb` | {'int': 2593} |
| `execDaemonWindowProcesses` | {'int': 2593} |
| `execDaemonWindowPssKb` | {'int': 2593} |
| `exitWatchPssKb` | {'int': 2593} |
| `kind` | {'str': 2593} |
| `memoryTuning` | {'bool': 2593} |
| `memoryWatchPssKb` | {'int': 2593} |
| `picomPssKb` | {'int': 2593} |
| `playwrightServerPssKb` | {'int': 2593} |
| `playwrightWorkerPssKb` | {'int': 2593} |
| `sandHostPssKb` | {'int': 2593} |
| `sessionSyncPssKb` | {'int': 2593} |
| `storeFusePssKb` | {'int': 2593} |
| `supervisorPssKb` | {'int': 2593} |
| `systemdJournaldPssKb` | {'int': 2593} |
| `systemdOtherPssKb` | {'int': 2593} |
| `trustAnchorsPssKb` | {'int': 2593} |
| `uaGovernorPssKb` | {'int': 2593} |
| `unrecognizedNodeProcesses` | {'int': 2593} |
| `unrecognizedNodePssKb` | {'int': 2593} |
| `unrecognizedOtherPssKb` | {'int': 2593} |
| `webBotAuthPssKb` | {'int': 2593} |
| `websockifyPssKb` | {'int': 2593} |
| `windowRouterPssKb` | {'int': 2593} |
| `x11vncPssKb` | {'int': 2593} |
| `xfcePanelPssKb` | {'int': 2593} |
| `xfwm4PssKb` | {'int': 2593} |
| `xvfbPssKb` | {'int': 2593} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 521} |
| `kind` | {'str': 521} |
| `source` | {'str': 521} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2593 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
