# sandbox_telemetry_parse — 2026-12-28 18:37:54 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=292023 lines=424
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 188 |
| `process_role_sample` | 188 |
| `store_fuse_start` | 40 |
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
| `chromeBrowserPssKb` | {'int': 188} |
| `chromeGpuPssKb` | {'int': 188} |
| `chromeOtherPssKb` | {'int': 188} |
| `chromeProcesses` | {'int': 188} |
| `chromeProfiles` | {'int': 188} |
| `chromeRendererMaxPssKb` | {'int': 188} |
| `chromeRendererPssKb` | {'int': 188} |
| `chromeRenderers` | {'int': 188} |
| `chromeTabs` | {'int': 188} |
| `chromeTabsProbedProfiles` | {'int': 188} |
| `chromeUtilityPssKb` | {'int': 188} |
| `desktopPssKb` | {'int': 188} |
| `hostPssKb` | {'int': 188} |
| `initMode` | {'str': 188} |
| `kind` | {'str': 188} |
| `memAvailableKb` | {'int': 188} |
| `memTotalKb` | {'int': 188} |
| `memoryTuning` | {'bool': 188} |
| `otherPssKb` | {'int': 188} |
| `processes` | {'int': 188} |
| `pssFallbackProcesses` | {'int': 188} |
| `pssShmemKb` | {'int': 188} |
| `shmemKb` | {'int': 188} |
| `systemdProcesses` | {'int': 188} |
| `systemdPssKb` | {'int': 188} |
| `tmpfsDevShmKb` | {'int': 188} |
| `tmpfsOtherKb` | {'int': 188} |
| `tmpfsRunKb` | {'int': 188} |
| `tmpfsRunUserKb` | {'int': 188} |
| `tmpfsTailnetKb` | {'int': 188} |
| `tmpfsTotalUsedKb` | {'int': 188} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 188} |
| `boundedLogPssKb` | {'int': 188} |
| `boxNodeOtherPssKb` | {'int': 188} |
| `boxSystemPssKb` | {'int': 188} |
| `cookiePersistPssKb` | {'int': 188} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 188} |
| `desktopOtherPssKb` | {'int': 188} |
| `egressTunnelPssKb` | {'int': 188} |
| `execDaemonPrimaryPssKb` | {'int': 188} |
| `execDaemonWindowProcesses` | {'int': 188} |
| `execDaemonWindowPssKb` | {'int': 188} |
| `exitWatchPssKb` | {'int': 188} |
| `kind` | {'str': 188} |
| `memoryTuning` | {'bool': 188} |
| `memoryWatchPssKb` | {'int': 188} |
| `picomPssKb` | {'int': 188} |
| `playwrightServerPssKb` | {'int': 188} |
| `playwrightWorkerPssKb` | {'int': 188} |
| `sandHostPssKb` | {'int': 188} |
| `sessionSyncPssKb` | {'int': 188} |
| `storeFusePssKb` | {'int': 188} |
| `supervisorPssKb` | {'int': 188} |
| `systemdJournaldPssKb` | {'int': 188} |
| `systemdOtherPssKb` | {'int': 188} |
| `trustAnchorsPssKb` | {'int': 188} |
| `uaGovernorPssKb` | {'int': 188} |
| `unrecognizedNodeProcesses` | {'int': 188} |
| `unrecognizedNodePssKb` | {'int': 188} |
| `unrecognizedOtherPssKb` | {'int': 188} |
| `webBotAuthPssKb` | {'int': 188} |
| `websockifyPssKb` | {'int': 188} |
| `windowRouterPssKb` | {'int': 188} |
| `x11vncPssKb` | {'int': 188} |
| `xfcePanelPssKb` | {'int': 188} |
| `xfwm4PssKb` | {'int': 188} |
| `xvfbPssKb` | {'int': 188} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 40} |
| `kind` | {'str': 40} |
| `source` | {'str': 40} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=188 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
