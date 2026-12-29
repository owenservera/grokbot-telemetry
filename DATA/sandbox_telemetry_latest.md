# sandbox_telemetry_parse — 2026-12-29 10:47:35 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1381068 lines=1968
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 891 |
| `process_role_sample` | 891 |
| `store_fuse_start` | 178 |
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
| `chromeBrowserPssKb` | {'int': 891} |
| `chromeGpuPssKb` | {'int': 891} |
| `chromeOtherPssKb` | {'int': 891} |
| `chromeProcesses` | {'int': 891} |
| `chromeProfiles` | {'int': 891} |
| `chromeRendererMaxPssKb` | {'int': 891} |
| `chromeRendererPssKb` | {'int': 891} |
| `chromeRenderers` | {'int': 891} |
| `chromeTabs` | {'int': 891} |
| `chromeTabsProbedProfiles` | {'int': 891} |
| `chromeUtilityPssKb` | {'int': 891} |
| `desktopPssKb` | {'int': 891} |
| `hostPssKb` | {'int': 891} |
| `initMode` | {'str': 891} |
| `kind` | {'str': 891} |
| `memAvailableKb` | {'int': 891} |
| `memTotalKb` | {'int': 891} |
| `memoryTuning` | {'bool': 891} |
| `otherPssKb` | {'int': 891} |
| `processes` | {'int': 891} |
| `pssFallbackProcesses` | {'int': 891} |
| `pssShmemKb` | {'int': 891} |
| `shmemKb` | {'int': 891} |
| `systemdProcesses` | {'int': 891} |
| `systemdPssKb` | {'int': 891} |
| `tmpfsDevShmKb` | {'int': 891} |
| `tmpfsOtherKb` | {'int': 891} |
| `tmpfsRunKb` | {'int': 891} |
| `tmpfsRunUserKb` | {'int': 891} |
| `tmpfsTailnetKb` | {'int': 891} |
| `tmpfsTotalUsedKb` | {'int': 891} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 891} |
| `boundedLogPssKb` | {'int': 891} |
| `boxNodeOtherPssKb` | {'int': 891} |
| `boxSystemPssKb` | {'int': 891} |
| `cookiePersistPssKb` | {'int': 891} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 891} |
| `desktopOtherPssKb` | {'int': 891} |
| `egressTunnelPssKb` | {'int': 891} |
| `execDaemonPrimaryPssKb` | {'int': 891} |
| `execDaemonWindowProcesses` | {'int': 891} |
| `execDaemonWindowPssKb` | {'int': 891} |
| `exitWatchPssKb` | {'int': 891} |
| `kind` | {'str': 891} |
| `memoryTuning` | {'bool': 891} |
| `memoryWatchPssKb` | {'int': 891} |
| `picomPssKb` | {'int': 891} |
| `playwrightServerPssKb` | {'int': 891} |
| `playwrightWorkerPssKb` | {'int': 891} |
| `sandHostPssKb` | {'int': 891} |
| `sessionSyncPssKb` | {'int': 891} |
| `storeFusePssKb` | {'int': 891} |
| `supervisorPssKb` | {'int': 891} |
| `systemdJournaldPssKb` | {'int': 891} |
| `systemdOtherPssKb` | {'int': 891} |
| `trustAnchorsPssKb` | {'int': 891} |
| `uaGovernorPssKb` | {'int': 891} |
| `unrecognizedNodeProcesses` | {'int': 891} |
| `unrecognizedNodePssKb` | {'int': 891} |
| `unrecognizedOtherPssKb` | {'int': 891} |
| `webBotAuthPssKb` | {'int': 891} |
| `websockifyPssKb` | {'int': 891} |
| `windowRouterPssKb` | {'int': 891} |
| `x11vncPssKb` | {'int': 891} |
| `xfcePanelPssKb` | {'int': 891} |
| `xfwm4PssKb` | {'int': 891} |
| `xvfbPssKb` | {'int': 891} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 178} |
| `kind` | {'str': 178} |
| `source` | {'str': 178} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=891 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
