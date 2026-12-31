# sandbox_telemetry_parse — 2026-12-31 11:39:46 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4599092 lines=6543
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2968 |
| `process_role_sample` | 2968 |
| `store_fuse_start` | 595 |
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
| `chromeBrowserPssKb` | {'int': 2968} |
| `chromeGpuPssKb` | {'int': 2968} |
| `chromeOtherPssKb` | {'int': 2968} |
| `chromeProcesses` | {'int': 2968} |
| `chromeProfiles` | {'int': 2968} |
| `chromeRendererMaxPssKb` | {'int': 2968} |
| `chromeRendererPssKb` | {'int': 2968} |
| `chromeRenderers` | {'int': 2968} |
| `chromeTabs` | {'int': 2968} |
| `chromeTabsProbedProfiles` | {'int': 2968} |
| `chromeUtilityPssKb` | {'int': 2968} |
| `desktopPssKb` | {'int': 2968} |
| `hostPssKb` | {'int': 2968} |
| `initMode` | {'str': 2968} |
| `kind` | {'str': 2968} |
| `memAvailableKb` | {'int': 2968} |
| `memTotalKb` | {'int': 2968} |
| `memoryTuning` | {'bool': 2968} |
| `otherPssKb` | {'int': 2968} |
| `processes` | {'int': 2968} |
| `pssFallbackProcesses` | {'int': 2968} |
| `pssShmemKb` | {'int': 2968} |
| `shmemKb` | {'int': 2968} |
| `systemdProcesses` | {'int': 2968} |
| `systemdPssKb` | {'int': 2968} |
| `tmpfsDevShmKb` | {'int': 2968} |
| `tmpfsOtherKb` | {'int': 2968} |
| `tmpfsRunKb` | {'int': 2968} |
| `tmpfsRunUserKb` | {'int': 2968} |
| `tmpfsTailnetKb` | {'int': 2968} |
| `tmpfsTotalUsedKb` | {'int': 2968} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2968} |
| `boundedLogPssKb` | {'int': 2968} |
| `boxNodeOtherPssKb` | {'int': 2968} |
| `boxSystemPssKb` | {'int': 2968} |
| `cookiePersistPssKb` | {'int': 2968} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2968} |
| `desktopOtherPssKb` | {'int': 2968} |
| `egressTunnelPssKb` | {'int': 2968} |
| `execDaemonPrimaryPssKb` | {'int': 2968} |
| `execDaemonWindowProcesses` | {'int': 2968} |
| `execDaemonWindowPssKb` | {'int': 2968} |
| `exitWatchPssKb` | {'int': 2968} |
| `kind` | {'str': 2968} |
| `memoryTuning` | {'bool': 2968} |
| `memoryWatchPssKb` | {'int': 2968} |
| `picomPssKb` | {'int': 2968} |
| `playwrightServerPssKb` | {'int': 2968} |
| `playwrightWorkerPssKb` | {'int': 2968} |
| `sandHostPssKb` | {'int': 2968} |
| `sessionSyncPssKb` | {'int': 2968} |
| `storeFusePssKb` | {'int': 2968} |
| `supervisorPssKb` | {'int': 2968} |
| `systemdJournaldPssKb` | {'int': 2968} |
| `systemdOtherPssKb` | {'int': 2968} |
| `trustAnchorsPssKb` | {'int': 2968} |
| `uaGovernorPssKb` | {'int': 2968} |
| `unrecognizedNodeProcesses` | {'int': 2968} |
| `unrecognizedNodePssKb` | {'int': 2968} |
| `unrecognizedOtherPssKb` | {'int': 2968} |
| `webBotAuthPssKb` | {'int': 2968} |
| `websockifyPssKb` | {'int': 2968} |
| `windowRouterPssKb` | {'int': 2968} |
| `x11vncPssKb` | {'int': 2968} |
| `xfcePanelPssKb` | {'int': 2968} |
| `xfwm4PssKb` | {'int': 2968} |
| `xvfbPssKb` | {'int': 2968} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 595} |
| `kind` | {'str': 595} |
| `source` | {'str': 595} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2968 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
