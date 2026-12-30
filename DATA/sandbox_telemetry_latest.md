# sandbox_telemetry_parse — 2026-12-30 19:18:25 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3526211 lines=5011
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2276 |
| `process_role_sample` | 2276 |
| `store_fuse_start` | 451 |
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
| `chromeBrowserPssKb` | {'int': 2276} |
| `chromeGpuPssKb` | {'int': 2276} |
| `chromeOtherPssKb` | {'int': 2276} |
| `chromeProcesses` | {'int': 2276} |
| `chromeProfiles` | {'int': 2276} |
| `chromeRendererMaxPssKb` | {'int': 2276} |
| `chromeRendererPssKb` | {'int': 2276} |
| `chromeRenderers` | {'int': 2276} |
| `chromeTabs` | {'int': 2276} |
| `chromeTabsProbedProfiles` | {'int': 2276} |
| `chromeUtilityPssKb` | {'int': 2276} |
| `desktopPssKb` | {'int': 2276} |
| `hostPssKb` | {'int': 2276} |
| `initMode` | {'str': 2276} |
| `kind` | {'str': 2276} |
| `memAvailableKb` | {'int': 2276} |
| `memTotalKb` | {'int': 2276} |
| `memoryTuning` | {'bool': 2276} |
| `otherPssKb` | {'int': 2276} |
| `processes` | {'int': 2276} |
| `pssFallbackProcesses` | {'int': 2276} |
| `pssShmemKb` | {'int': 2276} |
| `shmemKb` | {'int': 2276} |
| `systemdProcesses` | {'int': 2276} |
| `systemdPssKb` | {'int': 2276} |
| `tmpfsDevShmKb` | {'int': 2276} |
| `tmpfsOtherKb` | {'int': 2276} |
| `tmpfsRunKb` | {'int': 2276} |
| `tmpfsRunUserKb` | {'int': 2276} |
| `tmpfsTailnetKb` | {'int': 2276} |
| `tmpfsTotalUsedKb` | {'int': 2276} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2276} |
| `boundedLogPssKb` | {'int': 2276} |
| `boxNodeOtherPssKb` | {'int': 2276} |
| `boxSystemPssKb` | {'int': 2276} |
| `cookiePersistPssKb` | {'int': 2276} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2276} |
| `desktopOtherPssKb` | {'int': 2276} |
| `egressTunnelPssKb` | {'int': 2276} |
| `execDaemonPrimaryPssKb` | {'int': 2276} |
| `execDaemonWindowProcesses` | {'int': 2276} |
| `execDaemonWindowPssKb` | {'int': 2276} |
| `exitWatchPssKb` | {'int': 2276} |
| `kind` | {'str': 2276} |
| `memoryTuning` | {'bool': 2276} |
| `memoryWatchPssKb` | {'int': 2276} |
| `picomPssKb` | {'int': 2276} |
| `playwrightServerPssKb` | {'int': 2276} |
| `playwrightWorkerPssKb` | {'int': 2276} |
| `sandHostPssKb` | {'int': 2276} |
| `sessionSyncPssKb` | {'int': 2276} |
| `storeFusePssKb` | {'int': 2276} |
| `supervisorPssKb` | {'int': 2276} |
| `systemdJournaldPssKb` | {'int': 2276} |
| `systemdOtherPssKb` | {'int': 2276} |
| `trustAnchorsPssKb` | {'int': 2276} |
| `uaGovernorPssKb` | {'int': 2276} |
| `unrecognizedNodeProcesses` | {'int': 2276} |
| `unrecognizedNodePssKb` | {'int': 2276} |
| `unrecognizedOtherPssKb` | {'int': 2276} |
| `webBotAuthPssKb` | {'int': 2276} |
| `websockifyPssKb` | {'int': 2276} |
| `windowRouterPssKb` | {'int': 2276} |
| `x11vncPssKb` | {'int': 2276} |
| `xfcePanelPssKb` | {'int': 2276} |
| `xfwm4PssKb` | {'int': 2276} |
| `xvfbPssKb` | {'int': 2276} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 451} |
| `kind` | {'str': 451} |
| `source` | {'str': 451} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2276 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
