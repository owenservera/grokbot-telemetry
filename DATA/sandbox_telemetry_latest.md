# sandbox_telemetry_parse — 2026-12-30 21:54:37 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3710724 lines=5274
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2395 |
| `process_role_sample` | 2395 |
| `store_fuse_start` | 472 |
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
| `chromeBrowserPssKb` | {'int': 2395} |
| `chromeGpuPssKb` | {'int': 2395} |
| `chromeOtherPssKb` | {'int': 2395} |
| `chromeProcesses` | {'int': 2395} |
| `chromeProfiles` | {'int': 2395} |
| `chromeRendererMaxPssKb` | {'int': 2395} |
| `chromeRendererPssKb` | {'int': 2395} |
| `chromeRenderers` | {'int': 2395} |
| `chromeTabs` | {'int': 2395} |
| `chromeTabsProbedProfiles` | {'int': 2395} |
| `chromeUtilityPssKb` | {'int': 2395} |
| `desktopPssKb` | {'int': 2395} |
| `hostPssKb` | {'int': 2395} |
| `initMode` | {'str': 2395} |
| `kind` | {'str': 2395} |
| `memAvailableKb` | {'int': 2395} |
| `memTotalKb` | {'int': 2395} |
| `memoryTuning` | {'bool': 2395} |
| `otherPssKb` | {'int': 2395} |
| `processes` | {'int': 2395} |
| `pssFallbackProcesses` | {'int': 2395} |
| `pssShmemKb` | {'int': 2395} |
| `shmemKb` | {'int': 2395} |
| `systemdProcesses` | {'int': 2395} |
| `systemdPssKb` | {'int': 2395} |
| `tmpfsDevShmKb` | {'int': 2395} |
| `tmpfsOtherKb` | {'int': 2395} |
| `tmpfsRunKb` | {'int': 2395} |
| `tmpfsRunUserKb` | {'int': 2395} |
| `tmpfsTailnetKb` | {'int': 2395} |
| `tmpfsTotalUsedKb` | {'int': 2395} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2395} |
| `boundedLogPssKb` | {'int': 2395} |
| `boxNodeOtherPssKb` | {'int': 2395} |
| `boxSystemPssKb` | {'int': 2395} |
| `cookiePersistPssKb` | {'int': 2395} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2395} |
| `desktopOtherPssKb` | {'int': 2395} |
| `egressTunnelPssKb` | {'int': 2395} |
| `execDaemonPrimaryPssKb` | {'int': 2395} |
| `execDaemonWindowProcesses` | {'int': 2395} |
| `execDaemonWindowPssKb` | {'int': 2395} |
| `exitWatchPssKb` | {'int': 2395} |
| `kind` | {'str': 2395} |
| `memoryTuning` | {'bool': 2395} |
| `memoryWatchPssKb` | {'int': 2395} |
| `picomPssKb` | {'int': 2395} |
| `playwrightServerPssKb` | {'int': 2395} |
| `playwrightWorkerPssKb` | {'int': 2395} |
| `sandHostPssKb` | {'int': 2395} |
| `sessionSyncPssKb` | {'int': 2395} |
| `storeFusePssKb` | {'int': 2395} |
| `supervisorPssKb` | {'int': 2395} |
| `systemdJournaldPssKb` | {'int': 2395} |
| `systemdOtherPssKb` | {'int': 2395} |
| `trustAnchorsPssKb` | {'int': 2395} |
| `uaGovernorPssKb` | {'int': 2395} |
| `unrecognizedNodeProcesses` | {'int': 2395} |
| `unrecognizedNodePssKb` | {'int': 2395} |
| `unrecognizedOtherPssKb` | {'int': 2395} |
| `webBotAuthPssKb` | {'int': 2395} |
| `websockifyPssKb` | {'int': 2395} |
| `windowRouterPssKb` | {'int': 2395} |
| `x11vncPssKb` | {'int': 2395} |
| `xfcePanelPssKb` | {'int': 2395} |
| `xfwm4PssKb` | {'int': 2395} |
| `xvfbPssKb` | {'int': 2395} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 472} |
| `kind` | {'str': 472} |
| `source` | {'str': 472} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2395 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
