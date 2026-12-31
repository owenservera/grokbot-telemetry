# sandbox_telemetry_parse — 2026-12-31 09:27:05 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4444393 lines=6326
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2868 |
| `process_role_sample` | 2868 |
| `store_fuse_start` | 578 |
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
| `chromeBrowserPssKb` | {'int': 2868} |
| `chromeGpuPssKb` | {'int': 2868} |
| `chromeOtherPssKb` | {'int': 2868} |
| `chromeProcesses` | {'int': 2868} |
| `chromeProfiles` | {'int': 2868} |
| `chromeRendererMaxPssKb` | {'int': 2868} |
| `chromeRendererPssKb` | {'int': 2868} |
| `chromeRenderers` | {'int': 2868} |
| `chromeTabs` | {'int': 2868} |
| `chromeTabsProbedProfiles` | {'int': 2868} |
| `chromeUtilityPssKb` | {'int': 2868} |
| `desktopPssKb` | {'int': 2868} |
| `hostPssKb` | {'int': 2868} |
| `initMode` | {'str': 2868} |
| `kind` | {'str': 2868} |
| `memAvailableKb` | {'int': 2868} |
| `memTotalKb` | {'int': 2868} |
| `memoryTuning` | {'bool': 2868} |
| `otherPssKb` | {'int': 2868} |
| `processes` | {'int': 2868} |
| `pssFallbackProcesses` | {'int': 2868} |
| `pssShmemKb` | {'int': 2868} |
| `shmemKb` | {'int': 2868} |
| `systemdProcesses` | {'int': 2868} |
| `systemdPssKb` | {'int': 2868} |
| `tmpfsDevShmKb` | {'int': 2868} |
| `tmpfsOtherKb` | {'int': 2868} |
| `tmpfsRunKb` | {'int': 2868} |
| `tmpfsRunUserKb` | {'int': 2868} |
| `tmpfsTailnetKb` | {'int': 2868} |
| `tmpfsTotalUsedKb` | {'int': 2868} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2868} |
| `boundedLogPssKb` | {'int': 2868} |
| `boxNodeOtherPssKb` | {'int': 2868} |
| `boxSystemPssKb` | {'int': 2868} |
| `cookiePersistPssKb` | {'int': 2868} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2868} |
| `desktopOtherPssKb` | {'int': 2868} |
| `egressTunnelPssKb` | {'int': 2868} |
| `execDaemonPrimaryPssKb` | {'int': 2868} |
| `execDaemonWindowProcesses` | {'int': 2868} |
| `execDaemonWindowPssKb` | {'int': 2868} |
| `exitWatchPssKb` | {'int': 2868} |
| `kind` | {'str': 2868} |
| `memoryTuning` | {'bool': 2868} |
| `memoryWatchPssKb` | {'int': 2868} |
| `picomPssKb` | {'int': 2868} |
| `playwrightServerPssKb` | {'int': 2868} |
| `playwrightWorkerPssKb` | {'int': 2868} |
| `sandHostPssKb` | {'int': 2868} |
| `sessionSyncPssKb` | {'int': 2868} |
| `storeFusePssKb` | {'int': 2868} |
| `supervisorPssKb` | {'int': 2868} |
| `systemdJournaldPssKb` | {'int': 2868} |
| `systemdOtherPssKb` | {'int': 2868} |
| `trustAnchorsPssKb` | {'int': 2868} |
| `uaGovernorPssKb` | {'int': 2868} |
| `unrecognizedNodeProcesses` | {'int': 2868} |
| `unrecognizedNodePssKb` | {'int': 2868} |
| `unrecognizedOtherPssKb` | {'int': 2868} |
| `webBotAuthPssKb` | {'int': 2868} |
| `websockifyPssKb` | {'int': 2868} |
| `windowRouterPssKb` | {'int': 2868} |
| `x11vncPssKb` | {'int': 2868} |
| `xfcePanelPssKb` | {'int': 2868} |
| `xfwm4PssKb` | {'int': 2868} |
| `xvfbPssKb` | {'int': 2868} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 578} |
| `kind` | {'str': 578} |
| `source` | {'str': 578} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2868 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
