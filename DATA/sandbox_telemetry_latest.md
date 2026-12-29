# sandbox_telemetry_parse — 2026-12-29 23:37:57 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2234045 lines=3174
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1442 |
| `process_role_sample` | 1442 |
| `store_fuse_start` | 282 |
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
| `chromeBrowserPssKb` | {'int': 1442} |
| `chromeGpuPssKb` | {'int': 1442} |
| `chromeOtherPssKb` | {'int': 1442} |
| `chromeProcesses` | {'int': 1442} |
| `chromeProfiles` | {'int': 1442} |
| `chromeRendererMaxPssKb` | {'int': 1442} |
| `chromeRendererPssKb` | {'int': 1442} |
| `chromeRenderers` | {'int': 1442} |
| `chromeTabs` | {'int': 1442} |
| `chromeTabsProbedProfiles` | {'int': 1442} |
| `chromeUtilityPssKb` | {'int': 1442} |
| `desktopPssKb` | {'int': 1442} |
| `hostPssKb` | {'int': 1442} |
| `initMode` | {'str': 1442} |
| `kind` | {'str': 1442} |
| `memAvailableKb` | {'int': 1442} |
| `memTotalKb` | {'int': 1442} |
| `memoryTuning` | {'bool': 1442} |
| `otherPssKb` | {'int': 1442} |
| `processes` | {'int': 1442} |
| `pssFallbackProcesses` | {'int': 1442} |
| `pssShmemKb` | {'int': 1442} |
| `shmemKb` | {'int': 1442} |
| `systemdProcesses` | {'int': 1442} |
| `systemdPssKb` | {'int': 1442} |
| `tmpfsDevShmKb` | {'int': 1442} |
| `tmpfsOtherKb` | {'int': 1442} |
| `tmpfsRunKb` | {'int': 1442} |
| `tmpfsRunUserKb` | {'int': 1442} |
| `tmpfsTailnetKb` | {'int': 1442} |
| `tmpfsTotalUsedKb` | {'int': 1442} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1442} |
| `boundedLogPssKb` | {'int': 1442} |
| `boxNodeOtherPssKb` | {'int': 1442} |
| `boxSystemPssKb` | {'int': 1442} |
| `cookiePersistPssKb` | {'int': 1442} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1442} |
| `desktopOtherPssKb` | {'int': 1442} |
| `egressTunnelPssKb` | {'int': 1442} |
| `execDaemonPrimaryPssKb` | {'int': 1442} |
| `execDaemonWindowProcesses` | {'int': 1442} |
| `execDaemonWindowPssKb` | {'int': 1442} |
| `exitWatchPssKb` | {'int': 1442} |
| `kind` | {'str': 1442} |
| `memoryTuning` | {'bool': 1442} |
| `memoryWatchPssKb` | {'int': 1442} |
| `picomPssKb` | {'int': 1442} |
| `playwrightServerPssKb` | {'int': 1442} |
| `playwrightWorkerPssKb` | {'int': 1442} |
| `sandHostPssKb` | {'int': 1442} |
| `sessionSyncPssKb` | {'int': 1442} |
| `storeFusePssKb` | {'int': 1442} |
| `supervisorPssKb` | {'int': 1442} |
| `systemdJournaldPssKb` | {'int': 1442} |
| `systemdOtherPssKb` | {'int': 1442} |
| `trustAnchorsPssKb` | {'int': 1442} |
| `uaGovernorPssKb` | {'int': 1442} |
| `unrecognizedNodeProcesses` | {'int': 1442} |
| `unrecognizedNodePssKb` | {'int': 1442} |
| `unrecognizedOtherPssKb` | {'int': 1442} |
| `webBotAuthPssKb` | {'int': 1442} |
| `websockifyPssKb` | {'int': 1442} |
| `windowRouterPssKb` | {'int': 1442} |
| `x11vncPssKb` | {'int': 1442} |
| `xfcePanelPssKb` | {'int': 1442} |
| `xfwm4PssKb` | {'int': 1442} |
| `xvfbPssKb` | {'int': 1442} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 282} |
| `kind` | {'str': 282} |
| `source` | {'str': 282} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1442 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
