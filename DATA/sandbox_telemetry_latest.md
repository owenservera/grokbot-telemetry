# sandbox_telemetry_parse — 2026-12-29 05:00:10 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1004660 lines=1433
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 648 |
| `process_role_sample` | 648 |
| `store_fuse_start` | 129 |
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
| `chromeBrowserPssKb` | {'int': 648} |
| `chromeGpuPssKb` | {'int': 648} |
| `chromeOtherPssKb` | {'int': 648} |
| `chromeProcesses` | {'int': 648} |
| `chromeProfiles` | {'int': 648} |
| `chromeRendererMaxPssKb` | {'int': 648} |
| `chromeRendererPssKb` | {'int': 648} |
| `chromeRenderers` | {'int': 648} |
| `chromeTabs` | {'int': 648} |
| `chromeTabsProbedProfiles` | {'int': 648} |
| `chromeUtilityPssKb` | {'int': 648} |
| `desktopPssKb` | {'int': 648} |
| `hostPssKb` | {'int': 648} |
| `initMode` | {'str': 648} |
| `kind` | {'str': 648} |
| `memAvailableKb` | {'int': 648} |
| `memTotalKb` | {'int': 648} |
| `memoryTuning` | {'bool': 648} |
| `otherPssKb` | {'int': 648} |
| `processes` | {'int': 648} |
| `pssFallbackProcesses` | {'int': 648} |
| `pssShmemKb` | {'int': 648} |
| `shmemKb` | {'int': 648} |
| `systemdProcesses` | {'int': 648} |
| `systemdPssKb` | {'int': 648} |
| `tmpfsDevShmKb` | {'int': 648} |
| `tmpfsOtherKb` | {'int': 648} |
| `tmpfsRunKb` | {'int': 648} |
| `tmpfsRunUserKb` | {'int': 648} |
| `tmpfsTailnetKb` | {'int': 648} |
| `tmpfsTotalUsedKb` | {'int': 648} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 648} |
| `boundedLogPssKb` | {'int': 648} |
| `boxNodeOtherPssKb` | {'int': 648} |
| `boxSystemPssKb` | {'int': 648} |
| `cookiePersistPssKb` | {'int': 648} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 648} |
| `desktopOtherPssKb` | {'int': 648} |
| `egressTunnelPssKb` | {'int': 648} |
| `execDaemonPrimaryPssKb` | {'int': 648} |
| `execDaemonWindowProcesses` | {'int': 648} |
| `execDaemonWindowPssKb` | {'int': 648} |
| `exitWatchPssKb` | {'int': 648} |
| `kind` | {'str': 648} |
| `memoryTuning` | {'bool': 648} |
| `memoryWatchPssKb` | {'int': 648} |
| `picomPssKb` | {'int': 648} |
| `playwrightServerPssKb` | {'int': 648} |
| `playwrightWorkerPssKb` | {'int': 648} |
| `sandHostPssKb` | {'int': 648} |
| `sessionSyncPssKb` | {'int': 648} |
| `storeFusePssKb` | {'int': 648} |
| `supervisorPssKb` | {'int': 648} |
| `systemdJournaldPssKb` | {'int': 648} |
| `systemdOtherPssKb` | {'int': 648} |
| `trustAnchorsPssKb` | {'int': 648} |
| `uaGovernorPssKb` | {'int': 648} |
| `unrecognizedNodeProcesses` | {'int': 648} |
| `unrecognizedNodePssKb` | {'int': 648} |
| `unrecognizedOtherPssKb` | {'int': 648} |
| `webBotAuthPssKb` | {'int': 648} |
| `websockifyPssKb` | {'int': 648} |
| `windowRouterPssKb` | {'int': 648} |
| `x11vncPssKb` | {'int': 648} |
| `xfcePanelPssKb` | {'int': 648} |
| `xfwm4PssKb` | {'int': 648} |
| `xvfbPssKb` | {'int': 648} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 129} |
| `kind` | {'str': 129} |
| `source` | {'str': 129} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=648 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
