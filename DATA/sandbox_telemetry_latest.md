# sandbox_telemetry_parse — 2026-12-29 23:53:55 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2252755 lines=3202
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1454 |
| `process_role_sample` | 1454 |
| `store_fuse_start` | 286 |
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
| `chromeBrowserPssKb` | {'int': 1454} |
| `chromeGpuPssKb` | {'int': 1454} |
| `chromeOtherPssKb` | {'int': 1454} |
| `chromeProcesses` | {'int': 1454} |
| `chromeProfiles` | {'int': 1454} |
| `chromeRendererMaxPssKb` | {'int': 1454} |
| `chromeRendererPssKb` | {'int': 1454} |
| `chromeRenderers` | {'int': 1454} |
| `chromeTabs` | {'int': 1454} |
| `chromeTabsProbedProfiles` | {'int': 1454} |
| `chromeUtilityPssKb` | {'int': 1454} |
| `desktopPssKb` | {'int': 1454} |
| `hostPssKb` | {'int': 1454} |
| `initMode` | {'str': 1454} |
| `kind` | {'str': 1454} |
| `memAvailableKb` | {'int': 1454} |
| `memTotalKb` | {'int': 1454} |
| `memoryTuning` | {'bool': 1454} |
| `otherPssKb` | {'int': 1454} |
| `processes` | {'int': 1454} |
| `pssFallbackProcesses` | {'int': 1454} |
| `pssShmemKb` | {'int': 1454} |
| `shmemKb` | {'int': 1454} |
| `systemdProcesses` | {'int': 1454} |
| `systemdPssKb` | {'int': 1454} |
| `tmpfsDevShmKb` | {'int': 1454} |
| `tmpfsOtherKb` | {'int': 1454} |
| `tmpfsRunKb` | {'int': 1454} |
| `tmpfsRunUserKb` | {'int': 1454} |
| `tmpfsTailnetKb` | {'int': 1454} |
| `tmpfsTotalUsedKb` | {'int': 1454} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1454} |
| `boundedLogPssKb` | {'int': 1454} |
| `boxNodeOtherPssKb` | {'int': 1454} |
| `boxSystemPssKb` | {'int': 1454} |
| `cookiePersistPssKb` | {'int': 1454} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1454} |
| `desktopOtherPssKb` | {'int': 1454} |
| `egressTunnelPssKb` | {'int': 1454} |
| `execDaemonPrimaryPssKb` | {'int': 1454} |
| `execDaemonWindowProcesses` | {'int': 1454} |
| `execDaemonWindowPssKb` | {'int': 1454} |
| `exitWatchPssKb` | {'int': 1454} |
| `kind` | {'str': 1454} |
| `memoryTuning` | {'bool': 1454} |
| `memoryWatchPssKb` | {'int': 1454} |
| `picomPssKb` | {'int': 1454} |
| `playwrightServerPssKb` | {'int': 1454} |
| `playwrightWorkerPssKb` | {'int': 1454} |
| `sandHostPssKb` | {'int': 1454} |
| `sessionSyncPssKb` | {'int': 1454} |
| `storeFusePssKb` | {'int': 1454} |
| `supervisorPssKb` | {'int': 1454} |
| `systemdJournaldPssKb` | {'int': 1454} |
| `systemdOtherPssKb` | {'int': 1454} |
| `trustAnchorsPssKb` | {'int': 1454} |
| `uaGovernorPssKb` | {'int': 1454} |
| `unrecognizedNodeProcesses` | {'int': 1454} |
| `unrecognizedNodePssKb` | {'int': 1454} |
| `unrecognizedOtherPssKb` | {'int': 1454} |
| `webBotAuthPssKb` | {'int': 1454} |
| `websockifyPssKb` | {'int': 1454} |
| `windowRouterPssKb` | {'int': 1454} |
| `x11vncPssKb` | {'int': 1454} |
| `xfcePanelPssKb` | {'int': 1454} |
| `xfwm4PssKb` | {'int': 1454} |
| `xvfbPssKb` | {'int': 1454} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 286} |
| `kind` | {'str': 286} |
| `source` | {'str': 286} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1454 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
