# sandbox_telemetry_parse — 2026-12-31 00:29:34 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3876798 lines=5513
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2502 |
| `process_role_sample` | 2502 |
| `store_fuse_start` | 497 |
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
| `chromeBrowserPssKb` | {'int': 2502} |
| `chromeGpuPssKb` | {'int': 2502} |
| `chromeOtherPssKb` | {'int': 2502} |
| `chromeProcesses` | {'int': 2502} |
| `chromeProfiles` | {'int': 2502} |
| `chromeRendererMaxPssKb` | {'int': 2502} |
| `chromeRendererPssKb` | {'int': 2502} |
| `chromeRenderers` | {'int': 2502} |
| `chromeTabs` | {'int': 2502} |
| `chromeTabsProbedProfiles` | {'int': 2502} |
| `chromeUtilityPssKb` | {'int': 2502} |
| `desktopPssKb` | {'int': 2502} |
| `hostPssKb` | {'int': 2502} |
| `initMode` | {'str': 2502} |
| `kind` | {'str': 2502} |
| `memAvailableKb` | {'int': 2502} |
| `memTotalKb` | {'int': 2502} |
| `memoryTuning` | {'bool': 2502} |
| `otherPssKb` | {'int': 2502} |
| `processes` | {'int': 2502} |
| `pssFallbackProcesses` | {'int': 2502} |
| `pssShmemKb` | {'int': 2502} |
| `shmemKb` | {'int': 2502} |
| `systemdProcesses` | {'int': 2502} |
| `systemdPssKb` | {'int': 2502} |
| `tmpfsDevShmKb` | {'int': 2502} |
| `tmpfsOtherKb` | {'int': 2502} |
| `tmpfsRunKb` | {'int': 2502} |
| `tmpfsRunUserKb` | {'int': 2502} |
| `tmpfsTailnetKb` | {'int': 2502} |
| `tmpfsTotalUsedKb` | {'int': 2502} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2502} |
| `boundedLogPssKb` | {'int': 2502} |
| `boxNodeOtherPssKb` | {'int': 2502} |
| `boxSystemPssKb` | {'int': 2502} |
| `cookiePersistPssKb` | {'int': 2502} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2502} |
| `desktopOtherPssKb` | {'int': 2502} |
| `egressTunnelPssKb` | {'int': 2502} |
| `execDaemonPrimaryPssKb` | {'int': 2502} |
| `execDaemonWindowProcesses` | {'int': 2502} |
| `execDaemonWindowPssKb` | {'int': 2502} |
| `exitWatchPssKb` | {'int': 2502} |
| `kind` | {'str': 2502} |
| `memoryTuning` | {'bool': 2502} |
| `memoryWatchPssKb` | {'int': 2502} |
| `picomPssKb` | {'int': 2502} |
| `playwrightServerPssKb` | {'int': 2502} |
| `playwrightWorkerPssKb` | {'int': 2502} |
| `sandHostPssKb` | {'int': 2502} |
| `sessionSyncPssKb` | {'int': 2502} |
| `storeFusePssKb` | {'int': 2502} |
| `supervisorPssKb` | {'int': 2502} |
| `systemdJournaldPssKb` | {'int': 2502} |
| `systemdOtherPssKb` | {'int': 2502} |
| `trustAnchorsPssKb` | {'int': 2502} |
| `uaGovernorPssKb` | {'int': 2502} |
| `unrecognizedNodeProcesses` | {'int': 2502} |
| `unrecognizedNodePssKb` | {'int': 2502} |
| `unrecognizedOtherPssKb` | {'int': 2502} |
| `webBotAuthPssKb` | {'int': 2502} |
| `websockifyPssKb` | {'int': 2502} |
| `windowRouterPssKb` | {'int': 2502} |
| `x11vncPssKb` | {'int': 2502} |
| `xfcePanelPssKb` | {'int': 2502} |
| `xfwm4PssKb` | {'int': 2502} |
| `xvfbPssKb` | {'int': 2502} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 497} |
| `kind` | {'str': 497} |
| `source` | {'str': 497} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2502 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
