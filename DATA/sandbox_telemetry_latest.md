# sandbox_telemetry_parse — 2026-12-31 18:59:51 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5056018 lines=7210
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3262 |
| `process_role_sample` | 3262 |
| `store_fuse_start` | 674 |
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
| `chromeBrowserPssKb` | {'int': 3262} |
| `chromeGpuPssKb` | {'int': 3262} |
| `chromeOtherPssKb` | {'int': 3262} |
| `chromeProcesses` | {'int': 3262} |
| `chromeProfiles` | {'int': 3262} |
| `chromeRendererMaxPssKb` | {'int': 3262} |
| `chromeRendererPssKb` | {'int': 3262} |
| `chromeRenderers` | {'int': 3262} |
| `chromeTabs` | {'int': 3262} |
| `chromeTabsProbedProfiles` | {'int': 3262} |
| `chromeUtilityPssKb` | {'int': 3262} |
| `desktopPssKb` | {'int': 3262} |
| `hostPssKb` | {'int': 3262} |
| `initMode` | {'str': 3262} |
| `kind` | {'str': 3262} |
| `memAvailableKb` | {'int': 3262} |
| `memTotalKb` | {'int': 3262} |
| `memoryTuning` | {'bool': 3262} |
| `otherPssKb` | {'int': 3262} |
| `processes` | {'int': 3262} |
| `pssFallbackProcesses` | {'int': 3262} |
| `pssShmemKb` | {'int': 3262} |
| `shmemKb` | {'int': 3262} |
| `systemdProcesses` | {'int': 3262} |
| `systemdPssKb` | {'int': 3262} |
| `tmpfsDevShmKb` | {'int': 3262} |
| `tmpfsOtherKb` | {'int': 3262} |
| `tmpfsRunKb` | {'int': 3262} |
| `tmpfsRunUserKb` | {'int': 3262} |
| `tmpfsTailnetKb` | {'int': 3262} |
| `tmpfsTotalUsedKb` | {'int': 3262} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3262} |
| `boundedLogPssKb` | {'int': 3262} |
| `boxNodeOtherPssKb` | {'int': 3262} |
| `boxSystemPssKb` | {'int': 3262} |
| `cookiePersistPssKb` | {'int': 3262} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3262} |
| `desktopOtherPssKb` | {'int': 3262} |
| `egressTunnelPssKb` | {'int': 3262} |
| `execDaemonPrimaryPssKb` | {'int': 3262} |
| `execDaemonWindowProcesses` | {'int': 3262} |
| `execDaemonWindowPssKb` | {'int': 3262} |
| `exitWatchPssKb` | {'int': 3262} |
| `kind` | {'str': 3262} |
| `memoryTuning` | {'bool': 3262} |
| `memoryWatchPssKb` | {'int': 3262} |
| `picomPssKb` | {'int': 3262} |
| `playwrightServerPssKb` | {'int': 3262} |
| `playwrightWorkerPssKb` | {'int': 3262} |
| `sandHostPssKb` | {'int': 3262} |
| `sessionSyncPssKb` | {'int': 3262} |
| `storeFusePssKb` | {'int': 3262} |
| `supervisorPssKb` | {'int': 3262} |
| `systemdJournaldPssKb` | {'int': 3262} |
| `systemdOtherPssKb` | {'int': 3262} |
| `trustAnchorsPssKb` | {'int': 3262} |
| `uaGovernorPssKb` | {'int': 3262} |
| `unrecognizedNodeProcesses` | {'int': 3262} |
| `unrecognizedNodePssKb` | {'int': 3262} |
| `unrecognizedOtherPssKb` | {'int': 3262} |
| `webBotAuthPssKb` | {'int': 3262} |
| `websockifyPssKb` | {'int': 3262} |
| `windowRouterPssKb` | {'int': 3262} |
| `x11vncPssKb` | {'int': 3262} |
| `xfcePanelPssKb` | {'int': 3262} |
| `xfwm4PssKb` | {'int': 3262} |
| `xvfbPssKb` | {'int': 3262} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 674} |
| `kind` | {'str': 674} |
| `source` | {'str': 674} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3262 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
