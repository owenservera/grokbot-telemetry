# sandbox_telemetry_parse — 2026-12-31 02:13:54 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3985428 lines=5670
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2572 |
| `process_role_sample` | 2572 |
| `store_fuse_start` | 514 |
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
| `chromeBrowserPssKb` | {'int': 2572} |
| `chromeGpuPssKb` | {'int': 2572} |
| `chromeOtherPssKb` | {'int': 2572} |
| `chromeProcesses` | {'int': 2572} |
| `chromeProfiles` | {'int': 2572} |
| `chromeRendererMaxPssKb` | {'int': 2572} |
| `chromeRendererPssKb` | {'int': 2572} |
| `chromeRenderers` | {'int': 2572} |
| `chromeTabs` | {'int': 2572} |
| `chromeTabsProbedProfiles` | {'int': 2572} |
| `chromeUtilityPssKb` | {'int': 2572} |
| `desktopPssKb` | {'int': 2572} |
| `hostPssKb` | {'int': 2572} |
| `initMode` | {'str': 2572} |
| `kind` | {'str': 2572} |
| `memAvailableKb` | {'int': 2572} |
| `memTotalKb` | {'int': 2572} |
| `memoryTuning` | {'bool': 2572} |
| `otherPssKb` | {'int': 2572} |
| `processes` | {'int': 2572} |
| `pssFallbackProcesses` | {'int': 2572} |
| `pssShmemKb` | {'int': 2572} |
| `shmemKb` | {'int': 2572} |
| `systemdProcesses` | {'int': 2572} |
| `systemdPssKb` | {'int': 2572} |
| `tmpfsDevShmKb` | {'int': 2572} |
| `tmpfsOtherKb` | {'int': 2572} |
| `tmpfsRunKb` | {'int': 2572} |
| `tmpfsRunUserKb` | {'int': 2572} |
| `tmpfsTailnetKb` | {'int': 2572} |
| `tmpfsTotalUsedKb` | {'int': 2572} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2572} |
| `boundedLogPssKb` | {'int': 2572} |
| `boxNodeOtherPssKb` | {'int': 2572} |
| `boxSystemPssKb` | {'int': 2572} |
| `cookiePersistPssKb` | {'int': 2572} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2572} |
| `desktopOtherPssKb` | {'int': 2572} |
| `egressTunnelPssKb` | {'int': 2572} |
| `execDaemonPrimaryPssKb` | {'int': 2572} |
| `execDaemonWindowProcesses` | {'int': 2572} |
| `execDaemonWindowPssKb` | {'int': 2572} |
| `exitWatchPssKb` | {'int': 2572} |
| `kind` | {'str': 2572} |
| `memoryTuning` | {'bool': 2572} |
| `memoryWatchPssKb` | {'int': 2572} |
| `picomPssKb` | {'int': 2572} |
| `playwrightServerPssKb` | {'int': 2572} |
| `playwrightWorkerPssKb` | {'int': 2572} |
| `sandHostPssKb` | {'int': 2572} |
| `sessionSyncPssKb` | {'int': 2572} |
| `storeFusePssKb` | {'int': 2572} |
| `supervisorPssKb` | {'int': 2572} |
| `systemdJournaldPssKb` | {'int': 2572} |
| `systemdOtherPssKb` | {'int': 2572} |
| `trustAnchorsPssKb` | {'int': 2572} |
| `uaGovernorPssKb` | {'int': 2572} |
| `unrecognizedNodeProcesses` | {'int': 2572} |
| `unrecognizedNodePssKb` | {'int': 2572} |
| `unrecognizedOtherPssKb` | {'int': 2572} |
| `webBotAuthPssKb` | {'int': 2572} |
| `websockifyPssKb` | {'int': 2572} |
| `windowRouterPssKb` | {'int': 2572} |
| `x11vncPssKb` | {'int': 2572} |
| `xfcePanelPssKb` | {'int': 2572} |
| `xfwm4PssKb` | {'int': 2572} |
| `xvfbPssKb` | {'int': 2572} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 514} |
| `kind` | {'str': 514} |
| `source` | {'str': 514} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2572 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
