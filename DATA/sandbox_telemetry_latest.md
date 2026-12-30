# sandbox_telemetry_parse — 2026-12-30 07:14:46 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2752479 lines=3904
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1777 |
| `process_role_sample` | 1777 |
| `store_fuse_start` | 342 |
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
| `chromeBrowserPssKb` | {'int': 1777} |
| `chromeGpuPssKb` | {'int': 1777} |
| `chromeOtherPssKb` | {'int': 1777} |
| `chromeProcesses` | {'int': 1777} |
| `chromeProfiles` | {'int': 1777} |
| `chromeRendererMaxPssKb` | {'int': 1777} |
| `chromeRendererPssKb` | {'int': 1777} |
| `chromeRenderers` | {'int': 1777} |
| `chromeTabs` | {'int': 1777} |
| `chromeTabsProbedProfiles` | {'int': 1777} |
| `chromeUtilityPssKb` | {'int': 1777} |
| `desktopPssKb` | {'int': 1777} |
| `hostPssKb` | {'int': 1777} |
| `initMode` | {'str': 1777} |
| `kind` | {'str': 1777} |
| `memAvailableKb` | {'int': 1777} |
| `memTotalKb` | {'int': 1777} |
| `memoryTuning` | {'bool': 1777} |
| `otherPssKb` | {'int': 1777} |
| `processes` | {'int': 1777} |
| `pssFallbackProcesses` | {'int': 1777} |
| `pssShmemKb` | {'int': 1777} |
| `shmemKb` | {'int': 1777} |
| `systemdProcesses` | {'int': 1777} |
| `systemdPssKb` | {'int': 1777} |
| `tmpfsDevShmKb` | {'int': 1777} |
| `tmpfsOtherKb` | {'int': 1777} |
| `tmpfsRunKb` | {'int': 1777} |
| `tmpfsRunUserKb` | {'int': 1777} |
| `tmpfsTailnetKb` | {'int': 1777} |
| `tmpfsTotalUsedKb` | {'int': 1777} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1777} |
| `boundedLogPssKb` | {'int': 1777} |
| `boxNodeOtherPssKb` | {'int': 1777} |
| `boxSystemPssKb` | {'int': 1777} |
| `cookiePersistPssKb` | {'int': 1777} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1777} |
| `desktopOtherPssKb` | {'int': 1777} |
| `egressTunnelPssKb` | {'int': 1777} |
| `execDaemonPrimaryPssKb` | {'int': 1777} |
| `execDaemonWindowProcesses` | {'int': 1777} |
| `execDaemonWindowPssKb` | {'int': 1777} |
| `exitWatchPssKb` | {'int': 1777} |
| `kind` | {'str': 1777} |
| `memoryTuning` | {'bool': 1777} |
| `memoryWatchPssKb` | {'int': 1777} |
| `picomPssKb` | {'int': 1777} |
| `playwrightServerPssKb` | {'int': 1777} |
| `playwrightWorkerPssKb` | {'int': 1777} |
| `sandHostPssKb` | {'int': 1777} |
| `sessionSyncPssKb` | {'int': 1777} |
| `storeFusePssKb` | {'int': 1777} |
| `supervisorPssKb` | {'int': 1777} |
| `systemdJournaldPssKb` | {'int': 1777} |
| `systemdOtherPssKb` | {'int': 1777} |
| `trustAnchorsPssKb` | {'int': 1777} |
| `uaGovernorPssKb` | {'int': 1777} |
| `unrecognizedNodeProcesses` | {'int': 1777} |
| `unrecognizedNodePssKb` | {'int': 1777} |
| `unrecognizedOtherPssKb` | {'int': 1777} |
| `webBotAuthPssKb` | {'int': 1777} |
| `websockifyPssKb` | {'int': 1777} |
| `windowRouterPssKb` | {'int': 1777} |
| `x11vncPssKb` | {'int': 1777} |
| `xfcePanelPssKb` | {'int': 1777} |
| `xfwm4PssKb` | {'int': 1777} |
| `xvfbPssKb` | {'int': 1777} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 342} |
| `kind` | {'str': 342} |
| `source` | {'str': 342} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1777 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
