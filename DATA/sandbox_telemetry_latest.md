# sandbox_telemetry_parse — 2026-12-30 14:44:32 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3239301 lines=4599
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2091 |
| `process_role_sample` | 2091 |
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
| `chromeBrowserPssKb` | {'int': 2091} |
| `chromeGpuPssKb` | {'int': 2091} |
| `chromeOtherPssKb` | {'int': 2091} |
| `chromeProcesses` | {'int': 2091} |
| `chromeProfiles` | {'int': 2091} |
| `chromeRendererMaxPssKb` | {'int': 2091} |
| `chromeRendererPssKb` | {'int': 2091} |
| `chromeRenderers` | {'int': 2091} |
| `chromeTabs` | {'int': 2091} |
| `chromeTabsProbedProfiles` | {'int': 2091} |
| `chromeUtilityPssKb` | {'int': 2091} |
| `desktopPssKb` | {'int': 2091} |
| `hostPssKb` | {'int': 2091} |
| `initMode` | {'str': 2091} |
| `kind` | {'str': 2091} |
| `memAvailableKb` | {'int': 2091} |
| `memTotalKb` | {'int': 2091} |
| `memoryTuning` | {'bool': 2091} |
| `otherPssKb` | {'int': 2091} |
| `processes` | {'int': 2091} |
| `pssFallbackProcesses` | {'int': 2091} |
| `pssShmemKb` | {'int': 2091} |
| `shmemKb` | {'int': 2091} |
| `systemdProcesses` | {'int': 2091} |
| `systemdPssKb` | {'int': 2091} |
| `tmpfsDevShmKb` | {'int': 2091} |
| `tmpfsOtherKb` | {'int': 2091} |
| `tmpfsRunKb` | {'int': 2091} |
| `tmpfsRunUserKb` | {'int': 2091} |
| `tmpfsTailnetKb` | {'int': 2091} |
| `tmpfsTotalUsedKb` | {'int': 2091} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2091} |
| `boundedLogPssKb` | {'int': 2091} |
| `boxNodeOtherPssKb` | {'int': 2091} |
| `boxSystemPssKb` | {'int': 2091} |
| `cookiePersistPssKb` | {'int': 2091} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2091} |
| `desktopOtherPssKb` | {'int': 2091} |
| `egressTunnelPssKb` | {'int': 2091} |
| `execDaemonPrimaryPssKb` | {'int': 2091} |
| `execDaemonWindowProcesses` | {'int': 2091} |
| `execDaemonWindowPssKb` | {'int': 2091} |
| `exitWatchPssKb` | {'int': 2091} |
| `kind` | {'str': 2091} |
| `memoryTuning` | {'bool': 2091} |
| `memoryWatchPssKb` | {'int': 2091} |
| `picomPssKb` | {'int': 2091} |
| `playwrightServerPssKb` | {'int': 2091} |
| `playwrightWorkerPssKb` | {'int': 2091} |
| `sandHostPssKb` | {'int': 2091} |
| `sessionSyncPssKb` | {'int': 2091} |
| `storeFusePssKb` | {'int': 2091} |
| `supervisorPssKb` | {'int': 2091} |
| `systemdJournaldPssKb` | {'int': 2091} |
| `systemdOtherPssKb` | {'int': 2091} |
| `trustAnchorsPssKb` | {'int': 2091} |
| `uaGovernorPssKb` | {'int': 2091} |
| `unrecognizedNodeProcesses` | {'int': 2091} |
| `unrecognizedNodePssKb` | {'int': 2091} |
| `unrecognizedOtherPssKb` | {'int': 2091} |
| `webBotAuthPssKb` | {'int': 2091} |
| `websockifyPssKb` | {'int': 2091} |
| `windowRouterPssKb` | {'int': 2091} |
| `x11vncPssKb` | {'int': 2091} |
| `xfcePanelPssKb` | {'int': 2091} |
| `xfwm4PssKb` | {'int': 2091} |
| `xvfbPssKb` | {'int': 2091} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 409} |
| `kind` | {'str': 409} |
| `source` | {'str': 409} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2091 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
