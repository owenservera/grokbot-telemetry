# sandbox_telemetry_parse — 2026-12-30 13:56:29 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3189666 lines=4528
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2059 |
| `process_role_sample` | 2059 |
| `store_fuse_start` | 402 |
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
| `chromeBrowserPssKb` | {'int': 2059} |
| `chromeGpuPssKb` | {'int': 2059} |
| `chromeOtherPssKb` | {'int': 2059} |
| `chromeProcesses` | {'int': 2059} |
| `chromeProfiles` | {'int': 2059} |
| `chromeRendererMaxPssKb` | {'int': 2059} |
| `chromeRendererPssKb` | {'int': 2059} |
| `chromeRenderers` | {'int': 2059} |
| `chromeTabs` | {'int': 2059} |
| `chromeTabsProbedProfiles` | {'int': 2059} |
| `chromeUtilityPssKb` | {'int': 2059} |
| `desktopPssKb` | {'int': 2059} |
| `hostPssKb` | {'int': 2059} |
| `initMode` | {'str': 2059} |
| `kind` | {'str': 2059} |
| `memAvailableKb` | {'int': 2059} |
| `memTotalKb` | {'int': 2059} |
| `memoryTuning` | {'bool': 2059} |
| `otherPssKb` | {'int': 2059} |
| `processes` | {'int': 2059} |
| `pssFallbackProcesses` | {'int': 2059} |
| `pssShmemKb` | {'int': 2059} |
| `shmemKb` | {'int': 2059} |
| `systemdProcesses` | {'int': 2059} |
| `systemdPssKb` | {'int': 2059} |
| `tmpfsDevShmKb` | {'int': 2059} |
| `tmpfsOtherKb` | {'int': 2059} |
| `tmpfsRunKb` | {'int': 2059} |
| `tmpfsRunUserKb` | {'int': 2059} |
| `tmpfsTailnetKb` | {'int': 2059} |
| `tmpfsTotalUsedKb` | {'int': 2059} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2059} |
| `boundedLogPssKb` | {'int': 2059} |
| `boxNodeOtherPssKb` | {'int': 2059} |
| `boxSystemPssKb` | {'int': 2059} |
| `cookiePersistPssKb` | {'int': 2059} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2059} |
| `desktopOtherPssKb` | {'int': 2059} |
| `egressTunnelPssKb` | {'int': 2059} |
| `execDaemonPrimaryPssKb` | {'int': 2059} |
| `execDaemonWindowProcesses` | {'int': 2059} |
| `execDaemonWindowPssKb` | {'int': 2059} |
| `exitWatchPssKb` | {'int': 2059} |
| `kind` | {'str': 2059} |
| `memoryTuning` | {'bool': 2059} |
| `memoryWatchPssKb` | {'int': 2059} |
| `picomPssKb` | {'int': 2059} |
| `playwrightServerPssKb` | {'int': 2059} |
| `playwrightWorkerPssKb` | {'int': 2059} |
| `sandHostPssKb` | {'int': 2059} |
| `sessionSyncPssKb` | {'int': 2059} |
| `storeFusePssKb` | {'int': 2059} |
| `supervisorPssKb` | {'int': 2059} |
| `systemdJournaldPssKb` | {'int': 2059} |
| `systemdOtherPssKb` | {'int': 2059} |
| `trustAnchorsPssKb` | {'int': 2059} |
| `uaGovernorPssKb` | {'int': 2059} |
| `unrecognizedNodeProcesses` | {'int': 2059} |
| `unrecognizedNodePssKb` | {'int': 2059} |
| `unrecognizedOtherPssKb` | {'int': 2059} |
| `webBotAuthPssKb` | {'int': 2059} |
| `websockifyPssKb` | {'int': 2059} |
| `windowRouterPssKb` | {'int': 2059} |
| `x11vncPssKb` | {'int': 2059} |
| `xfcePanelPssKb` | {'int': 2059} |
| `xfwm4PssKb` | {'int': 2059} |
| `xvfbPssKb` | {'int': 2059} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 402} |
| `kind` | {'str': 402} |
| `source` | {'str': 402} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2059 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
