# sandbox_telemetry_parse — 2026-12-30 23:40:38 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3831654 lines=5446
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2473 |
| `process_role_sample` | 2473 |
| `store_fuse_start` | 488 |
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
| `chromeBrowserPssKb` | {'int': 2473} |
| `chromeGpuPssKb` | {'int': 2473} |
| `chromeOtherPssKb` | {'int': 2473} |
| `chromeProcesses` | {'int': 2473} |
| `chromeProfiles` | {'int': 2473} |
| `chromeRendererMaxPssKb` | {'int': 2473} |
| `chromeRendererPssKb` | {'int': 2473} |
| `chromeRenderers` | {'int': 2473} |
| `chromeTabs` | {'int': 2473} |
| `chromeTabsProbedProfiles` | {'int': 2473} |
| `chromeUtilityPssKb` | {'int': 2473} |
| `desktopPssKb` | {'int': 2473} |
| `hostPssKb` | {'int': 2473} |
| `initMode` | {'str': 2473} |
| `kind` | {'str': 2473} |
| `memAvailableKb` | {'int': 2473} |
| `memTotalKb` | {'int': 2473} |
| `memoryTuning` | {'bool': 2473} |
| `otherPssKb` | {'int': 2473} |
| `processes` | {'int': 2473} |
| `pssFallbackProcesses` | {'int': 2473} |
| `pssShmemKb` | {'int': 2473} |
| `shmemKb` | {'int': 2473} |
| `systemdProcesses` | {'int': 2473} |
| `systemdPssKb` | {'int': 2473} |
| `tmpfsDevShmKb` | {'int': 2473} |
| `tmpfsOtherKb` | {'int': 2473} |
| `tmpfsRunKb` | {'int': 2473} |
| `tmpfsRunUserKb` | {'int': 2473} |
| `tmpfsTailnetKb` | {'int': 2473} |
| `tmpfsTotalUsedKb` | {'int': 2473} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2473} |
| `boundedLogPssKb` | {'int': 2473} |
| `boxNodeOtherPssKb` | {'int': 2473} |
| `boxSystemPssKb` | {'int': 2473} |
| `cookiePersistPssKb` | {'int': 2473} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2473} |
| `desktopOtherPssKb` | {'int': 2473} |
| `egressTunnelPssKb` | {'int': 2473} |
| `execDaemonPrimaryPssKb` | {'int': 2473} |
| `execDaemonWindowProcesses` | {'int': 2473} |
| `execDaemonWindowPssKb` | {'int': 2473} |
| `exitWatchPssKb` | {'int': 2473} |
| `kind` | {'str': 2473} |
| `memoryTuning` | {'bool': 2473} |
| `memoryWatchPssKb` | {'int': 2473} |
| `picomPssKb` | {'int': 2473} |
| `playwrightServerPssKb` | {'int': 2473} |
| `playwrightWorkerPssKb` | {'int': 2473} |
| `sandHostPssKb` | {'int': 2473} |
| `sessionSyncPssKb` | {'int': 2473} |
| `storeFusePssKb` | {'int': 2473} |
| `supervisorPssKb` | {'int': 2473} |
| `systemdJournaldPssKb` | {'int': 2473} |
| `systemdOtherPssKb` | {'int': 2473} |
| `trustAnchorsPssKb` | {'int': 2473} |
| `uaGovernorPssKb` | {'int': 2473} |
| `unrecognizedNodeProcesses` | {'int': 2473} |
| `unrecognizedNodePssKb` | {'int': 2473} |
| `unrecognizedOtherPssKb` | {'int': 2473} |
| `webBotAuthPssKb` | {'int': 2473} |
| `websockifyPssKb` | {'int': 2473} |
| `windowRouterPssKb` | {'int': 2473} |
| `x11vncPssKb` | {'int': 2473} |
| `xfcePanelPssKb` | {'int': 2473} |
| `xfwm4PssKb` | {'int': 2473} |
| `xvfbPssKb` | {'int': 2473} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 488} |
| `kind` | {'str': 488} |
| `source` | {'str': 488} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2473 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
