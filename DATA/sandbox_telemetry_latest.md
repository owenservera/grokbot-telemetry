# sandbox_telemetry_parse — 2026-12-31 19:43:24 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5099521 lines=7273
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3290 |
| `process_role_sample` | 3290 |
| `store_fuse_start` | 681 |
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
| `chromeBrowserPssKb` | {'int': 3290} |
| `chromeGpuPssKb` | {'int': 3290} |
| `chromeOtherPssKb` | {'int': 3290} |
| `chromeProcesses` | {'int': 3290} |
| `chromeProfiles` | {'int': 3290} |
| `chromeRendererMaxPssKb` | {'int': 3290} |
| `chromeRendererPssKb` | {'int': 3290} |
| `chromeRenderers` | {'int': 3290} |
| `chromeTabs` | {'int': 3290} |
| `chromeTabsProbedProfiles` | {'int': 3290} |
| `chromeUtilityPssKb` | {'int': 3290} |
| `desktopPssKb` | {'int': 3290} |
| `hostPssKb` | {'int': 3290} |
| `initMode` | {'str': 3290} |
| `kind` | {'str': 3290} |
| `memAvailableKb` | {'int': 3290} |
| `memTotalKb` | {'int': 3290} |
| `memoryTuning` | {'bool': 3290} |
| `otherPssKb` | {'int': 3290} |
| `processes` | {'int': 3290} |
| `pssFallbackProcesses` | {'int': 3290} |
| `pssShmemKb` | {'int': 3290} |
| `shmemKb` | {'int': 3290} |
| `systemdProcesses` | {'int': 3290} |
| `systemdPssKb` | {'int': 3290} |
| `tmpfsDevShmKb` | {'int': 3290} |
| `tmpfsOtherKb` | {'int': 3290} |
| `tmpfsRunKb` | {'int': 3290} |
| `tmpfsRunUserKb` | {'int': 3290} |
| `tmpfsTailnetKb` | {'int': 3290} |
| `tmpfsTotalUsedKb` | {'int': 3290} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3290} |
| `boundedLogPssKb` | {'int': 3290} |
| `boxNodeOtherPssKb` | {'int': 3290} |
| `boxSystemPssKb` | {'int': 3290} |
| `cookiePersistPssKb` | {'int': 3290} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3290} |
| `desktopOtherPssKb` | {'int': 3290} |
| `egressTunnelPssKb` | {'int': 3290} |
| `execDaemonPrimaryPssKb` | {'int': 3290} |
| `execDaemonWindowProcesses` | {'int': 3290} |
| `execDaemonWindowPssKb` | {'int': 3290} |
| `exitWatchPssKb` | {'int': 3290} |
| `kind` | {'str': 3290} |
| `memoryTuning` | {'bool': 3290} |
| `memoryWatchPssKb` | {'int': 3290} |
| `picomPssKb` | {'int': 3290} |
| `playwrightServerPssKb` | {'int': 3290} |
| `playwrightWorkerPssKb` | {'int': 3290} |
| `sandHostPssKb` | {'int': 3290} |
| `sessionSyncPssKb` | {'int': 3290} |
| `storeFusePssKb` | {'int': 3290} |
| `supervisorPssKb` | {'int': 3290} |
| `systemdJournaldPssKb` | {'int': 3290} |
| `systemdOtherPssKb` | {'int': 3290} |
| `trustAnchorsPssKb` | {'int': 3290} |
| `uaGovernorPssKb` | {'int': 3290} |
| `unrecognizedNodeProcesses` | {'int': 3290} |
| `unrecognizedNodePssKb` | {'int': 3290} |
| `unrecognizedOtherPssKb` | {'int': 3290} |
| `webBotAuthPssKb` | {'int': 3290} |
| `websockifyPssKb` | {'int': 3290} |
| `windowRouterPssKb` | {'int': 3290} |
| `x11vncPssKb` | {'int': 3290} |
| `xfcePanelPssKb` | {'int': 3290} |
| `xfwm4PssKb` | {'int': 3290} |
| `xvfbPssKb` | {'int': 3290} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 681} |
| `kind` | {'str': 681} |
| `source` | {'str': 681} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3290 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
