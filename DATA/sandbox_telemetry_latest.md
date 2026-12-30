# sandbox_telemetry_parse — 2026-12-30 06:29:09 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2702853 lines=3833
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1745 |
| `process_role_sample` | 1745 |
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
| `chromeBrowserPssKb` | {'int': 1745} |
| `chromeGpuPssKb` | {'int': 1745} |
| `chromeOtherPssKb` | {'int': 1745} |
| `chromeProcesses` | {'int': 1745} |
| `chromeProfiles` | {'int': 1745} |
| `chromeRendererMaxPssKb` | {'int': 1745} |
| `chromeRendererPssKb` | {'int': 1745} |
| `chromeRenderers` | {'int': 1745} |
| `chromeTabs` | {'int': 1745} |
| `chromeTabsProbedProfiles` | {'int': 1745} |
| `chromeUtilityPssKb` | {'int': 1745} |
| `desktopPssKb` | {'int': 1745} |
| `hostPssKb` | {'int': 1745} |
| `initMode` | {'str': 1745} |
| `kind` | {'str': 1745} |
| `memAvailableKb` | {'int': 1745} |
| `memTotalKb` | {'int': 1745} |
| `memoryTuning` | {'bool': 1745} |
| `otherPssKb` | {'int': 1745} |
| `processes` | {'int': 1745} |
| `pssFallbackProcesses` | {'int': 1745} |
| `pssShmemKb` | {'int': 1745} |
| `shmemKb` | {'int': 1745} |
| `systemdProcesses` | {'int': 1745} |
| `systemdPssKb` | {'int': 1745} |
| `tmpfsDevShmKb` | {'int': 1745} |
| `tmpfsOtherKb` | {'int': 1745} |
| `tmpfsRunKb` | {'int': 1745} |
| `tmpfsRunUserKb` | {'int': 1745} |
| `tmpfsTailnetKb` | {'int': 1745} |
| `tmpfsTotalUsedKb` | {'int': 1745} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1745} |
| `boundedLogPssKb` | {'int': 1745} |
| `boxNodeOtherPssKb` | {'int': 1745} |
| `boxSystemPssKb` | {'int': 1745} |
| `cookiePersistPssKb` | {'int': 1745} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1745} |
| `desktopOtherPssKb` | {'int': 1745} |
| `egressTunnelPssKb` | {'int': 1745} |
| `execDaemonPrimaryPssKb` | {'int': 1745} |
| `execDaemonWindowProcesses` | {'int': 1745} |
| `execDaemonWindowPssKb` | {'int': 1745} |
| `exitWatchPssKb` | {'int': 1745} |
| `kind` | {'str': 1745} |
| `memoryTuning` | {'bool': 1745} |
| `memoryWatchPssKb` | {'int': 1745} |
| `picomPssKb` | {'int': 1745} |
| `playwrightServerPssKb` | {'int': 1745} |
| `playwrightWorkerPssKb` | {'int': 1745} |
| `sandHostPssKb` | {'int': 1745} |
| `sessionSyncPssKb` | {'int': 1745} |
| `storeFusePssKb` | {'int': 1745} |
| `supervisorPssKb` | {'int': 1745} |
| `systemdJournaldPssKb` | {'int': 1745} |
| `systemdOtherPssKb` | {'int': 1745} |
| `trustAnchorsPssKb` | {'int': 1745} |
| `uaGovernorPssKb` | {'int': 1745} |
| `unrecognizedNodeProcesses` | {'int': 1745} |
| `unrecognizedNodePssKb` | {'int': 1745} |
| `unrecognizedOtherPssKb` | {'int': 1745} |
| `webBotAuthPssKb` | {'int': 1745} |
| `websockifyPssKb` | {'int': 1745} |
| `windowRouterPssKb` | {'int': 1745} |
| `x11vncPssKb` | {'int': 1745} |
| `xfcePanelPssKb` | {'int': 1745} |
| `xfwm4PssKb` | {'int': 1745} |
| `xvfbPssKb` | {'int': 1745} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 335} |
| `kind` | {'str': 335} |
| `source` | {'str': 335} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1745 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
