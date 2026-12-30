# sandbox_telemetry_parse — 2026-12-30 06:02:39 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2667435 lines=3785
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1722 |
| `process_role_sample` | 1722 |
| `store_fuse_start` | 333 |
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
| `chromeBrowserPssKb` | {'int': 1722} |
| `chromeGpuPssKb` | {'int': 1722} |
| `chromeOtherPssKb` | {'int': 1722} |
| `chromeProcesses` | {'int': 1722} |
| `chromeProfiles` | {'int': 1722} |
| `chromeRendererMaxPssKb` | {'int': 1722} |
| `chromeRendererPssKb` | {'int': 1722} |
| `chromeRenderers` | {'int': 1722} |
| `chromeTabs` | {'int': 1722} |
| `chromeTabsProbedProfiles` | {'int': 1722} |
| `chromeUtilityPssKb` | {'int': 1722} |
| `desktopPssKb` | {'int': 1722} |
| `hostPssKb` | {'int': 1722} |
| `initMode` | {'str': 1722} |
| `kind` | {'str': 1722} |
| `memAvailableKb` | {'int': 1722} |
| `memTotalKb` | {'int': 1722} |
| `memoryTuning` | {'bool': 1722} |
| `otherPssKb` | {'int': 1722} |
| `processes` | {'int': 1722} |
| `pssFallbackProcesses` | {'int': 1722} |
| `pssShmemKb` | {'int': 1722} |
| `shmemKb` | {'int': 1722} |
| `systemdProcesses` | {'int': 1722} |
| `systemdPssKb` | {'int': 1722} |
| `tmpfsDevShmKb` | {'int': 1722} |
| `tmpfsOtherKb` | {'int': 1722} |
| `tmpfsRunKb` | {'int': 1722} |
| `tmpfsRunUserKb` | {'int': 1722} |
| `tmpfsTailnetKb` | {'int': 1722} |
| `tmpfsTotalUsedKb` | {'int': 1722} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1722} |
| `boundedLogPssKb` | {'int': 1722} |
| `boxNodeOtherPssKb` | {'int': 1722} |
| `boxSystemPssKb` | {'int': 1722} |
| `cookiePersistPssKb` | {'int': 1722} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1722} |
| `desktopOtherPssKb` | {'int': 1722} |
| `egressTunnelPssKb` | {'int': 1722} |
| `execDaemonPrimaryPssKb` | {'int': 1722} |
| `execDaemonWindowProcesses` | {'int': 1722} |
| `execDaemonWindowPssKb` | {'int': 1722} |
| `exitWatchPssKb` | {'int': 1722} |
| `kind` | {'str': 1722} |
| `memoryTuning` | {'bool': 1722} |
| `memoryWatchPssKb` | {'int': 1722} |
| `picomPssKb` | {'int': 1722} |
| `playwrightServerPssKb` | {'int': 1722} |
| `playwrightWorkerPssKb` | {'int': 1722} |
| `sandHostPssKb` | {'int': 1722} |
| `sessionSyncPssKb` | {'int': 1722} |
| `storeFusePssKb` | {'int': 1722} |
| `supervisorPssKb` | {'int': 1722} |
| `systemdJournaldPssKb` | {'int': 1722} |
| `systemdOtherPssKb` | {'int': 1722} |
| `trustAnchorsPssKb` | {'int': 1722} |
| `uaGovernorPssKb` | {'int': 1722} |
| `unrecognizedNodeProcesses` | {'int': 1722} |
| `unrecognizedNodePssKb` | {'int': 1722} |
| `unrecognizedOtherPssKb` | {'int': 1722} |
| `webBotAuthPssKb` | {'int': 1722} |
| `websockifyPssKb` | {'int': 1722} |
| `windowRouterPssKb` | {'int': 1722} |
| `x11vncPssKb` | {'int': 1722} |
| `xfcePanelPssKb` | {'int': 1722} |
| `xfwm4PssKb` | {'int': 1722} |
| `xvfbPssKb` | {'int': 1722} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 333} |
| `kind` | {'str': 333} |
| `source` | {'str': 333} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1722 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
