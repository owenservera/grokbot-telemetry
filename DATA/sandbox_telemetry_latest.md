# sandbox_telemetry_parse — 2026-12-31 16:42:17 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4926591 lines=7016
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3179 |
| `process_role_sample` | 3179 |
| `store_fuse_start` | 646 |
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
| `chromeBrowserPssKb` | {'int': 3179} |
| `chromeGpuPssKb` | {'int': 3179} |
| `chromeOtherPssKb` | {'int': 3179} |
| `chromeProcesses` | {'int': 3179} |
| `chromeProfiles` | {'int': 3179} |
| `chromeRendererMaxPssKb` | {'int': 3179} |
| `chromeRendererPssKb` | {'int': 3179} |
| `chromeRenderers` | {'int': 3179} |
| `chromeTabs` | {'int': 3179} |
| `chromeTabsProbedProfiles` | {'int': 3179} |
| `chromeUtilityPssKb` | {'int': 3179} |
| `desktopPssKb` | {'int': 3179} |
| `hostPssKb` | {'int': 3179} |
| `initMode` | {'str': 3179} |
| `kind` | {'str': 3179} |
| `memAvailableKb` | {'int': 3179} |
| `memTotalKb` | {'int': 3179} |
| `memoryTuning` | {'bool': 3179} |
| `otherPssKb` | {'int': 3179} |
| `processes` | {'int': 3179} |
| `pssFallbackProcesses` | {'int': 3179} |
| `pssShmemKb` | {'int': 3179} |
| `shmemKb` | {'int': 3179} |
| `systemdProcesses` | {'int': 3179} |
| `systemdPssKb` | {'int': 3179} |
| `tmpfsDevShmKb` | {'int': 3179} |
| `tmpfsOtherKb` | {'int': 3179} |
| `tmpfsRunKb` | {'int': 3179} |
| `tmpfsRunUserKb` | {'int': 3179} |
| `tmpfsTailnetKb` | {'int': 3179} |
| `tmpfsTotalUsedKb` | {'int': 3179} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3179} |
| `boundedLogPssKb` | {'int': 3179} |
| `boxNodeOtherPssKb` | {'int': 3179} |
| `boxSystemPssKb` | {'int': 3179} |
| `cookiePersistPssKb` | {'int': 3179} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3179} |
| `desktopOtherPssKb` | {'int': 3179} |
| `egressTunnelPssKb` | {'int': 3179} |
| `execDaemonPrimaryPssKb` | {'int': 3179} |
| `execDaemonWindowProcesses` | {'int': 3179} |
| `execDaemonWindowPssKb` | {'int': 3179} |
| `exitWatchPssKb` | {'int': 3179} |
| `kind` | {'str': 3179} |
| `memoryTuning` | {'bool': 3179} |
| `memoryWatchPssKb` | {'int': 3179} |
| `picomPssKb` | {'int': 3179} |
| `playwrightServerPssKb` | {'int': 3179} |
| `playwrightWorkerPssKb` | {'int': 3179} |
| `sandHostPssKb` | {'int': 3179} |
| `sessionSyncPssKb` | {'int': 3179} |
| `storeFusePssKb` | {'int': 3179} |
| `supervisorPssKb` | {'int': 3179} |
| `systemdJournaldPssKb` | {'int': 3179} |
| `systemdOtherPssKb` | {'int': 3179} |
| `trustAnchorsPssKb` | {'int': 3179} |
| `uaGovernorPssKb` | {'int': 3179} |
| `unrecognizedNodeProcesses` | {'int': 3179} |
| `unrecognizedNodePssKb` | {'int': 3179} |
| `unrecognizedOtherPssKb` | {'int': 3179} |
| `webBotAuthPssKb` | {'int': 3179} |
| `websockifyPssKb` | {'int': 3179} |
| `windowRouterPssKb` | {'int': 3179} |
| `x11vncPssKb` | {'int': 3179} |
| `xfcePanelPssKb` | {'int': 3179} |
| `xfwm4PssKb` | {'int': 3179} |
| `xvfbPssKb` | {'int': 3179} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 646} |
| `kind` | {'str': 646} |
| `source` | {'str': 646} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3179 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
