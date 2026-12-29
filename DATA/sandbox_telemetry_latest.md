# sandbox_telemetry_parse — 2026-12-29 15:27:42 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1672567 lines=2388
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1079 |
| `process_role_sample` | 1079 |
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
| `chromeBrowserPssKb` | {'int': 1079} |
| `chromeGpuPssKb` | {'int': 1079} |
| `chromeOtherPssKb` | {'int': 1079} |
| `chromeProcesses` | {'int': 1079} |
| `chromeProfiles` | {'int': 1079} |
| `chromeRendererMaxPssKb` | {'int': 1079} |
| `chromeRendererPssKb` | {'int': 1079} |
| `chromeRenderers` | {'int': 1079} |
| `chromeTabs` | {'int': 1079} |
| `chromeTabsProbedProfiles` | {'int': 1079} |
| `chromeUtilityPssKb` | {'int': 1079} |
| `desktopPssKb` | {'int': 1079} |
| `hostPssKb` | {'int': 1079} |
| `initMode` | {'str': 1079} |
| `kind` | {'str': 1079} |
| `memAvailableKb` | {'int': 1079} |
| `memTotalKb` | {'int': 1079} |
| `memoryTuning` | {'bool': 1079} |
| `otherPssKb` | {'int': 1079} |
| `processes` | {'int': 1079} |
| `pssFallbackProcesses` | {'int': 1079} |
| `pssShmemKb` | {'int': 1079} |
| `shmemKb` | {'int': 1079} |
| `systemdProcesses` | {'int': 1079} |
| `systemdPssKb` | {'int': 1079} |
| `tmpfsDevShmKb` | {'int': 1079} |
| `tmpfsOtherKb` | {'int': 1079} |
| `tmpfsRunKb` | {'int': 1079} |
| `tmpfsRunUserKb` | {'int': 1079} |
| `tmpfsTailnetKb` | {'int': 1079} |
| `tmpfsTotalUsedKb` | {'int': 1079} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1079} |
| `boundedLogPssKb` | {'int': 1079} |
| `boxNodeOtherPssKb` | {'int': 1079} |
| `boxSystemPssKb` | {'int': 1079} |
| `cookiePersistPssKb` | {'int': 1079} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1079} |
| `desktopOtherPssKb` | {'int': 1079} |
| `egressTunnelPssKb` | {'int': 1079} |
| `execDaemonPrimaryPssKb` | {'int': 1079} |
| `execDaemonWindowProcesses` | {'int': 1079} |
| `execDaemonWindowPssKb` | {'int': 1079} |
| `exitWatchPssKb` | {'int': 1079} |
| `kind` | {'str': 1079} |
| `memoryTuning` | {'bool': 1079} |
| `memoryWatchPssKb` | {'int': 1079} |
| `picomPssKb` | {'int': 1079} |
| `playwrightServerPssKb` | {'int': 1079} |
| `playwrightWorkerPssKb` | {'int': 1079} |
| `sandHostPssKb` | {'int': 1079} |
| `sessionSyncPssKb` | {'int': 1079} |
| `storeFusePssKb` | {'int': 1079} |
| `supervisorPssKb` | {'int': 1079} |
| `systemdJournaldPssKb` | {'int': 1079} |
| `systemdOtherPssKb` | {'int': 1079} |
| `trustAnchorsPssKb` | {'int': 1079} |
| `uaGovernorPssKb` | {'int': 1079} |
| `unrecognizedNodeProcesses` | {'int': 1079} |
| `unrecognizedNodePssKb` | {'int': 1079} |
| `unrecognizedOtherPssKb` | {'int': 1079} |
| `webBotAuthPssKb` | {'int': 1079} |
| `websockifyPssKb` | {'int': 1079} |
| `windowRouterPssKb` | {'int': 1079} |
| `x11vncPssKb` | {'int': 1079} |
| `xfcePanelPssKb` | {'int': 1079} |
| `xfwm4PssKb` | {'int': 1079} |
| `xvfbPssKb` | {'int': 1079} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 222} |
| `kind` | {'str': 222} |
| `source` | {'str': 222} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1079 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
