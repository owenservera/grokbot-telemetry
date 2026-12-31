# sandbox_telemetry_parse — 2026-12-31 04:19:17 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4114248 lines=5856
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2655 |
| `process_role_sample` | 2655 |
| `store_fuse_start` | 534 |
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
| `chromeBrowserPssKb` | {'int': 2655} |
| `chromeGpuPssKb` | {'int': 2655} |
| `chromeOtherPssKb` | {'int': 2655} |
| `chromeProcesses` | {'int': 2655} |
| `chromeProfiles` | {'int': 2655} |
| `chromeRendererMaxPssKb` | {'int': 2655} |
| `chromeRendererPssKb` | {'int': 2655} |
| `chromeRenderers` | {'int': 2655} |
| `chromeTabs` | {'int': 2655} |
| `chromeTabsProbedProfiles` | {'int': 2655} |
| `chromeUtilityPssKb` | {'int': 2655} |
| `desktopPssKb` | {'int': 2655} |
| `hostPssKb` | {'int': 2655} |
| `initMode` | {'str': 2655} |
| `kind` | {'str': 2655} |
| `memAvailableKb` | {'int': 2655} |
| `memTotalKb` | {'int': 2655} |
| `memoryTuning` | {'bool': 2655} |
| `otherPssKb` | {'int': 2655} |
| `processes` | {'int': 2655} |
| `pssFallbackProcesses` | {'int': 2655} |
| `pssShmemKb` | {'int': 2655} |
| `shmemKb` | {'int': 2655} |
| `systemdProcesses` | {'int': 2655} |
| `systemdPssKb` | {'int': 2655} |
| `tmpfsDevShmKb` | {'int': 2655} |
| `tmpfsOtherKb` | {'int': 2655} |
| `tmpfsRunKb` | {'int': 2655} |
| `tmpfsRunUserKb` | {'int': 2655} |
| `tmpfsTailnetKb` | {'int': 2655} |
| `tmpfsTotalUsedKb` | {'int': 2655} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2655} |
| `boundedLogPssKb` | {'int': 2655} |
| `boxNodeOtherPssKb` | {'int': 2655} |
| `boxSystemPssKb` | {'int': 2655} |
| `cookiePersistPssKb` | {'int': 2655} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2655} |
| `desktopOtherPssKb` | {'int': 2655} |
| `egressTunnelPssKb` | {'int': 2655} |
| `execDaemonPrimaryPssKb` | {'int': 2655} |
| `execDaemonWindowProcesses` | {'int': 2655} |
| `execDaemonWindowPssKb` | {'int': 2655} |
| `exitWatchPssKb` | {'int': 2655} |
| `kind` | {'str': 2655} |
| `memoryTuning` | {'bool': 2655} |
| `memoryWatchPssKb` | {'int': 2655} |
| `picomPssKb` | {'int': 2655} |
| `playwrightServerPssKb` | {'int': 2655} |
| `playwrightWorkerPssKb` | {'int': 2655} |
| `sandHostPssKb` | {'int': 2655} |
| `sessionSyncPssKb` | {'int': 2655} |
| `storeFusePssKb` | {'int': 2655} |
| `supervisorPssKb` | {'int': 2655} |
| `systemdJournaldPssKb` | {'int': 2655} |
| `systemdOtherPssKb` | {'int': 2655} |
| `trustAnchorsPssKb` | {'int': 2655} |
| `uaGovernorPssKb` | {'int': 2655} |
| `unrecognizedNodeProcesses` | {'int': 2655} |
| `unrecognizedNodePssKb` | {'int': 2655} |
| `unrecognizedOtherPssKb` | {'int': 2655} |
| `webBotAuthPssKb` | {'int': 2655} |
| `websockifyPssKb` | {'int': 2655} |
| `windowRouterPssKb` | {'int': 2655} |
| `x11vncPssKb` | {'int': 2655} |
| `xfcePanelPssKb` | {'int': 2655} |
| `xfwm4PssKb` | {'int': 2655} |
| `xvfbPssKb` | {'int': 2655} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 534} |
| `kind` | {'str': 534} |
| `source` | {'str': 534} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2655 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
