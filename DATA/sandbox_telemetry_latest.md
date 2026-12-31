# sandbox_telemetry_parse — 2026-12-31 13:12:10 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4700018 lines=6689
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3033 |
| `process_role_sample` | 3033 |
| `store_fuse_start` | 611 |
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
| `chromeBrowserPssKb` | {'int': 3033} |
| `chromeGpuPssKb` | {'int': 3033} |
| `chromeOtherPssKb` | {'int': 3033} |
| `chromeProcesses` | {'int': 3033} |
| `chromeProfiles` | {'int': 3033} |
| `chromeRendererMaxPssKb` | {'int': 3033} |
| `chromeRendererPssKb` | {'int': 3033} |
| `chromeRenderers` | {'int': 3033} |
| `chromeTabs` | {'int': 3033} |
| `chromeTabsProbedProfiles` | {'int': 3033} |
| `chromeUtilityPssKb` | {'int': 3033} |
| `desktopPssKb` | {'int': 3033} |
| `hostPssKb` | {'int': 3033} |
| `initMode` | {'str': 3033} |
| `kind` | {'str': 3033} |
| `memAvailableKb` | {'int': 3033} |
| `memTotalKb` | {'int': 3033} |
| `memoryTuning` | {'bool': 3033} |
| `otherPssKb` | {'int': 3033} |
| `processes` | {'int': 3033} |
| `pssFallbackProcesses` | {'int': 3033} |
| `pssShmemKb` | {'int': 3033} |
| `shmemKb` | {'int': 3033} |
| `systemdProcesses` | {'int': 3033} |
| `systemdPssKb` | {'int': 3033} |
| `tmpfsDevShmKb` | {'int': 3033} |
| `tmpfsOtherKb` | {'int': 3033} |
| `tmpfsRunKb` | {'int': 3033} |
| `tmpfsRunUserKb` | {'int': 3033} |
| `tmpfsTailnetKb` | {'int': 3033} |
| `tmpfsTotalUsedKb` | {'int': 3033} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3033} |
| `boundedLogPssKb` | {'int': 3033} |
| `boxNodeOtherPssKb` | {'int': 3033} |
| `boxSystemPssKb` | {'int': 3033} |
| `cookiePersistPssKb` | {'int': 3033} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3033} |
| `desktopOtherPssKb` | {'int': 3033} |
| `egressTunnelPssKb` | {'int': 3033} |
| `execDaemonPrimaryPssKb` | {'int': 3033} |
| `execDaemonWindowProcesses` | {'int': 3033} |
| `execDaemonWindowPssKb` | {'int': 3033} |
| `exitWatchPssKb` | {'int': 3033} |
| `kind` | {'str': 3033} |
| `memoryTuning` | {'bool': 3033} |
| `memoryWatchPssKb` | {'int': 3033} |
| `picomPssKb` | {'int': 3033} |
| `playwrightServerPssKb` | {'int': 3033} |
| `playwrightWorkerPssKb` | {'int': 3033} |
| `sandHostPssKb` | {'int': 3033} |
| `sessionSyncPssKb` | {'int': 3033} |
| `storeFusePssKb` | {'int': 3033} |
| `supervisorPssKb` | {'int': 3033} |
| `systemdJournaldPssKb` | {'int': 3033} |
| `systemdOtherPssKb` | {'int': 3033} |
| `trustAnchorsPssKb` | {'int': 3033} |
| `uaGovernorPssKb` | {'int': 3033} |
| `unrecognizedNodeProcesses` | {'int': 3033} |
| `unrecognizedNodePssKb` | {'int': 3033} |
| `unrecognizedOtherPssKb` | {'int': 3033} |
| `webBotAuthPssKb` | {'int': 3033} |
| `websockifyPssKb` | {'int': 3033} |
| `windowRouterPssKb` | {'int': 3033} |
| `x11vncPssKb` | {'int': 3033} |
| `xfcePanelPssKb` | {'int': 3033} |
| `xfwm4PssKb` | {'int': 3033} |
| `xvfbPssKb` | {'int': 3033} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 611} |
| `kind` | {'str': 611} |
| `source` | {'str': 611} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3033 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
