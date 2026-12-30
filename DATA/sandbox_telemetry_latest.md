# sandbox_telemetry_parse — 2026-12-30 07:03:43 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2735522 lines=3881
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1766 |
| `process_role_sample` | 1766 |
| `store_fuse_start` | 341 |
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
| `chromeBrowserPssKb` | {'int': 1766} |
| `chromeGpuPssKb` | {'int': 1766} |
| `chromeOtherPssKb` | {'int': 1766} |
| `chromeProcesses` | {'int': 1766} |
| `chromeProfiles` | {'int': 1766} |
| `chromeRendererMaxPssKb` | {'int': 1766} |
| `chromeRendererPssKb` | {'int': 1766} |
| `chromeRenderers` | {'int': 1766} |
| `chromeTabs` | {'int': 1766} |
| `chromeTabsProbedProfiles` | {'int': 1766} |
| `chromeUtilityPssKb` | {'int': 1766} |
| `desktopPssKb` | {'int': 1766} |
| `hostPssKb` | {'int': 1766} |
| `initMode` | {'str': 1766} |
| `kind` | {'str': 1766} |
| `memAvailableKb` | {'int': 1766} |
| `memTotalKb` | {'int': 1766} |
| `memoryTuning` | {'bool': 1766} |
| `otherPssKb` | {'int': 1766} |
| `processes` | {'int': 1766} |
| `pssFallbackProcesses` | {'int': 1766} |
| `pssShmemKb` | {'int': 1766} |
| `shmemKb` | {'int': 1766} |
| `systemdProcesses` | {'int': 1766} |
| `systemdPssKb` | {'int': 1766} |
| `tmpfsDevShmKb` | {'int': 1766} |
| `tmpfsOtherKb` | {'int': 1766} |
| `tmpfsRunKb` | {'int': 1766} |
| `tmpfsRunUserKb` | {'int': 1766} |
| `tmpfsTailnetKb` | {'int': 1766} |
| `tmpfsTotalUsedKb` | {'int': 1766} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1766} |
| `boundedLogPssKb` | {'int': 1766} |
| `boxNodeOtherPssKb` | {'int': 1766} |
| `boxSystemPssKb` | {'int': 1766} |
| `cookiePersistPssKb` | {'int': 1766} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1766} |
| `desktopOtherPssKb` | {'int': 1766} |
| `egressTunnelPssKb` | {'int': 1766} |
| `execDaemonPrimaryPssKb` | {'int': 1766} |
| `execDaemonWindowProcesses` | {'int': 1766} |
| `execDaemonWindowPssKb` | {'int': 1766} |
| `exitWatchPssKb` | {'int': 1766} |
| `kind` | {'str': 1766} |
| `memoryTuning` | {'bool': 1766} |
| `memoryWatchPssKb` | {'int': 1766} |
| `picomPssKb` | {'int': 1766} |
| `playwrightServerPssKb` | {'int': 1766} |
| `playwrightWorkerPssKb` | {'int': 1766} |
| `sandHostPssKb` | {'int': 1766} |
| `sessionSyncPssKb` | {'int': 1766} |
| `storeFusePssKb` | {'int': 1766} |
| `supervisorPssKb` | {'int': 1766} |
| `systemdJournaldPssKb` | {'int': 1766} |
| `systemdOtherPssKb` | {'int': 1766} |
| `trustAnchorsPssKb` | {'int': 1766} |
| `uaGovernorPssKb` | {'int': 1766} |
| `unrecognizedNodeProcesses` | {'int': 1766} |
| `unrecognizedNodePssKb` | {'int': 1766} |
| `unrecognizedOtherPssKb` | {'int': 1766} |
| `webBotAuthPssKb` | {'int': 1766} |
| `websockifyPssKb` | {'int': 1766} |
| `windowRouterPssKb` | {'int': 1766} |
| `x11vncPssKb` | {'int': 1766} |
| `xfcePanelPssKb` | {'int': 1766} |
| `xfwm4PssKb` | {'int': 1766} |
| `xvfbPssKb` | {'int': 1766} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 341} |
| `kind` | {'str': 341} |
| `source` | {'str': 341} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1766 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
