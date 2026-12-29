# sandbox_telemetry_parse — 2026-12-29 03:22:39 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=882712 lines=1265
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 569 |
| `process_role_sample` | 569 |
| `store_fuse_start` | 119 |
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
| `chromeBrowserPssKb` | {'int': 569} |
| `chromeGpuPssKb` | {'int': 569} |
| `chromeOtherPssKb` | {'int': 569} |
| `chromeProcesses` | {'int': 569} |
| `chromeProfiles` | {'int': 569} |
| `chromeRendererMaxPssKb` | {'int': 569} |
| `chromeRendererPssKb` | {'int': 569} |
| `chromeRenderers` | {'int': 569} |
| `chromeTabs` | {'int': 569} |
| `chromeTabsProbedProfiles` | {'int': 569} |
| `chromeUtilityPssKb` | {'int': 569} |
| `desktopPssKb` | {'int': 569} |
| `hostPssKb` | {'int': 569} |
| `initMode` | {'str': 569} |
| `kind` | {'str': 569} |
| `memAvailableKb` | {'int': 569} |
| `memTotalKb` | {'int': 569} |
| `memoryTuning` | {'bool': 569} |
| `otherPssKb` | {'int': 569} |
| `processes` | {'int': 569} |
| `pssFallbackProcesses` | {'int': 569} |
| `pssShmemKb` | {'int': 569} |
| `shmemKb` | {'int': 569} |
| `systemdProcesses` | {'int': 569} |
| `systemdPssKb` | {'int': 569} |
| `tmpfsDevShmKb` | {'int': 569} |
| `tmpfsOtherKb` | {'int': 569} |
| `tmpfsRunKb` | {'int': 569} |
| `tmpfsRunUserKb` | {'int': 569} |
| `tmpfsTailnetKb` | {'int': 569} |
| `tmpfsTotalUsedKb` | {'int': 569} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 569} |
| `boundedLogPssKb` | {'int': 569} |
| `boxNodeOtherPssKb` | {'int': 569} |
| `boxSystemPssKb` | {'int': 569} |
| `cookiePersistPssKb` | {'int': 569} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 569} |
| `desktopOtherPssKb` | {'int': 569} |
| `egressTunnelPssKb` | {'int': 569} |
| `execDaemonPrimaryPssKb` | {'int': 569} |
| `execDaemonWindowProcesses` | {'int': 569} |
| `execDaemonWindowPssKb` | {'int': 569} |
| `exitWatchPssKb` | {'int': 569} |
| `kind` | {'str': 569} |
| `memoryTuning` | {'bool': 569} |
| `memoryWatchPssKb` | {'int': 569} |
| `picomPssKb` | {'int': 569} |
| `playwrightServerPssKb` | {'int': 569} |
| `playwrightWorkerPssKb` | {'int': 569} |
| `sandHostPssKb` | {'int': 569} |
| `sessionSyncPssKb` | {'int': 569} |
| `storeFusePssKb` | {'int': 569} |
| `supervisorPssKb` | {'int': 569} |
| `systemdJournaldPssKb` | {'int': 569} |
| `systemdOtherPssKb` | {'int': 569} |
| `trustAnchorsPssKb` | {'int': 569} |
| `uaGovernorPssKb` | {'int': 569} |
| `unrecognizedNodeProcesses` | {'int': 569} |
| `unrecognizedNodePssKb` | {'int': 569} |
| `unrecognizedOtherPssKb` | {'int': 569} |
| `webBotAuthPssKb` | {'int': 569} |
| `websockifyPssKb` | {'int': 569} |
| `windowRouterPssKb` | {'int': 569} |
| `x11vncPssKb` | {'int': 569} |
| `xfcePanelPssKb` | {'int': 569} |
| `xfwm4PssKb` | {'int': 569} |
| `xvfbPssKb` | {'int': 569} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 119} |
| `kind` | {'str': 119} |
| `source` | {'str': 119} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=569 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
