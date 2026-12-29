# sandbox_telemetry_parse — 2026-12-29 01:14:59 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=747609 lines=1070
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 482 |
| `process_role_sample` | 482 |
| `store_fuse_start` | 98 |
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
| `chromeBrowserPssKb` | {'int': 482} |
| `chromeGpuPssKb` | {'int': 482} |
| `chromeOtherPssKb` | {'int': 482} |
| `chromeProcesses` | {'int': 482} |
| `chromeProfiles` | {'int': 482} |
| `chromeRendererMaxPssKb` | {'int': 482} |
| `chromeRendererPssKb` | {'int': 482} |
| `chromeRenderers` | {'int': 482} |
| `chromeTabs` | {'int': 482} |
| `chromeTabsProbedProfiles` | {'int': 482} |
| `chromeUtilityPssKb` | {'int': 482} |
| `desktopPssKb` | {'int': 482} |
| `hostPssKb` | {'int': 482} |
| `initMode` | {'str': 482} |
| `kind` | {'str': 482} |
| `memAvailableKb` | {'int': 482} |
| `memTotalKb` | {'int': 482} |
| `memoryTuning` | {'bool': 482} |
| `otherPssKb` | {'int': 482} |
| `processes` | {'int': 482} |
| `pssFallbackProcesses` | {'int': 482} |
| `pssShmemKb` | {'int': 482} |
| `shmemKb` | {'int': 482} |
| `systemdProcesses` | {'int': 482} |
| `systemdPssKb` | {'int': 482} |
| `tmpfsDevShmKb` | {'int': 482} |
| `tmpfsOtherKb` | {'int': 482} |
| `tmpfsRunKb` | {'int': 482} |
| `tmpfsRunUserKb` | {'int': 482} |
| `tmpfsTailnetKb` | {'int': 482} |
| `tmpfsTotalUsedKb` | {'int': 482} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 482} |
| `boundedLogPssKb` | {'int': 482} |
| `boxNodeOtherPssKb` | {'int': 482} |
| `boxSystemPssKb` | {'int': 482} |
| `cookiePersistPssKb` | {'int': 482} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 482} |
| `desktopOtherPssKb` | {'int': 482} |
| `egressTunnelPssKb` | {'int': 482} |
| `execDaemonPrimaryPssKb` | {'int': 482} |
| `execDaemonWindowProcesses` | {'int': 482} |
| `execDaemonWindowPssKb` | {'int': 482} |
| `exitWatchPssKb` | {'int': 482} |
| `kind` | {'str': 482} |
| `memoryTuning` | {'bool': 482} |
| `memoryWatchPssKb` | {'int': 482} |
| `picomPssKb` | {'int': 482} |
| `playwrightServerPssKb` | {'int': 482} |
| `playwrightWorkerPssKb` | {'int': 482} |
| `sandHostPssKb` | {'int': 482} |
| `sessionSyncPssKb` | {'int': 482} |
| `storeFusePssKb` | {'int': 482} |
| `supervisorPssKb` | {'int': 482} |
| `systemdJournaldPssKb` | {'int': 482} |
| `systemdOtherPssKb` | {'int': 482} |
| `trustAnchorsPssKb` | {'int': 482} |
| `uaGovernorPssKb` | {'int': 482} |
| `unrecognizedNodeProcesses` | {'int': 482} |
| `unrecognizedNodePssKb` | {'int': 482} |
| `unrecognizedOtherPssKb` | {'int': 482} |
| `webBotAuthPssKb` | {'int': 482} |
| `websockifyPssKb` | {'int': 482} |
| `windowRouterPssKb` | {'int': 482} |
| `x11vncPssKb` | {'int': 482} |
| `xfcePanelPssKb` | {'int': 482} |
| `xfwm4PssKb` | {'int': 482} |
| `xvfbPssKb` | {'int': 482} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 98} |
| `kind` | {'str': 98} |
| `source` | {'str': 98} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=482 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
