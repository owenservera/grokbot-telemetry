# sandbox_telemetry_parse — 2026-12-29 02:20:14 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=817310 lines=1168
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 527 |
| `process_role_sample` | 527 |
| `store_fuse_start` | 106 |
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
| `chromeBrowserPssKb` | {'int': 527} |
| `chromeGpuPssKb` | {'int': 527} |
| `chromeOtherPssKb` | {'int': 527} |
| `chromeProcesses` | {'int': 527} |
| `chromeProfiles` | {'int': 527} |
| `chromeRendererMaxPssKb` | {'int': 527} |
| `chromeRendererPssKb` | {'int': 527} |
| `chromeRenderers` | {'int': 527} |
| `chromeTabs` | {'int': 527} |
| `chromeTabsProbedProfiles` | {'int': 527} |
| `chromeUtilityPssKb` | {'int': 527} |
| `desktopPssKb` | {'int': 527} |
| `hostPssKb` | {'int': 527} |
| `initMode` | {'str': 527} |
| `kind` | {'str': 527} |
| `memAvailableKb` | {'int': 527} |
| `memTotalKb` | {'int': 527} |
| `memoryTuning` | {'bool': 527} |
| `otherPssKb` | {'int': 527} |
| `processes` | {'int': 527} |
| `pssFallbackProcesses` | {'int': 527} |
| `pssShmemKb` | {'int': 527} |
| `shmemKb` | {'int': 527} |
| `systemdProcesses` | {'int': 527} |
| `systemdPssKb` | {'int': 527} |
| `tmpfsDevShmKb` | {'int': 527} |
| `tmpfsOtherKb` | {'int': 527} |
| `tmpfsRunKb` | {'int': 527} |
| `tmpfsRunUserKb` | {'int': 527} |
| `tmpfsTailnetKb` | {'int': 527} |
| `tmpfsTotalUsedKb` | {'int': 527} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 527} |
| `boundedLogPssKb` | {'int': 527} |
| `boxNodeOtherPssKb` | {'int': 527} |
| `boxSystemPssKb` | {'int': 527} |
| `cookiePersistPssKb` | {'int': 527} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 527} |
| `desktopOtherPssKb` | {'int': 527} |
| `egressTunnelPssKb` | {'int': 527} |
| `execDaemonPrimaryPssKb` | {'int': 527} |
| `execDaemonWindowProcesses` | {'int': 527} |
| `execDaemonWindowPssKb` | {'int': 527} |
| `exitWatchPssKb` | {'int': 527} |
| `kind` | {'str': 527} |
| `memoryTuning` | {'bool': 527} |
| `memoryWatchPssKb` | {'int': 527} |
| `picomPssKb` | {'int': 527} |
| `playwrightServerPssKb` | {'int': 527} |
| `playwrightWorkerPssKb` | {'int': 527} |
| `sandHostPssKb` | {'int': 527} |
| `sessionSyncPssKb` | {'int': 527} |
| `storeFusePssKb` | {'int': 527} |
| `supervisorPssKb` | {'int': 527} |
| `systemdJournaldPssKb` | {'int': 527} |
| `systemdOtherPssKb` | {'int': 527} |
| `trustAnchorsPssKb` | {'int': 527} |
| `uaGovernorPssKb` | {'int': 527} |
| `unrecognizedNodeProcesses` | {'int': 527} |
| `unrecognizedNodePssKb` | {'int': 527} |
| `unrecognizedOtherPssKb` | {'int': 527} |
| `webBotAuthPssKb` | {'int': 527} |
| `websockifyPssKb` | {'int': 527} |
| `windowRouterPssKb` | {'int': 527} |
| `x11vncPssKb` | {'int': 527} |
| `xfcePanelPssKb` | {'int': 527} |
| `xfwm4PssKb` | {'int': 527} |
| `xvfbPssKb` | {'int': 527} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 106} |
| `kind` | {'str': 106} |
| `source` | {'str': 106} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=527 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
