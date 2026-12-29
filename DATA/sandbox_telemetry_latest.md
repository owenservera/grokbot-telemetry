# sandbox_telemetry_parse — 2026-12-29 12:55:40 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1521942 lines=2168
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 982 |
| `process_role_sample` | 982 |
| `store_fuse_start` | 196 |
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
| `chromeBrowserPssKb` | {'int': 982} |
| `chromeGpuPssKb` | {'int': 982} |
| `chromeOtherPssKb` | {'int': 982} |
| `chromeProcesses` | {'int': 982} |
| `chromeProfiles` | {'int': 982} |
| `chromeRendererMaxPssKb` | {'int': 982} |
| `chromeRendererPssKb` | {'int': 982} |
| `chromeRenderers` | {'int': 982} |
| `chromeTabs` | {'int': 982} |
| `chromeTabsProbedProfiles` | {'int': 982} |
| `chromeUtilityPssKb` | {'int': 982} |
| `desktopPssKb` | {'int': 982} |
| `hostPssKb` | {'int': 982} |
| `initMode` | {'str': 982} |
| `kind` | {'str': 982} |
| `memAvailableKb` | {'int': 982} |
| `memTotalKb` | {'int': 982} |
| `memoryTuning` | {'bool': 982} |
| `otherPssKb` | {'int': 982} |
| `processes` | {'int': 982} |
| `pssFallbackProcesses` | {'int': 982} |
| `pssShmemKb` | {'int': 982} |
| `shmemKb` | {'int': 982} |
| `systemdProcesses` | {'int': 982} |
| `systemdPssKb` | {'int': 982} |
| `tmpfsDevShmKb` | {'int': 982} |
| `tmpfsOtherKb` | {'int': 982} |
| `tmpfsRunKb` | {'int': 982} |
| `tmpfsRunUserKb` | {'int': 982} |
| `tmpfsTailnetKb` | {'int': 982} |
| `tmpfsTotalUsedKb` | {'int': 982} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 982} |
| `boundedLogPssKb` | {'int': 982} |
| `boxNodeOtherPssKb` | {'int': 982} |
| `boxSystemPssKb` | {'int': 982} |
| `cookiePersistPssKb` | {'int': 982} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 982} |
| `desktopOtherPssKb` | {'int': 982} |
| `egressTunnelPssKb` | {'int': 982} |
| `execDaemonPrimaryPssKb` | {'int': 982} |
| `execDaemonWindowProcesses` | {'int': 982} |
| `execDaemonWindowPssKb` | {'int': 982} |
| `exitWatchPssKb` | {'int': 982} |
| `kind` | {'str': 982} |
| `memoryTuning` | {'bool': 982} |
| `memoryWatchPssKb` | {'int': 982} |
| `picomPssKb` | {'int': 982} |
| `playwrightServerPssKb` | {'int': 982} |
| `playwrightWorkerPssKb` | {'int': 982} |
| `sandHostPssKb` | {'int': 982} |
| `sessionSyncPssKb` | {'int': 982} |
| `storeFusePssKb` | {'int': 982} |
| `supervisorPssKb` | {'int': 982} |
| `systemdJournaldPssKb` | {'int': 982} |
| `systemdOtherPssKb` | {'int': 982} |
| `trustAnchorsPssKb` | {'int': 982} |
| `uaGovernorPssKb` | {'int': 982} |
| `unrecognizedNodeProcesses` | {'int': 982} |
| `unrecognizedNodePssKb` | {'int': 982} |
| `unrecognizedOtherPssKb` | {'int': 982} |
| `webBotAuthPssKb` | {'int': 982} |
| `websockifyPssKb` | {'int': 982} |
| `windowRouterPssKb` | {'int': 982} |
| `x11vncPssKb` | {'int': 982} |
| `xfcePanelPssKb` | {'int': 982} |
| `xfwm4PssKb` | {'int': 982} |
| `xvfbPssKb` | {'int': 982} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 196} |
| `kind` | {'str': 196} |
| `source` | {'str': 196} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=982 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
