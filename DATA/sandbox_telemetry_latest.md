# sandbox_telemetry_parse — 2026-12-30 14:50:35 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3248517 lines=4611
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2097 |
| `process_role_sample` | 2097 |
| `store_fuse_start` | 409 |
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
| `chromeBrowserPssKb` | {'int': 2097} |
| `chromeGpuPssKb` | {'int': 2097} |
| `chromeOtherPssKb` | {'int': 2097} |
| `chromeProcesses` | {'int': 2097} |
| `chromeProfiles` | {'int': 2097} |
| `chromeRendererMaxPssKb` | {'int': 2097} |
| `chromeRendererPssKb` | {'int': 2097} |
| `chromeRenderers` | {'int': 2097} |
| `chromeTabs` | {'int': 2097} |
| `chromeTabsProbedProfiles` | {'int': 2097} |
| `chromeUtilityPssKb` | {'int': 2097} |
| `desktopPssKb` | {'int': 2097} |
| `hostPssKb` | {'int': 2097} |
| `initMode` | {'str': 2097} |
| `kind` | {'str': 2097} |
| `memAvailableKb` | {'int': 2097} |
| `memTotalKb` | {'int': 2097} |
| `memoryTuning` | {'bool': 2097} |
| `otherPssKb` | {'int': 2097} |
| `processes` | {'int': 2097} |
| `pssFallbackProcesses` | {'int': 2097} |
| `pssShmemKb` | {'int': 2097} |
| `shmemKb` | {'int': 2097} |
| `systemdProcesses` | {'int': 2097} |
| `systemdPssKb` | {'int': 2097} |
| `tmpfsDevShmKb` | {'int': 2097} |
| `tmpfsOtherKb` | {'int': 2097} |
| `tmpfsRunKb` | {'int': 2097} |
| `tmpfsRunUserKb` | {'int': 2097} |
| `tmpfsTailnetKb` | {'int': 2097} |
| `tmpfsTotalUsedKb` | {'int': 2097} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2097} |
| `boundedLogPssKb` | {'int': 2097} |
| `boxNodeOtherPssKb` | {'int': 2097} |
| `boxSystemPssKb` | {'int': 2097} |
| `cookiePersistPssKb` | {'int': 2097} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2097} |
| `desktopOtherPssKb` | {'int': 2097} |
| `egressTunnelPssKb` | {'int': 2097} |
| `execDaemonPrimaryPssKb` | {'int': 2097} |
| `execDaemonWindowProcesses` | {'int': 2097} |
| `execDaemonWindowPssKb` | {'int': 2097} |
| `exitWatchPssKb` | {'int': 2097} |
| `kind` | {'str': 2097} |
| `memoryTuning` | {'bool': 2097} |
| `memoryWatchPssKb` | {'int': 2097} |
| `picomPssKb` | {'int': 2097} |
| `playwrightServerPssKb` | {'int': 2097} |
| `playwrightWorkerPssKb` | {'int': 2097} |
| `sandHostPssKb` | {'int': 2097} |
| `sessionSyncPssKb` | {'int': 2097} |
| `storeFusePssKb` | {'int': 2097} |
| `supervisorPssKb` | {'int': 2097} |
| `systemdJournaldPssKb` | {'int': 2097} |
| `systemdOtherPssKb` | {'int': 2097} |
| `trustAnchorsPssKb` | {'int': 2097} |
| `uaGovernorPssKb` | {'int': 2097} |
| `unrecognizedNodeProcesses` | {'int': 2097} |
| `unrecognizedNodePssKb` | {'int': 2097} |
| `unrecognizedOtherPssKb` | {'int': 2097} |
| `webBotAuthPssKb` | {'int': 2097} |
| `websockifyPssKb` | {'int': 2097} |
| `windowRouterPssKb` | {'int': 2097} |
| `x11vncPssKb` | {'int': 2097} |
| `xfcePanelPssKb` | {'int': 2097} |
| `xfwm4PssKb` | {'int': 2097} |
| `xvfbPssKb` | {'int': 2097} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 409} |
| `kind` | {'str': 409} |
| `source` | {'str': 409} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2097 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
