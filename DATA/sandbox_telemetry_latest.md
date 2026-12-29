# sandbox_telemetry_parse — 2026-12-29 03:26:20 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=887393 lines=1272
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 572 |
| `process_role_sample` | 572 |
| `store_fuse_start` | 120 |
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
| `chromeBrowserPssKb` | {'int': 572} |
| `chromeGpuPssKb` | {'int': 572} |
| `chromeOtherPssKb` | {'int': 572} |
| `chromeProcesses` | {'int': 572} |
| `chromeProfiles` | {'int': 572} |
| `chromeRendererMaxPssKb` | {'int': 572} |
| `chromeRendererPssKb` | {'int': 572} |
| `chromeRenderers` | {'int': 572} |
| `chromeTabs` | {'int': 572} |
| `chromeTabsProbedProfiles` | {'int': 572} |
| `chromeUtilityPssKb` | {'int': 572} |
| `desktopPssKb` | {'int': 572} |
| `hostPssKb` | {'int': 572} |
| `initMode` | {'str': 572} |
| `kind` | {'str': 572} |
| `memAvailableKb` | {'int': 572} |
| `memTotalKb` | {'int': 572} |
| `memoryTuning` | {'bool': 572} |
| `otherPssKb` | {'int': 572} |
| `processes` | {'int': 572} |
| `pssFallbackProcesses` | {'int': 572} |
| `pssShmemKb` | {'int': 572} |
| `shmemKb` | {'int': 572} |
| `systemdProcesses` | {'int': 572} |
| `systemdPssKb` | {'int': 572} |
| `tmpfsDevShmKb` | {'int': 572} |
| `tmpfsOtherKb` | {'int': 572} |
| `tmpfsRunKb` | {'int': 572} |
| `tmpfsRunUserKb` | {'int': 572} |
| `tmpfsTailnetKb` | {'int': 572} |
| `tmpfsTotalUsedKb` | {'int': 572} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 572} |
| `boundedLogPssKb` | {'int': 572} |
| `boxNodeOtherPssKb` | {'int': 572} |
| `boxSystemPssKb` | {'int': 572} |
| `cookiePersistPssKb` | {'int': 572} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 572} |
| `desktopOtherPssKb` | {'int': 572} |
| `egressTunnelPssKb` | {'int': 572} |
| `execDaemonPrimaryPssKb` | {'int': 572} |
| `execDaemonWindowProcesses` | {'int': 572} |
| `execDaemonWindowPssKb` | {'int': 572} |
| `exitWatchPssKb` | {'int': 572} |
| `kind` | {'str': 572} |
| `memoryTuning` | {'bool': 572} |
| `memoryWatchPssKb` | {'int': 572} |
| `picomPssKb` | {'int': 572} |
| `playwrightServerPssKb` | {'int': 572} |
| `playwrightWorkerPssKb` | {'int': 572} |
| `sandHostPssKb` | {'int': 572} |
| `sessionSyncPssKb` | {'int': 572} |
| `storeFusePssKb` | {'int': 572} |
| `supervisorPssKb` | {'int': 572} |
| `systemdJournaldPssKb` | {'int': 572} |
| `systemdOtherPssKb` | {'int': 572} |
| `trustAnchorsPssKb` | {'int': 572} |
| `uaGovernorPssKb` | {'int': 572} |
| `unrecognizedNodeProcesses` | {'int': 572} |
| `unrecognizedNodePssKb` | {'int': 572} |
| `unrecognizedOtherPssKb` | {'int': 572} |
| `webBotAuthPssKb` | {'int': 572} |
| `websockifyPssKb` | {'int': 572} |
| `windowRouterPssKb` | {'int': 572} |
| `x11vncPssKb` | {'int': 572} |
| `xfcePanelPssKb` | {'int': 572} |
| `xfwm4PssKb` | {'int': 572} |
| `xvfbPssKb` | {'int': 572} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 120} |
| `kind` | {'str': 120} |
| `source` | {'str': 120} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=572 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
