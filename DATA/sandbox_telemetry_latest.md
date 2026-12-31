# sandbox_telemetry_parse — 2026-12-31 03:43:52 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4081581 lines=5808
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2634 |
| `process_role_sample` | 2634 |
| `store_fuse_start` | 528 |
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
| `chromeBrowserPssKb` | {'int': 2634} |
| `chromeGpuPssKb` | {'int': 2634} |
| `chromeOtherPssKb` | {'int': 2634} |
| `chromeProcesses` | {'int': 2634} |
| `chromeProfiles` | {'int': 2634} |
| `chromeRendererMaxPssKb` | {'int': 2634} |
| `chromeRendererPssKb` | {'int': 2634} |
| `chromeRenderers` | {'int': 2634} |
| `chromeTabs` | {'int': 2634} |
| `chromeTabsProbedProfiles` | {'int': 2634} |
| `chromeUtilityPssKb` | {'int': 2634} |
| `desktopPssKb` | {'int': 2634} |
| `hostPssKb` | {'int': 2634} |
| `initMode` | {'str': 2634} |
| `kind` | {'str': 2634} |
| `memAvailableKb` | {'int': 2634} |
| `memTotalKb` | {'int': 2634} |
| `memoryTuning` | {'bool': 2634} |
| `otherPssKb` | {'int': 2634} |
| `processes` | {'int': 2634} |
| `pssFallbackProcesses` | {'int': 2634} |
| `pssShmemKb` | {'int': 2634} |
| `shmemKb` | {'int': 2634} |
| `systemdProcesses` | {'int': 2634} |
| `systemdPssKb` | {'int': 2634} |
| `tmpfsDevShmKb` | {'int': 2634} |
| `tmpfsOtherKb` | {'int': 2634} |
| `tmpfsRunKb` | {'int': 2634} |
| `tmpfsRunUserKb` | {'int': 2634} |
| `tmpfsTailnetKb` | {'int': 2634} |
| `tmpfsTotalUsedKb` | {'int': 2634} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2634} |
| `boundedLogPssKb` | {'int': 2634} |
| `boxNodeOtherPssKb` | {'int': 2634} |
| `boxSystemPssKb` | {'int': 2634} |
| `cookiePersistPssKb` | {'int': 2634} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2634} |
| `desktopOtherPssKb` | {'int': 2634} |
| `egressTunnelPssKb` | {'int': 2634} |
| `execDaemonPrimaryPssKb` | {'int': 2634} |
| `execDaemonWindowProcesses` | {'int': 2634} |
| `execDaemonWindowPssKb` | {'int': 2634} |
| `exitWatchPssKb` | {'int': 2634} |
| `kind` | {'str': 2634} |
| `memoryTuning` | {'bool': 2634} |
| `memoryWatchPssKb` | {'int': 2634} |
| `picomPssKb` | {'int': 2634} |
| `playwrightServerPssKb` | {'int': 2634} |
| `playwrightWorkerPssKb` | {'int': 2634} |
| `sandHostPssKb` | {'int': 2634} |
| `sessionSyncPssKb` | {'int': 2634} |
| `storeFusePssKb` | {'int': 2634} |
| `supervisorPssKb` | {'int': 2634} |
| `systemdJournaldPssKb` | {'int': 2634} |
| `systemdOtherPssKb` | {'int': 2634} |
| `trustAnchorsPssKb` | {'int': 2634} |
| `uaGovernorPssKb` | {'int': 2634} |
| `unrecognizedNodeProcesses` | {'int': 2634} |
| `unrecognizedNodePssKb` | {'int': 2634} |
| `unrecognizedOtherPssKb` | {'int': 2634} |
| `webBotAuthPssKb` | {'int': 2634} |
| `websockifyPssKb` | {'int': 2634} |
| `windowRouterPssKb` | {'int': 2634} |
| `x11vncPssKb` | {'int': 2634} |
| `xfcePanelPssKb` | {'int': 2634} |
| `xfwm4PssKb` | {'int': 2634} |
| `xvfbPssKb` | {'int': 2634} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 528} |
| `kind` | {'str': 528} |
| `source` | {'str': 528} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2634 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
