# sandbox_telemetry_parse — 2026-12-29 07:52:17 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1187618 lines=1695
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 766 |
| `process_role_sample` | 766 |
| `store_fuse_start` | 155 |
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
| `chromeBrowserPssKb` | {'int': 766} |
| `chromeGpuPssKb` | {'int': 766} |
| `chromeOtherPssKb` | {'int': 766} |
| `chromeProcesses` | {'int': 766} |
| `chromeProfiles` | {'int': 766} |
| `chromeRendererMaxPssKb` | {'int': 766} |
| `chromeRendererPssKb` | {'int': 766} |
| `chromeRenderers` | {'int': 766} |
| `chromeTabs` | {'int': 766} |
| `chromeTabsProbedProfiles` | {'int': 766} |
| `chromeUtilityPssKb` | {'int': 766} |
| `desktopPssKb` | {'int': 766} |
| `hostPssKb` | {'int': 766} |
| `initMode` | {'str': 766} |
| `kind` | {'str': 766} |
| `memAvailableKb` | {'int': 766} |
| `memTotalKb` | {'int': 766} |
| `memoryTuning` | {'bool': 766} |
| `otherPssKb` | {'int': 766} |
| `processes` | {'int': 766} |
| `pssFallbackProcesses` | {'int': 766} |
| `pssShmemKb` | {'int': 766} |
| `shmemKb` | {'int': 766} |
| `systemdProcesses` | {'int': 766} |
| `systemdPssKb` | {'int': 766} |
| `tmpfsDevShmKb` | {'int': 766} |
| `tmpfsOtherKb` | {'int': 766} |
| `tmpfsRunKb` | {'int': 766} |
| `tmpfsRunUserKb` | {'int': 766} |
| `tmpfsTailnetKb` | {'int': 766} |
| `tmpfsTotalUsedKb` | {'int': 766} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 766} |
| `boundedLogPssKb` | {'int': 766} |
| `boxNodeOtherPssKb` | {'int': 766} |
| `boxSystemPssKb` | {'int': 766} |
| `cookiePersistPssKb` | {'int': 766} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 766} |
| `desktopOtherPssKb` | {'int': 766} |
| `egressTunnelPssKb` | {'int': 766} |
| `execDaemonPrimaryPssKb` | {'int': 766} |
| `execDaemonWindowProcesses` | {'int': 766} |
| `execDaemonWindowPssKb` | {'int': 766} |
| `exitWatchPssKb` | {'int': 766} |
| `kind` | {'str': 766} |
| `memoryTuning` | {'bool': 766} |
| `memoryWatchPssKb` | {'int': 766} |
| `picomPssKb` | {'int': 766} |
| `playwrightServerPssKb` | {'int': 766} |
| `playwrightWorkerPssKb` | {'int': 766} |
| `sandHostPssKb` | {'int': 766} |
| `sessionSyncPssKb` | {'int': 766} |
| `storeFusePssKb` | {'int': 766} |
| `supervisorPssKb` | {'int': 766} |
| `systemdJournaldPssKb` | {'int': 766} |
| `systemdOtherPssKb` | {'int': 766} |
| `trustAnchorsPssKb` | {'int': 766} |
| `uaGovernorPssKb` | {'int': 766} |
| `unrecognizedNodeProcesses` | {'int': 766} |
| `unrecognizedNodePssKb` | {'int': 766} |
| `unrecognizedOtherPssKb` | {'int': 766} |
| `webBotAuthPssKb` | {'int': 766} |
| `websockifyPssKb` | {'int': 766} |
| `windowRouterPssKb` | {'int': 766} |
| `x11vncPssKb` | {'int': 766} |
| `xfcePanelPssKb` | {'int': 766} |
| `xfwm4PssKb` | {'int': 766} |
| `xvfbPssKb` | {'int': 766} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 155} |
| `kind` | {'str': 155} |
| `source` | {'str': 155} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=766 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
