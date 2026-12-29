# sandbox_telemetry_parse — 2026-12-29 09:53:20 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1318909 lines=1877
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 851 |
| `process_role_sample` | 851 |
| `store_fuse_start` | 167 |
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
| `chromeBrowserPssKb` | {'int': 851} |
| `chromeGpuPssKb` | {'int': 851} |
| `chromeOtherPssKb` | {'int': 851} |
| `chromeProcesses` | {'int': 851} |
| `chromeProfiles` | {'int': 851} |
| `chromeRendererMaxPssKb` | {'int': 851} |
| `chromeRendererPssKb` | {'int': 851} |
| `chromeRenderers` | {'int': 851} |
| `chromeTabs` | {'int': 851} |
| `chromeTabsProbedProfiles` | {'int': 851} |
| `chromeUtilityPssKb` | {'int': 851} |
| `desktopPssKb` | {'int': 851} |
| `hostPssKb` | {'int': 851} |
| `initMode` | {'str': 851} |
| `kind` | {'str': 851} |
| `memAvailableKb` | {'int': 851} |
| `memTotalKb` | {'int': 851} |
| `memoryTuning` | {'bool': 851} |
| `otherPssKb` | {'int': 851} |
| `processes` | {'int': 851} |
| `pssFallbackProcesses` | {'int': 851} |
| `pssShmemKb` | {'int': 851} |
| `shmemKb` | {'int': 851} |
| `systemdProcesses` | {'int': 851} |
| `systemdPssKb` | {'int': 851} |
| `tmpfsDevShmKb` | {'int': 851} |
| `tmpfsOtherKb` | {'int': 851} |
| `tmpfsRunKb` | {'int': 851} |
| `tmpfsRunUserKb` | {'int': 851} |
| `tmpfsTailnetKb` | {'int': 851} |
| `tmpfsTotalUsedKb` | {'int': 851} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 851} |
| `boundedLogPssKb` | {'int': 851} |
| `boxNodeOtherPssKb` | {'int': 851} |
| `boxSystemPssKb` | {'int': 851} |
| `cookiePersistPssKb` | {'int': 851} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 851} |
| `desktopOtherPssKb` | {'int': 851} |
| `egressTunnelPssKb` | {'int': 851} |
| `execDaemonPrimaryPssKb` | {'int': 851} |
| `execDaemonWindowProcesses` | {'int': 851} |
| `execDaemonWindowPssKb` | {'int': 851} |
| `exitWatchPssKb` | {'int': 851} |
| `kind` | {'str': 851} |
| `memoryTuning` | {'bool': 851} |
| `memoryWatchPssKb` | {'int': 851} |
| `picomPssKb` | {'int': 851} |
| `playwrightServerPssKb` | {'int': 851} |
| `playwrightWorkerPssKb` | {'int': 851} |
| `sandHostPssKb` | {'int': 851} |
| `sessionSyncPssKb` | {'int': 851} |
| `storeFusePssKb` | {'int': 851} |
| `supervisorPssKb` | {'int': 851} |
| `systemdJournaldPssKb` | {'int': 851} |
| `systemdOtherPssKb` | {'int': 851} |
| `trustAnchorsPssKb` | {'int': 851} |
| `uaGovernorPssKb` | {'int': 851} |
| `unrecognizedNodeProcesses` | {'int': 851} |
| `unrecognizedNodePssKb` | {'int': 851} |
| `unrecognizedOtherPssKb` | {'int': 851} |
| `webBotAuthPssKb` | {'int': 851} |
| `websockifyPssKb` | {'int': 851} |
| `windowRouterPssKb` | {'int': 851} |
| `x11vncPssKb` | {'int': 851} |
| `xfcePanelPssKb` | {'int': 851} |
| `xfwm4PssKb` | {'int': 851} |
| `xvfbPssKb` | {'int': 851} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 167} |
| `kind` | {'str': 167} |
| `source` | {'str': 167} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=851 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
