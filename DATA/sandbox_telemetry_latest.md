# sandbox_telemetry_parse — 2026-12-31 19:58:52 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5118218 lines=7301
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3302 |
| `process_role_sample` | 3302 |
| `store_fuse_start` | 685 |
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
| `chromeBrowserPssKb` | {'int': 3302} |
| `chromeGpuPssKb` | {'int': 3302} |
| `chromeOtherPssKb` | {'int': 3302} |
| `chromeProcesses` | {'int': 3302} |
| `chromeProfiles` | {'int': 3302} |
| `chromeRendererMaxPssKb` | {'int': 3302} |
| `chromeRendererPssKb` | {'int': 3302} |
| `chromeRenderers` | {'int': 3302} |
| `chromeTabs` | {'int': 3302} |
| `chromeTabsProbedProfiles` | {'int': 3302} |
| `chromeUtilityPssKb` | {'int': 3302} |
| `desktopPssKb` | {'int': 3302} |
| `hostPssKb` | {'int': 3302} |
| `initMode` | {'str': 3302} |
| `kind` | {'str': 3302} |
| `memAvailableKb` | {'int': 3302} |
| `memTotalKb` | {'int': 3302} |
| `memoryTuning` | {'bool': 3302} |
| `otherPssKb` | {'int': 3302} |
| `processes` | {'int': 3302} |
| `pssFallbackProcesses` | {'int': 3302} |
| `pssShmemKb` | {'int': 3302} |
| `shmemKb` | {'int': 3302} |
| `systemdProcesses` | {'int': 3302} |
| `systemdPssKb` | {'int': 3302} |
| `tmpfsDevShmKb` | {'int': 3302} |
| `tmpfsOtherKb` | {'int': 3302} |
| `tmpfsRunKb` | {'int': 3302} |
| `tmpfsRunUserKb` | {'int': 3302} |
| `tmpfsTailnetKb` | {'int': 3302} |
| `tmpfsTotalUsedKb` | {'int': 3302} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3302} |
| `boundedLogPssKb` | {'int': 3302} |
| `boxNodeOtherPssKb` | {'int': 3302} |
| `boxSystemPssKb` | {'int': 3302} |
| `cookiePersistPssKb` | {'int': 3302} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3302} |
| `desktopOtherPssKb` | {'int': 3302} |
| `egressTunnelPssKb` | {'int': 3302} |
| `execDaemonPrimaryPssKb` | {'int': 3302} |
| `execDaemonWindowProcesses` | {'int': 3302} |
| `execDaemonWindowPssKb` | {'int': 3302} |
| `exitWatchPssKb` | {'int': 3302} |
| `kind` | {'str': 3302} |
| `memoryTuning` | {'bool': 3302} |
| `memoryWatchPssKb` | {'int': 3302} |
| `picomPssKb` | {'int': 3302} |
| `playwrightServerPssKb` | {'int': 3302} |
| `playwrightWorkerPssKb` | {'int': 3302} |
| `sandHostPssKb` | {'int': 3302} |
| `sessionSyncPssKb` | {'int': 3302} |
| `storeFusePssKb` | {'int': 3302} |
| `supervisorPssKb` | {'int': 3302} |
| `systemdJournaldPssKb` | {'int': 3302} |
| `systemdOtherPssKb` | {'int': 3302} |
| `trustAnchorsPssKb` | {'int': 3302} |
| `uaGovernorPssKb` | {'int': 3302} |
| `unrecognizedNodeProcesses` | {'int': 3302} |
| `unrecognizedNodePssKb` | {'int': 3302} |
| `unrecognizedOtherPssKb` | {'int': 3302} |
| `webBotAuthPssKb` | {'int': 3302} |
| `websockifyPssKb` | {'int': 3302} |
| `windowRouterPssKb` | {'int': 3302} |
| `x11vncPssKb` | {'int': 3302} |
| `xfcePanelPssKb` | {'int': 3302} |
| `xfwm4PssKb` | {'int': 3302} |
| `xvfbPssKb` | {'int': 3302} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 685} |
| `kind` | {'str': 685} |
| `source` | {'str': 685} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3302 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
