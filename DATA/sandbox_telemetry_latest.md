# sandbox_telemetry_parse — 2026-12-31 10:32:44 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4520214 lines=6433
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2917 |
| `process_role_sample` | 2917 |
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
| `chromeBrowserPssKb` | {'int': 2917} |
| `chromeGpuPssKb` | {'int': 2917} |
| `chromeOtherPssKb` | {'int': 2917} |
| `chromeProcesses` | {'int': 2917} |
| `chromeProfiles` | {'int': 2917} |
| `chromeRendererMaxPssKb` | {'int': 2917} |
| `chromeRendererPssKb` | {'int': 2917} |
| `chromeRenderers` | {'int': 2917} |
| `chromeTabs` | {'int': 2917} |
| `chromeTabsProbedProfiles` | {'int': 2917} |
| `chromeUtilityPssKb` | {'int': 2917} |
| `desktopPssKb` | {'int': 2917} |
| `hostPssKb` | {'int': 2917} |
| `initMode` | {'str': 2917} |
| `kind` | {'str': 2917} |
| `memAvailableKb` | {'int': 2917} |
| `memTotalKb` | {'int': 2917} |
| `memoryTuning` | {'bool': 2917} |
| `otherPssKb` | {'int': 2917} |
| `processes` | {'int': 2917} |
| `pssFallbackProcesses` | {'int': 2917} |
| `pssShmemKb` | {'int': 2917} |
| `shmemKb` | {'int': 2917} |
| `systemdProcesses` | {'int': 2917} |
| `systemdPssKb` | {'int': 2917} |
| `tmpfsDevShmKb` | {'int': 2917} |
| `tmpfsOtherKb` | {'int': 2917} |
| `tmpfsRunKb` | {'int': 2917} |
| `tmpfsRunUserKb` | {'int': 2917} |
| `tmpfsTailnetKb` | {'int': 2917} |
| `tmpfsTotalUsedKb` | {'int': 2917} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2917} |
| `boundedLogPssKb` | {'int': 2917} |
| `boxNodeOtherPssKb` | {'int': 2917} |
| `boxSystemPssKb` | {'int': 2917} |
| `cookiePersistPssKb` | {'int': 2917} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2917} |
| `desktopOtherPssKb` | {'int': 2917} |
| `egressTunnelPssKb` | {'int': 2917} |
| `execDaemonPrimaryPssKb` | {'int': 2917} |
| `execDaemonWindowProcesses` | {'int': 2917} |
| `execDaemonWindowPssKb` | {'int': 2917} |
| `exitWatchPssKb` | {'int': 2917} |
| `kind` | {'str': 2917} |
| `memoryTuning` | {'bool': 2917} |
| `memoryWatchPssKb` | {'int': 2917} |
| `picomPssKb` | {'int': 2917} |
| `playwrightServerPssKb` | {'int': 2917} |
| `playwrightWorkerPssKb` | {'int': 2917} |
| `sandHostPssKb` | {'int': 2917} |
| `sessionSyncPssKb` | {'int': 2917} |
| `storeFusePssKb` | {'int': 2917} |
| `supervisorPssKb` | {'int': 2917} |
| `systemdJournaldPssKb` | {'int': 2917} |
| `systemdOtherPssKb` | {'int': 2917} |
| `trustAnchorsPssKb` | {'int': 2917} |
| `uaGovernorPssKb` | {'int': 2917} |
| `unrecognizedNodeProcesses` | {'int': 2917} |
| `unrecognizedNodePssKb` | {'int': 2917} |
| `unrecognizedOtherPssKb` | {'int': 2917} |
| `webBotAuthPssKb` | {'int': 2917} |
| `websockifyPssKb` | {'int': 2917} |
| `windowRouterPssKb` | {'int': 2917} |
| `x11vncPssKb` | {'int': 2917} |
| `xfcePanelPssKb` | {'int': 2917} |
| `xfwm4PssKb` | {'int': 2917} |
| `xvfbPssKb` | {'int': 2917} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 587} |
| `kind` | {'str': 587} |
| `source` | {'str': 587} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2917 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
