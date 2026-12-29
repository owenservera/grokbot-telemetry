# sandbox_telemetry_parse — 2026-12-29 15:25:40 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1669501 lines=2384
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1077 |
| `process_role_sample` | 1077 |
| `store_fuse_start` | 222 |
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
| `chromeBrowserPssKb` | {'int': 1077} |
| `chromeGpuPssKb` | {'int': 1077} |
| `chromeOtherPssKb` | {'int': 1077} |
| `chromeProcesses` | {'int': 1077} |
| `chromeProfiles` | {'int': 1077} |
| `chromeRendererMaxPssKb` | {'int': 1077} |
| `chromeRendererPssKb` | {'int': 1077} |
| `chromeRenderers` | {'int': 1077} |
| `chromeTabs` | {'int': 1077} |
| `chromeTabsProbedProfiles` | {'int': 1077} |
| `chromeUtilityPssKb` | {'int': 1077} |
| `desktopPssKb` | {'int': 1077} |
| `hostPssKb` | {'int': 1077} |
| `initMode` | {'str': 1077} |
| `kind` | {'str': 1077} |
| `memAvailableKb` | {'int': 1077} |
| `memTotalKb` | {'int': 1077} |
| `memoryTuning` | {'bool': 1077} |
| `otherPssKb` | {'int': 1077} |
| `processes` | {'int': 1077} |
| `pssFallbackProcesses` | {'int': 1077} |
| `pssShmemKb` | {'int': 1077} |
| `shmemKb` | {'int': 1077} |
| `systemdProcesses` | {'int': 1077} |
| `systemdPssKb` | {'int': 1077} |
| `tmpfsDevShmKb` | {'int': 1077} |
| `tmpfsOtherKb` | {'int': 1077} |
| `tmpfsRunKb` | {'int': 1077} |
| `tmpfsRunUserKb` | {'int': 1077} |
| `tmpfsTailnetKb` | {'int': 1077} |
| `tmpfsTotalUsedKb` | {'int': 1077} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1077} |
| `boundedLogPssKb` | {'int': 1077} |
| `boxNodeOtherPssKb` | {'int': 1077} |
| `boxSystemPssKb` | {'int': 1077} |
| `cookiePersistPssKb` | {'int': 1077} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1077} |
| `desktopOtherPssKb` | {'int': 1077} |
| `egressTunnelPssKb` | {'int': 1077} |
| `execDaemonPrimaryPssKb` | {'int': 1077} |
| `execDaemonWindowProcesses` | {'int': 1077} |
| `execDaemonWindowPssKb` | {'int': 1077} |
| `exitWatchPssKb` | {'int': 1077} |
| `kind` | {'str': 1077} |
| `memoryTuning` | {'bool': 1077} |
| `memoryWatchPssKb` | {'int': 1077} |
| `picomPssKb` | {'int': 1077} |
| `playwrightServerPssKb` | {'int': 1077} |
| `playwrightWorkerPssKb` | {'int': 1077} |
| `sandHostPssKb` | {'int': 1077} |
| `sessionSyncPssKb` | {'int': 1077} |
| `storeFusePssKb` | {'int': 1077} |
| `supervisorPssKb` | {'int': 1077} |
| `systemdJournaldPssKb` | {'int': 1077} |
| `systemdOtherPssKb` | {'int': 1077} |
| `trustAnchorsPssKb` | {'int': 1077} |
| `uaGovernorPssKb` | {'int': 1077} |
| `unrecognizedNodeProcesses` | {'int': 1077} |
| `unrecognizedNodePssKb` | {'int': 1077} |
| `unrecognizedOtherPssKb` | {'int': 1077} |
| `webBotAuthPssKb` | {'int': 1077} |
| `websockifyPssKb` | {'int': 1077} |
| `windowRouterPssKb` | {'int': 1077} |
| `x11vncPssKb` | {'int': 1077} |
| `xfcePanelPssKb` | {'int': 1077} |
| `xfwm4PssKb` | {'int': 1077} |
| `xvfbPssKb` | {'int': 1077} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 222} |
| `kind` | {'str': 222} |
| `source` | {'str': 222} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1077 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
