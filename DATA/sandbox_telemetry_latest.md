# sandbox_telemetry_parse — 2026-12-29 03:10:58 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=870211 lines=1246
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 561 |
| `process_role_sample` | 561 |
| `store_fuse_start` | 116 |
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
| `chromeBrowserPssKb` | {'int': 561} |
| `chromeGpuPssKb` | {'int': 561} |
| `chromeOtherPssKb` | {'int': 561} |
| `chromeProcesses` | {'int': 561} |
| `chromeProfiles` | {'int': 561} |
| `chromeRendererMaxPssKb` | {'int': 561} |
| `chromeRendererPssKb` | {'int': 561} |
| `chromeRenderers` | {'int': 561} |
| `chromeTabs` | {'int': 561} |
| `chromeTabsProbedProfiles` | {'int': 561} |
| `chromeUtilityPssKb` | {'int': 561} |
| `desktopPssKb` | {'int': 561} |
| `hostPssKb` | {'int': 561} |
| `initMode` | {'str': 561} |
| `kind` | {'str': 561} |
| `memAvailableKb` | {'int': 561} |
| `memTotalKb` | {'int': 561} |
| `memoryTuning` | {'bool': 561} |
| `otherPssKb` | {'int': 561} |
| `processes` | {'int': 561} |
| `pssFallbackProcesses` | {'int': 561} |
| `pssShmemKb` | {'int': 561} |
| `shmemKb` | {'int': 561} |
| `systemdProcesses` | {'int': 561} |
| `systemdPssKb` | {'int': 561} |
| `tmpfsDevShmKb` | {'int': 561} |
| `tmpfsOtherKb` | {'int': 561} |
| `tmpfsRunKb` | {'int': 561} |
| `tmpfsRunUserKb` | {'int': 561} |
| `tmpfsTailnetKb` | {'int': 561} |
| `tmpfsTotalUsedKb` | {'int': 561} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 561} |
| `boundedLogPssKb` | {'int': 561} |
| `boxNodeOtherPssKb` | {'int': 561} |
| `boxSystemPssKb` | {'int': 561} |
| `cookiePersistPssKb` | {'int': 561} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 561} |
| `desktopOtherPssKb` | {'int': 561} |
| `egressTunnelPssKb` | {'int': 561} |
| `execDaemonPrimaryPssKb` | {'int': 561} |
| `execDaemonWindowProcesses` | {'int': 561} |
| `execDaemonWindowPssKb` | {'int': 561} |
| `exitWatchPssKb` | {'int': 561} |
| `kind` | {'str': 561} |
| `memoryTuning` | {'bool': 561} |
| `memoryWatchPssKb` | {'int': 561} |
| `picomPssKb` | {'int': 561} |
| `playwrightServerPssKb` | {'int': 561} |
| `playwrightWorkerPssKb` | {'int': 561} |
| `sandHostPssKb` | {'int': 561} |
| `sessionSyncPssKb` | {'int': 561} |
| `storeFusePssKb` | {'int': 561} |
| `supervisorPssKb` | {'int': 561} |
| `systemdJournaldPssKb` | {'int': 561} |
| `systemdOtherPssKb` | {'int': 561} |
| `trustAnchorsPssKb` | {'int': 561} |
| `uaGovernorPssKb` | {'int': 561} |
| `unrecognizedNodeProcesses` | {'int': 561} |
| `unrecognizedNodePssKb` | {'int': 561} |
| `unrecognizedOtherPssKb` | {'int': 561} |
| `webBotAuthPssKb` | {'int': 561} |
| `websockifyPssKb` | {'int': 561} |
| `windowRouterPssKb` | {'int': 561} |
| `x11vncPssKb` | {'int': 561} |
| `xfcePanelPssKb` | {'int': 561} |
| `xfwm4PssKb` | {'int': 561} |
| `xvfbPssKb` | {'int': 561} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 116} |
| `kind` | {'str': 116} |
| `source` | {'str': 116} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=561 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
