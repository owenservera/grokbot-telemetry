# sandbox_telemetry_parse — 2026-12-31 11:18:29 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4575842 lines=6510
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2953 |
| `process_role_sample` | 2953 |
| `store_fuse_start` | 592 |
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
| `chromeBrowserPssKb` | {'int': 2953} |
| `chromeGpuPssKb` | {'int': 2953} |
| `chromeOtherPssKb` | {'int': 2953} |
| `chromeProcesses` | {'int': 2953} |
| `chromeProfiles` | {'int': 2953} |
| `chromeRendererMaxPssKb` | {'int': 2953} |
| `chromeRendererPssKb` | {'int': 2953} |
| `chromeRenderers` | {'int': 2953} |
| `chromeTabs` | {'int': 2953} |
| `chromeTabsProbedProfiles` | {'int': 2953} |
| `chromeUtilityPssKb` | {'int': 2953} |
| `desktopPssKb` | {'int': 2953} |
| `hostPssKb` | {'int': 2953} |
| `initMode` | {'str': 2953} |
| `kind` | {'str': 2953} |
| `memAvailableKb` | {'int': 2953} |
| `memTotalKb` | {'int': 2953} |
| `memoryTuning` | {'bool': 2953} |
| `otherPssKb` | {'int': 2953} |
| `processes` | {'int': 2953} |
| `pssFallbackProcesses` | {'int': 2953} |
| `pssShmemKb` | {'int': 2953} |
| `shmemKb` | {'int': 2953} |
| `systemdProcesses` | {'int': 2953} |
| `systemdPssKb` | {'int': 2953} |
| `tmpfsDevShmKb` | {'int': 2953} |
| `tmpfsOtherKb` | {'int': 2953} |
| `tmpfsRunKb` | {'int': 2953} |
| `tmpfsRunUserKb` | {'int': 2953} |
| `tmpfsTailnetKb` | {'int': 2953} |
| `tmpfsTotalUsedKb` | {'int': 2953} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2953} |
| `boundedLogPssKb` | {'int': 2953} |
| `boxNodeOtherPssKb` | {'int': 2953} |
| `boxSystemPssKb` | {'int': 2953} |
| `cookiePersistPssKb` | {'int': 2953} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2953} |
| `desktopOtherPssKb` | {'int': 2953} |
| `egressTunnelPssKb` | {'int': 2953} |
| `execDaemonPrimaryPssKb` | {'int': 2953} |
| `execDaemonWindowProcesses` | {'int': 2953} |
| `execDaemonWindowPssKb` | {'int': 2953} |
| `exitWatchPssKb` | {'int': 2953} |
| `kind` | {'str': 2953} |
| `memoryTuning` | {'bool': 2953} |
| `memoryWatchPssKb` | {'int': 2953} |
| `picomPssKb` | {'int': 2953} |
| `playwrightServerPssKb` | {'int': 2953} |
| `playwrightWorkerPssKb` | {'int': 2953} |
| `sandHostPssKb` | {'int': 2953} |
| `sessionSyncPssKb` | {'int': 2953} |
| `storeFusePssKb` | {'int': 2953} |
| `supervisorPssKb` | {'int': 2953} |
| `systemdJournaldPssKb` | {'int': 2953} |
| `systemdOtherPssKb` | {'int': 2953} |
| `trustAnchorsPssKb` | {'int': 2953} |
| `uaGovernorPssKb` | {'int': 2953} |
| `unrecognizedNodeProcesses` | {'int': 2953} |
| `unrecognizedNodePssKb` | {'int': 2953} |
| `unrecognizedOtherPssKb` | {'int': 2953} |
| `webBotAuthPssKb` | {'int': 2953} |
| `websockifyPssKb` | {'int': 2953} |
| `windowRouterPssKb` | {'int': 2953} |
| `x11vncPssKb` | {'int': 2953} |
| `xfcePanelPssKb` | {'int': 2953} |
| `xfwm4PssKb` | {'int': 2953} |
| `xvfbPssKb` | {'int': 2953} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 592} |
| `kind` | {'str': 592} |
| `source` | {'str': 592} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2953 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
