# sandbox_telemetry_parse — 2026-12-31 04:04:04 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4100282 lines=5836
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2646 |
| `process_role_sample` | 2646 |
| `store_fuse_start` | 532 |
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
| `chromeBrowserPssKb` | {'int': 2646} |
| `chromeGpuPssKb` | {'int': 2646} |
| `chromeOtherPssKb` | {'int': 2646} |
| `chromeProcesses` | {'int': 2646} |
| `chromeProfiles` | {'int': 2646} |
| `chromeRendererMaxPssKb` | {'int': 2646} |
| `chromeRendererPssKb` | {'int': 2646} |
| `chromeRenderers` | {'int': 2646} |
| `chromeTabs` | {'int': 2646} |
| `chromeTabsProbedProfiles` | {'int': 2646} |
| `chromeUtilityPssKb` | {'int': 2646} |
| `desktopPssKb` | {'int': 2646} |
| `hostPssKb` | {'int': 2646} |
| `initMode` | {'str': 2646} |
| `kind` | {'str': 2646} |
| `memAvailableKb` | {'int': 2646} |
| `memTotalKb` | {'int': 2646} |
| `memoryTuning` | {'bool': 2646} |
| `otherPssKb` | {'int': 2646} |
| `processes` | {'int': 2646} |
| `pssFallbackProcesses` | {'int': 2646} |
| `pssShmemKb` | {'int': 2646} |
| `shmemKb` | {'int': 2646} |
| `systemdProcesses` | {'int': 2646} |
| `systemdPssKb` | {'int': 2646} |
| `tmpfsDevShmKb` | {'int': 2646} |
| `tmpfsOtherKb` | {'int': 2646} |
| `tmpfsRunKb` | {'int': 2646} |
| `tmpfsRunUserKb` | {'int': 2646} |
| `tmpfsTailnetKb` | {'int': 2646} |
| `tmpfsTotalUsedKb` | {'int': 2646} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2646} |
| `boundedLogPssKb` | {'int': 2646} |
| `boxNodeOtherPssKb` | {'int': 2646} |
| `boxSystemPssKb` | {'int': 2646} |
| `cookiePersistPssKb` | {'int': 2646} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2646} |
| `desktopOtherPssKb` | {'int': 2646} |
| `egressTunnelPssKb` | {'int': 2646} |
| `execDaemonPrimaryPssKb` | {'int': 2646} |
| `execDaemonWindowProcesses` | {'int': 2646} |
| `execDaemonWindowPssKb` | {'int': 2646} |
| `exitWatchPssKb` | {'int': 2646} |
| `kind` | {'str': 2646} |
| `memoryTuning` | {'bool': 2646} |
| `memoryWatchPssKb` | {'int': 2646} |
| `picomPssKb` | {'int': 2646} |
| `playwrightServerPssKb` | {'int': 2646} |
| `playwrightWorkerPssKb` | {'int': 2646} |
| `sandHostPssKb` | {'int': 2646} |
| `sessionSyncPssKb` | {'int': 2646} |
| `storeFusePssKb` | {'int': 2646} |
| `supervisorPssKb` | {'int': 2646} |
| `systemdJournaldPssKb` | {'int': 2646} |
| `systemdOtherPssKb` | {'int': 2646} |
| `trustAnchorsPssKb` | {'int': 2646} |
| `uaGovernorPssKb` | {'int': 2646} |
| `unrecognizedNodeProcesses` | {'int': 2646} |
| `unrecognizedNodePssKb` | {'int': 2646} |
| `unrecognizedOtherPssKb` | {'int': 2646} |
| `webBotAuthPssKb` | {'int': 2646} |
| `websockifyPssKb` | {'int': 2646} |
| `windowRouterPssKb` | {'int': 2646} |
| `x11vncPssKb` | {'int': 2646} |
| `xfcePanelPssKb` | {'int': 2646} |
| `xfwm4PssKb` | {'int': 2646} |
| `xvfbPssKb` | {'int': 2646} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 532} |
| `kind` | {'str': 532} |
| `source` | {'str': 532} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2646 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
