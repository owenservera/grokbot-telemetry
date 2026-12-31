# sandbox_telemetry_parse — 2026-12-31 08:44:00 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4400833 lines=6262
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2840 |
| `process_role_sample` | 2840 |
| `store_fuse_start` | 570 |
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
| `chromeBrowserPssKb` | {'int': 2840} |
| `chromeGpuPssKb` | {'int': 2840} |
| `chromeOtherPssKb` | {'int': 2840} |
| `chromeProcesses` | {'int': 2840} |
| `chromeProfiles` | {'int': 2840} |
| `chromeRendererMaxPssKb` | {'int': 2840} |
| `chromeRendererPssKb` | {'int': 2840} |
| `chromeRenderers` | {'int': 2840} |
| `chromeTabs` | {'int': 2840} |
| `chromeTabsProbedProfiles` | {'int': 2840} |
| `chromeUtilityPssKb` | {'int': 2840} |
| `desktopPssKb` | {'int': 2840} |
| `hostPssKb` | {'int': 2840} |
| `initMode` | {'str': 2840} |
| `kind` | {'str': 2840} |
| `memAvailableKb` | {'int': 2840} |
| `memTotalKb` | {'int': 2840} |
| `memoryTuning` | {'bool': 2840} |
| `otherPssKb` | {'int': 2840} |
| `processes` | {'int': 2840} |
| `pssFallbackProcesses` | {'int': 2840} |
| `pssShmemKb` | {'int': 2840} |
| `shmemKb` | {'int': 2840} |
| `systemdProcesses` | {'int': 2840} |
| `systemdPssKb` | {'int': 2840} |
| `tmpfsDevShmKb` | {'int': 2840} |
| `tmpfsOtherKb` | {'int': 2840} |
| `tmpfsRunKb` | {'int': 2840} |
| `tmpfsRunUserKb` | {'int': 2840} |
| `tmpfsTailnetKb` | {'int': 2840} |
| `tmpfsTotalUsedKb` | {'int': 2840} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2840} |
| `boundedLogPssKb` | {'int': 2840} |
| `boxNodeOtherPssKb` | {'int': 2840} |
| `boxSystemPssKb` | {'int': 2840} |
| `cookiePersistPssKb` | {'int': 2840} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2840} |
| `desktopOtherPssKb` | {'int': 2840} |
| `egressTunnelPssKb` | {'int': 2840} |
| `execDaemonPrimaryPssKb` | {'int': 2840} |
| `execDaemonWindowProcesses` | {'int': 2840} |
| `execDaemonWindowPssKb` | {'int': 2840} |
| `exitWatchPssKb` | {'int': 2840} |
| `kind` | {'str': 2840} |
| `memoryTuning` | {'bool': 2840} |
| `memoryWatchPssKb` | {'int': 2840} |
| `picomPssKb` | {'int': 2840} |
| `playwrightServerPssKb` | {'int': 2840} |
| `playwrightWorkerPssKb` | {'int': 2840} |
| `sandHostPssKb` | {'int': 2840} |
| `sessionSyncPssKb` | {'int': 2840} |
| `storeFusePssKb` | {'int': 2840} |
| `supervisorPssKb` | {'int': 2840} |
| `systemdJournaldPssKb` | {'int': 2840} |
| `systemdOtherPssKb` | {'int': 2840} |
| `trustAnchorsPssKb` | {'int': 2840} |
| `uaGovernorPssKb` | {'int': 2840} |
| `unrecognizedNodeProcesses` | {'int': 2840} |
| `unrecognizedNodePssKb` | {'int': 2840} |
| `unrecognizedOtherPssKb` | {'int': 2840} |
| `webBotAuthPssKb` | {'int': 2840} |
| `websockifyPssKb` | {'int': 2840} |
| `windowRouterPssKb` | {'int': 2840} |
| `x11vncPssKb` | {'int': 2840} |
| `xfcePanelPssKb` | {'int': 2840} |
| `xfwm4PssKb` | {'int': 2840} |
| `xvfbPssKb` | {'int': 2840} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 570} |
| `kind` | {'str': 570} |
| `source` | {'str': 570} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2840 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
