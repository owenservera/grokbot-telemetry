# sandbox_telemetry_parse — 2026-12-31 06:48:46 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4285946 lines=6096
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2766 |
| `process_role_sample` | 2766 |
| `store_fuse_start` | 552 |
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
| `chromeBrowserPssKb` | {'int': 2766} |
| `chromeGpuPssKb` | {'int': 2766} |
| `chromeOtherPssKb` | {'int': 2766} |
| `chromeProcesses` | {'int': 2766} |
| `chromeProfiles` | {'int': 2766} |
| `chromeRendererMaxPssKb` | {'int': 2766} |
| `chromeRendererPssKb` | {'int': 2766} |
| `chromeRenderers` | {'int': 2766} |
| `chromeTabs` | {'int': 2766} |
| `chromeTabsProbedProfiles` | {'int': 2766} |
| `chromeUtilityPssKb` | {'int': 2766} |
| `desktopPssKb` | {'int': 2766} |
| `hostPssKb` | {'int': 2766} |
| `initMode` | {'str': 2766} |
| `kind` | {'str': 2766} |
| `memAvailableKb` | {'int': 2766} |
| `memTotalKb` | {'int': 2766} |
| `memoryTuning` | {'bool': 2766} |
| `otherPssKb` | {'int': 2766} |
| `processes` | {'int': 2766} |
| `pssFallbackProcesses` | {'int': 2766} |
| `pssShmemKb` | {'int': 2766} |
| `shmemKb` | {'int': 2766} |
| `systemdProcesses` | {'int': 2766} |
| `systemdPssKb` | {'int': 2766} |
| `tmpfsDevShmKb` | {'int': 2766} |
| `tmpfsOtherKb` | {'int': 2766} |
| `tmpfsRunKb` | {'int': 2766} |
| `tmpfsRunUserKb` | {'int': 2766} |
| `tmpfsTailnetKb` | {'int': 2766} |
| `tmpfsTotalUsedKb` | {'int': 2766} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2766} |
| `boundedLogPssKb` | {'int': 2766} |
| `boxNodeOtherPssKb` | {'int': 2766} |
| `boxSystemPssKb` | {'int': 2766} |
| `cookiePersistPssKb` | {'int': 2766} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2766} |
| `desktopOtherPssKb` | {'int': 2766} |
| `egressTunnelPssKb` | {'int': 2766} |
| `execDaemonPrimaryPssKb` | {'int': 2766} |
| `execDaemonWindowProcesses` | {'int': 2766} |
| `execDaemonWindowPssKb` | {'int': 2766} |
| `exitWatchPssKb` | {'int': 2766} |
| `kind` | {'str': 2766} |
| `memoryTuning` | {'bool': 2766} |
| `memoryWatchPssKb` | {'int': 2766} |
| `picomPssKb` | {'int': 2766} |
| `playwrightServerPssKb` | {'int': 2766} |
| `playwrightWorkerPssKb` | {'int': 2766} |
| `sandHostPssKb` | {'int': 2766} |
| `sessionSyncPssKb` | {'int': 2766} |
| `storeFusePssKb` | {'int': 2766} |
| `supervisorPssKb` | {'int': 2766} |
| `systemdJournaldPssKb` | {'int': 2766} |
| `systemdOtherPssKb` | {'int': 2766} |
| `trustAnchorsPssKb` | {'int': 2766} |
| `uaGovernorPssKb` | {'int': 2766} |
| `unrecognizedNodeProcesses` | {'int': 2766} |
| `unrecognizedNodePssKb` | {'int': 2766} |
| `unrecognizedOtherPssKb` | {'int': 2766} |
| `webBotAuthPssKb` | {'int': 2766} |
| `websockifyPssKb` | {'int': 2766} |
| `windowRouterPssKb` | {'int': 2766} |
| `x11vncPssKb` | {'int': 2766} |
| `xfcePanelPssKb` | {'int': 2766} |
| `xfwm4PssKb` | {'int': 2766} |
| `xvfbPssKb` | {'int': 2766} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 552} |
| `kind` | {'str': 552} |
| `source` | {'str': 552} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2766 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
