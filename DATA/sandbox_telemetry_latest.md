# sandbox_telemetry_parse — 2026-12-31 10:14:40 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4493999 lines=6397
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2900 |
| `process_role_sample` | 2900 |
| `store_fuse_start` | 585 |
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
| `chromeBrowserPssKb` | {'int': 2900} |
| `chromeGpuPssKb` | {'int': 2900} |
| `chromeOtherPssKb` | {'int': 2900} |
| `chromeProcesses` | {'int': 2900} |
| `chromeProfiles` | {'int': 2900} |
| `chromeRendererMaxPssKb` | {'int': 2900} |
| `chromeRendererPssKb` | {'int': 2900} |
| `chromeRenderers` | {'int': 2900} |
| `chromeTabs` | {'int': 2900} |
| `chromeTabsProbedProfiles` | {'int': 2900} |
| `chromeUtilityPssKb` | {'int': 2900} |
| `desktopPssKb` | {'int': 2900} |
| `hostPssKb` | {'int': 2900} |
| `initMode` | {'str': 2900} |
| `kind` | {'str': 2900} |
| `memAvailableKb` | {'int': 2900} |
| `memTotalKb` | {'int': 2900} |
| `memoryTuning` | {'bool': 2900} |
| `otherPssKb` | {'int': 2900} |
| `processes` | {'int': 2900} |
| `pssFallbackProcesses` | {'int': 2900} |
| `pssShmemKb` | {'int': 2900} |
| `shmemKb` | {'int': 2900} |
| `systemdProcesses` | {'int': 2900} |
| `systemdPssKb` | {'int': 2900} |
| `tmpfsDevShmKb` | {'int': 2900} |
| `tmpfsOtherKb` | {'int': 2900} |
| `tmpfsRunKb` | {'int': 2900} |
| `tmpfsRunUserKb` | {'int': 2900} |
| `tmpfsTailnetKb` | {'int': 2900} |
| `tmpfsTotalUsedKb` | {'int': 2900} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2900} |
| `boundedLogPssKb` | {'int': 2900} |
| `boxNodeOtherPssKb` | {'int': 2900} |
| `boxSystemPssKb` | {'int': 2900} |
| `cookiePersistPssKb` | {'int': 2900} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2900} |
| `desktopOtherPssKb` | {'int': 2900} |
| `egressTunnelPssKb` | {'int': 2900} |
| `execDaemonPrimaryPssKb` | {'int': 2900} |
| `execDaemonWindowProcesses` | {'int': 2900} |
| `execDaemonWindowPssKb` | {'int': 2900} |
| `exitWatchPssKb` | {'int': 2900} |
| `kind` | {'str': 2900} |
| `memoryTuning` | {'bool': 2900} |
| `memoryWatchPssKb` | {'int': 2900} |
| `picomPssKb` | {'int': 2900} |
| `playwrightServerPssKb` | {'int': 2900} |
| `playwrightWorkerPssKb` | {'int': 2900} |
| `sandHostPssKb` | {'int': 2900} |
| `sessionSyncPssKb` | {'int': 2900} |
| `storeFusePssKb` | {'int': 2900} |
| `supervisorPssKb` | {'int': 2900} |
| `systemdJournaldPssKb` | {'int': 2900} |
| `systemdOtherPssKb` | {'int': 2900} |
| `trustAnchorsPssKb` | {'int': 2900} |
| `uaGovernorPssKb` | {'int': 2900} |
| `unrecognizedNodeProcesses` | {'int': 2900} |
| `unrecognizedNodePssKb` | {'int': 2900} |
| `unrecognizedOtherPssKb` | {'int': 2900} |
| `webBotAuthPssKb` | {'int': 2900} |
| `websockifyPssKb` | {'int': 2900} |
| `windowRouterPssKb` | {'int': 2900} |
| `x11vncPssKb` | {'int': 2900} |
| `xfcePanelPssKb` | {'int': 2900} |
| `xfwm4PssKb` | {'int': 2900} |
| `xvfbPssKb` | {'int': 2900} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 585} |
| `kind` | {'str': 585} |
| `source` | {'str': 585} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2900 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
