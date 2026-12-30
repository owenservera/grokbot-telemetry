# sandbox_telemetry_parse — 2026-12-30 11:35:44 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3031660 lines=4304
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1957 |
| `process_role_sample` | 1957 |
| `store_fuse_start` | 382 |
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
| `chromeBrowserPssKb` | {'int': 1957} |
| `chromeGpuPssKb` | {'int': 1957} |
| `chromeOtherPssKb` | {'int': 1957} |
| `chromeProcesses` | {'int': 1957} |
| `chromeProfiles` | {'int': 1957} |
| `chromeRendererMaxPssKb` | {'int': 1957} |
| `chromeRendererPssKb` | {'int': 1957} |
| `chromeRenderers` | {'int': 1957} |
| `chromeTabs` | {'int': 1957} |
| `chromeTabsProbedProfiles` | {'int': 1957} |
| `chromeUtilityPssKb` | {'int': 1957} |
| `desktopPssKb` | {'int': 1957} |
| `hostPssKb` | {'int': 1957} |
| `initMode` | {'str': 1957} |
| `kind` | {'str': 1957} |
| `memAvailableKb` | {'int': 1957} |
| `memTotalKb` | {'int': 1957} |
| `memoryTuning` | {'bool': 1957} |
| `otherPssKb` | {'int': 1957} |
| `processes` | {'int': 1957} |
| `pssFallbackProcesses` | {'int': 1957} |
| `pssShmemKb` | {'int': 1957} |
| `shmemKb` | {'int': 1957} |
| `systemdProcesses` | {'int': 1957} |
| `systemdPssKb` | {'int': 1957} |
| `tmpfsDevShmKb` | {'int': 1957} |
| `tmpfsOtherKb` | {'int': 1957} |
| `tmpfsRunKb` | {'int': 1957} |
| `tmpfsRunUserKb` | {'int': 1957} |
| `tmpfsTailnetKb` | {'int': 1957} |
| `tmpfsTotalUsedKb` | {'int': 1957} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1957} |
| `boundedLogPssKb` | {'int': 1957} |
| `boxNodeOtherPssKb` | {'int': 1957} |
| `boxSystemPssKb` | {'int': 1957} |
| `cookiePersistPssKb` | {'int': 1957} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1957} |
| `desktopOtherPssKb` | {'int': 1957} |
| `egressTunnelPssKb` | {'int': 1957} |
| `execDaemonPrimaryPssKb` | {'int': 1957} |
| `execDaemonWindowProcesses` | {'int': 1957} |
| `execDaemonWindowPssKb` | {'int': 1957} |
| `exitWatchPssKb` | {'int': 1957} |
| `kind` | {'str': 1957} |
| `memoryTuning` | {'bool': 1957} |
| `memoryWatchPssKb` | {'int': 1957} |
| `picomPssKb` | {'int': 1957} |
| `playwrightServerPssKb` | {'int': 1957} |
| `playwrightWorkerPssKb` | {'int': 1957} |
| `sandHostPssKb` | {'int': 1957} |
| `sessionSyncPssKb` | {'int': 1957} |
| `storeFusePssKb` | {'int': 1957} |
| `supervisorPssKb` | {'int': 1957} |
| `systemdJournaldPssKb` | {'int': 1957} |
| `systemdOtherPssKb` | {'int': 1957} |
| `trustAnchorsPssKb` | {'int': 1957} |
| `uaGovernorPssKb` | {'int': 1957} |
| `unrecognizedNodeProcesses` | {'int': 1957} |
| `unrecognizedNodePssKb` | {'int': 1957} |
| `unrecognizedOtherPssKb` | {'int': 1957} |
| `webBotAuthPssKb` | {'int': 1957} |
| `websockifyPssKb` | {'int': 1957} |
| `windowRouterPssKb` | {'int': 1957} |
| `x11vncPssKb` | {'int': 1957} |
| `xfcePanelPssKb` | {'int': 1957} |
| `xfwm4PssKb` | {'int': 1957} |
| `xvfbPssKb` | {'int': 1957} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 382} |
| `kind` | {'str': 382} |
| `source` | {'str': 382} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1957 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
