# sandbox_telemetry_parse — 2026-12-30 06:28:12 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2701318 lines=3831
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1744 |
| `process_role_sample` | 1744 |
| `store_fuse_start` | 335 |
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
| `chromeBrowserPssKb` | {'int': 1744} |
| `chromeGpuPssKb` | {'int': 1744} |
| `chromeOtherPssKb` | {'int': 1744} |
| `chromeProcesses` | {'int': 1744} |
| `chromeProfiles` | {'int': 1744} |
| `chromeRendererMaxPssKb` | {'int': 1744} |
| `chromeRendererPssKb` | {'int': 1744} |
| `chromeRenderers` | {'int': 1744} |
| `chromeTabs` | {'int': 1744} |
| `chromeTabsProbedProfiles` | {'int': 1744} |
| `chromeUtilityPssKb` | {'int': 1744} |
| `desktopPssKb` | {'int': 1744} |
| `hostPssKb` | {'int': 1744} |
| `initMode` | {'str': 1744} |
| `kind` | {'str': 1744} |
| `memAvailableKb` | {'int': 1744} |
| `memTotalKb` | {'int': 1744} |
| `memoryTuning` | {'bool': 1744} |
| `otherPssKb` | {'int': 1744} |
| `processes` | {'int': 1744} |
| `pssFallbackProcesses` | {'int': 1744} |
| `pssShmemKb` | {'int': 1744} |
| `shmemKb` | {'int': 1744} |
| `systemdProcesses` | {'int': 1744} |
| `systemdPssKb` | {'int': 1744} |
| `tmpfsDevShmKb` | {'int': 1744} |
| `tmpfsOtherKb` | {'int': 1744} |
| `tmpfsRunKb` | {'int': 1744} |
| `tmpfsRunUserKb` | {'int': 1744} |
| `tmpfsTailnetKb` | {'int': 1744} |
| `tmpfsTotalUsedKb` | {'int': 1744} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1744} |
| `boundedLogPssKb` | {'int': 1744} |
| `boxNodeOtherPssKb` | {'int': 1744} |
| `boxSystemPssKb` | {'int': 1744} |
| `cookiePersistPssKb` | {'int': 1744} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1744} |
| `desktopOtherPssKb` | {'int': 1744} |
| `egressTunnelPssKb` | {'int': 1744} |
| `execDaemonPrimaryPssKb` | {'int': 1744} |
| `execDaemonWindowProcesses` | {'int': 1744} |
| `execDaemonWindowPssKb` | {'int': 1744} |
| `exitWatchPssKb` | {'int': 1744} |
| `kind` | {'str': 1744} |
| `memoryTuning` | {'bool': 1744} |
| `memoryWatchPssKb` | {'int': 1744} |
| `picomPssKb` | {'int': 1744} |
| `playwrightServerPssKb` | {'int': 1744} |
| `playwrightWorkerPssKb` | {'int': 1744} |
| `sandHostPssKb` | {'int': 1744} |
| `sessionSyncPssKb` | {'int': 1744} |
| `storeFusePssKb` | {'int': 1744} |
| `supervisorPssKb` | {'int': 1744} |
| `systemdJournaldPssKb` | {'int': 1744} |
| `systemdOtherPssKb` | {'int': 1744} |
| `trustAnchorsPssKb` | {'int': 1744} |
| `uaGovernorPssKb` | {'int': 1744} |
| `unrecognizedNodeProcesses` | {'int': 1744} |
| `unrecognizedNodePssKb` | {'int': 1744} |
| `unrecognizedOtherPssKb` | {'int': 1744} |
| `webBotAuthPssKb` | {'int': 1744} |
| `websockifyPssKb` | {'int': 1744} |
| `windowRouterPssKb` | {'int': 1744} |
| `x11vncPssKb` | {'int': 1744} |
| `xfcePanelPssKb` | {'int': 1744} |
| `xfwm4PssKb` | {'int': 1744} |
| `xvfbPssKb` | {'int': 1744} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 335} |
| `kind` | {'str': 335} |
| `source` | {'str': 335} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1744 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
