# sandbox_telemetry_parse — 2026-12-30 00:18:58 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2272992 lines=3232
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1467 |
| `process_role_sample` | 1467 |
| `store_fuse_start` | 290 |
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
| `chromeBrowserPssKb` | {'int': 1467} |
| `chromeGpuPssKb` | {'int': 1467} |
| `chromeOtherPssKb` | {'int': 1467} |
| `chromeProcesses` | {'int': 1467} |
| `chromeProfiles` | {'int': 1467} |
| `chromeRendererMaxPssKb` | {'int': 1467} |
| `chromeRendererPssKb` | {'int': 1467} |
| `chromeRenderers` | {'int': 1467} |
| `chromeTabs` | {'int': 1467} |
| `chromeTabsProbedProfiles` | {'int': 1467} |
| `chromeUtilityPssKb` | {'int': 1467} |
| `desktopPssKb` | {'int': 1467} |
| `hostPssKb` | {'int': 1467} |
| `initMode` | {'str': 1467} |
| `kind` | {'str': 1467} |
| `memAvailableKb` | {'int': 1467} |
| `memTotalKb` | {'int': 1467} |
| `memoryTuning` | {'bool': 1467} |
| `otherPssKb` | {'int': 1467} |
| `processes` | {'int': 1467} |
| `pssFallbackProcesses` | {'int': 1467} |
| `pssShmemKb` | {'int': 1467} |
| `shmemKb` | {'int': 1467} |
| `systemdProcesses` | {'int': 1467} |
| `systemdPssKb` | {'int': 1467} |
| `tmpfsDevShmKb` | {'int': 1467} |
| `tmpfsOtherKb` | {'int': 1467} |
| `tmpfsRunKb` | {'int': 1467} |
| `tmpfsRunUserKb` | {'int': 1467} |
| `tmpfsTailnetKb` | {'int': 1467} |
| `tmpfsTotalUsedKb` | {'int': 1467} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1467} |
| `boundedLogPssKb` | {'int': 1467} |
| `boxNodeOtherPssKb` | {'int': 1467} |
| `boxSystemPssKb` | {'int': 1467} |
| `cookiePersistPssKb` | {'int': 1467} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1467} |
| `desktopOtherPssKb` | {'int': 1467} |
| `egressTunnelPssKb` | {'int': 1467} |
| `execDaemonPrimaryPssKb` | {'int': 1467} |
| `execDaemonWindowProcesses` | {'int': 1467} |
| `execDaemonWindowPssKb` | {'int': 1467} |
| `exitWatchPssKb` | {'int': 1467} |
| `kind` | {'str': 1467} |
| `memoryTuning` | {'bool': 1467} |
| `memoryWatchPssKb` | {'int': 1467} |
| `picomPssKb` | {'int': 1467} |
| `playwrightServerPssKb` | {'int': 1467} |
| `playwrightWorkerPssKb` | {'int': 1467} |
| `sandHostPssKb` | {'int': 1467} |
| `sessionSyncPssKb` | {'int': 1467} |
| `storeFusePssKb` | {'int': 1467} |
| `supervisorPssKb` | {'int': 1467} |
| `systemdJournaldPssKb` | {'int': 1467} |
| `systemdOtherPssKb` | {'int': 1467} |
| `trustAnchorsPssKb` | {'int': 1467} |
| `uaGovernorPssKb` | {'int': 1467} |
| `unrecognizedNodeProcesses` | {'int': 1467} |
| `unrecognizedNodePssKb` | {'int': 1467} |
| `unrecognizedOtherPssKb` | {'int': 1467} |
| `webBotAuthPssKb` | {'int': 1467} |
| `websockifyPssKb` | {'int': 1467} |
| `windowRouterPssKb` | {'int': 1467} |
| `x11vncPssKb` | {'int': 1467} |
| `xfcePanelPssKb` | {'int': 1467} |
| `xfwm4PssKb` | {'int': 1467} |
| `xvfbPssKb` | {'int': 1467} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 290} |
| `kind` | {'str': 290} |
| `source` | {'str': 290} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1467 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
