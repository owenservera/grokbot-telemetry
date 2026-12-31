# sandbox_telemetry_parse — 2026-12-31 13:30:57 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4721737 lines=6720
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3047 |
| `process_role_sample` | 3047 |
| `store_fuse_start` | 614 |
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
| `chromeBrowserPssKb` | {'int': 3047} |
| `chromeGpuPssKb` | {'int': 3047} |
| `chromeOtherPssKb` | {'int': 3047} |
| `chromeProcesses` | {'int': 3047} |
| `chromeProfiles` | {'int': 3047} |
| `chromeRendererMaxPssKb` | {'int': 3047} |
| `chromeRendererPssKb` | {'int': 3047} |
| `chromeRenderers` | {'int': 3047} |
| `chromeTabs` | {'int': 3047} |
| `chromeTabsProbedProfiles` | {'int': 3047} |
| `chromeUtilityPssKb` | {'int': 3047} |
| `desktopPssKb` | {'int': 3047} |
| `hostPssKb` | {'int': 3047} |
| `initMode` | {'str': 3047} |
| `kind` | {'str': 3047} |
| `memAvailableKb` | {'int': 3047} |
| `memTotalKb` | {'int': 3047} |
| `memoryTuning` | {'bool': 3047} |
| `otherPssKb` | {'int': 3047} |
| `processes` | {'int': 3047} |
| `pssFallbackProcesses` | {'int': 3047} |
| `pssShmemKb` | {'int': 3047} |
| `shmemKb` | {'int': 3047} |
| `systemdProcesses` | {'int': 3047} |
| `systemdPssKb` | {'int': 3047} |
| `tmpfsDevShmKb` | {'int': 3047} |
| `tmpfsOtherKb` | {'int': 3047} |
| `tmpfsRunKb` | {'int': 3047} |
| `tmpfsRunUserKb` | {'int': 3047} |
| `tmpfsTailnetKb` | {'int': 3047} |
| `tmpfsTotalUsedKb` | {'int': 3047} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3047} |
| `boundedLogPssKb` | {'int': 3047} |
| `boxNodeOtherPssKb` | {'int': 3047} |
| `boxSystemPssKb` | {'int': 3047} |
| `cookiePersistPssKb` | {'int': 3047} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3047} |
| `desktopOtherPssKb` | {'int': 3047} |
| `egressTunnelPssKb` | {'int': 3047} |
| `execDaemonPrimaryPssKb` | {'int': 3047} |
| `execDaemonWindowProcesses` | {'int': 3047} |
| `execDaemonWindowPssKb` | {'int': 3047} |
| `exitWatchPssKb` | {'int': 3047} |
| `kind` | {'str': 3047} |
| `memoryTuning` | {'bool': 3047} |
| `memoryWatchPssKb` | {'int': 3047} |
| `picomPssKb` | {'int': 3047} |
| `playwrightServerPssKb` | {'int': 3047} |
| `playwrightWorkerPssKb` | {'int': 3047} |
| `sandHostPssKb` | {'int': 3047} |
| `sessionSyncPssKb` | {'int': 3047} |
| `storeFusePssKb` | {'int': 3047} |
| `supervisorPssKb` | {'int': 3047} |
| `systemdJournaldPssKb` | {'int': 3047} |
| `systemdOtherPssKb` | {'int': 3047} |
| `trustAnchorsPssKb` | {'int': 3047} |
| `uaGovernorPssKb` | {'int': 3047} |
| `unrecognizedNodeProcesses` | {'int': 3047} |
| `unrecognizedNodePssKb` | {'int': 3047} |
| `unrecognizedOtherPssKb` | {'int': 3047} |
| `webBotAuthPssKb` | {'int': 3047} |
| `websockifyPssKb` | {'int': 3047} |
| `windowRouterPssKb` | {'int': 3047} |
| `x11vncPssKb` | {'int': 3047} |
| `xfcePanelPssKb` | {'int': 3047} |
| `xfwm4PssKb` | {'int': 3047} |
| `xvfbPssKb` | {'int': 3047} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 614} |
| `kind` | {'str': 614} |
| `source` | {'str': 614} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3047 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
