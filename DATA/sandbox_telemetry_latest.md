# sandbox_telemetry_parse — 2026-12-29 10:34:27 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1368653 lines=1950
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 883 |
| `process_role_sample` | 883 |
| `store_fuse_start` | 176 |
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
| `chromeBrowserPssKb` | {'int': 883} |
| `chromeGpuPssKb` | {'int': 883} |
| `chromeOtherPssKb` | {'int': 883} |
| `chromeProcesses` | {'int': 883} |
| `chromeProfiles` | {'int': 883} |
| `chromeRendererMaxPssKb` | {'int': 883} |
| `chromeRendererPssKb` | {'int': 883} |
| `chromeRenderers` | {'int': 883} |
| `chromeTabs` | {'int': 883} |
| `chromeTabsProbedProfiles` | {'int': 883} |
| `chromeUtilityPssKb` | {'int': 883} |
| `desktopPssKb` | {'int': 883} |
| `hostPssKb` | {'int': 883} |
| `initMode` | {'str': 883} |
| `kind` | {'str': 883} |
| `memAvailableKb` | {'int': 883} |
| `memTotalKb` | {'int': 883} |
| `memoryTuning` | {'bool': 883} |
| `otherPssKb` | {'int': 883} |
| `processes` | {'int': 883} |
| `pssFallbackProcesses` | {'int': 883} |
| `pssShmemKb` | {'int': 883} |
| `shmemKb` | {'int': 883} |
| `systemdProcesses` | {'int': 883} |
| `systemdPssKb` | {'int': 883} |
| `tmpfsDevShmKb` | {'int': 883} |
| `tmpfsOtherKb` | {'int': 883} |
| `tmpfsRunKb` | {'int': 883} |
| `tmpfsRunUserKb` | {'int': 883} |
| `tmpfsTailnetKb` | {'int': 883} |
| `tmpfsTotalUsedKb` | {'int': 883} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 883} |
| `boundedLogPssKb` | {'int': 883} |
| `boxNodeOtherPssKb` | {'int': 883} |
| `boxSystemPssKb` | {'int': 883} |
| `cookiePersistPssKb` | {'int': 883} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 883} |
| `desktopOtherPssKb` | {'int': 883} |
| `egressTunnelPssKb` | {'int': 883} |
| `execDaemonPrimaryPssKb` | {'int': 883} |
| `execDaemonWindowProcesses` | {'int': 883} |
| `execDaemonWindowPssKb` | {'int': 883} |
| `exitWatchPssKb` | {'int': 883} |
| `kind` | {'str': 883} |
| `memoryTuning` | {'bool': 883} |
| `memoryWatchPssKb` | {'int': 883} |
| `picomPssKb` | {'int': 883} |
| `playwrightServerPssKb` | {'int': 883} |
| `playwrightWorkerPssKb` | {'int': 883} |
| `sandHostPssKb` | {'int': 883} |
| `sessionSyncPssKb` | {'int': 883} |
| `storeFusePssKb` | {'int': 883} |
| `supervisorPssKb` | {'int': 883} |
| `systemdJournaldPssKb` | {'int': 883} |
| `systemdOtherPssKb` | {'int': 883} |
| `trustAnchorsPssKb` | {'int': 883} |
| `uaGovernorPssKb` | {'int': 883} |
| `unrecognizedNodeProcesses` | {'int': 883} |
| `unrecognizedNodePssKb` | {'int': 883} |
| `unrecognizedOtherPssKb` | {'int': 883} |
| `webBotAuthPssKb` | {'int': 883} |
| `websockifyPssKb` | {'int': 883} |
| `windowRouterPssKb` | {'int': 883} |
| `x11vncPssKb` | {'int': 883} |
| `xfcePanelPssKb` | {'int': 883} |
| `xfwm4PssKb` | {'int': 883} |
| `xvfbPssKb` | {'int': 883} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 176} |
| `kind` | {'str': 176} |
| `source` | {'str': 176} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=883 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
