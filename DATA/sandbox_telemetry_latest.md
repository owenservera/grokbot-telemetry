# sandbox_telemetry_parse — 2026-12-31 00:06:47 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3856557 lines=5483
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2489 |
| `process_role_sample` | 2489 |
| `store_fuse_start` | 493 |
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
| `chromeBrowserPssKb` | {'int': 2489} |
| `chromeGpuPssKb` | {'int': 2489} |
| `chromeOtherPssKb` | {'int': 2489} |
| `chromeProcesses` | {'int': 2489} |
| `chromeProfiles` | {'int': 2489} |
| `chromeRendererMaxPssKb` | {'int': 2489} |
| `chromeRendererPssKb` | {'int': 2489} |
| `chromeRenderers` | {'int': 2489} |
| `chromeTabs` | {'int': 2489} |
| `chromeTabsProbedProfiles` | {'int': 2489} |
| `chromeUtilityPssKb` | {'int': 2489} |
| `desktopPssKb` | {'int': 2489} |
| `hostPssKb` | {'int': 2489} |
| `initMode` | {'str': 2489} |
| `kind` | {'str': 2489} |
| `memAvailableKb` | {'int': 2489} |
| `memTotalKb` | {'int': 2489} |
| `memoryTuning` | {'bool': 2489} |
| `otherPssKb` | {'int': 2489} |
| `processes` | {'int': 2489} |
| `pssFallbackProcesses` | {'int': 2489} |
| `pssShmemKb` | {'int': 2489} |
| `shmemKb` | {'int': 2489} |
| `systemdProcesses` | {'int': 2489} |
| `systemdPssKb` | {'int': 2489} |
| `tmpfsDevShmKb` | {'int': 2489} |
| `tmpfsOtherKb` | {'int': 2489} |
| `tmpfsRunKb` | {'int': 2489} |
| `tmpfsRunUserKb` | {'int': 2489} |
| `tmpfsTailnetKb` | {'int': 2489} |
| `tmpfsTotalUsedKb` | {'int': 2489} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2489} |
| `boundedLogPssKb` | {'int': 2489} |
| `boxNodeOtherPssKb` | {'int': 2489} |
| `boxSystemPssKb` | {'int': 2489} |
| `cookiePersistPssKb` | {'int': 2489} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2489} |
| `desktopOtherPssKb` | {'int': 2489} |
| `egressTunnelPssKb` | {'int': 2489} |
| `execDaemonPrimaryPssKb` | {'int': 2489} |
| `execDaemonWindowProcesses` | {'int': 2489} |
| `execDaemonWindowPssKb` | {'int': 2489} |
| `exitWatchPssKb` | {'int': 2489} |
| `kind` | {'str': 2489} |
| `memoryTuning` | {'bool': 2489} |
| `memoryWatchPssKb` | {'int': 2489} |
| `picomPssKb` | {'int': 2489} |
| `playwrightServerPssKb` | {'int': 2489} |
| `playwrightWorkerPssKb` | {'int': 2489} |
| `sandHostPssKb` | {'int': 2489} |
| `sessionSyncPssKb` | {'int': 2489} |
| `storeFusePssKb` | {'int': 2489} |
| `supervisorPssKb` | {'int': 2489} |
| `systemdJournaldPssKb` | {'int': 2489} |
| `systemdOtherPssKb` | {'int': 2489} |
| `trustAnchorsPssKb` | {'int': 2489} |
| `uaGovernorPssKb` | {'int': 2489} |
| `unrecognizedNodeProcesses` | {'int': 2489} |
| `unrecognizedNodePssKb` | {'int': 2489} |
| `unrecognizedOtherPssKb` | {'int': 2489} |
| `webBotAuthPssKb` | {'int': 2489} |
| `websockifyPssKb` | {'int': 2489} |
| `windowRouterPssKb` | {'int': 2489} |
| `x11vncPssKb` | {'int': 2489} |
| `xfcePanelPssKb` | {'int': 2489} |
| `xfwm4PssKb` | {'int': 2489} |
| `xvfbPssKb` | {'int': 2489} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 493} |
| `kind` | {'str': 493} |
| `source` | {'str': 493} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2489 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
