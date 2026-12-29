# sandbox_telemetry_parse — 2026-12-29 08:25:25 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1217063 lines=1737
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 785 |
| `process_role_sample` | 785 |
| `store_fuse_start` | 159 |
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
| `chromeBrowserPssKb` | {'int': 785} |
| `chromeGpuPssKb` | {'int': 785} |
| `chromeOtherPssKb` | {'int': 785} |
| `chromeProcesses` | {'int': 785} |
| `chromeProfiles` | {'int': 785} |
| `chromeRendererMaxPssKb` | {'int': 785} |
| `chromeRendererPssKb` | {'int': 785} |
| `chromeRenderers` | {'int': 785} |
| `chromeTabs` | {'int': 785} |
| `chromeTabsProbedProfiles` | {'int': 785} |
| `chromeUtilityPssKb` | {'int': 785} |
| `desktopPssKb` | {'int': 785} |
| `hostPssKb` | {'int': 785} |
| `initMode` | {'str': 785} |
| `kind` | {'str': 785} |
| `memAvailableKb` | {'int': 785} |
| `memTotalKb` | {'int': 785} |
| `memoryTuning` | {'bool': 785} |
| `otherPssKb` | {'int': 785} |
| `processes` | {'int': 785} |
| `pssFallbackProcesses` | {'int': 785} |
| `pssShmemKb` | {'int': 785} |
| `shmemKb` | {'int': 785} |
| `systemdProcesses` | {'int': 785} |
| `systemdPssKb` | {'int': 785} |
| `tmpfsDevShmKb` | {'int': 785} |
| `tmpfsOtherKb` | {'int': 785} |
| `tmpfsRunKb` | {'int': 785} |
| `tmpfsRunUserKb` | {'int': 785} |
| `tmpfsTailnetKb` | {'int': 785} |
| `tmpfsTotalUsedKb` | {'int': 785} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 785} |
| `boundedLogPssKb` | {'int': 785} |
| `boxNodeOtherPssKb` | {'int': 785} |
| `boxSystemPssKb` | {'int': 785} |
| `cookiePersistPssKb` | {'int': 785} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 785} |
| `desktopOtherPssKb` | {'int': 785} |
| `egressTunnelPssKb` | {'int': 785} |
| `execDaemonPrimaryPssKb` | {'int': 785} |
| `execDaemonWindowProcesses` | {'int': 785} |
| `execDaemonWindowPssKb` | {'int': 785} |
| `exitWatchPssKb` | {'int': 785} |
| `kind` | {'str': 785} |
| `memoryTuning` | {'bool': 785} |
| `memoryWatchPssKb` | {'int': 785} |
| `picomPssKb` | {'int': 785} |
| `playwrightServerPssKb` | {'int': 785} |
| `playwrightWorkerPssKb` | {'int': 785} |
| `sandHostPssKb` | {'int': 785} |
| `sessionSyncPssKb` | {'int': 785} |
| `storeFusePssKb` | {'int': 785} |
| `supervisorPssKb` | {'int': 785} |
| `systemdJournaldPssKb` | {'int': 785} |
| `systemdOtherPssKb` | {'int': 785} |
| `trustAnchorsPssKb` | {'int': 785} |
| `uaGovernorPssKb` | {'int': 785} |
| `unrecognizedNodeProcesses` | {'int': 785} |
| `unrecognizedNodePssKb` | {'int': 785} |
| `unrecognizedOtherPssKb` | {'int': 785} |
| `webBotAuthPssKb` | {'int': 785} |
| `websockifyPssKb` | {'int': 785} |
| `windowRouterPssKb` | {'int': 785} |
| `x11vncPssKb` | {'int': 785} |
| `xfcePanelPssKb` | {'int': 785} |
| `xfwm4PssKb` | {'int': 785} |
| `xvfbPssKb` | {'int': 785} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 159} |
| `kind` | {'str': 159} |
| `source` | {'str': 159} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=785 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
