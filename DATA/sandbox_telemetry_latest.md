# sandbox_telemetry_parse — 2026-12-31 00:49:48 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3898361 lines=5542
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2516 |
| `process_role_sample` | 2516 |
| `store_fuse_start` | 498 |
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
| `chromeBrowserPssKb` | {'int': 2516} |
| `chromeGpuPssKb` | {'int': 2516} |
| `chromeOtherPssKb` | {'int': 2516} |
| `chromeProcesses` | {'int': 2516} |
| `chromeProfiles` | {'int': 2516} |
| `chromeRendererMaxPssKb` | {'int': 2516} |
| `chromeRendererPssKb` | {'int': 2516} |
| `chromeRenderers` | {'int': 2516} |
| `chromeTabs` | {'int': 2516} |
| `chromeTabsProbedProfiles` | {'int': 2516} |
| `chromeUtilityPssKb` | {'int': 2516} |
| `desktopPssKb` | {'int': 2516} |
| `hostPssKb` | {'int': 2516} |
| `initMode` | {'str': 2516} |
| `kind` | {'str': 2516} |
| `memAvailableKb` | {'int': 2516} |
| `memTotalKb` | {'int': 2516} |
| `memoryTuning` | {'bool': 2516} |
| `otherPssKb` | {'int': 2516} |
| `processes` | {'int': 2516} |
| `pssFallbackProcesses` | {'int': 2516} |
| `pssShmemKb` | {'int': 2516} |
| `shmemKb` | {'int': 2516} |
| `systemdProcesses` | {'int': 2516} |
| `systemdPssKb` | {'int': 2516} |
| `tmpfsDevShmKb` | {'int': 2516} |
| `tmpfsOtherKb` | {'int': 2516} |
| `tmpfsRunKb` | {'int': 2516} |
| `tmpfsRunUserKb` | {'int': 2516} |
| `tmpfsTailnetKb` | {'int': 2516} |
| `tmpfsTotalUsedKb` | {'int': 2516} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2516} |
| `boundedLogPssKb` | {'int': 2516} |
| `boxNodeOtherPssKb` | {'int': 2516} |
| `boxSystemPssKb` | {'int': 2516} |
| `cookiePersistPssKb` | {'int': 2516} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2516} |
| `desktopOtherPssKb` | {'int': 2516} |
| `egressTunnelPssKb` | {'int': 2516} |
| `execDaemonPrimaryPssKb` | {'int': 2516} |
| `execDaemonWindowProcesses` | {'int': 2516} |
| `execDaemonWindowPssKb` | {'int': 2516} |
| `exitWatchPssKb` | {'int': 2516} |
| `kind` | {'str': 2516} |
| `memoryTuning` | {'bool': 2516} |
| `memoryWatchPssKb` | {'int': 2516} |
| `picomPssKb` | {'int': 2516} |
| `playwrightServerPssKb` | {'int': 2516} |
| `playwrightWorkerPssKb` | {'int': 2516} |
| `sandHostPssKb` | {'int': 2516} |
| `sessionSyncPssKb` | {'int': 2516} |
| `storeFusePssKb` | {'int': 2516} |
| `supervisorPssKb` | {'int': 2516} |
| `systemdJournaldPssKb` | {'int': 2516} |
| `systemdOtherPssKb` | {'int': 2516} |
| `trustAnchorsPssKb` | {'int': 2516} |
| `uaGovernorPssKb` | {'int': 2516} |
| `unrecognizedNodeProcesses` | {'int': 2516} |
| `unrecognizedNodePssKb` | {'int': 2516} |
| `unrecognizedOtherPssKb` | {'int': 2516} |
| `webBotAuthPssKb` | {'int': 2516} |
| `websockifyPssKb` | {'int': 2516} |
| `windowRouterPssKb` | {'int': 2516} |
| `x11vncPssKb` | {'int': 2516} |
| `xfcePanelPssKb` | {'int': 2516} |
| `xfwm4PssKb` | {'int': 2516} |
| `xvfbPssKb` | {'int': 2516} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 498} |
| `kind` | {'str': 498} |
| `source` | {'str': 498} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2516 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
