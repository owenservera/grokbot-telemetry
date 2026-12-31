# sandbox_telemetry_parse — 2026-12-31 10:28:04 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4512539 lines=6423
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2912 |
| `process_role_sample` | 2912 |
| `store_fuse_start` | 587 |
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
| `chromeBrowserPssKb` | {'int': 2912} |
| `chromeGpuPssKb` | {'int': 2912} |
| `chromeOtherPssKb` | {'int': 2912} |
| `chromeProcesses` | {'int': 2912} |
| `chromeProfiles` | {'int': 2912} |
| `chromeRendererMaxPssKb` | {'int': 2912} |
| `chromeRendererPssKb` | {'int': 2912} |
| `chromeRenderers` | {'int': 2912} |
| `chromeTabs` | {'int': 2912} |
| `chromeTabsProbedProfiles` | {'int': 2912} |
| `chromeUtilityPssKb` | {'int': 2912} |
| `desktopPssKb` | {'int': 2912} |
| `hostPssKb` | {'int': 2912} |
| `initMode` | {'str': 2912} |
| `kind` | {'str': 2912} |
| `memAvailableKb` | {'int': 2912} |
| `memTotalKb` | {'int': 2912} |
| `memoryTuning` | {'bool': 2912} |
| `otherPssKb` | {'int': 2912} |
| `processes` | {'int': 2912} |
| `pssFallbackProcesses` | {'int': 2912} |
| `pssShmemKb` | {'int': 2912} |
| `shmemKb` | {'int': 2912} |
| `systemdProcesses` | {'int': 2912} |
| `systemdPssKb` | {'int': 2912} |
| `tmpfsDevShmKb` | {'int': 2912} |
| `tmpfsOtherKb` | {'int': 2912} |
| `tmpfsRunKb` | {'int': 2912} |
| `tmpfsRunUserKb` | {'int': 2912} |
| `tmpfsTailnetKb` | {'int': 2912} |
| `tmpfsTotalUsedKb` | {'int': 2912} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2912} |
| `boundedLogPssKb` | {'int': 2912} |
| `boxNodeOtherPssKb` | {'int': 2912} |
| `boxSystemPssKb` | {'int': 2912} |
| `cookiePersistPssKb` | {'int': 2912} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2912} |
| `desktopOtherPssKb` | {'int': 2912} |
| `egressTunnelPssKb` | {'int': 2912} |
| `execDaemonPrimaryPssKb` | {'int': 2912} |
| `execDaemonWindowProcesses` | {'int': 2912} |
| `execDaemonWindowPssKb` | {'int': 2912} |
| `exitWatchPssKb` | {'int': 2912} |
| `kind` | {'str': 2912} |
| `memoryTuning` | {'bool': 2912} |
| `memoryWatchPssKb` | {'int': 2912} |
| `picomPssKb` | {'int': 2912} |
| `playwrightServerPssKb` | {'int': 2912} |
| `playwrightWorkerPssKb` | {'int': 2912} |
| `sandHostPssKb` | {'int': 2912} |
| `sessionSyncPssKb` | {'int': 2912} |
| `storeFusePssKb` | {'int': 2912} |
| `supervisorPssKb` | {'int': 2912} |
| `systemdJournaldPssKb` | {'int': 2912} |
| `systemdOtherPssKb` | {'int': 2912} |
| `trustAnchorsPssKb` | {'int': 2912} |
| `uaGovernorPssKb` | {'int': 2912} |
| `unrecognizedNodeProcesses` | {'int': 2912} |
| `unrecognizedNodePssKb` | {'int': 2912} |
| `unrecognizedOtherPssKb` | {'int': 2912} |
| `webBotAuthPssKb` | {'int': 2912} |
| `websockifyPssKb` | {'int': 2912} |
| `windowRouterPssKb` | {'int': 2912} |
| `x11vncPssKb` | {'int': 2912} |
| `xfcePanelPssKb` | {'int': 2912} |
| `xfwm4PssKb` | {'int': 2912} |
| `xvfbPssKb` | {'int': 2912} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 587} |
| `kind` | {'str': 587} |
| `source` | {'str': 587} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2912 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
