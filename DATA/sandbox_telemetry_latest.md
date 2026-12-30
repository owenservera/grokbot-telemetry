# sandbox_telemetry_parse — 2026-12-30 12:25:27 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3088821 lines=4383
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1994 |
| `process_role_sample` | 1994 |
| `store_fuse_start` | 387 |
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
| `chromeBrowserPssKb` | {'int': 1994} |
| `chromeGpuPssKb` | {'int': 1994} |
| `chromeOtherPssKb` | {'int': 1994} |
| `chromeProcesses` | {'int': 1994} |
| `chromeProfiles` | {'int': 1994} |
| `chromeRendererMaxPssKb` | {'int': 1994} |
| `chromeRendererPssKb` | {'int': 1994} |
| `chromeRenderers` | {'int': 1994} |
| `chromeTabs` | {'int': 1994} |
| `chromeTabsProbedProfiles` | {'int': 1994} |
| `chromeUtilityPssKb` | {'int': 1994} |
| `desktopPssKb` | {'int': 1994} |
| `hostPssKb` | {'int': 1994} |
| `initMode` | {'str': 1994} |
| `kind` | {'str': 1994} |
| `memAvailableKb` | {'int': 1994} |
| `memTotalKb` | {'int': 1994} |
| `memoryTuning` | {'bool': 1994} |
| `otherPssKb` | {'int': 1994} |
| `processes` | {'int': 1994} |
| `pssFallbackProcesses` | {'int': 1994} |
| `pssShmemKb` | {'int': 1994} |
| `shmemKb` | {'int': 1994} |
| `systemdProcesses` | {'int': 1994} |
| `systemdPssKb` | {'int': 1994} |
| `tmpfsDevShmKb` | {'int': 1994} |
| `tmpfsOtherKb` | {'int': 1994} |
| `tmpfsRunKb` | {'int': 1994} |
| `tmpfsRunUserKb` | {'int': 1994} |
| `tmpfsTailnetKb` | {'int': 1994} |
| `tmpfsTotalUsedKb` | {'int': 1994} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1994} |
| `boundedLogPssKb` | {'int': 1994} |
| `boxNodeOtherPssKb` | {'int': 1994} |
| `boxSystemPssKb` | {'int': 1994} |
| `cookiePersistPssKb` | {'int': 1994} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1994} |
| `desktopOtherPssKb` | {'int': 1994} |
| `egressTunnelPssKb` | {'int': 1994} |
| `execDaemonPrimaryPssKb` | {'int': 1994} |
| `execDaemonWindowProcesses` | {'int': 1994} |
| `execDaemonWindowPssKb` | {'int': 1994} |
| `exitWatchPssKb` | {'int': 1994} |
| `kind` | {'str': 1994} |
| `memoryTuning` | {'bool': 1994} |
| `memoryWatchPssKb` | {'int': 1994} |
| `picomPssKb` | {'int': 1994} |
| `playwrightServerPssKb` | {'int': 1994} |
| `playwrightWorkerPssKb` | {'int': 1994} |
| `sandHostPssKb` | {'int': 1994} |
| `sessionSyncPssKb` | {'int': 1994} |
| `storeFusePssKb` | {'int': 1994} |
| `supervisorPssKb` | {'int': 1994} |
| `systemdJournaldPssKb` | {'int': 1994} |
| `systemdOtherPssKb` | {'int': 1994} |
| `trustAnchorsPssKb` | {'int': 1994} |
| `uaGovernorPssKb` | {'int': 1994} |
| `unrecognizedNodeProcesses` | {'int': 1994} |
| `unrecognizedNodePssKb` | {'int': 1994} |
| `unrecognizedOtherPssKb` | {'int': 1994} |
| `webBotAuthPssKb` | {'int': 1994} |
| `websockifyPssKb` | {'int': 1994} |
| `windowRouterPssKb` | {'int': 1994} |
| `x11vncPssKb` | {'int': 1994} |
| `xfcePanelPssKb` | {'int': 1994} |
| `xfwm4PssKb` | {'int': 1994} |
| `xvfbPssKb` | {'int': 1994} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 387} |
| `kind` | {'str': 387} |
| `source` | {'str': 387} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1994 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
