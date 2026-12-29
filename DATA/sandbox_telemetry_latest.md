# sandbox_telemetry_parse — 2026-12-29 10:10:20 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1340674 lines=1909
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 865 |
| `process_role_sample` | 865 |
| `store_fuse_start` | 171 |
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
| `chromeBrowserPssKb` | {'int': 865} |
| `chromeGpuPssKb` | {'int': 865} |
| `chromeOtherPssKb` | {'int': 865} |
| `chromeProcesses` | {'int': 865} |
| `chromeProfiles` | {'int': 865} |
| `chromeRendererMaxPssKb` | {'int': 865} |
| `chromeRendererPssKb` | {'int': 865} |
| `chromeRenderers` | {'int': 865} |
| `chromeTabs` | {'int': 865} |
| `chromeTabsProbedProfiles` | {'int': 865} |
| `chromeUtilityPssKb` | {'int': 865} |
| `desktopPssKb` | {'int': 865} |
| `hostPssKb` | {'int': 865} |
| `initMode` | {'str': 865} |
| `kind` | {'str': 865} |
| `memAvailableKb` | {'int': 865} |
| `memTotalKb` | {'int': 865} |
| `memoryTuning` | {'bool': 865} |
| `otherPssKb` | {'int': 865} |
| `processes` | {'int': 865} |
| `pssFallbackProcesses` | {'int': 865} |
| `pssShmemKb` | {'int': 865} |
| `shmemKb` | {'int': 865} |
| `systemdProcesses` | {'int': 865} |
| `systemdPssKb` | {'int': 865} |
| `tmpfsDevShmKb` | {'int': 865} |
| `tmpfsOtherKb` | {'int': 865} |
| `tmpfsRunKb` | {'int': 865} |
| `tmpfsRunUserKb` | {'int': 865} |
| `tmpfsTailnetKb` | {'int': 865} |
| `tmpfsTotalUsedKb` | {'int': 865} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 865} |
| `boundedLogPssKb` | {'int': 865} |
| `boxNodeOtherPssKb` | {'int': 865} |
| `boxSystemPssKb` | {'int': 865} |
| `cookiePersistPssKb` | {'int': 865} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 865} |
| `desktopOtherPssKb` | {'int': 865} |
| `egressTunnelPssKb` | {'int': 865} |
| `execDaemonPrimaryPssKb` | {'int': 865} |
| `execDaemonWindowProcesses` | {'int': 865} |
| `execDaemonWindowPssKb` | {'int': 865} |
| `exitWatchPssKb` | {'int': 865} |
| `kind` | {'str': 865} |
| `memoryTuning` | {'bool': 865} |
| `memoryWatchPssKb` | {'int': 865} |
| `picomPssKb` | {'int': 865} |
| `playwrightServerPssKb` | {'int': 865} |
| `playwrightWorkerPssKb` | {'int': 865} |
| `sandHostPssKb` | {'int': 865} |
| `sessionSyncPssKb` | {'int': 865} |
| `storeFusePssKb` | {'int': 865} |
| `supervisorPssKb` | {'int': 865} |
| `systemdJournaldPssKb` | {'int': 865} |
| `systemdOtherPssKb` | {'int': 865} |
| `trustAnchorsPssKb` | {'int': 865} |
| `uaGovernorPssKb` | {'int': 865} |
| `unrecognizedNodeProcesses` | {'int': 865} |
| `unrecognizedNodePssKb` | {'int': 865} |
| `unrecognizedOtherPssKb` | {'int': 865} |
| `webBotAuthPssKb` | {'int': 865} |
| `websockifyPssKb` | {'int': 865} |
| `windowRouterPssKb` | {'int': 865} |
| `x11vncPssKb` | {'int': 865} |
| `xfcePanelPssKb` | {'int': 865} |
| `xfwm4PssKb` | {'int': 865} |
| `xvfbPssKb` | {'int': 865} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 171} |
| `kind` | {'str': 171} |
| `source` | {'str': 171} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=865 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
