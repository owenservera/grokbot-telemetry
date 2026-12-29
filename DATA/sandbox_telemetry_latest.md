# sandbox_telemetry_parse — 2026-12-29 09:04:57 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1261758 lines=1798
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 814 |
| `process_role_sample` | 814 |
| `store_fuse_start` | 162 |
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
| `chromeBrowserPssKb` | {'int': 814} |
| `chromeGpuPssKb` | {'int': 814} |
| `chromeOtherPssKb` | {'int': 814} |
| `chromeProcesses` | {'int': 814} |
| `chromeProfiles` | {'int': 814} |
| `chromeRendererMaxPssKb` | {'int': 814} |
| `chromeRendererPssKb` | {'int': 814} |
| `chromeRenderers` | {'int': 814} |
| `chromeTabs` | {'int': 814} |
| `chromeTabsProbedProfiles` | {'int': 814} |
| `chromeUtilityPssKb` | {'int': 814} |
| `desktopPssKb` | {'int': 814} |
| `hostPssKb` | {'int': 814} |
| `initMode` | {'str': 814} |
| `kind` | {'str': 814} |
| `memAvailableKb` | {'int': 814} |
| `memTotalKb` | {'int': 814} |
| `memoryTuning` | {'bool': 814} |
| `otherPssKb` | {'int': 814} |
| `processes` | {'int': 814} |
| `pssFallbackProcesses` | {'int': 814} |
| `pssShmemKb` | {'int': 814} |
| `shmemKb` | {'int': 814} |
| `systemdProcesses` | {'int': 814} |
| `systemdPssKb` | {'int': 814} |
| `tmpfsDevShmKb` | {'int': 814} |
| `tmpfsOtherKb` | {'int': 814} |
| `tmpfsRunKb` | {'int': 814} |
| `tmpfsRunUserKb` | {'int': 814} |
| `tmpfsTailnetKb` | {'int': 814} |
| `tmpfsTotalUsedKb` | {'int': 814} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 814} |
| `boundedLogPssKb` | {'int': 814} |
| `boxNodeOtherPssKb` | {'int': 814} |
| `boxSystemPssKb` | {'int': 814} |
| `cookiePersistPssKb` | {'int': 814} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 814} |
| `desktopOtherPssKb` | {'int': 814} |
| `egressTunnelPssKb` | {'int': 814} |
| `execDaemonPrimaryPssKb` | {'int': 814} |
| `execDaemonWindowProcesses` | {'int': 814} |
| `execDaemonWindowPssKb` | {'int': 814} |
| `exitWatchPssKb` | {'int': 814} |
| `kind` | {'str': 814} |
| `memoryTuning` | {'bool': 814} |
| `memoryWatchPssKb` | {'int': 814} |
| `picomPssKb` | {'int': 814} |
| `playwrightServerPssKb` | {'int': 814} |
| `playwrightWorkerPssKb` | {'int': 814} |
| `sandHostPssKb` | {'int': 814} |
| `sessionSyncPssKb` | {'int': 814} |
| `storeFusePssKb` | {'int': 814} |
| `supervisorPssKb` | {'int': 814} |
| `systemdJournaldPssKb` | {'int': 814} |
| `systemdOtherPssKb` | {'int': 814} |
| `trustAnchorsPssKb` | {'int': 814} |
| `uaGovernorPssKb` | {'int': 814} |
| `unrecognizedNodeProcesses` | {'int': 814} |
| `unrecognizedNodePssKb` | {'int': 814} |
| `unrecognizedOtherPssKb` | {'int': 814} |
| `webBotAuthPssKb` | {'int': 814} |
| `websockifyPssKb` | {'int': 814} |
| `windowRouterPssKb` | {'int': 814} |
| `x11vncPssKb` | {'int': 814} |
| `xfcePanelPssKb` | {'int': 814} |
| `xfwm4PssKb` | {'int': 814} |
| `xvfbPssKb` | {'int': 814} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 162} |
| `kind` | {'str': 162} |
| `source` | {'str': 162} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=814 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
