# sandbox_telemetry_parse — 2026-12-30 08:33:49 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2836227 lines=4024
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1831 |
| `process_role_sample` | 1831 |
| `store_fuse_start` | 354 |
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
| `chromeBrowserPssKb` | {'int': 1831} |
| `chromeGpuPssKb` | {'int': 1831} |
| `chromeOtherPssKb` | {'int': 1831} |
| `chromeProcesses` | {'int': 1831} |
| `chromeProfiles` | {'int': 1831} |
| `chromeRendererMaxPssKb` | {'int': 1831} |
| `chromeRendererPssKb` | {'int': 1831} |
| `chromeRenderers` | {'int': 1831} |
| `chromeTabs` | {'int': 1831} |
| `chromeTabsProbedProfiles` | {'int': 1831} |
| `chromeUtilityPssKb` | {'int': 1831} |
| `desktopPssKb` | {'int': 1831} |
| `hostPssKb` | {'int': 1831} |
| `initMode` | {'str': 1831} |
| `kind` | {'str': 1831} |
| `memAvailableKb` | {'int': 1831} |
| `memTotalKb` | {'int': 1831} |
| `memoryTuning` | {'bool': 1831} |
| `otherPssKb` | {'int': 1831} |
| `processes` | {'int': 1831} |
| `pssFallbackProcesses` | {'int': 1831} |
| `pssShmemKb` | {'int': 1831} |
| `shmemKb` | {'int': 1831} |
| `systemdProcesses` | {'int': 1831} |
| `systemdPssKb` | {'int': 1831} |
| `tmpfsDevShmKb` | {'int': 1831} |
| `tmpfsOtherKb` | {'int': 1831} |
| `tmpfsRunKb` | {'int': 1831} |
| `tmpfsRunUserKb` | {'int': 1831} |
| `tmpfsTailnetKb` | {'int': 1831} |
| `tmpfsTotalUsedKb` | {'int': 1831} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1831} |
| `boundedLogPssKb` | {'int': 1831} |
| `boxNodeOtherPssKb` | {'int': 1831} |
| `boxSystemPssKb` | {'int': 1831} |
| `cookiePersistPssKb` | {'int': 1831} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1831} |
| `desktopOtherPssKb` | {'int': 1831} |
| `egressTunnelPssKb` | {'int': 1831} |
| `execDaemonPrimaryPssKb` | {'int': 1831} |
| `execDaemonWindowProcesses` | {'int': 1831} |
| `execDaemonWindowPssKb` | {'int': 1831} |
| `exitWatchPssKb` | {'int': 1831} |
| `kind` | {'str': 1831} |
| `memoryTuning` | {'bool': 1831} |
| `memoryWatchPssKb` | {'int': 1831} |
| `picomPssKb` | {'int': 1831} |
| `playwrightServerPssKb` | {'int': 1831} |
| `playwrightWorkerPssKb` | {'int': 1831} |
| `sandHostPssKb` | {'int': 1831} |
| `sessionSyncPssKb` | {'int': 1831} |
| `storeFusePssKb` | {'int': 1831} |
| `supervisorPssKb` | {'int': 1831} |
| `systemdJournaldPssKb` | {'int': 1831} |
| `systemdOtherPssKb` | {'int': 1831} |
| `trustAnchorsPssKb` | {'int': 1831} |
| `uaGovernorPssKb` | {'int': 1831} |
| `unrecognizedNodeProcesses` | {'int': 1831} |
| `unrecognizedNodePssKb` | {'int': 1831} |
| `unrecognizedOtherPssKb` | {'int': 1831} |
| `webBotAuthPssKb` | {'int': 1831} |
| `websockifyPssKb` | {'int': 1831} |
| `windowRouterPssKb` | {'int': 1831} |
| `x11vncPssKb` | {'int': 1831} |
| `xfcePanelPssKb` | {'int': 1831} |
| `xfwm4PssKb` | {'int': 1831} |
| `xvfbPssKb` | {'int': 1831} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 354} |
| `kind` | {'str': 354} |
| `source` | {'str': 354} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1831 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
