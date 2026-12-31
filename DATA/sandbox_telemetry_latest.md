# sandbox_telemetry_parse — 2026-12-31 20:47:06 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5169376 lines=7374
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3335 |
| `process_role_sample` | 3335 |
| `store_fuse_start` | 692 |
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
| `chromeBrowserPssKb` | {'int': 3335} |
| `chromeGpuPssKb` | {'int': 3335} |
| `chromeOtherPssKb` | {'int': 3335} |
| `chromeProcesses` | {'int': 3335} |
| `chromeProfiles` | {'int': 3335} |
| `chromeRendererMaxPssKb` | {'int': 3335} |
| `chromeRendererPssKb` | {'int': 3335} |
| `chromeRenderers` | {'int': 3335} |
| `chromeTabs` | {'int': 3335} |
| `chromeTabsProbedProfiles` | {'int': 3335} |
| `chromeUtilityPssKb` | {'int': 3335} |
| `desktopPssKb` | {'int': 3335} |
| `hostPssKb` | {'int': 3335} |
| `initMode` | {'str': 3335} |
| `kind` | {'str': 3335} |
| `memAvailableKb` | {'int': 3335} |
| `memTotalKb` | {'int': 3335} |
| `memoryTuning` | {'bool': 3335} |
| `otherPssKb` | {'int': 3335} |
| `processes` | {'int': 3335} |
| `pssFallbackProcesses` | {'int': 3335} |
| `pssShmemKb` | {'int': 3335} |
| `shmemKb` | {'int': 3335} |
| `systemdProcesses` | {'int': 3335} |
| `systemdPssKb` | {'int': 3335} |
| `tmpfsDevShmKb` | {'int': 3335} |
| `tmpfsOtherKb` | {'int': 3335} |
| `tmpfsRunKb` | {'int': 3335} |
| `tmpfsRunUserKb` | {'int': 3335} |
| `tmpfsTailnetKb` | {'int': 3335} |
| `tmpfsTotalUsedKb` | {'int': 3335} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3335} |
| `boundedLogPssKb` | {'int': 3335} |
| `boxNodeOtherPssKb` | {'int': 3335} |
| `boxSystemPssKb` | {'int': 3335} |
| `cookiePersistPssKb` | {'int': 3335} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3335} |
| `desktopOtherPssKb` | {'int': 3335} |
| `egressTunnelPssKb` | {'int': 3335} |
| `execDaemonPrimaryPssKb` | {'int': 3335} |
| `execDaemonWindowProcesses` | {'int': 3335} |
| `execDaemonWindowPssKb` | {'int': 3335} |
| `exitWatchPssKb` | {'int': 3335} |
| `kind` | {'str': 3335} |
| `memoryTuning` | {'bool': 3335} |
| `memoryWatchPssKb` | {'int': 3335} |
| `picomPssKb` | {'int': 3335} |
| `playwrightServerPssKb` | {'int': 3335} |
| `playwrightWorkerPssKb` | {'int': 3335} |
| `sandHostPssKb` | {'int': 3335} |
| `sessionSyncPssKb` | {'int': 3335} |
| `storeFusePssKb` | {'int': 3335} |
| `supervisorPssKb` | {'int': 3335} |
| `systemdJournaldPssKb` | {'int': 3335} |
| `systemdOtherPssKb` | {'int': 3335} |
| `trustAnchorsPssKb` | {'int': 3335} |
| `uaGovernorPssKb` | {'int': 3335} |
| `unrecognizedNodeProcesses` | {'int': 3335} |
| `unrecognizedNodePssKb` | {'int': 3335} |
| `unrecognizedOtherPssKb` | {'int': 3335} |
| `webBotAuthPssKb` | {'int': 3335} |
| `websockifyPssKb` | {'int': 3335} |
| `windowRouterPssKb` | {'int': 3335} |
| `x11vncPssKb` | {'int': 3335} |
| `xfcePanelPssKb` | {'int': 3335} |
| `xfwm4PssKb` | {'int': 3335} |
| `xvfbPssKb` | {'int': 3335} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 692} |
| `kind` | {'str': 692} |
| `source` | {'str': 692} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3335 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
