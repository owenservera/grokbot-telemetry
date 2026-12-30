# sandbox_telemetry_parse — 2026-12-30 12:24:34 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3087287 lines=4381
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1993 |
| `process_role_sample` | 1993 |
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
| `chromeBrowserPssKb` | {'int': 1993} |
| `chromeGpuPssKb` | {'int': 1993} |
| `chromeOtherPssKb` | {'int': 1993} |
| `chromeProcesses` | {'int': 1993} |
| `chromeProfiles` | {'int': 1993} |
| `chromeRendererMaxPssKb` | {'int': 1993} |
| `chromeRendererPssKb` | {'int': 1993} |
| `chromeRenderers` | {'int': 1993} |
| `chromeTabs` | {'int': 1993} |
| `chromeTabsProbedProfiles` | {'int': 1993} |
| `chromeUtilityPssKb` | {'int': 1993} |
| `desktopPssKb` | {'int': 1993} |
| `hostPssKb` | {'int': 1993} |
| `initMode` | {'str': 1993} |
| `kind` | {'str': 1993} |
| `memAvailableKb` | {'int': 1993} |
| `memTotalKb` | {'int': 1993} |
| `memoryTuning` | {'bool': 1993} |
| `otherPssKb` | {'int': 1993} |
| `processes` | {'int': 1993} |
| `pssFallbackProcesses` | {'int': 1993} |
| `pssShmemKb` | {'int': 1993} |
| `shmemKb` | {'int': 1993} |
| `systemdProcesses` | {'int': 1993} |
| `systemdPssKb` | {'int': 1993} |
| `tmpfsDevShmKb` | {'int': 1993} |
| `tmpfsOtherKb` | {'int': 1993} |
| `tmpfsRunKb` | {'int': 1993} |
| `tmpfsRunUserKb` | {'int': 1993} |
| `tmpfsTailnetKb` | {'int': 1993} |
| `tmpfsTotalUsedKb` | {'int': 1993} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1993} |
| `boundedLogPssKb` | {'int': 1993} |
| `boxNodeOtherPssKb` | {'int': 1993} |
| `boxSystemPssKb` | {'int': 1993} |
| `cookiePersistPssKb` | {'int': 1993} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1993} |
| `desktopOtherPssKb` | {'int': 1993} |
| `egressTunnelPssKb` | {'int': 1993} |
| `execDaemonPrimaryPssKb` | {'int': 1993} |
| `execDaemonWindowProcesses` | {'int': 1993} |
| `execDaemonWindowPssKb` | {'int': 1993} |
| `exitWatchPssKb` | {'int': 1993} |
| `kind` | {'str': 1993} |
| `memoryTuning` | {'bool': 1993} |
| `memoryWatchPssKb` | {'int': 1993} |
| `picomPssKb` | {'int': 1993} |
| `playwrightServerPssKb` | {'int': 1993} |
| `playwrightWorkerPssKb` | {'int': 1993} |
| `sandHostPssKb` | {'int': 1993} |
| `sessionSyncPssKb` | {'int': 1993} |
| `storeFusePssKb` | {'int': 1993} |
| `supervisorPssKb` | {'int': 1993} |
| `systemdJournaldPssKb` | {'int': 1993} |
| `systemdOtherPssKb` | {'int': 1993} |
| `trustAnchorsPssKb` | {'int': 1993} |
| `uaGovernorPssKb` | {'int': 1993} |
| `unrecognizedNodeProcesses` | {'int': 1993} |
| `unrecognizedNodePssKb` | {'int': 1993} |
| `unrecognizedOtherPssKb` | {'int': 1993} |
| `webBotAuthPssKb` | {'int': 1993} |
| `websockifyPssKb` | {'int': 1993} |
| `windowRouterPssKb` | {'int': 1993} |
| `x11vncPssKb` | {'int': 1993} |
| `xfcePanelPssKb` | {'int': 1993} |
| `xfwm4PssKb` | {'int': 1993} |
| `xvfbPssKb` | {'int': 1993} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 387} |
| `kind` | {'str': 387} |
| `source` | {'str': 387} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1993 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
